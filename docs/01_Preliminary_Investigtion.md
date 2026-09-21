Preliminary Investigation and Its Activities
Project: Blood Bank Management System
1.1 Problem Definition
The existing manual blood bank system causes delayed access to blood during emergencies due to time-consuming manual donor search, lack of real-time stock visibility, and no systematic tracking of donor eligibility, resulting in slower response and reduced efficiency in matching donors to patients in need.
1.2 Problem Description
The local blood bank serves multiple hospitals, clinics, and individual patients requiring blood transfusions across the city. Currently, donor details, blood group records, and stock availability are maintained in physical registers by bank staff. When a patient or hospital urgently requires blood, staff manually search registers or call known donors one by one to check availability and willingness, which is time-consuming, especially for rare blood groups. There is no centralized system to track which donors are eligible to donate again, no real-time visibility of current stock by blood group, and no way for donors to be notified of nearby urgent requirements. A computerized Blood Bank Management System is required to maintain donor and stock records digitally, match donors to requests instantly, and reduce response time during emergencies.
1.3 Fact-Finding Techniques
Interview: Interviewed the blood bank in-charge and one staff member. Findings: Bank manages records of approximately 400 registered donors manually. Staff spend 20–30 minutes searching registers during an urgent request. Rare blood groups (AB-, O-) are hardest to fulfil quickly.
Questionnaire: Google Form circulated to 60 past donors. Findings: 70% said they were never reminded when eligible to donate again. 55% said they would donate more often if notified of a nearby urgent need.
Observation: Observed bank operations during 2 walk-in emergency requests. Findings: Staff took 25+ minutes on average to locate and confirm a matching, eligible donor by phone. No digital record of last donation date was readily available.
Document Review: Reviewed the physical donor register and stock ledger. Findings: Donor eligibility dates were handwritten and often outdated. Stock ledger updated only at day-end, causing mismatch between actual and recorded stock during the day.
1.4 Drawbacks of the Existing System
1. Donor records are maintained on paper, making it slow to search for a matching blood group during emergencies.
2. Staff take 20–30 minutes on average to locate and contact an eligible donor manually.
3. Donors are not notified when they become eligible to donate again after the mandatory 3-month gap.
4. No real-time stock tracking exists.
5. Rare blood group requests (AB-, O-) are especially hard to fulfil quickly due to lack of a searchable, filterable donor database.
1.5 Drawbacks and Proposed Features
Paper-based donor records: Digital Donor Database with blood-group-wise search.
20–30 min manual matching during emergencies: Instant Donor–Request Matching Module.
No eligibility reminders: Automated Eligibility Notification.
Stock updated only at day-end: Real-time Blood Stock Tracking Module.
Rare blood groups hard to locate: Filterable Search by Blood Group + Location.
No compatibility check during matching: Automated Blood Compatibility Matrix.
All requests treated equally: Urgency-Based Priority Queue.
No way to identify nearest donor quickly: Geo-Distance Donor Sorting.
1.6 Scope of the Proposed System
In Scope:
Donor registration and login.
Donor profile with blood group, last donation date, contact, location.
Hospital/patient blood request submission.
Automatic donor–request matching by blood group and eligibility.
Blood compatibility matrix.
Urgency-based priority queue.
Geo-distance donor sorting.
Real-time blood stock tracking by blood group.
Admin dashboard.
Automated eligibility reminder notifications.
Donation history log.
Basic reports.
Out of Scope:
Blood transportation/logistics management.
Integration with hospital ERP systems.
Payment/billing module.
Mobile application.
AI-based donor availability prediction.
1.7 Feasibility Study
Technical Feasibility: The system can be built using HTML, CSS, JavaScript, PHP, and MySQL.
Economic Feasibility: The project uses free and open-source tools, with only minimal hosting cost.
Operational Feasibility: Donors and hospital staff are familiar with basic web forms and SMS notifications, requiring minimal training.
1.8 Feasibility Conclusion
The proposed Blood Bank Management System is technically feasible, economically feasible, and operationally feasible. The system can reduce manual effort and response time during emergencies and can be used with minimal training.
References Used During Fact-Finding
Interview with Blood Bank In-charge and Staff Member.
Donor Questionnaire.
Observation of Two Emergency Request Handling Instances.
Physical Donor Register and Stock Ledger.
Conclusion
The study of the existing blood bank system identified key problems: slow manual donor search, delayed emergency response, absence of eligibility reminders, and non-real-time stock tracking. Based on these findings, the proposed Blood Bank Management System introduces a digital donor database, instant matching, automated reminders, and real-time stock tracking to improve emergency response and donor engagement.exit