# EnergyPay V2 Strategy

## Executive Summary

EnergyPay V2 should move away from a broad "tokenized electricity futures" narrative and become a focused institutional product:

> EnergyPay is a Stellar-based settlement and collateral workspace for Brazilian bilateral electricity contracts, helping counterparties register obligations, monitor collateral, execute payments, and generate verifiable audit evidence.

The product should start with settlement confidence, not speculative liquidity. The first version should prove that Stellar can reduce reconciliation friction and counterparty risk in a real recurring B2B energy workflow. Tokenized receivables, settlement rights, and liquidity pools should come later, after legal structure, user trust, and repeatable settlement volume exist.

## 1. Vision

### V2 Vision

EnergyPay becomes the **settlement control layer for Brazilian bilateral electricity contracts**, connecting contract obligations, collateral, payments, and audit evidence through Stellar.

The long-term vision is not to replace CCEE, become a public energy exchange, or tokenize every electricity contract. The long-term vision is to make energy-market settlement more programmable, auditable, and collateral-aware.

### Strategic Thesis

Brazilian energy contracts already create recurring financial obligations. Stellar can make those obligations easier to settle, verify, collateralize, and eventually finance.

EnergyPay should progress in four stages:

1. **Settlement evidence**
   - prove who paid, when, how much, and against which contract reference.

2. **Collateral visibility**
   - show required collateral, posted collateral, deficiencies, releases, and coverage ratios.

3. **Programmable escrow**
   - use Soroban or ecosystem escrow primitives to lock, release, or call collateral under defined rules.

4. **Permissioned receivable liquidity**
   - only after legal structuring, tokenize settlement claims or receivables for qualified counterparties.

### Positioning

EnergyPay V2 should be positioned as:

> A Brazilian energy settlement application that uses Stellar primitives for payments, collateral, escrow, and audit evidence.

Avoid positioning it as:

- a public electricity futures exchange;
- a general RWA marketplace;
- a DeFi lending protocol;
- a retail investment product;
- a replacement for official energy-market settlement infrastructure.

## 2. Problem

### Core Problem

Brazilian free energy market participants manage sophisticated bilateral contracts, but settlement operations remain fragmented.

Operational evidence can sit across:

- bilateral contract documents;
- spreadsheets;
- invoices;
- ERP and accounting systems;
- bank confirmations;
- collateral controls;
- CCEE-related data;
- PLD/CMO references;
- internal risk systems;
- emails and manual approvals.

This creates friction around:

- settlement confirmation;
- reconciliation;
- counterparty exposure;
- collateral adequacy;
- auditability;
- dispute resolution;
- operational transparency between buyer and seller.

### What Customers Actually Care About

Energy customers do not wake up wanting tokens. They care about:

- knowing what is owed;
- knowing who has paid;
- knowing whether collateral is sufficient;
- reducing dispute and reconciliation work;
- managing counterparty credit exposure;
- having clean audit evidence;
- avoiding operational surprises during settlement.

### V2 Problem Statement

> Brazilian bilateral energy settlement lacks a shared, programmable evidence layer for obligations, collateral, payments, and audit trails.

That is the problem EnergyPay should solve first.

## 3. Customer

### Primary ICP

The best first customer is a **mid-sized Brazilian energy commercializer or structured energy desk**.

Ideal characteristics:

- active in the ACL/free energy market;
- manages multiple bilateral contracts;
- has recurring monthly settlement workflows;
- monitors PLD exposure and counterparty risk;
- uses spreadsheets or semi-manual controls alongside ERP/back-office systems;
- has settlement, treasury, risk, or operations pain;
- can run a pilot without full market-wide adoption;
- has a champion in risk, treasury, operations, or trading.

### Secondary ICP

EnergyPay can later expand to:

- generators with bilateral offtake contracts;
- large consumers in the free market;
- energy consultants and retail agents managing client settlement;
- structured energy desks;
- treasury/risk teams at energy companies;
- receivable investors, once legal structure exists.

### Initial Buyer

Likely buyers:

- Head of Trading;
- Head of Risk;
- CFO or Treasury;
- COO or Back-office Operations;
- Innovation lead attached to a business unit.

### Daily Users

Daily users:

