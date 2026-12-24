## Development Fund Proposal

### Proposal Information

| Field                     | Details                                                                                                                                                                                                                                                                       |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Author**                | André Dibé (CEO and Founder) and Arno Burnuk (CTO)                                                                                                                                                                                                                            |
| **Organization**          | Talwex Inc.                                                                                                                                                                                                                                                                   |
| **RFP**                   | [RFP 12 — RWA Standards](https://github.com/canton-foundation/canton-dev-fund/blob/main/2026-2028-strategic-roadmap.md#requests-for-proposals), area 2, Daml and Institutional RWA Workflow Standards: primarily item 7, also 3 and 4. No stated funding or duration maximum. |
| **Champion**              | Needs Champion                                                                                                                                                                                                                                                                |
| **Total Funding Request** | Up to **4,300,000 CC**: 4,000,000 core including adoption, plus 300,000 maintenance. Three separately electable options add up to 1,200,000 CC; maximum with all options **5,500,000 CC**.                                                                                    |
| **Project Duration**      | 20 months: 8 months to MainNet; 12 months of adoption and maintenance in parallel thereafter. Options run within that window if elected at release.                                                                                                                           |
| **Status**                | Draft — RFP-aligned                                                                                                                                                                                                                                                           |
| **PR**                    | Draft                                                                                                                                                                                                                                                                 |
| **Created**               | 2026-12-24                                                                                                                                                                                                                                                                    |
| **Approved**              | Pending                                                                                                                                                                                                                                                                       |
| **Label**                 | `financial-workflows-composability`                                                                                                                                                                                                                                           |

---

## Abstract

**Canton Institutional Collateralized Lending Pools** · **SIG:** Financial Workflows & Composability · **License:** Apache-2.0 for all grant-funded outputs

A lender funding a portfolio of private credit needs to know what each investor owns when a borrower pays late, a bond loses value or a recovery arrives after maturity. A vault can issue shares, but three separate vaults cannot independently decide who bears a loss on the same loan.

Talwex proposes an open Daml standard for the **Pool** that connects those vaults to a shared loan book. The Pool reconciles cash and receivables, values the portfolio once and allocates income and losses by seniority. The reference implementation finances illiquid corporate bonds pledged against fixed-term USDC loans. A team can adopt the whole Pool or use a single component, such as the waterfall, in its own application. Half the core request depends on independent use.

---

## Specification

### 1. Objective

Enable independent Canton applications to finance different securities through the same permissioned, multi-tranche lending workflow without rebuilding investor accounting for each collateral type. For example, an operator moving from corporate bonds to mortgage-backed securities (MBS) should be able to replace eligibility, valuation and collateral controls without changing the vaults or the waterfall.

The grant covers Pool-side interfaces, implementations, integration tests and documentation only. The technology provider provisions external vaults and connects registries, credential issuers and pricing services. Talwex will not build or fund those systems, investor or borrower applications, wallets, exchanges, custody services, KYC operations, liquidity or a commercial fund under this grant.

### 2. Implementation Mechanics

#### Package boundaries

```mermaid
flowchart LR
  V[External tranche vaults] <-->|Cash and tranche NAV| T
  P[External price providers] --> R
  B[External bond registries] --> A
  C[External credentials] --> L
  subgraph Pool
    L[Lifecycle and policy versions] --> T[Treasury and cash manager]
    T --> F[Fee disbursor]
    T -.-> I[Optional treasury investment manager]
    I -.-> N
    T --> N[Pool valuation]
    R[Oracle router] --> H[Collateral valuation]
    A[Bond adapters] --> H
    H --> M[Haircuts and margin calls]
    M --> D[Pledge model and loan lifecycle]
    D --> E[Liquidation and workout]
    E --> T
    D <--> T
    D --> N
    A -.-> S[Optional sale and bond valuation]
    R -.-> S
    S -.-> N
    N --> W[Waterfall]
  end
  W -->|Tranche claims| V
  E <-->|Settlement evidence| X[External buyer or venue]
  D <-->|Pledge and repayment| U[External borrower wallet]
```

Each module publishes a versioned Daml interface, views, choice authorities, errors and test vectors in a package independent of the reference templates. A separate composition package connects them. A waterfall adopter supplies a dated NAV, tranche balances, priorities and elapsed time; it needs no borrower contracts, bond registry or Talwex service. Policy changes select vetted implementations, not arbitrary code supplied by a transaction caller.

| Pool primitive                                       | Interface capabilities                                                                                          | Core reference behavior                                                                                                   |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `PoolLifecycle`, `PolicySet`                         | Open or fixed terms, multiple tranches, subscriptions, redemptions, transfer eligibility, role and pause checks | One year, subscriptions while open, maturity-only redemption, no secondary transfers                                      |
| `Treasury`, `CashManager`, `FeeDisbursor`            | Balances and reservations by instrument, custody references, payment instructions and fee recipients            | One USDC instrument, idle cash uninvested, segregated pledge references and recovery holdings, fees on collected interest |
| `FundingModel`, `LoanLifecycle`, `RatePolicy`        | Pledge, sale or repo; fixed or open terms; fixed or floating rates; scheduled cash flows                        | Pledge only, fixed rate, three- or six-month loans                                                                        |
| `BondAdapter`, `CollateralValuation`, `MarginPolicy` | Multiple issuers and asset classes, identification, control rights, concentrations, haircuts and cure rules     | Eligible corporate bonds via an external OpenZeppelin (OZ) CIP-0112 template; fixed lending limits                        |
| `OracleRouter`, `LiquidationPolicy`                  | Source selection, price checks, negotiated sale, auction, venue or in-kind recovery instructions                | Approved observations and pre-agreed eligible buyer; unresolved positions enter workout                                   |
| `PoolValuation`, `Waterfall`                         | Common reporting unit, dated marks, arbitrary ordered claims, replaceable income and loss rules                 | Senior and Mezzanine preferences, Junior residual and first loss                                                          |

M1 specifies and mocks the wider capabilities. Only the reference column ships as production core. Each position pins its policy version and settlement instrument. Multi-currency interfaces require dated conversion inputs and separate balances; the reference does not exchange currencies. Another eligible CIP-0112 token can be selected at setup or for a new series. Changing outstanding obligations requires explicit consent, reconciliation and migration, not an administrative relabeling.

#### Roles, board and lifecycle

`PolicySet` defines the seats, quorum, mandatory approvals, notice period and pause rights per Pool. The table gives reference defaults. The board may delegate scheduled submissions under a revocable mandate specifying the Pool, permitted choices, amount limits and expiry. A delegate cannot vote, change its own limits or substitute a recipient. If recusals leave no quorum, policy changes remain blocked.

| Actor                                | Authority and constraint                                                                                                                                                                                                                                                |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pool management board                | Proposed seats: manager, independent risk officer and administrator. Two distinct approvals, including risk, plus 48 hours' notice for prospective policy changes, provider rotation and unpausing. Record rationale, expiry and conflicts; conflicted members abstain. |
| Manager and risk officer             | Manager proposes a loan; risk confirms eligibility and limits. Either can pause new exposure immediately. Neither can redirect treasury assets or rewrite existing claims.                                                                                              |
| Technology provider                  | Configures external vaults and publishes authorized eligibility attestations via Digital Asset's Credential Utility after off-chain checks. Runs scheduling and submission infrastructure; cannot approve its own exceptions.                                           |
| Administrator and valuation reviewer | Reconcile balances, approve dated marks and release snapshots under dual control. A fee recipient cannot approve a change to its own fee.                                                                                                                               |
| LP, borrower, recovery counterparty  | Each authorizes its own leg: subscription or redemption, pledge or repayment, purchase or receipt of collateral. Registry and custody rules still apply.                                                                                                                |
| Auditor                              | Receives scoped evidence by agreement, not blanket access to investor or borrower records.                                                                                                                                                                              |

```mermaid
stateDiagram-v2
  [*] --> Configured
  Configured --> Open: Board approval and funding checks
  Open --> Runoff: Origination cutoff
  Runoff --> Matured: Contractual date
  Matured --> Workout: Unsettled claims
  Workout --> Matured: Recovery or approved write-down
  Matured --> Closed: Claims settled and reconciled
  Closed --> [*]
```

A pause is independent of phase. It blocks new risk and suspect price-dependent actions, not otherwise lawful repayments or cures. The operator submits scheduled choices; Daml checks ledger time and a unique period identifier. A missed job can be replayed without collecting twice. No loan may run past the pool's maturity less a 30-day recovery buffer. Runoff stops new entries and draws. Maturity makes claims eligible, not necessarily liquid: reserve disputed amounts and settle pro rata within each priority before releasing subordinate cash.

#### Investor journey and USDC flow

The technology provider instantiates one external Mystic- or OZ-compatible ERC-4626-style vault per tranche, each with its own permissioned instrument, for example `ACMEJuniorBondPoolShares`. Here the analogy concerns asset-to-share conversion and deposit and redemption previews, not an Ethereum contract or a promise of immediate liquidity. The Pool records the vault's aggregate claim, not a second investor register.

The interface accepts any configured number of ordered tranches. An admission policy checks subscriptions against the minimum Junior and combined subordinate capital required after entry. A separate redemption policy can specify a queue, periodic windows or a cash limit. The reference permits entry throughout the Open phase and redemption only from maturity. Each vault uses the same accepted snapshot for its preview and settlement or requires a new quote.

```mermaid
sequenceDiagram
  participant LP as Eligible LP
  participant V as External tranche vault
  participant T as Pool treasury
  participant B as Borrower
  participant N as NAV and waterfall
  LP->>V: Subscribe with USDC
  V->>T: Allocate settled USDC at accepted snapshot
  V-->>LP: Issue tranche shares after settlement
  B->>T: Prove enforceable bond lock
  T->>B: Advance USDC against approved loan
  B->>T: Scheduled interest and principal
  T->>N: Reconcile cash, fees and outstanding loans
  N-->>V: Publish dated tranche NAV
  B-->>B: Receive issuer coupons directly
  T-->>B: Release pledge when debt clears
  LP->>V: Request redemption at maturity
  T->>V: Settle available tranche entitlement
  V-->>LP: Retire corresponding shares for USDC
```

An LP enters at the current pre-subscription tranche price, not historical par. At 1.05 USDC per share, 10,500 USDC buys 10,000 shares. Bootstrap at 1 only for an empty, unimpaired tranche. Reject stale snapshots, zero-value recapitalization, zero-share deposits and subscriptions that breach subordination limits. Round down to instrument precision, reconcile dust explicitly and accrue new preferences only from entry. Income remains in NAV until redemption.

**Transfer policy.** Regulation S is not a blanket ban or permission. [Rule 903](https://www.law.cornell.edu/cfr/text/17/230.903) and [Rule 904](https://www.law.cornell.edu/cfr/text/17/230.904) distinguish offerings and offshore resales. Applicable conditions depend on the issuer, security, seller and transaction. Disable secondary transfers by default, including at the external token registry so direct wallet transfers cannot bypass the rule. Enable only with counsel-approved restrictions, applicable compliance periods, jurisdiction and beneficial-owner checks and current credentials on both sides. A credential alone does not establish a safe harbor.

#### Borrower journey and recovery

Illustrative parameters for conformance, not underwriting advice: 10% simple annual interest, actual days/365, interest every 30 days with a final stub, principal due at term and three calendar days' payment grace. On 60,000 USDC, the first 30 days accrue 493.15 USDC rounded to cents. Apply payments to due interest then principal. Track arrears separately and suspend recognition of doubtful interest.

The adapter verifies the issuer, instrument, currency, remaining maturity, eligibility and enforceable exclusion of double pledges. Require the bond to outlast the loan and recovery buffer. The borrower retains coupon rights and receives payments in its wallet; the Pool neither services nor books those coupons. Reject instruments whose controls cannot preserve these rights and allow authorized enforcement without fresh borrower consent.

```mermaid
flowchart TD
  A[Approved mark of 100000 USDC] --> B[Maximum advance 60000 USDC]
  B --> C{Payment or margin event?}
  C -->|Current| D[Collect interest and principal]
  D --> E[Release when fully paid]
  C -->|Above 65 percent LTV| F[Margin notice and 5 day cure]
  C -->|Missed payment| G[3 day payment grace]
  F -->|Top up or pay down| D
  G -->|Pay arrears| D
  F -->|Uncured| H[Confirm default and enforcement rights]
  G -->|Unpaid| H
  H --> I{Eligible buyer settles?}
  I -->|Yes| J[Apply net proceeds and return surplus]
  I -->|No| K[Reserve impairment and enter workout]
  J --> L[Allocate any shortfall once]
  K --> L
```

60% initial loan-to-value (LTV) means roughly 167% collateral coverage, not 60% coverage. Include accrued debt in monitoring. A move to 80,000 on a 60,000 debt produces 75% LTV; paying down 12,000 restores 60%. Do not count the same discount again as a haircut. A stale mark alone cannot trigger a sale. Require a fresh approved price, expiry of applicable cures, documented authority and eligible recipient before enforcement. Alternative execution routes are extension points, not a funded exchange.

#### Valuation, fees and waterfall

The pledge policy leaves coupons with the borrower. The optional sale policy instead records title in the Pool treasury. Its bond valuation engine marks the remaining owned principal and reconciles coupon entitlements against settled receipts. A call or redemption reduces the holding; final redemption retires it. The adapter must distinguish a price including accrued interest from one excluding it so a coupon is never counted twice.

The router verifies publisher, instrument pair, timestamp, source priority and deviation bounds. For thinly traded bonds, accept an authorized independent appraisal under a dated policy rather than assume a continuous exchange quote. Reject future, disputed or expired observations. Suspend affected pricing, borrowing, collateral release against outstanding debt and subscriptions until resolved; flag the last good NAV as indicative only.

**Pool NAV = settled cash + collectible loan principal and accrued interest + owned assets at approved marks − impairment allowances not already reflected in those values − unpaid fees and other liabilities.** A pledged bond secures a receivable; it is not a second asset. Replace receivables with cash or seized assets upon settlement. A settled fee reduces cash and extinguishes its payable together. Snapshot identifiers prevent a second distribution of the same recovery.

```mermaid
pie showData
  title Illustrative capital in thousands of USDC
  "Senior" : 700
  "Mezzanine" : 200
  "Junior" : 100
```

Example: on 1,000,000 USDC outstanding for a year, suppose successive loans collect 90,000 interest. A 5% fee on collected interest pays 4,500 to approved recipients. Preserve contributed capital before allocating positive net income. Senior receives up to 7% (49,000), Mezzanine up to 10% (20,000), Junior the remaining 16,500. These are contractual priorities, not guaranteed returns. With only 40,000 net income, Senior receives 40,000 and neither other tranche earns income. Unpaid preferences do not create cash or compound.

```mermaid
flowchart LR
  I[Net income] --> S[Senior preference] --> M[Mezzanine preference] --> J[Junior residual]
  L[Net capital loss] --> X[Junior first] --> Y[Mezzanine next] --> Z[Senior last]
```

In a separate 130,000 net capital loss scenario with no earnings, the tranche NAVs are 700,000, 170,000 and zero respectively. Retain a loss ledger: restore impaired principal in seniority order before resuming income allocations. At every snapshot, tranche NAVs sum to nonnegative distributable NAV; report excess liabilities separately. Investors see aggregate claims, not underlying borrower files.

### 3. Architectural Alignment

[RFP 12](https://github.com/canton-foundation/canton-dev-fund/blob/main/2026-2028-strategic-roadmap.md#requests-for-proposals) item 7 is the credit and servicing workflow. Item 3 covers Pool instructions linked to external issuance, transfer restrictions, redemption and cancellation. Item 4 covers collateral events affecting eligibility and valuation, with owned-bond servicing only in option B. The same tests support different registries and applications.

Target Daml 3.x and LF 2.2. Separate private position contracts from treasury balances and publish only dated aggregates to vaults. Verify transaction-tree visibility, not just observer lists. Use consuming choices to serialize competing draws against the same reserve. Where both legs support one transaction, settle atomically; otherwise reserve funds, check final receipts and expire or unwind pending instructions before reuse. Never advance funds on an unconfirmed lock. Board votes do not secure registry keys: require independent custody controls and test direct-transfer restrictions.

#### Upstream work and non-duplication

Proposal status snapshot, 24 December 2026. A merged proposal is not proof of a deployed package. All upstream implementations below are outside this budget.

| External work                                                                                                                                                                                                                                                                                                                                                                                            | What the Pool adds, and what remains external                                                                                                                                                                                                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Mystic #863](https://github.com/canton-foundation/canton-dev-fund/pull/863), merged; [HyprEarn #794](https://github.com/canton-foundation/canton-dev-fund/pull/794), [#795](https://github.com/canton-foundation/canton-dev-fund/pull/795), [#796](https://github.com/canton-foundation/canton-dev-fund/pull/796); [Brickken #881](https://github.com/canton-foundation/canton-dev-fund/pull/881), open | Consume external vault, permissioned share and registry capabilities. Only Pool funding, aggregate claims and redemption reconciliation are funded.                                                                                                                                              |
| [OZ #262](https://github.com/canton-foundation/canton-dev-fund/pull/262), merged; [lending architecture](https://github.com/OpenZeppelin/canton-specs/blob/main/docs/reference-architectures/lending.md)                                                                                                                                                                                                 | Reuse applicable Ownable, RBAC, Pausable and token packages. Extend the open-term position pattern with scheduled debt and pooled priority claims; no generic lending venue or access-control library.                                                                                           |
| [DIA #873](https://github.com/canton-foundation/canton-dev-fund/pull/873), open                                                                                                                                                                                                                                                                                                                          | Consume aggregated observations; fund only Pool routing and acceptance checks, not aggregation or feeds.                                                                                                                                                                                         |
| [Risk Engine #665](https://github.com/canton-foundation/canton-dev-fund/pull/665), open; [C-COPE](https://github.com/merged-one/canton-collateral-control-plane)                                                                                                                                                                                                                                         | Bind risk outputs and control evidence to a loan and its cure schedule. No general risk scoring or collateral control plane.                                                                                                                                                                     |
| [Calend #948](https://github.com/canton-foundation/canton-dev-fund/pull/948), open                                                                                                                                                                                                                                                                                                                       | Direct overlap risk in RWA credit and collateral. Map its position, default and recovery interfaces first. Reuse compatible choices and translate outcomes into Pool reserves and tranche losses. Remove duplicate work and reprice before approval if it already covers a proposed deliverable. |
| [PixelPlex #944](https://github.com/canton-foundation/canton-dev-fund/pull/944), draft                                                                                                                                                                                                                                                                                                                   | Option B consumes servicing events for owned bonds. No issuer-side corporate action or entitlement service.                                                                                                                                                                                      |
| Digital Asset Credential Utility                                                                                                                                                                                                                                                                                                                                                                         | Verify trusted issuer, scope, expiry and revocation. No personal documents on Pool contracts and no new identity standard.                                                                                                                                                                       |

If an upstream dependency is late, publish a test double and compatibility matrix. A mock cannot satisfy a live dependency gate. Use a conforming alternative or defer the affected gate. Any proposed replacement requires a new CDF request and explicit approval before work begins.

### 4. Backward Compatibility

_No backward compatibility impact._ Existing providers need not migrate. Prefer [CIP-0112](https://github.com/canton-foundation/cips/blob/main/cip-0112/cip-0112.md); isolate [CIP-0056](https://github.com/canton-foundation/cips/blob/main/cip-0056/cip-0056.md) holdings and transfer flows behind a legacy adapter. Publish supported operations by registry. Refuse unsupported pledge or settlement semantics rather than silently weakening protections. Test old positions through compatible upgrades and require opt-in migration for breaking changes.

---

## Milestones and Deliverables

Dates are relative to agreed kickoff (T). Release means committee acceptance of M3. Illustrative calendar assumes T = 1 February 2027.

### Milestone 1: Interfaces and DevNet integration

- **Committed Date:** T + 2 months (1 April 2027).
- **Focus:** Let another developer substitute components before the financial model is fixed.
- **Deliverables / Value Metrics:** Publish the draft CIP, versioned interfaces, dependency gap analysis, role matrix and a runnable DevNet scenario. Mock LPs, borrowers, board and delegated roles, external vaults, permissioned shares, settlement and bond registries, Credential Utility, price and risk providers, collateral controls, servicing and recovery venues including a decentralized exchange (DEX). Replay subscription through repayment or default. Verify a denied draw, revoked credential, expired delegation and blocked direct share transfer.
  - Swap a corporate-bond adapter and valuation policy for an MBS-only configuration, then change the settlement token and waterfall independently without editing LP code. Run the waterfall separately from the Pool.
  - Publish mock conformance cases for mixed collateral and issuers, multiple settlement balances, alternative tranche counts, open and closed terms, fixed and variable rates, and pledge, sale and repo models. These test interface compatibility, not production delivery of every model.

### Milestone 2: Private-credit reference Pool on TestNet

- **Committed Date:** T + 5 months (1 July 2027).
- **Focus:** Demonstrate a working end-to-end integration across independently administered parties.
- **Deliverables / Value Metrics:** Connect three external permissioned tranche vaults, test USDC, illiquid corporate bonds from two test issuers using the OZ CIP-0112 template, credentials and a pricing source. Run the pledge-only reference with fixed rates, scheduled interest and principal at term. Publish integration instructions and reconciled traces for entry at different NAVs, scheduled payments, cure, default, fees, losses and maturity redemption. Use short dated test terms to exercise maturity. A reviewer reproduces both outcomes and verifies that one borrower cannot inspect another's loan. Identify any test substitutes explicitly; no mock-only end-to-end pass.

### Milestone 3: Hardened release and live MainNet validation

- **Committed Date:** T + 8 months (1 October 2027).
- **Focus:** Make the implementation independently operable and reviewable.
- **Deliverables / Value Metrics:** Release Apache-2.0 source, pinned packages, proposed CIP for community review, standalone conformance suite, threat model, audit packet, migration and incident runbooks. Test stale data, concurrent draws, duplicate payments, privilege boundaries, freezes, loss conservation and recovery. Resolve critical/high findings and document residual risks. Demonstrate a controlled, authorized MainNet Pool with actual settlement, three tranche subscriptions, a secured draw, repayment, release and reconciled NAV. Provide redacted receipts and counterparty confirmation. Package upload, simulated balances or TestNet alone do not qualify. No public offering or CDF-funded capital.
  - Agree the live repayment date before origination. If ordinary maturity falls after the gate, use a contractual prepayment right agreed at inception and settle principal plus interest accrued to the actual repayment date. This does not accelerate LP redemption. Without evidence of live repayment and pledge release, M3 remains unpaid.

### Milestone 4: Independent adoption

- **Committed Date:** Rolling for 12 months after release (through 1 October 2028 on the illustrative schedule).
- **Focus:** Reward use in unaffiliated applications, not Talwex deployments.
- **Deliverables / Value Metrics:** Target five independent full-Pool production integrations or equivalent qualifying use. Publish quarterly adoption evidence and integration lessons. Pay only for verified stages under Acceptance Criteria.

### Milestone 5: Post-release maintenance

- **Committed Date:** Monthly for 12 months after release, concurrent with M4.
- **Focus:** Keep deployed integrations usable as Canton and upstream packages evolve.
- **Deliverables / Value Metrics:** Talwex maintains releases, compatibility fixtures, security intake, patches, migration notes and integration support. Acknowledge critical reports within one business day and provide mitigation guidance within three. Each monthly claim includes a compatibility run and issue disposition; publish a handover and outstanding-risk register in month 12. Thereafter Talwex intends to maintain the shared packages through its product engineering budget and accept external maintainers; operators remain responsible for their deployments.

### Milestone 6: Optional Pool extensions

- **Committed Date:** From M3 acceptance, allow 2, 3 and 2 additional engineering months respectively. Elect all three by month 5 after release to finish sequentially within the 12-month window. Later elections require a schedule agreed separately before work begins.
- **Focus:** Extend the same workflow without changing core acceptance or diverting maintenance resources.
- **Deliverables / Value Metrics:** Each option requires a separate vote and a reproducible TestNet integration using the unchanged tranche interfaces.

| Option                            | Acceptance demonstration                                                                                                                                                                                                                       | Additional CC |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------: |
| A — Treasury investment manager   | Allocate surplus to one external eligible instrument, enforce reserve and tenor limits, value and unwind before redemption; demonstrate failed withdrawal handling. No external investment product.                                            |       300,000 |
| B — Sale model and bond valuation | Settle title against cash, value owned bonds, reconcile coupons, partial principal, calls and final redemption from external servicing events. Reverse duplicate events without double income. No repo implementation.                         |       550,000 |
| C — Additional bond adapters      | Integrate two accessible template families selected with reviewers from DTCC, Nasdaq, Digital Asset or T-REX. Demonstrate equivalent eligibility, lock and recovery checks without changing LP code. Access must be confirmed before election. |       350,000 |

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- Deliverables completed as specified for each milestone, with tagged releases and reproducible evidence.
- Demonstrated functionality or operational readiness on the specified network, including live MainNet evidence for M3.
- Documentation and knowledge transfer sufficient for a reviewer to operate without private Talwex infrastructure.
- Alignment with the value metrics above and independently verified usage below. CIP ratification is not under Talwex's control.

| Adoption by one independent team      | TestNet integration | Additional MainNet use | Maximum CC |
| ------------------------------------- | ------------------: | ---------------------: | ---------: |
| Full Pool                             |              80,000 |                320,000 |    400,000 |
| Standalone primitive in another stack |              20,000 |                 80,000 |    100,000 |

A full integration connects the adopter's funding and borrower workflows through the Pool and reconciles a draw and repayment or recovery to tranche NAV. A standalone integration uses at least one funded primitive in the adopter's own business process, for example a waterfall determining actual distribution instructions. TestNet requires a merged integration, passing relevant conformance vectors and a witnessed run. MainNet requires real operational use, a dated transaction or attested private ledger extract and operator confirmation. A production-first team may present both sets of evidence together.

Count one economic group once, across all modules and deployments. Credit earlier payments against upgrades to the higher tier. Exclude Talwex, affiliates, paid demonstration teams, forks without use, letters of intent and use of upstream components alone. Publish a claim register with redacted evidence available to reviewers. Cap TestNet-only stage payments in aggregate at 400,000 CC and production increments at 1,600,000 CC. Unclaimed amounts lapse. Four full integrations plus four standalone integrations at both stages also reach the cap.

---

## Funding

**Total Funding Request:** Up to **4,300,000 CC** including separate maintenance; **5,500,000 CC** only if all supplements are elected. No option is necessary to earn M1–M5.

### Payment Breakdown by Milestone

- Milestone 1 (DevNet): 400,000 CC upon committee acceptance.
- Milestone 2 (TestNet): 900,000 CC upon committee acceptance.
- Milestone 3 (MainNet): 700,000 CC upon final core release and acceptance.
- Milestone 4 (adoption): up to 2,000,000 CC on accepted claims, not a guaranteed installment.
- Milestone 5 (maintenance): 25,000 CC per accepted month, up to 300,000 CC.
- Milestone 6 (optional): A 300,000; B 550,000; C 350,000 CC, each payable only upon separate authorization and acceptance.

```mermaid
pie showData
  title Core request in thousands of CC excluding maintenance and options
  "DevNet" : 400
  "TestNet" : 900
  "MainNet" : 700
  "Verified adoption" : 2000
```

**Cost basis.** Three full-time Daml engineers for eight months give 24 engineer-months. Planning allowances for a half-time lead, quarter-time manager/owner and quarter-time product intern add eight person-months. The engineering allocation averages 62,500 CC per person-month across those roles. This is a fixed contribution, not an hourly reimbursement. Talwex must confirm capacity to carry costs without any adoption payments before kickoff.

**Benchmarks.** [Mystic](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-09-RFP-12-13-Payments-DeFi-RWA-Standards.md) requests 1M CC for a four-month build and up to 1M for ten external teams. We use the same 250,000 CC per build month and 50/50 split. Five full integrations is a planning target, not an observed average: each requires a vault, collateral controls and a live loan. A module earns the 100,000 CC comparator rate. [Quantstamp's December proposal](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-12-Quantstamp-fuzzing-framework-damlfuzz.md) provides the 25,000 CC monthly maintenance comparison. [FCS](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-09-FCS-oss_traffic_purchase_app.md) used USD 0.0911/CC in September; at that historical rate engineering represents USD 182,200, not a current quote or guaranteed conversion.

**Assurance budget.** M3 includes review preparation, internal testing, remediation and retesting. CDF proposals vary: the [C# SDK proposal](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-03-Peaceful%20Studio-csharp-dotnet-sdk.md) itemizes a vendor quote, while [party mobility](https://github.com/canton-foundation/canton-dev-fund/blob/main/rfps/protocol-infrastructure-scalability-resilience/2026-09-RFP-1-DA-party-mobility-phase-1-online-party-replication.md) separates external funding. Neither establishes routine reimbursement. No independent audit fee is included. Obtain a scope, quote and funding decision before kickoff. Defer live transactions if required assurance is unavailable.

### Volatility Stipulation

The grant is denominated in fixed Canton Coin and will require a re-evaluation at the 9-month mark.

---

## Co-Marketing

Upon release, Talwex will collaborate with the Foundation on:

- Announcement coordination for the MainNet release.
- A technical case study reconciling a default through three tranches.
- A developer session demonstrating standalone adoption.

No investor identities or confidential loan terms will be disclosed.

---

## Motivation

An illiquid bond may continue paying coupons while its market price is uncertain. The borrower needs to retain that income; the lender needs enforceable collateral rights; investors need a fair entry price and a defensible answer about who bears a shortfall. The proposed shared workflow lets a vault provider, lender and registry resolve these questions without agreeing on a proprietary full stack.

**Demand evidence.** No Canton adopter commitments are claimed. Before submission, add consented evidence of operator interviews, current integration costs, pilot scope and prospective MainNet counterparties. Target outreach to 20 relevant vault, credit and asset teams; five full adopters would be 25% of that prospective cohort, not 25% of Canton. Publish actual counts and reasons integrations stall.

**Delivery experience.** Talwex reports an SDF grant for a related collateralized lending pool on Stellar, currently preparing for audit. Add the award reference and reviewable engineering evidence before filing. This is relevant domain experience, not evidence of Canton adoption or a completed audit.

---

## Rationale

A single contract would couple investor accounting to every borrower update and complicate selective disclosure. Independent vaults each tracking the entire book would risk incompatible prices and duplicate claims. Separate positions plus one reconciled snapshot give investors a consistent valuation while letting a lender change its collateral model. A shared treasury can still serialize draws; benchmark contention and disclose limits before considering partitioned reserves.

#### Assumptions, risks and open questions

| Decision or risk                                     | Resolution and owner                                                                                                                                                                                                            |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Can the funding and collateral legs actually settle? | By M1, engineering verifies LF/package compatibility, external vault capabilities, USDC registry support, credential access, lock duration and enforcement rights. Report any missing dependency and revised schedule.          |
| Is the risk legally enforceable?                     | Before M3, operator and counsel must confirm security interests, priority, insolvency treatment, transfer restrictions, custody, eligible counterparties and authority for a controlled live transaction. No assumed exemption. |
| Who supplies marks and buys distressed securities?   | Risk officer specifies freshness, independent review, concentration caps, sale floor and fallback process before M2. A buyer is not guaranteed; test delayed recovery and disclose valuation uncertainty.                       |
| Can an administrator bypass policy?                  | Review authority at the underlying registry, not only Pool choices. Verify credential revocation, loss of quorum, emergency pause and controlled recovery. Document residual trust and conflicts.                               |
| What if MainNet access or adoption is delayed?       | Confirm named operator, settlement access, review budget and pilot dates before kickoff. Escalate missing prerequisites to the committee; no automatic release payment or conversion of unused adoption funds.                  |

#### Glossary

| Term                 | Meaning                                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| CC / CDF             | Canton Coin / Canton Development Fund. CC funds the grant; USDC settles the example loans.               |
| CIP / LF             | Canton Improvement Proposal / Daml Ledger Fragment, the target ledger language.                          |
| LP / tranche         | Liquidity provider / class of claims with a specified priority.                                          |
| NAV / LTV            | Net asset value / debt divided by eligible collateral value.                                             |
| Pledge / sale / repo | Security interest without outright purchase / transfer of ownership / sale with a repurchase obligation. |
| Waterfall / workout  | Ordered allocation of income and losses / management of a distressed exposure through resolution.        |
| RBAC / KYC           | Role-based access control / know-your-customer checks.                                                   |
| RWA / SDF            | Real-world asset / Stellar Development Foundation.                                                       |
