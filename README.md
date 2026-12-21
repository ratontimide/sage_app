# Prospector Desktop 
# Prospector

# Prospector — Product Overview & Pitch

## What is Prospector?

Prospector is a **desktop‑style B2B lead prospecting application** that bundles four core capabilities into a single, dark‑mode friendly interface:

| Feature | What it does | Why it matters |
|---------|--------------|----------------|
| **Lead discovery** | Search companies, capture contacts, and build research dossiers | Quickly surface high‑quality prospects without leaving the app |
| **Email verification** | Validate email addresses and phone numbers | Keeps your outreach clean, reduces bounce rates, and protects sender reputation |
| **Cold email automation** | Create, schedule, and send personalized email sequences | Automates repetitive outreach while maintaining a human touch |
| **CRM & campaign management** | Track interactions, manage contacts, and sync with external systems (e.g., Odoo) | Centralises data, avoids duplication, and gives a clear view of pipeline health |

> 💡 **Tip** – The built‑in AI assists with reply handling and appointment scheduling, freeing up your team to focus on closing deals.

---

## Target Users

| Persona | Pain Points | How Prospector Helps |
|---------|-------------|----------------------|
| **Sales Development Representatives (SDRs)** | Time‑consuming lead research, high bounce rates | One‑stop discovery, verification, and outreach workflow |
| **Outbound Marketers** | Fragmented tools, lack of analytics | Unified dashboard, campaign analytics, and AI‑powered content |
| **SMB Sales Teams** | Limited resources, need for automation | Lightweight CRM, automated warm‑up, and connector support |

---

## Problems Solved

1. **Fragmented Toolchain** – No single app for discovery, verification, outreach, and tracking.  
2. **Invalid Contacts** – High bounce rates damage deliverability.  
3. **Manual Outreach** – Sending emails one‑by‑one is slow and error‑prone.  
4. **Data Silos** – Leads stored in spreadsheets or separate CRMs.  

Prospector consolidates these steps, reducing manual effort and improving outreach quality.

---

## Platforms & Delivery

- **Desktop** – Windows & macOS (native Tauri package).  
- **Server‑side API** – Handles heavy lifting (verification, AI processing).  
- **Containerised Deployment** – Docker‑ready for internal servers or cloud hosting.  

> ⚠️ **Note** – Prospector is closed source; all source files are proprietary.

---

## End‑to‑End User Journey

1. **Onboarding**  
   - Guided tour of the *Prospect* window.  
   - Connect email accounts and set up API keys for connectors (Odoo, phone services).  

2. **Lead Discovery**  
   - Search by industry, company size, or keyword.  
   - Add contacts to a *Research Dossier* with notes and tags.  

3. **Verification**  
   - Run the *Job Queue* to validate emails and phone numbers.  
   - View status in the *Dashboard* (✓ Verified, ✗ Invalid, ⚠️ Unknown).  

4. **Campaign Creation**  
   - Design a cold‑email sequence (subject, body, timing).  
   - Attach AI‑generated replies and meeting links.  

5. **Execution & Tracking**  
   - Launch the campaign; Prospector handles warm‑up and sending.  
   - Monitor opens, clicks, and responses in real time.  

6. **CRM & Follow‑Up**  
   - Update contact status (Interested, Unresponsive, Closed).  
   - Sync updates back to Odoo or export CSV for external use.  

7. **Analytics & Reporting**  
   - Generate campaign reports (deliverability, engagement).  
   - Export insights for stakeholder meetings.  

> 💡 **Tip** – Use the *Export* feature to share lead lists with your marketing team or external partners.

---

## Value Proposition

| Benefit | Impact |
|---------|--------|
| **Higher Deliverability** | Verified contacts reduce bounce rates by up to 30 %. |
| **Time Savings** | Automation cuts outreach prep time by 70 %. |
| **Data Integrity** | Deduplication and sync prevent stale records. |
| **Scalable Outreach** | AI‑assisted content scales personalized messaging. |

---

## Mermaid Flowchart – Campaign Lifecycle

```mermaid
flowchart TD
    A[Start Campaign] --> B[Verify Leads]
    B --> C{All Verified?}
    C -- Yes --> D[Send Emails]
    C -- No --> E[Flag Invalid]
    D --> F[Track Engagement]
    F --> G{Response?}
    G -- Yes --> H[Schedule Meeting]
    G -- No --> I[Re‑engage Sequence]
    H --> J[Update CRM]
    I --> J
    J --> K[Generate Report]
```

---

## Quick Access (About Page)

| Item | What it Shows |
|------|---------------|
| **Version** | Current build number |
| **License** | Proprietary terms |
| **Developer Credits** | Core team |
| **System Info** | OS, CPU, memory |
| **Docs** | User guide, API reference |
| **Setup Guide** | Installation steps |
| **Data Folder** | Local storage path |
| **Portfolio** | Links to developer projects |

---

## Closing

Prospector delivers a **single, powerful desktop experience** that lets sales and marketing teams move from discovery to deal‑closing faster, with less friction and higher accuracy. Whether you’re an SDR hunting new prospects or a small business scaling outbound campaigns, Prospector turns complex workflows into a streamlined, AI‑enhanced journey.

## AI‑Powered Utilities  
Prospector bundles two AI assistants that lift the manual burden of research and outreach.  

| Utility | What It Does | Why It Matters | How It Works |
|---------|--------------|----------------|--------------|
| **Community‑Manager** | Scans social platforms, forums and industry groups to surface relevant prospects and trending topics. | Keeps outreach topical and reduces guesswork. | Uses natural‑language queries to pull posts, comments and user profiles, then ranks them by relevance score. |
| **Research Assistant** | Pulls company facts, revenue, tech stack and key decision‑makers from public sources. | Saves hours of data entry and improves list quality. | Executes web‑scraping pipelines, normalises data into a single schema, and stores it as a “dossier” for reuse. |

> 💡 Tip  
> Combine the Research Assistant with the **Bulk Import** feature to auto‑populate a new campaign with freshly gathered dossiers.

## Data Integrity & Compliance  
Maintaining clean, compliant data is a core pillar of Prospector.  

1. **Duplicate Removal** – Scans incoming lists for exact or fuzzy matches.  
2. **Blacklist Filtering** – Cross‑checks emails against a global blacklist and a user‑defined list.  
3. **Do‑Not‑Call Registry** – Stores phone numbers flagged for tele‑marketing restrictions.  
4. **GDPR & CCPA Labels** – Tags contacts with consent status and data‑processing rights.  

> ⚠️ Note  
> All data processing occurs locally; no personal data leaves the user’s machine unless explicitly exported.

## Team Collaboration & Hub  
Prospector supports multi‑user workflows through a lightweight hub.  

| Feature | Purpose | Workflow |
|---------|---------|----------|
| **Central Hub** | Acts as a shared repository for contacts, campaigns and tasks. | Agents push new leads; the hub syncs them to all connected desktops. |
| **Real‑Time Status** | Shows who is working on which lead and the current engagement stage. | A live dashboard updates every 30 seconds. |
| **Quota Management** | Enforces daily send limits per agent to avoid spam flags. | The hub tracks sent emails and blocks further sends once the quota is reached. |
| **Task Provenance** | Records the source and steps taken to enrich each contact. | Every action logs a timestamp and the tool used (e.g., Research Assistant). |

> 💡 Tip  
> Use the **Call Campaign** module to schedule follow‑up calls after a cold email opens; the hub will auto‑assign the next available agent.

## Integration Ecosystem  
Prospector can talk to external systems to keep data in sync.  

| System | Integration | Benefit |
|--------|-------------|---------|
| **Odoo ERP** | Two‑way sync of contacts and companies. | Keeps the sales pipeline up to date without manual exports. |
| **SMTP Providers** | Optional SMTP testing and configuration. | Ensures deliverability before launching a campaign. |
| **Public Lead Forms** | Capture inbound leads directly into Prospector. | Eliminates the need for a separate CRM for inbound traffic. |

> ⚠️ Note  
> All integrations are optional; the core app works perfectly offline.

## Security & Privacy  
Prospector is built with a zero‑trust mindset.  

- **Local Encryption** – All contact data is encrypted at rest with AES‑256.  
- **Sandboxed Modules** – AI utilities run in isolated processes to prevent data leakage.  
- **Audit Trail** – Every import, verification or email send is logged with user ID and timestamp.  
- **No Cloud Storage** – The application never uploads data to a remote server unless the user explicitly exports it.

## Performance & Scalability  
Designed for high‑volume prospecting on a single desktop.  

| Metric | Target | How It’s Achieved |
|--------|--------|-------------------|
| **Verification Speed** | 1,000 emails/min | Parallel API calls with rate‑limit handling. |
| **Campaign Queue** | 10,000 emails | Background worker pool with priority scheduling. |
| **Memory Footprint** | < 2 GB | In‑memory caching of active dossiers only. |

> 💡 Tip  
> Enable **Background Jobs** to run verification while you work on other tasks; the UI remains responsive.

## User Interface Highlights  
Prospector’s UI is intentionally minimal yet powerful.  

- **Dashboard** – One‑click access to campaigns, contacts, and analytics.  
- **Drag‑and‑Drop Import** – Drop CSVs or URLs directly into the “Import” pane.  
- **Inline Editing** – Modify a contact’s details without leaving the list view.  
- **Smart Filters** – Combine multiple criteria (industry, revenue, email status) in a single query.  
- **Export Wizard** – Choose format (CSV, XLSX, JSON) and apply post‑processing rules before download.  

> ⚠️ Note  
> The interface adapts to both Windows and macOS native look‑and‑feel while preserving feature parity.

## Mermaid Flowchart – Campaign Lifecycle  
```mermaid
flowchart TD
    A[Start Campaign] --> B[Import Leads]
    B --> C[Enrich & Verify]
    C --> D{Email Valid?}
    D -->|Yes| E[Add to Send Queue]
    D -->|No| F[Mark as Invalid]
    E --> G[Send Cold Email]
    G --> H{Open/Reply?}
    H -->|Open| I[Schedule Call]
    H -->|Reply| J[Move to Nurture]
    H -->|Bounce| F
    I --> K[Log Call]
    J --> L[Track Engagement]
    L --> M[Close Deal]
```

> 💡 Tip  
> Use the **Campaign Analytics** panel to spot bottlenecks—e.g., a high bounce rate may indicate a need to refresh your verification source.

### Hub Architecture & Agent Coordination  

Prospector uses a **hub‑based architecture** that links individual sales agents to a central administrator workstation.  

| Component | Role | Why it matters |
|-----------|------|----------------|
| **Administrator Hub** | Holds the master contact pool, blacklists, and campaign templates. | Guarantees a single source of truth, preventing duplicate outreach and ensuring compliance with opt‑out lists. |
| **Agent Workstations** | Run locally on each sales rep’s desktop, pulling leads from the hub. | Allows reps to work offline while staying synchronized with the central data store. |
| **Sync Engine** | Periodically pushes updates (new leads, status changes, blacklist entries) from agents to the hub and vice‑versa. | Keeps every user on the same page without manual imports/exports. |

> 💡 **Tip** – Enable “Auto‑Sync” in the Settings panel to have the hub reconcile changes every 5 minutes, reducing the risk of stale data during high‑velocity campaigns.  

#### How the hub prevents duplicate prospect pools  

1. **Lead Ingestion** – When an agent imports a new list, the sync engine hashes each email address.  
2. **Deduplication Check** – The hub compares the hash against its master list.  
3. **Conflict Resolution** – If a match is found, the lead is flagged as *already assigned* and the agent receives a real‑time notification.  
4. **Assignment** – Unmatched leads are added to the hub and automatically distributed to the next available agent based on workload balancing rules.  

```mermaid
flowchart TD
    A[Agent imports leads] --> B[Hash emails]
    B --> C{Duplicate?}
    C -- Yes --> D[Notify agent & skip]
    C -- No --> E[Add to hub pool]
    E --> F[Distribute to agents]
    F --> G[Start outreach]
```  

---

### Data Sources & Enrichment  

Prospector aggregates prospect data from a **wide range of public and commercial sources**, enriching each contact with verified identifiers and contextual signals.  

| Source | Type of Data | Visual Cue in UI |
|--------|--------------|------------------|
| OpenStreetMap | Company address & geo‑coordinates | Map pin icon |
| Wikidata | Entity descriptions, industry tags | “W” logo |
| GLEIF | Legal Entity Identifier (LEI) | LEI badge |
| Companies House (UK) | Registration number, filing history | UK flag |
| INSEE (France) | SIREN/SIRET numbers | French flag |
| LinkedIn | Job title, seniority, network size | LinkedIn logo |
| GitHub | Tech stack, repository activity | Octocat icon |
| News Feeds | Recent press releases, funding rounds | Newspaper icon |

> ⚠️ **Note** – Data is refreshed on demand; heavy‑weight sources (e.g., LinkedIn) are cached for 24 hours to respect rate limits and keep the UI snappy.  

**Use case:** A sales rep targeting fintech startups can filter leads by *LEI* (GLEIF) and *recent funding* (News Feed), then see the company’s headquarters on a map (OpenStreetMap) – all within a single view.  

---

### License & Payment Flow  

Prospector is sold via a **lifetime administrator license** payable in Ethereum. The activation experience is built into the desktop client.  

| Step | UI Element | What the user does |
|------|------------|--------------------|
| 1 | **Payment Screen** – QR code + MetaMask address | Scan with MetaMask or copy the address & amount. |
| 2 | **Amount Box** – Monospaced font, copy button | Click **Copy** to paste the exact ETH amount into the wallet. |
| 3 | **Status Panel** – Spinner while awaiting confirmation | The app shows a loading spinner until the blockchain transaction is detected. |
| 4 | **Confirmation Panel** – Check icon, activation key in monospaced box | Once confirmed, the key appears with a **Copy** button and a primary **Open Prospector** button. |
| 5 | **Error Handling** – Rounded warning box | If activation fails or the key expires after 7 days, an error message is displayed with a **Retry** button. |

> 💡 **Tip** – Keep MetaMask connected to the Ethereum mainnet and ensure sufficient gas fees to avoid delayed confirmations.  

The license screen adapts to the order state:  

- **No order** – Centered *Retry* button with a refresh icon.  
- **Pending order** – QR code + payment details grid (`md:grid-cols-[240px_1fr]`).  
- **Expired order** – Refresh button to re‑initiate payment.  

All visual cues (icons sized 32 px for status, 15 px for actions) follow the same color semantics: `text-ok` for success, default gray for neutral states.  

---

### UI Component Library & Design System  

Prospector ships with a **reusable UI component set** that ensures consistency across the application and speeds up future mock‑up creation.  

| Component | Description | Typical Use |
|-----------|-------------|-------------|
| **Filter Chips** | Removable tags with source icons | Refine large lead lists by industry, location, or source. |
| **Dropdown Menus** | Styled with `btn btn-primary` for primary actions | Select campaign templates, assign agents, or choose email domains. |
| **Search Box** | Integrated debounce logic | Quickly locate contacts by name, email, or company. |
| **Spinner** | Central loading indicator | Show progress during data fetches or license activation. |
| **CryptoOrbit Icon** | Animated cryptocurrency symbol | Display next to payment details on the license screen. |
| **Button Variants** | Primary (`btn btn-primary`), secondary, disabled states | Trigger actions like *Send Campaign*, *Verify Email*, or *Export CSV*. |

Typography follows a clear hierarchy:  

- **Large heading** – `text-xl` for section titles.  
- **Medium heading** – `text-lg` for subsections.  
- **Small text** – `text-sm` with muted color for secondary information (e.g., source labels).  

Monospaced fonts are reserved for technical strings such as **activation keys** and **ETH amounts**, improving readability and copy‑ability.  

---

### Responsive Layout & State Persistence  

Even though Prospector is a desktop‑only app, it embraces **responsive design principles** to accommodate varying window sizes and high‑DPI displays.  

- **Flex containers** manage header alignment, ensuring the logo, title, and user avatar stay on a single line.  
- **Grid layout** (`md:grid-cols-[240px_1fr]`) splits the license screen into a QR code column and a payment‑details column, automatically stacking on narrower windows.  
- **Sidebar state** is persisted in `localStorage` under a constant key, so the open/closed preference survives restarts and OS‑level theme changes.  

> ⚠️ **Note** – If the user clears browser‑like storage, the sidebar will revert to its default (closed) state on the next launch.  

---  

These sections flesh out the core technical and experiential pillars of Prospector, giving developers and designers a concrete foundation for mockups, documentation, and future feature extensions.

## License Purchase Flow

1. **Purchase Initiation**  
   - The user selects a license tier on the Prospector web portal.  
   - The backend generates a unique order ID and calculates the exact ETH amount required.

2. **Payment URL & QR Code**  
   - A payment URL is returned to the front‑end.  
   - The URL is rendered as a QR code using **QRCodeSVG**.  
   - The QR code encodes the Ethereum address and the exact amount, ready for scanning with MetaMask.

3. **MetaMask Interaction**  
   - The user scans the QR code with MetaMask on their mobile device.  
   - MetaMask presents the transaction details (address, amount, gas fee).  
   - The user confirms and sends the transaction.

4. **Blockchain Confirmation**  
   - The transaction is broadcast to the Ethereum network.  
   - The user waits for the required number of confirmations (typically 3–6 blocks).  

5. **Server‑Side Verification**  
   - The backend polls the Ethereum blockchain for the transaction hash.  
   - Once confirmed, the server marks the order as paid and generates an **activation key**.

6. **Activation Key Display**  
   - The front‑end fetches the activation key and displays it on the license screen.  
   - The key is shown in a read‑only field with a **copy-to-clipboard** button.

> 💡 Tip  
> Keep the user informed during each step with real‑time status updates (e.g., “Transaction pending”, “Confirming on chain”, “License activated”).

---

## Payment Confirmation Process

| State | UI Feedback | Action |
|-------|-------------|--------|
| **Pending** | QR code + “Waiting for payment” message | User scans QR code with MetaMask |
| **Confirmed** | Activation key displayed + “License activated” banner | User copies key and starts using Prospector |
| **Expired** | “License expired” banner + “Generate new order” button | User initiates a new purchase |

- If the transaction is not detected within a configurable timeout, the license screen automatically switches to the **expired** state.  
- The “Generate new order” button triggers a fresh payment URL and QR code, restarting the flow.

---

## Front‑End Architecture

- **Framework**: React (functional components, hooks).  
- **State Management**: `useState`, `useEffect`, and custom hooks for polling the backend.  
- **Iconography**: SVG components for all icons (copy, check, spinner).  
- **QR Code**: `QRCodeSVG` component renders the payment QR code.  
- **Favicon Retrieval**: `https://www.google.com/s2/favicons?domain=…` fetches source logos for each prospect.  

The license component is a self‑contained module that:

1. Shows the QR code and payment details.  
2. Polls the backend every 5 seconds for payment status.  
3. Displays a spinner while waiting for the activation key.  
4. Provides a copy button that shows a check icon upon success.

---

## Activation Key Handling

- The activation key is a cryptographically signed string issued by the server.  
- It is displayed in a read‑only input field.  
- The copy button uses the Clipboard API; on success, a green check icon replaces the copy icon for 2 seconds.  
- If the key is not yet available, a spinner is shown in place of the key field.

> ⚠️ Note  
> The activation key is only generated after blockchain confirmation; attempting to copy before availability yields no action.

---

## Server‑Side Verification

- **Endpoint**: `/api/verify-transaction` receives the order ID and transaction hash.  
- **Blockchain Interaction**: Uses an Ethereum node provider (e.g., Infura) to check transaction status.  
- **Key Generation**: Upon confirmation, the server creates a JWT‑style activation key tied to the order ID.  
- **Response**: Returns `{ status: "confirmed", activationKey: "..." }` or `{ status: "pending" }`.  

The server also handles:

- **Order Expiry**: Orders older than the configured timeout are marked expired.  
- **Retry Logic**: If the user initiates a new order, the previous order is invalidated.

---

## Clipboard Interaction

- The copy button triggers `navigator.clipboard.writeText(activationKey)`.  
- A `useEffect` hook listens for the promise resolution to toggle the check icon.  
- Accessibility: The button has `aria-label="Copy activation key"` and is focusable via keyboard.

---

## Responsive Layout & State Persistence

- The license screen is fully responsive: on mobile, the QR code scales to fit the viewport, and the activation key field expands to full width.  
- State persistence is achieved via `localStorage`: the current order ID and payment status survive page reloads until the license is activated or expired.

---


---

# Prospector — Major Features  

Below is a **module‑by‑module** breakdown of what each functional area does, why it matters to B2B lead‑prospecting teams, and how it works in practice. A feature‑matrix table at the end gives a quick reference for cross‑module capabilities.

---  

## ## Account  
**What** – Central hub for user profile, subscription tier, and personal preferences.  
**Why** – Keeps licensing, access rights, and personal settings in one place, simplifying onboarding and compliance.  
**How** –  
1. User creates a **free account**.  
2. License status is fetched from `/api/licence/status` and displayed as *Administrator*, *Agent*, or *3‑day trial*.  
3. OS detection helper tags the client as **Windows**, **macOS**, or **Linux** for platform‑specific hints.  

---  

## ## Activity  
**What** – Real‑time log of email and call interactions, including warm‑up metrics.  
**Why** – Allows sales reps to gauge engagement quality and adjust outreach cadence.  
**How** –  
- System polls backend every **5 s** (device/overview) and **30 s** (statistics).  
- Displays metrics such as **% of warmups opened**, **% marked important**, **% saved from spam**.  
- Parallel email threads are shown with cumulative stats; each thread can be **folded/expanded**.  

---  

## ## Admin  
**What** – Control panel for supervisors to monitor agents, prospect pools, and batch distribution.  
**Why** – Ensures operational visibility, compliance, and quick issue resolution.  
**How** –  
| Feature | Description |
|---|---|
| **Network supervision** | Shows online agents, free‑prospect pool size, email/call stats. |
| **Agent keys & devices** | View, revoke, or re‑assign keys; reload data on demand. |
| **Batch management** | Create, revoke, or re‑assign distribution batches; see audit log. |
| **Goal bars & sparklines** | Visual targets for emails sent, replies, calls, meetings booked, etc. |
| **Polling cadence** | 5 s for device/overview, 30 s for stats to keep UI fresh. |

---  

## ## Ai Assist  
**What** – AI‑driven suggestions for email subjects, body copy, and objection handling.  
**Why** – Cuts drafting time and improves response rates by leveraging language models.  
**How** –  
- Generates drafts with placeholders (e.g., **“À préciser”** for unknown fields).  
- Replaces missing first names with **“you”** to keep tone friendly.  
- AI rules can be defined for automatic replies or objection handling in sequences.  

---  

## ## App Settings  
**What** – Global configuration panel (e.g., default country for phone numbers, attachment limits).  
**Why** – Guarantees consistent data handling across the team.  
**How** –  
- Set **default country**; missing country codes are auto‑filled during contact import.  
- Define **bulk attachment limits**: up to **10 MB each**, **15 MB total**; choose to attach to **all emails** in a sequence or **only the first**.  

---  

## ## Blacklist  
**What** – Central exclusion list for email addresses or whole domains.  
**Why** – Prevents sending to invalid or unwanted contacts, protecting sender reputation.  
**How** –  

```mermaid
flowchart TD
    A[User opens Blacklist] --> B[Add entry (email/domain + optional reason)]
    B --> C{Is entry auto‑generated?}
    C -->|Yes| D[Reason set to "auto:invalid"]
    C -->|No| E[User‑provided reason]
    D & E --> F[Entry stored]
    F --> G[Filter by type (email/domain)]
    G --> H[Search with 350 ms debounce]
    H --> I[Paginate (50 items per page)]
```

- Entries can be filtered by **type** and searched with a **350 ms debounce**.  
- Pagination is fixed at **50 items** per page.  

---  

## ## Call Ai  
**What** – AI‑assisted call scripting and response suggestions.  
**Why** – Helps agents handle objections and stay on message during live calls.  
**How** – AI generates real‑time prompts based on prospect data and previous interactions.  

---  

## ## Callcenter  
**What** – Dashboard for managing outbound call campaigns.  
**Why** – Provides visibility into call volume, success rates, and agent performance.  
**How** – Integrated with **Phones** module to dial numbers; metrics feed into **Stats**.  

---  

## ## Calllist  
**What** – List of phone numbers queued for dialing.  
**Why** – Organizes outreach priorities and ensures no lead is missed.  
**How** – Numbers are imported (CSV/Excel/TXT) and validated/scored (0‑100 reliability).  

---  

## ## Campaigns  
**What** – Container for email and call sequences targeting a specific audience.  
**Why** – Enables systematic, repeatable outreach with tracking.  
**How** –  
1. Choose **leads** (imported or from **Search**).  
2. Write **emails** (AI drafts optional).  
3. Select **sending mailbox** (Gmail, Microsoft 365/Outlook, etc.).  
4. Set **schedule** and **AI rules** for follow‑ups.  
5. Launch; **Activity** tracks opens, clicks, replies.  

---  

## ## Catalog  
**What** – Repository of pre‑built email templates, subject lines, and call scripts.  
**Why** – Speeds up campaign creation and ensures brand consistency.  

---  

## ## Companies  
**What** – Database of target companies with enriched data.  
**Why** – Provides context (size, industry) for personalized outreach.  
**How** – Enriched via **Enrich** module; unverified data is auto‑removed from the knowledge base.  

---  

## ## Contacts  
**What** – Individual prospect records linked to companies.  
**Why** – Centralizes phone, email, and social details for each decision‑maker.  
**How** –  
- Imported via CSV/Excel/TXT (must include a phone column).  
- Numbers are **validated, formatted, and scored**.  

---  

## ## Enrich  
**What** – Data enrichment engine that pulls additional fields (e.g., LinkedIn, revenue).  
**Why** – Improves prospect quality and personalization potential.  
**How** – Runs after import; unverified fields are stripped from the knowledge‑base view.  

---  

## ## Exports  
**What** – Export tool for pulling data out of Prospector.  
**Why** – Allows downstream analysis or hand‑off to other CRMs.  
**How** – Supports **Excel** files for:  
- Companies  
- Valid prospects  
- Full search results  

---  

## ## Files  
**What** – Attachment manager for email sequences.  
**Why** – Keeps relevant documents (brochures, PDFs) handy.  
**How** – Bulk attach up to **10 MB each**, **15 MB total**; choose attachment scope (all emails vs. first only).  

---  

## ## Hub & Hub Local  
**What** – Centralized view of all active leads, campaigns, and statistics.  
**Why** – Gives a single pane of glass for daily operations.  
**How** –  
- **Hub** aggregates cloud‑synced data.  
- **Hub Local** caches recent activity for offline access.  

---  

## ## Leads  
**What** – Master list of prospects awaiting qualification.  
**Why** – Serves as the entry point for verification, enrichment, and campaign assignment.  

---  

## ## Licence  
**What** – Displays current licensing information.  
**Why** – Ensures users are aware of feature limits (e.g., trial vs. full).  

---  

## ## Logs  
**What** – Detailed audit trail of system actions (imports, verifications, batch runs).  
**Why** – Supports compliance and troubleshooting.  

---  

## ## Mail  
**What** – Integrated email client with mailbox syncing.  
**Why** – Enables sending and receiving without leaving the app.  
**How** –  
- Connect Gmail, Microsoft 365/Outlook, or other providers.  
- Send emails from the connected mailbox.  
- Read replies directly inside Prospector.  

---  

## ## Odoo  
**What** – Connector to the Odoo ERP/CRM system.  
**Why** – Allows seamless data flow between Prospector and existing business processes.  

---  

## ## Onboarding  
**What** – Guided setup wizard for new users.  
**Why** – Reduces time‑to‑value by walking users through import, verification, and first campaign creation.  

---  

## ## Phones  
**What** – Telephony integration for dialing and call logging.  
**Why** – Centralizes voice outreach alongside email.  

---  

## ## Research  
**What** – Quick‑look tool for gathering public data on a prospect.  
**Why** – Helps enrich records before committing to a campaign.  

---  

## ## Search  
**What** – Powerful filter engine to locate leads by region, industry, or custom tags.  
**Why** – Saves time when building targeted lists.  
**How** – Shortcut buttons add whole regions instantly (West Africa, Central Africa, Maghreb, Europe).  

---  

## ## Stats  
**What** – Visual analytics dashboard (goal bars, sparklines).  
**Why** – Shows performance against KPIs at a glance.  

---  

## ## Tracking  
**What** – Real‑time monitoring of email opens, clicks, and replies.  
**Why** – Enables data‑driven adjustments to sequences.  

---  

## ## Verify  
**What** – Bulk email verification engine.  
**Why** – Improves deliverability and protects sender reputation.  
**How** –  
1. Import leads (CSV/Excel/TXT).  
2. System validates each email, scores reliability, and auto‑adds invalid addresses to **Blacklist** with reason **“auto:invalid”**.  

---  

# Feature Matrix  

| Module | Core Capability | Key Benefits | Notable Interactions |
|---|---|---|---|
| **Account** | User profile & licence display | Centralized access control | Feeds **Admin** (role‑based views) |
| **Activity** | Live log of emails/calls | Immediate insight into engagement | Consumes data from **Mail**, **Callcenter**, **Tracking** |
| **Admin** | Supervision, batch & agent management | Operational oversight | Controls **Leads**, **Prospect pools**, **Blacklist** |
| **Ai Assist** | Draft generation, subject suggestions | Faster, higher‑quality copy | Works with **Mail**, **Campaigns** |
| **App Settings** | Global defaults (country, attachment limits) | Consistent data handling | Affects **Import**, **Files**, **Verify** |
| **Blacklist** | Exclusion list (email/domain) | Protects reputation | Auto‑populated by **Verify** |
| **Call Ai** | Real‑time script suggestions | Better call outcomes | Integrated with **Phones**, **Callcenter** |
| **Callcenter** | Call campaign dashboard | Visibility on voice outreach | Pulls numbers from **Calllist** |
| **Calllist** | Queued phone numbers | Organized dialing | Populated via **Import** |
| **Campaigns** | Email/Call sequence builder | Structured outreach | Uses **Mail**, **Ai Assist**, **Tracking** |
| **Catalog** | Template library | Consistency & speed | Selected in **Campaigns** |
| **Companies** | Enriched company records | Contextual personalization | Enriched via **Enrich** |
| **Contacts** | Individual prospect data | Targeted communication | Imported & scored in **Verify** |
| **Enrich** | Data augmentation | Higher prospect quality | Feeds **Companies**, **Contacts**, **Knowledge‑base** |
| **Exports** | Excel export of data | Easy hand‑off | Can export from **Search**, **Companies**, **Leads** |
| **Files** | Attachment manager | Centralized docs | Linked to **Mail** sequences |
| **Hub / Hub Local** | Unified dashboard | Single pane of glass | Aggregates **Activity**, **Stats**, **Leads** |
| **Leads** | Prospect pool awaiting action | Central entry point | Processed by **Verify**, **Enrich**, **Campaigns** |
| **Licence** | License status display | Transparency on limits | Shown in **Account** |
| **Logs** | Audit trail | Compliance & debugging | Captures actions from all modules |
| **Mail** | Integrated email client | Seamless send/receive | Connects to Gmail, Outlook, etc. |
| **Odoo** | ERP/CRM connector | Workflow integration | Syncs **Leads**, **Companies**, **Contacts** |
| **Onboarding** | Setup wizard | Faster adoption | Guides through **Import**, **Verify**, **Campaigns** |
| **Phones** | Telephony integration | Unified voice & email | Works with **Callcenter**, **Call Ai** |
| **Research** | Quick data fetch | Informed enrichment | Feeds **Enrich** |
| **Search** | Advanced filtering | Precise list building | Shortcut region buttons |
| **Stats** | KPI visualisation | Performance tracking | Pulls from **Activity**, **Tracking** |
| **Tracking** | Open/click/reply monitoring | Data‑driven optimization | Updates **Campaigns** status |
| **Verify** | Bulk email validation | Higher deliverability | Updates **Blacklist**, scores contacts |

---  

> 💡 **Tip** – Use the **shortcut region buttons** in **Search** to instantly populate a list with all prospects from a target geography, then run **Verify** to clean the phone numbers before launching a **Calllist** campaign.  

> ⚠️ **Note** – All bulk operations (e.g., import, verification, attachment upload) require confirmation via the **“Number to process”** field and a final user confirmation step to prevent accidental mass actions.

## Brand Kit  

| Feature | What it does | Why it matters | How it works |
|---|---|---|---|
| **Tone‑of‑voice editor** | A rich‑text field where users define the brand’s voice (e.g., “professional”, “friendly”). | Guarantees every outbound email or call script sounds consistent, reinforcing brand identity and increasing response rates. | The editor stores the selected style in the brand profile. When AI‑assist generates copy, it reads this value and biases the language model accordingly. |
| **Writing rules editor** | A checklist of do‑/don’t‑write guidelines (e.g., “avoid all‑caps”, “use first‑name”). | Prevents accidental tone slips and legal missteps, especially in regulated B2B sectors. | Rules are saved as key‑value pairs. The AI parser validates generated text against them and highlights violations before the user sends the message. |
| **FAQ / Objection pairs** | Card‑based UI where each card holds a **question** input, an **answer** textarea, and a **delete** button. | Gives sales agents ready‑made rebuttals, shortening call time and improving conversion. | • Empty state shows a “Suggestion IA” button. <br>• Clicking it triggers an AI call that returns a suggested Q&A block. <br>• The result is auto‑filled into a new card, which the user can edit and save. |
| **AI‑generated suggestions** | One‑click generation of tone, rules, offers, target personas, FAQs, and objections. | Accelerates onboarding of new brands and reduces manual copywriting effort. | The UI sends the current brand name & website to the AI service; the response is parsed by a custom serializer that splits the text into the appropriate fields (e.g., offers → list, FAQs → card array). |
| **Custom parser/serializer** | Transforms raw AI text into structured JSON for the UI and vice‑versa. | Guarantees that AI output fits the exact schema expected by the app, avoiding malformed data. | When the user clicks “Save”, the serializer converts the UI state into a payload; when AI returns a block, the parser extracts headings and bullet points into the corresponding editors. |

> 💡 **Tip** – After editing a FAQ card, press **Enter** to add a new line without leaving the card; the UI automatically creates a fresh empty card below.

> ⚠️ **Note** – Removing a blacklist entry (see *Blacklist* module) automatically marks the linked contacts as **“non vérifié”**, allowing them to be re‑processed by the verification pipeline.

---

## Call Campaigns  

### Core concepts  

| Concept | What it is | Why it matters | How it works |
|---|---|---|---|
| **Campaign status badges** | Colored tags: *draft* (muted), *active* (ok), *paused* (warn), *completed* (info). | Instantly tells agents whether a campaign can be edited, is running, or is finished. | The UI reads the `status` field from the campaign object and applies the corresponding CSS class. |
| **Lead status badges** | Badges such as “À appeler”, “Intéressé”, “Gagné”, “Refus” with distinct colors and a circular progress ring. | Enables quick visual triage of leads during a call session. | Each lead stores a `leadStatus` enum; the component renders the badge and updates the ring based on the proportion of leads in that status. |
| **Real‑time desk view** | A live queue showing the next number to dial, with auto‑refresh of statistics after each call. | Reduces idle time for agents and keeps the dashboard in sync with the backend. | The desk polls the server every **6 seconds** for queue updates and statistics, then re‑renders the list and progress bars. |
| **Polling for campaign stats** | Automatic fetch of aggregated results (total leads, pending, callbacks, interested, won) every **8 seconds** on the list page, and every **6 seconds** on the detail view. | Guarantees that managers see up‑to‑date KPIs without manual refresh. | A `setInterval` triggers a GET request; the response updates the statistics tab and the progress bar that shows overall completion percentage. |
| **Retry & Do‑Not‑Call handling** | Settings for *max call attempts*, *retry delay* (minutes), and an option to add a refusal to a Do‑Not‑Call list. | Improves compliance and prevents wasted outreach on uninterested numbers. | When a call ends with a “refusal” flag, the backend checks the campaign’s `addToDNC` flag and, if true, inserts the number into the global blacklist. |

### Typical workflow  

```mermaid
flowchart TD
    A[Open Call Campaigns list] --> B{Any campaigns?}
    B -- No --> C[Show empty‑state illustration & “Create first campaign” button]
    B -- Yes --> D[Select a campaign → Detail page]
    D --> E{Status}
    E -- Draft --> F[Edit name, script, queue rules]
    E -- Active --> G[Start, pause, or complete via action buttons]
    G --> H[Real‑time desk view updates]
    H --> I[Agent makes call → Lead status changes]
    I --> J[Statistics refreshed (6 s poll)]
    J --> K[If refusal & DNC enabled → add to blacklist]
    K --> L[Blacklist entry can be removed → contact becomes “non vérifié”]
```

> 💡 **Tip** – Use the **Create** modal’s validation: the **Create** button stays disabled until the campaign name field contains at least one non‑space character.

---

## Companies  

### What the view offers  

| Feature | What it does | Why it matters | How it works |
|---|---|---|---|
| **Advanced filters** | Query, country, city, sector, source, exclusion source, website presence, contact presence, export status, file ID. | Allows users to slice the dataset for targeted outreach or export. | Each filter updates a query object; the UI debounces input (300 ms) before sending a request. |
| **Pagination** | 50 items per page with next/previous controls. | Keeps the UI responsive when the dataset contains thousands of rows. | The backend returns `totalCount` and `pageSize`; the client calculates page numbers and requests the appropriate slice. |
| **Export wizard** | Choose format (Excel, CSV), set a row limit, decide whether to include only “marked” records. | Facilitates data hand‑off to external tools (e.g., CRM, BI). | On submit, the server generates the file, stores it, and returns a toast: “Exported X records – see Files page”. |
| **Add / Import** | Modal to create a single company or bulk‑import from a file. | Streamlines onboarding of new prospects. | The import parser validates required columns (name, domain) and reports errors before committing. |
| **Odoo sync** | Push selected companies to an Odoo instance. | Keeps the ERP up‑to‑date without manual entry. | A sync button triggers an API call that maps company fields to Odoo’s schema and returns a success toast. |

> ⚠️ **Note** – Exported files are referenced on the **Files** page; users can navigate there directly from the toast notification.

---

## Contacts  

### Core capabilities  

| Feature | What it does | Why it matters | How it works |
|---|---|---|---|
| **Multi‑dimensional filters** | Status, country, city, sector, source, job title, domain, phone/website presence, company, export status, file, department, seniority, personal flag, profile presence, date ranges. | Enables precise audience segmentation for campaigns. | Filters are combined into a single query object; the UI debounces changes to avoid excessive requests. |
| **View modes** | Card view (large tiles) and list view (compact rows). | Adapts to user preferences—cards for visual scanning, list for bulk actions. | Preference stored in local storage; on load the component reads the flag and renders the appropriate layout. |
| **Bulk actions** | Mark as exported, verify, delete, send to Odoo. | Saves time when handling large batches of contacts. | Users select rows → click an action → a confirmation modal appears → on confirm, a batch API call runs and a success toast appears. |
| **Email verification** | Trigger bulk verification or verify a single contact. | Improves deliverability and reduces bounce rates. | The verification service crawls the email domain, checks SMTP response, and returns a status (`valid`, `invalid`, `catch‑all`). Results are displayed in the contact row. |
| **Enrichment** | Web crawling, email discovery, and data enrichment on demand. | Fills missing fields (e.g., phone, LinkedIn) to increase lead quality. | After selecting contacts, the user clicks **Enrich**; the backend runs crawlers, merges results, and updates the contact records. |
| **Job progress UI** | A progress bar and toast notifications while verification or enrichment runs. | Keeps users informed about long‑running background jobs. | The server streams progress via WebSocket; the client updates the bar in real time. |

> 💡 **Tip** – Switch to **list view** before performing bulk actions; the selection checkboxes are easier to see in the compact layout.

---

## Campaigns (Email & Call) – Unified Feature Matrix  

| Module | Feature | What it does | Why it matters | How it works |
|---|---|---|---|---|
| **Email Campaigns** | Modal creation (name validation) | Requires a non‑empty name before enabling **Create**. | Prevents accidental empty campaigns that waste resources. | The UI disables the button until the name field contains at least one character. |
| | Status lifecycle (draft → active → paused → completed) | Controls the campaign’s execution phase. | Gives clear operational boundaries and compliance checkpoints. | Status badge updates; action buttons call the appropriate API endpoint (`/start`, `/pause`, `/resume`, `/complete`). |
| | Real‑time stats (sent, opened, replied, interested, bounced) | Shows performance at a glance. | Enables quick optimization (e.g., tweak subject lines). | Polling every 8 s updates a chart component; data is aggregated server‑side. |
| | AI‑enabled replies & meeting requests | Auto‑generates responses and schedules meetings. | Reduces manual follow‑up workload. | When a reply is received, the AI service suggests a draft; the user can accept or edit before sending. |
| **Call Campaigns** | Queue rules (max attempts, retry delay, DNC option) | Defines how many times and when to retry a number. | Balances persistence with compliance. | Stored in the campaign object; the dialing engine respects these limits. |
| | Lead status badges & progress rings | Visual cue of each lead’s current state. | Allows agents to prioritize calls. | Status enum drives badge color; progress ring calculates percentage of leads in that status. |
| | Desk view auto‑reload | Refreshes queue and stats after each call. | Keeps agents from stale data. | After a call ends, the UI triggers a fetch; the server returns updated queue and stats. |
| | Polling intervals (list page 8 s, detail view 6 s) | Keeps overview and detail pages synchronized. | Prevents mismatched numbers between managers and agents. | `setInterval` with respective endpoints; UI diffing updates only changed fields. |
| | Empty‑state illustration & CTA | Shows friendly graphic + “Create first campaign” button when no campaigns exist. | Improves onboarding experience. | Conditional rendering based on the campaign list length. |

---

## Verify  

| Feature | What it does | Why it matters | How it works |
|---|---|---|---|
| **Bulk verification** | Sends a batch of contacts to the verification engine. | Improves overall email deliverability for large outreach lists. | The UI collects selected contact IDs, calls `/verify/bulk`; the server processes each email, returns a status map, and streams progress. |
| **Single‑contact verification** | Verifies one email on demand. | Allows quick sanity checks before adding a contact to a campaign. | Clicking the **Verify** icon triggers `/verify/{contactId}`; the result appears inline. |
| **Result statuses** | `valid`, `invalid`, `catch‑all`, `unknown`. | Gives clear guidance on whether to keep or discard the address. | The verification service performs SMTP handshake and domain checks; the UI displays a colored icon next to the email. |
| **Export after verification** | Export verified contacts to CSV/Excel with optional filters. | Enables downstream tools to work only with clean data. | After verification completes, the **Export** button becomes active; the export wizard respects the current filter set. |
| **Job progress toast** | Shows “Verification in progress… X % completed”. | Reduces uncertainty during long runs. | The backend pushes progress updates via WebSocket; the client shows a transient toast. |

> ⚠️ **Note** – Removing a blacklist entry (see *Blacklist* module) resets the verification flag on associated contacts, so they re‑appear as “non vérifié” and can be sent through this verification flow again.

## Reusable UI Components  
The desktop UI is built around a handful of high‑performance, composable widgets that keep the interface consistent and fast.

| Component | Purpose | Key Features |
|-----------|---------|--------------|
| **BarList** | Horizontal navigation or status bars | Icon support, badge counts, animated hover |
| **Cards** | Content containers for leads, companies, meetings | Shadow, rounded corners, action buttons |
| **Legend** | Contextual key for colors or icons | Tooltip on hover, responsive layout |
| **Callout** | Inline alerts or tips | Distinct border/background per type, Lucide icon |
| **Steps** | Multi‑step wizard or progress bar | Animated transitions, step labels |
| **FAQ** | Accordion for frequently asked questions | Smooth reveal (`dc-pop`), rotate‑arrow indicator |

> 💡 **Tip** – Reusing these components reduces CSS bloat and guarantees a uniform look across modules.

---

## Callout Components  
Callouts are the visual language for transient messages. They come in three variants:

| Variant | Border | Background | Icon |
|---------|--------|------------|------|
| **Tip** | `#4CAF50` | `#E8F5E9` | `💡` |
| **Warning** | `#FFC107` | `#FFF8E1` | `⚠️` |
| **Info** | `#2196F3` | `#E3F2FD` | `ℹ️` |

Each callout automatically applies the appropriate Lucide icon and color scheme, making it instantly recognizable to the user.

---

## FAQ Accordion  
FAQ sections use an accordion pattern powered by the `dc-pop` library:

- **Smooth reveal** – Content slides down with a gentle easing curve.
- **Rotate‑arrow indicator** – The arrow icon rotates 180° when the panel is open.
- **Accessibility** – ARIA attributes are automatically applied for screen readers.

---

## Docs Journey Overview  
The documentation page presents a six‑step journey that guides new users through the product lifecycle. Each step is visualized with an icon and a short description:

1. **Setup** – Configure accounts and permissions.  
2. **Brand Image** – Upload logos and set brand colors.  
3. **Prospecting** – Import leads and start searches.  
4. **Verification** – Run email and phone checks.  
5. **Campaign** – Create and launch email or call campaigns.  
6. **Inbox** – Monitor replies and manage conversations.

> ⚠️ **Note** – The icons are vector graphics that scale cleanly on all screen resolutions.

---

## Jump Navigation  
The **Jump** component provides a smooth scroll to any section of the Docs page:

- **Trigger** – Clicking a navigation link or button.  
- **Behavior** – The page scrolls to the target heading with a 300 ms easing animation.  
- **Accessibility** – Focus is moved to the target heading after the scroll completes.

---

## Do Not Call (DNC) Import & Call List Generation  
Users can protect compliance by importing DNC lists:

1. **Upload** – CSV or TXT file containing phone numbers.  
2. **Parse** – The system extracts and normalizes numbers.  
3. **Store** – Numbers are flagged as “Do Not Call” in the database.  
4. **Generate Call List** – When creating a call campaign, the app automatically excludes any number present in the DNC list.

---

## Files Management  
The **Files** screen is the central hub for all exported, imported, and verification result files.

### File List Table

| Column | Description | Actions |
|--------|-------------|---------|
| **Name** | File title | View, Download, Link |
| **Type** | Export / Import / Verification | — |
| **Format** | CSV / XLSX / JSON | — |
| **Rows** | Number of data rows | — |
| **Size** | File size (e.g., 2.4 MB) | — |
| **Date** | Creation date | — |

> 💡 **Tip** – Use the filter bar to narrow by category, format, or search term before performing bulk actions.

### File Actions

| Action | Icon | Description |
|--------|------|-------------|
| **View** | 👁️ | Opens a full‑screen modal with metadata and a preview. |
| **Download** | ⬇️ | Saves the file to the local machine. |
| **Link** | 🔗 | Associates the file with a related lead or company. |
| **Delete** | 🗑️ | Triggers a confirmation dialog; on confirm, a removal API call is sent. |

---

## Inbox Features  
The **Inbox** aggregates inbound email replies and organizes them by campaign.

### Message Filters

| Filter | Description |
|--------|-------------|
| **Unread** | Only messages not yet opened. |
| **Drafts** | AI‑generated or user‑drafted replies. |
| **Hot Leads** | Replies marked as high‑priority. |
| **Questions** | Messages containing inquiries. |
| **Objections** | Replies expressing concerns. |
| **Refusals** | Explicit rejection messages. |
| **All** | Unfiltered view. |

### AI‑Generated Draft Replies

- **Create** – The system generates a reply based on the original message.  
- **Edit** – Users can modify the draft before sending.  
- **Regenerate** – Request a new AI draft.  
- **Dismiss** – Delete the draft without sending.

All actions are available directly from the message row.

### Real‑Time Polling

The inbox refreshes every 10 seconds, ensuring that new replies appear without manual refresh.

---

## Pagination & Search

Both **Files** and **Inbox** screens support:

- **Pagination** – Next/Previous buttons and page size selector.  
- **Search Box** – Keyword search across all visible columns.  
- **Real‑Time Polling** – Keeps the list current while the user interacts.

---

## File Preview Modal  
When a user clicks **View** on a file:

1. A modal opens full‑screen.  
2. The modal displays:
   - File name, type, format, size, and date.  
   - A data preview (first 10 rows).  
   - A **Download** button.  
3. The modal can be closed with the escape key or a close button.

---

## Inbox Statistics

For each campaign, the inbox shows:

| Metric | Description |
|--------|-------------|
| **Total Responses** | All replies received. |
| **Unread Count** | Messages not yet opened. |
| **Hot Leads** | Replies flagged as high‑priority. |
| **Draft Count** | AI or user drafts pending. |
| **Last Activity** | Timestamp of the most recent reply. |

These stats help users gauge campaign performance at a glance.

---

## Badge Tones

Badge components use a consistent color palette to convey status:

| Tone | Color | Usage |
|------|-------|-------|
| **Brand** | `#1976D2` | Primary brand actions. |
| **Muted** | `#9E9E9E` | Secondary or inactive items. |
| **Ok** | `#388E3C` | Successful operations. |
| **Bad** | `#D32F2F` | Errors or failures. |
| **Warn** | `#FBC02D` | Cautionary states. |

---

## Trash Icon Deletion

A trash‑icon button next to each file or inbox message:

- **Click** – Opens a confirmation dialog.  
- **Confirm** – Sends a DELETE request to the backend.  
- **Result** – The item is removed from the list instantly.

---

## Email Threads & AI Drafts

Users can:

- **Create** new threads by replying to a message.  
- **Draft** AI‑generated replies and send them directly.  
- **Regenerate** or **Dismiss** drafts.  
- **Update Lead Status** from within the thread.  
- **View Job Logs** for background tasks (search, enrich, verify).

---

## Lead Capture Form

A lightweight form that collects:

- **Name** (required)  
- **Phone** (required)  
- **Email** (optional)  
- **Company** (optional)  
- **Message** (optional)  
- **Consent** (required)

Upon submission:

1. A success screen with a check icon appears.  
2. The job status is shown with a progress bar and percentage.  
3. Errors are displayed in a red box.  
4. Results are rendered by the **JobResult** component.

---

## Job Result Component

Displays:

- **Job ID**  
- **Status** (Running / Completed / Failed)  
- **Progress** (percentage)  
- **Logs** (clickable to open in the Logs page)  
- **Download** button for the result file.

---

## Library Page

The **Library** lists saved research dossiers.

| Action | Description |
|--------|-------------|
| **Search** | By name, domain, or sector. |
| **Open** | View dossier details. |
| **Edit Notes** | Add or modify internal notes. |
| **Delete** | Remove the dossier (requires confirmation). |
| **Save Notes** | PATCH request to persist changes. |

---

## Company Dossier Editing

Within a company dossier:

- **View** basic company info.  
- **Add Internal Notes** – Free‑form text.  
- **AI Corrections** – Click “Compléter avec l'IA” to open a modal with a pre‑filled prompt that suggests improvements.

---

## Logs Page

Real‑time filtering options:

- **Severity Level** – Error, Warning, Info.  
- **Job ID** – Specific background task.  
- **Text Search** – Keyword filter.  
- **Slow‑Operation Flag** – Highlight long‑running jobs.  
- **Auto‑Refresh** – Optional 10 second interval.

Download the full log file as CSV or JSON via a dedicated button.

---

## Mailboxes Page

Displays connected email accounts:

| Field | Description |
|-------|-------------|
| **Provider** | Gmail, Outlook, Generic IMAP/SMTP. |
| **Status** | Active / Paused / Error (color‑coded badge). |
| **Sync** | Manual sync button. |
| **Pause / Resume** | Toggle sending/receiving. |
| **Disconnect** | Remove the account. |

---

## Outbound Email Accounts

Users can manage multiple outbound accounts:

- View status, daily/hourly limits, warm‑up usage, tags, and error messages.  
- Actions: Sync responses, pause/resume sending, edit settings, delete account.

---

## Connect Dialog

When adding a new email account:

1. **Select Provider** – Preset fills SMTP/IMAP fields.  
2. **Test Connection** – Verifies credentials.  
3. **Save** – Persists the account.  
4. **Manual Entry** – All server fields can be entered manually if needed.

---

## Account Settings Modal

Allows editing user profile and preferences. Changes trigger a reload of the mailbox list to reflect new settings.

---

## Warm‑up Feature

Each outbound account shows:

- **Badge** – Current warm‑up count vs. daily limit.  
- **Enable/Disable** – Toggle per account.

---

## Meeting Page

Meetings are displayed as cards:

- **Company Logo**  
- **Status Badge** – Scheduled, Completed, Cancelled.  
- **Source Badge** – IA (AI‑generated) or Manual.  
- **Date & Time**  
- **Join Link** – If available.

Past meetings have reduced opacity; cancelled meetings have a line‑through style.

---

## Calendar Grid

The meetings view builds a 6‑week grid:

1. **Cursor Date** – Starting point for the grid.  
2. **API Call** – Fetch bookings for the displayed range.  
3. **Render** – Daily slots, upcoming meetings, navigation by month.

---

## Unified Calendar View

Combines Cal.com bookings and AI‑generated appointments:

- **Daily Slots** – Available time blocks.  
- **Upcoming Meetings** – List of next five.  
- **Filter by Day** – Select a date to see all meetings for that day.

---

## Odoo Integration

### What the page offers  
The **Odoo integration** page is the central hub for managing connections between Prospector and an external Odoo instance. Users can:

| Action | What it does | Why it matters | How it works |
|--------|--------------|----------------|--------------|
| Create / Edit / Delete a connection | Add or remove an Odoo endpoint | Keeps the integration tidy and secure | Form in a modal with required fields (name, base URL, API key, SSL toggle) |
| Test a connection | Verify credentials and reachability | Immediate feedback on mis‑configuration | Sends a request to a backend endpoint; success or error toast appears |
| Sync prospects | Push validated contacts to Odoo | Keeps both systems up‑to‑date | Automatic push after verification; manual trigger available |
| Monitor sync jobs | View recent job history | Transparency on data flow | Polling every 10 s updates job list |
| Enable / Disable a connection | Turn integration on or off | Prevent accidental data flow | Toggle in the connection list |
| Run Odoo commands | Search, enrich, verify, launch campaigns | Full control from Prospector | Dedicated action buttons per connection |
| Exclude existing Odoo clients | Avoid duplicate imports | Data hygiene | Checkbox in sync settings |

> 💡 Tip  
> Keep the **SSL verification** toggle enabled unless you are certain the Odoo instance uses a self‑signed certificate. This prevents man‑in‑the‑middle attacks.

> ⚠️ Note  
> The **API key** field is masked for security. If you leave it blank during an edit, the existing key is retained.

### Typical workflow (Mermaid)

```mermaid
flowchart TD
    A[Create Odoo Connection] --> B[Validate Fields]
    B --> C{All required?}
    C -->|Yes| D[Save Connection]
    C -->|No| E[Show Validation Errors]
    D --> F[Test Connection]
    F --> G{Success?}
    G -->|Yes| H[Show Success Toast]
    G -->|No| I[Show Error Toast]
    H --> J[Sync Prospects]
    J --> K[Monitor Jobs (poll every 10s)]
```

## Phone Connector Management

### Connector screen overview  
The **Connector Management** screen lists every phone service configured in Prospector. Each row shows:

| Column | Description |
|--------|-------------|
| Brand logo | Visual cue for the provider |
| Name | Friendly identifier |
| Type badge | e.g., Twilio, Plivo |
| Default status | Indicates the primary connector |
| Actions | Test, Set as default, Edit, Delete |

> 💡 Tip  
> Set a single connector as **default** to streamline outbound call operations. The UI highlights the default with a distinct border.

### Phone‑connector modal  
When adding or editing a connector:

1. **Friendly name** – required.  
2. **Configuration fields** – provider‑specific (e.g., account SID, auth token).  
3. **Test immediately** – optional checkbox.  
4. **Save** – button disabled until required fields are filled.  

If a secret field already exists, the form shows a placeholder indicating it can be left blank to preserve the current value.

> ⚠️ Note  
> After saving or testing, a toast confirms success (green) or failure (red). The toast includes the error message for troubleshooting.

## Contact Import Workflow

### File upload and processing  
Users can upload **CSV, Excel, or TXT** files containing contact data. The system:

1. Detects columns for **name, phone, email, company, job title**.  
2. Normalises phone numbers (E.164 format).  
3. Validates phone numbers against a regex and a phone‑number service.  
4. Assigns a **reliability score** based on format and presence of data.

### Import progress  
During processing a progress bar shows the percentage completed. Once finished, a summary appears:

| Metric | Value |
|--------|-------|
| Created contacts | X |
| Updated contacts | Y |
| Lines read | Z |
| Invalid phone numbers | W |

> 💡 Tip  
> Use the **reliability score** to filter contacts before adding them to a campaign. High‑score numbers are more likely to connect.

### Mermaid flowchart

```mermaid
flowchart TD
    A[Upload File] --> B[Detect Columns]
    B --> C[Normalise Phone Numbers]
    C --> D[Validate Numbers]
    D --> E[Assign Reliability Score]
    E --> F[Create / Update Contacts]
    F --> G[Show Summary]
```

## Phone Records & Cards

### Filtering and display  
Phone records can be filtered by:

- Type (mobile, landline, VoIP)
- Status (active, inactive)
- Country / Region
- Company / Job title
- Source
- DNC flag

Filtered results appear as **selectable cards**. Each card shows:

- Contact name
- Company logo
- Phone number (monospaced, bold)
- Reliability bar
- Copy‑to‑clipboard icon

> ⚠️ Note  
> **Do‑Not‑Call** numbers are rendered with reduced opacity. Selecting a card highlights it with a brand‑colored ring and background.

### Interaction shortcuts  
On a lead detail screen the phone number offers:

- **Copy** (monospaced, bold)
- **Direct‑call** (`tel:` link)
- **WhatsApp** shortcut

Badges indicate metadata such as:

| Badge | Meaning |
|-------|---------|
| Type | Mobile / Landline |
| Reliability | Score |
| Main line | Yes/No |
| Seniority | Junior / Senior |
| DNC | ✔️ / ✖️ |
| Campaign inclusion | ✔️ / ✖️ |
| Call count | Number |

## Call Campaign Modal & Adding Leads

### Adding leads to a campaign  
A modal dialog lets users add leads to a call campaign:

1. **Select existing campaign** or **create a new one** on the fly.  
2. If creating, supply a **campaign name**; the system generates an ID.  
3. Choose leads by **explicit IDs** or **apply saved filters** (with optional limit).  
4. The **Add** button is enabled only when a campaign is selected or a name is entered.

### Success view  
After adding leads:

- A toast shows the number of leads added.  
- The modal switches to a success view with:
  - Check icon
  - Link to open the newly‑created campaign

> ⚠️ Note  
> The success view automatically excludes numbers on the **red‑list (DNC)** and numbers already present in the campaign.

## Portfolio Page

### Hero section  
The portfolio page opens with a **personal branding hero**:

- Animated background orbs
- Stylised name
- Short bio
- Two call‑to‑action buttons (LinkedIn, email)

### Scroll‑based animations  
As the user scrolls:

- Sections fade in with a smooth animation.
- Elements become visible only after entering the viewport, using an **IntersectionObserver** fallback for older browsers.

> 💡 Tip  
> Keep the hero concise; the animated orbs should not distract from the call‑to‑action buttons.

---

## AI Community‑Manager  

### What it does  
The AI community‑manager scans a brand’s public website, learns its voice, and then **generates**:  

| Output | Description |
|--------|-------------|
| Content ideas | Topic suggestions tailored to the brand’s niche and audience. |
| Platform‑specific copy | Posts formatted for LinkedIn, Twitter, Instagram, etc., matching the learned tone. |
| Visual assets | AI‑generated images and short videos ready for upload. |
| Editorial calendar entries | Scheduled slots with auto‑populated captions and media. |
| Performance insights | Post‑publish metrics that feed back into the model for continuous improvement. |

### Why it matters  
* **Speed** – Teams can produce a week’s worth of social content in minutes instead of hours.  
* **Consistency** – The brand’s tone stays uniform across channels, reducing the risk of off‑message posts.  
* **Data‑driven growth** – Real‑time performance monitoring lets marketers iterate faster.

### How it works (step‑by‑step)  

1. **Site crawl** – The manager fetches the brand’s homepage and key sub‑pages.  
2. **Tone extraction** – Natural‑language models analyze word choice, sentence length, and sentiment.  
3. **Idea generation** – Using the tone profile, the AI proposes 10‑15 content pillars.  
4. **Copy & asset creation** – For each pillar, the AI drafts copy, creates an image/video, and tags the appropriate platform.  
5. **Scheduling** – Items are placed into the built‑in editorial calendar with optimal posting times.  
6. **Monitoring** – After publishing, the system pulls engagement data and updates the tone model.  

```mermaid
flowchart TD
    A[Start: Enter Brand URL] --> B[Site Crawl]
    B --> C[Tone Extraction]
    C --> D[Generate Ideas]
    D --> E[Create Copy & Assets]
    E --> F[Populate Editorial Calendar]
    F --> G[Publish & Monitor]
    G --> H[Feedback Loop to Tone Model]
```

> 💡 **Tip** – Enable “auto‑publish” in the Settings page to let the AI post directly to connected social accounts.

> ⚠️ **Note** – The manager respects the user’s *reduced‑motion* preference; any animated progress bars use the same cubic easing as numeric counters.

---

## Research Assistant & Autonomous Research Agent  

### What it does  
The research assistant provides **pre‑defined actions** that enrich a company dossier:  

| Action | Result |
|--------|--------|
| Retrieve contacts of a company | List of key decision‑makers with titles, emails, and phone numbers. |
| Build a complete dossier | Org chart, market size, recent news, and competitor landscape. |
| Augment an existing dossier | Add missing executive contacts or update stale fields. |

The **autonomous research agent** can chain these actions into a multi‑step workflow, showing live progress and persisting results to the personal library.

### Why it matters  
* **Depth** – Users get a 360° view of a prospect without manual digging.  
* **Efficiency** – One click launches a series of searches, saving hours of manual work.  
* **Accuracy** – After the run, an automatic correction pass updates any fields flagged as inaccurate, with a concise change summary.

### How it works (workflow)  

```mermaid
flowchart LR
    A[User launches Agent] --> B[Select predefined steps]
    B --> C[Execute Step 1: Retrieve contacts]
    C --> D[Execute Step 2: Build org chart]
    D --> E[Execute Step 3: Pull market data]
    E --> F[Live progress UI]
    F --> G[Auto‑correction pass]
    G --> H[Save dossier to Library]
```

> 💡 **Tip** – Use the “Recent job history” panel to re‑run a previous agent configuration with a single click.

---

## Search Builder & Source Management  

### What it does  
The **search builder** lets users craft complex queries by mixing:  

* **Keywords** (multiple, with pending count feedback)  
* **Geographic filters** (countries, regions)  
* **Source selections** (website pages, official registries, web crawls, profile searches, GitHub)  
* **Boolean options** (email discovery, verification, enrichment)  

### Why it matters  
* **Precision** – Target exactly the segment you need (e.g., “C‑level finance in Germany”).  
* **Control** – Limit API usage by capping source‑combination queries to **100** and total Cartesian combos to a configurable **MAX_COMBOS** (default 600).  

### How it works  

1. **Select sources** – Move a source between *Selected* and *Excluded* lists; “auto” is always active.  
2. **Add keywords** – Each keystroke increments a pending count, instantly reflected in the UI.  
3. **Choose countries** – The app auto‑filters sources that require a country; if none is chosen, a warning appears (constant `NEEDS_COUNTRY`).  
4. **Set boolean flags** – Toggle email discovery, verification, enrichment.  
5. **Run query** – The system computes the Cartesian product of sources × countries; if combos > MAX_COMBOS, a modal warns the user.  

| Setting | Default | Max |
|---------|---------|-----|
| Source‑combination queries | 100 | — |
| Cartesian combos | 600 | Configurable (higher MAX_COMBOS) |

> ⚠️ **Note** – The UI enforces at least one active source; attempting to deselect the last source re‑enables “auto”.

---

## People Search Filters  

### What it does  
People search returns individual profiles with **granular filters**:  

| Filter | Options |
|--------|---------|
| Organizational level | C‑level, Director, Manager, Staff |
| Department | Finance, Marketing, IT, … |
| Data source | Website pages, Official registries, Web crawls, Profile searches, GitHub |

### Why it matters  
* **Targeted outreach** – Reach the exact decision‑maker tier needed for a campaign.  
* **Rich data** – Pull from diverse sources to increase confidence in contact accuracy.

### How it works  

* Users pick one or more levels and departments.  
* The app queries the selected sources, merging results while de‑duplicating by email.  
* A **badge** on the results header shows the proportion of verified contacts (green) vs. unverified (amber).

---

## Settings & Configuration  

### What it does  
The Settings page is the central hub for **API keys, boolean flags, secret values, and language preferences**.  

| Section | Example fields |
|---------|----------------|
| API keys | `Clearbit API Key` (secret), `Hunter Enabled` (boolean) |
| Verification parameters | `SMTP timeout` (text), `Enable DNS check` (boolean) |
| Language | UI locale selector (text) |

### Why it matters  
* **Instant apply** – Changes are saved via a `PUT` request and take effect without restarting the app.  
* **Visibility** – Each configuration card shows a circular progress indicator, a status badge (configured/pending), and a level badge (e.g., “Critical”).  

### How it works  

1. **Edit field** – Real‑time validation runs as the user types.  
2. **Clear secret** – Clicking the clear icon replaces the value with a placeholder; on save the key is removed.  
3. **Test button** – Sends a lightweight request to the external service; success/failure is displayed inline.  
4. **Checklist** – Required setup steps appear with visual status icons; the “Mise en route” card badge displays the ratio of completed checks (green) vs. pending (amber).  

> 💡 **Tip** – Use the “License”, “Hub”, and “Account” cards on this page to quickly verify subscription health and hub connectivity.

---

## Verification Workflow  

### What it does  
The **email verification** module accepts bulk input (paste list or file upload) and offers three verification methods:  

| Method | Description |
|--------|-------------|
| SMTP forced | Connects to the mail server to confirm mailbox existence. |
| DNS/MX only | Checks DNS records for MX entries without contacting the server. |
| Automatic | Chooses the optimal method based on provider reputation. |

### Why it matters  
* **Deliverability** – Reduces bounce rates for outbound campaigns.  
* **Data hygiene** – Filters out risky or malformed addresses before they enter the CRM.  

### How it works (step‑by‑step)  

1. **Input** – Paste emails or upload CSV/Excel.  
2. **Select method** – Choose one of the three verification strategies.  
3. **Run verification** – The system processes each address, marking status (`valid`, `risky`, `invalid`).  
4. **Filter results** – Users can view only `valid` or exclude `risky` addresses.  
5. **Copy to clipboard** – Click the **copy‑email** button; the address list is written to the clipboard (fallback to hidden textarea if needed) and a temporary “copied” state appears.  
6. **Export** – Download the filtered list as CSV or Excel.  
7. **Save** – Optionally persist verified contacts and inferred companies to the internal database.  

> ⚠️ **Note** – The numeric counters that show “X verified out of Y” animate from 0 to the target over 1.5 seconds using a cubic easing function, but respect the user’s reduced‑motion setting.

--- 

## Feature Matrix: Unified View  

| Module | Core Feature | Why It Matters | How It Works |
|--------|--------------|----------------|--------------|
| **AI Community‑Manager** | Tone‑aware content generation | Consistent brand voice across channels | Site crawl → tone extraction → idea & asset creation → calendar scheduling |
| **Research Assistant** | Pre‑defined dossier actions | One‑click 360° prospect view | Retrieve contacts → org chart → market data → auto‑correction |
| **Search Builder** | Complex query builder | Precise lead targeting | Keyword entry → source selection → country filter → Cartesian combo check |
| **People Search** | Level & department filters | Reach the right decision‑maker | Multi‑source aggregation → de‑duplication → verification badge |
| **Settings** | Real‑time API key management | Immediate integration updates | Inline validation → test button → instant `PUT` save |
| **Verification** | Bulk email validation (3 methods) | Higher deliverability | Paste/upload → method selection → status tagging → copy/export |

--- 

### Callout Components (Reusable)  

| Component | Description |
|-----------|-------------|
| **Badge** | Shows status (green = ok, amber = warn) with optional ratio (e.g., 3/5 checks). |
| **Progress Circle** | Animated circular indicator of completion percentage on setup cards. |
| **Copy‑Email Button** | Writes address to clipboard, falls back to hidden textarea, shows temporary “copied” state. |
| **Numeric Counter** | Animates from 0 to target in 1.5 s with cubic easing; respects reduced‑motion. |

--- 

### FAQ Accordion (example entry)  

**Q:** *What happens if I exceed the maximum number of source‑combination queries?*  
**A:** The UI blocks the run and displays a warning modal. Reduce the number of selected sources or countries, or increase the configurable limit if you have admin rights.  

--- 

*All sections above are based solely on the provided facts and are ready for inclusion in the “Prospector — Major Features” page.*

## Verification Workflow  
### What it does  
The verification engine evaluates every email address entered into Prospector and returns a rich result set:  

| Field | Description |
|-------|-------------|
| **Status** | `valid`, `invalid`, `risky`, … |
| **Reason code** | Machine‑readable explanation (e.g., `MX_NOT_FOUND`, `SMTP_TIMEOUT`) |
| **Confidence score** | 0‑100 % indicating how certain the engine is about the status |
| **Role‑based flag** | Marks corporate addresses such as `info@`, `sales@`, `support@` |
| **Inferred first / last name** | Names parsed from the local‑part or from public sources |
| **Blacklist flag** | Auto‑set when the address matches a user‑defined blacklist entry |

The UI presents a concise summary: total duplicates removed, blacklist exclusions applied, and a green badge when contacts have been persisted to the local database.  

### Why it matters  
* **Data hygiene** – Invalid or risky emails waste outreach quotas and hurt sender reputation.  
* **Compliance** – Role‑based flags help teams avoid sending unsolicited bulk mail to generic inboxes.  
* **Efficiency** – Duplicate removal and blacklist filtering reduce manual clean‑up time.  

### How it works (step‑by‑step)  
1. **Upload / paste** a list of contacts in the **Contact Import Workflow**.  
2. The backend **queues** each address for verification.  
3. The verification engine performs:  
   * DNS MX lookup → confirms a mail server exists.  
   * SMTP handshake → validates the mailbox without sending mail.  
   * Heuristics (syntax, disposable‑domain lists, role‑based patterns).  
4. Results are stored and enriched with **inferred names** and **reason codes**.  
5. The UI renders a **Verification Summary Card** showing:  

```mermaid
flowchart TD
    A[Contact List] --> B[Queue for Verification]
    B --> C[MX Lookup]
    C --> D[SMTP Handshake]
    D --> E[Heuristics & Role Flags]
    E --> F[Result Set]
    F --> G[UI Summary (duplicates, blacklist, saved)]
```

6. Users can **filter** by status, confidence, or blacklist flag and export the clean list (CSV/JS).  

> 💡 **Tip** – Run verification **before** launching a campaign to maximize deliverability and avoid quota waste.  

> ⚠️ **Note** – The engine does **not** send test emails; it only simulates an SMTP check.  

---

## Blacklist Module  
### What it does  
Allows users to maintain a personal block‑list of **email addresses** or **domains**. When a contact matches an entry, its status is automatically set to **“blacklisted”** and it is excluded from all outbound activities.  

### Why it matters  
* **Regulatory compliance** – Prevents accidental outreach to opt‑out or protected domains.  
* **Reputation protection** – Reduces bounce rates and spam complaints.  

### How it works (step‑by‑step)  

| Step | Action |
|------|--------|
| 1 | Open **Blacklist** from the left‑hand navigation. |
| 2 | Click **Add entry**, choose **Email** or **Domain**, type the value, and press **Save**. |
| 3 | The system **re‑evaluates** the entire contact pool, flagging matches as *blacklisted*. |
| 4 | UI updates the **Contact List** with a red badge and disables those rows for campaign inclusion. |
| 5 | Use the **Blacklist API** to bulk‑add entries (duplicates are ignored and reported). |

#### Blacklist API – Quick Reference  

| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| `/api/blacklist` | `GET` | `kind` (`email`/`domain`), `search`, `limit`, `offset` | Paginated list |
| `/api/blacklist/bulk` | `POST` | `entries: [{kind, value}]` | `added`, `duplicates_ignored` counts |

> 💡 **Tip** – Regularly export the blacklist (CSV) before a major data purge to keep a historical record.  

---

## AI Assistance – Email Drafting & Fixing  
### What it does  
Prospector ships two AI‑powered modes for cold‑email creation:  

| Mode | Purpose |
|------|---------|
| **write** | Generates a full cold‑email (subject + body) from structured prompts. |
| **fix** | Cleans up existing copy – spelling, grammar, punctuation, formatting – while preserving placeholders and tone. |

Both modes accept a rich set of **placeholder variables** (`{{first_name}}`, `{{company}}`, `{{booking_link}}`, …) that remain untouched in the output.  

### Why it matters  
* **Speed** – Drafts are ready in seconds, freeing SDRs to focus on outreach strategy.  
* **Consistency** – Enforces brand voice and compliance with predefined fields (summary, offer, tone, etc.).  

### How it works (step‑by‑step)  

1. **Open** the **AI Community‑Manager** panel.  
2. Choose **write** or **fix**.  
3. Fill the required fields (e.g., `summary`, `offer`, `audience`, `tone`).  
4. Click **Generate**.  
5. The backend validates that an **LLM API key** is configured; otherwise a **422** error redirects the user to **Configuration › Intelligence artificielle**.  
6. The service returns a **JSON payload**:  

```json
{
  "subject": "Boost {{company}}'s ROI with our AI platform",
  "text": "Hi {{first_name}},\n\nI noticed …"
}
```

7. The UI injects the result into the **Email Draft** view, preserving all placeholders.  

> ⚠️ **Note** – The AI never invents numbers or facts; if required data is missing, it asks the user for clarification.  

---

## Device & Quota Management (Admin)  
### What it does  
Admins can control **per‑device** usage limits, enrollment tokens, and lifecycle actions (regeneration, deletion).  

| Feature | Description |
|---------|-------------|
| **Quota configuration** | Set daily caps for contacts, phone numbers, emails, meetings (0 – 1 000 000). |
| **Enrollment codes** | Unique token per device; regeneration revokes the old token and marks the device **pending**. |
| **Device deletion** | Optionally releases all assigned pool items back to the free pool and wipes related claims, stats, and configs. |
| **Overview endpoint** | Returns aggregated stats: total devices, online count, claim breakdown, pool status, daily usage, latest audit logs. |

### Why it matters  
* **Resource control** – Prevents a single workstation from exhausting organization‑wide quotas.  
* **Security** – Enrollment codes act as one‑time passwords; revoking them instantly disables a compromised device.  
* **Visibility** – Real‑time overview helps ops teams spot anomalies (e.g., a sudden spike in claim counts).  

### How it works (workflow)  

```mermaid
flowchart LR
    A[Admin opens Device Settings] --> B[Set quotas (0‑1,000,000)]
    B --> C[Save → Backend validates range]
    C --> D[Generate/Regenerate enrollment code]
    D --> E[Device status = pending]
    E --> F[Device re‑connects → status = online]
    F --> G[If deleted → optional pool release]
    G --> H[Audit log entry created]
```

> 💡 **Tip** – Use the **audit log** view to trace quota changes and enrollment code regenerations for compliance reporting.  

---

## Call‑Assistant Endpoint  
### What it does  
Generates a **custom outbound‑call script** for a specific lead. The script blends:  

* A **static base script** (e.g., greeting, objection handling).  
* The **knowledge base** (product FAQs, pricing tiers).  
* The **prospect’s data sheet** (company size, recent news).  
* **User‑provided instructions** (focus on a particular feature).  

The response is **JSON‑only** and must contain a `script` field.  

### Why it matters  
* **Personalization** – SDRs receive a ready‑to‑use script that feels one‑to‑one.  
* **Compliance** – The engine never fabricates data; missing facts trigger a clarification request.  

### How it works (step‑by‑step)  

1. SDR selects a lead in the **Phone Records & Cards** view.  
2. Click **Generate Call Script** → opens the **Call‑Assistant modal**.  
3. Provide optional **instructions** (e.g., “emphasize the new API integration”).  
4. Submit → backend checks that **all required facts** (company name, role, recent event) are present.  
5. If any fact is missing, the service returns a JSON error prompting the user to fill the gap.  
6. On success, the UI displays the script with **copy‑to‑clipboard** and **download** buttons.  

> ⚠️ **Note** – The endpoint enforces “no invention” rules; any attempt to include unknown numbers or dates results in a validation error.  

---

## Email Verification & Deliverability Tracking  
### What it does  
Beyond the verification engine, Prospector tracks **email campaign lifecycle**:  

| Metric | Meaning |
|--------|---------|
| **Sent** | Email dispatched to SMTP server. |
| **Delivered** | Server accepted the message. |
| **Opened** | Recipient loaded images or triggered a tracking pixel. |
| **Clicked** | Recipient clicked a tracked link. |
| **Bounced** | Hard/soft bounce returned by recipient server. |
| **Hot intent flag** | AI‑derived signal that the recipient showed strong purchase interest (e.g., multiple clicks). |

The **API** exposes endpoints for:  

* Retrieving activity per contact (status, timestamps).  
* Listing inbox campaigns with **unread counts**.  
* Counting **draft** AI‑generated emails.  

### Why it matters  
* **Performance insight** – Real‑time metrics let teams pivot tactics mid‑campaign.  
* **Quota awareness** – Daily email quotas are decremented automatically; alerts fire for overdue callbacks or unread replies.  

### How it works (process)  

```mermaid
sequenceDiagram
    participant UI as UI
    participant API as API
    participant SMTP as SMTP Server
    UI->>API: Create campaign → schedule send
    API->>SMTP: Send email
    SMTP-->>API: Delivery status (sent / bounced)
    API->>UI: Update campaign dashboard (sent, delivered)
    UI->>API: User opens email → tracking pixel fires
    API->>UI: Increment “opened” count
    UI->>API: User clicks link → redirect logs click
    API->>UI: Increment “clicked” count, evaluate hot‑intent
```

> 💡 **Tip** – Pair the **Hot intent flag** with a **follow‑up call** to capitalize on peak interest.  

---

## Feature Matrix: Unified View  

| Module | Core Capability | Key Benefit | Primary UI Element |
|--------|----------------|-------------|--------------------|
| **Verification Workflow** | Email status, confidence, role flag, name inference | Clean, deliverable contact pool | Verification Summary Card |
| **Blacklist** | Email/domain block‑list, auto‑flagging | Compliance & reputation | Blacklist Table + Bulk API |
| **AI Assistance** | Write / Fix modes, placeholder safety | Faster, consistent drafts | AI Community‑Manager panel |
| **Device & Quota Management** | Per‑device caps, enrollment tokens, audit logs | Resource control & security | Admin Overview Dashboard |
| **Call‑Assistant** | Auto‑generated scripts, JSON‑only response | Personalized outreach | Call‑Assistant modal |
| **Email Tracking** | Sent/Delivered/Open/Click/Bounce, hot‑intent | Real‑time performance insight | Campaign Activity Feed |
| **Admin Overview** | Aggregated device stats, pool counts, daily usage | Operational visibility | Overview endpoint UI widget |

> ⚠️ **Note** – All features are **closed‑source** and operate exclusively within the desktop application; no external SaaS endpoints are exposed beyond the listed integrations (SMTP, external data sources, LLM API).

## API Integration & Health Checks  
### What it does  
- Exposes REST endpoints for all core operations (lead import, verification, enrichment, campaign management).  
- Provides a dedicated health‑check route that probes external data sources such as the World Bank and TED.  

### Why it matters  
- Guarantees that the platform can reliably reach third‑party services before users start a campaign.  
- Gives developers a single point to monitor latency and data integrity.  

### How it works  
1. **Health‑check request** → `/health`  
2. The server performs HTTP GETs to each external source.  
3. It records response time, status code, and a sample of returned fields.  
4. The response contains a JSON object:  
   ```json
   {
     "worldbank": {"status":"ok","latencyMs":120,"sample":"GDP"},
     "ted": {"status":"ok","latencyMs":95,"sample":"Title"}
   }
   ```  
5. If any source fails, the route returns a 503 with details.  

> 💡 Tip: Schedule the health‑check route to run every 5 minutes and alert on status changes.  

> ⚠️ Note: The health‑check does **not** authenticate; it is meant for internal monitoring only.  

---

## Background Job Management  
### What it does  
- Handles long‑running tasks such as bulk verification, enrichment, and export generation.  

### Why it matters  
- Keeps the UI responsive by offloading heavy work to the background.  
- Allows users to continue working while a job completes.  

### How it works  
1. **Job creation** – When a user triggers a bulk action, the server creates a job record in the database and returns a `jobId`.  
2. **Background worker** – FastAPI’s `BackgroundTasks` picks up the job and executes it asynchronously.  
3. **Progress tracking** – The job record stores status (`queued`, `running`, `completed`, `failed`) and progress metrics.  
4. **Polling** – Clients can poll `/jobs/{jobId}` to retrieve current status and results.  

> 💡 Tip: Use a lightweight in‑memory queue for small deployments and a Redis‑backed queue for scaling.  

> ⚠️ Note: Jobs that exceed the configured timeout are automatically marked as `failed` and logged for debugging.  

---

## Export & Reporting  
### What it does  
- Generates downloadable CSV or XLSX files for leads, contacts, and campaign metrics.  

### Why it matters  
- Enables data portability and offline analysis.  
- Supports compliance with data‑export regulations.  

### How it works  
1. **Filter selection** – Users choose filters (status, country, sector, etc.) via the UI.  
2. **Export request** → `/exports` with filter payload.  
3. The server creates a background job that queries the database, applies filters, and writes the file.  
4. Once finished, the job returns a download URL and records the export in the system for future reference.  

> 💡 Tip: Include a “preview” endpoint that returns the first 10 rows so users can verify the export before downloading.  

> ⚠️ Note: Exports that include Do‑Not‑Call numbers can be toggled off; the system respects the user’s choice.  

---

## Contact Lifecycle Management  
### What it does  
- Provides CRUD operations for individual contacts and bulk actions (verify, blacklist, delete).  

### Why it matters  
- Keeps the lead database clean and compliant with email best practices.  

### How it works  
- **Create/Update** – POST/PUT to `/contacts`; optional `verify=true` flag triggers immediate verification.  
- **Bulk Verify** – POST `/contacts/verify` with a list of IDs or a filter query; if >30 contacts, a background job is spawned.  
- **Blacklist** – POST `/blacklist` with email and reason; bulk blacklist via `/blacklist/bulk`.  
- **Delete** – DELETE `/contacts` with IDs or filter; bulk deletion is atomic.  

> 💡 Tip: Show a confirmation dialog before bulk deletion to prevent accidental data loss.  

> ⚠️ Note: The system enforces that the `name` field cannot be cleared when editing a company.  

---

## Error Handling & Validation  
### What it does  
- Validates input data, checks for missing LLM API keys, and returns meaningful HTTP errors.  

### Why it matters  
- Prevents silent failures and guides users to resolve issues quickly.  

### How it works  
- **Missing LLM Key** – Any request that requires AI returns `422 Unprocessable Entity` with a message: “LLM API key not configured. Please add it in Configuration.”  
- **Invalid Email Syntax** – Verification endpoint returns `422` with details.  
- **Blacklisted Email** – Verification endpoint returns `409 Conflict`.  
- **Unknown Numbers** – When the AI generates numeric values, the server cross‑checks against the source context; unknown numbers trigger a warning in the response.  

> 💡 Tip: Display validation errors inline next to the offending field in the UI.  

> ⚠️ Note: All errors are logged with request context for audit purposes.  

---

## User Permissions & Roles  
### What it does  
- Controls access to features such as campaign creation, bulk operations, and system configuration.  

### Why it matters  
- Ensures that only authorized users can perform sensitive actions (e.g., deleting contacts, editing system settings).  

### How it works  
- **Roles** – Admin, Manager, User.  
- **Permission matrix** – Each role has a set of allowed endpoints.  
- **Enforcement** – Middleware checks the JWT token’s role before processing the request.  

> 💡 Tip: Provide an admin dashboard where roles can be assigned and audited.  

> ⚠️ Note: The system does not allow a non‑admin to add or remove LLM API keys.  

---

## Enrichment Engine  
### What it does  
The Enrichment Engine crawls target websites, extracts contact information, verifies email addresses (optionally via SMTP), and enriches records with people‑data from configurable sources such as corporate registries. Filters can be applied on **title**, **seniority level**, and **department** to keep the data set focused.  

### Why it matters  
* **Higher conversion** – Sales teams receive only the contacts that match their ideal buyer profile.  
* **Data hygiene** – Automatic verification reduces bounce rates and protects sender reputation.  
* **Time savings** – One‑click enrichment replaces manual research, letting reps focus on outreach.  

### How it works (step‑by‑step)  
```mermaid
flowchart TD
    A[Start Enrichment Job] --> B{Select Source}
    B -->|Website| C[Crawl pages & extract emails]
    B -->|Registry| D[Query API for people data]
    C --> E[Apply Title/Level/Dept filters]
    D --> E
    E --> F{Verify Emails?}
    F -->|Yes| G[SMTP verification (optional)]
    F -->|No| H[Skip verification]
    G --> I[Mark successful / failed]
    H --> I
    I --> J[Retry previously failed enrichments (optional)]
    J --> K[Store enriched contacts in CRM]
    K --> L[Job complete]
```

---

## Export Management  
### What it does  
Users can **export filtered lists of companies** (or contacts) to CSV, Excel, or plain‑text formats. Export jobs can be **recorded** so the generated file is saved in the database, linked to the exported entity type, and the API response includes an **Export‑ID** and total **record count**.  

### Why it matters  
* **Auditability** – Recorded exports provide a permanent audit trail for compliance and reporting.  
* **Avoid duplicate outreach** – The system tracks which contacts have already been exported and can automatically flag them to prevent re‑contact.  
* **Flexible data sharing** – Multiple file formats and custom filters let teams share exactly the data they need.  

### How it works (step‑by‑step)  

1. **Select entity** – Choose *Companies* or *Contacts* as the export target.  
2. **Apply filters** – Use built‑in filters (country, city, sector, source, website presence, contact presence, export status) and optional **limit** on rows.  
3. **Choose format** – CSV, Excel (`.xlsx`/`.xlsm`) or TXT.  
4. **Set “record” flag** – If true, the file is persisted and linked to the entity type.  
5. **Submit request** – API returns:  
   * `Export-ID` header – unique identifier for later retrieval.  
   * `X-Total-Count` header – total rows exported.  
6. **Download / preview** – Users can list, preview (paginated), download, or delete the export. Deleting removes the associated “exported” markers from contacts.  

> 💡 **Tip** – Combine the *export status* filter with “already exported = false” to generate a clean list for the next outreach wave.  

---

## Historic Export Import  
### What it does  
The platform can **register a historic export file**. It parses the uploaded file, extracts **unique email addresses**, matches them against existing contacts, records the file, and tags matched contacts with an **“export”** label.  

### Why it matters  
* **Data consolidation** – Legacy lists can be merged into the current CRM without duplicate contacts.  
* **Traceability** – Tagging shows which contacts originated from which historic export.  

### How it works (step‑by‑step)  

1. **Upload file** – Accepted formats: `.csv`, `.txt`, `.xlsx`, `.xlsm`; max size **50 MiB**.  
2. **Parse** – Detect delimiter (CSV/TXT) or sheet structure (Excel).  
3. **Extract emails** – Deduplicate to a unique set.  
4. **Match** – Compare each email to existing contacts; create new contacts if none found.  
5. **Record** – Store the file metadata and link to the matched contacts.  
6. **Tag** – Apply an “export” tag to all matched contacts for future filtering.  

> ⚠️ **Note** – Files exceeding 50 MiB are rejected; ensure your historic list is split before upload.  

---

## File Preview & Pagination  
### What it does  
Exported files can be **previewed** directly in the UI. For Excel workbooks, the preview shows **sheet names**, **row counts**, **column headers**, and a **sample of rows**. For CSV/TXT files, the system auto‑detects the delimiter, reads headers, and returns a **paginated slice** of rows.  

### Why it matters  
* **Quick validation** – Users can confirm the export contains the expected columns and data before downloading.  
* **Performance** – Pagination avoids loading massive files into the browser.  

### How it works (process)  

| Step | Action | Result |
|------|--------|--------|
| 1 | Request preview endpoint with `file_id` and `page` parameters | Server loads file metadata |
| 2 | Detect file type | Determines Excel vs CSV/TXT |
| 3 | For Excel: read sheet list → return selected sheet’s header & first N rows | UI shows sheet selector |
| 4 | For CSV/TXT: sniff delimiter → parse headers → fetch rows for requested page | UI displays table view |
| 5 | Return `X-Total-Count` header for total rows | Pagination controls are enabled |

---

## Device Enrollment & Quota Management (Admin) – Expanded  
### What it does  
Agents **enroll devices** using a one‑time code, receive a unique token, and connect to a central **hub**. The hub enforces **daily quotas** for contacts, phones, emails, calls, and meetings per device, tracks usage, and provides a **heartbeat API** for status reporting.  

### Why it matters  
* **Resource control** – Prevents any single device from exhausting shared limits.  
* **Operational visibility** – Heartbeat data gives admins real‑time insight into device health and quota consumption.  

### How it works (workflow)  

```mermaid
flowchart LR
    A[Agent requests enrollment code] --> B[System generates one‑time code]
    B --> C[Agent enters code on device]
    C --> D[Hub issues unique token]
    D --> E[Device connects to hub]
    E --> F[Hub validates token & assigns quota bucket]
    F --> G[Heartbeat API called every N minutes]
    G --> H[Hub records status & usage stats]
    H --> I[Quota checks on each operation (contact add, email send, etc.)]
    I --> J{Quota exceeded?}
    J -->|Yes| K[Reject operation & return quota‑denied]
    J -->|No| L[Allow operation & decrement daily counter]
```

> 💡 **Tip** – Use the **status endpoint** to monitor “pool waiting count” and identify devices that are throttled by quota limits.  

---

## Inbound Lead Capture Form  
### What it does  
A public form lets prospects submit **inbound leads**. The form enforces **consent**, validates phone numbers, and automatically creates or updates **contact** and **company** records in the CRM.  

### Why it matters  
* **Compliance** – Explicit consent satisfies GDPR/CCPA requirements.  
* **Data quality** – Real‑time validation reduces malformed entries.  

### How it works (step‑by‑step)  

1. User fills form → JavaScript validates required fields and consent checkbox.  
2. Phone number is parsed with a lib‑based validator (E.164 format).  
3. Backend checks **IP rate limit** – max one submission per 20 seconds per IP.  
4. Honeypot field must remain empty; otherwise the request is discarded.  
5. If validation passes, the system **upserts** the contact and company.  

> ⚠️ **Note** – The honeypot field is invisible to humans but traps bots; ensure it stays hidden in the UI.  

---

## Hub Key Reservation & Release  
### What it does  
Agents can **reserve** and **release** keys of various kinds (contact, phone, company) through the hub API, respecting per‑day quotas. The hub handles conflicts atomically and reports counts of **granted**, **denied**, and **quota‑denied** reservations.  

### Why it matters  
* **Collision avoidance** – Guarantees unique assignment of resources across distributed agents.  
* **Quota enforcement** – Prevents a single agent from monopolizing shared keys.  

### How it works (process)  

| Action | Request | Response |
|--------|---------|----------|
| Reserve key | `POST /hub/reserve` with `type` and `identifier` | `{granted: true, remainingQuota: X}` or `{granted: false, reason: "quota‑denied"}` |
| Release key | `POST /hub/release` with same payload | `{released: true}` |
| Bulk reserve | `POST /hub/reserve/batch` | Summary of counts (granted/denied/quota‑denied) |

The hub uses **database transactions** to ensure that two agents cannot reserve the same key simultaneously.  

---

## Global Blacklist & Do‑Not‑Call Sync  
### What it does  
Agents can push updates to **email/domain blacklists** and **do‑not‑call (DNC) lists**. Changes are propagated instantly to **all connected hubs**.  

### Why it matters  
* **Regulatory compliance** – Centralized blacklist enforcement helps meet anti‑spam and tele‑marketing regulations.  
* **Consistency** – All agents work from the same up‑to‑date exclusion lists, reducing accidental outreach.  

### How it works (step‑by‑step)  

1. Agent adds/removes entries via UI or API.  
2. Hub writes changes to a shared store.  
3. Hub broadcasts an **update event** to all connected devices.  
4. Each device refreshes its local blacklist/DNC cache.  

> 💡 **Tip** – Schedule a nightly full sync to reconcile any missed incremental updates.  

---

## License & Network Management (NetBird)  
### What it does  
Endpoints expose **license status**, **activation**, **purchase initiation**, and **network configuration** for the NetBird VPN service. Admin‑only routes allow viewing/updating **network keys** and listing **agent keys**.  

### Why it matters  
* **Secure connectivity** – NetBird provides encrypted tunnels for remote agents.  
* **Central control** – Admins can rotate keys and monitor license health from the same console.  

### How it works (overview)  

| Endpoint | Admin‑only? | Primary Function |
|----------|-------------|------------------|
| `/license/status` | No | Returns current license validity and expiry. |
| `/license/activate` | No | Accepts activation token, activates the license. |
| `/license/purchase` | No | Initiates a purchase flow (returns payment URL). |
| `/netbird/config` | Yes | Retrieves or updates network configuration (e.g., CIDR, DNS). |
| `/netbird/keys` | Yes | Lists all agent keys; allows revocation. |

---

## Email Account Administration  
### What it does  
Users can **add, configure, and manage multiple email accounts** (SMTP/IMAP). Features include connectivity testing, pausing/resuming accounts, inbox synchronization, sending test emails, and setting **usage limits** per account.  

### Why it matters  
* **Multi‑channel outreach** – Different accounts can be used for varied campaigns or domains.  
* **Reliability** – Testing and pause/resume controls help maintain deliverability.  

### How it works (step‑by‑step)  

1. **Add account** – Provide SMTP/IMAP host, port, credentials, and optional usage limits.  
2. **Test connectivity** – “Test SMTP” and “Test IMAP” buttons send a handshake request; success is shown in UI.  
3. **Sync inbox** – If enabled, the app pulls recent messages via IMAP and stores metadata.  
4. **Pause/Resume** – Toggle switches set the account status; paused accounts are excluded from sending pipelines.  
5. **Send test email** – Generates a message with **open‑tracking pixel** and an **unsubscribe link**; delivery status is reported back.  

> ⚠️ **Note** – Open‑tracking works only if the recipient loads images; advise users to test with a real mailbox.  

---

## AI‑Powered Profile Editor  
### What it does  
The profile screen lets users define **AI‑generated content fields** (company name, website, summary, offer, audience, tone, technical sheet, FAQ, objections, rules, booking link, signature, language). The backend returns the **length of the generated site text** so users can gauge content volume.  

### Why it matters  
* **Rapid copy creation** – Sales reps can generate personalized outreach copy without manual writing.  
* **Consistency** – Standardized fields ensure brand‑aligned messaging across campaigns.  

### How it works (process)  

1. User fills the profile form with prompts (e.g., “tone: professional, audience: CTOs”).  
2. On **Generate**, the AI service produces text for each field.  
3. The response includes a **character count** for the full site text.  
4. Users can edit any field before saving; the final profile is stored and linked to future campaigns.  

> 💡 **Tip** – Keep the **language** field aligned with the target market to improve AI relevance.  

---

## Odoo ERP Integration  
### What it does  
Allows Prospector to **push and pull data** from an Odoo instance. Users configure the connection by providing a **base URL** and an **API key** (must start with `apk_`). Additional toggles control SSL verification, enable/disable the integration, set polling commands, auto‑push leads, and pull exclusion lists. The polling interval is configurable between **5 seconds** and **600 seconds**.  

### Why it matters  
* **Unified data** – Sales activities in Prospector automatically enrich Odoo CRM records.  
* **Automation** – Auto‑push of inbound leads reduces manual entry.  

### How it works (step‑by‑step)  

1. **Enter connection settings** – Base URL, API key (`apk_…`), SSL verification toggle.  
2. **Enable integration** – Switch on; select which modules (leads, exclusions) to sync.  
3. **Set polling interval** – Choose a value between 5‑600 s; lower values give near‑real‑time sync.  
4. **Save** – System validates the API key format and attempts a test request.  
5. **Run** – Background job polls Odoo at the defined interval, pulling new leads and pushing updates.  

> ⚠️ **Note** – Disabling SSL verification is only recommended for internal testing environments.

## Odoo Integration Overview  
### What it does  
- Presents a **list view** of every Odoo connection with detailed metadata (ID, name, base URL, API key status, SSL verification, polling, auto‑push, exclusion flag, version, company name, timestamps, error messages, synced counts).  
- Allows **connection testing**, **one‑click push/pull** of campaign data and exclusion lists, and a **synchronization wizard** for selective data transfer.  

### Why it matters  
- Keeps Prospector and Odoo in sync without manual exports/imports.  
- Reduces data duplication and ensures that campaign activities reflect the latest company/lead information.  

### How it works  
1. **Connection List**  
   - Each row shows real‑time status and error messages.  
   - Users can toggle *enabled* or *SSL verification* per connection.  

2. **Test Connection**  
   - Sends a lightweight request to the Odoo server.  
   - Returns:  
     - `success: true/false`  
     - `message`: includes Odoo version and company name  
     - `data`: any additional server payload  

3. **One‑Click Actions**  
   - **Push Campaign** – uploads current campaign data to the selected Odoo instance.  
   - **Pull Exclusions** – downloads the latest exclusion list from Odoo.  
   - Both actions handle Odoo‑specific errors gracefully, displaying user‑friendly messages.  

4. **Synchronization Wizard**  
   - **Select Connection** – defaults to the first enabled one if none chosen.  
   - **Scope Selection** – choose company or contact IDs, or apply filters.  
   - **Optional Limits** – set a maximum number of records.  
   - **Sync Mode** – `new only`, `full`, or `partial`.  
   - **Lead Mode** – `company`, `contact`, or `none`.  
   - **Status Filter** – restrict by lead status.  
   - **Launch** – creates a background job, returns a job ID and initial status.  

> 💡 Tip: Use the *auto‑push* flag to keep campaign data in Odoo updated automatically after each sync.

---

## Onboarding Wizard  
### What it does  
Collects essential user profile data (user type, main and additional countries, team size, goal, language) and configures sourcing mode based on country capabilities.  

### Why it matters  
- Personalizes the Prospector experience from day one.  
- Ensures that the sourcing engine operates within the user’s regional constraints.  

### How it works  
1. **Step 1 – User Type**  
   - Options: Sales Rep, Manager, Analyst, etc.  

2. **Step 2 – Geographic Scope**  
   - Main country + optional additional countries.  

3. **Step 3 – Team & Goal**  
   - Input team size and primary objective (e.g., “Generate 200 leads/month”).  

4. **Step 4 – Language Preference**  
   - Sets UI language and default email templates.  

5. **Step 5 – Sourcing Mode**  
   - Auto‑detected based on country capabilities (e.g., GDPR‑compliant mode for EU).  

> ⚠️ Note: The wizard must be completed before accessing advanced sourcing features.

---

## Contact Import & Normalization  
### What it does  
Imports contact lists from CSV, TXT, XLSX, and XLSM files, auto‑detects key columns, normalizes phone numbers, scores contacts, and merges duplicates.  

### Why it matters  
- Speeds up lead onboarding.  
- Guarantees data consistency and quality across campaigns.  

### How it works  
1. **File Upload** – user selects file type.  
2. **Column Detection** – system scans for `phone`, `email`, `first_name`, `last_name`, `company`, `job_title`.  
3. **Phone Normalization** – calls the **Phone Normalization API** (single or batch).  
4. **Scoring** – assigns a relevance score based on email domain, company size, and activity.  
5. **Duplicate Merging** – deduplicates by email or name.  
6. **Import Confirmation** – shows a preview and allows user to confirm.  

> 💡 Tip: Use the *batch* mode for large files to reduce API calls.

---

## Phone Normalization API  
### What it does  
Standardizes phone numbers to E.164 format, validates country codes, and returns a normalized string or error.  

### Why it matters  
- Eliminates dialing errors and improves deliverability of SMS or voice outreach.  

### How it works  
- **Endpoint**: `/api/phone/normalize`  
- **Request**: `POST { "numbers": ["+1 555 1234", "555-1234"] }`  
- **Response**:  
  ```json
  {
    "normalized": ["+15551234", "+15551234"],
    "errors": [null, "Invalid country code"]
  }
  ```  

> ⚠️ Note: The API enforces a maximum of 100 numbers per request.

---

## Do‑Not‑Call (DNC) List Management  
### What it does  
- Uploads DNC lists via CSV.  
- Manually adds phone numbers with reason and country.  
- Provides a searchable endpoint with pagination.  

### Why it matters  
- Ensures compliance with telemarketing regulations.  
- Prevents wasted outreach effort on blocked numbers.  

### How it works  
1. **CSV Upload** – columns: `phone`, `reason`, `country`.  
2. **Manual Entry** – form with the same fields.  
3. **Endpoint** – `/api/dnc` supports `GET` (list, filter by country), `POST` (add), `DELETE` (remove).  
4. **Pagination** – `limit` and `offset` query parameters.  

> 💡 Tip: Use the import feature during onboarding to preload your existing DNC list.

---

## AI Research Module  
### What it does  
Provides a chat interface for step‑by‑step company research, generating structured dossiers and full reports.  

### Why it matters  
- Automates deep market intelligence gathering.  
- Saves analysts hours of manual research.  

### How it works  
1. **Start Chat** – user initiates a new conversation.  
2. **Send Prompt** – e.g., “Research Acme Corp in Germany.”  
3. **Processing** – LLM runs, returns status (`running`, `done`).  
4. **Result** – structured dossier (name, domain, country, sector, contacts, report).  
5. **Persist** – chat history stored; can be listed, viewed, or deleted.  

> ⚠️ Note: Each research request consumes LLM credits; monitor usage in the dashboard.

---

## Research Chat Persistence  
### What it does  
Stores all chat sessions, allowing users to revisit, export, or delete conversations.  

### Why it matters  
- Enables knowledge reuse and audit trails.  
- Facilitates collaboration across teams.  

### How it works  
- **List Endpoint**: `/api/research/chats` returns recent chats.  
- **View Endpoint**: `/api/research/chats/{id}` returns full conversation.  
- **Delete Endpoint**: `/api/research/chats/{id}` (permanent removal).  

> 💡 Tip: Export chats to PDF for sharing with stakeholders.

---

## AI Configuration Validation  
### What it does  
Checks that an LLM API key is present and valid before allowing research.  

### Why it matters  
- Prevents runtime errors and provides clear feedback to the user.  

### How it works  
- On app start or research initiation, the system sends a lightweight request to the LLM provider.  
- If the key is missing or invalid, an error message is displayed:  
  ```
  "LLM API key is missing. Please configure it in Settings > AI."
  ```  

> ⚠️ Note: The validation step is skipped if the user has disabled AI features.

---

## Dossier Management  
### What it does  
Stores AI‑generated company dossiers, deduplicated by domain or normalized name, with notes, contact count, and raw AI report.  

### Why it matters  
- Creates a searchable knowledge base of target companies.  
- Avoids redundant research and saves time.  

### How it works  
1. **Save Dossier** – triggered after a research job completes.  
2. **Deduplication** – compares domain and normalized name.  
3. **Storage** – fields: `name`, `domain`, `notes`, `contact_count`, `raw_report`.  
4. **Search** – free‑text query on `name`, `domain`, or `sector`.  
5. **Pagination** – `limit`/`offset`; total count returned in `X-Total-Count`.  

> 💡 Tip: Tag dossiers with custom labels for quick filtering.

---

## AI Research Endpoint Capabilities  
### What it does  
Exposes the available tools, data sources, and configuration options for AI research.  

### Why it matters  
- Allows developers to programmatically discover what the AI can do.  

### How it works  
- **Endpoint**: `/api/research/capabilities`  
- **Response**:  
  ```json
  {
    "tools": ["web_search", "data_fetch"],
    "data_sources": ["Brave", "DuckDuckGo"],
    "web_search_config": {
      "brave_api_key": "present",
      "duckduckgo_blocked": false
    },
    "supported_options": ["limit", "max_steps", "source_types"]
  }
  ```  

> ⚠️ Note: The list of supported options is used for sanitisation in subsequent requests.

---

## Options Sanitisation  
### What it does  
Filters and validates options sent to the AI, ensuring only known keys are accepted and values are within bounds.  

### Why it matters  
- Protects the system from malformed or malicious input.  

### How it works  
- **Known Keys**: `limit`, `max_steps`, `source_types`.  
- **String Trimming**: removes leading/trailing whitespace.  
- **Numeric Clamping**:  
  - `limit`: 1–200  
  - `max_steps`: 4–40  
- **List Size**: maximum 30 items for any list option.  

> 💡 Tip: Use the sanitised payload in the research request to guarantee success.

---

## Multi‑Source Search Jobs  
### What it does  
Runs asynchronous searches across selected countries, sectors, and source types, returning results as Excel files.  

### Why it matters  
- Enables large‑scale, cross‑regional lead generation without manual effort.  

### How it works  
1. **Job Creation**  
   - User selects: `countries`, `sectors`, `source_types`.  
   - System validates each against known providers.  
2. **Background Processing**  
   - Job status endpoint reports: `progress`, `current_step`, `alive`, `stalled`.  
3. **Completion**  
   - Results downloadable as `.xlsx`.  
4. **Resume**  
   - If a job fails or is interrupted, the user can resume it; finished or running jobs cannot be resumed.  

> ⚠️ Note: The system tracks email verification status, source, and country for each contact, providing aggregated statistics.

---

## Statistics & Reporting  
### What it does  
Provides counts by status, source, country, and daily activity, and displays recent jobs.  

### Why it matters  
- Gives teams insight into outreach health and campaign performance.  

### How it works  
- **Endpoint**: `/api/analytics`  
- **Response**:  
  ```json
  {
    "by_status": {"verified": 120, "invalid": 15, "pending": 30},
    "by_source": {"LinkedIn": 80, "Email": 70},
    "by_country": {"DE": 50, "US": 100},
    "daily_activity": [{"date":"2024-12-01","count":30}, ...]
  }
  ```  

> 💡 Tip: Use the dashboard widgets to monitor daily activity trends and adjust sourcing strategies accordingly.

## Email List Import & Normalisation  

### What it does  
Allows users to bring in bulk email addresses from a variety of sources—plain text, CSV, TXT, or XLSX files—into Prospector for immediate use in campaigns.

### Why it matters  
A clean, verified list is the foundation of any successful outreach. Importing directly into the app eliminates manual copy‑paste errors and speeds up campaign setup.

### How it works  
1. **Choose source** – Paste a block of text or click *Upload* to select a file.  
2. **Extraction** – The app scans the input for email patterns and pulls them into a temporary list.  
3. **Deduplication** – Duplicate addresses are removed automatically.  
4. **Blacklist filtering** – Addresses on the internal blacklist are flagged and excluded.  
5. **SMTP verification** – Each address is checked against its mail server; results are marked *Valid*, *Invalid*, or *Risky*.  
6. **Risk assessment** – A score (0‑100) is assigned based on domain reputation and bounce history.  
7. **Result delivery** – Users can view the processed list in‑app or download a JSON or XLSX file for later use.  

> 💡 Tip: Use the *Risk assessment* column to decide whether to send a test email before a full campaign.

```mermaid
flowchart TD
    A[Start Import] --> B[Extraction]
    B --> C[Deduplication]
    C --> D[Blacklist Filter]
    D --> E[SMTP Verification]
    E --> F[Risk Assessment]
    F --> G[Export Options]
```

---

## Email Tracking & Unsubscribe Handling  

### What it does  
Tracks opens and clicks for every email sent from Prospector and processes unsubscribe requests through a lightweight web endpoint.

### Why it matters  
Accurate engagement metrics help refine messaging, while honoring unsubscribe requests keeps your sender reputation healthy and compliant with regulations.

### How it works  
- **Tracking pixels** – A tiny invisible image is embedded in each email; when the recipient opens the message, the pixel fires and records the event.  
- **Click‑through redirects** – Links are wrapped in a redirect URL that logs the click before forwarding the user to the intended destination.  
- **Campaign metrics** – Open and click rates are displayed in real‑time on the campaign dashboard.  
- **Unsubscribe endpoint** – A simple URL (e.g., `https://prospector.app/unsubscribe?email=...`) records the action, updates the lead status to *unsubscribed*, and removes the address from future sends.  

> ⚠️ Note: The unsubscribe endpoint must be publicly reachable; otherwise, requests will fail and the lead will remain active.

---

## Account Recovery & Security  

### What it does  
Provides a one‑time recovery key for password resets and a secure way to change account credentials.

### Why it matters  
Ensures that only the rightful owner can regain access, even if the password is forgotten, while keeping the recovery key protected.

### How it works  
1. **Password change** – Users enter the current password, a new password (≥ 8 characters), and confirm it.  
2. **Recovery key generation** – A unique key is created, displayed once, and can be copied or downloaded.  
3. **Regeneration** – Generating a new key invalidates the previous one automatically.  
4. **Recovery flow** – If the password is lost, the user enters the recovery key to reset the password.  

> 💡 Tip: Store the recovery key in a password manager; it is the only way to regain access if you forget your password.

---

## Agent Invitation & Management  

### What it does  
Creates unique invitation codes for new agents, tracks agent status, and enforces a maximum number of agents.

### Why it matters  
Keeps the team organized, limits access to authorized users, and provides a clear audit trail of who can use the platform.

### How it works  
- **Invitation code** – Generated once, shown only once, and copied to the clipboard.  
- **Optional network hub** – The code can include a hub identifier for multi‑tenant setups.  
- **Agent states** – Badges display *En attente* (pending), *Utilisée* (active), or *Révoquée* (revoked).  
- **Revocation** – A confirmation dialog protects against accidental revocation.  
- **Agent limit** – The UI shows current usage versus the default limit of 100 agents.  

> ⚠️ Note: Exceeding the agent limit will block new invitations until an agent is removed or the limit is increased.

---

## Contact Activity Dashboard  

### What it does  
Visualises every interaction a contact has had with a campaign, including calls, emails, and status changes.

### Why it matters  
Provides a quick, at‑a‑glance understanding of where each lead stands, enabling timely follow‑ups.

### How it works  
- **Tags** – Indicate *Called*, *Emailed*, *Replied*, *Interested*, etc.  
- **Interaction count** – Shows how many times the lead has been contacted.  
- **Last activity date** – Highlights recent engagement.  
- **Current status** – Displays *New*, *In‑Progress*, *Closed*, or *Unsubscribed*.  

---

## Network Status & Agent Badges  

| Badge | Meaning | Trigger |
|-------|---------|---------|
| **Réseau connecté** | Network is fully configured | Licence/network endpoint returns success |
| **Réseau en cours de connexion…** | Network is initializing | Endpoint in progress |
| **Réseau non configuré** | No network settings | Endpoint missing |

| Agent Badge | Meaning | Action |
|-------------|---------|--------|
| **En attente** | Invitation pending | Awaiting acceptance |
| **Utilisée** | Agent active | Can send emails/calls |
| **Révoquée** | Agent revoked | No longer has access |

---

## Real‑Time Loading Feedback  

### What it does  
Displays spinners during asynchronous operations such as saving settings, generating keys, or creating invitations.

### Why it matters  
Provides users with immediate visual confirmation that their action is being processed, reducing uncertainty and preventing duplicate submissions.

---

## AI‑Powered Email Personalisation  

### What it does  
Generates or refines email content using AI, inserts dynamic variables, and offers quick prompts for tone and structure.

### Why it matters  
Speeds up campaign creation, ensures consistency, and increases the likelihood of engagement.

### How it works  
1. **Prompt** – User selects a template or writes a draft.  
2. **AI suggestions** – The assistant offers edits like “Plus court” or “Ajouter une proposition de rendez‑vous”.  
3. **Dynamic variables** – Placeholders such as `{{first_name}}`, `{{company}}`, and `{{booking_link}}` are inserted automatically.  
4. **Keyboard shortcut** – `Ctrl+Enter` sends the email directly from the editor.  

> 💡 Tip: Use the *Add booking link* prompt to embed a calendar invite automatically.

---

## Call Copilot & Script Editor  

### What it does  
Provides AI‑generated call scripts tailored to each lead, real‑time chat interaction, and a preview of the final script.

### Why it matters  
Reduces the time agents spend preparing calls and improves consistency across the team.

### How it works  
- **Script generation** – Input lead data and desired tone; the assistant outputs a structured script.  
- **Quick‑insert prompts** – “Il dit que c'est trop cher” or “Refresh script” can be triggered instantly.  
- **Chat history** – All messages are stored; assistant replies can include warnings.  
- **Preview button** – Renders a formatted script with hooks, sections, closing text, and highlights missing phone numbers.  

```mermaid
flowchart TD
    A[Lead Data] --> B[AI Script Generator]
    B --> C[Script Output]
    C --> D[Preview]
    D --> E[Send to Agent]
```

---

## Campaign Metrics & To‑Do Panel  

### What it does  
Shows campaign progress bars, totals of sent emails/calls, replies, interested contacts, and filters activity by time windows.  
The “To‑do now” panel lists actionable items such as late callbacks, unread replies, AI‑drafts awaiting validation, and upcoming meetings.

### Why it matters  
Keeps teams focused on high‑impact tasks and ensures no lead falls through the cracks.

### How it works  
- **Progress bars** – Visual representation of each campaign’s completion status.  
- **Filters** – 7, 30, or 90‑day windows to drill down into recent activity.  
- **To‑do items** – Each item links directly to the relevant section (e.g., *Unread reply* opens the inbox).  

> ⚠️ Note: The “To‑do now” panel updates in real time; refreshing the page is not required.

---

## Export & Reporting  

### What it does  
Allows users to export campaign data and call scripts in CSV or PDF formats, and integrates with external email providers and CRMs.

### Why it matters  
Facilitates reporting, data sharing, and seamless migration to other tools.

### How it works  
- **Export button** – Choose format (CSV or PDF).  
- **Integration settings** – Configure API keys for email providers or CRMs; the app will push data automatically.  

---

## Campaign Cards  
### What it does  
Campaign cards give users a snapshot of each outreach campaign. Each card displays:  

| Element | Description |
|---|---|
| **Name** | The title the user assigned to the campaign. |
| **Status badge** | Colour‑coded label – *draft*, *active*, *paused* or *completed*. |
| **Progress bar** | Visual indicator calculated as **contacts done ÷ total leads**. |
| **Summary line** | Counts of **contacted**, **remaining**, **emails sent**, **replies**, **calls**, and **interested leads**. |

### Why it matters  
- **Quick health check** – sales managers can see at a glance whether a campaign is on track.  
- **Prioritisation** – the progress bar and status badge help agents decide which campaigns need attention.  
- **Data‑driven decisions** – the summary line surfaces key conversion signals (replies, calls, interest) without opening the full campaign view.

### How it works  
1. The app queries the local contact store for the campaign’s lead list.  
2. It aggregates interaction events (email sent, call logged, reply received).  
3. The UI component renders the badge, computes the progress percentage, and builds the summary line.  
4. When the user clicks a card, the full campaign dashboard loads, preserving the current filter state.

> 💡 **Tip** – Hover over the progress bar to see a tooltip with exact numbers (e.g., “342 / 1 200 contacts (28 %)”).

---

## Stat Cards  
### What it does  
Stat cards sit on the dashboard and surface the most important outreach metrics:  

| Metric | Icon | Colour tone |
|---|---|---|
| Emails sent | 📧 | Brand‑primary |
| Calls made | 📞 | Brand‑secondary |
| Phone‑interested leads | 🤝 | Success‑green |
| Total leads contacted | 👥 | Neutral‑gray |

Each card shows a formatted number, an optional hint (e.g., “+12 % vs yesterday”), and uses colour‑coded tones to draw attention to growth or decline.

### Why it matters  
- **Instant KPI visibility** – agents don’t need to open reports to know today’s performance.  
- **Motivation** – visual cues (green for up, red for down) create a gamified feel.  
- **Cross‑team alignment** – managers can share a screenshot of the dashboard as a status update.

### How it works  
- The dashboard service streams real‑time counters from the interaction log.  
- When a counter changes, the corresponding stat card re‑renders with a subtle pulse animation.  
- Hints are calculated by comparing the current value with the previous day’s value.

> ⚠️ **Note** – Stat cards only reflect data that has been successfully verified; unverified leads are excluded.

---

## Daily Activity Chart  
### What it does  
A stacked vertical bar chart visualises **emails** and **calls** per day over a selectable period (7 days, 30 days, custom range).  

- Bars are stacked: the lower segment = emails, the upper segment = calls.  
- Height scales dynamically to the maximum daily total in the selected window.  

### Why it matters  
- **Trend spotting** – see spikes in outreach activity and correlate them with campaign launches.  
- **Capacity planning** – identify days when agents are overloaded.  
- **Performance review** – compare activity before and after a process change.

### How it works  

```mermaid
flowchart TD
    A[User selects date range] --> B[Fetch daily interaction counts]
    B --> C[Calculate max total for scaling]
    C --> D[Render stacked bar chart]
    D --> E[Hover tooltip shows exact email/call numbers]
```

> 💡 **Tip** – Click a bar to filter the recent contacts list to that specific day.

---

## Reminders List  
### What it does  
Shows upcoming callbacks with:  

- **Campaign name**  
- **Phone number** to dial  
- **Badge** indicating timeliness: *late* (bad tone) or *on time* (warn tone)

### Why it matters  
- **Never miss a follow‑up** – agents can prioritize overdue callbacks.  
- **Clear visual cue** – colour‑coded badges make urgency obvious at a glance.

### How it works  
1. The reminders engine pulls scheduled callbacks from the campaign scheduler.  
2. It compares each callback’s timestamp with the current time.  
3. Badges are rendered with the appropriate tone (red for late, orange for on‑time).  
4. Clicking a reminder opens the contact’s detail pane and pre‑populates a call script.

---

## Recent Contacts List  
### What it does  
Lists the last interactions, distinguishing between **mail** and **phone** via icons. Each row displays:  

- Who was contacted (agent name)  
- Interaction label (e.g., “Follow‑up email”)  
- Campaign name  
- Timestamp (e.g., “2026‑12‑20 14:32”)  

### Why it matters  
- **Contextual recall** – agents can quickly see the most recent touchpoint before making a new outreach.  
- **Audit trail** – provides a lightweight history without opening full logs.  

### How it works  
- The UI subscribes to the interaction event stream.  
- New events prepend to the list; the list is capped at the most recent 20 entries.  
- Icons are chosen based on the event type (envelope for email, handset for call).  

> ⚠️ **Note** – The list updates only after the asynchronous write to the local store succeeds, ensuring consistency.

---

## Loading Feedback (Buttons & Links)  
### What it does  
During any asynchronous operation (e.g., importing leads, syncing with the hub), affected buttons and links become **disabled** and display a **spinner**.  

### Why it matters  
- **Prevents duplicate actions** – users cannot click twice and cause race conditions.  
- **Communicates progress** – the spinner signals that work is underway, reducing uncertainty.  

### How it works  
- The component watches a promise‑based “loading” flag.  
- When the flag is true, the element receives the `disabled` attribute and a CSS‑animated spinner replaces its label.  
- Once the promise resolves or rejects, the element returns to its normal state and, if applicable, shows a toast notification.

---

## CryptoOrbit Component  
### What it does  
Displays an ARIA‑labelled image that groups four cryptocurrency icons (Bitcoin, Ethereum, Solana, Tron) around a central core, visually indicating the **supported payment methods** for donations.  

### Why it matters  
- **Transparency** – users instantly see which crypto networks are accepted.  
- **Accessibility** – the ARIA label (“Bitcoin, Ethereum, Solana, Tron”) ensures screen readers convey the same information.  

### How it works  
- The component reads the **COINS** constant, which supplies each coin’s address, colour, and SVG icon.  
- It renders the icons in a circular layout with the central core acting as a visual anchor.  

> 💡 **Tip** – Hovering a coin shows a tooltip with its wallet address.

---

## Generic Dropdown Component  
### What it does  
Renders a trigger button; when opened, a floating panel appears either left‑aligned or right‑aligned, with configurable width. The panel closes automatically on outside click or **Escape** key.  

### Why it matters  
- **Consistent UI** – a single reusable dropdown ensures uniform behaviour across the app (e.g., selecting a campaign, choosing a filter).  
- **Keyboard accessibility** – Escape handling meets WCAG guidelines.  

### How it works  
1. Click the trigger → `open` state toggles.  
2. The panel is positioned using a portal to avoid overflow.  
3. Event listeners detect clicks outside the panel or the Escape key, resetting `open` to false.  

---

## Filter Chip Suite  
### What it does  
A collection of interactive chips that let users refine data views. Types include:  

| Chip type | Visual cue (inactive) | Visual cue (active) | Interaction |
|---|---|---|---|
| **Toggle‑chip** | Dashed border, muted text | Solid brand colour | Click toggles on/off |
| **Select‑chip** | Dashed border, muted text | Solid brand colour, check icon | Opens a searchable list |
| **Text‑chip** | Dashed border, muted text | Solid brand colour, inline input | Enter commits value |
| **Date‑chip** | Dashed border, muted text | Solid brand colour, calendar icon | Opens date picker |
| **Filter‑chip** (generic) | Dashed border, muted text | Solid brand colour, label | Click toggles, optional clear (✕) |

### Why it matters  
- **Fast filtering** – chips provide immediate visual feedback and can be combined for complex queries.  
- **Space‑efficient** – they occupy a single line while exposing rich interaction patterns.  

### How it works  
- Each chip maintains its own internal state (active/inactive, selected value).  
- When a chip changes, it emits a filter event that the parent list or chart consumes to refresh its data.  
- Clear buttons reset the chip to its default state and trigger a new data fetch.

> 💡 **Tip** – Use a **Toggle‑chip** for binary options (e.g., “Verified only”), and a **Select‑chip** when the list of values is known (e.g., “Campaign status”).

---

## Search Box Component  
### What it does  
A text input with a leading magnifying‑glass icon, a clear (X) button that appears when text is entered, and focus styling that highlights the border with the brand colour.  

### Why it matters  
- **Discoverability** – the icon signals search intent instantly.  
- **Efficiency** – the clear button lets users reset the query with one click.  

### How it works  
- On each keystroke, the component debounces the input (300 ms) and emits a `search` event.  
- When the input is non‑empty, the clear button becomes visible; clicking it empties the field and fires a `clear` event.  

---

## Date‑Chip Filters  
### What it does  
Allow users to specify either a **date range** or a **single day**. Internally, JavaScript `Date` objects are converted to ISO strings for API calls, while the UI shows the range in a human‑readable French format (e.g., “12 janv. 2026 – 18 janv. 2026”).  

### Why it matters  
- **Locale‑aware display** – French formatting matches the primary user base.  
- **API compatibility** – ISO strings ensure the backend receives a standardised date representation.  

### How it works  
1. User selects dates via a calendar pop‑over.  
2. The component stores the raw `Date` objects.  
3. On apply, it formats the display string and emits the ISO range to the parent filter manager.  

---

## Hub Connectivity & Synchronisation  
### What it does  
Agents can link their desktop app to a central hub, either automatically (when a private network appears) or manually (enter hub URL + enrollment code). The **connection card** shows:  

- Hub status: **online**, **offline**, or **not connected**  
- Private‑network status: **connected (IP)**, **connecting**, or **awaiting invitation code**  
- Key stats when connected: last sync timestamp, pending prospect lots, daily contact quota (or “unlimited”)  

Additional controls:  

| Control | Action |
|---|---|
| **Automatic sharing toggle** | Enables/disables auto‑share of newly validated contacts (ignores contacts already in active campaigns). |
| **Synchronize button** | Triggers a manual sync; success toast appears on completion. |
| **Share button** | Uploads up to 5 000 valid contacts; reports added vs ignored. |
| **Disconnect button** | Removes the agent after confirmation, preserving existing reservations. |

Error messages from the hub appear in a highlighted red box.

### Why it matters  
- **Collaboration** – agents contribute validated leads to a shared pool, expanding the prospect base.  
- **Control** – the toggle and manual share give agents granular privacy choices.  
- **Reliability** – real‑time status indicators keep users informed about connectivity health.

### How it works  
1. **Auto‑connect**: When the OS detects the private network, the app sends a discovery request; the hub replies with its URL and a temporary token.  
2. **Manual connect**: User inputs URL + enrollment code; the app validates the code via a secure endpoint and stores the session token.  
3. **Sync cycle**: A background job polls the hub for new prospect lots, merges them into the local store, and updates the connection card stats.  
4. **Share flow**: The app batches up to 5 000 contacts, sends them over HTTPS, and receives a summary response (added / ignored).  

> ⚠️ **Note** – Contacts that belong to campaigns marked *active* are never auto‑shared, even if the toggle is on.

---

## Feature Matrix  

| Module | Core capability | Key UI element | Primary benefit |
|---|---|---|---|
| Campaign Cards | Snapshot of campaign health | Card with badge, progress bar, summary | Fast status assessment |
| Stat Cards | KPI dashboard | Icon‑based cards with colour tones | Immediate performance insight |
| Daily Activity Chart | Visual trend analysis | Stacked vertical bar chart | Spot spikes & plan capacity |
| Reminders List | Callback management | List with timeliness badge | Prioritise overdue calls |
| Recent Contacts List | Interaction history | List with mail/phone icons | Context before next outreach |
| Loading Feedback | Action state clarity | Disabled button + spinner | Prevent duplicate actions |
| CryptoOrbit | Payment method display | ARIA‑labelled grouped icons | Transparent donation options |
| Generic Dropdown | Reusable selector | Trigger + floating panel | Consistent UI across app |
| Filter Chips (all types) | Data refinement | Toggle, select, text, date chips | Powerful, compact filtering |
| Search Box | Global search | Icon + clear button | Quick find & reset |
| Hub Connectivity | Shared lead pool | Connection card + sync/share controls | Collaboration with control |
| Date‑Chip Filters | Date range selection | Calendar pop‑over, French display | Locale‑aware, API‑ready dates |

---  

*All features above are built into the closed‑source **Prospector** desktop application for Windows and macOS.*

## Hub Connectivity & Synchronisation  
### What it does  
Keeps the desktop client in sync with the central hub, ensuring that contact data, licence status, and background job progress are always current.  

### Why it matters  
B2B prospecting relies on fresh data and real‑time updates. If the hub is out of sync, users may work on stale contacts or miss critical job completions, leading to wasted effort and inaccurate reporting.  

### How it works  
1. **Automatic polling** – Every ten seconds the client sends a lightweight request to the hub status endpoint.  
2. **Status display** – The UI shows the hub’s health, network connectivity, and licence type.  
3. **Conditional rendering** – The hub‑connection panel appears only for users with an **agent** licence, preventing accidental exposure on other workstations.  
4. **Manual connect** – When the user clicks *Connect*, the form validates that the **hub address** and **enrollment code** are non‑empty before enabling the button.  
5. **Auto‑share** – A toggle persists the `HUB_AUTO_SHARE` key to the settings endpoint. When enabled, the client automatically pushes new contacts to the hub.  
6. **Data filtering** – The `hub-share` API call only returns contacts with status **valid** and caps the batch at **5 000** records to avoid overloading the network.  

> 💡 Tip  
> Keep the hub panel visible while you’re actively importing or exporting contacts; the real‑time status bar will alert you to any connectivity hiccups instantly.

> ⚠️ Note  
> The auto‑share setting is only stored on the server; if the client crashes, the next launch will re‑fetch the value from the settings endpoint.

---

## Background Job Management  
### What it does  
Monitors long‑running server jobs (e.g., bulk verification, data enrichment) and allows users to resume stalled tasks.  

### Why it matters  
Large prospecting operations can take minutes or hours. Users need visibility into progress and the ability to recover from transient errors without restarting the entire process.  

### How it works  
| Job Property | Description |
|--------------|-------------|
| **kind** | Type of job (e.g., `verification`, `enrichment`). |
| **status** | One of `queued`, `running`, `done`, `error`. |
| **progress** | Percentage complete. |
| **current step** | Human‑readable step name. |
| **messages** | Optional diagnostic messages. |

1. The client polls the `/api/jobs` endpoint every few seconds.  
2. The UI displays a job card with the above properties.  
3. If a job is `error`, a **Resume** button triggers `POST /api/jobs/:id/resume`.  
4. Job results include per‑source counts, verification statistics, timing breakdowns, slowest operations, ignored sources, and source errors.  

> 💡 Tip  
> Use the *Resume* button only when the job is truly stalled; otherwise, let the server handle retries automatically.

---

## Internationalisation & Language Switching  
### What it does  
Allows users to change the entire application language on the fly.  

### Why it matters  
Prospector is used by global teams; localized terminology improves comprehension and reduces onboarding time.  

### How it works  
1. A globe‑icon button opens a dropdown with all supported languages.  
2. The current language is highlighted with a brand‑tinted background and a check‑mark icon.  
3. Selecting a language sends a request to the server; the response includes a new localisation bundle.  
4. The UI re‑renders with the new labels, and the choice persists across sessions via a cookie.  
5. The **label mapping** ensures that internal metric keys are presented in user‑friendly French (or any selected language) across job‑summary tables, charts, and export files.  

> ⚠️ Note  
> Switching languages does **not** reload the page; only the text elements are updated, preserving the current state of open panels and forms.

---

## Global Command Palette & Keyboard Shortcuts  
### What it does  
Provides a single, searchable interface to trigger any action in the app, plus a set of hot‑keys for power users.  

### Why it matters  
Speed and efficiency are critical in prospecting workflows. The palette and shortcuts reduce mouse clicks and enable rapid navigation.  

### How it works  
| Shortcut | Action |
|----------|--------|
| **Ctrl+K** | Open command palette |
| **Ctrl+N** | New prospecting search |
| **Ctrl+B** | Toggle sidebar |
| **Ctrl+Shift+D** | Toggle dark theme |
| **Ctrl+F** | Page search |
| **Ctrl+0** | Zoom reset |
| **F11** | Fullscreen toggle |

1. Pressing **Ctrl+K** opens the palette; if no input is focused, it auto‑opens.  
2. The palette lists commands alphabetically; typing filters results in real time.  
3. Selecting a command executes it immediately.  

> 💡 Tip  
> Combine the palette with the sidebar toggle (**Ctrl+B**) to quickly switch between views without touching the mouse.

---

## Sidebar Persistence & Responsiveness  
### What it does  
Stores the sidebar’s open/closed state and width, and adapts automatically to narrow viewports.  

### Why it matters  
Users often customize the layout for their workflow; preserving these preferences improves continuity across sessions.  

### How it works  
1. The sidebar’s state is saved in `localStorage` under the key **prospect_sidebar**.  
2. On app start, the stored value restores the sidebar’s width and visibility.  
3. When the window width falls below **900 px**, the sidebar collapses automatically.  
4. Users can manually toggle the sidebar via the **Ctrl+B** shortcut or the sidebar button.  

> ⚠️ Note  
> The sidebar’s collapsed state is *not* shared across devices; each workstation stores its own preference.

---

## Zoom & Fullscreen Controls  
### What it does  
Adjusts the UI scale and toggles fullscreen mode for an immersive experience.  

### Why it matters  
Different screen sizes and user preferences require flexible scaling. Fullscreen mode eliminates distractions during deep work.  

### How it works  
| Key | Function |
|-----|----------|
| **Ctrl+ +** | Zoom in |
| **Ctrl+ -** | Zoom out |
| **Ctrl+0** | Reset zoom |
| **F11** | Toggle fullscreen |

1. Zoom changes the CSS `transform: scale()` of the root element.  
2. Fullscreen uses the browser’s Fullscreen API.  
3. The current zoom level is stored in the global API object and restored on next launch.  

> 💡 Tip  
> Use **Ctrl+Shift+D** to switch themes while zoomed in for a clearer view of dense tables.

---

## Feature Matrix  
| Feature | Description | Why It Matters | How It Works |
|---------|-------------|----------------|--------------|
| **Hub Connectivity** | Real‑time status polling every 10 s | Keeps data fresh | Polls hub status endpoint |
| **Background Jobs** | Job monitoring & resume | Prevents data loss | Polls `/api/jobs`, POST `/resume` |
| **Internationalisation** | Language switcher | Global usability | Dropdown, server bundle, persistence |
| **Command Palette** | Searchable command list | Speed | Ctrl+K, dynamic filtering |
| **Sidebar Persistence** | Store width & state | Workflow continuity | localStorage `prospect_sidebar` |
| **Zoom & Fullscreen** | UI scaling | Accessibility | Keyboard shortcuts, Fullscreen API |
| **Auto‑Share** | Push contacts to hub | Data consistency | `HUB_AUTO_SHARE` setting |
| **License Flow** | Purchase & countdown | Compliance | Poll status every 8 s |
| **Keyboard Shortcuts** | Power‑user navigation | Efficiency | Predefined key mappings |
| **Responsive Sidebar** | Auto‑collapse below 900 px | Mobile friendliness | Window resize listener |

> ⚠️ Note  
> The matrix reflects the current public feature set; internal APIs and hidden flags are not listed.


---

# Prospector — Visual Identity & Design System  

A concise, developer‑friendly reference that captures the visual language of **Prospector**, the desktop B2B lead‑prospecting app (Windows & macOS). All values are derived from the existing codebase; no speculation is added.

---  

## 1. Colour Palette  

| Role | Hex | Usage Count* | Description |
|------|-----|--------------|-------------|
| **Brand Primary** | `#38bdf8` | 8 | Main accent – used for primary buttons, links, and active states. |
| **Brand Secondary** | `#4f46e5` | 7 | Secondary accent – appears on hover outlines and secondary actions. |
| **Surface / Dark Text** | `#0b0b0d` | 6 | Near‑black surface background and high‑contrast text in dark mode. |
| **Highlight / Info** | `#6366f1` | 5 | Informational highlights, e.g., status dots, badge backgrounds. |
| **Muted Grey** | `#9aa0a6` | 5 | Neutral UI elements – placeholders, disabled text, secondary borders. |
| **Alert – Amber** | `#f7931a` | 4 | Warning states, warning badges, and progress‑bar gradients. |
| **Accent – Indigo** | `#627eea` | 4 | Hover overlay on “ft‑go” button, subtle focus rings. |
| **Success – Emerald** | `#149954` | 4 | Success indicators, “OK” status dots, positive feedback. |
| **Error – Red** | `#e4312b` | 4 | Error messages, destructive actions, delete labels. |
| **Positive – Lime** | `#1ed760` | 4 | Alternate success colour, used in some progress bars. |
| **Accent – Purple** | `#9945ff` | 3 | Sidebar gradient start (deep purple). |
| **Accent – Rose** | `#ef0027` | 3 | Additional error accent, used sparingly for emphasis. |

\* Number of occurrences in the UI code (higher count = more frequent).  

### Colour Families (Utility Classes)

| Family | Example Hexes | Typical Use |
|--------|---------------|-------------|
| **Red** | `#e4312b`, `#ef0027` | Errors, delete actions. |
| **Emerald** | `#149954` | Success, OK status. |
| **Amber** | `#f7931a` | Warnings, caution badges. |
| **Indigo** | `#4f46e5`, `#627eea` | Brand secondary, focus outlines. |
| **Orange** | `#f7931a` (also amber) | Minor alerts. |
| **Rose** | `#ef0027` | Highlighted error text. |

> 💡 **Tip** – Use the CSS variables `--brand`, `--secondary`, `--error`, `--success`, `--muted` that map to the hexes above. They enable dynamic alpha values via Tailwind’s `bg-[color]/[alpha]` syntax.

---

## 2. Typography  

| Token | Font Stack | Usage |
|-------|------------|-------|
| **Base Text** | `"Segoe UI Variable Text", "Bricolage Grotesque", "Plus Jakarta Sans", system‑ui, sans‑serif` | Body copy, form labels, tables. |
| **Monospace** | `"Cascadia Mono", ui‑monospace, inherit` | Code snippets, copy‑to‑clipboard fields. |
| **Icon Font** | `inherit` (SVGs) | 16 px SVG icons, sized via `size` prop. |
| **Size Scale** | `text-[11px]`, `text-xs`, `text-sm` | Small‑to‑medium UI, base 13 px (≈0.8125 rem). |
| **Placeholder** | Same stack, muted colour (`#9aa0a6`) | Input placeholders. |

> ⚠️ **Note** – Do not mix other font families; the design relies on the defined stack for visual consistency.

---

## 3. Spacing & Layout  

- **Spacing unit**: 4 px increments (e.g., `p-4`, `gap-8`).  
- **Grid system**:  
  - Admin page: 2 cols → 5 cols responsive (`grid-cols-2` → `grid-cols-5`).  
  - Cards & lists: `p-5` padding, inner flex for titles/icons.  
- **Top bar**: Contains three checkboxes that drive a multi‑step workflow (see flowchart).  

```mermaid
flowchart TD
    A[Start – Open Prospector] --> B[Top Bar – Step 1 Checkbox]
    B --> C[Step 2 Checkbox]
    C --> D[Step 3 Checkbox]
    D --> E[Confirmation Modal]
    E --> F[Proceed / Cancel]
```

---

## 4. Corner Radius  

| Radius Token | Pixel Value | Typical Elements |
|--------------|------------|------------------|
| `rounded-full` | 9999 px | Status dots, circular buttons. |
| `rounded-xl` | 8 px | Cards, panels, modal windows (default). |
| `rounded-lg` | 6 px | Input fields, secondary cards. |
| `rounded-sm` | 2 px | Tiny UI elements (e.g., checkboxes). |
| **Default** | **3 px** | Most buttons, small containers. |
| **Full** | **50 %** | Circular avatars, floating action buttons. |

> 💡 **Tip** – Apply `rounded-xl` for any surface that should feel “soft” (cards, pop‑ups). Use `rounded-full` only for intentional circles.

---

## 5. Shadows & Depth  

| Element | Shadow Token | Description |
|---------|--------------|-------------|
| **Cards** | `shadow-none` | Flat surface; depth created by background contrast. |
| **Pop‑ups / Modals** | `shadow-pop` (soft dark) | Subtle elevation, visible on dark background. |
| **Hover Lift** | `translateY(-2px)` + `shadow-sm` | Gives a “coin‑style” lift on hover. |
| **Glow Effects** | `none` (defined but disabled) | Reserved for future use; currently off. |

---

## 6. Iconography  

- **Source**: Inline SVGs or React components (`BookOpen`, `Rocket`, `FolderOpen`, `Briefcase`, `Info`, `CryptoOrbit`, `CoffeeCup`, `Activity`, `Network`, `KeyRound`, `Monitor`, `Layers`, `Gift`, `BarChart3`, `ScrollText`).  
- **Size**: 16 px by default; overridden via `size` prop.  
- **Interaction**:  
  - Copy‑to‑clipboard icons: `scale(0.95)` on active press, `scale(1.04)` on hover.  
  - “ft‑go” button overlay: `rgba(255,255,255,.1)` on hover.  

> ⚠️ **Note** – Keep icons monochrome unless a status colour is required (e.g., `bg‑ok` for online dot).

---

## 7. Light / Dark Mode  

| Theme | Root Class | Background Variable | Surface Variable |
|-------|------------|---------------------|------------------|
| **Light** | none (default) | `--bg: #f5f5f5` (light gray) | `--surface: #ffffff` |
| **Dark** | `dark` | `--bg: #1a1a1a` (ink‑950) | `--surface: #0b0b0d` |
| **Persistence** | `localStorage` key `theme` | – | – |
| **OS Preference** | Fallback to `prefers-color-scheme` | – | – |

All colour tokens (`--brand`, `--error`, `--success`, `--muted`) adapt automatically via CSS variables.

---

## 8. Component Styling  

### Buttons  

| Variant | Tailwind Classes | Interaction |
|---------|------------------|-------------|
| **Primary** | `btn btn-primary` | Hover: border `rgba(98,126,234,.7)`, translateY(-2px). |
| **Ghost** | `btn btn-ghost` | Hover overlay `rgba(255,255,255,.1)`. |
| **Small** | `btn btn-sm` | Reduced padding, same hover effects. |

### Inputs  

- Rounded `xl` radius, `p-3`, `border-muted`.  
- Focus: `border-indigo-500` with `rgba(98,126,234,.7)` outline.  

### Tables  

- `text-sm` rows, `gap-4` cells, alternating `bg-surface` rows.  
- Status labels: `(standard)`, `(deleted)`, `(selection)`, `(supprimé)` displayed as small badges with colour‑coded backgrounds (`bg‑muted`, `bg‑error`, etc.).  

### Modals & Pop‑ups  

- Base class: `.modal` → `bg-surface`, `rounded-xl`, `shadow-pop`.  
- Entrance animation: `animate-dc-pop` (0.5 s, cubic‑bezier).  

### Progress Bars  

- Container: `rounded-full bg-muted`.  
- Fill: `bg-gradient-to-r from-brand to-info`, `transition-all`.  

### Status Dots  

- Small circle (`w-2 h-2 rounded-full`).  
- `bg-ok` for online, `bg-muted` for offline.  
- Optional `animate-ping` when active.  

---

## 9. Layout Patterns  

| Pattern | Description | Example |
|---------|-------------|---------|
| **Sidebar Gradient** | Vertical gradient from deep purple (`#9945ff`) to cyan (`#38bdf8`). Rounded corners, subtle drop shadow, hover lift on items. | Navigation panel. |
| **Top Bar Stepper** | Three checkboxes guide a multi‑step process; each step reveals a new UI section. Confirmation modal appears on critical actions. | Lead import wizard. |
| **Grid‑Responsive Cards** | `grid-cols-2` → `grid-cols-5` based on breakpoint; used for admin stats. | Dashboard. |
| **Floating Gradient Circles** | `bg-brand/20` & `bg-info/20` circles with `blur` filter, animated floating. | About page background. |

---

## 10. Motion & Animations  

| Animation | Keyframe Name | Duration | Easing |
|-----------|---------------|----------|--------|
| **Pop** (modal) | `dc-pop` | 0.5 s | `cubic-bezier(0.4, 0, 0.2, 1)` |
| **Fade** | `fade` | 0.3 s | `ease-out` |
| **Fade‑Up** | `fade-up` | 0.4 s | `ease-out` |
| **Scale‑In** | `scale-in` | 0.35 s | `ease-out` |
| **Slide‑In** | `slide-in` | 0.45 s | `cubic-bezier(0.25,0.8,0.25,1)` |
| **Float** | `float` | 3 s (infinite) | `linear` |
| **Ring** | `ring` | 1.2 s (infinite) | `ease-in-out` |
| **Ping** (status) | `ping` | 1 s (infinite) | `ease-out` |

- Buttons: subtle upward translation (`translateY(-2px)`) on hover.  
- Copy‑to‑clipboard icons: scale animation (`0.95` → `1.04`).  
- Pop‑ups: `dc-pop` keyframe for entrance.  
- Reduced‑motion support: respects `prefers-reduced-motion` by disabling non‑essential animations.  

---  

### Quick Reference Table  

| Token | CSS Variable | Example Usage |
|-------|--------------|---------------|
| `--brand` | `#38bdf8` | `bg-[var(--brand)]` |
| `--secondary` | `#4f46e5` | `border-[var(--secondary)]` |
| `--error` | `#e4312b` | `text-[var(--error)]` |
| `--success` | `#149954` | `bg-[var(--success)]` |
| `--muted` | `#9aa0a6` | `text-[var(--muted)]` |
| `--bg` | Light: `#f5f5f5` / Dark: `#1a1a1a` | `bg-[var(--bg)]` |
| `--surface` | Light: `#ffffff` / Dark: `#0b0b0d` | `bg-[var(--surface)]` |

---  

**End of Visual Identity & Design System**. Use this guide to keep UI implementations consistent across the Prospector desktop application.

## 11. Utility‑First Class Mapping  
The design system is built around a Tailwind‑like utility framework. Each component pulls its look from a small set of reusable classes, ensuring consistency and rapid iteration.

| Utility | Purpose | Example Usage |
|---------|---------|---------------|
| `card` | Base card container with padding, rounded corners, and subtle background | `<div class="card">…</div>` |
| `input` | Standard form field styling (border, padding, focus ring) | `<input class="input" …>` |
| `btn` | Base button with padding, border‑radius, and transition | `<button class="btn btn-primary">…</button>` |
| `badge` | Small status indicator with background and text color | `<span class="badge badge-ok">✓</span>` |
| `bg-brand/80` | Semi‑transparent brand overlay | `<div class="bg-brand/80">…</div>` |
| `bg-soft/60` | Soft background with 60 % opacity | `<div class="bg-soft/60">…</div>` |
| `border-line` | Light, subtle border used on cards and inputs | `<div class="border-line">…</div>` |

> 💡 **Tip** – Keep the utility list in a shared stylesheet so that new components can reference the same classes without duplication.

---

## 12. Iconography & Sizing  
Icons are sourced from a 16‑pixel vector set and are explicitly sized to match the surrounding text. The size is controlled via a `size` prop (e.g., `size={13}` or `size={20}`) to maintain visual harmony.

| Icon | Typical Size | Placement |
|------|--------------|-----------|
| `Plus` | 13 px | Add‑button leading icon |
| `Trash2` | 13 px | Delete‑action button |
| `Ban` | 13 px | Disable‑action button |
| `Megaphone` | 20 px | Campaign‑launch button |
| `Spinner` | 20 px | Loading indicator |

> ⚠️ **Note** – Do not scale icons with CSS; use the provided size prop to avoid pixelation.

---

## 13. Button Variants & States  
Buttons follow a semantic pattern that conveys intent at a glance.

| Variant | Base Class | Active State | Inactive State | Icon Placement |
|---------|------------|--------------|----------------|----------------|
| Primary | `btn btn-primary` | Solid brand background, white text | Bordered brand, muted text | Icon before text |
| Danger | `btn btn-danger` | Solid red background, white text | Bordered red, muted text | Icon before text |
| Ghost | `btn btn-ghost` | Transparent, brand text | Transparent, muted text | Icon before text |
| Small | `btn-sm` | Reduces padding and font size | Same as base | Same as base |

> 💡 **Tip** – Use the `btn-sm` modifier on toolbar actions to keep the UI compact.

---

## 14. Badge Styling & Status Mapping  
Badges display call status or workflow stages. The `tone` prop maps to a semantic color set (`muted`, `ok`, `warn`, `info`).

```html
<span class="badge badge-ok">✓</span>
<span class="badge badge-warn">⚠️</span>
```

| Tone | Background | Text | Use Case |
|------|------------|------|----------|
| `muted` | `bg-muted/20` | `text-muted` | Placeholder or inactive state |
| `ok` | `bg-ok/20` | `text-ok` | Successful operation |
| `warn` | `bg-warn/20` | `text-warn` | Warning or caution |
| `info` | `bg-info/20` | `text-info` | Informational note |

---

## 15. Progress Bar Animation  
Campaign progress bars use a gradient from brand to info color, fully rounded, and animate width changes smoothly.

```mermaid
flowchart TD
    A[Set target width] --> B[Apply transition-all duration-500]
    B --> C[Update width property]
    C --> D[Visual transition over 0.5s]
```

- **Gradient**: `bg-gradient-to-r from-brand to-info`
- **Rounded**: `rounded-full`
- **Transition**: `transition-all duration-500`

> ⚠️ **Note** – Avoid hard‑coding widths; use CSS variables or inline styles to reflect real data.

---

## 16. Card Hover & Staggered Animation  
Cards animate on load and hover to create a lively experience.

| Effect | Class / Style | Trigger |
|--------|---------------|---------|
| Fade‑up on load | `animation: fadeUp 0.5s ease-out` with `animation-delay` based on index | Page render |
| Hover lift | `transform: translateY(-4px)` | Mouseover |
| Border & shadow | `border-2 border-brand`, `shadow-pop` | Mouseover |

> 💡 **Tip** – Keep the hover transform small (≤ 4 px) to avoid layout shift.

---

## 17. Modal Dialog Structure  
Modals are centered, overlaying the content with a soft shadow. They follow a consistent pattern:

1. **Overlay** – `bg-black/50` with `backdrop-blur` for depth.  
2. **Container** – `bg-soft rounded-lg p-6 shadow-lg`  
3. **Header** – Title (`font-semibold`) and close icon (`size={16}`).  
4. **Body** – Form fields wrapped in `<Field>` components.  
5. **Footer** – `Cancel` (`btn btn-ghost`) and `Create` (`btn btn-primary`) buttons aligned right.

> ⚠️ **Note** – Ensure the modal is focus‑trapped for accessibility.

---

## 18. Table Header Styling  
Table headers use a soft background and muted text to distinguish them from data rows.

| Class | Effect |
|-------|--------|
| `bg-soft` | Light background for header row |
| `text-muted` | Subdued text color |
| `border-b` | Bottom border to separate header |

> 💡 **Tip** – Add `hover:bg-soft/80` to rows for better row focus.

---

## 19. Dark Mode Color Overrides  
Dark mode swaps key palette values while preserving semantic meaning.

| Element | Light Mode | Dark Mode |
|---------|------------|-----------|
| Background | `bg-soft` | `bg-bg` |
| Text | `text-ink-950` | `text-ink-100` |
| Border | `border-line` | `border-line/70` |
| Brand Accent | `bg-brand` | `bg-brand/80` |

> ⚠️ **Note** – Do not hard‑code hex values; use the semantic classes to allow theme switching.

---

## 20. Transition Timing & Easing  
Interactive elements use a consistent timing function to provide a smooth feel.

| Element | Transition | Duration | Easing |
|---------|------------|----------|--------|
| Buttons | `transition-colors` | `200ms` | `ease-in-out` |
| Progress Bars | `transition-all` | `500ms` | `ease-out` |
| Modals | `transition-opacity` | `300ms` | `ease-in` |
| Cards | `transition-transform` | `200ms` | `ease-out` |

> 💡 **Tip** – Keep durations under 500 ms to avoid sluggishness.

---

## 21. Grid Gap Consistency  
All grid layouts use a 4‑unit gap (`gap-4`) to maintain visual rhythm.

| Layout | Gap Class | Example |
|--------|-----------|---------|
| Dashboard cards | `lg:grid-cols-3 gap-4` | Three‑column grid on large screens |
| Form fields | `grid gap-4` | Two‑column form layout |
| Table rows | `divide-y divide-line` | Horizontal dividers between rows |

> ⚠️ **Note** – Avoid mixing `gap-4` with `gap-2` in the same container; it breaks the visual hierarchy.

---

### 22. Responsive Grid System  

Prospector’s UI is built on a **utility‑first grid** that adapts fluidly from mobile to desktop. The core pattern uses Tailwind’s `grid` and responsive column utilities:

| Breakpoint | Grid Class | Columns | Typical Use |
|------------|------------|---------|-------------|
| **sm** (≥640 px) | `sm:grid-cols-2` | 2 | Search results, quick‑action cards |
| **lg** (≥1024 px) | `lg:grid-cols-3` | 3 | Lead list, email‑verification tiles |
| **xl** (≥1280 px) | `xl:grid-cols-3` | 3 (same as lg) | Full‑width dashboards, analytics panels |

The grid gaps are controlled with `gap-2` (8 px) for tight card clusters and `gap-4` for more spacious sections. Combined with `mt-5` and `p-5` utilities, vertical rhythm stays consistent across the app.

> 💡 **Tip** – When adding a new card component, wrap it in `<div class="grid gap-2 sm:grid-cols-2 lg:grid-cols-3">` and let the utility classes handle the layout; no custom media queries are required.

---

### 23. Utility‑First Class Mapping  

Below is a quick‑reference table that maps the most‑used Tailwind utilities to their visual intent in Prospector.

| Visual Intent | Tailwind Utility(s) | Example |
|---------------|---------------------|---------|
| **Vertical spacing** | `mt-5`, `space-y-3` | Space between stacked sections |
| **Horizontal spacing** | `gap-2`, `gap-4` | Grid gaps, button groups |
| **Padding** | `p-5`, `px-4`, `py-2` | Card interior, modal body |
| **Rounded corners** | `rounded-sm`, `rounded-md`, `rounded-xl`, `rounded-full` | Bars, tags, cards, filter pills |
| **Shadows** | `shadow-card`, `shadow-pop` | Card hover, modal elevation |
| **Overflow handling** | `overflow-x-auto`, `overflow-y-scroll` | Responsive tables, inbox sidebar |
| **Text sizing** | `text-xs`, `text-sm`, `text-base` | Helper text, table rows, headings |
| **Color tokens** | `bg-soft`, `bg-surface`, `text-fg`, `ink-950` | Light/dark mode surface colors |
| **State rings** | `ring-1 ring-brand/40` | Active sidebar item |
| **Hover effects** | `hover:shadow-card`, `hover:border-brand` | Interactive cards, filter buttons |

---

### 24. Badge Styling & Tone Mapping  

Badges convey status with **tone‑based colors**. Each badge receives a `badge` base class plus a tone modifier (`badge-brand`, `badge-ok`, `badge-bad`, `badge-warn`, `badge-muted`). The visual rules are:

| Tone | Background | Text | Border | Use Cases |
|------|------------|------|--------|-----------|
| **brand** | `bg-brand/10` | `text-brand` | `border-brand` | Primary actions, selected filters |
| **ok** | `bg-ok/10` | `text-ok` | `border-ok` | Successful verification, “Verified” label |
| **bad** | `bg-bad/10` | `text-bad` | `border-bad` | Failed verification, error alerts |
| **warn** | `bg-warn/10` | `text-warn` | `border-warn` | Pending actions, rate‑limit warnings |
| **muted** | `bg-muted/10` | `text-muted` | `border-muted` | Secondary info, “Draft” status |

All badges share `rounded-md` and `px-2 py-0.5` for a compact pill shape. Hovering adds a subtle `shadow-card` to reinforce interactivity.

> ⚠️ **Note** – Do not mix tone classes; the badge should have **exactly one** tone modifier to keep the visual language predictable.

---

### 25. Spinner & Loading Indicators  

Loading feedback is standardized with a **centered spinner** component:

```html
<div class="flex items-center justify-center h-40">
  <Spinner size="22" />
</div>
```

* **Size** – Fixed at **22 px** to match the visual weight of icons used elsewhere.  
* **Container** – `h-40` (10 rem) ensures a stable height, preventing layout shift when data loads.  
* **Placement** – Used inside tables (`overflow-x-auto`), modals (`full`), and card grids.

The spinner inherits the current **brand color** via `text-brand`, automatically adapting to light/dark themes.

---

### 26. Empty State Component  

When a data set returns empty, Prospector displays a **centered empty‑state** component:

```html
<div class="flex flex-col items-center justify-center py-10 text-center">
  <ScrollText class="w-16 h-16 text-muted mb-4" />
  <h3 class="text-sm font-medium text-fg">Aucun fichier</h3>
  <p class="text-xs text-muted mt-2">Aucune réponse n’a été reçue pour ce filtre.</p>
</div>
```

* **Icon** – Pulled from the **Lucide‑react** set (e.g., `ScrollText`, `AlertTriangle`).  
* **Sizing** – Icons are **16–22 px**; the component scales with `text-xs` / `text-sm` for the copy.  
* **Color** – Uses `text-muted` to keep the focus on the surrounding UI rather than the empty state itself.  

> 💡 **Tip** – Reuse the same markup for any empty list (leads, verification results, inbox messages) to maintain consistency.

---

### 27. Status Colour Mapping for Mailbox Providers  

Prospector visualizes mailbox provider health with **provider‑specific accent colors**:

| Provider | Accent Token | Example Usage |
|----------|--------------|---------------|
| **Gmail** | `bg-red-500` | Badge “Gmail” in lead list |
| **Outlook** | `bg-sky-600` | Icon background for Outlook accounts |
| **Generic IMAP** | `bg-blue-500` | Default provider badge |

These colors are applied via utility classes (`bg-red-500`, `bg-sky-600`, `bg-blue-500`) on **status dots** and **badge backgrounds**, ensuring instant visual identification.

---

### 28. Modal Dialog Structure & Full‑Screen Behavior  

All modals in Prospector open **full‑screen** (`class="full"`). The internal hierarchy is:

```mermaid
flowchart TD
    A[Modal Wrapper (full)] --> B[Header (flex items-center gap-2)]
    B --> C[Body (overflow-y-auto, p-5)]
    C --> D[Footer (flex justify-end gap-2)]
    D --> E[Primary Button (btn btn-primary)]
    D --> F[Secondary Button (btn btn-ghost)]
```

* **Header** – Contains a title and optional close icon.  
* **Body** – Scrollable (`overflow-y-auto`) to accommodate long content such as verification logs.  
* **Footer** – Holds action buttons; the primary button spans full width on mobile (`w-full`) and shrinks to auto on larger screens.  

> ⚠️ **Note** – Do not nest another `full` modal inside; use a nested **panel** component instead.

---

### 29. Inbox Sidebar – Scrollable Card Container  

The **Inbox** sidebar is a vertically stacked card list with the following constraints:

* **Maximum Height** – `max-h-[75vh]` to keep the sidebar within the viewport.  
* **Overflow** – `overflow-y-scroll` provides native scrolling.  
* **Rounded Corners** – `rounded-lg` gives a soft container feel.  
* **Active Item Styling** – `bg-brand/10` background + `ring-1 ring-brand/40` outline to highlight the selected mailbox.

These utilities guarantee a consistent experience whether the user has 5 or 50 inbox entries.

---

### 30. Filter Buttons – Pill‑Shaped Interaction  

Filter controls use **rounded‑full** pills with dynamic border and background states:

```html
<button class="rounded-full border border-brand bg-brand/10 text-brand px-3 py-1
               hover:bg-brand/20 hover:border-brand/70">
  All Leads
</button>
```

* **Selected** – `bg-brand/10` + `border-brand`.  
* **Hover** – Slightly deeper background (`bg-brand/20`) and a lighter border (`border-brand/70`).  

The pill shape (`rounded-full`) ensures a touch‑friendly target on both desktop and tablet devices.

---

### 31. Progress Bar Animation Details  

Prospector’s progress bars are **thin, rounded** indicators that animate width on data load:

* **Base** – `h-1.5 rounded-full bg-muted` (track).  
* **Fill** – `bg-brand transition-width duration-500 ease-out`.  

When a verification batch starts, the fill width transitions from `0%` to the target percentage over **500 ms**, providing immediate feedback without overwhelming the user.

---

### 32. Search Input Focus Styling  

The global search field uses the `input` class with a **focus ring** that adopts the brand color:

```html
<input class="input w-full focus:border-brand focus:ring-1 focus:ring-brand/40" />
```

* **Default** – Subtle gray border.  
* **On Focus** – Border turns `brand`, and a faint ring (`brand/40`) appears, reinforcing the active state.

---

### 33. Typography Utilities – Small‑Scale Text  

Prospector relies heavily on **small typographic scales** for dense data:

| Utility | Size | Typical Use |
|---------|------|-------------|
| `text-xs` | 0.75 rem (12 px) | Helper text, badge labels |
| `text-sm` | 0.875 rem (14 px) | Table rows, secondary headings |
| `text-base` | 1 rem (16 px) | Primary headings, modal titles |

All text inherits `text-fg` for primary content and `text-muted` for secondary information, automatically switching between light and dark themes via the `ink-950` token.

---

### 34. Icon Sizing & Color Consistency  

Icons from **Lucide‑react** are sized uniformly across the UI:

| Size Range | Pixel Value | Where Used |
|------------|-------------|------------|
| **Small** | 13 px – 15 px | Inline tags, table actions |
| **Medium** | 16 px – 18 px | Buttons with icons (`Sparkles`, `Download`) |
| **Large** | 20 px – 22 px | Empty‑state illustrations, modal headers |

Color is applied via the same tone tokens used for text (`text-brand`, `text-bad`, `text-warn`). This ensures icons always feel integrated with surrounding copy.

---

### 35. Form Field Styling  

All form controls share the `input` utility:

* **Rounded Corners** – `rounded-md` for a balanced feel.  
* **Shadow** – Subtle `shadow-pop` on focus to lift the field visually.  
* **Focus Border** – Turns `brand` (`focus:border-brand`).  

Textareas inherit the same rules, adding `resize-y` to allow vertical expansion while preserving horizontal layout.

---

### 36. Table Responsiveness & Overflow  

Prospector tables are built for **horizontal overflow** on narrow viewports:

```html
<div class="overflow-x-auto">
  <table class="min-w-full text-sm">
    …
  </table>
</div>
```

* **Text Size** – `text-sm` keeps rows compact.  
* **Monospace Font** – Applied to phone number columns (`font-mono`) for easy scanning.  
* **Striped Borders** – Alternating row backgrounds (`bg-surface/5`) improve readability.

> 💡 **Tip** – When adding a new column, ensure it has a `min-w-[120px]` utility to prevent collapsing on small screens.

---

### 37. Light / Dark Mode Color Tokens  

The design system abstracts colors into **semantic tokens** that automatically switch with the theme:

| Token | Light Value | Dark Value |
|-------|-------------|------------|
| `bg-soft` | `#F7FAFC` (very light gray) | `#1A202C` (deep charcoal) |
| `bg-surface` | `#FFFFFF` | `#2D3748` |
| `text-fg` | `#1F2937` | `#E2E8F0` |
| `ink-950` | `#111827` | `#F9FAFB` |

Components reference these tokens (`bg-soft`, `text-fg`, etc.) rather than raw hex codes, guaranteeing a seamless transition when the user toggles between light and dark modes.

---

## 38. Error & Success Toasts  
> ⚠️ Note  
> Toasts are lightweight, non‑intrusive notifications that appear at the bottom‑right corner of the viewport. They use the same tone‑based background colors as badges (ok, warn, bad) with a 10 % opacity overlay and a subtle drop shadow.  
> **Why it matters:** Immediate feedback on actions such as “Email verified” or “Connection failed” keeps users informed without disrupting workflow.  
> **How it works:**  
> 1. Trigger an event (e.g., `onSuccess`, `onError`).  
> 2. Render a `<Toast>` component with the appropriate tone class (`bg-ok/10`, `bg-warn/10`, `bg-bad/10`).  
> 3. Auto‑dismiss after 4 s or on manual close.  

## 39. Drag‑and‑Drop File Upload  
> 💡 Tip  
> The upload area uses a dashed border (`border-dashed`) and a subtle background (`bg-soft`). When a file is dragged over, the border color changes to `border-brand`.  
> **Use case:** Importing a CSV of leads.  
> **How it works:**  
> 1. User drags a file onto the card.  
> 2. `dragover` event adds `border-brand` and `bg-brand/10`.  
> 3. `drop` event reads the file, shows a spinner inside the card, and processes the data.  

## 40. Accessibility Enhancements  
> ⚠️ Note  
> All interactive elements receive focus styles (`focus:outline-none focus:ring-2 focus:ring-brand`).  
> **Why it matters:** Ensures keyboard navigation and screen‑reader friendliness across the desktop app.  
> **How it works:**  
> - Buttons and inputs use semantic `<button>` and `<input>` tags.  
> - ARIA labels are added to icons that convey meaning (e.g., `aria-label="Refresh"`).  
> - Color contrast ratios meet WCAG AA for both light and dark modes.  

## 41. Dark Mode Color Overrides  
> 💡 Tip  
> Dark mode swaps the soft background (`bg-soft`) to `bg-line` and the muted text to `text-muted-dark`.  
> **Why it matters:** Reduces eye strain during late‑night usage without compromising brand identity.  
> **How it works:**  
> 1. Global `data-theme="dark"` attribute toggles.  
> 2. Utility classes like `bg-soft` automatically resolve to `bg-line` in dark mode.  

## 42. Calendar Navigation Buttons  
> 💡 Tip  
> Ghost buttons (`btn btn-ghost`) with Feather icons (`ChevronLeft`, `ChevronRight`) allow month navigation.  
> **Use case:** Browsing past lead activity.  
> **How it works:**  
> 1. Click left/right arrow.  
> 2. Calendar component updates the displayed month.  
> 3. Hover triggers `shadow-pop` for visual feedback.  

## 43. Meeting Badge Visibility Rules  
> ⚠️ Note  
> On screens `max-sm`, meeting badges (`rounded-full`) are hidden to save space; a small dot (`w-2 h-2 rounded-full bg-brand`) indicates presence of meetings.  
> **Why it matters:** Maintains a clean UI on mobile while still conveying essential information.  

## 44. Form Field Validation Feedback  
> 💡 Tip  
> Invalid inputs receive a red border (`border-bad`) and a warning icon (`AlertCircle`).  
> **Use case:** Ensuring email format before submission.  
> **How it works:**  
> 1. On blur, validate the field.  
> 2. If invalid, add `border-bad` and show the icon inline.  
> 3. Display a small error message below the input (`text-warn`).  

## 45. Responsive Grid Breakpoints  
> 💡 Tip  
> The grid system uses Tailwind‑like breakpoints: `sm:grid-cols-2`, `md:grid-cols-3`, `lg:grid-cols-5`.  
> **Why it matters:** Provides optimal layout across device sizes without custom CSS.  

## 46. Progress Bar Animation Details  
> 💡 Tip  
> The progress bar (`progress-bar`) animates from 0 % to the target value using `transition-all duration-500 ease-out`.  
> **Use case:** Showing warm‑up progress (`Warmup 3/5`).  
> **How it works:**  
> 1. Set `width` to the target percentage.  
> 2. Apply the transition classes for a smooth fill.  

## 47. Empty State Component Variants  
> 💡 Tip  
> The empty state can be customized with different icons (`Plug`, `CalendarDays`) and primary actions (`Connecter Odoo`, `Add Lead`).  
> **Why it matters:** Guides users toward the next logical step when no data is present.  

## 48. Modal Dialog Full‑Screen Behavior  
> ⚠️ Note  
> On small screens, the modal expands to full height (`h-screen`) and removes the top margin to maximize usable space.  
> **How it works:**  
> 1. Detect `max-sm` breakpoint.  
> 2. Apply `h-screen` and `overflow-y-auto` to the modal container.  

## 49. Badge Styling & Tone Mapping  
> 💡 Tip  
> Badges use a 10 % opacity background of the tone color (`bg-ok/10`, `bg-warn/10`, `bg-bad/10`) with the tone color as the text (`text-ok`, `text-warn`, `text-bad`).  
> **Why it matters:** Consistent visual language for status indicators across the app.  

## 50. Spinner & Loading Indicators  
> 💡 Tip  
> The spinner component (`Spinner`) is a 26 px SVG with a `stroke-current` that inherits the current text color.  
> **Use case:** Indicating data fetching in a card or button.  
> **How it works:**  
> 1. Render `<Spinner>` inside the button or card.  
> 2. Apply `animate-spin` for continuous rotation.  

---

## 22. Animation Catalog & Implementation Details  

| Animation | Trigger | Description | CSS / JS Technique |
|-----------|---------|-------------|--------------------|
| Drop‑in test result message | After a validation request finishes | Slides upward from 10 px below while fading from 0 % to 100 % opacity. | `@keyframes dropIn { 0% { opacity:0; transform:translateY(10px); } 100% { opacity:1; transform:translateY(0); } }` |
| Fade‑up staggered entry (connector & phone cards) | When the campaign list renders | Each card appears with a 100 ms delay, moving from 8 px lower to its final position and fading in. | `animation: fadeUp 300ms ease-out forwards; animation-delay: calc(var(--index) * 100ms);` |
| Count‑up numeric statistics | On screen load or when a new metric is fetched | Numbers increase from 0 to the target value with an easing curve, driven by `requestAnimationFrame`. | JavaScript loop that updates `innerText` each frame, applying `easeOutCubic` to the progress fraction. |
| Scale‑in success badge | After a successful operation | Badge scales from 0.8 × to 1 × while opacity rises, giving a “pop” feel. | `@keyframes scaleIn { 0% { opacity:0; transform:scale(0.8); } 100% { opacity:1; transform:scale(1); } }` |
| Fade‑in revealed sections | Scrolling into view | Sections fade from 0 % to 100 % opacity with a slight upward motion. | IntersectionObserver adds `animate-fadeIn` class that contains `animation: fadeIn 400ms ease-out forwards;`. |
| Pulsing ring around active step icons | While a step is processing | A semi‑transparent ring expands from the icon edge and fades, repeating every 1.5 s. | `@keyframes pulseRing { 0% { box-shadow:0 0 0 0 rgba(var(--color-brand),0.4); } 70% { box-shadow:0 0 0 8px rgba(var(--color-brand),0); } 100% { box-shadow:0 0 0 0 rgba(var(--color-brand),0); } }` |
| Blinking dot (active processing) | Inside the bot icon when a job runs | A small dot toggles opacity 0 % ↔ 100 % every 800 ms. | `animation: blink 800ms steps(2, start) infinite;` |
| Sliding progress bar (one‑third width) | While a step is in progress | The bar fills from 0 % to 33 % of the card width with a smooth slide. | `@keyframes slideProgress { from { width:0; } to { width:33%; } }` |
| Floating hero orbs | Page load | Two overlapping circles drift slowly in opposite directions, creating a subtle depth effect. | `@keyframes floatOrb { 0%,100% { transform:translate(0,0); } 50% { transform:translate(10px,-8px); } }` |

> 💡 **Tip** – Keep animation durations under 400 ms for most UI feedback; longer timings should be reserved for loading‑state indicators.

> ⚠️ **Note** – All animations respect the user’s `prefers-reduced-motion` setting; they are disabled when the media query matches.

---

## 23. Corner Radius & Shape Language  

| Element | Radius Token | Approx. Size | Visual Rationale |
|--------|--------------|--------------|------------------|
| Cards (campaign, connector, phone) | `rounded-xl` | ~1.5 rem (24 px) | Gives a friendly, “card‑based” feel while still standing out from the background. |
| Buttons | `rounded-md` | ~0.5 rem (8 px) | Slightly tighter radius for tappable controls, balancing clickability with visual harmony. |
| Icons inside squares/pills | `rounded-2xl` (≈ 2 xl) | ~2 rem (32 px) | Large radius creates a capsule look that matches the overall soft aesthetic. |
| Input fields & dropdowns | `rounded-md` | Same as buttons | Consistency across form controls. |
| Badges (tone‑based) | `rounded-full` | Pill shape | Emphasizes status at a glance. |
| Modal dialogs (full‑screen) | `rounded-none` on mobile, `rounded-xl` on desktop | Adaptive | Prevents harsh corners on small screens while preserving the brand’s rounded language on larger viewports. |

All radius values are defined in the design token file as multiples of the base spacing unit, ensuring pixel‑perfect scaling across breakpoints.

---

## 24. Iconography – Hover Color Feedback  

| Action | Default Icon Color | Hover Color | Reason |
|--------|-------------------|------------|--------|
| Copy (clipboard) | `text-muted` | `text-brand` | Highlights the brand when the user is about to duplicate data. |
| Call | `text-muted` | `text-ok` (green) | Signals a successful, reachable phone action. |
| WhatsApp | `text-muted` | `text-ok` (green) | Mirrors the same success cue as the call action. |
| Delete / Erase | `text-muted` | `text-bad` (red) | Warns the user of a destructive operation. |
| External Link | `text-muted` | `text-info` (blue) | Indicates navigation to an external resource. |

Icons are sourced from the **Lucide** library and rendered inline with a `size` prop that matches the surrounding text (`text-sm` → 16 px, `text-lg` → 20 px). The hover transition uses `transition-colors duration-150 ease-in-out` for a smooth shift.

---

## 25. Badge Tone Mapping & Iconography  

Badges convey status through **tone**, **color**, and an optional **small icon**.

| Tone | Background Token | Text Token | Icon (optional) |
|------|-------------------|------------|-----------------|
| `info` | `bg-info/10` | `text-info` | `Info` (ℹ️) |
| `brand` | `bg-brand/10` | `text-brand` | `Star` (⭐) |
| `muted` | `bg-muted/10` | `text-muted` | – |
| `bad` | `bg-bad/10` | `text-bad` | `XCircle` |
| `ok` | `bg-ok/10` | `text-ok` | `CheckCircle2` |
| `warn` | `bg-warn/10` | `text-warn` | `AlertTriangle` |

The badge component accepts a `tone` prop that swaps the background and text tokens automatically. When an icon is present, it is placed to the left of the label with a `gap-1.5` spacing.

> 💡 **Tip** – Use the `muted` tone for informational tags that don’t require immediate attention; reserve `bad` and `warn` for error‑prone or time‑sensitive items.

---

## 26. Hero Section – Floating Orbs  

The hero area of the portfolio page features **two overlapping circular orbs** that create a subtle, dynamic backdrop.

* **Positioning** – Each orb is absolutely positioned with utility classes:  
  * `absolute top-[-2rem] left-[-2rem] w-48 h-48 bg-brand/20 rounded-full`  
  * `absolute bottom-[-3rem] right-[-3rem] w-64 h-64 bg-info/15 rounded-full`  

* **Animation** – Both orbs share the `floatOrb` keyframe (see Animation Catalog) but start at opposite phases (`animation-delay: 0s` vs. `2s`) to avoid synchronous movement.

* **Purpose** – The floating effect adds depth without distracting from the primary call‑to‑action, reinforcing the brand’s modern, fluid identity.

---

## 27. Typography System & Utility Classes  

| Role | Font Family | Utility Classes | Example |
|------|-------------|----------------|---------|
| Heading (H1‑H4) | Sans‑serif (e.g., Inter) | `font-bold text-2xl md:text-3xl` | `# Prospector` |
| Sub‑heading / Step Title | Small caps, sans‑serif | `font-semibold uppercase text-sm text-muted` | `STEP 1` |
| Body text | Sans‑serif | `font-regular text-base text-muted` | Paragraphs |
| Phone numbers & IDs | Monospaced (e.g., JetBrains Mono) | `font-mono text-sm text-ok` | `+1 555‑0123` |
| Badge labels | Sans‑serif, uppercase | `font-medium text-xs` | `OK` |
| Inline code / stats | Monospaced, bold | `font-mono font-bold text-lg` | `42,000` |

Utility classes for **size** (`text-xs`, `text-sm`, `text-lg`) and **weight** (`font-semibold`, `font-bold`) are applied directly in markup, ensuring consistent typographic rhythm across the app.

---

## 28. Hover & Interaction Transitions  

All interactive elements share a unified hover strategy:

```html
<button class="bg-brand/10 text-brand hover:bg-brand/20 hover:text-white transition-colors duration-150 ease-in-out rounded-md px-4 py-2">
  Connect
</button>
```

* **Background** – Lightens (`/10` → `/20`) to signal interactivity.  
* **Text** – Switches to full‑strength brand color or white for contrast.  
* **Duration** – 150 ms provides a snappy yet perceptible response.  

> ⚠️ **Note** – For accessibility, ensure a minimum contrast ratio of 4.5:1 between hover background and text.

---

## 29. Layout Grid & Flex Utilities  

The UI relies on **Tailwind’s grid and flex utilities** to achieve responsive, gap‑consistent layouts.

* **Campaign selection** – `grid gap-4 sm:grid-cols-2` creates two columns on `sm` (≥ 640 px) and a single column on smaller screens.  
* **Icon‑badge rows** – `flex items-center gap-1.5` guarantees a uniform 6 px spacing between an icon and its status badge.  
* **Sidebar scrollable container** – `flex flex-col overflow-y-auto gap-2 p-4` keeps cards spaced evenly while allowing vertical scrolling.  
* **Global vertical rhythm** – Headings receive `mt-8` (top margin) and list items are indented with `ml-4`, preserving a clean hierarchy.

---

## 30. Color Tokens & Semi‑Transparent Overlays  

| Token | Hex (light) | Hex (dark) | Usage |
|-------|-------------|------------|-------|
| `brand` | `#6C5CE7` | `#A29BFE` | Primary actions, highlights |
| `info` | `#0984E3` | `#74B9FF` | Informational messages |
| `ok` | `#00B894` | `#55EFC4` | Success states, call/WhatsApp |
| `warn` | `#F0932B` | `#FAB1A0` | Warnings, pending actions |
| `bad` | `#D63031` | `#FF6B6B` | Errors, destructive actions |
| `muted` | `#B2BEC3` | `#636E72` | Disabled or low‑priority text |
| `line` | `#DCDDE1` | `#2D3436` | Borders, subtle separators |
| `soft` | `#F5F6FA` | `#2C3E50` | Background surfaces |
| `background` | `#FFFFFF` | `#1E272E` | Page canvas |

**Overlay patterns** – Semi‑transparent variants (`brand/40`, `ok/20`, etc.) are used for hover states, selected cards, and progress bar fills, delivering depth without overwhelming the base palette.

---

## 31. Motion Timing & Easing  

| Interaction | Duration | Easing |
|-------------|----------|--------|
| Drop‑in / Fade‑up entry | 300 ms | `ease-out` |
| Staggered card reveal | 200 ms per item | `ease-out` |
| Count‑up number animation | 800 ms | `cubic-bezier(0.25, 0.8, 0.25, 1)` |
| Hover background transition | 150 ms | `ease-in-out` |
| Pulsing ring | 1.5 s (infinite) | `ease-out` |
| Spinner rotation | 1 s (infinite) | `linear` |

All timing values are stored as design tokens (`duration-150`, `duration-300`, etc.) to guarantee consistency across components.

---

## 51. Colour Palette & Role Mapping  

| Hex Code | Role | Where It Appears |
|----------|------|------------------|
| **#FFFFFF** | Light‑mode background | Main content area, cards, modals |
| **#121212** | Dark‑mode background (default) | Sidebar, top bar, page background |
| **#1E1E1E** | Dark‑mode surface | Card backgrounds, table rows |
| **#252525** | Dark‑mode alternate row | Table row 2, 4, … |
| **#2A2A2A** | Dark‑mode hover highlight | Table row hover, button hover overlay |
| **#CFCFCF** | Dark‑mode primary text | Body copy, secondary labels |
| **#AAAAAA** | Placeholder / muted text | Input placeholders, disabled text |
| **#0066FF** | Primary brand accent (light & dark) | `btn-primary`, active filter border, links |
| **#00BFA5** | Teal accent (dark theme) | Highlight borders, focus rings |
| **#555555** | Secondary gray (buttons) | `btn-ghost`, secondary actions |
| **#D32F2F** | Danger/red (delete) | Delete icons, error toast background |
| **#0066FF / 10% opacity** | Brand background tint | Selected filter pills (`bg-brand/10`) |
| **#00BFA5 / 10% opacity** | Teal background tint (dark) | Focus ring on inputs, toggle active state |

> 💡 **Tip** – When adding a new UI element, start by checking the palette table to pick the correct token. This keeps visual language consistent across light and dark modes.

## 52. Typography System – Details  

| Token | Font Family | Size | Line‑Height | Usage |
|-------|-------------|------|------------|-------|
| **Base** | System sans‑serif | 14 px | 1.5 | Body copy, table cells |
| **Small** | System sans‑serif | 12 px | 1.4 | Form helper text, muted labels |
| **Monospace** | `font-mono` | 12 px | 1.4 | `<textarea>` content (`text-xs`) |
| **Heading 1** | System sans‑serif (bold) | 24 px | 1.3 | Hero section titles |
| **Heading 2** | System sans‑serif (semibold) | 20 px | 1.4 | Section headers |
| **Badge** | System sans‑serif (medium) | 10 px | 1.2 | Badge labels, filter pills |

> ⚠️ **Note** – All text colors derive from the theme tokens (`text-primary`, `text-muted`). Direct hex values are avoided to ensure automatic adaptation when the user switches between light and dark modes.

## 53. Spacing Scale & Grid  

- **Base unit:** 8 px. All margin, padding, and gap utilities are multiples of this unit.  
- **Component spacing:** Cards use `p-5` (40 px) internally, while inner elements follow an 8 px gap (`gap-2`).  
- **Layout grid:** A 12‑column flex grid with 8 px gutters powers the main content area.  

**Example – Building a Card Layout**

```markdown
1. Container: `grid gap-2` (8 px between columns)  
2. Card: `p-5` (40 px padding)  
3. Inside card: `flex gap-2` for rows (8 px)  
```

> 💡 **Tip** – Stick to the 8 px step when customizing spacing; it guarantees alignment with the existing design system.

## 54. Corner Radius & Shape Language  

| Element | Radius | Reason |
|---------|--------|--------|
| **Cards & Modals** | 4 px | Subtle softness without breaking the flat aesthetic |
| **Buttons** | 4 px | Consistent with cards, reinforces a unified shape language |
| **Toggle Switch** | 4 px (pill) | Matches the rounded aesthetic of other interactive elements |
| **Filter Pills** | 4 px (rounded) | Provides a tactile feel while staying compact |

> ⚠️ **Note** – Do not increase the radius beyond 4 px; larger radii clash with the established visual rhythm.

## 55. Shadow Tokens  

| Token | CSS Value | Context |
|-------|-----------|---------|
| **Shadow‑sm** | `0 1px 3px rgba(0,0,0,0.2)` | Cards, modals, dropdowns |
| **Shadow‑md** | `0 2px 6px rgba(0,0,0,0.25)` | Sidebar elevation in dark mode |
| **Shadow‑focus** | `0 0 0 3px rgba(0,102,255,0.3)` | Input focus ring (primary accent) |

Shadows are subtle to preserve the clean, flat look while still providing depth cues.

## 56. Iconography – Consistency & Usage  

- **Source:** Custom SVG set, displayed inline with text.  
- **Sizing:** Default size is 16 px; icons inside buttons inherit `btn` height, scaling to 20 px for larger actions.  
- **Color:** Icons adopt the current text color (`currentColor`). When indicating state, they switch to brand tokens (`text-brand`, `text-danger`).  
- **Common icons:**  
  - **Eye / EyeOff** – Show / hide password fields.  
  - **Eraser** – Clear input.  
  - **Check** – Confirm actions.  
  - **Wifi** – Connection status.  
  - **Copy / Download** – Clipboard and file actions.  

> 💡 **Tip** – Pair an icon with a short label for accessibility; screen readers will read the label, while the icon reinforces visual meaning.

## 57. Component Styling – Cards, Tables, Buttons  

### Cards  
- **Padding:** `p-5` (40 px).  
- **Border:** 1 px solid `border-soft` (derived from theme).  
- **Radius:** 4 px.  
- **Shadow:** `Shadow‑sm`.  

### Tables  
- **Header:** Sticky (`sticky top-0`), background `bg-soft`.  
- **Rows:** Alternating dark surfaces (`#1E1E1E` / `#252525`).  
- **Hover:** `#2A2A2A` background.  
- **Cell padding:** 8 px (`p-2`).  

### Buttons  
- **Primary:** `btn btn-primary` → solid `#0066FF`, hover darkens and adds subtle box‑shadow.  
- **Ghost:** `btn btn-ghost btn-sm` → transparent background, border `#555555`.  
- **Danger:** Red accent `#D32F2F` for delete actions.  
- **Icon Buttons:** Include an SVG icon component (e.g., `Copy`, `Download`, `Spinner`).  

> ⚠️ **Note** – Do not mix button sizes; keep primary actions at default size and secondary actions at `btn-sm` to maintain visual hierarchy.

## 58. Layout Patterns – Sidebar, Top Bar, Content Panels  

| Region | Width / Height | Background | Key Tokens |
|--------|----------------|------------|------------|
| **Sidebar** | 240 px fixed | Dark (`#121212`) | `bg-dark`, `text-muted` icons |
| **Top Bar** | 56 px height | Light (`#FFFFFF`) in light mode, dark (`#1E1E1E`) in dark mode | `bg-soft`, `border-soft` |
| **Content Area** | Flexible, padded 16 px | `bg-white` / `bg-dark` | `p-4` (16 px) spacing, 12‑column grid |

**Pattern – Responsive Content Panel**

```mermaid
flowchart TD
    A[Detect viewport] --> B{Is width < 768px?}
    B -- Yes --> C[Collapse sidebar to overlay]
    B -- No --> D[Show fixed sidebar]
    C --> E[Toggle button in top bar]
    D --> F[Display full layout]
```

> 💡 **Tip** – The layout automatically switches to the overlay sidebar on small screens; the toggle button uses the `Eye` icon to indicate visibility.

## 59. Motion & Animation Catalog Summary  

| Animation | Trigger | Duration | Easing |
|-----------|---------|----------|--------|
| **Fade‑up (cards)** | Component mount | 200 ms | `ease-out` |
| **Drop‑in (test result panel)** | Data load complete | 300 ms | `ease-out` |
| **Progress ring update** | Value change | 150 ms | `linear` |
| **Chevron rotation** | Accordion toggle | 200 ms | `ease-in-out` |
| **Modal fade‑in** | Open modal | 250 ms | `ease-out` |
| **Button hover** | Mouse over | 200 ms | `ease-in` |

All animations respect the system’s reduced‑motion setting; when reduced motion is enabled, transitions collapse to instant state changes.

> ⚠️ **Note** – Do not exceed 300 ms for any UI transition; longer durations feel sluggish and break the perception of a responsive desktop app.

## 51. Colour Palette & Role Mapping  
| Token | Hex | Role | Usage Example |
|-------|-----|------|---------------|
| **--color-primary** | #0A3D62 | Header background, primary buttons | `<button class="btn-primary">Send</button>` |
| **--color-accent** | #FF9F1C | Highlight badges, call‑to‑action accents | `<span class="badge-accent">New</span>` |
| **--color-bg-dark** | #1E1E1E | Main content background in dark mode | `body { background: var(--color-bg-dark); }` |
| **--color-bg-light** | #F5F5F5 | Card and table background in light mode | `.card { background: var(--color-bg-light); }` |
| **--color-text-light** | #E0E0E0 | Primary text in dark mode | `p { color: var(--color-text-light); }` |
| **--color-text-dark** | #2C3E50 | Primary text in light mode | `p { color: var(--color-text-dark); }` |
| **--color-success** | #28A745 | Sent status badge | `<span class="badge-success">Sent</span>` |
| **--color-error** | #DC3545 | Bounced status badge | `<span class="badge-error">Bounced</span>` |
| **--color-warning** | #FFC107 | Warning alerts | `<div class="alert-warning">Check your email</div>` |

> 💡 **Tip** – Keep the palette in a single SCSS/LESS file so that adding a new theme variant is just a matter of overriding a handful of tokens.

---

## 52. Typography System – Details  
| Element | Font Size | Line Height | Font Weight | Example CSS |
|---------|-----------|-------------|-------------|-------------|
| **Body** | 14 px | 1.5 | 400 | `body { font-size: 14px; line-height: 1.5; }` |
| **Heading 1** | 20 px | 1.25 | 600 | `h1 { font-size: 20px; }` |
| **Heading 2** | 18 px | 1.3 | 600 | `h2 { font-size: 18px; }` |
| **Label** | 12 px | 1.4 | 500 | `.label { font-size: 12px; }` |
| **Button Text** | 14 px | 1.5 | 600 | `.btn { font-weight: 600; }` |

> ⚠️ **Note** – All text is rendered with the system sans‑serif stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`) to ensure native performance on macOS and Windows.

---

## 53. Spacing Scale & Grid  
The design follows an **8 px modular scale**.  
| Scale | Value | Usage |
|-------|-------|-------|
| **0** | 0 px | No spacing |
| **1** | 8 px | Small gutter, padding between form fields |
| **2** | 16 px | Standard card padding, margin between cards |
| **3** | 24 px | Section spacing, between sidebar and content |
| **4** | 32 px | Large section breaks, modal padding |
| **5** | 40 px | Extra‑large spacing for hero sections |

> 💡 **Tip** – Use CSS custom properties (`--space-1`, `--space-2`, …) so that spacing can be tweaked globally without hunting through the stylesheet.

---

## 54. Corner Radius & Shape Language  
| Component | Radius | Shadow |
|-----------|--------|--------|
| **Buttons** | 4 px | `0 px 2 px 4 px rgba(0,0,0,0.1)` |
| **Cards / Modals** | 4 px | `0 px 4 px 8 px rgba(0,0,0,0.15)` |
| **Table Cells** | 0 px | None (flat) |
| **Badges** | 12 px (pill) | None |

> ⚠️ **Note** – All interactive elements share the same 4 px radius to reinforce a cohesive visual language.

---

## 55. Shadow Tokens  
| Token | CSS Value | Component |
|-------|-----------|-----------|
| **--shadow-elevation-1** | `0 px 1 px 3 px rgba(0,0,0,0.08)` | Small panels |
| **--shadow-elevation-2** | `0 px 2 px 4 px rgba(0,0,0,0.1)` | Cards, modals |
| **--shadow-elevation-3** | `0 px 4 px 8 px rgba(0,0,0,0.12)` | Popovers, dropdowns |

> 💡 **Tip** – Apply shadows via a utility class (`.shadow-2`) to keep markup clean.

---

## 56. Iconography – Consistency & Usage  
*All icons are SVG‑based, 16 px by default, line weight 1.5 px.*  
| Action | Icon | Placement | Hover Effect |
|--------|------|-----------|--------------|
| Add | ➕ | Right of input fields, button icons | Opacity 0.8 → 1.0 |
| Delete | 🗑 | Table row actions | Red tint on hover |
| Refresh | 🔄 | Toolbar | Spin animation (0.5 s) |
| Copy | 📋 | Copy‑to‑clipboard buttons | Background flash |

> ⚠️ **Note** – Icons adapt to theme: in dark mode they use `var(--color-text-light)`, in light mode `var(--color-text-dark)`.

---

## 57. Component Styling – Cards, Tables, Buttons  

### Cards  
- **Padding**: `var(--space-2)`  
- **Background**: `var(--color-bg-light)` (light mode) / `var(--color-bg-dark)` (dark mode)  
- **Border Radius**: 4 px  
- **Shadow**: `var(--shadow-elevation-2)`  

### Tables  
- **Header**: `background: var(--color-bg-light); font-weight: 600;`  
- **Rows**: striped (`nth-child(even) { background: rgba(0,0,0,0.02); }`)  
- **Hover**: `background: rgba(0,0,0,0.04);`  
- **Sortable**: caret icon appears on header click.  

### Buttons  
| Variant | Background | Text | Hover |
|---------|------------|------|-------|
| Primary | `var(--color-primary)` | `#FFF` | Darken 5% |
| Accent | `var(--color-accent)` | `#FFF` | Darken 5% |
| Outline | Transparent | `var(--color-primary)` | Background `rgba(10,61,98,0.1)` |

> 💡 **Tip** – Use a button component library (e.g., React‑Bootstrap) and override the theme tokens for consistency.

---

## 58. Layout Patterns – Sidebar, Top Bar, Content Panels  
- **Sidebar**  
  - Width: 240 px  
  - Background: `var(--color-bg-dark)`  
  - Active item: `background: var(--color-primary); color: #FFF;`  
  - Collapsible: slide‑in/out animation (0.3 s ease-in-out)  

- **Top Bar**  
  - Height: 56 px  
  - Background: `var(--color-bg-light)`  
  - Contains page title, action buttons, and user avatar.  

- **Content Panels**  
  - Padding: `var(--space-2)`  
  - Grid: 12‑column layout with 16 px gutter.  

> ⚠️ **Note** – The sidebar and top bar are fixed; content scrolls independently.

---

## 59. Motion & Animation Catalog Summary  
| Animation | Trigger | Duration | Easing | Example |
|-----------|---------|----------|--------|---------|
| **Fade‑in** | Modal open | 200 ms | ease-out | Modal backdrop |
| **Slide‑in** | Sidebar toggle | 300 ms | ease-in-out | Sidebar |
| **Progress Bar** | Email send | 1 s linear | linear | Email status bar |
| **Spinner** | Data fetch | Indefinite | linear | Modal overlay |
| **Skeleton** | Table load | 800 ms | ease-in | Table rows |

> 💡 **Tip** – Keep all animations under 500 ms to preserve a snappy feel on desktop.

---

## 45. Button Styling & Interaction  

| Variant | Visual Treatment | Typical Use | Icon Placement |
|--------|------------------|-------------|----------------|
| **Primary (filled)** | Accent background, white label, 4 px corner radius, subtle shadow `0 1px 3px rgba(0,0,0,0.1)` | Main actions – *Create*, *Start Enrichment*, *Export* | Feather / FontAwesome icon **left** of the text |
| **Secondary (outline)** | Transparent background, 1 px accent border, accent‑colored label, same radius & shadow | Supporting actions – *Cancel*, *Delete* | Same left‑icon rule |
| **Disabled** | 40 % opacity, no hover elevation, pointer‑events none | When an action is unavailable | Icon inherits the disabled opacity |

> 💡 **Tip** – Keep the icon size at **16 px** and add a **4 px** horizontal gap between icon and label for optimal readability.

### Hover & Focus States  

1. **Hover** – background lightens by 8 % (primary) or border darkens by 8 % (secondary); element lifts **2 px** (`transform: translateY(-2px)`).  
2. **Focus** – a 2 px focus ring using the accent color appears around the button.  
3. **Active** – background darkens by 12 % and the element returns to its original position.

---

## 46. Loading & Empty State Patterns  

### Table Skeleton Loading  

```mermaid
flowchart TD
    A[User triggers data fetch] --> B[Show skeleton rows]
    B --> C[API returns snake_case JSON]
    C --> D[Replace skeleton with real rows]
    D --> E[Enable sorting & pagination]
```

- **Skeleton rows**: 3‑line gray blocks matching the final row height, animated with a subtle shimmer (`@keyframes shimmer`).  
- **Spinner inside buttons**: When an action is in progress (e.g., *Export*), replace the label with a 16 px spinner that inherits the button’s accent color.

### Empty State Component  

| Element | Content | Interaction |
|---------|---------|-------------|
| Illustration | Minimal line‑art (e.g., a magnifying glass) | — |
| Message | “No contacts found” (localized) | — |
| CTA link | “Add contacts now” → opens the **Add Contact** modal | Underline on hover, accent‑colored |

> ⚠️ **Note** – The empty‑state illustration must be **vector SVG** to keep crispness in both dark and light modes.

---

## 47. API Response Conventions  

| Aspect | Specification |
|--------|----------------|
| **Key Naming** | `snake_case` (e.g., `file_id`, `row_count`, `created_at`) |
| **Date Format** | ISO‑8601 strings, minute precision (`2024-03-15T14:23Z`) |
| **Status Codes** | 201 Created, 202 Accepted, 204 No Content, 422 Unprocessable Entity, 413 Payload Too Large, 404 Not Found |
| **Media Type Mapping** | `xlsx → application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`<br>`csv → text/csv`<br>`txt → text/plain`<br>Fallback → `application/octet-stream` |

> 💡 **Tip** – When mapping backend keys to UI labels, convert `snake_case` to **Title Case** (e.g., `row_count` → “Row Count”).

---

## 48. Localization & Messaging  

- **Language**: French‑language UI strings for all system messages.  
- **Error Banners**: Red background, white text, placed at the top of the viewport. Example: “Fichier trop volumineux”.  
- **Success Toasts**: Green background, white text, auto‑dismiss after 3 s.  

> ⚠️ **Note** – Do **not** hard‑code English fallbacks; all UI text must be sourced from the French localization bundle.

---

## 49. Theme & Color Tokens  

| Token | Dark Mode Value | Light Mode Value | Role |
|-------|----------------|------------------|------|
| `--bg-primary` | `#1E1E1E` (dark gray) | `#FFFFFF` | Main background |
| `--text-primary` | `#E0E0E0` (light gray) | `#212121` | Primary text |
| `--accent` | `#00BFA5` (vibrant teal) | `#00695C` | Buttons, highlights, status indicators |
| `--status-success` | `#4CAF50` (green) | same | Active / success |
| `--status-warning` | `#FF9800` (orange) | same | Paused |
| `--status-error` | `#F44336` (red) | same | Suspended / error |

- Colors are exposed via **CSS variables** to enable instant theme switching.  
- The gradient header bar (light mode) uses `linear-gradient(90deg, var(--accent), #009688)`.

---

## 50. Form & Input Design  

- **Typography**: Sans‑serif, base `14px`, line‑height `1.5`.  
- **Spacing**: 12 px vertical margin between fields, 8 px horizontal padding inside inputs.  
- **Borders**: 2 px solid `#555` (dark) / `#CCC` (light); focus ring `2 px` accent color.  
- **Validation**: Inline messages appear below the field in red (`#F44336`) for errors, green (`#4CAF50`) for success.  
- **Numeric Fields** – enforce `min=5`, `max=600` (polling interval).  

> 💡 **Tip** – Use the `:invalid` pseudo‑class to trigger native HTML5 validation styling, then map the message to the localized French string.

---

## 51. Table & Data Grid Details  

- **Row Striping**: Alternating background colors (`#2A2A2A` / `#1F1F1F` in dark mode) for readability.  
- **Header**: Bold text, accent underline on hover, sortable indicator arrows (Feather icons).  
- **Action Column**: Icons (add, delete, refresh) aligned right, colored `#00BFA5` on hover.  
- **Pagination**: Bottom‑center controls, primary accent for active page, outline style for others.  

> ⚠️ **Note** – When the table is empty, replace the grid with the **Empty State Component** described earlier.

---

## 52. Toggle Switches & Boolean Controls  

| Switch | Visual Cue | Typical Options |
|--------|------------|-----------------|
| **SSL Verification** | Green “on” / gray “off” | Enabled / Disabled |
| **Auto‑push / Pull Exclusions** | Same style | On / Off |
| **Enable / Poll Commands** | Same style | Active / Inactive |

- Switch width: **36 px**, thumb diameter **16 px**, transition `200 ms` ease‑in‑out.  
- Hovering brightens the thumb by 10 %.

---

## 53. Modal Dialogs & Motion  

- **Shape**: 4 px corner radius, shadow `0 4px 12px rgba(0,0,0,0.15)`.  
- **Entrance**: 200 ms fade‑in (`opacity: 0 → 1`) combined with a slight scale (`scale(0.95) → scale(1)`).  
- **Full‑Screen Behavior** (for large data exports) – modal expands to cover the viewport, retains the same radius on mobile breakpoints.  

> 💡 **Tip** – Reuse the same CSS variable for modal background (`--bg-primary`) to keep theme consistency.

---

## 54. Sidebar Navigation & Layout  

- **Side‑Navigation**: Collapsible panel, width `240 px` (expanded) / `64 px` (collapsed).  
- **Menu Entry**: “Odoo integration” lives under the generic “…” overflow menu, using a **chevron‑right** icon to indicate a submenu.  
- **Responsive Grid**: Breakpoints at 640 px, 1024 px, 1440 px; content panels adjust using the 12‑column layout defined in the spacing scale.  

---

## 55. Shadow Tokens  

| Token | Value | Usage |
|-------|-------|-------|
| `shadow-sm` | `0 1px 3px rgba(0,0,0,0.1)` | Cards, buttons |
| `shadow-md` | `0 4px 12px rgba(0,0,0,0.15)` | Modals, sidebars |
| `shadow-lg` | `0 8px 24px rgba(0,0,0,0.2)` | Pop‑overs, toast notifications |

All shadows are defined as **CSS custom properties** (`--shadow-sm`, etc.) for easy theming.

---

## 56. Iconography Guidelines  

- **Style**: Simple line icons, monochrome SVGs.  
- **Color**: Inherit `currentColor`; change to accent on hover.  
- **Size**: 16 px for inline actions, 24 px for toolbar/header icons.  
- **Source**: Feather or FontAwesome for standard actions; custom SVG set for brand‑specific symbols.  

> ⚠️ **Note** – Do not embed raster images; always use vector SVG to preserve crispness across dark/light modes.

---

## 57. Motion & Timing Catalog  

| Interaction | Duration | Easing |
|-------------|----------|--------|
| Modal fade‑in/out | 200 ms | `cubic-bezier(0.4, 0, 0.2, 1)` |
| Sidebar slide‑in | 250 ms | `cubic-bezier(0.25, 0.8, 0.25, 1)` |
| Toast slide‑up | 300 ms | `ease-out` |
| Table row shimmer | 1.5 s (infinite) | linear |

All timings are stored in a **design token** (`--duration-fast`, `--duration-medium`, etc.) for consistency.

---

## 60. Color Tokens & Role Mapping  
| Token | Hex | Role | Usage Example |
|-------|-----|------|---------------|
| **brand-primary** | `#0066FF` | Primary accent for buttons, links, active states | `btn-primary` |
| **brand-muted** | `#004C99` | Secondary text, subtle icons | `text-brand-muted` |
| **neutral-bg** | `#F9FAFB` | Light mode background | `bg-neutral-bg` |
| **neutral-bg-dark** | `#1A1A1A` | Dark mode background | `bg-neutral-bg-dark` |
| **text-primary** | `#111111` | Main body text | `text-text-primary` |
| **text-secondary** | `#555555` | Supporting copy | `text-text-secondary` |
| **accent-danger** | `#D9534F` | Delete, error actions | `btn-danger` |
| **accent-success** | `#5CB85C` | Success confirmations | `badge-success` |

> 💡 **Tip** – Keep the brand‑primary token in sync with the icon color utilities (`text-brand-primary`) to maintain visual consistency across the app.

---

## 61. Typography System – Details  
| Element | Base Size | Weight | Line‑Height | Tailwind Class |
|---------|-----------|--------|-------------|----------------|
| **H1** | 32 px | 600 | 1.25 | `text-2xl font-semibold` |
| **H2** | 28 px | 600 | 1.3 | `text-xl font-semibold` |
| **H3** | 24 px | 600 | 1.35 | `text-lg font-semibold` |
| **Body** | 16 px | 400 | 1.5 | `text-base` |
| **Caption** | 12 px | 400 | 1.4 | `text-xs` |
| **Monospace** | 14 px | 400 | 1.4 | `font-mono` |

> ⚠️ **Note** – All headings use the system UI font stack to ensure cross‑platform readability.

---

## 62. Spacing Scale & Grid  
| Scale | Value | Usage |
|-------|-------|-------|
| **0** | 0 px | No spacing |
| **1** | 4 px | Small gaps (e.g., icon padding) |
| **2** | 8 px | Standard element spacing |
| **3** | 12 px | Card padding |
| **4** | 16 px | Section margins |
| **5** | 20 px | Page padding |
| **6** | 24 px | Modal inner spacing |

> 💡 **Tip** – Use the `space-y-3` utility for vertical lists to automatically apply 12 px gaps between items.

---

## 63. Corner Radius & Shape Language  
| Component | Radius | Tailwind Class |
|-----------|--------|----------------|
| **Buttons** | 4 px | `rounded-md` |
| **Cards** | 0.75 rem (12 px) | `rounded-lg` |
| **Modals** | 0.75 rem | `rounded-lg` |
| **Badges** | 2 px | `rounded-sm` |
| **Input Fields** | 4 px | `rounded-md` |

> ⚠️ **Note** – Avoid using `rounded-full` unless creating circular avatars or icon buttons.

---

## 64. Shadow Tokens  
| Element | Shadow | Tailwind Class |
|---------|--------|----------------|
| **Card** | `0 1px 3px rgba(0,0,0,0.08)` | `shadow-sm` |
| **Modal** | `0 4px 12px rgba(0,0,0,0.12)` | `shadow-md` |
| **Dropdown** | `0 2px 6px rgba(0,0,0,0.1)` | `shadow` |
| **Hover Highlight** | `0 0 0 2px rgba(0,102,255,0.2)` | `ring-2 ring-brand-primary/20` |

> 💡 **Tip** – Use `shadow-pop` for transient elements like tooltips to give a subtle lift effect.

---

## 65. Iconography – Consistency & Usage  
- **Style** – Thin, 1‑pixel line icons, 24 px square.  
- **Placement** – Inline‑flex next to text (`flex items-center space-x-2`).  
- **Color** – `text-brand-primary` for active, `text-text-secondary` for inactive.  
- **Background** – Icons inside circles use `bg-brand/10` or `bg-ok/10`.  
- **Examples**  
  - **Play** – `icon-play`  
  - **Pause** – `icon-pause`  
  - **Download** – `icon-download`  
  - **Refresh** – `icon-refresh`

> ⚠️ **Note** – Do not mix icon weights; keep all icons at the same stroke width for visual harmony.

---

## 66. Component Styling – Cards, Tables, Buttons  
### Cards  
- Padding: `p-8` (32 px).  
- Max width: `max-w-md` (28 rem).  
- Shadow: `shadow-sm`.  
- Border: `border border-gray-200`.  

### Tables  
- Zebra striping: `bg-white/50` for odd rows.  
- Hover: `hover:bg-brand/10`.  
- Header: `text-sm font-semibold text-text-secondary`.  

### Buttons  
| State | Class | Hover | Disabled |
|-------|-------|-------|----------|
| Primary | `btn btn-primary` | `bg-brand-primary/90` | `opacity-50 cursor-not-allowed` |
| Ghost | `btn btn-ghost` | `bg-brand/10` | `opacity-50 cursor-not-allowed` |
| Danger | `btn btn-danger` | `bg-danger/90` | `opacity-50 cursor-not-allowed` |

> 💡 **Tip** – Use `btn-full` for full‑width actions in forms or modals.

---

## 67. Layout Patterns – Sidebar, Top Bar, Content Panels  
| Pattern | Width | Position | Utility Classes |
|---------|-------|----------|-----------------|
| **Sidebar** | 240 px | Left | `w-60 h-screen bg-neutral-bg` |
| **Top Bar** | Full width | Top | `h-16 flex items-center px-4 bg-neutral-bg` |
| **Content Panel** | Flexible | Center | `flex-1 p-6 bg-neutral-bg` |

> ⚠️ **Note** – The sidebar collapses to a 64 px icon bar on small screens (`sm:w-16`).

---

## 68. Motion & Animation Catalog Summary  
| Element | Animation | Duration | Easing |
|---------|-----------|----------|--------|
| **Modal Fade‑In** | `opacity 0 → 1` | 200 ms | `ease-out` |
| **Button Hover** | `scale 1 → 1.05` | 150 ms | `ease-in-out` |
| **Progress Bar** | `width 0 → 100%` | 1.5 s | `linear` |
| **Active Job Row Pulse** | `bg 0 → 10% opacity` | 1 s | `ease-in-out` |
| **Dropdown Slide** | `translateY -10px → 0` | 200 ms | `ease-out` |

> 💡 **Tip** – Keep all motion under 300 ms to preserve a snappy feel.

---

## Utility‑First Class System  

**What it is** – A Tailwind‑inspired naming convention that lets designers compose UI directly in markup using small, purpose‑built classes.  

**Why it matters** –  
- Guarantees visual consistency across the whole desktop app.  
- Speeds up iteration because designers can tweak spacing, colour, or radius without touching a stylesheet.  
- Enables rapid theming for light / dark mode by swapping a single token (e.g., `bg‑brand` → `bg‑brand‑dark`).  

**How it works** – Every visual property is expressed as a class. The most common tokens are listed below:

| Token Group | Example Classes | Description |
|------------|----------------|-------------|
| **Corners** | `rounded‑lg`, `rounded‑full`, `rounded‑xl` | Controls border‑radius; `rounded‑xl` is used for cards and the call‑script preview container. |
| **Backgrounds** | `bg‑soft`, `bg‑brand`, `bg‑warn`, `bg‑info`, `bg‑ok`, `bg‑surface` | Soft neutrals for surfaces, brand hue for primary actions, tone‑based colours for warnings/info/ok states. |
| **Text** | `text‑muted`, `text‑brand`, `text‑warn`, `text‑info`, `text‑ok` | Muted for secondary copy, brand colour for emphasis, tone‑based colours for status badges. |
| **Borders & Rings** | `border‑line`, `ring‑line`, `border‑brand/40` | Light line borders for cards and tables; brand‑tinted border on hover (`hover:border‑brand/40`). |
| **Spacing** | `p‑4`, `p‑5`, `m‑1`, `space‑y‑2` | Padding and margin utilities; `space‑y‑2` adds a 0.5 rem vertical gap between stacked items. |
| **Shadows** | `shadow‑pop`, `shadow‑card` | Subtle depth cues; `shadow‑card` is applied to dashboard cards. |
| **Animations** | `animate‑drop`, `animate‑spin` | Drop‑in for newly rendered elements; spin for loading spinners. |

> 💡 **Tip** – When building a new component, start by laying out the structure with utility classes only. Only add a custom CSS rule if a visual need cannot be expressed with the existing token set.

---

## Progress Bar Component  

**What it is** – A thin, rounded‑rectangle indicator that visualises campaign‑level metrics (e.g., email deliverability, open‑rate).  

**Why it matters** – Provides an at‑a‑glance sense of progress without reading numbers, reinforcing the data‑driven nature of the prospecting workflow.  

**How it works** –  

1. The outer track is a `div` with `h‑1.5 rounded‑full bg‑soft`.  
2. The inner fill is a `div` with `bg‑brand` and a dynamic `width` set inline (`style="width: 73%"`).  
3. The component inherits the current theme’s colour tokens, so in dark mode the track becomes `bg‑soft‑dark`.  

**Use case** – In the “Campaign Overview” card, the progress bar shows the percentage of contacts that have been verified.  

```html
<div class="h-1.5 rounded-full bg-soft">
  <div class="bg-brand h-full rounded-full" style="width: 73%"></div>
</div>
```

---

## Badge System  

**What it is** – Small, rounded labels that convey status (e.g., “bad”, “warn”, “info”, “ok”, “muted”).  

**Why it matters** – Badges give immediate visual feedback on contact health, verification results, or automation state, reducing cognitive load.  

**How it works** –  

| Tone | Class (example) | Background | Text |
|------|-----------------|------------|------|
| Bad | `badge tone="bad"` | `bg‑warn/10` | `text‑warn` |
| Warn | `badge tone="warn"` | `bg‑warn/10` | `text‑warn` |
| Info | `badge tone="info"` | `bg‑info/10` | `text‑info` |
| Ok | `badge tone="ok"` | `bg‑ok/10` | `text‑ok` |
| Muted | `badge tone="muted"` | `bg‑muted/10` | `text‑muted` |

> ⚠️ **Note** – The badge background uses a 10 % opacity token (e.g., `bg‑warn/10`) to keep the UI airy while still signalling the tone.

---

## Interactive Hover & Transition Patterns  

**What it is** – Consistent hover behaviours for links, buttons, and cards that subtly shift border and background colours.  

**Why it matters** – Reinforces affordance, making it clear which elements are clickable and improving perceived responsiveness.  

**How it works** –  

| Element | Default Classes | Hover Classes |
|---------|----------------|---------------|
| Buttons (all styles) | `border‑line bg‑soft text‑muted` | `hover:border‑brand/40 hover:bg‑soft` |
| Links | `text‑brand underline` | `hover:text‑brand/80` |
| Cards | `border‑line bg‑surface` | `hover:border‑brand/40` |

The transition duration is set globally to `150ms` with an `ease-out` timing function, ensuring a smooth yet snappy feel.

---

## Call‑Script Preview Container  

**What it is** – A compact, scrollable panel that shows the scripted dialogue a user will send to a prospect.  

**Why it matters** – Allows sales reps to review and edit the exact wording before dispatch, reducing errors and improving personalization.  

**How it works** –  

```mermaid
flowchart TD
    A[User selects a campaign] --> B[Fetch script JSON]
    B --> C[Render each step as <div class="script-step">]
    C --> D[Apply "animate-drop" to each step]
    D --> E[Wrap steps in <div class="preview-container">]
    E --> F[Add spacing: space-y-2, padding: p-4, rounded-xl, bg-soft, ring-line]
```

*Key utilities* – `animate-drop` (drop‑in animation), `space-y-2` (0.5 rem vertical gap), `rounded‑xl` (extra‑large radius), `bg‑soft` (soft background), `ring‑line` (thin outline).  

> 💡 **Tip** – Because the container uses a thin ring outline, it automatically inherits the current theme’s border colour, keeping the look consistent in both light and dark modes.

---

## Day‑Filter Buttons  

**What it is** – Circular toggle buttons that let users filter contacts by the day they were added (e.g., “Today”, “Yesterday”, “Last 7 days”).  

**Why it matters** – Enables quick temporal slicing of the prospect list without opening a full‑featured date picker.  

**How it works** –  

1. Each button is a `button` element with `rounded‑full` and `p‑2`.  
2. The active state adds `bg‑brand text‑white border‑brand/40`.  
3. Inactive buttons keep `bg‑soft text‑muted border‑line`.  
4. Hovering any button triggers `hover:bg‑soft` and `hover:border‑brand/40`.  

```html
<button class="rounded-full p-2 bg-brand text-white border-brand/40">Today</button>
```

---

## Global Context Menu  

**What it is** – A fixed‑position overlay that appears on right‑click or three‑dot actions, offering contextual options (e.g., “Edit”, “Delete”, “Export”).  

**Why it matters** – Provides a discoverable, non‑intrusive way to access secondary actions without cluttering the main UI.  

**How it works** –  

- Positioned with `fixed inset-0 z-600` to sit above all other layers.  
- Uses `max-h-[calc(100vh-16px)]` to stay within the viewport, with `overflow-y-auto` for scrolling when content exceeds height.  
- Entry animation is `animate-drop`, giving a subtle slide‑down effect.  

> ⚠️ **Note** – The high `z-index` (600) ensures the menu is not hidden by any modal or panel, but developers should still respect the stacking context when adding new layers.

---

## CryptoOrbit Component  

**What it is** – A decorative, animated ring that showcases cryptocurrency icons in a rotating “orbit”.  

**Why it matters** – Adds a modern, kinetic visual cue that reinforces the product’s support for crypto‑related prospecting (e.g., targeting blockchain startups).  

**How it works** –  

1. A shared CSS block injects a conic‑gradient ring (`background: conic-gradient(...)`) that glows.  
2. A dashed track surrounds the ring, created with `border‑style: dashed`.  
3. The core rotates via the `co‑spin` keyframe; the outer ring counter‑rotates with `co‑unspin`.  
4. A subtle “beat” pulse (`co‑beat`) adds a breathing effect.  
5. The `prefers-reduced-motion` media query disables all animations for accessibility‑focused users.  

> 💡 **Tip** – When the component is placed inside a dark‑theme panel, override the gradient colours with CSS variables to maintain contrast.

---

## Cryptocurrency Icon Set  

**What it is** – SVG icons representing major cryptocurrencies, each coloured with its brand hue.  

**Why it matters** – Visual identification helps users quickly spot contacts working in the crypto space, supporting targeted outreach.  

**How it works** –  

| Crypto | Brand Colour | SVG Size |
|--------|--------------|----------|
| Bitcoin | `#f7931a` | `32px` |
| Ethereum | `#627eea` | `32px` |
| Solana | Gradient `#9945ff → #14f195` | `32px` |
| Tron | `#ef0027` | `32px` |

All icons default to `32 px` but can be scaled via a utility class (`w-8 h-8` for 2 rem). The icons are placed inside the rotating CryptoOrbit ring, inheriting the rotation animation.

---

## Reusable Row & Chip Utilities  

**What it is** – Two helper classes, `.cx-row` and `.cx-chip`, that standardise inline‑flex rows and interactive chips.  

**Why it matters** – Guarantees consistent spacing and hover feedback across disparate UI sections (e.g., tag lists, filter chips).  

**How it works** –  

- `.cx-row` → `display: inline-flex; gap: 6px; align-items: center;`  
- `.cx-chip` → `border-radius: 9999px; padding: 0.25rem 0.5rem; transition: transform 0.15s, box-shadow 0.15s;`  
  - On hover: `transform: translateY(-2px) scale(1.03); box-shadow: 0 0 4px rgba(255,255,255,0.6);`  

> ⚠️ **Note** – The chip’s white shadow is only visible in light mode; in dark mode the shadow colour automatically switches to a subtle gray via the `shadow‑pop` token.

---

## Dark‑Theme Accent Colours  

**What it is** – A palette of high‑contrast accent colours used when the UI is in dark mode.  

**Why it matters** – Provides visual hierarchy and alerts without relying on bright backgrounds that would break the dark aesthetic.  

**Palette**  

| Role | Hex | Usage |
|------|-----|-------|
| Primary (brand) | `#149954` (green) | Buttons, active toggles |
| Danger | `#e4312b` (red) | Error messages, destructive actions |
| Surface (background) | `#000000` (black) | Main panels |
| Text (foreground) | `#ffffff` (white) | Primary copy |
| Muted | `#777777` | Secondary text, disabled controls |

These colours are referenced via utility classes (`bg‑brand`, `text‑brand`, `bg‑warn`, `text‑warn`, etc.) and automatically swap when the theme toggles.

---

## Motion & Animation Catalog – Expanded Details  

**What it is** – A collection of micro‑interactions that make the desktop app feel alive and responsive.  

**Why it matters** – Small motions improve perceived performance, guide attention, and reinforce state changes.  

**Key Animations**  

| Animation | Trigger | Description |
|-----------|---------|-------------|
| `fade‑in` | Script steps, message bubbles | Opacity ramps from 0 % to 100 % over 150 ms. |
| `spinner` | Data loading, API calls | Rotates continuously (`animate‑spin`) with a thin stroke. |
| `animate‑drop` | Context menu, preview container, CryptoOrbit entry | Slides down 8 px while fading in, duration 200 ms. |
| `chevron‑rotate` | Expandable panels | Rotates 180° to indicate open/closed state. |
| `co‑spin` / `co‑unspin` | CryptoOrbit ring | Continuous clockwise / counter‑clockwise rotation at 12 s per turn. |
| `co‑beat` | CryptoOrbit core | Subtle scale‑pulse (1 → 1.05) every 2 s. |

> 💡 **Tip** – For users who enable “Reduce Motion” in the OS, the `prefers-reduced-motion` media query automatically disables all keyframe animations, falling back to instant state changes.

---

### 49. Theme & Color Tokens  

| Token | Hex (Light) | Hex (Dark) | Role |
|-------|-------------|------------|------|
| **brand** | `#0066FF` | `#4A90E2` | Primary brand actions, links, and highlights |
| **soft** | `#F5F7FA` | `#1E1E2A` | Backgrounds for cards, panels, and neutral surfaces |
| **line** | `#E0E4EB` | `#2A2A38` | Borders, dividers, and subtle separators |
| **muted** | `#9AA5B1` | `#7A7A90` | Secondary text, hints, and disabled UI elements |
| **ok** | `#28A745` | `#4CAF50` | Positive status (online, success) |
| **warn** | `#FFC107` | `#FFB300` | Cautionary status (warning, pending) |
| **bad** | `#DC3545` | `#E53935` | Negative status (error, offline) |

> 💡 **Tip** – Use the `bg‑<token>/10` utility to apply a 10 % opacity tint (e.g., `bg‑brand/10`) for subtle emphasis without overwhelming the layout.

---

### 55. Shadow Tokens  

| Token | Light Theme | Dark Theme | Typical Use |
|-------|-------------|------------|-------------|
| **shadow-sm** | `0 1px 2px rgba(0,0,0,0.05)` | `0 1px 2px rgba(0,0,0,0.15)` | Small UI elements (buttons, inputs) |
| **shadow-md** | `0 4px 6px rgba(0,0,0,0.10)` | `0 4px 6px rgba(0,0,0,0.30)` | Cards, modal dialogs |
| **shadow-lg** | `0 10px 15px rgba(0,0,0,0.15)` | `0 10px 15px rgba(0,0,0.45)` | Overlays, pop‑overs |

All components inherit `rounded-xl` for cards and `rounded-md` for buttons, paired with the appropriate shadow token to maintain visual hierarchy.

---

### 56. Iconography Guidelines  

| Icon | Size (px) | Context | Color Class |
|------|-----------|---------|-------------|
| **Radar** | 24 | Hub status overview | `text‑brand` |
| **Bot** | 24 | Automation panel | `text‑muted` |
| **Megaphone** | 24 | Campaign launch | `text‑ok` |
| **Power** | 32 | Disconnect button | `text‑bad` |
| **Spinner** | 20 | Loading indicator | `text‑muted` |
| **Check** | 15 | Success badge | `text‑ok` |
| **Copy** | 15 | Clipboard actions | `text‑muted` |
| **ExternalLink** | 15 | External resources | `text‑muted` |
| **CryptoOrbit** | 32 | Crypto‑related widgets | `text‑brand` |

*All icons are placed inside a **10 × 10 px** square with a background tint (`bg‑brand/10`). The foreground inherits the token‑based color class, ensuring consistent emphasis across light and dark themes.*

> ⚠️ **Note** – Do not exceed the prescribed square size; larger icons should be wrapped in a container that respects the `rounded‑full` radius to keep visual rhythm.

---

### 45. Button Styling & Interaction  

| Variant | Class | Typical Use | Hover / Focus |
|---------|-------|-------------|---------------|
| **Primary** | `btn btn‑primary` | Main actions (e.g., “Add Lead”) | `bg‑brand‑600` → `bg‑brand‑700` |
| **Ghost** | `btn btn‑ghost` | Secondary actions (e.g., “Cancel”) | `bg‑soft‑200` → `bg‑soft‑300` |
| **Danger** | `btn btn‑danger` | Destructive actions (e.g., “Disconnect”) | `bg‑bad‑600` → `bg‑bad‑700` |
| **Loading** | `btn btn‑primary` + `<Spinner />` | In‑flight operations | Spinner replaces icon, button disabled |

**Interaction flow** – When a button is clicked, the UI swaps the icon with a `<Spinner />` component, disables further clicks, and re‑enables once the async task resolves.

```mermaid
flowchart TD
    A[User clicks button] --> B[Replace icon with Spinner]
    B --> C[Disable button]
    C --> D[Perform async operation]
    D -->|Success| E[Restore original icon]
    D -->|Error| F[Show error badge]
    E --> G[Enable button]
    F --> G
```

---

### 46. Loading & Empty State Patterns  

#### Table Skeleton Loading  

```html
<div class="grid gap-3 animate-pulse">
  <div class="h-4 bg-soft rounded-md w-3/4"></div>
  <div class="h-4 bg-soft rounded-md w-1/2"></div>
  <div class="h-4 bg-soft rounded-md w-5/6"></div>
</div>
```

*Utility classes*: `animate-pulse` for subtle shimmer, `bg‑soft` for neutral tone, `rounded-md` for consistent radius.

#### Empty State Component  

```html
<div class="flex flex-col items-center p-5 rounded-xl bg-soft/10 text-muted">
  <svg class="w-12 h-12 mb-4 text-muted"></svg>
  <p class="text-sm font-semibold mb-2">No leads found</p>
  <button class="btn btn-ghost mt-2">Import CSV</button>
</div>
```

> 💡 **Tip** – Keep the empty‑state container inside a card (`rounded-xl`) so it inherits the same shadow and spacing scale as other panels.

---

### 48. Localization & Messaging  

| Message Type | Container Class | Text Color |
|--------------|----------------|------------|
| **Error** | `rounded-xl bg-bad/10 p-4` | `text-bad` |
| **Warning** | `rounded-xl bg-warn/10 p-4` | `text-warn` |
| **Info** | `rounded-xl bg-brand/10 p-4` | `text-brand` |
| **Success** | `rounded-xl bg-ok/10 p-4` | `text-ok` |

The UI uses a **details** element for manual hub connection, styled with `rounded-xl border border-line p-5`. Inside, labels use `font-semibold text-xs`, hints use `text-muted text-sm`, and the input fields inherit `bg-soft` backgrounds.

---

### 50. Form & Input Design  

*Spacing*: `p-5` inside the form container, `mb-3` between fields.  
*Typography*: `font-semibold` for labels, `text-sm` for helper text.  
*Borders*: `border border-line rounded-md`.  
*Focus state*: `outline-none ring-2 ring-brand/30`.  

```html
<input class="w-full p-3 border border-line rounded-md focus:ring-2 focus:ring-brand/30" />
```

> ⚠️ **Note** – Do not mix `rounded-xl` on inputs; reserve that radius for cards and panels to preserve the visual language.

---

### 52. Toggle Switches & Boolean Controls  

```html
<div class="flex items-center space-x-2">
  <label class="font-semibold text-sm text-muted">Enable Auto‑Sync</label>
  <input type="checkbox" class="toggle" />
  <p class="text-xs text-muted">Sync runs every 15 min</p>
</div>
```

*The toggle inherits `rounded-full` and uses `bg-muted` for the off state, `bg-ok` for the on state. The accompanying hint paragraph aligns with the card’s `space-y-4` spacing scale.*

---

### 53. Modal Dialogs & Motion  

| Element | Transition Class | Duration |
|---------|------------------|----------|
| **Backdrop** | `transition-opacity ease-out` | 200 ms |
| **Dialog** | `transform transition-transform ease-out` | 250 ms (scale from 95 % → 100 %) |
| **Close Icon** | `rotate-0 hover:rotate-90 transition-transform` | 150 ms |

The modal respects the global **corner radius** (`rounded-2xl`) and applies `shadow-lg` for depth. All motion follows the **Motion & Timing Catalog** (ease‑out, 200‑250 ms) to keep interactions snappy yet gentle.

---

### 57. Motion & Timing Catalog  

| Interaction | Timing | Easing |
|-------------|--------|--------|
| **Button hover** | 150 ms | `ease-out` |
| **Panel slide (sidebar)** | 300 ms | `cubic-bezier(0.4, 0, 0.2, 1)` |
| **Progress bar fill** | 400 ms | `linear` (via `transition-all`) |
| **Spinner rotation** | 800 ms | `linear infinite` |

All motion values are referenced via utility classes such as `duration-150`, `ease-out`, and `transition-all`.

---

### 61. Typography System – Details  

| Class | Size | Weight | Use |
|-------|------|--------|-----|
| `text-xl` | 20 px | `font-bold` | Primary headings (e.g., “Leads Overview”) |
| `text-lg` | 18 px | `font-semibold` | Section titles (e.g., “Recent Activity”) |
| `text-sm` | 14 px | `font-medium` | Labels, hints, secondary copy |
| `text-xs` | 12 px | `font-regular` | Footnotes, timestamps |
| `font-mono` | — | — | Key/value displays (e.g., API keys, amounts) |

> 💡 **Tip** – Pair `text‑muted` with `text‑sm` for hint paragraphs to maintain a clear visual hierarchy without adding extra color tokens.

---

### 62. Spacing Scale & Grid  

*Base unit*: `4px`.  
*Scale*: `0, 1, 2, 3, 4, 5, 6, 8, 10, 12` → `0, 4, 8, 12, 16, 20, 24, 32, 40, 48` px.  

Utility examples:  

- `p-5` → 20 px padding  
- `mb-6` → 24 px margin‑bottom  
- `gap-3` → 12 px grid gap  

The layout grid uses `grid-cols-12` with responsive breakpoints (`md:grid-cols-8`, `lg:grid-cols-6`). Cards occupy `col-span-12` on mobile, `col-span-6` on tablet, and `col-span-4` on desktop.

---

### 63. Corner Radius & Shape Language  

| Element | Radius Token | Visual Impact |
|---------|--------------|---------------|
| **Cards / Info Boxes** | `rounded-xl` (1.5 rem) | Soft, approachable containers |
| **Buttons** | `rounded-md` (0.75 rem) | Slightly tighter for clickability |
| **Toggle Switch** | `rounded-full` | Pill‑shaped for binary state |
| **Icons (badge background)** | `rounded-full` | Circular emphasis for status icons |

All radii are applied via utility classes (`rounded-xl`, `rounded-md`, `rounded-full`) to guarantee consistency across themes.

---

### 66. Component Styling – Cards, Tables, Buttons  

#### Cards  

```html
<div class="p-5 bg-soft rounded-xl shadow-md space-y-4">
  <!-- Header -->
  <h2 class="text-lg font-semibold text-brand">Hub Connection</h2>
  <!-- Body -->
  <div class="flex items-center gap-3">
    <div class="w-10 h-10 bg-brand/10 flex items-center justify-center rounded-full">
      <Radar size={24} class="text-brand" />
    </div>
    <span class="font-bold text-sm">Online</span>
    <Badge tone="ok" class="ml-auto">Connected</Badge>
  </div>
</div>
```

#### Tables  

- Header row: `bg-soft text-muted font-semibold text-xs py-2 px-3 rounded-t-xl`  
- Body rows: `text-sm text-ink-300 py-2 px-3 hover:bg-soft/20`  
- Border: `border-b border-line`  

#### Buttons (recap)  

| Variant | Class | Example |
|---------|-------|---------|
| Primary | `btn btn-primary` | `<button class="btn btn-primary">Add Lead</button>` |
| Ghost | `btn btn-ghost` | `<button class="btn btn-ghost">Cancel</button>` |
| Danger | `btn btn-danger` | `<button class="btn btn-danger"><Power size={15} class="text-bad" /> Disconnect</button>` |

> ⚠️ **Note** – Never combine `btn-primary` with `btn-ghost`; choose one variant to avoid conflicting background utilities.


---

# Prospector — User Journeys  

Below you’ll find the core journeys that most Prospector users follow.  
Each journey is broken down into concise steps and illustrated with a Mermaid flowchart, so you can see the exact path a user takes from start to finish.

---  

## 1️⃣ Typical Lead‑to‑Email Workflow  

> 💡 **Tip** – The right‑hand column constantly shows live progress, so you never lose sight of what’s happening.

| Step | Action | What you see |
|------|--------|--------------|
| 1 | **Import a contact list** (CSV) | File picker dialog |
| 2 | **Select a region shortcut or apply custom filters** | Filter bar on the left |
| 3 | **Run a search** that pulls data from multiple sources | Progress bar in the right column |
| 4 | **Monitor live progress** while the system gathers data | Real‑time numbers and status icons |
| 5 | **Review sourced information** in the **Sources** tab | Table of URLs, social profiles, etc. |
| 6 | **Edit AI‑generated email drafts** (placeholders are highlighted) | Inline editor with placeholder tags |
| 7 | **Send the cold‑email sequence** using a connected mailbox | “Send” button becomes active |
| 8 | **Track warm‑up metrics and replies** on the dashboard | Charts for opens, clicks, replies |

```mermaid
flowchart TD
    A[Import contact list] --> B[Select region / custom filters]
    B --> C[Run multi‑source search]
    C --> D[Live progress in right column]
    D --> E[Review Sources tab]
    E --> F[Edit AI‑generated drafts]
    F --> G[Send cold‑email sequence]
    G --> H[Track warm‑up metrics & replies]
```

---

## 2️⃣ Connecting a New Mailbox  

> ⚠️ **Note** – Outgoing emails are sent from the mailbox you link, and incoming replies are read inside Prospector.

1. Open the **menu** (⋯) in the top‑right corner.  
2. Choose **“Add Mailbox”** and select the mailbox type (e.g., Gmail, Outlook).  
3. Follow the **in‑app guide**: grant permissions, sign in, and confirm the connection.  
4. After linking, the mailbox appears in the **Sending Accounts** list.  

```mermaid
flowchart LR
    A[Open menu ⋯] --> B[Select mailbox type]
    B --> C[Follow in‑app guide]
    C --> D[Confirm connection]
    D --> E[Mailbox listed for sending]
```

---

## 3️⃣ Sharing Workspace Access (Hub Connection)  

> 💡 **Tip** – Use the hub address and invitation code to onboard agents instantly.

1. Navigate to the **Hub Connection** screen.  
2. Paste the **hub address** and the **invitation code**.  
3. Click **“Join”**.  
4. Invited agents automatically appear in the workspace and can start working immediately.  

```mermaid
flowchart TD
    A[Open Hub Connection screen] --> B[Paste hub address & invitation code]
    B --> C[Click Join]
    C --> D[Agents added to workspace]
```

---

## 4️⃣ Create Account → Campaign → Monitor  

1. **Create an account** (email + password).  
2. **Choose leads** from an imported list or existing library.  
3. **Write & save email templates** (AI can suggest content).  
4. **Select a sending mailbox** (the one you connected earlier).  
5. **Schedule the campaign** (immediate or future date).  
6. **Monitor progress** on the dashboard (opens, clicks, replies).  
7. **AI‑assisted replies** can automatically respond and suggest meeting times.  

```mermaid
flowchart LR
    A[Create account] --> B[Choose leads]
    B --> C[Write & save templates]
    C --> D[Select sending mailbox]
    D --> E[Schedule campaign]
    E --> F[Dashboard monitoring]
    F --> G[AI auto‑reply & meeting suggestions]
```

---

## 5️⃣ Import CSV → Email Verification → Campaign Creation  

> 💡 **Tip** – Launch the verification job from the **Command Palette** for a fast, keyboard‑first experience.

| Phase | Action |
|-------|--------|
| **Import** | Load a CSV of prospects. |
| **Verify** | Open the command palette → run **Email Verification** job. |
| **Create Campaign** | After verification finishes, start a new campaign. |
| **Select Leads** | Choose only the **verified** leads. |
| **Write Template** | Draft an email (AI can pre‑fill). |
| **Schedule Send** | Pick a date/time. |
| **Monitor** | Use the dashboard to watch engagement. |
| **Export** | Download engagement data as CSV for deeper analysis. |

```mermaid
flowchart TD
    A[Import CSV] --> B[Open Command Palette]
    B --> C[Run Email Verification]
    C --> D[Verification complete]
    D --> E[Create new campaign]
    E --> F[Select verified leads]
    F --> G[Write email template]
    G --> H[Schedule send]
    H --> I[Monitor via dashboard]
    I --> J[Export CSV]
```

---

## 6️⃣ Import CSV → Verify → Cold‑Email Sequence with Kanban  

1. **Import CSV** of leads.  
2. **Run email verification** (same as Journey 5).  
3. **Create a cold‑email sequence** (multiple steps).  
4. **Assign leads to stages** on a Kanban board (e.g., “Prospect”, “Contacted”, “Replied”).  
5. **Monitor engagement metrics** (open rate, reply rate).  
6. **Export results** as CSV.  
7. Throughout the process, **contextual tooltips** guide the user, and the UI updates in real time to reflect status changes.  

```mermaid
flowchart LR
    A[Import CSV] --> B[Verify emails]
    B --> C[Create cold‑email sequence]
    C --> D[Kanban board stage assignment]
    D --> E[Monitor engagement metrics]
    E --> F[Export results CSV]
```

---

## 7️⃣ Admin Area – Device & Overview Management  

> ⚠️ **Note** – Data is fetched lazily; switching tabs triggers component‑specific loads.

1. **Enter admin area** → app fetches the current user role.  
2. If role = **admin**, load **device** and **overview** data, then start polling for updates.  
3. **Switch tabs** – each tab lazily renders its component, possibly triggering its own fetch (e.g., Overview loads 14‑day stats).  
4. When a **device or pool change** occurs, the child component calls `onChanged`, causing a full reload of device and overview data.  

```mermaid
flowchart TD
    A[Enter admin area] --> B[Fetch user role]
    B -->|admin| C[Load device & overview data]
    C --> D[Start polling for updates]
    D --> E[Switch tabs → lazy render]
    E --> F[Device/pool change → onChanged]
    F --> G[Full reload of data]
```

---

## 8️⃣ Blacklist Management  

| Action | Steps |
|--------|-------|
| **Add entries** | 1. Select entry type (e.g., email, domain). 2. Enter values (comma, space, or newline separated). 3. Optionally add a reason. 4. Click **Add** → spinner appears → POST request sent → toast shows counts of added & duplicate entries → input cleared → list reloads. |
| **Remove entry** | 1. Click **trash** icon. 2. Confirm JavaScript dialog. 3. DELETE request sent → success toast shown → list reloads. |

```mermaid
flowchart LR
    A[Select type] --> B[Enter values]
    B --> C[Optional reason]
    C --> D[Click Add]
    D --> E[Spinner → POST]
    E --> F[Toast with results]
    F --> G[Clear input & reload list]

    H[Click trash] --> I[Confirm dialog]
    I --> J[DELETE request]
    J --> K[Success toast]
    K --> L[Reload list]
```

---

## 9️⃣ Brand Kit – FAQ Editing & Profile Generation  

**FAQ Editing**  
1. Open **Brand Kit** → **FAQ** section.  
2. **Add rows**, edit **question** and **answer** inline, or **delete** rows.  
3. If no rows exist, an empty placeholder prompts an AI suggestion.  

**Brand Profile Generation**  
1. Enter a **website URL** or a brief **description**.  
2. Click **Generate**.  
3. Receive a **toast notification** on success.  
4. Edit the auto‑filled fields before saving.  

```mermaid
flowchart TD
    A[Open Brand Kit → FAQ] --> B[Add/Edit/Delete rows]
    B --> C[Empty placeholder → AI suggestion]

    D[Enter website URL/description] --> E[Click Generate]
    E --> F[Success toast]
    F --> G[Edit fields → Save]
```

---

## 🔟 Call Campaign Lifecycle  

| Phase | Action | Result |
|-------|--------|--------|
| **Create** | Click **“Nouvelle campagne”**, enter a name, press **Enter** or click **Create** → API POST creates the campaign → redirect to detail page. | New campaign appears. |
| **Start** | On detail page, click primary **“Lancer”** (or **“Reprendre”** if paused) → POST to `/api/calls/campaigns/{id}/start` → active flag set → tab switches to **Desk** view. | Campaign runs. |
| **Pause** | Click ghost **“Pause”** → POST to `/api/calls/campaigns/{id}/pause` → status updates, current tab stays. | Campaign paused. |
| **Complete** | Click ghost **“Terminer”** → POST to `/api/calls/campaigns/{id}/complete` → status changes to **completed**, further start/pause actions disabled. | Campaign finished. |
| **Edit Settings** | Change fields (name, max attempts, retry minutes, refusal toggle) → local setter updates form state → **Save** sends updated data to server. | Settings persisted. |
| **Polling** | Campaign list page polls the endpoint every **8 seconds** → status badges, progress bars, and counts stay fresh. | Real‑time view. |
| **Empty State** | If a campaign has no leads, the UI prompts the user to add phone numbers via the **“Téléphones”** page before launching. | Guidance for missing data. |
| **AI Tab** | Configure automated responses and meeting scheduling → form state updated → applied to the campaign. | AI‑enhanced interactions. |

```mermaid
flowchart LR
    A[Click “Nouvelle campagne”] --> B[Enter name & Create]
    B --> C[API POST → Detail page]
    C --> D[Click “Lancer” / “Reprendre”]
    D --> E[POST /start → Active flag]
    E --> F[Desk view]
    F --> G[Click “Pause”]
    G --> H[POST /pause → Status paused]
    H --> I[Click “Terminer”]
    I --> J[POST /complete → Completed]
    K[Edit settings] --> L[Local setter → Save → Server]
    M[Poll list every 8 s] --> N[Refresh badges & progress]
    O[Empty leads] --> P[Prompt to add phones]
    Q[AI tab] --> R[Configure auto‑reply & meeting]
```

---  

### How to Use These Journeys  

- **Designers** can copy the flowcharts to prototype screens and verify that every interaction is accounted for.  
- **Developers** can map each step to UI components (e.g., command palette, modal, dashboard) and ensure the required API calls (`POST /api/calls/...`) are triggered at the right moments.  
- **Product managers** can spot friction points (e.g., multiple confirmations) and prioritize improvements such as consolidating dialogs or adding inline validation.  

> 💡 **Tip** – Because the UI updates in real time, always test the live‑progress column and polling intervals (4 s for About page messages, 5 s for campaign stats, 8 s for campaign list) to confirm the expected refresh behavior.  

---  

*All journeys are based solely on the documented behavior of Prospector.*

## 1️⃣1️⃣ Export Companies – From Filter to Download  

**What** – Exporting companies lets a user pull a curated list of prospects into Excel or CSV for offline analysis or import into another tool.  

**Why** – A clean export removes the need for manual copy‑pasting, guarantees the same data you see on screen, and lets you share a snapshot with teammates or external partners.  

**How** –  

```mermaid
flowchart TD
    A[Open Companies page] --> B[Apply filters (status, source, geography…)]
    B --> C[Click **Export** button]
    C --> D[Select maximum count & “Mark as exported” toggle]
    D --> E[Choose format: Excel ⟶ CSV]
    E --> F[App sends download request]
    F --> G[Backend creates file & returns reference]
    G --> H[Toast appears: “Exported X records → file.xlsx”]
    H --> I[File automatically downloaded]
```

> 💡 **Tip** – Keep the “Mark as exported” option checked if you want the system to track which rows have already been sent out; this prevents duplicate outreach later.  

> ⚠️ **Note** – The export respects the maximum count you set; exceeding it will truncate the file without error.

---

## 1️⃣2️⃣ Add a New Company via Modal  

**What** – Adding a company creates a new prospect record directly from the UI.  

**Why** – Quick entry avoids the friction of navigating to a separate admin screen and keeps your prospecting pipeline up‑to‑date.  

**How**  

```mermaid
flowchart TD
    A[User clicks **Add** on Companies page] --> B[Modal opens with empty form]
    B --> C[Fill required fields (name, domain, source, etc.)]
    C --> D[Click **Save**]
    D --> E[App posts data to backend]
    E --> F[Backend returns success & new company ID]
    F --> G[Toast: “Company added”]
    G --> H[Modal closes & list refreshes]
```

> 💡 **Tip** – Use the same naming conventions you use in your CRM; this makes later merging effortless.

---

## 1️⃣3️⃣ Contact Filtering & Bulk‑Mark Exported  

**What** – Filtering narrows the contact list, while bulk‑mark lets you flag many contacts as exported in one step.  

**Why** – Efficiently isolate the exact segment you need (e.g., “Verified ✓”) and keep export status in sync without repetitive clicks.  

**How**  

```mermaid
flowchart TD
    A[Open Contacts page] --> B[Select status chips (e.g., Verified, New)]
    B --> C[Enter search term (debounced) → List updates]
    C --> D[Select multiple rows (checkboxes)]
    D --> E[Click **Bulk action** → “Mark as exported”]
    E --> F[Confirm dialog]
    F --> G[POST /api/contacts/bulk]
    G --> H[Backend processes & may create background job]
    H --> I[UI reloads statistics or redirects to Jobs page]
```

> ⚠️ **Note** – The debounce means the list only refreshes after you stop typing for a short interval; this reduces unnecessary API calls.

---

## 1️⃣4️⃣ Dashboard Quick‑Insight Journey  

**What** – The Dashboard aggregates daily contact growth, source contribution, and geographic spread.  

**Why** – A single glance tells you which campaigns are delivering leads, where they’re coming from, and whether you’re expanding into new regions.  

**How**  

```mermaid
flowchart TD
    A[User opens Dashboard] --> B[Stat cards load (growth, sources, geography)]
    B --> C[Hover over a source → tooltip with detailed count]
    C --> D[Click a source card → navigates to filtered Contacts view]
    D --> E[Explore underlying data or start an export]
```

> 💡 **Tip** – Use the source‑card navigation to instantly drill‑down into the segment that’s driving the most growth.

---

## 1️⃣5️⃣ FAQ Toggle Interaction  

**What** – FAQ items expand/collapse to reveal answers.  

**Why** – Keeps the help section tidy while still giving instant access to details when needed.  

**How**  

```mermaid
flowchart TD
    A[User clicks a question] --> B[Arrow icon rotates]
    B --> C[Answer panel animates into view]
    C --> D[User reads answer]
    D --> E[Click again → panel collapses & arrow resets]
```

> 💡 **Tip** – The animation is CSS‑driven; no extra loading time is incurred.

---

## 1️⃣6️⃣ Do Not Call (DNC) List Management  

**What** – Uploading a DNC list blocks outbound calls to numbers you’ve flagged as prohibited.  

**Why** – Guarantees compliance with tele‑marketing regulations and protects your brand reputation.  

**How**  

```mermaid
flowchart TD
    A[Open DNC Management page] --> B[Select country]
    B --> C[Upload CSV/Excel file]
    C --> D[Spinner shows processing]
    D --> E[Toast: “Added X numbers”]
    E --> F[List reloads with new entries]
    F --> G[Generate call list → click **Generate**]
    G --> H[File download (Excel) starts]
    H --> I[Toast: “Y numbers ready”]
```

> ⚠️ **Note** – The spinner indicates the backend is parsing the file; large uploads may take a few seconds.

---

## 1️⃣7️⃣ File Viewer & Download Lifecycle  

**What** – Users can preview, download, or delete files stored in the system.  

**Why** – Centralised file handling avoids hunting through email threads or local folders.  

**How**  

```mermaid
flowchart TD
    A[File row → click **eye**] --> B[Modal opens with details]
    B --> C[User clicks **Download** in modal]
    C --> D[GET /api/files/{id}/download]
    D --> E[Browser saves file]
    E --> F[Toast on error (if any)]

    A --> G[Row → click **download** icon] --> D

    A --> H[Row → click **trash** icon] --> I[DELETE request]
    I --> J[Toast confirms deletion] --> K[Row disappears]
```

> 💡 **Tip** – Use the modal view to verify file metadata before downloading large assets.

---

## 1️⃣8️⃣ Inbox Filtering, Auto‑Refresh & Manual Refresh  

**What** – The Inbox shows inbound messages; filters refine the view, and the list refreshes automatically.  

**Why** – Guarantees you never miss a new lead while still letting you focus on a specific segment (e.g., “Unread”).  

**How**  

```mermaid
flowchart TD
    A[Open Inbox] --> B[Click **Filter** button]
    B --> C[Query parameters updated → /api/mail/inbox]
    C --> D[Filtered list renders]

    D --> E[Polling hook triggers every 10 s] --> F[Backend returns new messages]
    F --> G[UI updates list]

    D --> H[User clicks **Refresh** button] --> I[Immediate fetch → same endpoint]
```

> ⚠️ **Note** – Auto‑refresh runs in the background; if you have many messages, the UI may show a brief loading spinner during each poll.

---

## 1️⃣9️⃣ Reply to a Lead with AI Draft  

**What** – Compose a reply to an inbound lead, optionally using an AI‑generated draft.  

**Why** – Speeds up response time while maintaining a personalized tone.  

**How**  

```mermaid
flowchart TD
    A[Select message from Inbox] --> B[Thread panel opens]
    B --> C[AI draft appears (optional)]
    C --> D[User edits draft or clicks **Regenerate** with custom instructions]
    D --> E[Click **Send**]
    E --> F[POST reply to backend]
    F --> G[Thread updates with sent message]
    G --> H[Inbox list refreshes (poll or manual)]
```

> 💡 **Tip** – Provide specific instructions (e.g., “Mention our free trial”) before regenerating to get a more targeted response.

---

## 2️⃣0️⃣ Search Job Lifecycle (Nouvelle recherche)  

**What** – Launching a new search job crawls the web for leads based on defined criteria.  

**Why** – Automates lead discovery, freeing you from manual research.  

**How**  

```mermaid
flowchart TD
    A[User clicks **Nouvelle recherche**] --> B[Backend job created]
    B --> C[Job card appears with status “Running”]
    C --> D[If job produces a file → **Download** button enabled]
    D --> E[User clicks **Download** → file saved]
    C --> F[If job fails → error message displayed]
    C --> G[User clicks **Reprendre** to resume a paused job]
```

> ⚠️ **Note** – A paused job can be resumed only while the backend still retains its state; otherwise you’ll need to start a new search.

---

## 2️⃣1️⃣ Library Dossier Edit & AI Completion  

**What** – Dossiers (company files) can be edited, and AI can be invoked to enrich research.  

**Why** – Keeps your knowledge base current and leverages AI to fill gaps quickly.  

**How**  

```mermaid
flowchart TD
    A[Open Library → search for a company] --> B[Click dossier card]
    B --> C[Modal loads with notes textarea]
    C --> D[Edit notes → click **Enregistrer la note**]
    D --> E[API call saves note → toast confirms]
    C --> F[Click **Compléter avec l'IA**]
    F --> G[Navigate to Research page]
    G --> H[Prompt pre‑filled with dossier name & domain]
```

> 💡 **Tip** – Use the AI completion after you’ve added all known facts; the model will then suggest missing data (e.g., recent funding rounds).

---

## 2️⃣2️⃣ Logs Monitoring & Refresh  

**What** – The Logs page displays system activity, filterable by level and searchable by job ID or term.  

**Why** – Helps you troubleshoot performance issues and verify that background jobs run as expected.  

**How**  

```mermaid
flowchart TD
    A[Open Logs page] --> B[Select log level (Info, Warn, Error)]
    B --> C[Optional: enter job ID / search term]
    C --> D[Toggle “Lenteurs / blocages”]
    D --> E[Toggle “Actualiser toutes les 10 s”]
    E --> F[Log entries render]
    F --> G[Click entry → expands details]
```

> ⚠️ **Note** – Enabling the 10‑second auto‑refresh adds a network request each interval; use it only when actively debugging.

---

## 2️⃣3️⃣ Mailbox Connection & Settings  

**What** – Adding a new sending mailbox integrates an email account for outbound campaigns.  

**Why** – Centralises all email activity, tracks deliverability, and lets you switch providers without leaving the app.  

**How**  

```mermaid
flowchart TD
    A[User opens Mailboxes page] --> B[Click **Connecter un compte**]
    B --> C[Choose provider preset or Manual entry]
    C --> D[Fill credentials (SMTP, API key, etc.)]
    D --> E[Optional: test connection]
    E --> F[Click **Connecter**]
    F --> G[Backend validates & creates mailbox]
    G --> H[Modal closes → mailbox list reloads]
    H --> I[New account appears with settings badge]
```

> 💡 **Tip** – Always run the connection test; it catches typos before the mailbox goes live.

---

## 2️⃣4️⃣ Pause / Resume Mailbox  

**What** – Temporarily stop or restart an active mailbox.  

**Why** – Gives you control over sending volume, useful during maintenance or when a campaign is on hold.  

**How**  

```mermaid
flowchart TD
    A[Mailbox card shows **Pause** button] --> B[User clicks **Pause**]
    B --> C[act("pause") request sent]
    C --> D[Status badge updates to “Paused”]
    D --> E[Button swaps to **Resume**]

    E --> F[User clicks **Resume**]
    F --> G[act("resume") request sent]
    G --> H[Status badge changes to “Active”]
    H --> I[Button returns to **Pause**]
```

> ⚠️ **Note** – Pausing preserves the send history; the mailbox can be resumed later without losing data.

---

## 2️⃣5️⃣ Meetings Calendar Refresh  

**What** – The Meetings page shows a 6‑week grid of scheduled calls, refreshed periodically.  

**Why** – Keeps sales teams aware of upcoming engagements and lets them join meetings directly from the UI.  

**How**  

```mermaid
flowchart TD
    A[User opens Meetings page] --> B[Calculate start & end dates for 6‑week grid]
    B --> C[Fetch bookings via API]
    C --> D[Render each booking as MeetingCard (status, time, join link)]
    D --> E[Poll backend every 30 s]
    E --> F[If new bookings → update grid]
    F --> G[User navigates months or selects a day → re‑calculate & fetch]
```

> 💡 **Tip** – The join link on each MeetingCard opens the video call in a new tab, so you never lose your place in the calendar.

## 2️⃣6️⃣ Odoo Connector Lifecycle  

**What it is** – A two‑step integration that links Prospector with an Odoo ERP instance so that contacts, companies and campaigns can be synchronized automatically.  

**Why it matters** – Sales teams that already use Odoo can push verified leads directly into their CRM without manual export/import, keeping data consistent and saving hours of repetitive work.  

**How it works** –  

```mermaid
flowchart TD
    A[Install “Agent Prospector Connector” in Odoo] --> B[Generate API key in Odoo]
    B --> C[Open Prospector → Odoo page]
    C --> D[Click primary “Add Odoo connection” button]
    D --> E[Fill modal form (name, URL, API key, etc.)]
    E --> F[Click “Enregistrer et tester”]
    F --> G{Test request succeeds?}
    G -- Yes --> H[Toast “Connection successful”]
    G -- No --> I[Toast “Connection failed” + error details]
    H --> J[Connection appears in list with green badge]
    I --> K[Connection appears with red badge]
    J --> L[Toggle options / push campaigns / run further tests]
    K --> L
```

### Step‑by‑step  

1. **Install the Odoo module** – In your Odoo backend, add the *Agent Prospector Connector* from the marketplace and activate it.  
2. **Generate an API key** – Inside Odoo, open the connector settings and click *Generate API key*. Copy the key.  
3. **Create the connection** – In Prospector, go to the Odoo page, click the primary button in the header, paste the key and other required fields, then press **Enregistrer et tester**.  
4. **Validate** – A toast informs you whether the test succeeded. The connection list refreshes and shows a status badge (green = ready, red = error).  
5. **Manage** – Edit or delete the connection via the card actions (see sections 2️⃣7️⃣ and 2️⃣8️⃣).  

> 💡 **Tip** – Keep the API key secret; you can erase it later from the Settings page (see section 2️⃣9️⃣).  

---

## 2️⃣7️⃣ Editing & Deleting an Odoo Connection  

**What it is** – Simple CRUD actions for existing Odoo integrations.  

**Why it matters** – Companies often change Odoo URLs, credentials, or discontinue a connection; quick edits prevent downtime.  

**How it works** –  

```mermaid
flowchart LR
    A[User clicks “Edit” on Odoo card] --> B[Modal opens pre‑filled]
    B --> C[User updates fields]
    C --> D[Click “Enregistrer et tester”]
    D --> E[Toast with result]
    E --> F[Connection list reloads]

    G[User clicks “Delete” on Odoo card] --> H[Browser confirm dialog]
    H --> I[User confirms]
    I --> J[DELETE request sent]
    J --> K[Connection list reloads]
```

### Edit flow  

1. Click the **edit** icon on the desired connection card.  
2. The same modal used for creation appears, already filled with current values.  
3. Change any field (e.g., URL, name).  
4. Press **Enregistrer et tester** → toast shows success/failure.  
5. The list refreshes, reflecting the updated badge.  

### Delete flow  

1. Click the **trash** icon on the connection card.  
2. A native browser confirmation dialog appears.  
3. Confirm → Prospector sends a `DELETE` request.  
4. The list refreshes, removing the card.  

> ⚠️ **Note** – Deleting a connection does **not** delete any data already imported into Prospector; it only removes the sync link.  

---

## 2️⃣8️⃣ Phone Connector Management  

**What it is** – Configuration of external telephony services (e.g., Twilio, Vonage) that enable click‑to‑call and WhatsApp outreach from within Prospector.  

**Why it matters** – Direct dialing from the lead view shortens the outreach loop and lets SDRs log calls automatically.  

**How it works** –  

```mermaid
flowchart TD
    A[Open Connectors page] --> B[Grid of existing phone services]
    B --> C{User action}
    C -->|Test| D[Click test icon → health check]
    C -->|Set default| E[Click star icon → default badge]
    C -->|Delete| F[Click trash → confirm → DELETE]
    D --> G[Toast “Connector OK” / “Failed”]
    E --> H[Default connector highlighted]
    F --> I[Connector removed from grid]
```

### Adding a new phone connector  

1. Click **Add connector** → modal opens.  
2. Read the purpose and setup steps displayed at the top.  
3. Fill **Name** and any required fields (API token, SID, etc.).  
4. Optionally press **Test** to verify connectivity.  
5. Press **Save** → the connector appears in the grid.  

> 💡 **Tip** – After saving, click the **star** icon to make this connector the default for all outbound calls.  

---

## 2️⃣9️⃣ Importing Contacts (CSV)  

**What it is** – Bulk upload of leads or companies from a CSV file into Prospector’s contact database.  

**Why it matters** – Enables rapid onboarding of prospect lists from external sources (e.g., purchased lists, marketing platforms).  

**How it works** –  

```mermaid
flowchart LR
    A[User clicks central drop zone] --> B[File picker opens]
    B --> C[Select CSV file]
    C --> D[Optional: choose default country]
    D --> E[Click “Import” button]
    E --> F[Spinner appears]
    F --> G[Import finishes]
    G --> H[Result summary displayed]
```

### Detailed steps  

1. Drag‑and‑drop or click the **central drop zone** on the Contacts page.  
2. Choose the CSV file from the file explorer.  
3. If the file lacks country codes, optionally select a **default country** from the dropdown.  
4. Press **Import**.  
5. A spinner indicates processing; once it disappears, a summary (rows processed, errors, duplicates) appears below the button.  

> ⚠️ **Note** – Errors are listed with line numbers; correct the CSV and re‑import only the failed rows.  

---

## 3️⃣0️⃣ Adding Leads to a Campaign  

**What it is** – A quick‑action dialog that moves selected leads into an existing or new email campaign.  

**Why it matters** – Streamlines the hand‑off from prospecting to outreach, ensuring no qualified lead is left behind.  

**How it works** –  

```mermaid
flowchart TD
    A[Select leads in list or Kanban] --> B[Click “Add to Campaign”]
    B --> C[Dialog opens]
    C --> D[Choose existing campaign OR type new name]
    D --> E[Optional: set lead limit]
    E --> F[Click “Add”]
    F --> G[Toast “Leads added”]
    G --> H[Navigate to campaign page (optional)]
```

### Steps in practice  

1. Highlight one or more lead cards (checkboxes or shift‑click).  
2. Click the **Add‑to‑Campaign** button on the toolbar.  
3. In the modal, pick a campaign from the dropdown or type a fresh name to create on‑the‑fly.  
4. Set a **limit** if you only want a subset of the selected leads.  
5. Press **Add** → a toast confirms success.  
6. Click the **Go to campaign** link in the toast to jump directly to the campaign overview.  

> 💡 **Tip** – If you frequently add leads to the same campaign, set it as the default in the dialog’s dropdown for one‑click addition.  

---

## 3️⃣1️⃣ Research Dossier Creation  

**What it is** – An AI‑assisted workflow that gathers web data, parses it, verifies emails, and compiles a structured dossier for a prospect or market segment.  

**Why it matters** – Provides SDRs with ready‑to‑use intel (company size, tech stack, decision‑makers) without manual research.  

**How it works** –  

```mermaid
flowchart TD
    A[User selects an idea from the list] --> B[Assistant launches automated steps]
    B --> C[Web crawling]
    C --> D[Data parsing]
    D --> E[Email verification]
    E --> F[UI updates with status icons & elapsed seconds]
    F --> G{All steps completed?}
    G -- Yes --> H[Save button becomes active]
    G -- No --> I[Progress bar continues]
    H --> J[User clicks “Save” → dossier stored in Library]
```

### Interaction flow  

1. On the **Research** page, click an idea card (e.g., “FinTech SaaS”).  
2. The assistant starts a pipeline: crawling, parsing, verifying.  
3. Real‑time status icons (⏳ running, ✅ done, ❌ error) and a timer show progress.  
4. When every step finishes, the **Save** button lights up.  
5. Click **Save** → the dossier appears in the **Library** for later use.  

> ⚠️ **Note** – If you try to apply field corrections before saving, a toast reminds you to store the dossier first.  

---

## 3️⃣2️⃣ Building & Submitting a Search Job  

**What it is** – A configurable search that pulls leads from multiple sources based on keywords, geography, and source toggles.  

**Why it matters** – Allows precise targeting (e.g., “AI startups in Germany”) while respecting platform limits.  

**How it works** –  

```mermaid
flowchart LR
    A[User opens Search page] --> B[Add keywords (comma/semicolon/new line)]
    B --> C[Select countries (individual or region)]
    C --> D[Toggle source options (include/exclude)]
    D --> E[Click “Submit”]
    E --> F{Validate combos ≤ max?}
    F -- Yes --> G[Job ID generated]
    G --> H[Job appears in Recent Jobs list]
    F -- No --> I[UI blocks submission + warning toast]
```

### Detailed flow  

1. **Keywords** – Type them separated by commas, semicolons, or line breaks.  
2. **Countries** – Choose from the dropdown; you can pick whole regions (e.g., “EU”).  
3. **Sources** – Use the **toggleSource** buttons to enable/disable each data provider; optionally add to the **exclude list** via **toggleExclude**.  
4. Press **Submit**.  
5. The front‑end validates that the total number of keyword‑country combinations does not exceed the allowed maximum.  
   * If it exceeds, the button is disabled and a warning toast appears.  
   * If valid, a **Job ID** is shown and the job is added to the **Recent Jobs** panel.  

> 💡 **Tip** – Re‑use a saved keyword set by copying it into the field; this reduces typing errors.  

---

## 3️⃣3️⃣ API Integration Configuration  

**What it is** – Settings page where users can store, test, and erase secret API keys for external services (e.g., LinkedIn, Clearbit).  

**Why it matters** – Securely managing keys ensures integrations work while protecting credentials.  

**How it works** –  

```mermaid
flowchart TD
    A[Navigate to Settings → API Integrations] --> B[Edit secret field]
    B --> C[Optionally click “Erase”]
    C --> D[Confirmation dialog]
    D --> E[Key cleared (masked input) ]
    B --> F[Click “Tester”]
    F --> G{Test succeeds?}
    G -- Yes --> H[Toast “Key valid”]
    G -- No --> I[Toast “Invalid key”]
    H & I --> J[Click “Enregistrer” to persist changes]
```

### Steps  

1. Open **Settings** → **API Integrations**.  
2. The secret input shows a masked value if a key already exists.  
3. To replace it, type a new key; to remove, click the **Erase** button, confirm, and the field becomes empty.  
4. Press **Tester** – the app sends a verification request to the external service.  
5. A toast reports success or failure.  
6. Click **Enregistrer** to save the new state.  

> ⚠️ **Note** – Removing a key disables any feature that depends on that integration until a new key is provided.  

---

## 3️⃣4️⃣ Initial Setup Checklist (“Mise en route”)  

**What it is** – A guided onboarding checklist that tracks completion of essential configuration steps.  

**Why it matters** – Guarantees that new users finish critical tasks (e.g., connecting mailbox, adding a connector) before launching campaigns, reducing support tickets.  

**How it works** –  

```mermaid
flowchart LR
    A[User opens Setup page] --> B[Checklist displayed with items]
    B --> C[User completes an item (e.g., “Connect mailbox”)]
    C --> D[Item shows checkmark]
    D --> E[Badge updates to reflect overall progress]
    E --> F[All items checked → “Ready to launch” badge]
```

### Typical items  

- Connect primary mailbox  
- Add at least one phone connector  
- Create first Odoo connection (optional)  
- Verify API keys  
- Run a test import  

> 💡 **Tip** – Clicking a checklist item jumps directly to the relevant settings page, speeding up onboarding.

## 4️⃣ Verify Page – Email Validation Workflow  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Open Verify Page] --> B[Select “Coller une liste” tab]
    B --> C[Paste or type email addresses]
    C --> D[UI detects unique addresses & shows count]
    D --> E[Choose SMTP option & toggle “Enregistrer dans la base”]
    E --> F[Click “Vérifier”]
    F --> G[Loading spinner appears]
    G --> H[API call runs]
    H --> I[Results table appears]
    I --> J[Filter by status, copy, export CSV/Excel]
```

> 💡 Tip  
> The UI automatically removes duplicates before sending the verification request, saving API quota and time.

> ⚠️ Note  
> The “Enregistrer dans la base” toggle only persists verified addresses when the user has the necessary permissions.

---

## 5️⃣ Import File Tab – Bulk Verification  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Open Verify Page] --> B[Select “Importer un fichier” tab]
    B --> C[Upload CSV/Excel file (>500 addresses)]
    C --> D[File parsed & unique addresses extracted]
    D --> E[Click “Vérifier”]
    E --> F[API call processes all addresses]
    F --> G[Results table displayed]
```

> 💡 Tip  
> Use a simple two‑column CSV (email, name) to keep the import quick and error‑free.

---

## 6️⃣ Result Interaction – Filtering & Export  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Results table visible] --> B[Click status pill (Valid / Invalid / Risky)]
    B --> C[Table updates to show only selected status]
    C --> D[Choose “Copy all valid emails”]
    D --> E[Emails copied to clipboard]
    E --> F[Or click “Download CSV”]
    F --> G[CSV of current view downloaded]
    G --> H[Or click “Download Excel (clean)”]
    H --> I[Excel file includes optional risky addresses]
```

> ⚠️ Note  
> The “Download Excel (clean)” option can be toggled to include or exclude risky addresses, depending on compliance needs.

---

## 7️⃣ Setup Workflow – First‑Time Configuration  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Launch App] --> B[No account detected → Setup screen]
    B --> C[Enter Display Name, Username, Password]
    C --> D[Receive Recovery Key & Auth Token]
    D --> E[Redirect to Main Dashboard]
```

> 💡 Tip  
> Store the recovery key in a secure password manager; it is required for future password resets.

---

## 8️⃣ Login Workflow – Daily Access  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Open App] --> B[Login screen]
    B --> C[Enter Username & Password]
    C --> D[Receive Auth Token]
    D --> E[Access Dashboard]
```

> ⚠️ Note  
> Tokens expire after a configurable period; re‑login is required for continued access.

---

## 9️⃣ Password Reset Workflow – Recovery  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Login screen] --> B[Click “Forgot Password?”]
    B --> C[Enter Username]
    C --> D[Enter Recovery Key]
    D --> E[Set New Password]
    E --> F[Receive New Auth Token & Recovery Key]
    F --> G[Auto‑login to Dashboard]
```

> 💡 Tip  
> The new recovery key should be regenerated and stored securely after each reset.

---

## 🔟 Activity Workflow – Campaign Insight  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Dashboard] --> B[Select Campaign from Inbox list]
    B --> C[Open Activity Table]
    C --> D[Drill down into Contact Card]
    D --> E[View Email & Call Logs]
```

> ⚠️ Note  
> Activity tables are refreshed automatically every 5 minutes to reflect real‑time engagement.

---

## 1️⃣1️⃣ Campaign Creation – End‑to‑End  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Dashboard] --> B[Click “New Campaign”]
    B --> C[Enter Campaign Name]
    C --> D[Select Leads (Kanban or Import)]
    D --> E[Schedule Send Time]
    E --> F[Click “Create”]
    F --> G[System sends emails & logs outgoing]
    G --> H[Incoming replies appear under “Unread”]
    H --> I[Mark replies as read]
    I --> J[Log calls via Calls screen]
    J --> K[Schedule callbacks]
    K --> L[Dashboard shows upcoming callbacks]
```

> 💡 Tip  
> Use the AI Assist to generate personalized subject lines before sending.

---

## 1️⃣2️⃣ Device Management – Adding a New Device  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Admin Area – Devices] --> B[Click “Add Device”]
    B --> C[Fill Quota Fields]
    C --> D[Save]
    D --> E[Generate Enrollment Code]
    E --> F[Distribute Code to Client Machine]
```

> ⚠️ Note  
> The enrollment code is single‑use; once distributed, it cannot be regenerated.

---

## 1️⃣3️⃣ Offline Detection – Automatic Status Update  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Device pings server] --> B[If no ping within ONLINE_S timeout]
    B --> C[Mark device as Offline]
    C --> D[Update summary panel count]
```

> 💡 Tip  
> Adjust the ONLINE_S setting in the admin panel to match your network latency.

---

## 1️⃣4️⃣ AI Email Generation – Cold Email Draft  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Open AI Assist] --> B[Select “email” kind]
    B --> C[Choose field (e.g., offer)]
    C --> D[Enter Current Draft (optional)]
    D --> E[Add Specific Instructions]
    E --> F[Select “write” mode]
    F --> G[Click “Generate”]
    G --> H[Receive JSON with subject & body]
    H --> I[Show result in pane]
```

> ⚠️ Note  
> The AI preserves variables (e.g., {{first_name}}) in the generated text.

---

## 1️⃣5️⃣ AI Email Correction – Fix Mode  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Open AI Assist] --> B[Switch to “fix” mode]
    B --> C[Paste current email text (and subject if needed)]
    C --> D[Submit]
    D --> E[AI returns corrected version]
    E --> F[Result displayed, ready to copy]
```

> 💡 Tip  
> Use “fix” mode for quick grammar or tone adjustments before sending.

---

## 1️⃣6️⃣ Device Deletion – Release Claims  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Admin Area – Devices] --> B[Select Device]
    B --> C[Click “Delete”]
    C --> D[Confirm with release_claims=true]
    D --> E[Release all assigned pool items]
    E --> F[Delete related claims & stats]
    F --> G[Log audit entry]
    G --> H[Remove device record]
```

> ⚠️ Note  
> Deleting a device with `release_claims=true` frees resources but may affect ongoing campaigns that rely on those claims.

---

## 1️⃣7️⃣ Blacklist Management – Adding Entries  
### Step‑by‑step Flow  
```mermaid
flowchart TD
    A[Open Blacklist screen] --> B[Enter Kind (email/domain)]
    B --> C[Paste list of values]
    C --> D[Click “Add”]
    D --> E[Backend stores entries]
    E --> F[Update matching contacts to “blacklisted”]
    F --> G[Return counts of added vs. duplicate values]
```

> 💡 Tip  
> Regularly review the blacklist to keep it up‑to‑date and avoid sending to invalid addresses.

---

## 1️⃣8️⃣ Call Script Generation  
### How the Call Assistant Builds a Structured Script  

1. **Lead Selection**  
   - User opens the **Call Assistant** panel from the lead detail view.  
   - The panel lists all contacts linked to the selected company.  

2. **Optional Refresh**  
   - A toggle labeled **“Refresh”** forces the assistant to re‑fetch the latest data (contact facts, company profile, prior interactions).  

3. **Prompt Construction**  
   - The system compiles:  
     * Base script template (user‑defined).  
     * Knowledge base snippets (industry, recent news).  
     * User instructions (tone, length).  

4. **LLM Invocation**  
   - The prompt is sent to the LLM endpoint.  

5. **JSON Validation**  
   - The response is parsed and validated against a strict JSON schema (sections, bullet points, timestamps).  

6. **Return to UI**  
   - The structured script is rendered in the panel, ready for copy or direct use in the dialer.  

> 💡 Tip: Toggle **Refresh** only when you suspect the contact’s data has changed (e.g., after a recent email campaign).  

> ⚠️ Note: The LLM may occasionally return malformed JSON; the UI will flag the error and prompt the user to retry.  

```mermaid
flowchart TD
  A[Select Lead] --> B[Open Call Assistant]
  B --> C{Refresh?}
  C -- Yes --> D[Fetch Latest Data]
  C -- No --> D
  D --> E[Build Prompt]
  E --> F[Send to LLM]
  F --> G[Validate JSON]
  G --> H{Valid?}
  H -- Yes --> I[Render Script]
  H -- No --> J[Show Error & Retry]
  I --> K[Copy / Dial]
```

---

## 1️⃣9️⃣ Call Campaign Creation  
### From Editor to Live Campaign  

1. **Open Campaign Editor**  
   - Navigate to **Campaigns → New Campaign**.  

2. **Write Base Script**  
   - Type the core conversation flow.  
   - Save to persist the draft.  

3. **Preview for a Lead**  
   - Click **Preview** → choose a lead from the dropdown.  
   - The system renders the script with lead‑specific placeholders filled.  

4. **Adjust Options**  
   - Modify tone, length, or add custom variables based on the preview.  
   - Re‑save after each tweak.  

5. **Finalize & Launch**  
   - Once satisfied, click **Publish**.  
   - The campaign becomes available for assignment to leads.  

> 💡 Tip: Use the preview feature to spot missing placeholders before the campaign goes live.  

```mermaid
flowchart TD
  A[Open Campaign Editor] --> B[Write Base Script]
  B --> C[Save Draft]
  C --> D[Preview for Lead]
  D --> E{Adjust?}
  E -- Yes --> B
  E -- No --> F[Publish Campaign]
```

---

## 2️⃣0️⃣ Real‑Time Call Logging  
### How Calls Get Recorded and Counted  

1. **Select Contact**  
   - From the lead’s filtered list, click the desired contact.  

2. **Initiate Call**  
   - Press the **Dial** button in the Call Assistant.  

3. **System Logging**  
   - The backend records:  
     * Caller & callee IDs.  
     * Timestamp & duration.  
     * Call outcome (connected, missed, voicemail).  

4. **Update Call Counts**  
   - The lead’s call counter increments automatically.  

5. **Conversation Capture**  
   - If the call is recorded, the audio file is stored and linked to the call log entry.  

> ⚠️ Note: Calls made outside the app (e.g., via a phone) are not logged automatically.  

```mermaid
flowchart TD
  A[Select Contact] --> B[Press Dial]
  B --> C[Log Call Details]
  C --> D[Increment Call Counter]
  D --> E[Store Conversation]
  E --> F[Display in Call Log]
```

---

## 2️⃣1️⃣ Chat Engagement with AI Assistant  
### Seamless Messaging Inside the Lead Screen  

1. **Open Lead Chat**  
   - Click the **Chat** tab on a lead’s detail page.  

2. **Compose Message**  
   - Type a question or greeting in the input box.  

3. **AI Contextual Reply**  
   - The assistant pulls the campaign script context and generates a reply.  

4. **User Interaction**  
   - The user can copy the AI reply, paste it into the chat, or edit it before sending.  

5. **Conversation History**  
   - All messages are stored in the lead’s chat log for future reference.  

> 💡 Tip: Use the **Copy** button to quickly insert AI‑generated text into your email or CRM notes.  

```mermaid
flowchart TD
  A[Open Lead Chat] --> B[Type Message]
  B --> C[Send to AI]
  C --> D[Generate Reply]
  D --> E{User Action}
  E -- Copy --> F[Insert into Chat]
  E -- Edit --> G[Modify Text]
  F --> H[Send Message]
  G --> H
  H --> I[Store in History]
```

---

## 2️⃣2️⃣ Lead Search & List Generation  
### From Discovery to Export  

1. **Search Contacts**  
   - Use the global search bar or advanced filters (industry, country, status).  

2. **Select Records**  
   - Tick checkboxes next to desired leads.  

3. **Generate Call List**  
   - Click **Create Call List** → name the list → confirm.  

4. **Export List**  
   - Open the list → click **Export** → choose CSV or XLSX.  

5. **Create Campaign Reference**  
   - In the campaign editor, select the exported list as the target audience.  

6. **Define Email Sequence**  
   - Add emails, optionally use AI to auto‑generate content.  

7. **Schedule & Launch**  
   - Set start date/time → publish campaign.  

8. **Monitor Performance**  
   - Return to the **Campaigns** page → view metrics (open rate, reply rate, call conversions).  

> ⚠️ Note: Exporting large lists may trigger a background job; a notification will appear once the file is ready.  

```mermaid
flowchart TD
  A[Search Contacts] --> B[Select Records]
  B --> C[Generate Call List]
  C --> D[Export List]
  D --> E[Create Campaign]
  E --> F[Define Email Sequence]
  F --> G[Schedule & Launch]
  G --> H[Monitor Metrics]
```

---

## 2️⃣3️⃣ Company Import & Enrichment  
### From CSV to Fully‑Enriched Company Profile  

1. **Open Import Dialog**  
   - Navigate to **Companies → Import**.  

2. **Choose Source**  
   - Select **From URL** or **Upload CSV**.  

3. **Configure Options**  
   - Enter URL, source name, country.  
   - Toggle **Enrichment** (crawl, discover emails, verify, people sources).  

4. **Submit Import**  
   - Click **Import** → backend fetches data, parses rows, creates/merges companies.  

5. **Background Enrichment Job**  
   - If enrichment is enabled, a job is queued.  
   - A toast shows the job ID and a link to job details.  

6. **Job Completion**  
   - Once finished, the company list updates with new data (website, emails, verified status).  

> 💡 Tip: Enable enrichment only for high‑value prospects to reduce processing time.  

```mermaid
flowchart TD
  A[Open Import Dialog] --> B[Select Source]
  B --> C[Configure Options]
  C --> D[Submit Import]
  D --> E[Create/Merge Companies]
  E --> F{Enrichment?}
  F -- Yes --> G[Queue Job]
  G --> H[Show Job Toast]
  F -- No --> I[Finish]
  H --> J[Job Completion]
  J --> K[Update Company List]
```

---

## 2️⃣4️⃣ Bulk Verification Workflow  
### One‑Click Validation of Multiple Contacts  

1. **Select Contacts**  
   - Use checkboxes or apply a filter (e.g., status = “Pending”).  

2. **Open Bulk Action Dialog**  
   - Choose **Verify** from the action menu.  

3. **Set Limits & Options**  
   - Optional: set a maximum number of contacts to verify in this batch.  
   - Toggle **Use SMTP** for additional verification.  

4. **Confirm**  
   - Click **Start Verification**.  

5. **Execution Path**  
   - **≤30 contacts**: verification runs synchronously; a toast shows results instantly.  
   - **>30 contacts**: a background job is created; a toast displays the job ID and a link to the job status page.  

6. **Result Update**  
   - Once verification completes, contact rows refresh to show new status (valid, invalid, unknown).  

> ⚠️ Note: The system respects the daily verification quota; exceeding it will queue the job for the next available slot.  

```mermaid
flowchart TD
  A[Select Contacts] --> B[Open Bulk Action]
  B --> C[Choose Verify]
  C --> D[Set Limits & SMTP]
  D --> E[Confirm]
  E --> F{Count ≤30?}
  F -- Yes --> G[Run Sync]
  G --> H[Show Toast]
  F -- No --> I[Queue Job]
  I --> J[Show Job Toast]
  H & J --> K[Update Rows]
```

---

## 2️⃣5️⃣ Contact Creation & Immediate Verification  
### Adding a New Prospect in One Flow  

1. **Open Contact List**  
   - Click **Create Contact** button.  

2. **Fill Form**  
   - Enter name, email, phone, company, role.  

3. **Optional Verification**  
   - Check **Verify now** to trigger instant email validation.  

4. **Submit**  
   - Click **Save**.  

5. **Backend Processing**  
   - Validate email syntax → check blacklist → create record.  
   - If verification requested, run verification job.  

6. **Return to List**  
   - New contact appears, highlighted for easy identification.  

> 💡 Tip: Use the **Verify now** option for leads you plan to contact immediately; it saves a later bulk‑verify step.  

```mermaid
flowchart TD
  A[Open Contact List] --> B[Click Create]
  B --> C[Fill Form]
  C --> D{Verify Now?}
  D -- Yes --> E[Run Verification]
  D -- No --> E
  E --> F[Create Record]
  F --> G[Return to List]
  G --> H[Highlight New Row]
```

---

## 2️⃣6️⃣ Duplicate‑Export Prevention  
### Step‑by‑step Flow  

1. **Upload Export File**  
   - User selects a previous export (CSV/Excel) from the *Export History* panel.  
   - The app sends the file to `/api/exports/parse`.  

2. **Backend Parsing & Matching**  
   - The server extracts all email addresses from the file.  
   - It queries the contact store for matches.  

3. **Marking & Summary**  
   - Matched contacts are flagged with an `exported` tag.  
   - The API returns a JSON summary:  
     ```json
     {
       "totalRows": 1200,
       "matched": 350,
       "unmatched": 850,
       "message": "Export processed – 350 contacts already reached."
     }
     ```  

4. **Future Exports**  
   - Subsequent export requests automatically filter out any contact bearing the `exported` tag, preventing duplicate outreach.  

> 💡 Tip  
> Keep the `exported` tag in sync with your CRM’s “Do Not Contact” list to avoid accidental re‑engagement.

> ⚠️ Note  
> The parsing step is CPU‑intensive; large files may trigger a 5‑second timeout. Use the *Upload in Background* option for >10 k rows.

```mermaid
flowchart TD
    A[User uploads export] --> B[API parses file]
    B --> C[Extract emails]
    C --> D[Query contacts]
    D --> E[Tag matches]
    E --> F[Return summary]
    F --> G[Future exports skip tagged contacts]
```

---

## 2️⃣7️⃣ File Preview Retrieval  
### Step‑by‑step Flow  

1. **Request Preview**  
   - User clicks *Preview* on a stored export.  
   - The client calls `/api/files/preview?id={fileId}&sheet=1&limit=25&offset=0`.  

2. **Backend Validation**  
   - The server checks the file exists and is accessible.  
   - It opens the requested sheet (or defaults to the first).  

3. **Header & Row Extraction**  
   - Headers are read from the first row.  
   - Rows are paginated based on `limit`/`offset`.  

4. **JSON Response**  
   ```json
   {
     "fileId": "abc123",
     "sheetName": "Contacts",
     "headers": ["Email", "First Name", "Last Name"],
     "rows": [
       ["john@example.com", "John", "Doe"],
       ...
     ],
     "totalRows": 1200
   }
   ```  

5. **Client Rendering**  
   - The preview pane displays a table with navigation controls for pagination.  

> 💡 Tip  
> Use the *Export Summary* view to jump directly to the sheet containing the most recent contacts.

```mermaid
flowchart TD
    A[User requests preview] --> B[API validates file]
    B --> C[Read sheet & headers]
    C --> D[Paginate rows]
    D --> E[Return JSON]
    E --> F[Client renders table]
```

---

## 2️⃣8️⃣ File Listing & Filtering  
### Step‑by‑step Flow  

1. **List Request**  
   - Client calls `/api/files/list?category=export&format=csv&search=Acme&limit=20&offset=40`.  

2. **Server Query**  
   - Filters by `category`, `format`, and `search` term (case‑insensitive).  
   - Applies pagination (`limit`, `offset`).  

3. **Response Headers**  
   - `X-Total-Count` indicates the total number of matching files.  

4. **JSON Body**  
   ```json
   [
     {"id":"f1","name":"Acme_Export_2024-01.csv","size":102400,"created":"2024-01-15T10:00:00Z"},
     ...
   ]
   ```  

5. **Client UI**  
   - Displays list with page controls; shows total count from header.  

> ⚠️ Note  
> The API does **not** return file contents—only metadata—to keep bandwidth low.

```mermaid
flowchart TD
    A[Client requests file list] --> B[Server filters & paginates]
    B --> C[Set X-Total-Count]
    C --> D[Return JSON array]
    D --> E[Client renders list with pagination]
```

---

## 2️⃣9️⃣ File Deletion & Cleanup  
### Step‑by‑step Flow  

1. **Delete Request**  
   - User clicks *Delete* on a file.  
   - Client sends `DELETE /api/files/{fileId}`.  

2. **Physical Removal**  
   - Server deletes the file from disk (`/exports/{fileId}.csv`).  

3. **Export Marker Cleanup**  
   - All `exported` tags linked to that file are removed from contacts.  

4. **Response**  
   - `204 No Content` confirms success.  

5. **UI Update**  
   - The file disappears from the list; a toast confirms deletion.  

> 💡 Tip  
> Deleting a file also frees up storage space; monitor disk usage in the *System Health* panel.

```mermaid
flowchart TD
    A[User deletes file] --> B[DELETE request]
    B --> C[Remove file from disk]
    C --> D[Delete export markers]
    D --> E[Return 204]
    E --> F[UI updates list]
```

---

## 3️⃣0️⃣ Hub Connection Workflow  
### Step‑by‑step Flow  

1. **Navigate to Hub Settings**  
   - User opens the sidebar → *Hub Settings*.  

2. **Initiate Connection**  
   - Click *Connect*.  
   - Modal appears: fields for *Hub URL* and *Enrollment Code*.  

3. **Submit & Token Retrieval**  
   - Client posts to `/api/hub/connect`.  
   - Server authenticates, returns a JWT token.  

4. **Secure Storage**  
   - App encrypts and stores the token locally.  

5. **Device Enrollment**  
   - App calls `/hub/enroll` with the token.  
   - Server assigns a `deviceId` and `deviceName`.  

6. **Heartbeat**  
   - App starts polling `/hub/heartbeat` every 5 min, sending app version and usage stats.  

7. **Sharing Contacts**  
   - User selects contacts → `POST /api/hub/share` with IDs.  
   - Hub responds with success or error.  

8. **Disconnect**  
   - `POST /api/hub/disconnect` clears token and resets role.  

> ⚠️ Note  
> The heartbeat interval is configurable in *Hub Settings* to balance sync frequency and battery life.

```mermaid
flowchart TD
    A[Open Hub Settings] --> B[Click Connect]
    B --> C[Modal: URL & Code]
    C --> D[POST /api/hub/connect]
    D --> E[Receive JWT]
    E --> F[Encrypt & Store]
    F --> G[POST /hub/enroll]
    G --> H[Receive deviceId]
    H --> I[Start Heartbeat]
    I --> J[Share Contacts]
    J --> K[Disconnect]
```

---

## 3️⃣1️⃣ Inbound Lead Creation  
### Step‑by‑step Flow  

1. **Visitor Submits Form**  
   - Front‑end validates required fields and consent checkboxes.  

2. **Backend Processing**  
   - `POST /api/leads` creates/updates a *Contact* and a *Company* record.  

3. **Lead Confirmation**  
   - System sends a confirmation email to the visitor.  

4. **CRM Availability**  
   - The new lead appears in the *Leads* tab, ready for follow‑up.  

> 💡 Tip  
> Enable *Auto‑Tag* in the form settings to apply a default label (e.g., “Web Lead”) upon creation.

```mermaid
flowchart TD
    A[Visitor submits form] --> B[Validate & consent]
    B --> C[POST /api/leads]
    C --> D[Create/Update Contact & Company]
    D --> E[Send confirmation email]
    E --> F[Lead appears in CRM]
```

---

## 3️⃣2️⃣ Agent Key Reservation  
### Step‑by‑step Flow  

1. **Request Keys**  
   - Agent clicks *Reserve Keys* → `POST /api/hub/keys/reserve`.  

2. **Quota Check**  
   - Server verifies agent’s quota and ownership.  

3. **Grant Keys**  
   - If allowed, keys are returned and stored in the claim table.  

4. **Release Keys**  
   - Agent can later `DELETE /api/hub/keys/{keyId}` to release; the claim record is removed.  

> ⚠️ Note  
> Reserved keys are time‑bound; unused keys expire after 24 h.

```mermaid
flowchart TD
    A[Agent requests keys] --> B[POST /api/hub/keys/reserve]
    B --> C[Check quota]
    C --> D[Grant keys & store claim]
    D --> E[Agent releases keys]
    E --> F[Delete claim record]
```

---

## 3️⃣3️⃣ Email Account Management  
### Step‑by‑step Flow  

1. **Add Account**  
   - User opens *Accounts* → *Add Account*.  
   - Fills email, provider, credentials, optional signature.  

2. **Validation**  
   - Client checks email format, password presence, and duplicate email.  

3. **Connection Test**  
   - `POST /api/accounts/test` verifies SMTP/IMAP connectivity.  

4. **Save**  
   - On success, `POST /api/accounts` stores encrypted credentials.  

5. **Send Test Email**  
   - User selects account → *Send Test*.  
   - Enters recipient → `POST /api/accounts/{id}/test-email`.  
   - Server sends email via SMTP and returns status.  

> 💡 Tip  
> Use the *Signature* field to auto‑append a professional closing to all outgoing emails.

```mermaid
flowchart TD
    A[Open Accounts] --> B[Add Account form]
    B --> C[Validate fields]
    C --> D[Test SMTP/IMAP]
    D --> E[Save account]
    E --> F[Send Test Email]
    F --> G[Return success/failure]
```

---

## 3️⃣4️⃣ Odoo Integration Setup  
### Step‑by‑step Flow  

1. **Add Connection**  
   - User opens *Connections* → *Add*.  
   - Enters Odoo URL, API key, optional polling interval.  

2. **Test Connectivity**  
   - `POST /api/odoo/test` verifies API key and endpoint.  

3. **Save Connection**  
   - On success, connection is persisted.  

4. **Push Campaigns**  
   - User selects connection row → *Push Campaigns* icon.  
   - `POST /api/odoo/push` sends current lead data.  

5. **Sync Leads**  
   - *Sync Wizard* selects connection, filters, limits, mode.  
   - `POST /api/odoo/sync` starts background job.  
   - Job status is monitored via `/api/jobs/{id}`.  

> ⚠️ Note  
> The push operation respects Odoo’s rate limits; excessive pushes may trigger throttling.

```mermaid
flowchart TD
    A[Add Odoo connection] --> B[Test connectivity]
    B --> C[Save connection]
    C --> D[Push campaigns]
    D --> E[Sync leads via wizard]
    E --> F[Background job]
    F --> G[Monitor job status]
```

---

## 3️⃣5️⃣ AI Profile Editing  
### Step‑by‑step Flow  

1. **Navigate to AI Profile**  
   - User opens *AI Settings* → *Profile*.  

2. **Edit Fields**  
   - Updates name, tone, industry, etc.  

3. **Save**  
   - `POST /api/ai/profile` stores values.  

4. **Response**  
   - Returns updated profile and `generatedTextLength`.  

> 💡 Tip  
> Use the *Generate Sample* button to preview how the new profile affects email drafts.

```mermaid
flowchart TD
    A[Open AI Profile] --> B[Edit fields]
    B --> C[POST /api/ai/profile]
    C --> D[Return updated profile]
    D --> E[Show generated text length]
```

---

## 3️⃣6️⃣ Onboarding Wizard Flow  
### Step‑by‑step Flow  

1. **First Launch**  
   - App detects `onboardingCompleted` flag = false.  

2. **Wizard Steps**  
   - 1️⃣ Set sourcing mode.  
   - 2️⃣ Import contacts (CSV).  
   - 3️⃣ Normalize phone numbers.  
   - 4️⃣ Review DNC list.  

3. **Completion**  
   - Flag set to true.  

4. **Post‑Onboarding**  
   - User lands on *Dashboard* with sourcing mode active.  

> ⚠️ Note  
> Skipping any step may leave the app in an inconsistent state; the wizard enforces completion.

```mermaid
flowchart TD
    A[First launch] --> B[Show wizard]
    B --> C[Step 1: Sourcing mode]
    C --> D[Step 2: Import contacts]
    D --> E[Step 3: Normalize numbers]
    E --> F[Step 4: Review DNC]
    F --> G[Set onboardingCompleted=true]
    G --> H[Dashboard]
```

---

## 3️⃣7️⃣ DNC List Import  
### Step‑by‑step Flow  

1. **Open Import Modal**  
   - User selects *Import DNC* → modal opens.  

2. **Upload CSV**  
   - File picker accepts CSV; optional country selector.  

3. **Submit**  
   - `POST /api/dnc/import` validates size, parses CSV.  

4. **Store Entries**  
   - Each row becomes a DNC record with country tag.  

5. **Feedback**  
   - API returns count of imported entries and any errors.  

> 💡 Tip  
> Use the *Preview* tab to verify column mapping before final import.

```mermaid
flowchart TD
    A[Open DNC Import] --> B[Upload CSV]
    B --> C[Submit to /api/dnc/import]
    C --> D[Validate & parse]
    D --> E[Store entries]
    E --> F[Return summary]
```

---

## 3️⃣8️⃣ Password Change  
### How the UI Secures Your Credentials  
1. User opens **Settings → Account**.  
2. Enters *New Password* and *Confirm Password*.  
3. Clicks **“Enregistrer mon compte”**.  
4. Button disables, spinner appears while the request is pending.  
5. On success, a toast confirms the change; on error, an inline message shows the issue.  

> 💡 Tip  
> Use a strong, unique password and enable 2‑FA for extra protection.

---

## 3️⃣9️⃣ Recovery Key Generation  
### Safeguarding Access to Your Dossiers  
1. In **Settings → Security**, user clicks **“Générer une nouvelle clé”**.  
2. The current password is requested for confirmation.  
3. Backend returns a one‑time recovery key.  
4. UI displays the key in a copy‑ready component.  
5. User confirms they have stored it; the key disappears from view.  

> ⚠️ Note  
> The recovery key can only be displayed once. If lost, the user must reset their account.

---

## 4️⃣0️⃣ Agent Invitation Workflow  
### Bringing New Team Members Onboard  
1. User navigates to **Agents → Invite**.  
2. Enters *Agent Name* (required).  
3. If the network hub is configured, *Hub URL* auto‑fills; otherwise a hint appears: *“Configure the network hub first.”*  
4. Clicks **“Générer le code d’invitation”**.  
5. One‑time invitation code appears; user copies it.  
6. Sends the code via a private channel (e.g., Slack, email).  

> 💡 Tip  
> Keep invitation codes confidential; they grant full agent access until revoked.

---

## 4️⃣1️⃣ Revoking an Agent Key  
### Removing Access When Needed  
1. In **Agents → List**, locate the agent.  
2. Click **“Révoquer”** next to the agent entry.  
3. Native confirmation dialog appears.  
4. On confirmation, the agent’s key is revoked.  
5. The list refreshes, showing the agent as *Revoked*.  

> ⚠️ Note  
> Revocation is immediate; the agent loses all API and UI access.

---

## 4️⃣2️⃣ Contact Activity Tagging  
### Tracking Engagement Across Channels  
1. Component in the lead screen calls **`/api/activity/contacts`** with a comma‑separated list of contact IDs.  
2. Backend returns activity tags (e.g., *Email Opened*, *Call Made*, *Meeting Scheduled*).  
3. UI updates tags in real time whenever the ID list changes.  

> 💡 Tip  
> Use tags to filter leads in the **Search** screen for targeted outreach.

---

## 4️⃣3️⃣ ApiKeyGate – License Validation  
### Unlocking the Desktop App  
1. On first launch, **ApiKeyGate** prompts for a license key.  
2. User enters key; backend validates.  
3. On success, the main application loads.  
4. If invalid, an error toast appears and the gate remains.  

> ⚠️ Note  
> The gate prevents unauthorized use; keep the key secure.

---

## 4️⃣4️⃣ AI‑Assisted Email Composition  
### Writing Persuasive Outreach in Seconds  
1. In the email editor, user clicks **AI Assist** (panel opens).  
2. Types a prompt or selects a quick pill.  
3. Presses **Ctrl+Enter** or clicks **“Écrire”**.  
4. Request sent to the AI endpoint.  
5. AI returns updated email body and subject; UI inserts them automatically.  
6. User can click **“Corriger mon texte”** to auto‑correct spelling while preserving meaning.  
7. Variables (e.g., `{{first_name}}`) can be inserted via the **VarBar** at the cursor position.  

> 💡 Tip  
> Use the AI to generate subject lines that increase open rates; test variations in A/B campaigns.

---

## Mermaid Flowchart – Agent Invitation Process  
```mermaid
flowchart TD
    A[Open Invite Agent Screen] --> B[Enter Agent Name]
    B --> C{Hub URL Configured?}
    C -- Yes --> D[Auto‑fill Hub URL]
    C -- No --> E[Show Hint: Configure Hub]
    D --> F[Click Generate Code]
    E --> F
    F --> G[Display One‑Time Code]
    G --> H[Copy Code]
    H --> I[Send via Private Channel]
```

---

## Mermaid Flowchart – AI Email Assist  
```mermaid
flowchart TD
    A[Open Email Editor] --> B[Click AI Assist]
    B --> C[Enter Prompt / Select Pill]
    C --> D[Send Request (Ctrl+Enter / Écrire)]
    D --> E[Show Spinner]
    E --> F{AI Processing}
    F --> G[Receive Updated Text & Subject]
    G --> H[Insert into Editor]
    H --> I[Optional: Corriger mon texte]
    I --> J[Auto‑Correct & Preserve Meaning]
    J --> K[Insert Variables via VarBar]
```

---

## 4️⃣5️⃣ Account Creation Workflow  
### One‑Step Onboarding from First Launch  

| Step | What the user does | What the system does |
|------|-------------------|----------------------|
| 1️⃣ | Opens **Prospector** for the first time → sees the **Setup** screen. | Renders the registration form with fields: *Display name*, *Username*, *Password*, *Confirm password*. |
| 2️⃣ | Fills in all fields and clicks **Submit**. | Validates input (non‑empty, matching passwords). |
| 3️⃣ | System creates the account, generates a **Recovery Key**, and shows it on screen. | Stores the new user record locally (encrypted) and returns the recovery key. |
| 4️⃣ | User checks the **“I have saved the recovery key”** confirmation box. | Enables the **Continue** button. |
| 5️⃣ | Clicks **Continue** → onboarding finishes and the main dashboard appears. | Triggers the `onSuccess` flow that loads licence information and hub status. |

```mermaid
flowchart TD
    A[Open App → Setup Screen] --> B[Enter Display Name, Username, Password, Confirm]
    B --> C[Click Submit]
    C --> D[Validate & Create Account]
    D --> E[Generate Recovery Key]
    E --> F[Show Recovery Key & Confirmation Box]
    F --> G[User Checks Box]
    G --> H[Click Continue]
    H --> I[Enter Main Application]
```

> 💡 **Tip** – Save the recovery key in a password manager; it’s the only way to regain access if you forget your password.

---

## 4️⃣6️⃣ Login Workflow  
### Secure Entry into the Desktop App  

| Step | Action | System Reaction |
|------|--------|-----------------|
| 1️⃣ | Launches **Prospector** → sees the **Login** screen. | Renders username & password fields plus a primary **Log In** button. |
| 2️⃣ | Enters *username* and *password* and clicks the primary button. | Sends credentials to the local authentication service. |
| 3️⃣ | Authentication succeeds. | Invokes the `onSuccess` callback → loads licence, hub status, and opens the main UI. |
| 4️⃣ | (If it fails) an error toast appears. | No navigation occurs; user can retry or use “Mot de passe oublié ?”. |

```mermaid
flowchart TD
    A[Open App → Login Screen] --> B[Enter Username & Password]
    B --> C[Click Log In]
    C --> D{Credentials Valid?}
    D -- Yes --> E[Invoke onSuccess → Main UI]
    D -- No --> F[Show Error & Stay on Login]
```

> ⚠️ **Note** – The app never stores the plain password; it is hashed before any persistence.

---

## 4️⃣7️⃣ Password Reset Workflow  
### Recover Access with a Recovery Key  

1. From the **Login** screen, click **“Mot de passe oublié ?”**.  
2. The view switches to **Forgot Password**.  
3. Enter **Username**, **Recovery Key**, **New password**, and **Confirm new password**.  
4. Click **Submit**.  
5. The system validates the recovery key, updates the password, and shows a **Recovery Key Saved** screen.  
6. Confirm the save and click **Continue** → back to the login screen.

```mermaid
flowchart TD
    A[Login Screen] -->|Click Forgot| B[Forgot Password View]
    B --> C[Enter Username, Recovery Key, New PW, Confirm]
    C --> D[Submit]
    D --> E[Validate Recovery Key & Update PW]
    E --> F[Show Recovery Key Saved Screen]
    F --> G[User Confirms & Click Continue]
    G --> H[Return to Login Screen]
```

> 💡 **Tip** – The recovery key is a one‑time token; keep it safe after the first reset.

---

## 4️⃣8️⃣ Call Script Generation & Live Assistance  
### From Bulk Upload to Real‑Time AI Coaching  

**Step‑by‑step flow**

1. **Upload leads** → system verifies each email.  
2. In **Call Script Settings**, create a **base script** (choose *goal*, *tone*, *caller name*).  
3. System **auto‑generates** a personalized script for every verified lead.  
4. During a call, open the **Call Copilot** screen and select the current script step.  
5. The AI assistant fetches contextual suggestions, displays them, and lets the user send a message.  
6. Each exchange is appended to the **chat history**; objections and missing info are highlighted.  
7. After the call, the full conversation is **logged** and can be **exported**.

```mermaid
flowchart TD
    A[Upload Leads] --> B[Email Verification]
    B --> C[Create Base Script (Goal, Tone, Caller)]
    C --> D[Auto‑Generate Personalized Scripts]
    D --> E[Open Call Copilot During Call]
    E --> F[Select Script Step]
    F --> G[AI Suggests Response]
    G --> H[User Sends Message → Chat History Updated]
    H --> I[Log Conversation & Export]
```

> ⚠️ **Note** – The assistant only suggests; the user must approve each message before sending.

---

## 4️⃣9️⃣ Dashboard Activity Refresh  
### Real‑Time Overview of Email & Call Metrics  

1. User opens the **Dashboard**.  
2. Selects a **time range** (7 / 30 / 90 days).  
3. UI triggers an **API call** to fetch activity data for the chosen window.  
4. Every **30 seconds**, the client **polls** the same endpoint to keep the chart current.  
5. The **daily activity chart** re‑renders with updated stacked columns (email = brand colour, call = ok colour).

```mermaid
flowchart TD
    A[Open Dashboard] --> B[Select Time Range]
    B --> C[Fetch Activity Data]
    C --> D[Render Daily Activity Chart]
    D --> E[Start 30‑sec Polling Loop]
    E -->|Each Poll| C
```

> 💡 **Tip** – Use the time‑range selector to spot trends before a campaign launch.

---

## 5️⃣0️⃣ To‑Do Now Navigation  
### Jumping Directly to Pending Actions  

- From the **“To‑do now”** panel, the user clicks a reminder link (e.g., *Late callback*).  
- The app **navigates** to the appropriate section (Calls, Inbox, Campaigns, Meetings, or Mailboxes) using the internal router.  

```mermaid
flowchart TD
    A[To‑Do Now Panel] --> B[User Clicks Reminder]
    B --> C[Router Determines Destination]
    C --> D[Navigate to Calls / Inbox / Campaigns / Meetings / Mailboxes]
```

> ⚠️ **Note** – The navigation preserves any unsaved edits on the current page.

---

## 5️⃣1️⃣ Script Editing & Preview  
### Test Your Call Script Before Saving  

1. User opens a script in **Edit** mode.  
2. Types the script content.  
3. Clicks **“Tester l'aperçu”**.  
4. If the form is **non‑empty** and **not busy**, a **preview** is generated and displayed.  
5. User clicks the top‑page **“Enregistrer”** button to persist changes.  

```mermaid
flowchart TD
    A[Open Script Editor] --> B[Enter Script Text]
    B --> C[Click “Tester l'aperçu”]
    C --> D{Form Non‑Empty & Not Busy?}
    D -- Yes --> E[Generate & Show Preview]
    D -- No --> F[Disable Preview Button]
    E --> G[User Clicks “Enregistrer”]
    G --> H[Save Script to Database]
```

> 💡 **Tip** – Use the preview to verify tone and placeholders before committing.

---

## 5️⃣2️⃣ Campaign Detail Navigation  
### From Overview Card to Full Management  

- Clicking a **campaign card** routes to `/campaigns/{id}` (or `/calls/{id}` for call‑centric campaigns).  
- The detail page shows **lead list**, **statistics**, and **settings** for editing.  

```mermaid
flowchart TD
    A[Campaign Card] --> B[User Clicks Card]
    B --> C[Router → /campaigns/{id}]
    C --> D[Render Campaign Detail Page]
    D --> E[Manage Leads, View Stats, Edit Settings]
```

> ⚠️ **Note** – URL pattern determines whether the view is a marketing or call campaign.

---

## 5️⃣3️⃣ Daily Activity Chart Rendering  
### Visualizing Email & Call Volume  

- The chart receives an **array of day objects**.  
- For each day, two **stacked columns** are drawn:  
  - **Email bar** – brand colour.  
  - **Call bar** – ok colour.  
- Column heights are **proportional** to the **maximum value** across the whole dataset, ensuring consistent scaling.

```mermaid
flowchart TD
    A[Receive Day Array] --> B[Find Max Value]
    B --> C[Calculate Proportional Heights]
    C --> D[Render Stacked Columns (Email, Call) per Day]
```

> 💡 **Tip** – Hover over a column to see exact counts for that day.

---

## 5️⃣4️⃣ Custom Context Menu Interaction  
### Replacing the Native Right‑Click  

1. User **right‑clicks** anywhere (without holding **Shift**).  
2. The **ContextMenu** intercepts the native event.  
3. It calls a **builder function** to assemble a custom list of items.  
4. The menu appears at the **cursor location**.  
5. It **closes automatically** on:  
   - **Escape** key press  
   - Click outside the menu  
   - Scroll, window blur, or resize  

```mermaid
flowchart TD
    A[User Right‑Click] --> B[Intercept Native Event]
    B --> C[Call Builder → Build Item List]
    C --> D[Show Menu at Cursor]
    D --> E{Close Triggers}
    E -->|Escape| F[Hide Menu]
    E -->|Outside Click| F
    E -->|Scroll/Blur/Resize| F
```

> ⚠️ **Note** – Holding **Shift** bypasses the custom menu and shows the OS default.

---

## 5️⃣5️⃣ CryptoOrbit Visualization  
### Animated SVG Orbit of Supported Crypto Assets  

- The **CryptoOrbit** component receives a `size` prop (default **140 px**).  
- It calculates **coin**, **track**, and **core** diameters as percentages of `size`.  
- An **animated SVG** draws an orbit and places crypto‑logo icons around the circle, rotating smoothly.  

```mermaid
flowchart TD
    A[Receive size prop] --> B[Calc Coin/Track/Core %]
    B --> C[Render SVG Orbit]
    C --> D[Place Crypto Icons Around Circle]
    D --> E[Apply Rotation Animation]
```

> 💡 **Tip** – Resize the window; the orbit scales automatically thanks to the percentage‑based calculations.

---

## 5️⃣6️⃣ Lead Filter Chip Interaction  
### Quick Filtering with Expandable Chips  

1. User clicks a **filter chip**.  
2. The chip **expands** into a panel.  
3. Inside the panel, the user can:  
   - **Type** to search options  
   - **Select** an option  
   - **Clear** the filter  
4. After a selection, the panel **collapses** automatically and the lead table updates.  

```mermaid
flowchart TD
    A[Click Filter Chip] --> B[Expand to Panel]
    B --> C[User Types / Selects / Clears]
    C --> D[Apply Filter to Leads Table]
    D --> E[Collapse Panel]
```

> ⚠️ **Note** – Only one chip can be expanded at a time; opening another collapses the previous one.

---

## 5️⃣7️⃣ Dropdown Auto‑Close Behavior  
### Keeping the UI Tidy  

- When a **dropdown** opens, global **mouse‑down** and **key‑down** listeners are registered.  
- The dropdown **closes** when:  
  - The user clicks **outside** the dropdown.  
  - The **Escape** key is pressed.  

```mermaid
flowchart TD
    A[Open Dropdown] --> B[Register Global Listeners]
    B --> C{User Action}
    C -->|Click Outside| D[Close Dropdown]
    C -->|Press Escape| D
```

> 💡 **Tip** – This pattern prevents stray open menus that could obscure other UI elements.

---

## 5️⃣8️⃣ Crypto‑Logo Row Rendering  
### Accessible Horizontal List of Currency Icons  

- The row renders a **horizontal list** of `<span>` elements.  
- Each span wraps an **icon** and includes an **ARIA label** that enumerates the displayed currency (e.g., “Bitcoin”, “Ethereum”).  

```mermaid
flowchart TD
    A[Render Crypto‑Logo Row] --> B[Loop Over Currencies]
    B --> C[Create <span> with Icon & ARIA label]
    C --> D[Append to Horizontal Container]
```

> ⚠️ **Note** – The accessible labels improve screen‑reader navigation for visually impaired users.

---

## 5️⃣9️⃣ License & Hub Status Polling  
### Keeping the Desktop App In Sync with the Backend  

1. On **component mount**, the app fetches:  
   - **Licence information**  
   - **Private‑network status**  
   - **Hub status**  
2. It then **polls** these endpoints **every 10 seconds** to refresh the UI.  

```mermaid
flowchart TD
    A[Component Mount] --> B[Fetch Licence, Private‑Network, Hub Status]
    B --> C[Render Status Indicators]
    C --> D[Start 10‑sec Polling Loop]
    D -->|Each Poll| B
```

> 💡 **Tip** – If any poll returns an error, the UI shows a subtle warning badge, prompting the user to check their internet connection.

## 6️⃣0️⃣ Hub Connection Visibility Logic  
### Showing or Hiding Hub Controls Based on Licence Type  

When the application starts, it checks the current licence type.  
- **If the licence is not “agent”**  
  - The entire hub‑connection UI is omitted from the sidebar.  
  - This prevents unauthorized users from accessing hub controls.  
- **If the licence is “agent”**  
  - The hub‑connection panel is rendered and ready for interaction.  

> ⚠️ **Note**  
> The UI removal is a client‑side guard; the server still enforces licence checks on every hub request.

---

## 6️⃣1️⃣ Automatic Private Network Connection  
### Enabling “Connecter automatiquement” When the Network Is Ready  

| Step | Action | Result |
|------|--------|--------|
| 1 | Private network becomes connected | The “Connecter automatiquement” button is enabled. |
| 2 | User clicks the button | A request is sent to associate the workstation with the hub. |
| 3 | Server confirms association | A success toast appears, and the hub status updates to *connected*. |

> 💡 Tip  
> Use the toast to inform the user that the workstation is now part of the hub network.

---

## 6️⃣2️⃣ Manual Hub Connection Flow  
### Connecting via Address & Enrollment Code  

```mermaid
flowchart TD
  A[Expand Details Section] --> B[Enter Hub Address]
  B --> C[Enter Enrollment Code]
  C --> D[Click "Connecter"]
  D --> E{Validate Inputs}
  E -->|Valid| F[Send Connection Request]
  F --> G[Clear Code Field]
  G --> H[Refresh Hub Status]
  E -->|Invalid| I[Show Validation Error]
```

- The system validates the address and code before sending the request.  
- After a successful connection, the code field is cleared for security.  
- The hub status panel refreshes to reflect the new state.

---

## 6️⃣3️⃣ Hub Interaction Controls  
### Sharing, Synchronizing, and Disconnecting  

| Control | Description | Feedback |
|---------|-------------|----------|
| **Automatic Sharing Toggle** | Enables or disables automatic data sharing with the hub. | Spinner while processing, toast on completion. |
| **Synchronize Local Pool** | Manually pushes the local contact pool to the hub. | Spinner while processing, toast on completion. |
| **Share Valid Contacts** | Sends only verified contacts to the hub. | Spinner while processing, toast on completion. |
| **Se déconnecter (Disconnect)** | Disconnects the workstation from the hub. | Confirmation prompt → disconnect request → UI reloads to disconnected state. |

> 💡 Tip  
> Keep the spinner visible until the server responds to avoid user confusion.

---

## 6️⃣4️⃣ Prospecting Job Creation via Command Palette  
### From Shortcut to Live JobCard  

1. **Shortcut** – Press `Ctrl+N` to open the command palette.  
2. **Command** – Select “Create New Prospecting Job”.  
3. **JobCard** – A new card appears in the main view.  
4. **Auto‑Start** – The job begins immediately.  
5. **Progress** – The progress bar updates in real time as the job processes.

> ⚠️ **Note**  
> The job card is the single source of truth for job status; all UI updates flow through it.

---

## 6️⃣5️⃣ Handling Stalled Jobs  
### Resuming a Blocked Prospecting Job  

| Step | Action | Result |
|------|--------|--------|
| 1 | Job becomes stalled | Badge changes to a warning tone “Bloquée ?”. |
| 2 | User clicks the resume action on the JobCard | A POST request is sent to the server. |
| 3 | Server acknowledges | A toast confirms the resume action. |
| 4 | Job resumes | Progress bar continues to update. |

> 💡 Tip  
> Use a distinct warning color for the badge to draw immediate attention.

---

## 6️⃣6️⃣ Dynamic UI Language Switching  
### Changing Locale on the Fly  

1. Click the globe button in the top‑bar.  
2. Select a language from the dropdown.  
3. The application updates the locale immediately.  
4. The choice is persisted (e.g., in localStorage) so the next launch starts in the selected language.

> ⚠️ **Note**  
> Only UI text changes; data values (dates, numbers) are formatted according to the new locale.

---

## 6️⃣7️⃣ Sidebar Visibility Toggle  
### Keyboard Shortcut and Persistence  

- **Shortcut** – Press `Ctrl+B` to toggle the sidebar.  
- **Storage** – The new width and open/closed state are saved under a constant key in localStorage.  
- **Restoration** – On next launch, the layout restores the same configuration.

> 💡 Tip  
> Provide a visual cue (e.g., a subtle animation) when the sidebar opens or closes.

---

## 6️⃣8️⃣ Global Zoom Control  
### Adjusting UI Scale with Keyboard Shortcuts  

| Shortcut | Effect |
|----------|--------|
| `Ctrl+ +` | Increase zoom factor via `useZoom` hook. |
| `Ctrl+ -` | Decrease zoom factor. |
| `Ctrl+0` | Reset to default zoom. |

The entire UI scales accordingly, ensuring readability on high‑resolution displays.

---

## 6️⃣9️⃣ Role‑Based Navigation Construction  
### Building the Sidebar on App Start  

1. **Fetch Role** – `Layout` calls `/api/role` on mount.  
2. **Store Role** – The response is stored in context.  
3. **Build Groups** – Navigation groups are assembled based on the role.  
4. **Render Sidebar** – Only the permitted items appear.

> ⚠️ **Note**  
> The role is refreshed whenever the route changes, ensuring the UI stays in sync with any role changes.

---

## 7️⃣0️⃣ Route Change Side Effects  
### Title, Scroll, and Periodic Reload  

- **Document Title** – Updated to match the current route.  
- **Scroll** – Main area scrolls to the top on navigation.  
- **Periodic Reload** – A setup reload is triggered at most once per minute to keep data fresh.

---

## 7️⃣1️⃣ Licence Purchase Workflow  
### From Order Creation to Activation Key  

```mermaid
flowchart TD
  A[Component Mounts] --> B[POST /api/licence/purchase/start]
  B --> C[Display Order Info]
  C --> D[Poll /api/licence/purchase/status every 8s]
  D --> E{Status}
  E -->|paid| F[Show Licence Key]
  E -->|expired| G[Show Expired State]
  E -->|pending| H[Show QR Code & Payment Details]
```

- The polling stops once the status is `paid` or `expired`.  
- The licence key can be copied from the screen.

---

## 7️⃣2️⃣ Quick Search Focus  
### Ctrl+F Behavior  

- **Focus Search** – `focusSearch()` locates the first focusable input in the main area.  
- **Fallback** – If none is found, the command palette opens automatically.

---

## 7️⃣3️⃣ Sidebar State Persistence  
### LocalStorage Key Management  

- The sidebar open/closed state and width are stored under a constant key.  
- Toggling the sidebar updates this key, ensuring consistency across sessions.

---

## 7️⃣4️⃣ Blockchain‑Based Licence Activation  
### MetaMask Payment Flow  

1. **Purchase** – User initiates licence purchase.  
2. **Payment URL** – Server returns a URL for the payment page.  
3. **QR Code** – Displayed on the licence screen.  
4. **MetaMask** – User scans QR, sends exact ETH amount.  
5. **Confirmation** – Wait for blockchain confirmation.  
6. **Server Validation** – Server confirms payment and returns activation key.  
7. **Display** – Activation key shown on the licence screen; user can copy it.

> ⚠️ **Note**  
> If the payment is not detected, the screen shows an expired state with a button to generate a new order.  
> If the payment is pending, the QR code and payment details remain visible until confirmation.


---

# Prospector — Technologies & Architecture  

Prospector is a **desktop‑first B2B lead‑prospecting suite** that runs on Windows, macOS and Linux.  
It blends a modern web stack (React + Tailwind CSS) with the native‑feel of **Tauri**, and talks to a robust server‑side API built on FastAPI and Node.js.  
Below you’ll find a concise technology matrix, a high‑level architecture diagram, and the key deployment, integration and security considerations that keep the product fast, reliable and safe.

---

## 1. Full Technology Stack  

| Layer | Technology | Role |
|-------|------------|------|
| **DevOps** | Docker, Docker Compose, Nginx | Containerisation, orchestration, and reverse‑proxy for the API backend |
| **Backend** | FastAPI, Node.js, Pydantic, SQLAlchemy, Serde, Uvicorn | Core REST services, data validation, ORM, async server runtime |
| **Languages** | Python, Rust, JavaScript, TypeScript | Primary implementation languages (backend & frontend) |
| **Data** | PostgreSQL, Pandas | Relational storage + data‑frame analytics for lead enrichment |
| **Desktop & Mobile** | Tauri | Cross‑platform packaging (Windows/macOS/Linux) that bridges the web UI with native OS APIs |
| **Frontend** | React, React Router, Vite, Tailwind CSS, Lucide icons | Component‑based UI, client‑side routing, fast bundling, utility‑first styling, SVG icon set |
| **Library** | Excel import/export, PDF generation | Export of prospect lists and campaign reports |
| **Other libs** | @vitejs/plugin-react, anyio, cryptography, dnspython, email-validator, httpx, lxml, odfpy, phonenumbers, psutil, pydantic-settings, python-multipart, qrcode.react, react‑dom, serde_json, tauri‑build, tauri‑plugin‑autostart, tauri‑plugin‑dialog, tauri‑plugin‑opener, tauri‑plugin‑single‑instance, tauri‑plugin‑updater, tauri‑plugin‑window‑state, tzdata | Supporting utilities for async I/O, security, DNS checks, validation, file handling, QR codes, OS‑level plugins, and timezone data |

> 💡 **Tip** – The separation of *language* and *framework* layers lets the team pick the best tool for each job (e.g., Rust for performance‑critical plugins, Python for data science, TypeScript for type‑safe UI code).

---

## 2. Architecture Overview  

```mermaid
flowchart TB
    %% Core layers
    subgraph DesktopApp["Desktop Application (Tauri)"]
        UI[React UI<br/>Tailwind CSS]
        APIClient["api object<br/>(GET/POST)"]
    end

    subgraph Backend["Server‑Side API"]
        FastAPI["FastAPI (Uvicorn)"]
        NodeJS["Node.js"]
        Validation["Pydantic / email‑validator"]
        ORM["SQLAlchemy"]
    end

    subgraph Data["Data Layer"]
        PG[PostgreSQL]
        Pandas["Pandas (analytics)"]
    end

    subgraph DevOps["DevOps"]
        Docker["Docker"]
        Compose["Docker Compose"]
        Nginx["Nginx (reverse‑proxy)"]
    end

    %% Connections
    UI -->|HTTP/HTTPS| APIClient
    APIClient -->|REST calls| FastAPI
    FastAPI -->|calls| NodeJS
    FastAPI -->|validation| Validation
    FastAPI -->|ORM| ORM
    ORM -->|SQL| PG
    NodeJS -->|analytics| Pandas
    Docker -->|hosts| FastAPI
    Docker -->|hosts| NodeJS
    Docker -->|hosts| PG
    Nginx -->|routes| Docker
    Compose -->|orchestrates| Docker
```

### How the pieces fit together  

1. **User interaction** happens inside the Tauri‑wrapped React UI.  
2. UI actions are funneled through a generic **`api` object** that issues HTTPS requests to the backend.  
3. The **FastAPI** service (running under **Uvicorn**) receives the request, validates payloads with **Pydantic** and **email‑validator**, and forwards any heavy‑lifting tasks to the **Node.js** microservice when needed.  
4. **SQLAlchemy** maps Python objects to **PostgreSQL**, while **Pandas** performs on‑the‑fly analytics (e.g., deduplication of prospect lists).  
5. All backend containers are orchestrated by **Docker Compose**; **Nginx** sits in front as a TLS‑terminating reverse proxy, enforcing secure HTTP.  

> ⚠️ **Note** – The architecture deliberately isolates the UI from direct DB access; every data operation must travel through the validated API layer, which simplifies security audits and future scaling.

---

## 3. Platforms & Packaging  

| Platform | Packaging | Notes |
|----------|-----------|-------|
| **Windows** | Tauri installer (EXE) | Uses native Windows APIs for auto‑start and window‑state persistence |
| **macOS** | Tauri bundle (DMG) | Leverages macOS sandboxing; `tauri-plugin-updater` handles in‑app updates |
| **Linux** | Tauri bundle (AppImage / .deb) | Supports single‑instance enforcement via `tauri-plugin-single-instance` |

The same source code compiles to all three targets, guaranteeing feature parity across OSes.

---

## 4. Integrations  

| Integration | Library | Purpose |
|-------------|---------|---------|
| **Email verification** | `dnspython`, `email-validator` | DNS MX lookups and syntactic validation before sending cold emails |
| **QR code generation** | `qrcode.react` | Quick sharing of campaign URLs or contact cards |
| **File import/export** | Excel import/export, PDF generation, `odfpy` | Allows users to bring in prospect lists and export campaign results |
| **Phone number handling** | `phonenumbers` | Normalises international numbers for dialer campaigns |
| **System monitoring** | `psutil` | Provides runtime metrics (CPU, memory) for the desktop client |
| **Cryptography** | `cryptography` | Secures locally stored tokens and API keys |

> 💡 **Tip** – All third‑party libraries are bundled at compile‑time, so the final desktop binary contains no runtime dependency on external package managers.

---

## 5. Deployment Workflow  

1. **Build the UI**  
   ```bash
   npm run build   # Vite + React + Tailwind → static assets
   ```
2. **Package the desktop app**  
   ```bash
   cargo tauri build   # Compiles Rust side, bundles assets, produces OS installers
   ```
3. **Containerise the backend**  
   ```bash
   docker compose up --build -d   # Spins up FastAPI, Node.js, PostgreSQL, Nginx
   ```
4. **Push updates**  
   - Backend: push new Docker images to the registry; Nginx picks up the latest containers automatically.  
   - Desktop: `tauri-plugin-updater` checks the server for a new binary and prompts the user to install.

> ⚠️ **Note** – Because the desktop client stores its configuration in **localStorage** and respects the `prefers-color-scheme` media query, an update that changes the UI theme will automatically adopt the user’s system preference without extra migration steps.

---

## 6. Security Highlights  

| Concern | Mitigation |
|---------|------------|
| **Transport security** | Nginx terminates TLS; all API calls are HTTPS‑only. |
| **Input validation** | `Pydantic` schemas + `email-validator` enforce strict data contracts. |
| **Credential storage** | Sensitive tokens are encrypted with the `cryptography` library before being written to the local file system. |
| **Plugin sandboxing** | Tauri’s security model isolates the Rust core from the web view; only explicitly allowed APIs (e.g., `tauri-plugin-dialog`, `tauri-plugin-window-state`) are exposed. |
| **Single‑instance enforcement** | `tauri-plugin-single-instance` prevents accidental multiple launches that could lead to race conditions on local files. |

> 💡 **Tip** – The combination of **Docker** (for backend isolation) and **Tauri’s native sandbox** (for the client) creates a defense‑in‑depth posture without sacrificing performance.

---

## 7. Localization & Theming  

- UI strings live in **JSON resource files**, enabling dynamic translation of placeholders, tooltips and status messages.  
- The app supports **RTL adjustments** for Arabic and Chinese fonts, ensuring correct layout mirroring.  
- Theme persistence uses **`localStorage`** and the **`prefers-color-scheme`** media query, automatically syncing with the OS dark‑mode setting.  

---

## 8. Example Use‑Case Flow (Mermaid)  

```mermaid
flowchart LR
    A[User opens Prospector] --> B[React UI loads]
    B --> C{Check for updates}
    C -->|Yes| D[tauri-plugin-updater downloads new binary]
    C -->|No| E[Proceed to dashboard]
    D --> E
    E --> F[User imports Excel prospect list]
    F --> G[Excel import library parses file]
    G --> H[API client POST /api/lead/import]
    H --> I[FastAPI validates & stores in PostgreSQL]
    I --> J[User launches cold‑email campaign]
    J --> K[Node.js service queues emails]
    K --> L[External SMTP provider sends messages]
    L --> M[Campaign results displayed via React components]
```

*The diagram illustrates a typical end‑to‑end session: from startup, through data import, to campaign execution and result visualization.*

---

### Bottom line  

Prospector’s architecture marries **native‑grade performance** (via Tauri and Rust plugins) with a **flexible, modern web stack** (React + Tailwind).  
Containerised backend services, rigorous validation, and a clear separation of concerns make the product **scalable, secure, and easy to maintain**—exactly the foundation a B2B lead‑prospecting tool needs to thrive on Windows, macOS and Linux.

## 9. Performance Optimizations  
| Technique | How it’s applied | Why it matters |
|-----------|------------------|----------------|
| **Code‑splitting** | React lazy‑load for heavy modules (e.g., charts, export dialogs). | Reduces initial bundle size, speeds up first paint. |
| **Memoization** | `React.memo` and `useMemo` for pure components like `StatCard` and `Pagination`. | Prevents unnecessary re‑renders when props haven’t changed. |
| **Debounced API calls** | `useDebounce` hook on search inputs limits requests to `/api/companies` and `/api/contacts`. | Cuts down on server load and improves UX by avoiding flicker. |
| **Pagination** | API endpoints accept `limit` and `offset`; UI shows page controls. | Keeps data payload small and keeps the UI responsive. |
| **Lazy image loading** | `<img loading="lazy">` for avatar thumbnails. | Saves bandwidth and speeds up scrolling. |
> 💡 Tip  
> Combine `useAsync` with `React.Suspense` for data‑heavy components to show a graceful fallback while data loads.

---

## 10. Accessibility (a11y)  
| Feature | Implementation | Impact |
|---------|----------------|--------|
| **Keyboard navigation** | All interactive elements are focusable; `tabIndex` is set where needed. | Users can navigate the entire app without a mouse. |
| **ARIA roles** | Modals use `role="dialog"` and `aria-modal="true"`. Buttons have `aria-label` where icons are ambiguous. | Screen readers can correctly interpret UI components. |
| **Reduced motion** | `prefers-reduced-motion` media query disables CSS keyframe animations. | Respects users with vestibular sensitivities. |
| **Color contrast** | Tailwind’s `text-gray-900` on `bg-white` and `text-white` on `bg-primary` meet WCAG AA. | Ensures readability for users with low vision. |
> ⚠️ Note  
> The app does not yet expose a full WCAG AA audit report; ongoing testing with axe-core is recommended.

---

## 11. Internationalization & Localization  
| Layer | Current State | Future Direction |
|-------|---------------|------------------|
| **Text** | All UI strings are hard‑coded in JSX. | Extract to JSON files and use a lightweight i18n library (e.g., `react-i18next`). |
| **Date/Time** | Uses JavaScript `Date` and `Intl.DateTimeFormat` for campaign timestamps. | Localize formats per user locale. |
| **Number Formatting** | `fmtNum` helper formats counts; uses `Intl.NumberFormat`. | Ensure locale‑specific separators and decimals. |
> 💡 Tip  
> Store the user’s language preference in `localStorage` to persist across sessions.

---

## 12. Testing Strategy  
| Layer | Tool | Scope |
|-------|------|-------|
| **Unit** | Jest + React Testing Library | Component rendering, hook logic, API helper (`api.get`, `api.post`). |
| **Integration** | Cypress | End‑to‑end flows: campaign creation, export, email verification. |
| **Visual** | Percy | Snapshot comparison for UI regressions on light/dark themes. |
| **Accessibility** | axe-core | Automated a11y checks on critical pages. |
> ⚠️ Note  
> Test coverage is currently around 70 %; targeted tests for `usePoll` and `useDebounce` are planned.

---

## 13. CI/CD Pipeline  
| Stage | Tool | Key Actions |
|-------|------|-------------|
| **Build** | GitHub Actions | `npm ci`, `npm run build` → creates production bundle. |
| **Test** | GitHub Actions | Runs Jest, Cypress, and axe-core. |
| **Package** | Electron Builder | Generates `.exe` and `.dmg` installers for Windows and macOS. |
| **Deploy** | GitHub Releases | Publishes installers; triggers automatic update checks in the app. |
> 💡 Tip  
> Use environment variables to toggle between staging and production API endpoints during CI runs.

---

## 14. Documentation & Developer Experience  
| Asset | Content | Access |
|-------|---------|--------|
| **API Reference** | Swagger/OpenAPI spec for `/api/*` endpoints. | Hosted in the repo under `docs/api.yaml`. |
| **Component Library** | Storybook stories for `Badge`, `Modal`, `Spinner`, etc. | Accessible at `http://localhost:6006` during dev. |
| **Developer Guide** | Setup, linting, testing, and contribution guidelines. | `docs/developer.md`. |
| **Release Notes** | Version history, breaking changes, migration steps. | `CHANGELOG.md`. |
> ⚠️ Note  
> The documentation is still evolving; contributors are encouraged to update stories and API docs as new features are added.

---

## 1. Full Technology Stack  

| Layer | Technology | Role |
|-------|------------|------|
| **UI Framework** | **React (functional components)** | Renders the desktop UI, manages component lifecycle with hooks (`useState`, `useEffect`, `useMemo`, `useRef`). |
| **State & Data Hooks** | Custom hooks (`useAsync`, `usePoll`, `useToast`) | Encapsulate async API calls, periodic polling, and toast‑based user feedback. |
| **Styling** | **Utility‑first CSS** (Tailwind‑like classes) | Provides layout, spacing, colour, border, shadow and responsive utilities directly in markup. |
| **Iconography** | **lucide‑react / Feather‑style** icon components (e.g., `Plus`, `Mail`, `RefreshCw`) | Vector icons imported as React components, sized via `size` prop. |
| **API Layer** | Generic **`api` helper** (`api.get`, `api.post`, `api.patch`, `api.delete`) | Centralised HTTP client that sends JSON or `FormData` payloads, returns parsed JSON responses. |
| **Async UI Feedback** | **Toast system** (`useToast`) | Shows transient success, error or info messages after API calls. |
| **Loading Indicators** | `Spinner` component + custom CSS animations | Visual cue while awaiting async responses. |
| **Routing** | Client‑side router component (URL pattern `/calls/{campaignId}`) | Enables deep linking to campaign‑specific pages without full reloads. |
| **Intersection Detection** | `IntersectionObserver` (fallback to immediate reveal) | Triggers reveal animations when elements scroll into view. |
| **Animation** | `requestAnimationFrame`‑based count‑up (800 ms, ease‑out) | Smoothly animates numeric metrics; respects `prefers-reduced-motion`. |
| **Clipboard** | Modern **Clipboard API** (async `writeText`) | Implements copy‑to‑clipboard with toast confirmation. |
| **Packaging** | Desktop app built with **Electron** (implied by “desktop app”) | Bundles the React UI and Node runtime for Windows & macOS. |

---

## 2. Architecture Overview  

### How the pieces fit together  

```mermaid
flowchart TD
    subgraph UI[React Front‑end]
        A[Page Component] --> B[Custom Hooks<br/>(useAsync, usePoll, useToast)]
        B --> C[api Helper]
        A --> D[Utility‑first CSS]
        A --> E[Icon Components]
        A --> F[Reusable UI Components<br/>(Modal, Spinner, MeetingCard, …)]
    end

    subgraph Backend[REST API Server]
        G[Endpoints<br/>/campaigns, /leads, /settings]
        H[Business Logic<br/>Lead verification, email sending]
        I[Data Store<br/>SQLite / file‑based DB]
    end

    C --> G
    G --> H
    H --> I

    UI -->|HTTP/HTTPS| Backend
    UI -->|Clipboard API| Browser
    UI -->|IntersectionObserver| Browser
    UI -->|requestAnimationFrame| Browser
```

* **React UI** pulls data through the **`api` helper**.  
* Custom hooks wrap the calls, handling loading/error states (`useAsync`) or periodic refreshes (`usePoll`).  
* UI components receive the data, render with **Tailwind‑like utilities**, and display **toasts** for feedback.  
* The **backend** (outside the scope of this page) serves JSON over REST; the client treats it as a black box.  

---

## 3. Platforms & Packaging  

| Platform | Packaging Method | Runtime |
|----------|------------------|---------|
| **Windows** | Electron installer (`.exe` or `.msi`) | Chromium + Node.js |
| **macOS** | Electron bundle (`.dmg` or `.pkg`) | Chromium + Node.js |

* The same React codebase is bundled once; Electron provides the native window, file‑system access and auto‑update hooks for both OSes.  

---

## 4. Integrations  

| Integration | Purpose | Interaction Pattern |
|-------------|---------|----------------------|
| **REST API** (internal) | Core data (campaigns, leads, verification results) | `api` helper → `GET/POST/PATCH/DELETE` JSON |
| **Vector Icon Library** (lucide‑react) | Consistent UI icons | Imported as React components |
| **Clipboard API** | Copy email addresses, lead IDs | `navigator.clipboard.writeText()` |
| **IntersectionObserver** | Lazy‑load animations | Browser API, fallback to immediate reveal |
| **Electron IPC** (implied) | Bridge between UI and native OS features (file dialogs, auto‑updates) | Asynchronous messages via `ipcRenderer` / `ipcMain` |

---

## 5. Deployment Workflow  

1. **Code Commit** → triggers CI pipeline (lint, type‑check).  
2. **Build Step**  
   * `npm run build` compiles React with Babel/ESBuild.  
   * Tailwind‑like CSS is purged for production size.  
3. **Electron Packager** creates OS‑specific binaries.  
4. **Artifact Publishing** – binaries uploaded to internal distribution channel (e.g., private S3 bucket).  
5. **User Installation** – end‑users download the installer; Electron auto‑updates via built‑in updater (if configured).  

> 💡 **Tip** – Keep the `api` helper version‑locked; any breaking change in the backend requires a new client release.

---

## 6. Security Highlights  

| Concern | Mitigation |
|---------|------------|
| **Transport Security** | All API calls go over HTTPS; the `api` helper enforces `fetch` with `credentials: "same-origin"` where needed. |
| **Input Validation** | Backend validates JSON payloads; the front‑end sends only well‑typed data via TypeScript (implied). |
| **XSS Prevention** | UI never injects raw HTML; all text is rendered as plain strings. |
| **CSRF Protection** | Electron’s same‑origin policy plus use of same‑site cookies (if any) mitigates cross‑site requests. |
| **Local Data** | Sensitive data (e.g., API keys) stored in Electron’s encrypted storage (not exposed to the renderer). |
| **Reduced‑Motion Respect** | `prefers-reduced-motion` media query disables count‑up animation for accessibility, reducing unnecessary CPU work. |

> ⚠️ **Note** – The app is closed source; source code is not distributed, which limits exposure of implementation details but requires rigorous internal security reviews.  

---  

## 8. Example Use‑Case Flow (Mermaid)  

### Adding a New Lead to a Campaign  

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant Hook as useAsync Hook
    participant API as api Helper
    participant Server as Backend REST

    UI->>Hook: submitLead(formData)
    Hook->>API: POST /campaigns/{id}/leads (JSON)
    API->>Server: HTTP request
    Server-->>API: 201 Created (lead object)
    API-->>Hook: resolve(lead)
    Hook->>UI: update list, call list.reload()
    UI->>Toast: show success message
```

* The form component calls a custom `useAsync` hook.  
* The hook uses the generic `api.post` to send JSON.  
* On success, the page’s local state triggers `list.reload()` to fetch the refreshed lead list.  
* A toast confirms the operation to the user.  

---  

### Bottom line  

Prospector’s front‑end is a **lean, React‑centric stack** that leans on a **single generic API client**, **utility‑first CSS**, and **reusable UI primitives**. This architecture keeps the codebase approachable for new developers, ensures fast UI feedback through toast notifications and spinners, and aligns with modern desktop‑app delivery via Electron for both Windows and macOS.

## 2. Architecture Overview  

Prospector follows a **thin‑client / thick‑backend** pattern: the desktop Electron shell hosts a React SPA that talks to a FastAPI service over HTTPS.  

| Layer | Technology | Role |
|-------|------------|------|
| **Presentation** | React (functional components, hooks) + component library (PageHeader, Tabs, Field, Toggle, StatusBadge, icons) + Tailwind‑like utility classes | Renders the UI, handles user interaction, shows toast notifications via `useToast`. |
| **Client‑side Logic** | Custom hooks (`useToast`, `useMemo`, `useState`, `useEffect`) + Redux (state store) + `api` wrapper (`post`, `download`) | Manages local state, memoizes expensive calculations (e.g., source filtering), abstracts HTTP calls, triggers file exports (`saveText`). |
| **Transport** | HTTPS with `X‑API‑Key` header | Secures communication between the Electron renderer and the FastAPI backend. |
| **Backend** | FastAPI + APIRouter + dependency‑injected SQLAlchemy sessions + Pydantic models | Exposes REST endpoints (`/api/settings`, `/api/verify/text`, `/api/account`, `/api/activity`, …), validates payloads, performs business logic. |
| **Data Layer** | PostgreSQL (via SQLAlchemy) + local SQLite (client cache) | Persists user accounts, device enrollment, email pools, audit logs, and campaign data. |
| **Background Workers** | ThreadPoolExecutor + FastAPI background tasks | Executes long‑running jobs such as SMTP verification, AI‑assisted email drafting, and email/call scheduling. |
| **Security Services** | JWT authentication, password hashing, rate‑limiting, device enrollment tokens, NetBird VPN integration | Guarantees identity, protects against brute‑force, isolates traffic, and secures device‑to‑server enrollment. |

### How the pieces fit together  

```mermaid
flowchart TD
    subgraph Client[Desktop Client (Electron)]
        UI[React UI] -->|calls| APIWrapper[api wrapper]
        UI -->|shows| Toast[useToast notifications]
        UI -->|reads/writes| LocalDB[SQLite cache]
    end

    subgraph Transport[HTTPS Transport]
        APIWrapper -->|X‑API‑Key| FastAPI
    end

    subgraph Server[FastAPI Backend]
        FastAPI -->|validates| Pydantic
        FastAPI -->|queries| DB[PostgreSQL (SQLAlchemy)]
        FastAPI -->|queues| Workers[ThreadPoolExecutor]
        Workers -->|SMTP check| SMTP
        Workers -->|AI draft| LLM[External LLM Service]
    end

    Client --> Transport --> Server
```

> 💡 **Tip** – Because the UI uses `useMemo` for source filtering, the client only re‑computes the list when inclusion/exclusion or country settings change, keeping the UI snappy even with large source catalogs.  

---

## 3. Platforms & Packaging  

| Platform | Packaging Technology | Distribution Method |
|----------|----------------------|---------------------|
| **Windows** | Electron + NSIS installer | Downloadable `.exe` from the product portal |
| **macOS** | Electron + DMG bundle (signed) | Downloadable `.dmg` from the product portal |

The Electron shell bundles the React build (`/dist`) and the bundled FastAPI server (as a native executable built with **PyInstaller**). On first launch the client extracts the server binary to a user‑local directory and starts it on a random localhost port, exposing the `/api` namespace to the renderer process.

> ⚠️ **Note** – The desktop client stores JWT tokens and enrollment codes in the OS‑specific secure storage (Windows Credential Manager / macOS Keychain) to avoid plain‑text exposure.

---

## 4. Integrations  

| Integration | Purpose | Interaction Point |
|-------------|---------|-------------------|
| **SMTP servers** | Verify email deliverability and send outbound campaigns | Backend `api.verify/text` endpoint performs socket connection to port 25. |
| **External LLM service** | Generate AI‑assisted email drafts | Backend calls the LLM via HTTPX, passing `LLM_API_KEY` and prompt payload. |
| **NetBird VPN** | Secure intra‑office traffic for on‑prem deployments | Client includes NetBird client; all API traffic is routed through the VPN tunnel. |
| **HubAudit** (internal) | Record admin actions for compliance | FastAPI middleware writes to `HubAudit` table after each protected request. |
| **Clipboard** | Quick copy of generated email snippets | Frontend uses `navigator.clipboard.writeText`. |
| **File Export** | Export leads or campaign results | Frontend calls `saveText` for CSV (UTF‑8 BOM) and `api.download` for XLSX. |

---

## 5. Deployment Workflow  

1. **Backend Build**  
   - Run unit & integration tests.  
   - Package FastAPI app with **PyInstaller** → single executable.  

2. **Frontend Build**  
   - `npm run build` → static assets in `dist/`.  
   - Verify that `useToast`, `useMemo`, and custom hooks compile without warnings.  

3. **Electron Packaging**  
   - Bundle `dist/` + backend executable.  
   - Create platform‑specific installers (NSIS for Windows, DMG for macOS).  

4. **Release**  
   - Sign installers (code signing certificate).  
   - Upload to the secure download portal.  

5. **Client First‑Run**  
   - Installer extracts backend executable to `%APPDATA%/Prospector` (Windows) or `~/Library/Application Support/Prospector` (macOS).  
   - Starts FastAPI server on a random localhost port, writes the port to a temporary file.  
   - Renderer reads the port, sets `X‑API‑Key` header, and begins normal operation.  

```mermaid
flowchart LR
    A[Write Code] --> B[Run Tests]
    B --> C[Package Backend]
    C --> D[Build Frontend]
    D --> E[Bundle Electron]
    E --> F[Sign Installer]
    F --> G[Upload Release]
    G --> H[User Downloads & Installs]
    H --> I[Client Starts Backend]
    I --> J[Renderer Connects]
```

> 💡 **Tip** – Keep the backend executable versioned separately from the UI bundle; this allows hot‑swapping the server without requiring a full client reinstall.

---

## 6. Security Highlights  

| Aspect | Implementation |
|--------|----------------|
| **Authentication** | JWT signed with a secret key; sent in `Authorization: Bearer <token>` header. |
| **Password Storage** | Secure hashing algorithm (e.g., Argon2) applied before persisting. |
| **Rate Limiting** | In‑memory per‑IP tracker; timestamps of failed login attempts limit brute‑force. |
| **Device Enrollment** | Random short token generated by `_code`, stored as `enroll_code`; SHA‑hashed before DB write. |
| **Transport Security** | All API calls over HTTPS; custom `User‑Agent` header added for traceability. |
| **Role‑Based Access** | Admin‑only routes guarded by `_need_admin` dependency injection. |
| **Audit Logging** | Every privileged action recorded in `HubAudit` with actor, timestamp, and payload snapshot. |
| **Network Isolation** | Optional NetBird VPN ensures traffic never leaves the corporate perimeter. |
| **Secret Management** | API keys (e.g., `LLM_API_KEY`) read from environment variables; never hard‑coded. |

> ⚠️ **Note** – The client stores JWTs in OS‑level secure storage; exposing them via the clipboard or logs is explicitly avoided.

---

## 8. Example Use‑Case Flow (Mermaid)  

### Adding a New Lead to a Campaign  

```mermaid
sequenceDiagram
    participant UI as React UI
    participant API as FastAPI /api/leads
    participant DB as PostgreSQL
    UI->>UI: User fills Lead form
    UI->>UI: useState stores field values
    UI->>UI: onSubmit triggers api.post('/api/leads', payload)
    API->>API: Pydantic validates payload
    API->>DB: INSERT new lead record
    DB-->>API: Success (lead_id)
    API->>UI: 201 Created + lead_id
    UI->>UI: useToast shows success toast
    UI->>UI: Refresh campaign lead list (useMemo filters)
```

> 💡 **Tip** – Because the lead list is memoized with `useMemo`, the UI only recomputes the filtered view after the new lead is added, keeping the refresh instantaneous.

### Bottom line  

Prospector’s stack combines a modern React front‑end with a robust FastAPI back‑end, packaged as a native‑feel desktop app. The architecture emphasizes **modularity**, **security**, and **performance**: memoized client logic, JWT‑based auth, rate limiting, and background workers all work together to deliver a reliable B2B prospecting experience on both Windows and macOS.

## 2. Architecture Overview  

Prospector’s backend follows a **modular, service‑oriented** design built around FastAPI. The main layers are:

| Layer | Technology | Role |
|-------|------------|------|
| **API Layer** | FastAPI + APIRouter | Exposes RESTful endpoints (`/api/contacts`, `/api/campaigns`, …) and handles request validation with Pydantic. |
| **Business Logic** | Plain Python functions, BackgroundTasks | Orchestrates use‑cases such as lead enrichment, email verification, AI script generation, and job queuing. |
| **Data Access** | SQLAlchemy ORM (Core) | Performs explicit `SELECT`, `DELETE`, `COUNT`, pagination (`limit/offset`) and joins across contacts, companies, call logs, campaigns. |
| **Cache Layer** | In‑memory dict (Redis‑style) | Stores AI‑generated scripts keyed by lead ID (max 500 entries) to avoid redundant LLM calls. |
| **External Services** | httpx, custom LLM wrapper (`llm.chat_json`) | Health‑check HTTP calls, AI script generation, and optional SMTP verification. |
| **Persistence** | PostgreSQL (relational) + Filesystem | Core data storage; exported files (CSV/XLSX) are written to the server’s filesystem before streaming to the client. |
| **Job Management** | FastAPI BackgroundTasks + custom job table | Queues long‑running enrichment or verification jobs; each job records a type identifier (`"verify_pending"`, `"enrich"`). |
| **Configuration** | Settings module | Centralised constants (`USER_AGENT`, `LLM_API_KEY`, feature toggles) loaded at runtime. |

### How the pieces fit together  

```mermaid
flowchart TD
    A[HTTP Request] -->|FastAPI router| B[Endpoint Handler]
    B -->|Pydantic validation| C[Business Service]
    C -->|SQLAlchemy ORM| D[PostgreSQL]
    C -->|Cache lookup| E[In‑memory Cache]
    C -->|httpx call| F[Health‑Check / URL Import]
    C -->|LLM wrapper| G[AI Service]
    C -->|BackgroundTasks| H[Job Table]
    H -->|Later execution| D
    D -->|Export via pandas| I[CSV / XLSX Generator]
    I -->|Filesystem write| J[Server FS]
    J -->|Stream response| A
```

> 💡 **Tip** – The explicit use of `SELECT` statements and pagination keeps memory usage predictable even when dealing with millions of leads.

---

## 3. Platforms & Packaging  

| Platform | Packaging | Distribution |
|----------|-----------|--------------|
| **Windows (x86‑64)** | Stand‑alone executable (PyInstaller) | Installer `.exe` |
| **macOS (Apple Silicon & Intel)** | Stand‑alone bundle (py2app) | `.dmg` installer |
| **All** | Shared `settings.yaml` for runtime toggles | Updated via auto‑update service (HTTPS) |

The desktop client communicates with the backend over **HTTPS** using JSON payloads, so the same server binary can serve Windows and macOS users without code changes.

---

## 4. Integrations  

| Integration | Protocol / Library | Purpose |
|-------------|--------------------|---------|
| **Call Center API** | REST (FastAPI) | Filter contacts, count results, retrieve card data; complex joins across contacts, companies, call logs, campaign participation. |
| **Email Verification Service** | Internal service (`run_verify_ids_job`) | Batch verification of email addresses, optional SMTP flag. |
| **AI Script Generation** | Custom LLM wrapper (`llm.chat_json`) | Generates outreach scripts; strict JSON response, temperature & token limits enforced. |
| **Data Export** | pandas → CSV/XLSX | Converts query results to DataFrames, streams files with proper `Content‑Disposition`. |
| **External URL Imports** | httpx (custom User‑Agent, timeout, redirects) | Downloads CSV/Excel files for bulk lead import; maps failures to HTTP 502. |

> ⚠️ **Note** – All external HTTP calls include a custom `User‑Agent` header and a timeout to protect the service from hanging requests.

---

## 5. Deployment Workflow  

1. **Code Merge** – Feature branch merged into `main`.  
2. **CI Run** – Linting, unit tests, and type checks execute.  
3. **Docker Build** – A lightweight `python:3.12-slim` image is built, installing only runtime dependencies (FastAPI, SQLAlchemy, httpx, pandas, etc.).  
4. **Database Migration** – Alembic runs any pending migrations against the PostgreSQL instance.  
5. **Cache Warm‑up** – On start‑up, the in‑memory script cache is seeded with the most recent 100 leads (if any).  
6. **Health‑Check Registration** – The service registers its `/health` endpoint; httpx performs a self‑call with custom User‑Agent to verify connectivity.  
7. **Release** – The container is pushed to the private registry and the desktop auto‑update client pulls the new version over HTTPS.

```mermaid
flowchart LR
    A[Git Merge] --> B[CI Pipeline]
    B --> C[Docker Build]
    C --> D[Run Alembic Migrations]
    D --> E[Start FastAPI Service]
    E --> F[Health‑Check (httpx)]
    F --> G[Desktop Auto‑Update]
```

---

## 6. Security Highlights  

| Aspect | Implementation |
|--------|----------------|
| **Authentication** | JWT (Bearer) or secure session cookies; validated on every request via FastAPI dependencies. |
| **Authorization** | Role‑based checks inside endpoint handlers (e.g., only admins can delete contacts). |
| **Input Validation** | Pydantic models (`ContactIn`, `BatchIn`, `EnrichIn`) enforce schema; server‑side validation raises `HTTPException` with proper codes (404, 422, 502). |
| **External Calls** | httpx calls enforce timeout, redirect limits, and custom User‑Agent; failures translate to `502 Bad Gateway`. |
| **AI Service Errors** | Downstream LLM errors are caught and returned as `502` with a sanitized message; no raw stack traces are exposed. |
| **Data Privacy** | Blacklist entries are loaded per request (`load_blacklist(db)`) and never returned in API responses. |
| **Cache Isolation** | In‑memory script cache is process‑local; no cross‑process data leakage. |
| **Transport Security** | All traffic (client ↔ server, server ↔ external services) uses HTTPS with strong cipher suites. |

> ⚠️ **Note** – Missing configuration values (e.g., `LLM_API_KEY`) trigger a `422 Unprocessable Entity` response, preventing accidental exposure of incomplete setups.

---

## 8. Example Use‑Case Flow (Mermaid)  

### Adding a New Lead to a Campaign  

```mermaid
sequenceDiagram
    participant UI as Desktop UI
    participant API as FastAPI /contacts
    participant DB as PostgreSQL
    participant AI as LLM Service
    participant Cache as In‑memory Script Cache

    UI->>API: POST /api/contacts {lead data}
    API->>DB: INSERT lead
    DB-->>API: OK (lead_id)
    API->>API: enqueue verify_contacts() via BackgroundTasks
    API->>Cache: check script cache (lead_id)
    alt cache miss
        API->>AI: llm.chat_json(system_prompt, user_prompt)
        AI-->>API: JSON script
        API->>Cache: store script (lead_id)
    else cache hit
        API->>Cache: retrieve script
    end
    API->>UI: 201 Created + script (optional)
```

> 💡 **Tip** – If the user requests a “refresh”, the cache is bypassed and a new LLM call is forced, ensuring the latest messaging style.

### Bottom line  

Prospector’s architecture blends **fast, typed Python** (FastAPI, Pydantic, SQLAlchemy) with **lightweight in‑process caching** and **external AI intelligence** while keeping every integration explicit and observable. The result is a desktop‑first B2B prospecting platform that remains **secure, performant, and easy to extend** for future data sources or AI models.

## 4. Integrations  

| Integration | What it is | Why it matters | How it works (key touch‑points) |
|------------|------------|----------------|---------------------------------|
| **Odoo ERP** | Bi‑directional sync with Odoo (sales, contacts, leads). | Keeps prospect data in lock‑step with the company’s core ERP, eliminating manual re‑entry. | 1️⃣ UI triggers a **sync** request → 2️⃣ FastAPI endpoint calls the **Odoo service layer** → 3️⃣ Service performs **ping**, then **push/pull** HTTP calls → 4️⃣ Responses are translated into ORM models and persisted. |
| **SMTP / IMAP** | Outbound mail sending and inbound mailbox polling. | Enables cold‑email campaigns and automatic bounce handling. | A **transport module** opens an SMTP connection, performs a handshake, sends the message, and logs the result. For inbound, an IMAP session is opened, new messages are fetched, parsed, and status updates are written to the DB. |
| **External Licence Server** | Centralised licence key generation & validation. | Guarantees that only paid installations can activate premium features. | The **licence module** contacts the remote server, sends a SHA‑256‑hashed enrollment token, receives a signed licence payload, stores it encrypted, and enforces role‑based access on protected endpoints. |
| **Phone Normalisation Service** | Library that parses, scores and formats international numbers. | Guarantees clean, dial‑able phone data for outreach and compliance (DNC). | Input numbers are passed to the **normalisation library**; it returns a structured object (`valid`, `e164`, `score`). The result is stored in the DB after encryption. |
| **LLM AI Engine** | Optional large‑language‑model for subject‑line generation and reply suggestions. | Boosts email open rates and reduces manual copywriting. | The backend reads `settings.LLM_API_KEY`, builds a JSON payload, calls the external LLM endpoint via **HTTPX**, receives generated text, and returns it to the UI. BackgroundTasks can schedule periodic “idea‑generation” runs. |

> 💡 **Tip** – When adding a new third‑party service, wrap its client in a **service layer** (similar to the Odoo integration). This isolates network errors, makes unit‑testing easier, and keeps the FastAPI routes thin.

---

## 5. Deployment Workflow  

```mermaid
flowchart TD
    A[Developer builds source] --> B[Run unit & integration tests]
    B --> C{All checks pass?}
    C -->|Yes| D[Package desktop app (Electron + bundled FastAPI server)]
    C -->|No| E[Fix failures & restart CI]
    D --> F[Create installer for Windows (.exe) & macOS (.dmg)]
    F --> G[Sign binaries with code‑signing certificate]
    G --> H[Upload installers to distribution channel]
    H --> I[User downloads & runs installer]
    I --> J[Installer extracts files, writes encrypted hub token to data dir]
    J --> K[FastAPI server starts as background process]
    K --> L[App UI connects to localhost API]
```

**Step‑by‑step description**

1. **Code quality gate** – CI runs `pytest`, `mypy`, and security linters.  
2. **Containerised build** – A Docker image builds the Electron front‑end and bundles the Python backend with all wheels.  
3. **Installer creation** – `electron-builder` produces platform‑specific installers; the FastAPI binary is packaged with **PyInstaller**.  
4. **Code signing** – Windows executables are signed with a Microsoft Authenticode certificate; macOS bundles receive an Apple Developer ID signature.  
5. **Distribution** – Installers are uploaded to a private S3 bucket (or internal software portal).  
6. **First‑run bootstrap** – The installer writes the encrypted hub token to a hidden data directory, then launches the FastAPI server as a background service. The UI immediately discovers the API at `http://127.0.0.1:<port>/api`.  

> ⚠️ **Note** – The hard upload size limit (50 MiB) is enforced **before** any file touches the filesystem, protecting the installer from malicious payloads.

---

## 6. Security Highlights  

| Area | Mechanism | Rationale |
|------|-----------|-----------|
| **Authentication** | JWT‑style tokens encrypted with **Fernet**; stored in the data directory and removed on disconnect. | Guarantees confidentiality of session credentials even if the local file system is inspected. |
| **Transport** | All internal HTTP traffic runs over **localhost**; external calls (e.g., licence server, LLM) use **HTTPS** via **HTTPX**. | Prevents man‑in‑the‑middle attacks on outbound communications. |
| **Rate Limiting** | IP‑based limiter: max **10 attempts per 10 minutes**. | Thwarts brute‑force credential guessing. |
| **Quota Enforcement** | Hub queries `HubClaim` counts per day; exceeding the daily quota returns HTTP 429. | Stops abuse of the shared hub resources. |
| **Data Encryption** | Sensitive fields (API keys, hub token, passwords) are encrypted with a custom routine before persisting via SQLAlchemy. | Protects secrets at rest. |
| **File Handling** | Uploads streamed via **FastAPI UploadFile**, size‑checked (≤ 50 MiB) before any disk write; CSV delimiter detection uses `csv.Sniffer`. | Eliminates zip‑bomb style attacks and malformed file parsing. |
| **IP Fingerprinting** | SHA‑256 hash of client IP stored for anti‑spam tracking. | Enables deterministic blocking without storing raw IPs. |
| **License Enforcement** | Role‑based access control enforced by the **licence module**; unauthorized calls raise `HTTPException(403)`. | Guarantees feature gating per licence tier. |
| **Background Tasks Isolation** | Long‑running jobs (Odoo sync, AI generation) run in **FastAPI BackgroundTasks**, isolated from request threads. | Prevents denial‑of‑service via blocking operations. |

> 💡 **Tip** – When extending the API, reuse the existing **dependency injection** pattern (`Depends(get_db)`, `Depends(validate_token)`) to keep security checks consistent.

---

## 8. Example Use‑Case Flow (Mermaid)  

### Adding a New Lead to a Campaign  

```mermaid
sequenceDiagram
    participant UI as Desktop UI
    participant API as FastAPI /api
    participant DB as PostgreSQL
    participant Hub as Remote Hub

    UI->>API: POST /api/leads/upload (multipart, Excel)
    API->>API: Stream UploadFile, enforce 50 MiB limit
    API->>API: openpyxl (read‑only) → pandas → validate rows (max 500 preview)
    API->>DB: INSERT lead records (transactional)
    API->>Hub: POST /hub/claim (auth token)
    Hub-->>API: 200 OK (quota OK)
    API->>UI: 201 Created + lead IDs
    UI->>API: POST /api/campaigns/{id}/add-leads (JSON IDs)
    API->>DB: UPDATE campaign_leads linking table
    API->>UI: 200 OK (campaign updated)
```

**Narrative**

1. The user drags an Excel file onto the **Leads** screen.  
2. The UI sends a multipart request; FastAPI streams the file, checks the 50 MiB cap, and parses it with **openpyxl** in read‑only mode.  
3. Only the first **500 rows** are returned for preview; the user confirms.  
4. The backend opens a **SQLAlchemy transaction**, writes validated leads, and commits atomically.  
5. A quota claim is sent to the remote **Hub**; if the daily limit is exceeded, the API returns 429 and rolls back.  
6. Upon success, the UI receives the new lead IDs, selects a campaign, and posts the IDs to the campaign endpoint.  
7. The campaign‑lead linking table is updated, and the UI reflects the new members instantly.  

> ⚠️ **Note** – If the upload exceeds the size limit or the preview limit, the API returns **413 Payload Too Large** or **400 Bad Request** respectively, and the UI displays an inline error.

---

## 9. Performance Optimizations  

| Technique | Where applied | Benefit |
|-----------|---------------|---------|
| **Read‑only openpyxl** | Excel import | Reduces memory footprint, enables streaming of large sheets. |
| **CSV Sniffer + streaming** | CSV import | Detects delimiter without loading whole file; combined with `UploadFile` streaming prevents full buffering. |
| **Server‑side pagination (max 500 rows)** | Lead preview | Guarantees UI responsiveness even with massive source files. |
| **BackgroundTasks for Odoo sync** | ERP integration | Off‑loads long network calls, keeping API latency < 200 ms for user‑facing endpoints. |
| **Connection pooling (SQLAlchemy)** | All DB access | Minimises connection churn, improves throughput under concurrent desktop sessions. |
| **Rate limiting & quota checks** | Hub communication | Prevents runaway requests that could saturate network or CPU. |
| **Selective field encryption** | Sensitive columns | Avoids unnecessary cryptographic overhead on non‑sensitive data. |

> 💡 **Tip** – For future bulk‑import features, consider chunked inserts (`executemany`) and async DB drivers to keep the UI snappy.

---

## 1. Full Technology Stack  

| Layer                | Technology / Library                              | Role & Rationale |
|----------------------|---------------------------------------------------|------------------|
| **Client (Desktop UI)** | React (functional components, hooks) | Drives the interactive UI, enables fast state updates and reusable logic (`useState`, `useEffect`, `useAsync`, `usePoll`). |
|                      | Tailwind CSS (utility‑first)                     | Provides a consistent, responsive design system without heavy CSS bloat. |
|                      | Design System (Field, Badge, Card, Icons)        | Guarantees visual consistency and speeds up component development. |
|                      | Navigator Clipboard API                           | Allows one‑click copying of invitation codes and tracking links. |
|                      | React‑Router `<Link>`                              | Handles in‑app navigation for campaigns, calls, and settings. |
| **API Wrapper**      | Custom `api` helper (GET / POST)                 | Centralises error handling, token injection, and content‑type negotiation. |
| **Backend**           | FastAPI                                           | High‑performance ASGI framework for synchronous & asynchronous endpoints (`/api`, `/api/stats`, `/api/verify`, `/t`). |
|                      | SQLAlchemy (ORM)                                  | Manages relational data for leads, jobs, licences, and statistics. |
|                      | Pydantic models                                    | Validates request payloads and shapes JSON responses. |
|                      | FastAPI `BackgroundTasks`                         | Executes long‑running work (email verification, file processing) without blocking the request thread. |
|                      | In‑memory `RUNNING` dict + heartbeats             | Tracks live background jobs and detects stale executions. |
|                      | FileResponse (Excel export)                       | Streams XLSX files directly to the desktop client. |
| **Data & Analytics**  | GIF pixel tracker + HMAC‑signed redirect URLs    | Provides lightweight click tracking while preventing tampering. |
| **Caching**           | 8‑second in‑memory cache for `/api/stats`          | Reduces DB load for frequently polled statistics. |
| **Packaging**         | Electron (or Tauri) wrapper for desktop delivery   | Bundles the React UI and FastAPI server into a single cross‑platform executable. |
| **Operating Systems** | Windows 10+ / macOS 11+                           | Native desktop experience on the two target platforms. |

> 💡 **Tip** – Keeping the backend stateless (except for the `RUNNING` dictionary) makes it easy to scale the API layer behind a load balancer if the product ever moves to a SaaS model.

---

## 2. Architecture Overview  

### How the pieces fit together  

```mermaid
flowchart TD
    subgraph DesktopApp[Prospector Desktop App]
        UI[React UI] -->|API calls| APIWrapper[api helper]
        UI -->|Copy to clipboard| Clipboard[Navigator.clipboard]
    end

    subgraph Backend[FastAPI Server]
        APIWrapper -->|GET/POST| Router[/api/*]
        Router -->|Validate| Pydantic
        Router -->|DB access| SQLAlchemy
        Router -->|Background| BGTasks[FastAPI BackgroundTasks]
        BGTasks -->|Job state| RUNNING[In‑memory dict]
        Router -->|Export| FileResponse[Excel XLSX]
        Router -->|Stats| Cache[8‑sec cache]
        Router -->|Tracking| Tracker[GIF pixel + HMAC URL]
    end

    subgraph Persistence[Relational DB]
        SQLAlchemy --> DB[(PostgreSQL / SQLite)]
    end

    DesktopApp -->|bundled via| Electron[Electron/Tauri]
    Electron --> Backend
    Backend --> Persistence
```

*The diagram shows the unidirectional flow from the React UI through the `api` wrapper to FastAPI endpoints, with background processing, caching, and persistent storage all encapsulated inside the desktop bundle.*

---

## 3. Platforms & Packaging  

| Platform | Packaging Tool | Output Artifact | Notes |
|----------|----------------|-----------------|-------|
| Windows  | Electron (NSIS installer) | `Prospector-Setup.exe` | Includes bundled Python runtime for FastAPI, ensuring no external dependencies. |
| macOS    | Electron (DMG) | `Prospector.dmg` | Signed with Apple Developer ID to satisfy Gatekeeper. |
| Both     | Auto‑update module (electron‑updater) | OTA patches | Allows seamless delivery of bug‑fixes without manual reinstall. |

> ⚠️ **Note** – Because the backend runs locally, the installer must embed the correct version of the Python interpreter and required wheels (FastAPI, SQLAlchemy, etc.) for each OS.

---

## 4. Integrations  

| Integration | Purpose | Technical Touchpoint |
|-------------|---------|----------------------|
| SMTP (optional) | Verify email deliverability beyond regex checks | Executed inside a `BackgroundTask` after address extraction. |
| Excel (XLSX) | Export lead lists, verification results | Served via `FileResponse` from `/api/exports/...`. |
| AI Assistant | Generate cold‑email scripts on‑the‑fly | Frontend calls `/api/ai/assist`; response streamed back as JSON. |
| Tracking Pixel | Record opens & clicks on outbound emails | Tiny GIF served from `/t/{id}`; click URLs signed with HMAC. |
| Licence Management | Enforce per‑agent / network quotas | Endpoints `/api/licence/agents`, `/api/licence/network`. |

> 💡 **Tip** – All third‑party calls (SMTP, AI) are wrapped in try/catch blocks and surface errors through toast notifications, keeping the UI responsive.

---

## 5. Deployment Workflow  

1. **Code Commit** – Developers push feature branches to the mono‑repo.  
2. **CI Build** – GitHub Actions run unit tests, linting, and generate a production‑ready React bundle (`npm run build`).  
3. **Backend Packaging** – A Docker stage builds a wheel for FastAPI and its dependencies; the wheel is copied into the Electron packager.  
4. **Electron Build** – `electron-builder` creates platform‑specific installers, signing them with the appropriate certificates.  
5. **Artifact Publication** – Binaries are uploaded to a private S3 bucket; a version manifest is updated.  
6. **Auto‑Update** – On app start, the Electron updater checks the manifest and applies any newer patch.  

> ⚠️ **Note** – Because the product is closed source, the build artefacts are never published to public registries; all dependencies are vendored inside the installer.

---

## 6. Security Highlights  

| Aspect | Implementation |
|--------|----------------|
| **Transport** | All internal API calls use `http://localhost` (same‑origin) within the desktop bundle; external services (SMTP, AI) are accessed over TLS. |
| **Token Handling** | Authentication tokens are stored in memory only; the recovery key is displayed once after account creation and never persisted. |
| **Click‑Tracking Integrity** | URLs contain an HMAC signature; the server validates the signature before redirecting, preventing URL tampering. |
| **Input Validation** | Pydantic models enforce strict schemas; email regex plus optional SMTP handshake reduces injection risk. |
| **Job State Protection** | Conflicts (e.g., trying to start a job that already exists) raise a 409 response; the UI surfaces the error via a toast. |
| **File Access** | Exported Excel files are written to a temporary directory with restrictive permissions and cleaned up after download. |
| **Content‑Negotiation** | Endpoints honour `Accept: application/json` or `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` to avoid MIME‑type confusion. |

> 💡 **Tip** – The HMAC secret is generated per‑installation and never leaves the client machine, ensuring that tracking URLs cannot be forged by external actors.

---

## 8. Example Use‑Case Flow (Mermaid)  

### Adding a New Lead to a Campaign  

```mermaid
sequenceDiagram
    participant UI as React UI
    participant API as FastAPI /api/verify
    participant DB as Relational DB
    participant BG as BackgroundTasks
    participant Tracker as GIF Pixel /t

    UI->>API: POST /api/verify {email, company}
    API->>API: Validate payload (Pydantic)
    API->>BG: enqueue verification (BackgroundTasks)
    BG-->>API: 202 Accepted (job_id)
    API->>UI: Return job_id + pagination headers
    UI->>API: GET /api/verify/status?job_id=XYZ (poll)
    API->>BG: Check RUNNING dict & heartbeat
    BG-->>API: Job completed, result stored
    API->>DB: INSERT verification result
    API->>UI: JSON {status: "done", result}
    UI->>UI: Show result in table (uses pagination headers)
    UI->>Tracker: Render <img src="/t/{click_id}"> in email preview
    Tracker->>API: GET /t/{click_id}?sig=HMAC
    API->>API: Validate HMAC, record click
    API->>Tracker: 302 → target URL
```

**Key points**

* The UI receives pagination metadata via HTTP headers, enabling smooth scrolling in large lead tables.  
* Background verification runs asynchronously; the UI polls the status endpoint until the job finishes.  
* Click tracking is lightweight (GIF pixel) and secured with HMAC signatures.

---

## 9. Performance Optimizations  

| Optimization | Where it applies | Benefit |
|--------------|------------------|---------|
| **Pagination headers** | `/api/lead/search` responses | Allows the front‑end to request only the needed slice, keeping table renders snappy. |
| **8‑second stats cache** | `/api/stats` endpoint | Cuts DB round‑trips for dashboards that refresh every few seconds. |
| **Async endpoints** | FastAPI routes that perform I/O (SMTP checks, AI calls) | Prevents thread blocking, improving overall request throughput. |
| **In‑memory `RUNNING` dict** | Job scheduler | Fast lookup of live jobs without extra DB queries. |
| **File streaming** | Excel exports via `FileResponse` | Sends data in chunks, reducing memory pressure on the desktop process. |

> ⚠️ **Note** – The in‑memory job tracker is cleared when the app quits; any unfinished jobs are automatically re‑queued on next launch.

---

## Bottom line  

Prospector’s architecture marries a modern React/Tailwind front‑end with a lightweight FastAPI back‑end, all wrapped in a single desktop installer. By leveraging pagination headers, short‑lived caches, and asynchronous background tasks, the product delivers a fluid B2B prospecting experience on both Windows and macOS while keeping the codebase maintainable and secure.

## 15. API Communication Layer  
### What it is  
The front‑end talks to the back‑end through a thin, generic helper called **`api.get`** (and its POST/PUT counterparts).  
- **Purpose**: Centralise HTTP logic, error handling, and JSON parsing.  
- **Why it matters**: Keeps component code clean and makes it trivial to swap the transport (e.g., switch to GraphQL) without touching UI logic.  

### How it works  
1. **Call**: `api.get('/api/activity/overview', { start: '2024‑01‑01', end: '2024‑01‑07' })`  
2. **Request**: The helper builds a `fetch` call, attaches the base URL, sets `Accept: application/json`, and serialises query parameters.  
3. **Response**: Parses JSON, resolves the promise with the payload, or rejects with a structured error object.  
4. **Usage**: Components consume the promise, update local state, and trigger UI feedback (e.g., toasts).  

> 💡 *Tip*: Because the helper returns a promise, you can `await` it inside `useEffect` or custom hooks, keeping async logic declarative.  

> ⚠️ *Note*: All endpoints are RESTful; no GraphQL is used in the current stack.  

---

## 16. Client‑Side Routing  
### What it is  
The app uses a **Link** component that maps URLs such as `/campaigns/:id` and `/calls/:id`.  
- **Purpose**: Provide a single‑page application (SPA) feel while still allowing deep‑linking and browser navigation.  

### How it works  
1. **Declarative Links**: `<Link to="/campaigns/42">Open Campaign</Link>` renders an `<a>` tag with an `href`.  
2. **Router Hook**: Internally, a router (likely React Router) intercepts clicks, prevents full page reloads, and updates the history stack.  
3. **Route Matching**: The router renders the component that matches the current path, passing route parameters (`id`) as props.  
4. **Navigation**: `useNavigate` and `useLocation` hooks allow programmatic navigation and access to the current URL.  

> 💡 *Tip*: Use `useParams` to extract dynamic segments (`id`) inside your component.  

> ⚠️ *Note*: No server‑side routing is required; the Electron shell serves the same `index.html` for all paths.  

---

## 17. Styling & Utility‑First CSS  
### What it is  
The UI relies on a **utility‑first CSS framework** (Tailwind CSS or a custom variant).  
- **Purpose**: Rapidly compose layout, spacing, colors, borders, shadows, and animations directly in markup.  

### How it works  
- **Classes**: `p-4`, `bg-primary`, `rounded-lg`, `shadow-md`, `hover:bg-primary-700`.  
- **Responsive**: Prefixes like `md:` or `lg:` adjust styles at breakpoints.  
- **Dark Mode**: `dark:bg-gray-800` toggles automatically based on a `data-theme` attribute.  

> 💡 *Tip*: Use `@apply` in your own CSS files to create reusable component classes when the same combination of utilities repeats.  

> ⚠️ *Note*: Inline styles are only used for dynamic CSS custom properties (e.g., rotation angle for crypto icons).  

---

## 18. Iconography  
### What it is  
Icons are imported as **React components** (e.g., `Eye`, `Mail`, `PhoneCall`).  
- **Purpose**: Provide scalable, accessible graphics without external image assets.  

### How it works  
1. **Import**: `import { Eye, Mail } from 'lucide-react'`.  
2. **Render**: `<Eye className="w-5 h-5 text-gray-500" />`.  
3. **Sizing**: Width and height are set via Tailwind classes or explicit `width`/`height` props.  

> 💡 *Tip*: Use the `stroke` and `fill` props to match your theme colors.  

> ⚠️ *Note*: No custom icon set is bundled; all icons come from the chosen library.  

---

## 19. Context‑Menu Component  
### What it is  
A reusable **ContextMenu** that appears on right‑click or keyboard interaction.  
- **Purpose**: Offer contextual actions (e.g., “Copy”, “Delete”) without cluttering the UI.  

### How it works  
| Hook | Responsibility |
|------|----------------|
| `useState` | Tracks open/closed state. |
| `useEffect` | Adds global listeners (`contextmenu`, `mousedown`, `keydown`). |
| `useLayoutEffect` | Calculates safe on‑screen position. |
| `useRef` | References the menu DOM node. |

1. **Open**: User right‑clicks; event listener sets state to open and records cursor coordinates.  
2. **Position**: `useLayoutEffect` measures viewport and menu size, then adjusts `top`/`left` to keep it fully visible.  
3. **Render**: `createPortal` injects the menu into `document.body`, ensuring it overlays all other layers.  
4. **Close**: Clicking outside, pressing Escape, or scrolling triggers state reset.  

> 💡 *Tip*: Wrap the menu in a `role="menu"` and each item in `role="menuitem"` for accessibility.  

> ⚠️ *Note*: The component does not support nested sub‑menus.  

---

## 20. CryptoOrbit Gradient Generator  
### What it is  
A visual component that renders a **gradient orbit** around a central crypto icon.  
- **Purpose**: Add a dynamic, branded visual flair to the UI.  

### How it works  
1. **Unique ID**: `useId` generates a unique identifier for each instance, preventing SVG ID collisions.  
2. **SVG**: The orbit is an `<svg>` with a `<defs>` containing a `<linearGradient>` whose `id` uses the unique ID.  
3. **Animation**: CSS keyframes rotate the orbit, while the gradient’s `stop-color` changes over time.  

> 💡 *Tip*: Because the gradient ID is unique, you can safely render dozens of orbits on the same page without clashes.  

> ⚠️ *Note*: The component does not expose any external API; it is purely presentational.  

---

## 21. State Persistence & Preferences  
### What it is  
User preferences (sidebar collapse, theme, zoom level) are stored in **`localStorage`**.  
- **Purpose**: Preserve UI state across app restarts.  

### How it works  
- **Read**: On app load, a hook (`useTheme`, `useSidebarState`) reads the stored value and initializes state.  
- **Write**: Whenever the user toggles a setting, the hook writes the new value back to `localStorage`.  

> 💡 *Tip*: Use JSON strings for complex objects (e.g., `{ sidebar: true, theme: 'dark' }`).  

> ⚠️ *Note*: No encryption is applied; data is stored in plain text.  

---

## 22. Desktop‑Specific Capabilities  
### What it is  
Electron‑like APIs are exposed through a **`lib/desktop`** module.  
- **Purpose**: Bridge the web UI with native OS features (copy, open folder, quit).  

### How it works  
| Function | Description |
|----------|-------------|
| `copyText(text)` | Copies `text` to the clipboard. |
| `openDataDirectory()` | Opens the app’s data folder in the OS file explorer. |
| `quitApp()` | Gracefully shuts down the application. |
| `toggleTheme()` | Switches between light/dark themes. |
| `zoomIn/zoomOut` | Adjusts UI zoom level. |

These functions are invoked from React components via hooks or event handlers.  

> 💡 *Tip*: Wrap calls in `try/catch` to handle platform‑specific errors gracefully.  

> ⚠️ *Note*: The module is only available in the Electron renderer process; it is mocked during web builds.  

---

## 23. Toast Notifications  
### What it is  
A lightweight notification system that displays brief messages at the bottom of the screen.  
- **Purpose**: Provide instant feedback for API calls (success, error, loading).  

### How it works  
1. **Trigger**: Components call `useToast().show({ type: 'success', message: 'Lead added' })`.  
2. **Queue**: The toast manager maintains a queue; new toasts are appended.  
3. **Display**: Each toast auto‑dismisses after a configurable timeout (e.g., 3 s).  
4. **Styling**: Tailwind classes differentiate types (`bg-green-500`, `bg-red-500`).  

> 💡 *Tip*: Use `toast.promise` to automatically show loading, success, and error states for a single async operation.  

> ⚠️ *Note*: No persistence; toasts disappear on app reload.  

---

## 24. Performance Optimizations  
### What it is  
A set of best practices to keep the desktop app snappy.  

| Technique | Description |
|-----------|-------------|
| **Code‑splitting** | Lazy‑load heavy components (e.g., campaign list) with `React.lazy`. |
| **Memoization** | `React.memo` and `useMemo` prevent unnecessary re‑renders of pure UI. |
| **Virtualisation** | Use `react-window` for long lead lists to render only visible rows. |
| **Debounced API Calls** | Throttle search input to avoid flooding the back‑end. |
| **Web Workers** | Offload heavy crypto icon calculations to a worker thread. |

> 💡 *Tip*: Profile with Chrome DevTools’ Performance tab to spot layout thrashing.  

> ⚠️ *Note*: No server‑side rendering; all rendering happens client‑side.  

---

## 1. Full Technology Stack  

| Layer | Technology | Role |
|-------|------------|------|
| **Presentation** | React (functional components) | UI rendering, component lifecycle via hooks |
| **Styling** | Tailwind CSS (utility‑first) | Rapid, composable layout & visual design |
| **Desktop Runtime** | Electron‑like container (exposes `win.*` & `quit()`) | Bridges web UI with native OS window controls |
| **State Management** | React hooks (`useState`, `useEffect`, `useRef`, `useCallback`) + LocalStorage (`SB_KEY`) | In‑memory UI state + persistent sidebar preferences |
| **API Layer** | Global `api` object (`get`, `post`) | Abstracted HTTP communication with backend services |
| **Clipboard** | `Navigator.clipboard` (fallback to `document.execCommand`) | Secure copy‑to‑clipboard for licence keys and other data |
| **QR Code Generation** | `QRCodeSVG` component | Render payment QR codes on‑the‑fly |
| **Favicon Retrieval** | Google S2 service (`https://www.google.com/s2/favicons?domain=`) | Dynamically fetch source logos for leads |
| **Iconography** | Inline SVG components | Scalable, theme‑aware icons (check, spinner, etc.) |
| **Backend Services** | Node.js server (Ethereum transaction verification, activation‑key issuance) | Business logic, cryptographic validation, key management |

---

## 2. Architecture Overview  

### How the pieces fit together  

```mermaid
flowchart TD
    subgraph DesktopShell[Electron‑like Shell]
        A[Window Controls<br/>win.toggleFullscreen, win.close, quit()] --> B[Renderer Process (React UI)]
    end

    subgraph UI[React Front‑End]
        B --> C[Custom Dropdown (Language Selector)]
        B --> D[Sidebar (state persisted via SB_KEY)]
        B --> E[Licence Component<br/>copy‑to‑clipboard, spinner]
        B --> F[QRCodeSVG Generator]
        B --> G[Icon & SVG Library]
    end

    subgraph Services[Backend Services]
        H[API Server] --> I[Ethereum Tx Verifier]
        H --> J[Activation‑Key Issuer]
    end

    B -->|api.get / api.post| H
    C -->|render prop| Trigger[Trigger Element]
    Trigger -->|onClick| C
    E -->|navigator.clipboard| Clipboard[System Clipboard]
    F -->|QR data| QRImage[SVG QR Code]
    D -->|localStorage| Persist[SB_KEY]
    style DesktopShell fill:#f0f8ff,stroke:#333,stroke-width:2px
    style UI fill:#e6ffe6,stroke:#333,stroke-width:2px
    style Services fill:#fff0f5,stroke:#333,stroke-width:2px
```

---

## 3. Platforms & Packaging  

| Platform | Packaging Method | Distribution |
|----------|------------------|--------------|
| **Windows** | Electron‑based installer (`.exe`) | Self‑contained installer downloadable from the website |
| **macOS** | Electron‑based bundle (`.dmg`) | Signed and notarized package for easy drag‑and‑drop install |

> 💡 **Tip** – Because the app runs in an Electron‑like environment, the same codebase (HTML, CSS, JS) is reused across both OSes, reducing maintenance overhead.

---

## 4. Integrations  

| Integration | Purpose | Implementation Detail |
|-------------|---------|-----------------------|
| **Google S2 Favicons** | Show source logo next to each lead | Simple `img` tag with URL `https://www.google.com/s2/favicons?domain={domain}` |
| **Ethereum Network** | Verify payment transactions before issuing activation keys | Backend Node.js service calls public RPC endpoints; UI polls via `api.get` |
| **Clipboard API** | Enable one‑click copy of licence keys | `navigator.clipboard.writeText()` with fallback to `document.execCommand('copy')` |
| **QR Code Service** | Generate payment QR codes on demand | `QRCodeSVG` React component receives payment URI as prop |

---

## 5. Deployment Workflow  

1. **Code Commit** – Developers push changes to the main Git branch.  
2. **CI Build** – A CI pipeline runs `npm run build` to produce a production‑ready bundle.  
3. **Electron Packaging** – The bundle is fed to the Electron packager for Windows (`.exe`) and macOS (`.dmg`).  
4. **Code Signing** – Platform‑specific signing (Windows Authenticode, macOS notarization) is applied.  
5. **Release Upload** – Signed installers are uploaded to the download server and linked from the product website.  

> ⚠️ **Note** – Because the product is closed source, the distribution channel is limited to authenticated users who have purchased a licence.

---

## 6. Security Highlights  

| Area | Measure | Why it matters |
|------|---------|----------------|
| **API Communication** | Central `api` object uses HTTPS for all `get`/`post` calls | Prevents man‑in‑the‑middle interception of lead data and activation keys |
| **Ethereum Verification** | Backend validates transaction hashes against the blockchain before key issuance | Guarantees that only paid users receive activation keys |
| **Clipboard Handling** | Uses the modern `navigator.clipboard` API (user‑initiated) with a safe fallback | Reduces risk of silent data exfiltration |
| **Local Storage** | Only non‑sensitive UI preferences (`SB_KEY`) are stored client‑side | Limits exposure of any credential material |
| **Window Controls** | Exposes only `toggleFullscreen`, `close`, and `quit` – no arbitrary OS commands | Keeps the desktop runtime sandboxed from the host OS |

> 💡 **Tip** – All UI actions that trigger native APIs (e.g., fullscreen toggle) are wrapped in explicit functions, making the surface area for potential misuse easy to audit.

---

## 8. Example Use‑Case Flow (Mermaid)  

### Adding a New Lead to a Campaign  

```mermaid
sequenceDiagram
    participant UI as React UI
    participant API as Backend API
    participant DB as Lead Database

    UI->>UI: User clicks “Add Lead” → opens custom Dropdown
    UI->>UI: Dropdown renders trigger via render prop
    UI->>UI: User selects language (closes menu via close fn)
    UI->>API: POST /leads {email, name, source}
    API->>DB: INSERT new lead
    DB-->>API: Confirmation + leadId
    API-->>UI: Response (leadId, status)
    UI->>UI: Update campaign state, persist sidebar (SB_KEY)
    UI->>UI: Show toast “Lead added” (Toast Notification component)
```

> ⚠️ **Note** – The dropdown’s close function is called **after** the language is selected to ensure the menu collapses cleanly, avoiding stray focus traps.

---

## 9. Performance Optimizations  

| Technique | Description |
|-----------|-------------|
| **Memoized Callbacks** (`useCallback`) | Prevents unnecessary re‑creation of event handlers for dropdown and clipboard actions. |
| **Lazy Loading SVG Icons** | Icons are imported as React components only when needed, reducing initial bundle size. |
| **Selective Re‑renders** (`useRef` for DOM nodes) | Direct DOM manipulation (e.g., focusing the dropdown trigger) avoids costly React updates. |
| **CSS Utility Classes** | Tailwind generates only the classes used, keeping the final CSS payload minimal. |
| **API Debouncing** | Frequent status checks (e.g., transaction verification) are throttled on the client side. |

---


---

# Prospector — Mockup Kit

Below is a ready‑to‑paste mockup kit for the 6‑8 most critical screens of **Prospector**.  
Each screen includes:

1. **Title** – the screen name.  
2. **Device frame** – laptop, desktop window or phone.  
3. **Text wireframe** – ASCII layout in a code block.  
4. **UI elements** – concrete placeholder data, colors (hex), fonts, and Tailwind‑style classes.  
5. **Image generation prompt** – a concise English prompt that can be fed to any AI image generator (e.g., Midjourney, Stable Diffusion) to produce a high‑fidelity mockup.  

All data is fictional and strictly follows the facts provided.

---

## 1. Dashboard

| Item | Detail |
|------|--------|
| **Title** | Dashboard |
| **Device frame** | Desktop window (1366 × 768) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  Dashboard  |  •  •  •  |  User Menu |\n+-----------------------------------------------------+\n|  Sidebar   |  Main Panel  |  Stats Card  |\n|  (gradient) |  (cards)     |  (chart)     |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Top bar** – 3 checkboxes (Step 1, 2, 3) with `#38bdf8` border on active. <br>**Sidebar** – gradient from `#9945ff` to `#6366f1`, rounded `xl`, shadow `shadow-pop`. <br>**Stats cards** – 4 cards, each `bg-[#0b0b0d]`, `rounded-lg`, `shadow-sm`. <br>**Chart** – placeholder SVG, `stroke:#38bdf8`. <br>**Fonts** – `Plus Jakarta Sans`, 13 px base. <br>**Colors** – brand blue `#38bdf8`, accent `#4f46e5`, surface `#0b0b0d`. |
| **Image Prompt** | *“A dark‑mode desktop dashboard for a B2B lead prospecting app. Top bar with three checkboxes, a gradient sidebar (deep purple to cyan), four rounded stats cards with subtle shadows, a simple line chart in brand blue. Use Plus Jakarta Sans font, 13 px text, and a soft frosted‑glass effect on the sidebar. Color palette: #38bdf8, #4f46e5, #0b0b0d, #6366f1.”* |

---

## 2. Contacts List

| Item | Detail |
|------|--------|
| **Title** | Contacts |
| **Device frame** | Desktop window (1280 × 720) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  Contacts  |  Search  |  Add Btn |\n+-----------------------------------------------------+\n|  Table (scroll)  |  Pagination  |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Table rows** – 10 rows, each `bg-[#0b0b0d]`, `hover:bg-[#1ed760]`. <br>**Columns** – Name, Email, Company, Status. <br>**Status badge** – “(standard)” in `#149954`, “(deleted)” in `#e4312b`. <br>**Add button** – coin‑style, `bg-[#38bdf8]`, hover `translateY(-2px)`. <br>**Search input** – `bg-[#0b0b0d]`, placeholder “Search contacts…”. <br>**Fonts** – `Plus Jakarta Sans`. |
| **Image Prompt** | *“A dark‑mode contacts list screen for a B2B CRM. Table with 10 rows, rounded corners, subtle hover effect. Status badges in green and red. Search bar at top, add button with brand blue. Use Plus Jakarta Sans, 13 px text, and a frosted‑glass sidebar.”* |

---

## 3. Campaign Detail

| Item | Detail |
|------|--------|
| **Title** | Campaign Detail |
| **Device frame** | Desktop window (1440 × 900) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  Campaign Detail  |  Edit  |  Delete |\n+-----------------------------------------------------+\n|  Header (title, dates)  |  Stats panel  |\n|  Email template preview  |  Contact list  |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Header** – “Spring Outreach 2026”, dates “Jan 1 – Jan 31”. <br>**Stats panel** – 3 cards: Sent (1200), Opened (650), Clicked (300). <br>**Email preview** – 200 px tall, `bg-[#0b0b0d]`, rounded `lg`. <br>**Contact list** – 5 rows, each `bg-[#0b0b0d]`, status “(selection)”. <br>**Buttons** – Edit (`#4f46e5`), Delete (`#e4312b`). <br>**Colors** – brand blue `#38bdf8`, accent `#4f46e5`, surface `#0b0b0d`. |
| **Image Prompt** | *“A dark‑mode campaign detail screen. Header with title and dates, three stats cards, an email preview area, and a small contact list. Buttons for Edit and Delete in brand blue and red. Use Plus Jakarta Sans, 13 px text, and a subtle frosted‑glass sidebar.”* |

---

## 4. Call Campaigns

| Item | Detail |
|------|--------|
| **Title** | Call Campaigns |
| **Device frame** | Desktop window (1366 × 768) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  Call Campaigns  |  New Campaign |\n+-----------------------------------------------------+\n|  Table (campaigns)  |  Pagination  |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Table rows** – 8 rows, each `bg-[#0b0b0d]`, hover `bg-[#1ed760]`. <br>**Columns** – Name, Calls Made, Success Rate, Status. <br>**Status badge** – “(standard)” in green, “(deleted)” in red. <br>**New Campaign button** – `bg-[#38bdf8]`, hover `translateY(-2px)`. <br>**Fonts** – `Plus Jakarta Sans`. |
| **Image Prompt** | *“A dark‑mode call campaigns screen. Table with 8 rows, status badges in green/red, new campaign button in brand blue. Use Plus Jakarta Sans, 13 px text, and a frosted‑glass sidebar.”* |

---

## 5. Settings

| Item | Detail |
|------|--------|
| **Title** | Settings |
| **Device frame** | Desktop window (1280 × 720) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  Settings  |  Save  |\n+-----------------------------------------------------+\n|  General tab  |  API Keys  |\n|  Notifications  |  Integrations |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Tabs** – General, API Keys, Notifications, Integrations. <br>**Switches** – Enable Email Verification (`#149954`), Dark Mode (`#e4312b`). <br>**Text inputs** – API key placeholder “xxxxxxxx‑xxxx‑xxxx‑xxxx‑xxxxxxxxxxxx”. <br>**Save button** – `bg-[#38bdf8]`, hover `translateY(-2px)`. <br>**Fonts** – `Plus Jakarta Sans`. |
| **Image Prompt** | *“A dark‑mode settings screen with tabs, switches, and text inputs. Switches in green and red. Save button in brand blue. Use Plus Jakarta Sans, 13 px text, and a frosted‑glass sidebar.”* |

---

## 6. About

| Item | Detail |
|------|--------|
| **Title** | About |
| **Device frame** | Desktop window (1024 × 768) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  About  |\n+-----------------------------------------------------+\n|  Logo (gradient circles)  |  Version 1.0.0 |\n|  Team credits  |  Contact info |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Gradient circles** – animated floating, `bg-brand/20` and `bg-info/20`, blur filter. <br>**Version** – “1.0.0” in `#38bdf8`. <br>**Team credits** – “Developed by Prospector Team”. <br>**Contact** – email “support@prospector.io”. <br>**Fonts** – `Plus Jakarta Sans`. |
| **Image Prompt** | *“A dark‑mode about screen with animated floating gradient circles, brand blue text, and contact info. Use Plus Jakarta Sans, 13 px text, and a frosted‑glass sidebar.”* |

---

## 7. Admin

| Item | Detail |
|------|--------|
| **Title** | Admin |
| **Device frame** | Desktop window (1366 × 768) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  Admin  |  Users  |\n+-----------------------------------------------------+\n|  User list (table)  |  Add User  |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Table rows** – 5 users, each `bg-[#0b0b0d]`, hover `bg-[#1ed760]`. <br>**Columns** – Name, Role, Status. <br>**Status badge** – “(standard)” in green, “(deleted)” in red. <br>**Add User button** – `bg-[#38bdf8]`, hover `translateY(-2px)`. <br>**Fonts** – `Plus Jakarta Sans`. |
| **Image Prompt** | *“A dark‑mode admin screen with a user list table, status badges, and an add user button in brand blue. Use Plus Jakarta Sans, 13 px text, and a frosted‑glass sidebar.”* |

---

## 8. Call Campaign Detail

| Item | Detail |
|------|--------|
| **Title** | Call Campaign Detail |
| **Device frame** | Desktop window (1440 × 900) |
| **Wireframe** | ```text\n+-----------------------------------------------------+\n|  •  •  •  |  Call Campaign Detail  |  Edit  |\n+-----------------------------------------------------+\n|  Header (name, dates)  |  Stats panel  |\n|  Call log preview  |  Contact list  |\n+-----------------------------------------------------+\n``` |
| **UI Elements** | **Header** – “Winter Outreach 2026”, dates “Feb 1 – Feb 28”. <br>**Stats panel** – Calls Made (800), Success Rate (45%). <br>**Call log preview** – 200 px tall, `bg-[#0b0b0d]`, rounded `lg`. <br>**Contact list** – 4 rows, status “(selection)”. <br>**Edit button** – `bg-[#4f46e5]`. <br>**Colors** – brand blue `#38bdf8`, accent `#4f46e5`, surface `#0b0b0d`. |
| **Image Prompt** | *“A dark‑mode call campaign detail screen. Header with name and dates, stats cards, call log preview, and a small contact list. Edit button in indigo. Use Plus Jakarta Sans, 13 px text, and a frosted‑glass sidebar.”* |

---

## How to Place These Mockups in a Dark Bento‑Style Portfolio

| Card Size | Screen | Placement Tips |
|-----------|--------|----------------|
| **Large (2×2 grid)** | Dashboard, Contacts, Campaign Detail, Call Campaign Detail | Use for flagship screens; center on the page. |
| **Medium (1×2 grid)** | Call Campaigns, Settings, About | Pair horizontally for balanced layout. |
| **Small (1×1)** | Admin, Admin (duplicate) | Use as supporting tiles or for quick navigation. |

**Steps**

1. **Create a dark background** (`#0b0b0d`) for the portfolio page.  
2. **Use a 12‑column grid** with 8 px gutters.  
3. **Place large cards** spanning 4 columns each, with a 16 px margin.  
4. **Stack medium cards** side‑by‑side, each 6 columns wide.  
5. **Add small cards** in the remaining space, 4 columns each.  
6. **Add subtle drop shadows** (`shadow-pop`) to each card for depth.  
7. **Include a small header** with the project title in `Plus Jakarta Sans`, 20 px, `#38bdf8`.  
8. **Add a footer** with copyright in muted gray (`#9aa0a6`).  

This layout keeps the portfolio clean, emphasizes the most important screens, and showcases the modern, dark‑theme aesthetic of Prospector.


---

# Prospector — Portfolio Card  

## 1. Product name & tagline  
**Prospector** – *Turn leads into conversations*  

## 2. One‑sentence pitch  
A dark‑mode desktop app that discovers, verifies, emails and tracks B2B leads—all in one place.  

## 3. 60‑word description  
Prospector is a Windows‑ and macOS‑native desktop solution for sales and marketing teams. It blends lead discovery, real‑time email verification, AI‑assisted cold‑email drafting, and a lightweight CRM. Users import lists, run multi‑source searches, schedule campaigns, and watch replies and appointments surface automatically, all inside a sleek, frosted‑glass UI.  

## 4. Key feature bullets  

- Multi‑source lead discovery & verification  
- AI‑generated email drafts with placeholders  
- Integrated cold‑email sequencing & mailbox sync  
- Real‑time campaign dashboard & kanban view  
- Built‑in AI reply handling & meeting scheduling  
- Centralised CRM with activity, blacklist & admin modules  

## 5. Platform badges  

| Windows | macOS |
|:------:|:-----:|
| ![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white) | ![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white) |

## 6. Technology chips  

- **Tauri** (desktop packaging)  
- **Docker** (containerised backend)  
- **Server‑side API**  
- **Tailwind‑style UI**  
- **AI Assist** (LLM integration)  

## 7. Hero visual ideas  

| Device frame | Screen to showcase | Why it works |
|--------------|-------------------|--------------|
| macOS laptop (dark theme) | **Campaign Detail** – kanban board with live metrics | Highlights the core workflow and UI depth (shadows, frosted glass) |
| Windows desktop (full‑screen) | **Call Campaign Detail** – AI‑driven call list & real‑time status | Demonstrates the Callcenter module and AI assistance |
| Tablet mock‑up (portrait) | **Contacts** – searchable list with verification badges | Shows the verification engine and sleek responsive layout |

## 8. Short case study  

**Problem**  
Sales teams waste hours juggling separate tools for lead discovery, email verification, outreach, and tracking, leading to data silos and missed opportunities.  

**Solution**  
Prospector consolidates every step into a single desktop app. Users import a CSV, run a verification job, craft AI‑enhanced email sequences, and monitor engagement from the same window.  

**Key Features**  

| Feature | What it does |
|---------|--------------|
| **Account & Admin modules** | Centralised user & permission management |
| **Ai Assist & Call Ai** | Generates drafts, auto‑replies, and suggests meeting slots |
| **Blacklist** | Prevents outreach to opted‑out contacts |
| **Campaigns & Call Campaigns** | Drag‑and‑drop kanban, schedule, and track performance |
| **Activity log** | Real‑time audit of sends, opens, replies |
| **App Settings** | Theme, mailbox connections, hub sharing |

**Stack**  

- Front‑end: Tauri‑wrapped UI built with Tailwind utilities, Plus Jakarta Sans, modern sans‑serif stack.  
- Back‑end: Containerised API (Docker) handling verification, email dispatch, AI services.  
- Data: Local SQLite store accessed via the “About” screen’s data‑dir button.  

> 💡 **Tip** – Use the command palette to launch verification jobs instantly after CSV import.  

> ⚠️ **Note** – All outbound emails are sent through a mailbox linked via the “⋯” menu; ensure the mailbox is verified before scheduling campaigns.  

## 9. Brand colours  

| Role | Hex |
|------|-----|
| Primary accent | `#38bdf8` |
| Secondary accent | `#4f46e5` |
| Dark surface / text | `#0b0b0d` |
| Highlight / interactive | `#6366f1` |
| Supporting accent | `#f7931a` |
| Success / call‑to‑action | `#149954` |
| Error / alert | `#e4312b` |
| Success (alternative) | `#1ed760` |
| Misc accent | `#9945ff` |

These colours drive the gradient headers, button hover states, and the overall dark‑mode friendly aesthetic.
