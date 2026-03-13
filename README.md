# Student Assessment Tracking System (SATS) 

A professional-grade academic management platform built with a **3-Tier Architecture** to track student performance, attendance, and grading. This system leverages **MySQL Stored Procedures** and **Database Triggers** to handle complex academic logic directly within the database layer for high performance and data integrity.

##  System Architecture (3-Tier)
* **Presentation Layer (Tier 1):** Responsive UI built with **HTML5, CSS3, JavaScript, and Bootstrap**.
* **Application Logic Layer (Tier 2):** Robust backend powered by **Python and Django**, managing business rules and request routing.
* **Data Storage Layer (Tier 3):** Relational database management using **MySQL**, featuring optimized Stored Procedures for data retrieval and Triggers for automated calculations.

##  Tech Stack
- **Backend:** Python, Django
- **Frontend:** JavaScript, Bootstrap, CSS, HTML
- **Database:** MySQL (Relational Schema with 11 Entities)
- **Tools:** MySQL Stored Procedures, Database Triggers

##  Key Features
- **Automated Grading:** Integrated Database Triggers to automatically calculate Average IA marks and Final IA scores.
- **Role-Based Access Control (RBAC):** Secure authorization for Admin, Faculty, and Student dashboards via Django logic.
- **Attendance Management:** Precise tracking of student attendance percentages and session limits.
- **Faculty Dashboard:** Interface for faculty to edit marks, manage subjects, and export data to Excel.
- **Data Integrity:** Enforced through a complex relational schema consisting of 11 entities and 61 attributes.

##  My Contributions section in the SATS README to this:

- **Database Architect**: Engineered a complex relational schema with 11 entities and 61 attributes, ensuring 3rd Normal Form (3NF) compliance.

- **Backend Engineering**: Developed the integration layer between Django and MySQL, utilizing Stored Procedures to optimize query performance.

- **Business Logic Automation**: Authored SQL Triggers to automate real-time calculation of student grade averages (IA marks), reducing manual entry errors.
