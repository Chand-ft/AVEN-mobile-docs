# AVEN Mobile App — User Journey Flowchart

**Prepared for:** Arthur van Zyl, Solutions Architect
**Date:** 31/03/2026

---

## Complete App Flow

```mermaid
flowchart TD
    START([Consumer opens app]) --> HAS_TOKEN{Device registered?}

    %% ── Registration ──
    HAS_TOKEN -->|No| WELCOME[Welcome Screen<br/><i>Your identity. Your control.</i>]
    WELCOME --> BANK_LINK[Link Your Bank<br/><i>Enter mobile number or scan QR</i>]
    BANK_LINK --> PASSKEY[Create Passkey<br/><i>EC P-256 key pair generated on device</i>]
    PASSKEY --> BIOMETRIC{Biometric / PIN<br/>confirmation}
    BIOMETRIC -->|Confirmed| REG_API[Register device with AVEN backend<br/><i>Public key sent, private key stays on device</i>]
    REG_API --> READY[You're All Set<br/><i>Device registered, passkey active</i>]
    READY --> HOME

    %% ── Main Experience ──
    HAS_TOKEN -->|Yes| HOME[Home Screen<br/><i>Pending engagement requests</i>]
    HOME --> POLL{New engagement<br/>request?}
    POLL -->|No| IDLE[All Clear<br/><i>Polls every 5 seconds</i>]
    IDLE --> POLL
    POLL -->|Yes| CARD[Engagement Card<br/><i>Purpose, channel, time</i>]
    CARD --> APPROVAL[Authentication Request<br/><i>Full details + countdown timer</i>]

    %% ── Decision ──
    APPROVAL --> EXPIRED{Timer expired?}
    EXPIRED -->|Yes| EXPIRED_STATE[Request Expired<br/><i>No action possible</i>]
    EXPIRED_STATE --> HISTORY

    EXPIRED -->|No| DECISION{Consumer decision}
    DECISION -->|Hold to approve<br/>3 seconds| APPROVE_API[Sign with passkey<br/><i>Cryptographic assertion sent to backend</i>]
    APPROVE_API --> PERMIT[Permit Issued<br/><i>Institution granted access</i>]
    PERMIT --> APPROVED_SCREEN[Approved ✓<br/><i>Green confetti overlay</i>]
    APPROVED_SCREEN --> HISTORY

    DECISION -->|Hold to decline<br/>3 seconds| DECLINE_API[Decline sent to backend]
    DECLINE_API --> DENIED[Consent Denied<br/><i>Institution cannot proceed</i>]
    DENIED --> DECLINED_SCREEN[Declined ✗<br/><i>Red confirmation overlay</i>]
    DECLINED_SCREEN --> HISTORY

    %% ── History ──
    HISTORY[History Screen<br/><i>All engagements with state filters</i>]
    HISTORY --> DETAIL[Engagement Detail<br/><i>Purpose, agent, timeline, evidence</i>]
    DETAIL --> PDF[Export as PDF<br/><i>Portable consent record</i>]
    DETAIL --> SEARCH_DETAIL[Search within engagement]

    %% ── Styling ──
    classDef green fill:#22c55e,color:#fff,stroke:#16a34a
    classDef red fill:#ef4444,color:#fff,stroke:#dc2626
    classDef blue fill:#6366f1,color:#fff,stroke:#4f46e5
    classDef grey fill:#f1f5f9,color:#1e293b,stroke:#cbd5e1

    class APPROVED_SCREEN,PERMIT green
    class DECLINED_SCREEN,DENIED red
    class REG_API,APPROVE_API,DECLINE_API blue
    class IDLE,EXPIRED_STATE grey
```

---

## Engagement State Machine

