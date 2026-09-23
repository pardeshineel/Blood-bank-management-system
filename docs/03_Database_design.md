Database Design
Project: Blood Bank Management System

3.1 Identify the Entities and the Attributes

Donor: Donor_ID (PK), Name, Age, Gender, Blood_Group (FK), Contact_No, Address, Last_Donation_Date.
Blood_Stock: Blood_Group (PK), Units_Available, Last_Updated_Date.
Donation: Donation_ID (PK), Donor_ID (FK), Donation_Date, Units_Donated.
Requester: Requester_ID (PK), Name, Hospital_Name, Contact_No, Location.
Blood_Request: Request_ID (PK), Requester_ID (FK), Blood_Group (FK), Units_Required, Urgency_Level, Request_Date, Status.
Request_Match: Match_ID (PK), Request_ID (FK), Donor_ID (FK), Match_Rank, Match_Status.
Admin: Admin_ID (PK), Name, Username, Password, Role.

3.2 E-R Diagram

The Entity-Relationship diagram shows all entities, their attributes, relationships between entities and cardinality notation.

Cardinality Explanation:
1. One Blood_Group in Blood_Stock can be associated with many Donors - 1:M.
2. One Blood_Group can be requested in many Blood_Requests - 1:M.
3. One Donor can make many Donations over time - 1:M.
4. One Requester can submit many Blood_Requests - 1:M.
5. One Blood_Request can be matched with many Donors, and one Donor can be matched to many Blood_Requests - M:N.
6. The M:N relationship is resolved using the Request_Match table.

3.3 Identifying Tables, Fields, and Relationships Between Tables

Each entity becomes a table, each attribute becomes a field or column, and relationships are implemented using Primary Keys and Foreign Keys.
The Many-to-Many relationship between Blood_Request and Donor is resolved using the Request_Match junction table.
Table Relationships:
BLOOD_STOCK to DONOR - One-to-Many (1:M).
BLOOD_STOCK to BLOOD_REQUEST - One-to-Many (1:M).
DONOR to DONATION - One-to-Many (1:M).
REQUESTER to BLOOD_REQUEST - One-to-Many (1:M).
BLOOD_REQUEST to REQUEST_MATCH - One-to-Many (1:M).
DONOR to REQUEST_MATCH - One-to-Many (1:M).

3.4 Normalize Database

Normalization was applied to remove data redundancy and avoid update, insert and delete anomalies.
Unnormalized Form (UNF):
An initial Blood_Request table might repeat donor details for every matched donor in a single row.
1NF - Remove Repeating Groups:
The repeating donor columns are split so every cell holds a single atomic value. This produces the Request_Match table instead of repeating donor columns inside Blood_Request.
2NF - Remove Partial Dependency:
Every non-key attribute must depend on the whole primary key. Donor_Name depends only on Donor_ID, so it is kept in the Donor table instead of being repeated in Request_Match.
3NF - Remove Transitive Dependency:
Non-key attributes must depend only on the key. Units_Available is a property of the blood group, so it is kept in the separate Blood_Stock table rather than repeated in Donor.
3NF Verification:

Donor: All attributes depend only on Donor_ID. 3NF.
Blood_Stock: Units_Available and Last_Updated_Date depend only on Blood_Group. 3NF.
Donation: Donation_Date and Units_Donated depend only on Donation_ID. 3NF.
Requester: All attributes depend only on Requester_ID. 3NF.
Blood_Request: All attributes depend only on Request_ID. 3NF.
Request_Match: Match_Rank and Match_Status depend only on Match_ID. 3NF.
All tables in the design satisfy 1NF, 2NF and 3NF.

Conclusion:

This Database Design identifies all entities, attributes, the E-R diagram, relational schema, table relationships and normalization up to 3NF for the Blood Bank Management System.

This design forms the foundation for Assignment 4 (System Design).