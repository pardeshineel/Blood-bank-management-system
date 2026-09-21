Requirement Specification
Project: Blood Bank Management System

2.1 Data Requirements of the System

The system requires the following categories of data to be captured, stored, and processed.

Donor:
Donor ID, Name, Age, Gender, Blood Group, Contact Number, Email, Address/Location, Last Donation Date, Eligibility Status.

Hospital / Requester:
Requester ID, Name, Hospital/Organisation Name, Contact Number, Location, Request History.

Blood Request:
Request ID, Requested Blood Group, Quantity, Urgency Level (Critical/Urgent/Routine), Request Date, Status (Pending/Matched/Fulfilled).

Blood Stock:
Stock ID, Blood Group, Units Available, Last Updated Date.

Donation Record:
Donation ID, Donor ID, Donation Date, Units Donated, Blood Bank Location.

Admin:
Admin ID, Name, Login Credentials, Role.

2.2 Identify End Users of the System

Donor:
Registers on the system, updates profile, views donation history, receives eligibility reminders and urgent request notifications.

Hospital / Patient (Requester):
Submits blood requests specifying blood group, quantity and urgency and tracks request status.

Blood Bank Staff:
Verifies donor details, confirms donations, updates stock where required and views matched donor lists.

Blood Bank Admin:
Manages donor and stock database, oversees requests, generates reports and manages user accounts.

2.3 Input Data to the System

1. Donor registration details such as name, age, gender, blood group, contact, address and last donation date.
2. Login credentials.
3. Blood request details from hospital or patient.
4. Donation confirmation entries by staff.
5. Stock update entries.
6. Search and filter criteria such as blood group, location and eligibility.

2.4 Output Information from the System

1. List of matched and eligible donors for a blood request.
2. Real-time blood stock summary by blood group.
3. Confirmation of successful donor-request match.
4. Eligibility reminder notifications.
5. Donation history report for an individual donor.
6. Daily, weekly and monthly reports.
7. Blood-group-wise demand and supply report.

2.5 Functional / Non-Functional / Processing Requirements

Functional Requirements

1. The system shall allow donors to register and log in securely.
2. The system shall allow hospitals and patients to submit blood requests specifying blood group, quantity and urgency.
3. The system shall automatically match eligible donors to a request based on blood group compatibility.
4. The system shall apply the blood compatibility matrix when an exact match is unavailable.
5. The system shall prioritize Critical requests over Urgent and Routine requests.
6. The system shall sort matched donors by geographic proximity.
7. The system shall track blood stock in real-time.
8. The system shall send eligibility reminders to donors after 3 months.
9. The system shall allow the admin to generate and view reports.

Non-Functional Requirements

1. Performance: The system shall complete donor matching within 5 seconds.
2. Usability: The system shall provide a simple interface for donors and hospital staff.
3. Reliability: The system shall maintain accurate donor eligibility and blood stock data.
4. Security: The system shall store donor personal data and login credentials securely.
5. Scalability: The system shall support up to 1000 registered donors and 100 concurrent requests.
6. Availability: The system shall be available 24/7 with 99% uptime.

Processing Requirements

1. When a new blood request is submitted, the system shall check compatible blood groups and find eligible donors.
2. The system shall filter donors based on eligibility and rank them by urgency and distance.
3. After donation confirmation, the system shall update the donor's last donation date and blood stock.
4. The system shall check daily for donors who have become eligible again and send reminders.
5. The system shall automatically generate a unique Request ID.
6. The system shall automatically update available blood stock when blood is added or issued.

Conclusion

This Requirement Specification identifies the data requirements, end users, inputs, outputs and functional, non-functional and processing requirements of the proposed Blood Bank Management System.

This document forms the foundation for Assignment 3 (Database Design).