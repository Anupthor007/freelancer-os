# FreelancerOS Data Model

## Purpose

This document defines all the data (tables) that FreelancerOS stores.

---

# Table 1 — Leads

Purpose:

Stores every new enquiry received from potential clients.

Fields:

- Lead ID
- Name
- Email
- Phone
- Company
- Requirement
- Estimated Budget
- Priority
- Status
- Created Date

---

# Table 2 — Clients

Purpose:

Stores approved customers.

Fields:

- Client ID
- Name
- Company
- Email
- Phone
- Status
- Joined Date

---

# Table 3 — Projects

Purpose:

Tracks all active projects.

Fields:

- Project ID
- Client
- Project Name
- Description
- Budget
- Status
- Deadline

---

# Table 4 — Invoices

Purpose:

Tracks invoices.

Fields:

- Invoice ID
- Project
- Amount
- Due Date
- Payment Status

---

# Relationships

Lead

↓

Client

↓

Project

↓

Invoice