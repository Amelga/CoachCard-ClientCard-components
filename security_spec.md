# Security Specification

## Data Invariants
1. A coach's availability can only be modified by the coach (or admin).
2. A session must have a valid coachId, clientId, date, timeSlot, and status.
3. Once a session is booked, it is immutable (for now).
4. Document IDs must be valid (max 128 chars, alphanumeric + underscores/hyphens).

## The Dirty Dozen Payloads (Expected to be DENIED)
1. **Coach Spoofing**: User A tries to write to User B's availability.
   `setDoc(doc(db, 'coaches/userB/availability/2024-05-01'), { coachId: 'userB', ... })` (where auth.uid == 'userA')
2. **Immutable Field Attack**: Trying to change `coachId` on an existing availability record.
3. **Status Poisoning**: Setting availability status to something not in enum.
4. **Invalid Date ID**: Using a 1MB string as a date document ID.
5. **Shadow Field Injection**: Adding `isVerified: true` to a session document.
6. **Self-Booking Hack**: Client trying to book a session but setting `totalAED: 0` when it should be positive.
7. **Orphaned Session**: Creating a session for a coach that doesn't exist (if we had a coaches collection to check).
8. **PII Leak**: A random user trying to list all sessions for all coaches.
9. **Negative Price**: Setting `totalAED` to -100.
10. **Type Mismatch**: Sending `blockedSlots` as a string instead of a list.
11. **Giant ID**: Document ID size > 128.
12. **State Jumper**: Updating a 'booked' session to something else if we had a transition rule.

## Test Runner (firestore.rules.test.ts)
(Logic for the test runner would go here, but I will focus on the rules first).
