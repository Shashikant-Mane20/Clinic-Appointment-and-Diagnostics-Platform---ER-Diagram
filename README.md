# Clinic Appointment and Diagnostics Platform - ER Diagram

This project presents the Entity-Relationship (ER) diagram for a clinic management system that handles appointments, consultations, diagnostic tests, reports, and payments.

## 📌 Overview

The system is designed for a modern clinic where patients can book appointments with doctors, attend consultations, undergo diagnostic tests, and receive reports. The design ensures a clear separation between booking (appointments) and actual visits (consultations).

---

## 🧩 Entities Included

* **Patients** – Stores patient details
* **Doctors** – Stores doctor information and specialty
* **Appointments** – Handles booking between patients and doctors
* **Consultations** – Represents actual doctor visits after appointments
* **Tests** – Contains available diagnostic tests
* **Consultation_Tests** – Junction table to support multiple tests per consultation
* **Reports** – Stores test results linked to consultations
* **Payments** – Tracks payments related to appointments

---

## 🔗 Key Relationships

* A patient can book multiple appointments
* A doctor can handle multiple appointments
* One appointment may lead to one consultation
* One consultation can have multiple tests (handled via junction table)
* Each test can be used in multiple consultations
* Reports are generated for tests linked to consultations
* Payments are associated with appointments

---

## 🧠 Design Decisions

* **Appointments vs Consultations:**
  Appointments represent bookings, while consultations represent actual visits. Not all appointments result in consultations.

* **Test Handling:**
  Tests are linked to consultations instead of appointments, as they are prescribed during the visit.

* **Many-to-Many Relationship:**
  A junction table (`consultation_tests`) is used to handle multiple tests per consultation.

* **Normalized Structure:**
  Data is properly separated into entities to avoid redundancy and improve scalability.

---

## 🛠️ Tools Used

* Eraser (for ER diagram design)

---

## 📷 Output

The ER diagram is included in this repository as an image/PDF.

---

## 👨‍💻 Author

Shashikant Mane
