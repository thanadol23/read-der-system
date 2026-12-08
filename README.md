# READ DER – Group Study Room Reservation and Library Management System

**System Analysis and Design | Team Academic Project**

Kasetsart University, Sriracha Campus

## Project Overview

READ DER is an academic system analysis and design project aimed at improving group study room reservations and library service management for university students and staff.

## Live Demo

[Open the READ DER prototype](https://read-der-system-rpfi.vercel.app/)

This is an academic demonstration, not an official university service. Authentication, OTP and QR check-in are simulated.

## Proposed System Features

- User authentication and one-time code verification
- User role and access management
- Room availability search and reservation
- QR code check-in and booking history management
- Room information and status management
- Usage statistics and reporting

## Prototype Interface

| Student interface | Staff interface |
| --- | --- |
| Login and mock OTP verification | Staff dashboard |
| Room search and availability | Room information and status management |
| Booking confirmation and E-ticket | Reservation review and approval |
| Booking history and profile | Usage analytics and reporting |

## Prototype Screenshots

### Authentication

#### Login

![Login](./login.webp)

#### Mock OTP Verification

![Mock OTP Verification](./otp-verification.webp)

### Student Interface

#### Student Dashboard

![Student Dashboard](./homepage.webp)

#### Room Search

![Room Search](./room-search.webp)

#### Room Details

![Room Details](./room-details.webp)

#### Booking Confirmation

![Booking Confirmation](./booking-confirmation.webp)

#### My Bookings

![My Bookings](./my-bookings.webp)

#### E-Ticket (Simulated QR Check-in)

![E-Ticket (Simulated QR Check-in)](./e-ticket.webp)

#### Booking History

![Booking History](./booking-history.webp)

#### Student Profile

![Student Profile](./student-profile.webp)

### Staff Interface

#### Staff Dashboard

![Staff Dashboard](./staff-dashboard.webp)

#### Room Management

![Room Management](./room-management.webp)

#### Reservation Management

![Reservation Management](./reservation-management.webp)

#### Library Analytics

![Library Analytics](./library-analytics.webp)

#### Staff Profile

![Staff Profile](./staff-profile.webp)

## System Overview

![System Overview](system-overview.webp)

## System Design Documentation

| Document | Contents |
| --- | --- |
| [Activity, Sequence and State Diagrams](activity-sequence-state-diagrams.pdf) | System workflows, interactions and state transitions |
| [Use Case Descriptions](use-case-descriptions.pdf) | Functional requirements and use case details |
| [Use Cases, User Stories and Class Diagram](use-case-user-story-class-diagram.pdf) | User requirements and UML models |
| [Data Flow Diagrams](data-flow-diagrams.pdf) | Data flows and process descriptions |

The original academic documentation is primarily in Thai.

## My Contributions

Collaborated with team members throughout requirements analysis and system design, including system overview, activity, sequence, state, use case and class diagrams, data flow diagrams, and user stories. Contributed to the design of authentication and access control workflows.

## Tools and Methodologies

- draw.io (diagrams.net)
- Unified Modeling Language (UML)
- Data Flow Diagrams (DFD)
- Requirements Analysis and User Stories

## Learning Outcomes

The project provided academic practice in:

- Translating user needs into functional requirements and user stories.
- Modeling system behavior, interactions and state transitions using UML.
- Mapping information flows between users, processes and data stores using DFDs.
- Considering authentication, role-based access and booking validation during system design.
- Collaborating on consistent system documentation within a team.

## Security Considerations

The prototype illustrates authentication and separation of student and staff workflows. These are design concepts, not verified production security controls.

For a production implementation, recommended controls include server-side authorization, secure password storage or institutional identity integration, expiring single-use OTPs and check-in tokens, rate limiting, audit logging, and transactional booking validation to prevent overlapping reservations. Personal data should be minimized and protected.

## Technology and Deployment

- Design: draw.io, UML, DFD and requirements analysis.
- Prototype hosting: Vercel.
- Application framework and backend stack: not verified; source code is not included in this documentation repository.

## Project Website

[READ DER](https://read-der-system-rpfi.vercel.app/)

## Project Scope

This portfolio documents a team academic project. Proposed features do not necessarily represent production-ready implementation. Original design documents may contain areas for further refinement. Real identity integration, QR validation, persistence, and production security testing have not been verified. This repository contains academic documentation rather than the application source code.