```mermaid
stateDiagram-v2
    [*] --> requested : Institution creates engagement
    requested --> challenged : Consumer's device notified
    challenged --> granted : Consumer approves (hold 3s)
    challenged --> denied : Consumer declines (hold 3s)
    challenged --> expired : TTL exceeded
    challenged --> cancelled : Institution cancels
    granted --> permit_issued : Cryptographic permit generated
    permit_issued --> session_started : Institution begins engagement
    session_started --> session_ended : Engagement completes
    session_started --> revoked : Consumer revokes mid-session

    note right of permit_issued
        Permit JWT issued to institution
        Contains: engagement_id, tenant_id,
        customer_ref, purpose, expiry
        Signed by AVEN trust plane
    end note

    note right of denied
        Institution cannot proceed
        Evidence recorded in ledger
    end note
```

---

## Registration Flow (Detailed)

```mermaid
sequenceDiagram
    participant C as Consumer
    participant App as AVEN App
    participant SE as Secure Enclave
    participant API as AVEN Backend

    C->>App: Open app (first time)
    App->>C: Welcome screen

    C->>App: Tap "Get Started"
    App->>C: Bank link screen

    C->>App: Enter mobile number
    App->>C: Passkey setup screen

    C->>App: Tap "Create Passkey"
    App->>SE: Generate EC P-256 key pair
    SE-->>App: credential_id + public_key
    Note over SE: Private key stays<br/>in Secure Enclave

    App->>API: POST /v1/mobile/devices<br/>{customer_ref, platform, passkey_public_key}
    API-->>App: {device_id, device_token}
    Note over API: Public key stored<br/>Device JWT issued

    App->>C: "You're all set"
    App->>C: Home screen (ready for engagements)
```

---

## Engagement Approval Flow (Detailed)

```mermaid
sequenceDiagram
    participant Bank as Bank Agent System
    participant API as AVEN Backend
    participant App as AVEN App
    participant C as Consumer
    participant SE as Secure Enclave

    Bank->>API: POST /v1/engagements<br/>{customer_ref, purpose, channel, ttl}
    API-->>Bank: {engagement_id, reference_code, state: requested}
    API->>API: State: requested → challenged

    loop Every 5 seconds
        App->>API: GET /v1/mobile/engagements
        API-->>App: [{state: challenged, purpose, agent, ttl}]
    end

    App->>C: Engagement card appears on Home

    C->>App: Tap engagement card
    App->>C: Authentication Request screen<br/>(agent, purpose, channel, countdown)

    alt Consumer approves
        C->>App: Hold "Approve" for 3 seconds
        App->>SE: Sign challenge with private key
        SE-->>App: {authenticator_data, client_data_json, signature}
        App->>API: POST /v1/mobile/engagements/:id/approve<br/>{passkey_assertion}
        API->>API: Verify signature against stored public key
        API->>API: State: challenged → granted → permit_issued
        API-->>App: {state: permit_issued, permit_jwt}
        App->>C: "Approved" (green confetti)
        API-->>Bank: Webhook: permit issued + permit JWT
        Note over Bank: Bank can now<br/>proceed with engagement
    else Consumer declines
        C->>App: Hold "Decline" for 3 seconds
        App->>API: POST /v1/mobile/engagements/:id/decline
        API->>API: State: challenged → denied
        API-->>App: {state: denied}
        App->>C: "Declined" (red screen)
        API-->>Bank: Webhook: consent denied
        Note over Bank: Bank cannot proceed
    else Timer expires
        App->>C: "Request expired"
        API->>API: State: challenged → expired
    end

    C->>App: View in History tab
    App->>C: Detail view + timeline + PDF export
```

---

## Key Security Properties

| Property                | Implementation                                                                |
| ----------------------- | ----------------------------------------------------------------------------- |
| **No passwords**        | EC P-256 passkey in Secure Enclave / TEE — biometric-gated                    |
| **Deliberate consent**  | 3-second hold-to-confirm with haptic feedback — prevents accidental approvals |
| **Cryptographic proof** | Every approval is a signed assertion — unforgeable evidence of consent        |
| **Consumer evidence**   | Full timeline + PDF export — the consumer owns their consent record           |
| **Time-bounded**        | Engagements expire after TTL — stale requests cannot be approved              |
| **Revocable**           | Consumer can revoke mid-session — control never fully transfers               |
