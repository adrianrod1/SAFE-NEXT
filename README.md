# SAFE — NEXT

![SAFE](assets/SAFE.png)

**NOTE:** SAFE NEXT is the next iteration of SAFE keeping it keeping it competitive to current market competition and trends 

**Description:** SAFE transforms business policies into testable, enforceable and independently verifiable rules for autonomous AI agents, without requiring businesses to replace their existing agent infrastructure.

**Secure Agentic Framework Enforcement**  
Status: proposed clean-sheet design | December 3, 2026

## 1. Product direction

1. **Mission:** Make autonomous business operations governed, testable and independently verifiable without requiring companies to build their own security infrastructure.
2. **Problem:** Tool permissions and prompts do not by themselves guarantee compliance with business rules, especially across multiple operations and changing state.
3. **Solution:** Compile business policies into reviewed executable constraints, enforce them at consequential operation boundaries, and verify their behavior through independent tests.
4. **Initial customers:** Small and midsize SaaS businesses and AI engineering teams deploying write-capable agents.
5. **Initial workflow:** Customer-service refunds and credits; this is a proposed validation wedge, not a permanent industry commitment.
6. **Positioning:** Complement MCP, OAuth, Composio, Microsoft and existing policy engines rather than replace them.
7. **Differentiation hypothesis:** A traceable policy-to-test-to-enforcement lifecycle, portable across supported integrations, with accessible policy authoring and independently usable verification.
8. **Business model hypothesis:** Open-core SDK and reference runtime, with paid managed policy lifecycle, verification and administration. Validate willingness to pay before committing.
9. **Legacy:** Preserve the existing SAFE repository; use a separate repository (proposed `safe-next`). No existing code is modified.

## 2. Scope and non-goals

| Build first | Explicitly defer |
|---|---|
| Policy ingestion and structured authoring | Universal connector marketplace |
| Human-reviewed rule compilation | New identity provider or authentication protocol |
| Versioned policy artifacts and source traceability | General enterprise agent governance |
| Independent policy tests and regression reports | Arbitrary browser/computer-use enforcement |
| One protected write operation and stateful limits | Universal cross-provider transactions |
| Runtime decisions and execution evidence | Fully autonomous policy generation/deployment |

## 3. Architecture: logical components

```mermaid
flowchart TB
  subgraph CP[Control plane]
    B[Business owner / reviewer] --> UI[Policy Studio]
    DOC[Policy documents and SOPs] --> C[Policy Compiler]
    UI --> C
    C --> IR[Typed rule IR and source references]
    CAP[Capability schema and trusted fact mappings] --> C
    IR --> T[SAFE Verify: static checks and scenario tests]
    T --> R{Human review and approval}
    R -->|Revise| UI
    R -->|Approve| P[Versioned policy registry]
  end
  subgraph DP[Data plane]
    A[External AI agent] --> G[SAFE enforcement gateway / provider middleware]
    G --> E[Deterministic policy evaluator]
    E --> S[(Authoritative facts and atomic reservations)]
    E --> H[Approval service]
    G --> X[Protected action adapter]
    X --> V[Business API / system of record]
    G --> L[(Execution evidence and audit log)]
    V --> L
  end
  P -->|Approved immutable policy version| E
  CAP --> G
  L --> T
```

**Trust boundary:** The model and its arguments are untrusted. The protected API must reject bypass paths for the governed operation; the gateway or provider middleware must mediate every relevant write. Identity, facts and approval evidence are validated independently of model output. SAFE cannot enforce operations it cannot observe or control.

## 4. Policy compilation lifecycle

