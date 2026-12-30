
# Acceptance Criteria

## Introduction
Acceptance criteria define the conditions that must be satisfied for a user story to be accepted.

## US01: Student Registration and Login

- Given a student has valid details,
  When the student submits the registration form,
  Then the system should create an account.

- Given a student has valid credentials,
  When the student logs in,
  Then the system should allow access.

## US02: View Upcoming Events

- Given the student is logged in,
  When the student opens the events section,
  Then upcoming events should be displayed.

- Given events are available,
  When the student selects an event,
  Then event details should be displayed.

## US03: Register for an Event

- Given event registration is open,
  When the student clicks Register,
  Then the system should save the registration.

- Given the student has already registered,
  When the student tries to register again,
  Then duplicate registration should be prevented.

## US04: Cancel Event Registration

- Given the student is registered,
  When the student confirms cancellation,
  Then the registration should be cancelled.

## US05: Manage Events

- Given the administrator is logged in,
  When the administrator adds an event,
  Then the event should be saved.

- Given an event exists,
  When the administrator updates its details,
  Then the changes should be saved.

## US06: View Registered Students

- Given students have registered,
  When the administrator opens the participant list,
  Then registered student details should be displayed.

## US07: Monitor Student Participation

- Given a faculty member is logged in,
  When the faculty member opens participation records,
  Then student participation details should be displayed.

## US10: Generate Participation Reports

- Given participation data is available,
  When the principal requests a report,
  Then the system should generate the report.

## Conclusion
Acceptance criteria help verify whether the developed features meet the requirements.
