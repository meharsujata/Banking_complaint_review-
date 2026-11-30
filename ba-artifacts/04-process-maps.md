# As-Is and To-Be Process Maps

**Project** — Banking Fees and Interest Complaints Analysis

## As-Is — Current Complaint Handling

Frontline staff can see basic charge details and already save the information they gather before referring a case. The specialist team reviews referred cases and communicates directly with the customer.

```mermaid
flowchart TD
    A["Customer questions a fee or interest charge"] --> B["Frontline checks available charge details"]
    B --> C{"Can frontline answer the concern?"}
    C -->|Yes| D["Frontline explains the charge to the customer"]
    C -->|No| E["Frontline saves case details and refers the complaint"]
    E --> F["Specialist reviews the case"]
    F --> G{"Need more information from the customer?"}
    G -->|Yes| H["Specialist contacts the customer directly"]
    H -->|Information received| F
    G -->|No| I["Specialist communicates the outcome"]
```

The concern raised in this case study is that some referred cases may exceed their expected resolution time during specialist review. Internal case timestamps would help identify where time is spent.

## To-Be — Proposed Specialist Review Queue

The proposed queue shows each open case's owner, status, and resolution due time. It flags cases approaching or past the deadline so the specialist team lead can review priorities.

```mermaid
flowchart TD
    A["Specialist receives the documented referral"] --> B["Queue shows owner, status and due time"]
    B --> C["Specialist reviews the case"]
    C --> D{"Need more information from the customer?"}
    D -->|Yes| E["Specialist contacts the customer directly"]
    E -->|Information received| C
    D -->|No| F["Specialist communicates the outcome and records resolution"]
    F --> G["Resolved case leaves the open queue"]
    B --> H["Monitor due time while the case is open"]
    H -->|Due soon or overdue| I["Flag case for specialist team lead"]
```

The team still needs to agree when a case counts as due soon and how time spent waiting for customer information affects the deadline.

**Related requirements** — BR-04, FR-05, FR-06.