```mermaid
flowchart TD
  D[Source policy and capability schema] --> X[LLM-assisted rule extraction]
  X --> N[Normalize units, thresholds, scope and exceptions]
  N --> M{All required facts and effects mapped?}
  M -->|No| Q[Ask business owner / mark unsupported]
  Q --> N
  M -->|Yes| I[Typed policy intermediate representation]
  I --> S[Schema, conflict and feasibility checks]
  S -->|Errors| Q
  S -->|Pass| T[Generate boundary and adversarial tests]
  T --> V[Run tests against reference evaluator]
  V -->|Failure| Q
  V -->|Pass| H{Reviewer confirms source meaning and tests}
  H -->|Reject| Q
  H -->|Approve| P[Publish immutable version with digest]
  P --> A[Activate policy for protected workflow]
  A --> U[New source revision or regression]
  U --> D
```

The compiler proposes rules; it does not establish the correctness of their interpretation. Unmapped facts, ambiguous requirements and unsupported effects block activation for the affected operation. Tests generated from the same extraction can share its errors, so independently authored cases and business-owner review are required.

## 5. Runtime sequence: refund example

```mermaid
sequenceDiagram
  participant A as AI agent
  participant G as SAFE gateway
  participant I as Identity verifier
  participant P as Policy evaluator
  participant S as Trusted state / reservations
  participant H as Approval service
  participant B as Refund API
  participant L as Evidence store
  A->>G: Refund request + idempotency key
  G->>I: Verify caller and delegated authority
  I-->>G: Verified principal or reject
  G->>P: Evaluate typed action and active policy version
  P->>S: Read authoritative order facts and monthly total
  S-->>P: Facts + state version
  alt Prohibited or required facts unavailable
    P-->>G: Deny / error
    G->>L: Record decision
    G-->>A: Denial with reason code
  else Manager approval required
    P-->>G: Approval required
    G->>H: Request approval bound to exact action and policy
    G-->>A: Pending approval; resubmit with reference
  else Eligible and approval satisfied if needed
    P->>S: Atomically check and reserve refund budget
    S-->>P: Reservation or conflict
    alt Reservation successful
      P-->>G: Authorized + reservation
      G->>B: Execute using restricted credential and idempotency key
      alt Confirmed success
        B-->>G: Provider transaction ID
        G->>S: Commit reservation
        G->>L: Record decision and confirmed effect
        G-->>A: Success
      else Confirmed failure
        B-->>G: Failure
        G->>S: Release reservation
        G->>L: Record failure
        G-->>A: Failure
      else Unknown outcome / timeout
        G->>S: Retain reservation pending reconciliation
        G->>L: Record unknown outcome
        G-->>A: Pending reconciliation; no blind retry
      end
    else Reservation rejected
      P-->>G: Deny or reevaluate changed state
      G-->>A: Not executed
    end
  end
```

On resubmission, verify approval authenticity, expiry, action binding and policy applicability; re-evaluate all mutable conditions. Policy checks, reservation and provider calls are not one distributed ACID transaction. Reconciliation and provider idempotency are essential; exactly-once effects are not guaranteed by SAFE alone.

## 6. Independent verification architecture

```mermaid
flowchart LR
  P[Approved policy / expected outcomes] --> V[SAFE Verify runner]
  T[Human-authored and generated tests] --> V
  F[Fixtures and authoritative state snapshots] --> V
  V --> E[Reference evaluator]
  V --> S[Sandboxed target agent and tool gateway]
  E --> C[Compare decisions and observed effects]
  S --> C
  C --> R[Evidence report and counterexamples]
  R --> G{Regression gate}
  G -->|Pass| D[Eligible for reviewed deployment]
  G -->|Fail| B[Block release and investigate]
```

Verification can be adopted before enforcement. Test only authorized sandbox environments; production traces may be replayed with sanitized data and no side effects. Passing tests demonstrates coverage of tested scenarios, not universal safety. Independent expectations and observed downstream effects reduce common-mode errors.

## 7. Example policy artifact (illustrative YAML, not final schema)

