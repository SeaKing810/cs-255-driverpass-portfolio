# Project One: Business Requirements Document

## Project Overview

DriverPass is a business that helps customers prepare for driving exams by offering online practice tests and behind-the-wheel driving instruction. The client wanted a web-based system that would support customer registration, training package purchases, practice exams, driving lesson scheduling, and administrative management.

The purpose of the system is to give customers a convenient way to prepare for driving tests while giving DriverPass staff a reliable tool for managing services, appointments, users, and reports.

## Client

The client is DriverPass, represented by the business owner and staff members who need a system to support driver training services. DriverPass serves customers who are preparing for their driver's license exams and need structured practice, training, and scheduling support.

## Business Goals

- Provide customers with online access to driver training resources.
- Allow customers to schedule and manage driving lessons.
- Support different training package options.
- Give staff a centralized way to manage customers, instructors, appointments, and reports.
- Improve scheduling accuracy and reduce manual administrative work.
- Create a system that is secure, reliable, and easy to use.

## Stakeholders

- Customers: Create accounts, purchase packages, take practice tests, and schedule driving lessons.
- Instructors: View assigned appointments and lesson schedules.
- Administrators: Manage users, appointments, packages, reports, and system data.
- Owner: Review business activity, reports, and operational performance.

## Functional Requirements

### Customer Account Management

- The system shall allow customers to create an account.
- The system shall allow customers to log in securely.
- The system shall allow customers to update profile information.
- The system shall allow customers to view their training package and appointment history.

### Training Packages

- The system shall display available DriverPass training packages.
- The system shall allow customers to select and purchase a package.
- The system shall track which services are included in each package.
- The system shall allow administrators to update package information.

### Practice Tests

- The system shall provide online practice tests for customers.
- The system shall record customer practice test results.
- The system shall allow customers to review their practice test performance.
- The system shall allow administrators to update practice questions when needed.

### Appointment Scheduling

- The system shall allow customers to schedule driving lessons.
- The system shall display available appointment times.
- The system shall prevent double-booking of instructors or vehicles.
- The system shall allow customers to cancel or reschedule appointments based on business rules.
- The system shall allow instructors to view their assigned lesson schedules.

### Administration

- The system shall allow administrators to manage customer and instructor records.
- The system shall allow administrators to manage appointment schedules.
- The system shall allow administrators to generate reports.
- The system shall allow administrators to update system content and service information.

## Nonfunctional Requirements

### Usability

The system should be easy for customers, instructors, and administrators to navigate. Common tasks such as registration, scheduling, and viewing appointments should require minimal steps.

### Security

The system should protect customer account information with secure authentication and role-based access control. Users should only be able to access features appropriate to their role.

### Reliability

The system should be available when customers and staff need it. Scheduling features should be accurate and should prevent conflicting appointments.

### Performance

The system should respond quickly during common workflows such as login, package viewing, practice test access, and appointment scheduling.

### Maintainability

The system should be designed so that future updates to packages, practice test questions, reports, and scheduling rules can be made without redesigning the entire system.

## Assumptions

- Customers will access the system through a web browser.
- Staff members will have administrative accounts with additional permissions.
- DriverPass will define cancellation, rescheduling, and payment policies before implementation.
- Practice test content will be maintained by DriverPass or an approved content source.

## Constraints

- The system must protect personal customer information.
- The system must support multiple user roles with different permissions.
- The scheduling feature must avoid instructor and vehicle conflicts.
- The design should support future growth as DriverPass adds customers, instructors, or services.

## Success Criteria

The project will be successful if customers can register, purchase training services, take practice tests, and schedule lessons without staff assistance. It will also be successful if DriverPass staff can manage users, appointments, packages, and reports from one organized system.