- settlement analyst;
- contract manager;
- treasury analyst;
- risk analyst;
- compliance/audit reviewer.

### First Adoption Wedge

The first customer should not need to replace existing systems. EnergyPay should run as a **shadow settlement and collateral evidence layer** for 2-3 settlement cycles.

The adoption question is:

> Which customer will run a real or shadow settlement workflow through EnergyPay twice?

## 4. MVP

### MVP Name

**EnergyPay Settlement Pool MVP**

### MVP Goal

Prove that EnergyPay can reduce settlement uncertainty for one bilateral energy workflow.

### MVP Scope

The MVP should include:

#### 1. Counterparty Workspace

- buyer and seller profiles;
- contract reference;
- role-based access;
- approved wallets/accounts;
- settlement asset settings;
- collateral rule settings.

#### 2. Contract and Obligation Registry

- contract ID;
- delivery period;
- settlement date;
- obligation amount;
- invoice/reference document hash;
- PLD/CMO reference snapshot, if relevant;
- due date;
- status.

#### 3. Collateral Dashboard

- required collateral;
- posted collateral;
- coverage ratio;
- deficiency alerts;
- release status;
- collateral history.

#### 4. Stellar Payment Execution

- support testnet and controlled mainnet flows;
- use XLM, USDC on Stellar, or a regulated/stable issued asset where practical;
- generate memo/reference;
- capture transaction hash, ledger, timestamp, source, destination, asset, and amount.

#### 5. Audit Evidence Export

- PDF/CSV/JSON export;
- contract reference;
- settlement obligation;
- payment transaction proof;
- collateral state before and after settlement;
- Stellar Expert link;
- timestamp and approval trail.

#### 6. Permission and Approval Controls

- buyer, seller, operator, auditor roles;
- wallet allowlists;
- approval flow for high-value payment;
- audit log for changes.

### MVP Should Exclude

Do not include in V2 MVP:

- public marketplace;
- secondary trading;
- retail investor access;
- automated liquidation of real collateral;
- fractionalized electricity contract tokens;
- public yield products;
- undercollateralized lending;
- complex clearinghouse claims;
- claims that EnergyPay replaces CCEE settlement.

### MVP Success Criteria

The MVP works if:

- 1-2 counterparties complete a shadow settlement cycle;
- users can generate a usable audit evidence package;
- collateral visibility changes risk/operations behavior;
- Stellar transaction evidence is accepted as useful;
- the customer agrees to run a second cycle;
- a buyer sees enough value to pay or sign an LOI.

## 5. Why Stellar

### Stellar Fit

Stellar is relevant because EnergyPay is fundamentally about recurring financial settlement.

Stellar provides:

- low-cost transactions;
- fast settlement;
- issued assets;
- stablecoin rails;
- ledger-based audit evidence;
- programmable value movement;
- Soroban smart contracts;
- composability with ecosystem wallets, escrow tools, liquidity infrastructure, and RWA primitives.

### What Stellar Adds Beyond a Database

A database can store obligations. Stellar adds:

- independently verifiable payment proof;
- asset movement tied to contract references;
- public ledger finality for settlement events;
- programmable escrow/collateral logic;
- interoperability with wallets and stablecoins;
- future permissioned liquidity paths.

### What Should Stay Off-Chain

EnergyPay should not put sensitive contract terms fully on-chain.

Keep off-chain:

- full contract documents;
- confidential prices;
- private volumes;
- counterparty-sensitive commercial terms;
- invoice files;
- dispute documents;
- personal or sensitive company data.

Put on-chain:

- payment events;
- collateral lock/release events;
- settlement references;
- hashes of documents;
- asset movements;
- audit checkpoints.

### Ecosystem Primitives To Reuse

EnergyPay should compose existing Stellar infrastructure:

- **Trustless Work:** escrow and milestone-style collateral patterns.
- **Blend:** collateral and risk-pool design patterns for later receivable finance.
- **BENJI:** benchmark for regulated RWA credibility and tokenized treasury collateral thinking.
- **LOBSTR / wallet tools:** account access, signing, multisig patterns.
- **Decaf-like UX:** simple payment links and non-crypto onboarding.
- **Aquarius:** later liquidity incentives, only after legal transferability.
- **Vanna:** long-term reference for margin and capital efficiency, not MVP.

