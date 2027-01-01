# Beed Gym Management System

A simple Gym Management System designed for a gym in **Beed,
Maharashtra, India**. The project helps gym staff manage members,
memberships, trainers, attendance, and payments in one place.

## 1. Project Overview

The Beed Gym Management System is a software application that can reduce
manual paperwork and make daily gym operations easier. The administrator
can register members, assign membership plans, record attendance, manage
trainers, and track fee payments.

## 2. Project Objectives

-   Maintain member details in a central system.
-   Manage monthly, quarterly, half-yearly, and yearly memberships.
-   Record member attendance.
-   Maintain trainer information and assignments.
-   Track paid and pending membership fees.
-   Make it easier to search and update records.
-   Generate basic reports for gym administration.

## 3. Main Users

  -----------------------------------------------------------------------
  User                                Responsibilities
  ----------------------------------- -----------------------------------
  Admin                               Manages the complete system, users,
                                      plans, trainers, and reports.

  Receptionist / Staff                Registers members, updates details,
                                      records attendance, and collects
                                      fees.

  Trainer                             Views assigned members and relevant
                                      membership or training details.

  Member                              Can view their profile, membership
                                      status, and payment history if a
                                      member portal is provided.
  -----------------------------------------------------------------------

## 4. Main Modules and Features

### 4.1 Admin Login

-   Secure login for authorised staff.
-   Role-based access, where required.
-   Logout option.

### 4.2 Member Management

-   Add a new gym member.
-   Store name, phone number, email, address, age, and emergency
    contact.
-   Edit or update member information.
-   Search members by name, phone number, or member ID.
-   Activate or deactivate a membership.

### 4.3 Membership Management

Example membership plans:

  Plan             Duration          Fee
  ------------- ----------- ------------
  Monthly           1 month   Set by gym
  Quarterly        3 months   Set by gym
  Half-yearly      6 months   Set by gym
  Yearly          12 months   Set by gym

The admin can configure the actual prices, start date, end date, and
membership status. These prices are not fixed in this project document.

### 4.4 Attendance Management

-   Record daily member attendance.
-   Save the check-in date and time.
-   View attendance history.
-   Check attendance by member or date.
-   Prevent accidental duplicate attendance entries where possible.

### 4.5 Trainer Management

-   Add and update trainer profiles.
-   Store trainer name, contact details, expertise, and availability.
-   Assign trainers to members.
-   View trainer assignments.

### 4.6 Payment Management

-   Record membership fee payments.
-   Store amount, payment date, payment method, and transaction
    reference where available.
-   Display paid, pending, and overdue fees.
-   Provide a payment history for each member.
-   Generate payment receipts if implemented.

### 4.7 Dashboard and Reports

The dashboard can display: - Total registered members. - Active and
expired memberships. - Today's attendance. - Payments received. -
Pending fees. - Trainer details.

Reports can be filtered by date, member, or payment status.

## 5. Project Workflow

1.  The admin or staff member logs in.
2.  Staff registers a new member and enters their details.
3.  Staff selects a membership plan and sets its start and end dates.
4.  The system records the fee payment and updates the payment status.
5.  When the member visits the gym, staff records attendance.
6.  The admin can manage trainers and assign them to members.
7.  The dashboard displays membership, attendance, and payment
    information.
8.  The admin reviews reports and follows up on expired memberships or
    pending fees.

## 6. Suggested Technology Stack

Choose the technologies that match the implementation.

  Layer               Possible technology
  ------------------- ----------------------------------------
  Frontend            HTML, CSS, JavaScript, or React
  Backend             Python Flask, Django, Java, or Node.js
  Database            MySQL or PostgreSQL
  Development tools   VS Code, Git, and GitHub

**Note:** This is a suggested stack, not a statement that the project
has already been built with these technologies.

## 7. Suggested Database Tables

### `admins`

-   `admin_id` -- Primary key
-   `name`
-   `email`
-   `password_hash`
-   `role`

### `members`

-   `member_id` -- Primary key
-   `full_name`
-   `phone`
-   `email`
-   `address`
-   `date_of_birth`
-   `join_date`
-   `status`

### `membership_plans`

-   `plan_id` -- Primary key
-   `plan_name`
-   `duration_months`
-   `fee`
-   `description`

### `memberships`

-   `membership_id` -- Primary key
-   `member_id` -- Foreign key
-   `plan_id` -- Foreign key
-   `start_date`
-   `end_date`
-   `status`

### `trainers`

-   `trainer_id` -- Primary key
-   `full_name`
-   `phone`
-   `email`
-   `specialisation`
-   `availability`

### `trainer_assignments`

-   `assignment_id` -- Primary key
-   `trainer_id` -- Foreign key
-   `member_id` -- Foreign key
-   `assigned_date`

### `attendance`

-   `attendance_id` -- Primary key
-   `member_id` -- Foreign key
-   `check_in_date`
-   `check_in_time`

### `payments`

-   `payment_id` -- Primary key
-   `member_id` -- Foreign key
-   `membership_id` -- Foreign key
-   `amount`
-   `payment_date`
-   `payment_method`
-   `transaction_reference`
-   `payment_status`

## 8. Basic System Architecture

``` text
Admin / Staff
     |
     v
Web or Desktop Interface
     |
     v
Backend Application
     |
     v
Database
     |
     +---- Members
     +---- Memberships
     +---- Trainers
     +---- Attendance
     +---- Payments
```

## 9. Security and Validation

-   Store passwords as secure hashes; never store plain-text passwords.
-   Validate phone numbers, email addresses, dates, and payment amounts.
-   Restrict admin-only actions to authorised users.
-   Use database constraints and backups.
-   Do not store card PINs, CVVs, or other sensitive payment
    credentials.
-   Protect member contact and personal information.

## 10. Future Enhancements

-   Member mobile application.
-   Online membership renewal.
-   SMS or WhatsApp renewal reminders.
-   QR-code attendance.
-   Online payment gateway integration.
-   Workout and diet plan tracking.
-   Monthly income and attendance charts.
-   Multiple-branch support.

## 11. Benefits

-   Less paperwork and fewer manual errors.
-   Faster member registration and record searching.
-   Easier attendance and payment tracking.
-   Better visibility of active and expired memberships.
-   More organised gym administration.

## 12. Conclusion

The Beed Gym Management System provides a central way to manage gym
members, membership plans, attendance, trainers, and payments. It can
help gym staff save time, maintain accurate records, and improve
day-to-day operations.

------------------------------------------------------------------------

## Project Details to Customise

Before using this as a final project report or README, update these
details:

-   **Gym name:** \[Enter gym name\]
-   **Project developer:** \[Enter your name\]
-   **College / organisation:** \[Enter college or organisation\]
-   **Technology actually used:** \[Enter frontend, backend, and
    database\]
-   **Membership prices:** \[Enter actual gym prices\]
-   **Contact details:** \[Enter official gym contact details, if
    required\]