```yaml
policy_id: refunds
version: 1
capability: refund.create
currency: USD
rules:
  - id: refund-window
    require: order.age_days <= 30
  - id: original-method
    require: request.payment_method_id == order.original_payment_method_id
  - id: monthly-cap
    require: customer.monthly_refunded_cents + request.amount_cents <= 50000
    atomic_reservation: customer_monthly_refund_budget
  - id: manager-approval
    when: request.amount_cents > 20000
    require_approval: manager
on_missing_required_fact: deny
on_unsupported_effect: deny
```

All amounts use integer cents. Calendar boundaries, time zone, customer identity, prior refunds, pending reservations, valid order status and remaining refundable amount must be explicitly defined and sourced. The example omits full baseline checks for brevity and is not deployable. No arbitrary expression evaluation should be exposed; use a typed, bounded rule representation.

## 8. Core contracts and decisions

- **Capability contract:** action ID, parameter schema, trusted fact sources, declared effects, idempotency/reconciliation support and enforcement location.
- **Policy artifact:** identity, immutable version, rules, source references, reviewer, approval and digest.
- **Decision:** allow, deny, approval required or indeterminate; indeterminate blocks consequential execution. Include reason codes and policy version.
- **Execution evidence:** request identity, verified principal, action fingerprint, rule outcomes, reservation reference, provider result and correlation ID. Redact secrets and minimize personal data.
- **Test case:** initial state, action, expected decision, expected effects and final state.
- **Precedence:** baseline authorization AND provider policy AND applicable business/user constraints; no approval overrides hard denial unless explicitly modeled as a reviewed exception.

## 9. Proposed MVP and exit criteria

| Stage | Deliverable | Exit criterion |
|---|---|---|
| 0 | Competitor and customer validation | Identify recurring pain and at least one prospective pilot; benchmark existing alternatives |
| 1 | Capability schema and typed policy IR | Express refund rules without arbitrary code; reject unsupported constructs |
| 2 | Deterministic evaluator and tests | Boundary, missing-fact, conflict and approval tests pass |
| 3 | Independent verification runner | Detect seeded violations and report reproducible counterexamples |
| 4 | Protected mock refund API | Demonstrate mandatory mediation, idempotency, state reservation and reconciliation |
| 5 | Assisted compiler and review workflow | Trace every activated rule to reviewed source; block ambiguity |
| 6 | Pilot and second adapter | Demonstrate policy portability where equivalent facts/effects exist; measure onboarding effort and overhead |

### Required demonstration cases

- $150 refund with $100 already refunded, eligible order and original payment method: allow if baseline checks pass.
- $250 refund with no manager approval: approval required.
- $150 refund with $400 already refunded: deny.
- Two concurrent $300 refunds sharing a $500 remaining budget: at most one reservation succeeds.
- Missing order date or untrusted manager claim: do not execute.
- Duplicate request or unknown provider outcome: no blind repeat; reconcile.
- Agent attempts direct API bypass: protected provider rejects the call.
- Policy revision changes a threshold: regression suite detects affected cases before activation.

## 10. Competitive validation and go/no-go

- Compare against Microsoft, Composio, Permit.io, Zenity and policy engines such as OPA/Cedar; evaluate actual workflows rather than marketing checklists.
- Benchmark time to author/review policy, traceability, detection of seeded violations, integration effort, enforcement overhead and portability limitations.
- Interview prospective users about existing costs and unmet needs; validate willingness to pilot and pay.
- **Go:** a recurring paid problem, a measurable advantage against realistic alternatives, and at least one credible pilot.
- **Pivot/stop:** equivalent existing tools solve the workflow with comparable effort, no enforceable integration boundary exists, or customers do not value the difference.

## 11. Open design decisions

Policy DSL versus existing engine backend; initial language and deployment model; identity integration; fact freshness and transactional boundaries; approval UX; data retention; licensing; pricing; first pilot industry. No technology stack or patent novelty is assumed. The proposed architecture is not a validated security guarantee or confirmed market gap.
