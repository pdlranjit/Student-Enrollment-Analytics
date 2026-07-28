# Student Enrollment Analytics Dashboard

## 📊 Project Overview

This project is a Student Enrollment Analytics Dashboard developed using **SQL and Microsoft Power BI**.

The purpose of this project is to analyze student enrollment data and provide meaningful insights into student enrollment patterns, course popularity, faculty-wise enrollment, and student demographics.

The project demonstrates the complete data analytics workflow:

**SQL Database → Data Modeling → Power BI → DAX Measures → Data Visualization → Business Insights**

---

## 🛠️ Tools & Technologies

- **SQL** – Database creation, data storage, and relational data management
- **Microsoft Power BI** – Interactive dashboard development
- **DAX** – KPI and analytical measure creation
- **Power BI Data Modeling** – Creating relationships between tables
- **Power BI Visualizations** – Charts, cards, and interactive reports

---

## 🗃️ Database Structure

The project contains three main relational tables:

### 1. Students

Contains information about students, including:

- Student ID
- Student Name
- Address
- Faculty
- Batch Number
- Graduation Year
- Phone Number

### 2. Courses

Contains information about available courses:

- Course ID
- Course Name
- Faculty
- Course Duration

### 3. Enrollments

Contains student course enrollment records:

- Enrollment ID
- Student ID
- Course ID
- Enrollment Date

---

## 🔗 Data Model

The Power BI data model follows a relational structure:

```text
Students (1) ───────── (*) Enrollments (*) ───────── (1) Courses