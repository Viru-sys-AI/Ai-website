# Security Specification - TrafficTech Hub

## Data Invariants
1. **Articles**: Managed exclusively by the server. Clients have read-only access.
2. **Subscriptions**: Clients can only create (submit) an email. They cannot read, update, or delete subscriptions.
3. **Immutability**: Once an article is created, its `id` and `time` should not change (though clients can't write anyway).

## The "Dirty Dozen" Payloads (Denial Tests)

1. **Article Spoofing**: Attempt to create an article as an unauthenticated user.
2. **Article Deletion**: Attempt to delete an article as a regular user.
3. **Article Update**: Attempt to change an article's headline as a regular user.
4. **Subscription Harvesting**: Attempt to list all subscriptions as an unauthenticated user.
5. **Subscription Harvesting (Authed)**: Attempt to list all subscriptions as an authenticated user.
6. **Subscription Deletion**: Attempt to delete a subscription.
7. **Subscription Update**: Attempt to modify a subscription email.
8. **Malicious ID Injection**: Attempt to create a subscription with a 2KB ID.
9. **Payload Poisoning**: Attempt to add a "status: 'admin'" field to a subscription.
10. **Type Mismatch**: Attempt to create a subscription with `createdAt` as a number instead of a string.
11. **Email Spoofing**: Attempt to subscribe for someone else (hard to block without Auth, but we restrict to valid email format).
12. **Blanket Read Articles**: (Actually allowed, but we test that write is denied).

## The Test Runner (firestore.rules)

```javascript
// Verification that write operations are properly restricted.
// Note: In this app, ARTICLES are write-protected and SUBSCRIPTIONS are write-only (create).
```
