# Fixes

## Bug 1: App was not starting
- File: src/models/ServiceRequest.js
- Why it happened: There was no comma after the priority line, so I got a syntax error on running the seed.
- Fix: I put the comma there.

## Bug 2: Every user was treated as admin
- File: src/middleware/auth.js
- Why it happened: The if condition had a single = which sets the role to admin instead of checking it.
- Fix: I changed it to ===.

## Bug 3: Status could jump ahead
- File: src/utils/workflow.js
- Why it happened: The code allowed any later status, so a request could go from Submitted straight to Closed.
- Fix: Now it only allows the very next status.

## Bug 4: Statistics count was wrong
- File: src/routes/requests.js
- Why it happened: Only Resolved requests were left out, so Closed ones were still counted as open.
- Fix: I count only Submitted, Assigned and In Progress.

## Bug 5: A student could open another student's request
- File: src/routes/requests.js
- Why it happened: The view one request route never checked who the owner was.
- Fix: I added the same owner or admin check that edit and delete use.

## Bug 6: Password hash was visible
- File: src/models/User.js
- Why it happened: The full user record was sent back, password included.
- Fix: I made the model remove the password before sending the user.

## Bug 7: Wrong errors with too much detail
- File: src/middleware/errorHandler.js
- Why it happened: A bad id gave a 500 error and the response showed the whole stack trace.
- Fix: Bad input now gives 400 and the stack trace is not sent anymore.

## Warning: Duplicate index on email
- File: src/models/User.js
- Why it happened: The email index was made two times, by unique: true and again by schema.index().
- Fix: I deleted the schema.index() line.