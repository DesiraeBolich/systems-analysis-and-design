# Data Flow Modeling

Redrawn from the collaborative DFD assignment for Hudson Kayak Adventures. The diagram represents logical information flows rather than network connections or a deployed system.

```mermaid
flowchart LR
    C[Customers]
    P1("1. Reservation Request")
    P2("2. Reserve a Kayak")
    P3("3. Process Payment")
    D1[("D1: Reservation and Kayak Availability")]
    D2[("D2: Accounting Records")]
    M[Marina]
    C -->|Reservation Made| P1
    P1 -->|Kayak Reserved| D1
    D1 -->|Existing Reservations| P1
    P1 -->|Validated Reservation| P2
    P2 -->|Kayak Reservation| D1
    D1 -->|Kayak Availability| P2
    P2 -->|Reservation Confirmation| C
    P2 -->|Availability Update| M
    M -->|Availability Confirmed| P2
    P2 -->|Payment Requested| P3
    C -->|Payment Made| P3
    P3 -->|Receipt| C
    P3 -->|Payment Record| D2
```

## Model components

- External entities: Customers and Marina.
- Processes: Reservation Request, Reserve a Kayak and Process Payment.
- Data stores: Reservation and Kayak Availability; Accounting Records.

The model illustrates reservation validation, availability coordination, customer confirmation and payment record handling.

## Attribution and limitations

This is a Mermaid adaptation of a group coursework diagram. It does not claim sole authorship of the original or imply that the modeled payment process was implemented. The original assignment's participant names are omitted for privacy.
