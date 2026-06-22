# EnergyPay Product Review

Perspective: Product Manager at Stellar ecosystem, reviewing EnergyPay as a product opportunity.

## Executive Summary

EnergyPay has a credible market insight: bilateral electricity contracts in Brazil involve real settlement friction, counterparty risk, collateral management, reconciliation work, and audit requirements. That is a better starting point than most generic RWA/tokenization products.

However, the product is currently trying to be too many things at once: settlement rail, collateral pool, tokenized electricity contract platform, oracle consumer, API monetization layer, audit dashboard, and future liquidity venue. That ambition is understandable, but it weakens the first product wedge.

The strongest product is not "tokenized electricity futures." The strongest product is:

> A permissioned settlement and collateral workspace for Brazilian bilateral energy counterparties, using Stellar to generate verifiable payment and collateral evidence.

The product should win first by reducing reconciliation time, improving counterparty confidence, and making settlement status obvious. Tokenization and liquidity should come later, only after legal structure, participant trust, and repeatable operational use exist.

## 1. Product Vision

### Current Vision

EnergyPay aims to tokenize future electricity contracts and create collateralized settlement pools for the Brazilian free energy market using Stellar.

That vision is bold, but it blends three different product categories:

- workflow software for energy contract settlement;
- financial infrastructure for collateral and payment execution;
- tokenized RWA/liquidity product for future electricity exposure.

Each category has different buyers, regulations, sales cycles, and risk thresholds.

### Better Product Vision

EnergyPay should position itself first as:

> The settlement control layer for bilateral electricity contracts in Brazil, connecting contract obligations, collateral, payments, and audit evidence through Stellar.

This vision is more concrete and easier to buy. It does not require customers to believe in a new electricity token market on day one. It asks them to believe that settlement operations can be faster, clearer, and more auditable.

### What I Would Challenge

**Challenge 1: Is tokenization the product, or is it the infrastructure?**  
If customers do not wake up wanting tokens, do not sell tokens. Sell reduced settlement risk, better reconciliation, faster collateral visibility, and cleaner audit trails.

**Challenge 2: Are you solving a top-three pain for the buyer?**  
Energy traders and commercializers care about margin, exposure, credit limits, PLD risk, volume mismatch, and payment certainty. If EnergyPay is only a prettier ledger, it will be deprioritized.

**Challenge 3: Why does this need Stellar in the first user experience?**  
The answer should not be "because blockchain is transparent." The answer should be: Stellar gives independently verifiable settlement evidence, programmable asset movement, low-cost recurring transactions, and future interoperability with stablecoins/collateral assets.

## 2. Ideal Customer Profile

### Primary ICP

The best first customer is a **mid-sized Brazilian energy commercializer or structured energy desk** that manages bilateral contract exposure and has enough operational pain to pilot new infrastructure.

Characteristics:

- active in the ACL/free energy market;
- manages multiple bilateral contracts;
- has recurring settlement and reconciliation workflows;
- monitors counterparty credit exposure;
- uses spreadsheets or semi-manual controls alongside ERP/back-office systems;
- has a small innovation or digital transformation budget;
- can run a pilot without requiring full market-wide adoption;
- has internal champions in trading, risk, treasury, or operations.

### Secondary ICP

**Generators with bilateral offtake contracts** may be a good second segment if they need better buyer risk visibility and settlement proof.

**Retail energy agents/representatives** could be interesting later because they manage many smaller clients, but they may be more price-sensitive and integration-heavy.

### Poor Initial ICPs

Avoid starting with:

- large incumbents requiring long procurement and compliance reviews;
- retail consumers;
- public token investors;
- pure crypto users with no energy market workflow;
- regulators as primary users;
- marketplaces needing immediate liquidity.

### Buyer vs User

Buyer:

- Head of Trading;
- Head of Risk;
- CFO/Treasury;
- COO/Back-office Operations;
- Innovation lead, if attached to a real business unit.

Daily users:

- settlement analyst;
- contract manager;
- risk analyst;
- treasury analyst;
- auditor/compliance reviewer.

The product must serve the daily user, but the business case must sell to the buyer.

## 3. User Journey

### Current Likely Journey

1. User registers a contract obligation.
2. User connects or selects wallets.
3. User executes a Stellar settlement transaction.
4. User views txHash, ledger, memo, and status.
5. User uses the dashboard for audit/reconciliation.

This is technically valid, but it starts too close to the blockchain transaction. The customer journey should start with the operational job.

### Recommended Journey

#### Step 1: Create Counterparty Workspace

The user creates a private workspace for a bilateral relationship:

- buyer;
- seller;
- contract reference;
- responsible users;
- approved settlement assets;
- collateral rules;
- access permissions.

#### Step 2: Register Settlement Schedule

The user adds a monthly or weekly settlement schedule:

- delivery period;
- contracted volume;
- reference price;
- PLD adjustment logic, if applicable;
- due date;
- invoice/reference document;
- required collateral coverage.

#### Step 3: Confirm Collateral

The platform shows:

