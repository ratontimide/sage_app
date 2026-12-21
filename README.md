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
