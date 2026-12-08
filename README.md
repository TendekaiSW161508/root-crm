# root-crm
Nexus CRM is a light, open source CRM,  platform built for small teams. Centralize contacts, track deals through customizable pipelines, and automate follow-ups, replacing messy spreadsheets with a single source of truth. Ideal for a team of 5 to 9 members.
Team roles

1. Admin (Founder, Ops Lead, RevOps)
- Full system access and workspace configuration
- Manages user invites, role assignments, and account deactivation
- Configures pipeline stages, custom fields, and billing
- Can view, edit, reassign, delete, and bulk-export all records

2. Sales Manager (Head of Sales, Team Lead)
- Full visibility into all team members' deals, pipelines, and activity metrics
- Can reassign leads, companies, and deals across sales reps
- Can view and edit all records, but cannot manage billing or workspace settings

3. Sales Rep (Account Executive, BDR)
- Shared read access to all Companies and Contacts (prevents duplicate outreach)
- Full create/edit access to their own assigned Deals and Activities
- Can log notes, calls, emails, and tasks on any shared record
- Restricted from bulk-exporting data or deleting company records

4. Viewer / Collaborator (Customer Success, Finance, Delivery Lead)
- Read-only access to closed deals, company records, and activity timelines
- Cannot create, edit, or move deals in the pipeline

------------------------------------------------------------------------

CORE ENTITIES & KEY FIELDS

1. users (Team Members)
- id: UUID (Primary Key)
- full_name: String (Required)
- email: String (Unique, Required)
- role: Enum [admin, manager, rep, viewer]
- is_active: Boolean (Preserves historical records when a rep leaves)
- created_at: Timestamp

2. companies (Accounts / Organizations)
- id: UUID (Primary Key)
- name: String (Required)
- domain: String (Unique, Nullable - e.g., acme.com)
- industry: String (Nullable)
- size_tier: Enum [1-10, 11-50, 51-200, 200+]
- owner_id: Foreign Key -> users.id (Required)
- created_at: Timestamp
- updated_at: Timestamp

3. contacts (Individual People)
- id: UUID (Primary Key)
- company_id: Foreign Key -> companies.id (Nullable)
- owner_id: Foreign Key -> users.id (Required)
- first_name: String (Required)
- last_name: String (Required)
- email: String (Unique, Required)
- phone: String (Nullable)
- job_title: String (Nullable)
- lead_source: Enum [inbound, outbound, referral, event, partner]
- created_at: Timestamp
- updated_at: Timestamp

4. deals (Revenue Opportunities)
- id: UUID (Primary Key)
- title: String (Required - e.g., "Acme Corp - Annual Contract")
- company_id: Foreign Key -> companies.id (Required)
- primary_contact_id: Foreign Key -> contacts.id (Nullable)
- owner_id: Foreign Key -> users.id (Required)
- stage: Enum [new_lead, discovery, proposal_sent, negotiation, closed_won, closed_lost]
- amount: Decimal
- currency: String (Default: USD / EUR)
- expected_close_date: Date
- lost_reason: String (Nullable - required when stage is closed_lost)
- closed_at: Timestamp (Nullable)
- created_at: Timestamp
- updated_at: Timestamp

5. activities (Interactions & Follow-Up Tasks)
- id: UUID (Primary Key)
- type: Enum [note, email, call, meeting, task]
- subject: String (Required)
- description: Text (Nullable)
- due_date: Timestamp (Nullable - used for task reminders)
- is_completed: Boolean (Default: false)
- created_by_id: Foreign Key -> users.id (Required)
- company_id: Foreign Key -> companies.id (Nullable)
- contact_id: Foreign Key -> contacts.id (Nullable)
- deal_id: Foreign Key -> deals.id (Nullable)
- created_at: Timestamp

------------------------------------------------------------------------

KEY DATA RULES

- Cardinality: One Company can have many Contacts and many Deals.
- Cascading Timeline: Logging an Activity on a Deal automatically links the parent company_id and contact_id so full history appears on the Company profile.
- Mandatory Ownership: Every Company, Contact, and Deal requires an owner_id to prevent territory collisions and enable per-rep pipeline filtering.