- required collateral;
- posted collateral;
- coverage ratio;
- deficient amount;
- expiry/release rules.

This is where the product becomes valuable before payment happens.

#### Step 4: Execute Settlement

The user initiates settlement:

- choose asset;
- confirm amount;
- sign or approve transaction;
- submit through Stellar;
- receive confirmation.

Blockchain details should be visible but not dominant.

#### Step 5: Reconcile and Export Evidence

The platform generates:

- settlement receipt;
- transaction proof;
- contract reference;
- collateral state before/after settlement;
- audit export for ERP/accounting/legal review.

#### Step 6: Monitor Exposure

The dashboard shows:

- open obligations;
- settled obligations;
- collateral coverage;
- late payments;
- counterparty exposure;
- PLD-linked risk indicators.

### Critical UX Principle

Do not make energy professionals feel like they are using a crypto product. Make them feel like they are using a better settlement control system that happens to produce Stellar-grade proof.

## 4. MVP Scope

### MVP Goal

Prove that EnergyPay can reduce settlement uncertainty for one bilateral energy workflow.

### MVP Must Include

1. **Counterparty and contract workspace**
   - counterparties;
   - role-based access;
   - contract references;
   - delivery/settlement periods.

2. **Settlement obligation registry**
   - amount;
   - due date;
   - status;
   - reference documents;
   - memo generation.

3. **Collateral tracking**
   - required collateral;
   - posted collateral;
   - coverage ratio;
   - status flags.

4. **Stellar payment execution**
   - testnet and mainnet support;
   - transaction proof;
   - wallet approval flow;
   - stable asset readiness where possible.

5. **Audit evidence package**
   - exportable PDF/CSV/JSON;
   - transaction hash;
   - ledger;
   - Stellar Expert link;
   - contract reference;
   - settlement timestamp.

6. **Admin and permission controls**
   - buyer, seller, operator, auditor;
   - wallet allowlist;
   - approval flow for high-value settlement.

### MVP Should Not Include

- public marketplace;
- secondary trading;
- retail access;
- complex margin engine;
- automated liquidation;
- fractionalized contract tokens;
- yield products;
- multi-party clearinghouse claims;
- broad "energy futures" language.

### MVP Product Bet

The MVP bet should be:

> If EnergyPay gives counterparties shared settlement visibility, collateral status, and independently verifiable payment evidence, then energy market participants will use it for recurring bilateral settlement workflows.

That is testable.

## 5. Product Risks

### Risk 1: The Product Is Too Broad

EnergyPay risks becoming a collection of demos rather than a product with a sharp wedge. The roadmap should cut scope aggressively.

### Risk 2: Buyer Does Not Value On-Chain Proof Enough

A transaction hash is not automatically valuable to a CFO or settlement analyst. The proof must connect to reconciliation, dispute reduction, audit readiness, and operational savings.

### Risk 3: Collateral Is Legally Hard

A collateral dashboard is easy. Enforceable collateral is hard. The product must define whether collateral is informational, contractually binding, escrowed, or legally perfected.

### Risk 4: Tokenization Creates Regulatory Drag Before Product Pull

If the product leads with tradable future electricity tokens, it may trigger legal review before a customer can even test the workflow. That slows adoption.

### Risk 5: Integrations Become the Real Product

Energy companies may require ERP, invoice, CCEE, banking, PIX, custody, and internal risk-system integrations. EnergyPay must decide which integrations are essential for MVP and which can remain manual import/export.

### Risk 6: Trust and Custody

Institutional users will ask:

- Who controls the wallets?
- What happens if EnergyPay is unavailable?
- Can a transaction be reversed?
- How are keys secured?
- Who is liable for failed or wrong settlement?

These are product questions, not only technical questions.

### Risk 7: Liquidity Assumption

The product assumes tokenized contracts can eventually create liquidity. That may be true, but liquidity will not emerge from tokenization alone. It requires standardized assets, legal enforceability, market makers, buyer demand, credit models, and regulatory clarity.

## 6. Success Metrics

### MVP Metrics

Track metrics that prove operational value:

- number of active counterparties;
- number of registered contracts;
- number of settlement obligations created;
- number of successful Stellar settlement transactions;
- settlement value processed;
- average reconciliation time before vs after EnergyPay;
- number of audit packages exported;
- percentage of obligations with collateral coverage visible;
- number of failed/late settlements identified;
- repeat usage by same counterparty pair.

### Stellar Ecosystem Metrics

Track metrics that show ecosystem contribution:

- mainnet transaction count;
- Stellar asset volume settled;
- number of funded Stellar accounts;
- number of recurring monthly transactions;
- number of issued-asset operations;
- Soroban contract invocations, once collateral logic is live;
- stablecoin settlement volume, if supported.

### Product-Market Fit Signals

Strong PMF signals:

- users upload/register new contracts without founder handholding;
- same customer uses the product for a second settlement cycle;
- customer invites a counterparty;
- customer asks for ERP/accounting integration;
- customer asks to increase settlement value;
- customer pays for audit/reconciliation features before speculative token features;
- customer wants internal approval workflows and permissioning.

