# Rental Agent (My NWTFI Portal)

A Windows app for NWTFI: sign in with Google or Microsoft, send New Hire and Invoice requests, and turn your files into dashboards and branded PDF reports.

**Sign in → pick the customer → open a portal → send a request or drop in a file**

## Download

👉 **[Download the latest version](../../releases/latest)**. Under **Assets**, click `RentalAgentSetup.exe`.

**Requirements:** Windows 10 or 11 (uses Microsoft Edge, which comes with Windows), and a Google or Microsoft (Outlook) email account.

## Install

1. Run `RentalAgentSetup.exe`.
2. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**. This appears because the app isn't code-signed; it's normal for small independent apps.
3. Click **Next → Install**. No administrator rights are needed.
4. Open **Rental Agent** from the Start menu or the desktop shortcut.

## Signing in

The app opens on the **My NWTFI Portal** sign-in page, with two buttons: **Sign in with Google** and **Sign in with Microsoft (Outlook)**.

- Click the one for your email account. A sign-in page opens in your browser: pick your account and allow the app to send email, then go back to the app. It opens your account by itself.
- There are no passwords to create or remember. The same sign-in is used to send the request forms.
- **Keep me signed in on this computer** (ticked by default): next time the app opens straight into your account and the customer you were working on, for 30 days or until you click **Sign out**. Untick it on a shared computer.
- Click your name in the top bar for your profile (name, job title, phone), **Switch customer**, **Check for updates** and **Sign out**.

### Company and customer accounts

| Account | Who | What they see |
|---|---|---|
| **Company** | Emails ending in **@nwtfi.com** | All 3 portals |
| **Customer** | Any other email | **Requesting Report** and **Financial Dashboard** only |

The **Operation & Monitoring** portal is internal and is hidden and blocked for customer accounts.

## Choosing a customer

After signing in, pick the **customer you're working on** (NWTFI to start). Switch any time with the customer button in the top bar. Switching clears whatever data was loaded.

- **Add a customer:** short name, full company name, email and contact number.
- **Profile** (on each customer card): company details, main contact, address and notes.
- **✕** removes a customer (click twice to confirm).

## The portals

| Portal | What's in it |
|---|---|
| **Operation & Monitoring** (company only) | Lead Generation, Sales Pipeline, Social Media & Marketing Performance, Short Term Rental Analysis · *coming: Operations Board (Trello), Live Marketing (HubSpot)* |
| **Requesting Report** | New Hire Request, Invoice Request, Payroll Dashboard |
| **Financial Dashboard** | P&L Variance Review · *more coming* |

For the dashboards: pick one, drop in your file, and it does the rest. **← Back** returns to the portal and clears what was loaded; nothing is saved. Each dashboard has **Download the template** on its upload page and **Print / Save as PDF** on the dashboard.

## Request forms

The **Requesting Report** portal has two forms, **New Hire Request** and **Invoice Request**. They open inside the app; **← Requesting Report** in the top bar takes you back. "About you" fills in from your profile, and you can add attachments (offer letter, receipts, claim documents, up to 20 MB together; 3 MB with a Microsoft account).

**New Hire Request, type of hire** (the details asked change with the choice):
- **Employee (W-2)**: always US. Asks for the Social Security Number.
- **Independent contractor (1099)**: always US. Asks for the SSN, and if they work through their own business, the business name and EIN.
- **International consultant**: outside the US. No SSN or EIN; name, address, country, and their company name if they work through one.

**Send request** sends it automatically from the account you signed in with:
- an email to the request inbox (**NWTFI.Global@nwtfi.com** by default), with the attachments; a copy is in your Sent folder;
- for new hires, a card in the **NWTFI HR & Payroll Onboarding** Trello board, in the **New Request** list, assigned to **Maya Dreij**, with the request details and attachments.

The confirmation screen shows what was sent. The app never stores email passwords.

## Short Term Rental Analysis

*Company accounts only.*

### 1. Upload the submissions file
Click **Launch dashboard**, then drop your file on the upload box or click **Choose File**.

- **CSV**, **Excel** or **PDF**. You can select or drop **several files at once**.
- A PDF must have real text (not a scanned image), with each label next to its answer, like the CSV template.
- A file can be **one property** (labels in column A, answers in column B, like the evaluation email) or **many properties** (one row each, column names in the first row).
- Labels are matched automatically (Property Type, Bedrooms, Bathrooms, Zip Code, Amenities, Email, and so on), even if they're spelled a bit differently.
- Not sure about the layout? Click **Download the CSV template** for one example property.
- Got new submissions later? Click **+ Add files** on the overview. A submission that's already loaded (same Submission ID) is updated, not duplicated.

If you upload **one property**, its report opens straight away. Several properties open the overview first.

