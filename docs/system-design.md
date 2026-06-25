# Project Two: System Design Document

## System Overview

The DriverPass system is designed as a web-based application that supports customers, instructors, administrators, and the business owner. The system allows customers to prepare for driving tests through online practice exams and scheduled driving lessons, while staff members manage appointments, users, packages, and reports.

## User Roles

- Customer: Registers for the system, purchases packages, takes practice tests, and schedules driving lessons.
- Instructor: Views assigned lessons and manages lesson-related information.
- Administrator: Manages users, packages, appointments, reports, and system content.
- Owner: Reviews business information and operational reports.

## Major System Components

### User Interface

The user interface provides role-specific screens for customers, instructors, administrators, and the owner. Customers use the interface to manage accounts, view packages, take practice tests, and schedule lessons. Staff use it to manage operations.

### Authentication and Authorization

The authentication component verifies user identity during login. Authorization rules control access to features based on the user's role.

### Scheduling Module

The scheduling module manages lesson appointments, instructor availability, vehicle availability, cancellations, and rescheduling. It prevents double-booking and helps staff maintain accurate schedules.

### Practice Test Module

The practice test module presents test questions to customers and records results. It allows customers to review their progress and supports updates to test content.

### Package Management Module

The package management module stores information about available DriverPass training packages and tracks which package each customer purchases.

### Reporting Module

The reporting module gives administrators and the owner access to business information such as appointments, customers, instructor schedules, and training package activity.

### Database

The database stores users, roles, appointments, packages, practice test content, practice test results, and report data.

## Use Cases

### Create Account

Actor: Customer

Description: A customer creates an account by entering required personal information and login credentials.

Result: The system creates a customer profile and allows the customer to log in.

### Purchase Training Package

Actor: Customer

Description: A customer reviews available packages and selects one to purchase.

Result: The system records the selected package under the customer's account.

### Take Practice Test

Actor: Customer

Description: A customer starts an online practice test and answers questions.

Result: The system scores the test and stores the results for later review.

### Schedule Driving Lesson

Actor: Customer

Description: A customer selects an available date and time for a driving lesson.

Result: The system creates an appointment and reserves the instructor and vehicle for that time.

### Manage Appointments

Actor: Administrator

Description: An administrator views, updates, cancels, or reschedules appointments.

Result: The system updates appointment records and keeps the schedule accurate.

### View Reports

Actor: Owner or Administrator

Description: The owner or administrator views system reports.

Result: The system displays selected business and operational information.

## Data Model

### User

- userId
- name
- email
- passwordHash
- role
- phoneNumber
- accountStatus

### Customer

- customerId
- userId
- packageId
- permitStatus
- progressNotes

### Instructor

- instructorId
- userId
- availability
- assignedVehicleId

### Package

- packageId
- packageName
- description
- price
- includedLessons
- includedPracticeTests

### Appointment

- appointmentId
- customerId
- instructorId
- vehicleId
- appointmentDate
- appointmentTime
- status

### PracticeTest

- testId
- title
- questionSet
- activeStatus

### PracticeTestResult

- resultId
- testId
- customerId
- score
- completionDate

### Vehicle

- vehicleId
- vehicleDetails
- availabilityStatus

## Class Relationships

- A User has one role.
- A Customer is associated with one User account.
- An Instructor is associated with one User account.
- A Customer may purchase one Package.
- A Customer may schedule many Appointments.
- An Instructor may be assigned many Appointments.
- A Vehicle may be assigned to many Appointments at different times.
- A Customer may complete many PracticeTests.
- A PracticeTest may produce many PracticeTestResults.

## Activity Flow: Scheduling a Driving Lesson

1. Customer logs in.
2. Customer opens the scheduling page.
3. System displays available lesson times.
4. Customer selects a date and time.
5. System checks instructor and vehicle availability.
6. If the time is available, the system creates the appointment.
7. System confirms the scheduled lesson.
8. If the time is unavailable, the system asks the customer to choose another time.

## Security Design

- Passwords should be stored as secure hashes.
- Role-based access control should restrict features by user type.
- Administrative tools should only be available to authorized staff.
- Customer information should be protected from unauthorized access.
- The system should log important account and scheduling actions for accountability.

## Design Considerations

The system design focuses on meeting user needs through clear workflows and role-specific access. Customers need simple access to training resources and scheduling. Instructors need accurate schedules. Administrators need tools to manage business operations. The owner needs visibility into activity and performance. Designing around these needs helps ensure the system supports the actual goals of DriverPass instead of only meeting technical requirements.
