# Document Title: Functional Requirements Specification
# Document ID: DOC-01
# Version: 1.1
# Project: Masumandu E-Commerce Platform
# Author: Kritisha Thapa
# Stakeholder: Product Owner (Barshana Niraula)
# Reviewed By: Barshana Niraula
# Approved By: Gaman Aryal
# Created On: 2026-12-03
# Last Updated: 2026-12-10
# Status: Approved
# Change Description: Updated FR-01/FR-02 security specifications and added FR-13 for payment retry/fallback after SP-1 review.

| Req ID | User Story | Requirement Description | Priority | Sprint | Change Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FR-01 | US-01 | The system shall allow customers to register using name, email/phone, and bcrypt-hashed password. | High | SP-1 | Updated in V-1.1 |
| FR-02 | US-01 | The system shall authenticate registered users and lock after 5 failed attempts. | High | SP-1 | Updated in V-1.1 |
| FR-03 | US-02 | The system shall allow customers to update profile details and save multiple delivery addresses. | Medium | SP-2 | Unchanged |
| FR-04 | US-03 | The system shall allow users to search products by keyword and filter by category and price range. | High | SP-1 | Unchanged |
| FR-05 | US-04 | The system shall display product details including images, price, description, and stock status. | High | SP-1 | Unchanged |
| FR-06 | US-05 | The system shall allow sellers to add, edit, delete products, and update available stock counts. | High | SP-1 | Unchanged |
| FR-07 | US-06 | The system shall allow customers to add items to a shopping cart, update quantities, and remove items. | High | SP-1 | Unchanged |
| FR-08 | US-07 | The system shall validate cart stock at checkout and generate a unique order ID upon placement. | High | SP-2 | Unchanged |
| FR-09 | US-08 | The system shall support online payment integration and Cash on Delivery (COD) selection at checkout. | High | SP-2 | Unchanged |
| FR-10 | US-09 | The system shall allow customers to track real-time order statuses (Pending, Confirmed, Shipped, Delivered). | Medium | SP-2 | Unchanged |
| FR-11 | US-10 | The system shall send automated order confirmation and status update notifications to customers. | Medium | SP-2 | Unchanged |
| FR-12 | US-11, US-12 | The system shall allow verified buyers to rate/review products and allow admins to export sales/inventory reports. | Low | SP-2 | Unchanged |
| FR-13 | US-08 | The system shall allow customers to retry a failed online payment or switch to COD without losing cart items. | High | SP-2 | Added in V-1.1 |