### 2. The overview
- **KPI cards:** submissions, hot leads, pipeline revenue, average per property, average nightly rate, average lead score, local market coverage, and leads that need review.
- **Charts:** expected revenue by property, lead status, revenue range per property, and revenue by market.
- **All Submissions table:** search by name, ZIP, market or status. Click a row to open that property.

### 3. A property's evaluation
- **Property Summary:** a plain-English summary of revenue, pricing, a comparison with current income, notes, and suggested next steps.
- **KPI cards:** expected and optimized revenue, nightly rate, occupancy, owner net, lead score, market and confidence.
- **Key Numbers:** average monthly revenue and owner income, best and slowest month, break-even nights, nights needed to match today's income, revenue per bedroom, and nightly rate vs. the local market.
- **Owner & Contact:** name, email and phone with Copy buttons, timeline and submission details.
- **Lead Score Breakdown:** how many points the timeline, condition, rental rules, availability and revenue each scored.
- **How This Was Calculated:** step by step, with this property's real numbers.
- **Charts:** revenue by month, three scenarios, what shapes the nightly rate, and where each revenue dollar goes.
- **Month by Month** and **Scenario Breakdown** tables.
- **Submitted Answers:** exactly what the owner filled in.
- **⬇ Download PDF report** creates the branded report and opens it.

Use **⬇ Download all PDF reports** on the overview to make a report for every property at once.

### Lead status
| Status | Meaning |
|---|---|
| **HOT** | Score 70+, contact first |
| **WARM** | Score 45–69, follow up this week |
| **NURTURE** | Under 45, add to the follow-up list |
| **INVESTOR** | Mentions buying or investing |
| **Manual review** | Missing answers, or short-term rentals not allowed |

### How the estimate works
Short-term rental (Airbnb-style): guests pay per night. The app starts from the real local average price per night for that number of bedrooms (from the ZIP code), adjusts it for property type, bathrooms, size, amenities and condition, estimates how many nights get booked, then adds it up by month and year. What the owner earns today is shown only for comparison and does not change the estimate.

When a submission includes a **ZIP code**, the evaluation uses that area's short-term rental averages (AirDNA) and its busy season. ZIPs outside the built-in market list use U.S. averages, and the evaluation says so.

## Lead Generation

*Company accounts only.* One dashboard for the whole journey. Every contact is at one step:

| Step | Meaning |
|---|---|
| **Lead** | A request, form, call, email or referral came in. Stages: *New*, *Attempted Contact*. |
| **Active Lead** | They replied: Susan is in communication with them. Stages: *Contacted*, *Nurturing*, *Appointment Set*. |
| **Prospect** | They want to discuss a contract; handed to Kyle. Stages: *Meeting Scheduled*, *Needs Analysis*, *Proposal Sent*, *Negotiation*. |
| **Client** | The contract is signed. |
| **Closed** | No response after several tries, not interested, lost, or not a fit (with the reason). |

- **Tiles:** where every contact is now, how contacts move from step to step (each tile shows its own math), and outreach (emails, calls, follow-ups, replies).
- **Moving a contact:** use the button on its row (**→ Active Lead**, **→ Prospect**, **✓ Contract signed**) or open it and change Step / Stage. Click **⬇ Download updated file** to get your file back with the new statuses and dates.
- **HubSpot exports work as they are**, including the full "all contacts" export: *New / Open / Attempted to Contact* → Lead, *Connected / In Progress / Bad Timing* → Active Lead, *Open Deal* → Prospect, *Unqualified* → Closed, lifecycle *Customer* → Client.
- **Lead score (0–100)** when the file has none: lead source, timeline, estimated value, engagement (counts only when they reply) and contact details. Hot 70+, Warm 45–69, Cold under 45.
- **Needs Attention:** leads not contacted 2+ days after they came in, no reply after 5+ attempts, overdue follow-ups, no contact in 14+ days, passed close dates, prospects with no next step.

## Sales Pipeline

*Company accounts only.* Upload a CSV or Excel file with **one row per deal**. Columns are matched by name, so most CRM exports (HubSpot, Pipedrive, Salesforce, a spreadsheet) work as they are. Only **Stage** and **Value** plus a deal or contact name are required.

- **KPIs:** open pipeline, weighted forecast (value × chance of closing), won, win rate, average deal size, average days to close, closing this month, deals needing attention.
- **Charts:** pipeline by stage, weighted forecast by month, by sales rep, by lead source.
- **Needs Attention:** open deals with an overdue follow-up, no contact in 14+ days, a passed close date or no next step.
- When there's no Probability column, each stage gets a standard chance of closing: New Lead 10%, Contacted 20%, Qualified 35%, Proposal Sent 55%, Negotiation 75%.

## Social Media & Marketing Performance