## 6. Settlement Pool Architecture

### Architecture Principle

EnergyPay V2 should use a hybrid architecture:

> Off-chain legal and commercial records, on-chain payment and collateral evidence.

### Core Components

#### 1. EnergyPay Application Layer

Handles:

- user accounts;
- company workspaces;
- contract metadata;
- settlement schedules;
- obligation status;
- dashboards;
- exports;
- approvals;
- audit logs.

#### 2. Off-Chain Contract Repository

Stores or references:

- bilateral contract files;
- invoice documents;
- collateral agreements;
- legal terms;
- dispute documentation;
- PLD/CMO reference snapshots.

Only hashes or references should be written on-chain.

#### 3. Settlement Engine

Creates:

- obligation ID;
- due date;
- amount;
- settlement asset;
- memo/reference;
- payment instruction;
- approval workflow.

#### 4. Stellar Payment Layer

Executes:

- payment from buyer/collateral account to seller/settlement account;
- transaction proof capture;
- event indexing;
- Stellar Expert link generation.

#### 5. Soroban Collateral Escrow

Controls:

- collateral deposit;
- collateral lock;
- release;
- claim/call state;
- role permissions;
- event logs.

The first version can use simple states before adding advanced margin logic.

#### 6. Oracle/Data Reference Layer

Uses PLD/CMO/ONS data cautiously:

- first for dashboard and exposure reference;
- later for collateral calculations;
- only much later for automatic contract actions.

Oracle data should include source, timestamp, version, and fallback rules.

#### 7. Evidence Package Generator

Generates:

- transaction proof;
- obligation summary;
- collateral status;
- document hashes;
- approval trail;
- export for accounting/audit/legal teams.

### Settlement Lifecycle

1. Workspace created for buyer and seller.
2. Contract reference registered.
3. Monthly settlement obligation created.
4. Required collateral calculated or entered.
5. Buyer posts collateral or confirms external guarantee.
6. Collateral status becomes covered, deficient, or pending.
7. Settlement payment is initiated.
8. Stellar transaction is executed and indexed.
9. Collateral is released, reduced, or maintained.
10. Audit evidence package is exported.

## 7. Collateral Model

### V2 Collateral Philosophy

Start with **visibility and escrow**, not complex liquidation.

The first product should answer:

- what collateral is required?
- what collateral is posted?
- is the obligation covered?
- when can collateral be released?
- what evidence supports the collateral state?

It should not start by automatically liquidating counterparties.

### Collateral Types

Potential accepted collateral:

- USDC on Stellar;
- XLM for pilot/testing;
- issued BRL stable asset, if available through compliant partner;
- tokenized treasury/cash-management assets, only if legally accessible;
- external bank guarantee reference, tracked off-chain with hash/evidence;
- EPWR only if its legal purpose is clearly defined.

### Collateral States

Use simple, auditable states:

- **Pending:** collateral expected but not posted.
- **Posted:** collateral deposited or externally confirmed.
- **Locked:** collateral reserved for a specific obligation.
- **Deficient:** coverage below required threshold.
- **Released:** collateral returned after settlement.
- **Called:** collateral subject to claim after default or non-payment.
- **Disputed:** release or claim paused pending resolution.

### Coverage Rules

Pilot rule:

- required collateral equals 100%-120% of current settlement obligation;
- threshold configured per bilateral agreement;
- PLD exposure can be shown as an informational risk indicator first;
- automatic margin calls should come after legal validation.

### Legal Model

EnergyPay must define whether collateral is:

- informational only;
- contractually pledged;
- escrowed in a smart contract;
- held by a third party;
- controlled by counterparties through multisig;
- subject to legal pledge/guarantee rules.

The smart contract cannot replace the legal agreement. It should implement the agreed operational flow.

### Token Model

Do not lead with a speculative EPWR token.

Acceptable V2 token concepts:

- non-transferable settlement receipt;
- collateral position record;
- API credit;
- permissioned receivable claim after legal structuring.

Avoid:

- public tradable electricity futures token;
- yield-bearing pooled token without regulatory review;
- fractionalized energy contract sold to retail users.

## 8. Revenue Model

### Revenue Principle

Charge for operational value before charging for liquidity.

EnergyPay should monetize:

