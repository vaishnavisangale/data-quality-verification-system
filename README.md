# data-quality-verification-system

# Community-Verified Directory – Data Workflow Design

## Context
We are building a community-verified directory (similar to Practo, but for animals) covering:
- Vets
- Shelters / NGOs
- Feeders
- Boarding & trainers
- Groomers
- Pet shops

Most listings come from **unorganised local sources**, so the data is often **messy, incomplete, duplicated, or inconsistent**.

---

## Data Sources (Primary Layer)
Listings are collected from:
- Internet research (Google Maps, Instagram, Justdial, Facebook groups, websites)
- Community submissions (WhatsApp messages, forms, DMs, referrals)
- Existing partner network (rescuers, feeders, NGOs)
- Manual scraping by interns

---

# Q1: Tools & System Design for Community-Verified Directory

### Objective
Design an **accurate, scalable, and auditable** data pipeline for collecting, cleaning, verifying, and publishing listings — with minimal founder dependency.

---

## 1. Tool Stack & Usage
- **Google Forms / Airtable Forms** – data intake from interns & community
- **Google Sheets / Excel** – initial cleaning & manual review
- **SQL (BigQuery / MySQL)** – structured storage, validation rules, deduplication
- **Python** – data cleaning, fuzzy matching, phone/address normalization
- **Airtable / CRM** – verification workflow & status tracking
- **Power BI** – dashboards for quality, throughput, and backlog tracking

---

## 2. Data Pipeline Stages
1. **Submitted** – raw unverified data
2. **Needs Fix** – missing or inconsistent fields
3. **Ready for Verification** – cleaned and standardized
4. **Verified** – proof validated
5. **Published** – visible to users
6. **Rejected** – fake or unverifiable listings

Each stage change is logged for audit purposes.

---

## 3. Required Fields & Proof Standards
**Core Fields (All Categories):**
- Business name
- Category
- Address (city + locality mandatory)
- Phone number
- Source (Google, community, partner, etc.)

**Proof (any one mandatory):**
- Google Maps listing
- Active social media page
- Business registration / license
- On-ground photo or trusted community reference

---

## 4. Handling Unstructured Inputs
- WhatsApp screenshots → manual extraction
- Inconsistent phone formats → standardized using Python
- Partial addresses → geo-tagging + Google Maps validation
- Conflicting inputs → flagged for manual review

---

## 5. Dashboards & KPIs
- Listings per stage
- Verification turnaround time
- Rejection rate
- Duplicate detection rate
- Intern / verifier productivity
- Category-wise data quality score

---

# Q2: Red Flags, Verification & Duplicate Prevention

## 1. Key Red Flags
- Same phone number used for multiple businesses
- Business not found on Google Maps or social platforms
- Recently created social pages with no activity
- Refusal to share proof or location
- Frequent edits to name/address without explanation

---

## 2. Verification Checklist (Example: Vet Clinic)
- Clinic name & address match on Google Maps
- At least one valid proof:
  - Registration certificate
  - Clinic signage photo
  - Website or active Instagram/Facebook page
- Phone call confirmation
- Optional: community or NGO reference

---

## 3. Duplicate Detection Logic
- Exact phone number match
- Fuzzy name matching (e.g., “Happy Paws Vet” vs “Happy Paws Clinic”)
- Address similarity scoring
- Manual review for edge cases

---

## 4. Conflict Handling
If two listings have different details:
- Mark as **Needs Review**
- Contact business or trusted source
- Keep latest verified data
- Maintain change history

---

## 5. Audit Trail Design
For every listing change, store:
- Who verified it
- Date & time
- Proof type attached
- Fields changed
- Old vs new values

This ensures transparency and traceability.

---

## 6. Escalation Rules
- **Reject** – fake proof or unreachable business
- **Re-check** – partial or conflicting information
- **Publish with warning** – verified but limited proof

---

## Outcome
This system ensures:
- High data reliability despite messy sources
- Scalable verification with clear ownership
- Strong auditability and trust
- Reduced dependency on founders

Designed for real-world execution by interns, analysts, and verifiers.