*Company accounts only.* Upload one or more CSV or Excel exports (Meta Business Suite, Instagram, TikTok, LinkedIn, Google Ads, or your own sheet), with **one row per post, ad or day**. Any one metric column is enough; if there's no Platform column, the platform is taken from the file name (e.g. `instagram_export.csv`).

- **What Stands Out:** best platform, best post, best day to post, best content type, cheapest leads, return on ad spend, and the latest week or month vs. the one before.
- **KPIs, charts and tables:** reach, engagement, clicks, followers, ad spend, cost per lead, return on ad spend, platforms side by side, campaigns and top posts.
- Rows with spend are treated as **ads** and are left out of the engagement rate and "best post".

## Payroll Dashboard

Upload a CSV or Excel file with **one row per new hire**: Full Name (or First / Last Name), Position, Department, Manager, Start Date, Employment Type, Pay Rate, Pay Type (Salary / Hourly), Hours Per Week, Pay Frequency, Email, Phone, Location. Also **Hire Type** (*Internal* or *Managed* for a client), **Client Organization**, **Placement Fee**, and **National/International** with **Country**. Any other column answered **Yes / No / Pending / N/A or with a date** is treated as a checklist item (Offer Letter, Background Check, I-9, W-4, W-9, Direct Deposit, and so on).

- **Status:** Ready, In progress, or At risk (starts within 7 days with items missing).
- **Compliance alerts:** Form I-9 (Section 1 by the first day, Section 2 within 3 business days), Form W-4 before the first payroll, Form W-9 for contractors, Form W-8BEN for contractors outside the US.
- **Payroll:** yearly pay per person, monthly wages, and a yearly cost including 7.65% employer FICA and contractors. Managed hires are listed by client and left out of our payroll.
- Click a person to see their full checklist.

## P&L Variance Review

Upload either:
- a simple table: **Account, Category, Budget** (or **Prior Period**), **Actual**, Notes; or
- a **QuickBooks "Budget vs. Actuals"** report exported to CSV or Excel (section headings and total rows are handled automatically).

- **Summary in plain English:** net income vs. budget, revenue, costs and the biggest drivers.
- **Charts:** budget vs. actual, net income bridge, biggest variances.
- **Lines to explain:** off by at least $1,000 (or 0.5% of revenue) and 10%, or by 2% of revenue or more. Favorable means it helped profit.

If an admin has set a **Financial Dashboard link** in System Setup, **Open portal** opens that link; the built-in reports stay reachable under it.

## System Setup (admins only)

**⚙ Settings → System Setup** holds app-wide settings that only admins can see or change:
- **Request inboxes** for invoice and new hire requests (NWTFI.Global@nwtfi.com by default).
- **Shared folder** for invoices and monthly financial reports.
- **Financial Dashboard link**.
- **Admins**: admins can add more admins by email. You can't remove yourself.

## Dark mode

Open **⚙ Settings** (top right) and choose **Light** or **Dark**. The request forms follow it too. Your choice is remembered.

## Updates

Updates are automatic. The app checks for a new version when it opens and every few hours while it's open. It downloads in the background and, when you're on the home screen, the customer list or the sign-in page, installs it and reopens by itself after a 15-second countdown (click **Later** to skip it this time). It never interrupts a dashboard that has data loaded; use **Restart & update** in the top bar when you're done.

- **Check for updates:** in your profile or in **⚙ Settings**.
- **Turn automatic updates off:** **⚙ Settings → Update automatically**.
- Your account, customers and saved reports are kept.

## Where your files are

| What | Location |
|---|---|
| PDF reports and templates | `Documents\Rental Agent Reports` |
| Settings, accounts, customers and the email sign-in | `%APPDATA%\RentalAgent` |

## Privacy

The files you upload are read on your computer and are never sent anywhere. The app connects to the internet only to:
- sign you in with Google or Microsoft;
- send the request forms you submit (to the request inbox and, for new hires, the Trello board), from your own account;
- check for updates.

## Uninstall

**Settings → Apps → Installed apps → Rental Agent → Uninstall.** Your reports in `Documents\Rental Agent Reports` are not deleted.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Windows protected your PC" | Click **More info → Run anyway** |
| Microsoft sign-in says "Need admin approval" | Your company's Microsoft 365 admin has to approve the app once. Until then, use Google or a personal Outlook account |
| "Sign in with Google or Microsoft first" or "sign-in expired" when sending | Open **⚙ Settings → Email sending** and sign in again |
| "Couldn't find the form's columns" | Make sure the first row has the column names, or start from the template |
| A property shows "Manual review" | It's missing Property Type, Bedrooms or Email. Fill them in and upload again |
| The window didn't open | Make sure Microsoft Edge is installed (it comes with Windows), then open the app again |

© All rights reserved. This software is proprietary and may not be copied, modified, or redistributed without permission.