- settlement confidence;
- audit readiness;
- collateral visibility;
- workflow automation;
- institutional reporting.

### Initial Revenue Streams

#### 1. SaaS Subscription

Monthly fee by company/workspace.

Possible tiers:

- pilot tier for 1-3 contracts;
- professional tier for multiple counterparties;
- enterprise tier for custom workflows, approvals, and integrations.

#### 2. Settlement Workflow Fee

Small fee per settlement obligation or completed settlement package.

Example:

- fee per registered obligation;
- fee per completed payment evidence package;
- fee per counterparty workspace.

#### 3. Collateral Management Fee

Fee for collateral monitoring, escrow setup, and evidence generation.

This should not be framed as yield or investment management.

#### 4. API/Data Fee

Paid access to:

- PLD/CMO reference snapshots;
- risk dashboard data;
- settlement evidence API;
- reconciliation exports;
- x402-style machine payments for energy data.

#### 5. Enterprise Integration Fee

Charge for:

- ERP/accounting integration;
- custom reports;
- treasury approval flows;
- audit integrations;
- wallet/custody integration.

### Future Revenue Streams

Only after compliance validation:

- receivable tokenization fee;
- permissioned transfer fee;
- marketplace/listing fee for qualified counterparties;
- collateral optimization fee;
- financing origination fee.

### Revenue To Avoid Initially

Avoid early reliance on:

- token speculation;
- public trading fees;
- yield spread;
- liquidation penalties;
- retail investor activity.

## 9. SCF Roadmap

### Recommended SCF Category

Best fit:

> SCF Build Award, Integration Track.

Reason:

EnergyPay can integrate existing Stellar primitives into a specific Brazilian energy settlement workflow.

Secondary fit:

> Build Award, Open Track.

Use Open Track only if the proposal emphasizes novel energy RWA settlement rather than integration.

### Recommended Grant Ask

Recommended ask:

> $75,000 in XLM.

Acceptable range:

> $65,000-$90,000.

Do not ask for $150,000 until EnergyPay has a pilot LOI, legal memo, working Soroban collateral demo, and stronger transaction projections.

### SCF Narrative

EnergyPay should pitch:

> Build and pilot a Soroban-enabled collateralized settlement MVP for Brazilian bilateral electricity contracts, with Stellar payment evidence, contract-linked audit exports, PLD reference data, and permissioned counterparty dashboards.

### SCF Milestones

#### Milestone 1: Product and Compliance Definition

Deliverables:

- final MVP spec;
- ICP and user journey;
- legal taxonomy memo;
- on-chain/off-chain architecture;
- pilot partner shortlist;
- token object definitions.

#### Milestone 2: Testnet Settlement MVP

Deliverables:

- counterparty workspace;
- contract/obligation registry;
- Stellar testnet payment flow;
- transaction evidence capture;
- audit export.

#### Milestone 3: Soroban Collateral Prototype

Deliverables:

- deposit, lock, release, claim, and dispute states;
- role permissions;
- event logs;
- testnet demo;
- integration plan with Trustless Work-style escrow primitives.

#### Milestone 4: Pilot and Mainnet Readiness

Deliverables:

- shadow settlement pilot with one real energy workflow;
- mainnet-ready evidence flow;
- transaction metrics dashboard;
- pilot report;
- stablecoin/BRL settlement roadmap.

### SCF Success Metrics

Report:

- number of counterparties;
- number of contracts registered;
- settlement obligations created;
- Stellar transactions generated;
- Soroban contract invocations;
- settlement value processed;
- collateral events tracked;
- audit packages exported;
- reconciliation time reduction;
- repeat pilot usage.

## 10. 12 Month Plan

### Months 1-2: Focus and Validation

Goals:

- narrow V2 positioning;
- validate customer pain;
- identify pilot partner;
- define legal boundaries.

Deliverables:

- 15-20 customer discovery interviews;
- ICP memo;
- MVP workflow map;
- legal taxonomy draft;
- custody and wallet model options;
- no public claims about tradable electricity futures.

Success gate:

- one customer agrees to shadow settlement exploration.

### Months 3-4: MVP Build

Goals:

- build the bilateral settlement workspace;
- make Stellar evidence useful to non-crypto users;
- implement basic collateral tracking.

Deliverables:

