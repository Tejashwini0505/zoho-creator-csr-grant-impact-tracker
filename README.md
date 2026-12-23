CSR Grant & Impact Tracker (Zoho Creator Low-Code Application)

A full-stack, role-based Corporate Social Responsibility (CSR) Grant Management and Rupee-to-Impact Tracking System built on Zoho Creator, integrated with Zoho CRM and Zoho Flow, and verified with automated Playwright + Pytest end-to-end tests.
Demo Video: [Paste your 2–3 minute Loom / YouTube / Google Drive demo link here]

1. Problem Statement & Solution

NGOs managing corporate CSR funds often rely on disconnected spreadsheets, leading to delayed expense approvals, unclear fund utilization, and limited transparency for corporate donors.
CSR Grant & Impact Tracker solves this by connecting financial disbursements directly to measurable social outcomes (Evidence-Backed Rupee-to-Impact Trail):
• Real-Time Fund Governance: Automatically calculates grant utilization percentages and triggers low-balance alerts when remaining funds fall below 20%.
• Rupee-to-Impact Audit Trail: Links every expense directly to a project milestone and vendor bill, calculating an automated Evidence Completeness % score (0%, 50%, or 100%).
• Role-Based Security & Donor Portal: Isolates corporate donors to a dedicated portal showing only their company's grants, expenses, and milestone progress.
• Cross-App Ecosystem: Synchronizes corporate donors to Zoho CRM without duplicates and triggers automated approval notifications via Zoho Flow.

2. System Architecture & Integrations

Show Code
Download diagram SVG

3. Relational Database Schema (6 Connected Forms)


Form Name	Auto-Number ID	Key Fields & Data Types	Lookup Relationships
Donors
	Donor ID	Name (Mandatory), Company, Email	Parent table
Campaigns
	Campaign ID	Name (Mandatory), Target (Currency), Status (Planned, Active, Completed), Total Grants Received	Parent table
Grants
	Grant ID	Amount, Approved Expenses, Remaining Balance, Utilization %, Receipt Reference	Donor → Donors
Campaign → Campaigns
Expenses
	Expense ID	Category, Amount, Bill (File), Status (Pending, Approved, Rejected), Verification Status, Evidence Completeness %	Grant → Grants
Impact Milestone → Impact Milestones
Impact Milestones
	Milestone ID	Target (Number), Achieved (Number), Status (In Progress, Completed)	Campaign → Campaigns
Documents
	Document ID	Document Type (Invoice, Receipt, Utilization Certificate, Photo Proof), File	Expense → Expenses

3. Relational Database Schema (6 Connected Forms)Export to Sheets

4. Deluge Workflow Automations

1. Expense Submission & Governance (On Create):
	• Forces new expenses to Pending status, initializes the parent grant's Remaining Balance if unset, and alerts the finance administrator via email.
2. Automatic Fund Utilization & Low Balance Alert (On Edit when Status == "Approved"):
	• Aggregates all approved expenses for the parent grant and computes:
\(\text{Utilization\ \%}=\left(\frac{\text{Approved\ Expenses}}{\text{Grant\ Amount}}\right)\times 100\)
	• Deducts approved expenses from Remaining Balance and automatically dispatches a Low Balance Alert email to the NGO Admin if remaining funds drop below 20%.
3. Evidence-Backed Rupee-to-Impact Scoring (On Create / Edit):
	• Evaluates attached vendor bills (Bill) and linked project outcomes (Impact Milestone), assigning 100% completeness when both are present, 50% when one is present, and 0% when neither is provided.
4. Milestone Completion & Donor Notification (On Create / Edit when Status == "Completed"):
	• Queries all grants linked to the completed milestone's campaign, fetches each corporate donor's email, and dispatches a personalized progress report.
5. Sample Grant Acknowledgement (On Create on Grants):
	• Generates a unique Receipt Reference (REC-<ID>) and emails a clearly labeled Sample CSR Grant Acknowledgement (demonstration receipt only; non-80G) to the donor.

5. Role-Based Access Control (RBAC) & Customer Portal


Role / Permission Set	Forms Access	Reports & Dashboards Access	Data Isolation Rule
NGO Admin
	Full CRUD on all 6 forms	Full access to all 3 dashboards & reports	Unrestricted organization view
Finance Officer
	Add/View Expenses & Documents	View NGO Admin Dashboard, Fund Utilization Dashboard; Edit Expense Ledger	Restricted from modifying Donors or Grants
Corporate Donor Portal
	All admin forms hidden	View-only access to Corporate Donor Dashboard, Expense Ledger, Impact Tracker	Record-level filter: Grant.Donor.Email == zoho.loginuserid

5. Role-Based Access Control (RBAC) & Customer PortalExport to Sheets

6. Automated Testing (Playwright + Pytest + Faker)

End-to-end UI workflows are automated in Python using Playwright with synthetic Indian corporate donor data generated via Faker:
bash
# Install dependencies
py -m pip install playwright pytest-playwright faker

# Run automated browser tests using existing Chrome
py -m pytest tests/test_csr_tracker.py --browser-channel=chrome --headed -v
Use code with caution.
(Note: Authentication state zoho_auth.json is excluded from version control via .gitignore.)

7. Application Screenshots


NGO Admin Dashboard	Corporate Donor Portal (RBAC Restricted)	

7. Application ScreenshotsExport to Sheets

Fund Utilization Dashboard	Zoho CRM Deduplicated Donor Sync	

Table 4Export to Sheets

Tech Stack

• Low-Code Platform: Zoho Creator (Forms, Reports, Pages, Customer Portal, RBAC)
• Scripting & Automation: Zoho Deluge, Zoho Flow
• CRM Integration: Zoho CRM (OAuth 2.0 APIs)
• Automated Testing: Python, Playwright, Pytest, Faker