Weak signals:

- users like the demo but do not bring real contracts;
- all interest is from crypto investors, not energy operators;
- customers only care about token price/liquidity;
- transaction activity is artificial or one-off;
- product usage depends on founder-managed operations.

## 7. Product-Market Fit

### Current PMF Assessment

EnergyPay is pre-PMF but has credible founder-market insight and a plausible wedge.

The product likely has **problem-market fit**: the problem exists, and the team understands it. It does not yet have proven **product-market fit** unless real energy counterparties are using it repeatedly for settlement workflows.

### What Must Be True For PMF

For PMF, these must become true:

- at least one energy company trusts EnergyPay with a real or shadow settlement workflow;
- counterparties agree to use a shared workspace;
- the product reduces reconciliation effort or settlement uncertainty;
- Stellar proof is accepted as useful evidence;
- collateral visibility changes behavior or reduces risk;
- users return monthly because settlement is recurring;
- the buyer can justify paying for the product.

### Best PMF Path

Start with a "shadow settlement" pilot:

- mirror real bilateral contract settlements without replacing official workflows;
- generate Stellar evidence for payment/collateral events;
- compare reconciliation speed and dispute clarity;
- run for 2-3 settlement cycles;
- document before/after metrics.

After shadow settlement, move to low-value real settlement between friendly counterparties. Then expand to larger values and more counterparties.

### Critical PMF Question

Would an energy commercializer pay EnergyPay if tokens were never tradable?

If yes, the product has a strong foundation. If no, the product may be relying too much on speculative liquidity rather than operational value.

## 8. 12-Month Roadmap

### Months 1-2: Focus and Validation

Goals:

- narrow product positioning;
- validate buyer pain;
- select one ICP;
- define legal boundaries.

Deliverables:

- 15-20 customer discovery interviews;
- product positioning memo;
- ICP definition;
- MVP workflow map;
- regulatory issue list;
- decision on supported assets and custody model;
- no public claims about tradable energy futures.

Key question:

> Which customer will run a settlement workflow through EnergyPay twice?

### Months 3-4: MVP Build

Goals:

- build the bilateral settlement workspace;
- make settlement evidence useful to non-crypto users;
- implement basic collateral tracking.

Deliverables:

- counterparty workspace;
- contract/obligation registry;
- collateral coverage dashboard;
- Stellar payment proof flow;
- wallet allowlist;
- audit evidence export;
- admin roles.

Success gate:

- one pilot customer can complete a full shadow settlement cycle.

### Months 5-6: Pilot 1

Goals:

- run EnergyPay against real settlement workflows in shadow mode;
- measure time saved and risk visibility.

Deliverables:

- 1-2 pilot counterparties;
- 2 settlement cycles tracked;
- reconciliation export used by operations/finance;
- product feedback from settlement analysts;
- list of required integrations.

Success gate:

- customer agrees to continue beyond pilot or introduce another counterparty.

### Months 7-8: Collateral and Soroban Prototype

Goals:

- move from collateral visibility to programmable collateral logic;
- keep legal claims controlled and permissioned.

Deliverables:

- Soroban escrow prototype;
- deposit, lock, release, and claim states;
- role-based authorization;
- event logs;
- testnet or controlled mainnet pilot;
- legal memo on collateral enforceability assumptions.

Success gate:

- customer validates that the collateral model maps to a real bilateral agreement.

### Months 9-10: Product Hardening

Goals:

- reduce operational risk;
- prepare for broader institutional use.

Deliverables:

- stronger key management plan;
- approval workflows;
- audit logs;
- CSV/API export;
- basic ERP/accounting integration path;
- KYB/wallet allowlist process;
- incident and dispute workflow.

Success gate:

- product can be used without founder involvement for routine settlement events.

### Months 11-12: Expansion and Funding Readiness

Goals:

- prove repeat usage;
- prepare SCF/ecosystem or strategic funding narrative;
- define next product line.

Deliverables:

- 3-5 institutional pilot participants;
- recurring monthly settlement volume;
- documented Stellar transaction metrics;
- case study with quantified reconciliation improvement;
- roadmap for stablecoin/BRL integration;
- decision on whether receivable tokenization is legally and commercially viable.

Success gate:

- at least one customer is willing to pay or sign an LOI for production use.

## Final Product Recommendation

EnergyPay should be built as an institutional settlement product first and a tokenized energy liquidity product later.

The near-term product should focus on:

- bilateral settlement workspaces;
- collateral visibility;
- Stellar payment evidence;
- audit exports;
- repeat monthly usage.

The product should avoid:

- public future contract tokens;
- premature marketplace design;
- retail access;
- speculative liquidity claims;
- complex clearinghouse positioning.

The best version of EnergyPay is boring in the right way: it helps serious energy market participants know who owes what, what collateral exists, what was paid, when it settled, and how to prove it. Stellar becomes valuable because it makes that proof programmable, low-cost, and interoperable.

That is a fundable and testable product direction.
