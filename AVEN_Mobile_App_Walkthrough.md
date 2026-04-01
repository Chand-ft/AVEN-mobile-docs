# AVEN Mobile App — Screen Walkthrough

**Prepared for:** Arthur van Zyl, Solutions Architect
**Date:** 31/03/2026
**Status:** Functional MVP on iOS Simulator — all core journeys working end-to-end

---

## What This Document Covers

This walkthrough shows every screen in the AVEN consumer mobile app as it exists today. The app implements the core AVEN concept: **reverse authentication** — institutions must earn cryptographic consent from the consumer before any engagement proceeds.

Three user journeys are covered:

1. **Registration** — first-time setup (screens 1–7)
2. **Engagement Approval** — approving a request from an institution (screens 8–16)
3. **Engagement Decline** — declining a request (screens 17–19)

---

## Journey 1: Registration

The consumer downloads the app and registers their device. This creates a cryptographic passkey that binds their identity to the device — no passwords, no OTPs.

### Screen 1 — Welcome

![Welcome](screenshots/01-welcome.png)

The consumer's first impression of AVEN. Three value propositions are presented:

- **Reverse authentication** — companies must get consent before contact
- **Passkey security** — the device itself is the key, no passwords stored
- **Full history** — every engagement request and decision is recorded

The consumer taps **Get Started** to begin registration.

### Screen 2 — Link Your Bank (Empty)

![Bank Link Empty](screenshots/02-bank-link-empty.png)

The consumer enters the mobile number their bank has on file. This links the device to the institution's records. A QR code option is available for in-branch registration.

### Screen 3 — Link Your Bank (Filled)

![Bank Link Filled](screenshots/03-bank-link-filled.png)

The 10-digit mobile number is entered with real-time validation (must start with 06, 07, or 08). The counter shows progress. The consumer taps **Continue**.

### Screen 4 — Passkey Setup

![Passkey Setup](screenshots/04-passkey-setup.png)

The app explains what a passkey is and why it matters:

- Private key never leaves the device
- No passwords stored on any server
- Protected by biometrics or device PIN

On a real device, tapping **Create Passkey** triggers Face ID / Touch ID. On the simulator, a software key pair is generated. Either way, the public key is sent to the AVEN backend and the private key stays on-device.

### Screen 5 — Registration Complete

![Registration Complete](screenshots/05-registration-complete.png)

Confirmation that the device is registered and the passkey is active. The consumer is told what to expect going forward:

- Notifications when a company wants to reach them
- Approve or decline each request
- Review engagement history at any time

### Screen 6 — Home (Empty State)

![Home Empty](screenshots/06-home-empty.png)

The main screen after registration. "All clear" means no pending engagement requests. The app polls the backend every 5 seconds — new requests appear automatically without pulling to refresh.

The app bar includes dark mode toggle and sign-out.

### Screen 7 — History (Empty State)

![History Empty](screenshots/07-history-empty.png)

The History tab before any engagements have occurred. Past requests will appear here once the consumer starts receiving them.

---

## Journey 2: Engagement Approval

A bank agent needs to speak with the consumer. The institution creates an engagement request through the AVEN API. The consumer's app receives it and the consumer decides whether to approve.

### Screen 8 — Pending Engagement

![Home Pending](screenshots/08-home-pending.png)

A new engagement request appears on the Home tab. The card shows:

- Purpose description (what the call is about)
- Channel (voice, app, messaging)
- Time since creation

The consumer taps to open the full request.

### Screen 9 — Authentication Request

![Approval Request](screenshots/09-approval-request.png)

The full engagement request with all details:

- **Agent identity** — who is requesting access (Agent Smith)
- **Purpose** — what the engagement is about (debit order query)
- **Reference code** — unique identifier (copyable)
- **Channel** — how the institution wants to engage (voice call)
- **Time remaining** — countdown before the request expires

Two actions available: **Approve** or **Decline**. Both require a deliberate 3-second hold to prevent accidental taps.

### Screen 10 — Hold to Approve

![Hold to Approve](screenshots/10-hold-to-approve.png)

The consumer holds the Approve button. A green fill animation progresses from centre outward over 3 seconds, with haptic feedback at 33%, 66%, and completion. This intentional friction prevents accidental approvals — a core security requirement.

### Screen 11 — Approved (Confetti)

![Approved Confetti](screenshots/11-approved-confetti.png)

The approval is confirmed with a full-screen green overlay and confetti animation. The institution has been granted access. A cryptographic permit token is issued to the institution's system — this is the proof of consent that AVEN provides.

The screen auto-dismisses after 3 seconds, or the consumer can tap to continue.

### Screen 12 — History with Filters

![History Filters](screenshots/12-history-with-filters.png)

After approving, the History tab shows the engagement with state filters:

- **All** — every engagement
- **Pending** — awaiting decision
- **Approved** — with count badge
- **Declined** — with count badge

Each entry shows the purpose, channel, time, and state icon (green tick for approved).

### Screen 13 — Engagement Detail (Collapsed)

![Detail Collapsed](screenshots/13-detail-collapsed.png)

Tapping an engagement in history opens the detail view. The status banner shows the current state (Permit Issued). Collapsible sections for Details and Timeline.

Bottom toolbar has **Search** (find text within the engagement) and **Save** (export as PDF).

### Screen 14 — Engagement Detail (Expanded)

![Detail Expanded](screenshots/14-detail-expanded.png)

Both sections expanded showing:

- **Details**: Agent name, purpose description, channel, reference code, creation time, decision
- **Timeline**: Chronological record of state transitions (requested → challenged → approved)

This is the consumer's evidence trail — cryptographically anchored proof of what was authorised and when.

### Screen 15 — PDF Export

![PDF Export](screenshots/15-pdf-export.png)

The consumer can export any engagement as a PDF document. The iOS share sheet offers Copy, Markup, Print, or Save to Files. This gives the consumer a portable record of their consent decisions.

### Screen 16 — Search

![Search](screenshots/16-search.png)

In-engagement search to find specific details within a long engagement record. The keyboard appears and the consumer can search through all fields.

---

## Journey 3: Engagement Decline

The consumer receives a request they don't want to approve. The decline flow mirrors the approval flow with the same deliberate-action safeguard.

### Screen 17 — Hold to Decline

![Hold to Decline](screenshots/17-hold-to-decline.png)

The consumer holds the Decline button. A red fill animation progresses over 3 seconds, same as approval but in red. The institution will be notified that consent was denied.

### Screen 18 — Declined

![Declined](screenshots/18-declined-screen.png)

Full-screen red confirmation. The request has been declined. The institution cannot proceed without consent — this is the core AVEN guarantee.

### Screen 19 — History (Mixed States)

![History Mixed](screenshots/19-history-mixed.png)

The History tab with multiple engagements in different states. Each state has a distinct icon and colour:

- Green tick — Approved
- Red X — Declined
- Orange flame — Expired (timed out)

The filter chips show counts for each state, making it easy to review decisions at a glance.

---

## What's Next

The mobile app's core journeys are complete and working end-to-end:

- Registration with passkey cryptography
- Real-time engagement polling
- Approve / decline with hold-to-confirm
- History with filtering, detail view, timeline, PDF export, search
- Dark mode, device supersession handling, recovery flow (feature-flagged)

Remaining work for production readiness:

- **Push notifications** — real-time alerts instead of polling (infrastructure ready, mobile integration pending)
- **Real device passkeys** — Secure Enclave (iOS) / TEE (Android) instead of software keys (platform channel stubs written)
- **App Store / Play Store submission** — TestFlight and internal testing distribution
