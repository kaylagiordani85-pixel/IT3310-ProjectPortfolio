# Product Backlog: RCHN Patient Intake and Scheduling System

**Consultant:** Kayla Giordani

**Role:** Associate Consultant, NovaTech Consulting

**Engagement:** Regional Care Health Network (RCHN)

**Date:** November 28, 2026

---
## Product Backlog

### Story 1
**User Story:** As a Clinic intake coordinator I want to verify a patient's identity before accessing or updating their records, so that I can prevent errors and ensure information is entered into the correct patient record.

**Acceptance Criteria:** Given a patient provides their identifying information, when the intake coordinator searches for the patient, then the system displays matching patient records. Given a patient's identity has not been confirmed, when the intake coordinator attempts to update the record, then the system prevents changes until verification is completed.

**Story Points:** 5

**MoSCoW Priority:** Must Have

### Story 2
**User Story:** As a Clinic intake coordinator, I want  to use a standardized patient intake form across all six clinics, so that patient information is collected consistently and accurately.

**Acceptance Criteria:** Given an intake coordinator opens a patient intake form, when the form is displayed, then the same required fields appear across all six clinics. Given all required fields are completed, when the coordinator submits the form, then the patient information is successfully saved.

**Story Points:** 5

**MoSCoW Priority:** Must Have

### Story 3
**User Story:** As a Scheduling coordinator, I want to view available appointment times at my clinic, so that I can schedule patients efficiently and reduce scheduling delays.

**Acceptance Criteria:** Given a scheduling coordinator selects a date, when they view the appointment schedule, then the system displays available time slots. Given an appointment is booked, when the coordinator views appointment availability, then the booked time slot is no longer displayed as available.

**Story Points:** 8

**MoSCoW Priority:** Must Have

### Story 4
**User Story:** As a Scheduling coordinator, receive a warning when an appointment conflicts with an existing appointmen, so that I can prevent double bookings and reduce appointment delays.

**Acceptance Criteria:** Given an appointment already exists, when the coordinator attempts to book a conflicting appointment, then the system displays a warning. Given an appointment time does not conflict with an existing booking, when the coordinator submits the appointment, then the system successfully saves it.

**Story Points:** 5

**MoSCoW Priority:** Should Have

### Story 5
**User Story:** As a Patient, I want to  receive automated reminders before my scheduled appointments,so that I can remember my appointments and avoid missing them.

**Acceptance Criteria:** Given a patient has an upcoming appointment, when the scheduled reminder time arrives, then the system sends an appointment reminder. Given an appointment has been canceled, when the scheduled reminder time arrives, then the system does not send a reminder for that appointment.

**Story Points:** 8

**MoSCoW Priority:** Should Have

---
## Prioritization Rationale
### Must Have Justification
I marked preventing scheduling conflicts as a Must Have because improving appointment scheduling is one of RCHN's main project objectives. This feature is essential because it helps prevent double bookings, reduces appointment delays, and improves daily clinic operations. Without this feature, the new system could continue to experience the same scheduling problems as the current system.

### Won't Have Rationale
I excluded dashboard color customization from the current planning horizon because it does not address RCHN's immediate operational needs. The team should focus its time and resources on improving patient intake and appointment scheduling. This feature could be reconsidered once the essential requirements are completed, additional resources become available, and the Product Owner approves it based on user feedback.

---
## Backlog Reflection
### Persona Connection
I selected the user story about warning staff of scheduling conflicts. In Week 3, the RCHN scenario research identified double bookings and unclear appointment confirmations as challenges for clinic intake coordinators. This user story addresses those challenges by warning staff about scheduling conflicts before an appointment is booked.

### Scope Connection
I selected the user story about standardizing patient intake fields. In Week 5, our project scope included implementing a unified patient intake and scheduling system across all six RCHN clinics. This backlog item provides developers with more specific requirements, including consistent required fields across all clinics and the ability to successfully save patient information.

---
*NovaTech Consulting | IT 3310 | Governors State University | Fall 2026*