- counterparty workspace;
- settlement obligation registry;
- collateral dashboard;
- Stellar testnet payment proof;
- wallet allowlist;
- audit export;
- basic approval roles.

Success gate:

- one full shadow settlement cycle can be completed in the product.

### Months 5-6: Pilot 1

Goals:

- run the MVP against a real or realistic bilateral settlement workflow;
- measure operational value.

Deliverables:

- 1-2 pilot counterparties;
- 2 settlement cycles tracked;
- settlement evidence exports;
- collateral coverage reports;
- user feedback from operations/risk/treasury.

Success gate:

- customer agrees to continue, pay, or introduce another counterparty.

### Months 7-8: Soroban Collateral

Goals:

- move from collateral visibility to programmable escrow;
- keep legal scope controlled.

Deliverables:

- Soroban escrow prototype;
- deposit/lock/release/claim/dispute states;
- role-based permissions;
- event indexing;
- legal memo on enforceability assumptions.

Success gate:

- collateral model maps to a real bilateral agreement.

### Months 9-10: Product Hardening

Goals:

- prepare for institutional reliability;
- reduce operational and custody risk.

Deliverables:

- approval workflows;
- audit logs;
- KYB/wallet allowlist process;
- CSV/API exports;
- incident and dispute workflow;
- custody/key-management plan;
- ERP/accounting integration path.

Success gate:

- routine settlement events can run without founder-managed operations.

### Months 11-12: Expansion and Funding Readiness

Goals:

- prove repeat usage;
- prepare for SCF/ecosystem funding or strategic partnerships;
- decide whether receivable tokenization is viable.

Deliverables:

- 3-5 institutional pilot participants targeted;
- recurring settlement volume;
- Stellar transaction metrics;
- pilot case study;
- stablecoin/BRL settlement plan;
- receivable tokenization feasibility memo.

Success gate:

- at least one customer is willing to pay or sign a production LOI.

## 11. Strategic Advisor Positioning

### Personal Positioning

The EnergyPay founder should position as a strategic bridge between energy markets and Stellar infrastructure:

> I understand the real workflows behind electricity commercialization: bilateral contracts, settlement, guarantees, PLD exposure, counterparty credit, and operational reconciliation. My value is translating those workflows into practical Stellar use cases that generate real settlement, collateral, and audit transactions without overpromising regulatory shortcuts.

### Unique Advantage

The strategic advantage is not simply "I know blockchain." It is:

- 15+ years in Brazilian electricity commercialization;
- direct knowledge of bilateral energy contracts;
- understanding of PLD risk and structured products;
- experience with counterparty exposure and guarantees;
- ability to identify which parts of the workflow belong on-chain;
- ability to speak to both energy professionals and Stellar builders.

### Core Message for Stellar

Stellar should care about EnergyPay because:

- it brings a serious Brazilian B2B commodity workflow to the ecosystem;
- it can generate recurring institutional transactions;
- it uses Stellar's core strengths in payments, issued assets, and auditability;
- it creates a path toward permissioned RWA liquidity without starting from speculation;
- it demonstrates how Stellar can support energy and commodity settlement beyond consumer payments.

### Interview/Advisor Soundbites

- "The first product is settlement confidence, not speculative liquidity."
- "Energy companies do not wake up wanting tokens. They wake up wanting lower settlement risk."
- "A token is only useful if the legal claim and operational workflow are clear."
- "Stellar's advantage here is low-cost programmable settlement, not abstract decentralization."
- "Commodity tokenization should move from evidence, to collateral, to receivables, to liquidity. Not the other way around."
- "Brazil is not just an emerging market story. It is a sophisticated energy and payments market."

## Final Recommendation

EnergyPay V2 should be built as an institutional settlement product first and a tokenized energy liquidity product later.

The correct first wedge is:

> Monthly bilateral contract settlement with collateral coverage monitoring and Stellar transaction evidence.

The next 12 months should prove:

- real customer pain;
- repeated settlement workflow usage;
- useful audit evidence;
- clear collateral rules;
- measurable Stellar transactions;
- legal boundaries for tokenized receivables.

If EnergyPay can prove that, it becomes a credible Stellar ecosystem project, a strong SCF candidate, and a practical example of commodity tokenization done in the right order.
