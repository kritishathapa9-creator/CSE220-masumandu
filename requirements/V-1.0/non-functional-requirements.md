# Document Title: Non-Functional Requirements Specification
# Document ID: DOC-02
# Version: 1.0
# Project: Masumandu E-Commerce Platform
# Author: Barshana Niraula
# Stakeholder: Product Owner (Kritisha Thapa)
# Reviewed By: Kritisha Thapa
# Approved By: Gaman Aryal
# Created On: 2026-12-03
# Last Updated: 2026-12-03
# Status: Approved
# Change Description: Initial NFR specification covering performance, security, usability, and availability.

| NFR ID | Category | Requirement Description | Target Metric |
| :--- | :--- | :--- | :--- |
| NFR-01 | Performance | Product search and filter queries shall return results quickly under normal load. | <= 2.0 seconds |
| NFR-02 | Security | All user passwords shall be hashed and all checkout traffic encrypted over HTTPS/TLS. | TLS 1.2+ / bcrypt |
| NFR-03 | Availability | The Masumandu storefront and checkout services shall remain accessible during peak hours. | 99.5% uptime |
| NFR-04 | Usability | The web interface shall be responsive across desktop and mobile screen viewports. | Mobile & Desktop |
| NFR-05 | Reliability | Database backups shall execute automatically every 24 hours with point-in-time recovery. | Daily backup |
