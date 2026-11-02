# Youssef Saoud: Building Reliable Employee Invitations with Spring Boot

**By Youssef Saoud — Java Backend Developer**

I’m Youssef Saoud, a Java backend developer. In Orqestra, my project and vendor management application, I implemented an employee invitation workflow using Spring Boot and PostgreSQL.

An employee invitation looks simple: send a link, let someone choose a password, and create an account. The difficult questions appear when that flow stops behaving like a single successful request.

What happens if two requests use the same invitation simultaneously? If an administrator resends an invitation while an earlier email is still being processed? If the database saves the invitation but email delivery fails?

In [Orqestra](https://github.com/youssefsaoud/orqestra), my project and vendor management application, onboarding is an opportunity to make those boundaries explicit. This article examines the current Spring Boot implementation, its failure handling, and the tradeoffs that remain.

## Start with the rules the system must preserve

The invitation flow has several invariants:

- Only an administrator can administer invitations.
- An invitation grants its stored role; the recipient cannot choose a more privileged role during acceptance.
- Expired, revoked, accepted, and superseded tokens must be rejected.
- Accepting an invitation must not overwrite an existing account.
- Account creation and invitation consumption must succeed or fail together.

These rules give the implementation something more precise to defend than “the signup form works.”

The administrative service methods use Spring Security's `@PreAuthorize("hasRole('ADMIN')")`. The acceptance transaction constructs the user from the invitation's stored name, email, and role. It does not take those identity and privilege values from the acceptance payload.

That distinction is tested: the HTTP integration test submits an acceptance payload containing `"role": "ADMIN"` and a different email, then checks that the account still uses the invitation's email and Associate role.

## A token check needs a transaction boundary

A tempting implementation is to read an invitation, check that it is pending, create the user, and mark the invitation accepted.

Without coordination, two requests can both read “pending” before either changes it. A check that is correct in isolation can still be insufficient under concurrency.

Orqestra loads the invitation through a repository query annotated with:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
```

Acceptance runs inside a `@Transactional` method. The transaction acquires the invitation row lock, checks its status and expiry, checks for an existing account, persists the new user, and marks the invitation accepted.

The lock coordinates competing requests for that invitation. A second acceptance must wait; after the first transaction commits, it can no longer accept the invitation as pending. If account creation fails, transaction rollback prevents the invitation from being consumed independently.

This is a deliberately narrow use of locking. It adds contention for the same invitation, and password hashing happens while that transaction is open. That cost deserves measurement if onboarding traffic grows. It should not be presented as proof that every workflow in the application is concurrency-safe.

## Treat the activation link as a credential

The token generator uses 32 random bytes from `SecureRandom`, encoded as URL-safe Base64 without padding. The invitation table stores the token's SHA-256 hash rather than the raw token.

Resending generates a new token and replaces the stored hash. The previous link therefore stops matching the invitation. Acceptance also checks the invitation's lifecycle state and expiry.

Passwords have a different storage requirement: they are encoded through the application's password encoder, with BCrypt used by the application. The acceptance code explicitly rejects passwords exceeding BCrypt's 72-byte UTF-8 input limit rather than silently accepting truncated input.

Hashing invitation tokens reduces what a database disclosure alone reveals. It does not make the emailed activation URL harmless: whoever possesses a valid link still has the capability it grants.

## Separate database state from email delivery

PostgreSQL and an SMTP server do not share the application's database transaction. Holding a transaction open while waiting on email would not make the two operations atomic.

The current design separates them:

1. Create or update the invitation in a database transaction.
2. Submit the activation email outside that transaction.
3. Record the delivery result in another transaction.

If submission fails, the invitation remains saved with a failed delivery status, and an administrator can retry through Resend. A successful SMTP submission is reported as submission to the mail server, not guaranteed inbox delivery.

There is also a subtle stale-result guard. Delivery results include the token hash associated with that attempt. The result is applied only if the hash still matches the invitation's current hash. An older, slower attempt cannot overwrite the status of a newer resend.

## Test the failure cases, and describe their limits

The repository includes tests for expiry, revocation, token reuse, unauthorized administration, existing-account protection, token rotation, and failed-delivery retries.

Its concurrency test releases two acceptance attempts together and asserts that exactly one succeeds and exactly one user exists. That test calls the transactional acceptance service directly; the separate HTTP tests exercise the public and administrative endpoints.

Email delivery is mocked in these tests. They check application behavior around delivery outcomes, not whether a real provider delivers a message. The concurrency scenario is a focused regression test, not a load benchmark or exhaustive concurrency proof.

## The next reliability improvement

The separation from SMTP leaves a crash window: the application could commit the invitation and stop before sending the email or recording its outcome. The current manual resend path supports recovery, but it is not durable automatic delivery.

A transactional outbox would be a useful next step. The invitation change and an outbound delivery job could commit together, while a worker handles attempts and retries. That would also require rules for superseded tokens, duplicate delivery, and worker failures.

Orqestra remains an actively developed portfolio project. The value of this workflow is that its behavior can be inspected: permission checks, transaction boundaries, concurrency handling, and recovery paths are visible in code and supported by targeted tests.

## Inspect the implementation

The following links identify the version examined in this article:

- [Invitation service and email orchestration](https://github.com/youssefsaoud/orqestra/blob/36e0861f9c6d339724f67c8ad91688fee89bff47/backend/src/main/java/com/example/crm/invitations/InvitationService.java)
- [Transactional lifecycle and acceptance](https://github.com/youssefsaoud/orqestra/blob/36e0861f9c6d339724f67c8ad91688fee89bff47/backend/src/main/java/com/example/crm/invitations/InvitationTransactions.java)
- [Repository locking](https://github.com/youssefsaoud/orqestra/blob/36e0861f9c6d339724f67c8ad91688fee89bff47/backend/src/main/java/com/example/crm/invitations/InvitationRepository.java)
- [Token generation and hashing](https://github.com/youssefsaoud/orqestra/blob/36e0861f9c6d339724f67c8ad91688fee89bff47/backend/src/main/java/com/example/crm/invitations/InvitationTokens.java)
- [Integration and concurrency tests](https://github.com/youssefsaoud/orqestra/blob/36e0861f9c6d339724f67c8ad91688fee89bff47/backend/src/test/java/com/example/crm/invitations/InvitationIntegrationTest.java)

*Youssef Saoud builds backend applications with Java, Spring Boot, REST APIs, and PostgreSQL. [GitHub](https://github.com/youssefsaoud) · [LinkedIn](https://www.linkedin.com/in/youssefsaoud/)*
