# EnergyPay SCF Strategy

Perspective: Stellar ecosystem strategist using recent SCF winner patterns.

Note: the requested `stellar-build /scf-round-watcher` skill was not available as a callable tool in this session. This review uses current public SCF pages, the SCF Handbook, recent awarded project pages, and the EnergyPay context developed in prior reviews.

## Executive Summary

EnergyPay is fundable in principle, but probably not at maximum grant size today.

The concept fits SCF because it brings a real-world, recurring settlement workflow to Stellar: bilateral electricity contracts in Brazil, collateral visibility, payment evidence, and eventually tokenized receivables. Recent SCF winners show that the fund is willing to back regulated RWA, infrastructure, stablecoin settlement, milestone escrow, API monetization, wallets, compliance, and financial protocols.

However, EnergyPay must sharpen its application before applying. The current narrative is too broad: tokenized future electricity contracts, collateralized settlement pools, oracle integrations, API payments, EPWR assets, dashboards, and liquidity. SCF reviewers will likely ask: what exactly is being built with this award, who will use it, what Stellar transactions will it create, and what legal/compliance boundaries make it safe?

Recommended strategy:

> Apply for a focused SCF Build award to build a permissioned Stellar/Soroban collateralized settlement MVP for Brazilian bilateral energy contracts, not a public tokenized electricity futures market.

Recommended grant size today: **$65,000-$90,000 in XLM**, with a stronger chance around **$75,000** if the milestone plan is crisp.

Estimated probability of funding today:

- As currently positioned: **25%-35%**
- With tighter MVP, pilot partner, legal taxonomy, and ecosystem integration plan: **50%-65%**
- With signed pilot LOI and a working Soroban escrow/testnet demo: **65%-75%**

## Recent SCF Context

SCF Build currently allows awards up to **$150,000 in XLM** and is structured around Open, Integration, and RFP tracks. SCF 7.0, launched in January 2026, split Build into:

- **Open Track:** experienced teams building novel use cases;
- **Integration Track:** teams incorporating existing ecosystem solutions into products;
- **RFP Track:** dev tools responding to active requests for proposals.

The SCF Handbook also emphasizes ecosystem value, alignment, team capability, readiness, and evidence of traction. For previously funded projects, it explicitly values traction and on-chain metrics. Even for new projects, the direction is clear: SCF wants credible teams that can create real on-chain impact, not just broad concepts.

Recent funded examples relevant to EnergyPay include:

- **Eara:** regulated RWA engine on Soroban, $90k in SCF #40.
- **DeFarm:** agricultural traceability and farm-asset liquidity, $90k in SCF #40 after multiple prior attempts.
- **Boundless:** milestone-based trustless funding using Trustless Work, $110k in SCF #40.
- **ApiCharge:** Stellar/Soroban-based API monetization, $79k in SCF #40.
- **Legasi:** institutional Lombard lending infrastructure, $93.66k in SCF #40.
- **Regulated BRL Settlement for FX and Institutional Payments on Stellar:** Financial Protocols winner in SCF #42.
- **VANK Anchor:** USDC-COP on/off-ramp for Stellar, Financial Protocols winner in SCF #43.
- **Stellar Oracle Shield by Sun Zu Lab:** Developer Tooling winner in SCF #43.
- **Confidential Transfers and Balances:** privacy and selective disclosure infrastructure, $150k in SCF #40.
- **Stellar Passport:** embedded wallet/passkey onboarding, $150k in SCF #40.

## 1. Which Winning Projects Are Most Similar to EnergyPay

### Eara: European Regulated RWA Ecosystem

Most similar on:

- regulated RWA positioning;
- tokenized/digitalized financial assets;
- Soroban infrastructure;
- need for compliance credibility.

Why it matters:

Eara shows SCF will fund regulated RWA infrastructure when the team can frame the legal/business model credibly. EnergyPay should learn from this: regulated RWA claims need precision, not hype.

Difference:

Eara appears to start from regulated investment asset digitalization. EnergyPay starts from energy-market settlement operations. EnergyPay's market is more specialized, which is an advantage if the workflow is validated and a weakness if reviewers cannot understand the regulatory pathway.

### DeFarm

Most similar on:

- real-world asset data;
- sector-specific traceability;
- turning verified operational data into finance-ready assets;
- non-crypto industry users.

Why it matters:

DeFarm's funded version came after multiple earlier unsuccessful submissions. That suggests SCF may reward persistence and refinement when a vertical RWA project becomes clearer.

Difference:

DeFarm's agricultural data/traceability story is easier to understand than electricity derivatives/collateralized settlement. EnergyPay must simplify the narrative.

### Boundless

Most similar on:

- milestone-based fund flows;
- escrow-like settlement;
- Trustless Work integration;
- accountability and transparent disbursement.

Why it matters:

Boundless won by composing an existing Stellar ecosystem primitive, Trustless Work, into a higher-level application. EnergyPay should do the same: use an existing escrow primitive or explicitly integrate with Trustless Work instead of promising custom collateral infrastructure from scratch.

Difference:

Boundless addresses a broad Web3 funding workflow with intuitive milestones. EnergyPay addresses a narrower institutional energy workflow, which is less immediately accessible but potentially higher value per customer.

### Legasi

Most similar on:

- institutional asset-backed credit;
- collateralized lending logic;
- financial protocol category;
- serious TradFi-style positioning.

Why it matters:

Legasi suggests SCF is open to institutional credit products if they are structured clearly. EnergyPay's collateralized settlement pools can fit this pattern, but the legal enforceability and custody model must be clearer.

### ApiCharge

Most similar on:

- x402-adjacent/API payment logic;
- monetization of digital services;
- Stellar/Soroban settlement of machine-readable agreements.

Why it matters:

EnergyPay includes an energy-data/API monetization angle. That piece could be a strong secondary module, especially for paid PLD/CMO/risk data access, but it should not distract from the settlement MVP.

### Regulated BRL Settlement for FX and Institutional Payments

Most similar on:

- Brazil;
- regulated settlement;
- institutional payment flows;
- financial protocol category.

Why it matters:

This is probably one of the most strategically relevant comparables. It shows SCF has funded Brazil-facing regulated settlement infrastructure. EnergyPay should position itself as complementary: a vertical energy settlement workflow that could eventually use BRL settlement rails.

### Stellar Oracle Shield by Sun Zu Lab

Most similar on:

- oracle/risk infrastructure;
- data reliability;
- support for DeFi and financial protocols.

Why it matters:

EnergyPay depends on PLD/CMO/ONS data. If oracle-triggered collateral or settlement logic is part of the MVP, reviewers will expect robust data integrity, fallback, and dispute handling.

## 2. Why They Won

Recent SCF winners appear to win for one or more of these reasons:

### Clear Ecosystem Value

Winning projects usually show how they make Stellar more useful:

- more users;
- more transactions;
- better developer tooling;
- stronger liquidity;
- better compliance;
- improved onboarding;
- new asset classes;
- integration with existing Stellar primitives.

EnergyPay must explicitly quantify its ecosystem value:

- settlement transactions per contract per month;
- collateral deposit/release transactions;
- Soroban invocations;
- stablecoin settlement volume;
- new institutional accounts;
- energy-market partners onboarded.

### Specific, Buildable Scope

Winners like ApiCharge, Boundless, Stellar Passport, and Confidential Transfers have crisp build surfaces. EnergyPay needs to move from "tokenize energy contracts" to "build collateralized settlement workspace for bilateral contracts."

### Strong Fit With Stellar Primitives

SCF favors projects where Stellar is not ornamental. The best winners use Stellar for payments, custody, smart contracts, liquidity, compliance, wallets, or developer infrastructure.

EnergyPay should show:

- Stellar settlement proof;
- Soroban collateral escrow;
- issued assets or stablecoin settlement;
- Trustless Work integration or escrow pattern;
- wallet/passkey/allowlist design;
- audit evidence tied to ledger events.

### Credible Team-Market Fit

EnergyPay has this. A Brazilian energy market professional with 15+ years in commercialization, bilateral contracts, PLD risk, counterparty risk, and structured products is a real advantage.

But team-market fit must be converted into execution evidence:

- pilot LOI;
- shadow settlement case;
- real counterparty interviews;
- mock contract workflow;
- legal memo;
- mainnet/testnet transactions.

### Ecosystem Reuse

Boundless is a good example: it builds on Trustless Work. EnergyPay should not look isolated. It should name the ecosystem pieces it will integrate:

- Trustless Work for escrow/collateral logic;
- Stellar Asset Contract for issued assets;
- Stellar stablecoins for settlement;
- wallet/passkey tooling for signing;
- oracle infrastructure where appropriate;
- future Blend/Aquarius relevance only after legal transferability exists.

## 3. Which SCF Category Fits EnergyPay

### Best Fit: Build Award, Integration Track

The Integration Track is likely the strongest fit if EnergyPay commits to building on existing Stellar ecosystem infrastructure.

Recommended positioning:

> EnergyPay integrates Stellar payments, Soroban escrow, Trustless Work-style collateral workflows, and energy-market data to create a permissioned settlement MVP for Brazilian bilateral electricity contracts.

This helps reviewers see EnergyPay as an ecosystem-composing application, not a silo.

### Secondary Fit: Build Award, Open Track

Open Track could fit if EnergyPay emphasizes novelty:

- energy settlement vertical;
- Brazilian free energy market;
- PLD-aware collateral;
- RWA settlement rights;
- institutional recurring workflow.

But Open Track may invite harder scrutiny on readiness and uniqueness. Integration Track is more practical if EnergyPay can show clear dependency on existing primitives.

### Not Best Fit Today: RFP Track

Unless an active SCF RFP specifically asks for RWA settlement, energy markets, compliance tooling, or oracle infrastructure, EnergyPay should not apply as RFP.

### Supporting Programs Later

After Build funding:

- **Audit Bank:** for Soroban collateral contracts.
- **Liquidity Award:** only after legally compliant transferable assets exist.
- **Growth Hack / accelerator support:** after pilot usage and repeat settlement metrics.

## 4. Strengths of EnergyPay Relative to Recent Winners

### Stronger Real-World Domain Expertise

Many SCF projects are crypto-native. EnergyPay has a founder with deep domain expertise in a specific regulated market. That is rare and valuable.

### Clear Recurring Transaction Potential

Bilateral electricity contracts settle repeatedly. If EnergyPay works, it can create recurring monthly activity rather than one-time onboarding.

### Institutional Use Case

SCF has funded many consumer wallets, payment apps, and general DeFi tools. EnergyPay offers an institutional vertical with high-value workflows.

### Brazil-Specific Strategic Relevance

Brazil is a major market for both payments innovation and energy commercialization. EnergyPay could help Stellar enter a serious B2B energy workflow.

### Natural Fit With Stellar's Payment DNA

EnergyPay is not forcing Stellar into an unrelated use case. Settlement, collateral movement, issued assets, and audit trails fit Stellar well.

### RWA Without Immediate Retail Speculation

If framed correctly, EnergyPay can be a serious RWA infrastructure project rather than a retail token sale. That is strategically attractive.

## 5. Weaknesses of EnergyPay Relative to Recent Winners

### Too Broad

EnergyPay currently spans too many modules:

- tokenized electricity contracts;
- settlement pools;
- collateral;
- oracle data;
- API payments;
- EPWR asset;
- dashboards;
- future liquidity.

Recent winners with strong odds tend to have a clearer award-specific deliverable.

### Regulatory Ambiguity

EnergyPay touches energy regulation, securities/derivatives law, payment regulation, virtual asset service rules, AML/KYB, custody, and data confidentiality. That is much heavier than many SCF applications.

### Unclear User Traction

SCF will want evidence that market participants want this. A technical demo is not enough for a regulated B2B workflow.

### Token Model Needs Work

EPWR and tokenized future electricity contracts must be defined precisely. Reviewers may be concerned if token rights, backing, redemption, transferability, and legal status are unclear.

### On-Chain Impact Not Quantified

EnergyPay must show transaction projections. For example:

- 1 contract creates 4-8 monthly ledger events;
- 10 pilot contracts create 40-80 monthly events;
- collateral top-ups create additional events;
- API payments create high-frequency microtransactions.

### Custody and Key Management

Institutional settlement requires credible wallet/custody design. Platform-managed encrypted keys may not be enough for a serious SCF proposal.

## 6. What Must Be Improved Before Applying

### 1. Narrow the MVP

Apply for one thing:

> A permissioned collateralized settlement MVP for Brazilian bilateral electricity contracts.

Do not apply for a public tokenized electricity futures marketplace.

### 2. Get One Pilot Signal

Before applying, secure at least one of:

- signed LOI from an energy commercializer/generator;
- written pilot commitment;
- anonymized discovery notes from 10+ market participants;
- shadow-settlement dataset from a real contract structure.

### 3. Produce a Legal Taxonomy Memo

Define each object:

- settlement receipt;
- collateral position;
- EPWR asset;
- receivable claim;
- API credit;
- oracle data proof.

For each, state whether it is transferable, redeemable, yield-bearing, regulated, permissioned, or purely informational.

### 4. Integrate Existing Stellar Primitives

The application should say:

- escrow/collateral logic will reuse or interoperate with Trustless Work-style Soroban escrow;
- payment execution uses Stellar assets/stablecoins;
- Stellar ledger events generate audit evidence;
- future liquidity may use ecosystem protocols only after compliance review.

### 5. Define On-Chain Metrics

Include a forecast:

- target pilot contracts;
- expected Stellar transactions;
- expected Soroban contract calls;
- settlement volume;
- collateral events;
- accounts created;
- audit exports generated.

### 6. Build a Testable Demo

Minimum demo:

- create bilateral contract;
- calculate settlement obligation;
- lock collateral in testnet/Soroban escrow;
- execute payment;
- release collateral;
- export evidence package with txHash and ledger references.

### 7. Simplify the Pitch

Replace:

> Tokenizing future electricity contracts and creating liquidity.

With:

> Reducing settlement and counterparty risk in Brazilian bilateral electricity contracts using Stellar payment proof and programmable collateral.

## 7. Probability of Being Funded Today

### Current Probability: 25%-35%

This assumes the application is submitted with the current broad positioning.

Reasons it could pass:

- strong founder-market fit;
- real B2B use case;
- Stellar settlement relevance;
- RWA and Brazil narratives are attractive;
- potential recurring on-chain activity.

Reasons it could fail:

- too broad;
- regulatory uncertainty;
- unclear pilot customer;
- unclear token legal status;
- weak ecosystem integration plan;
- not enough proof of demand.

### Improved Probability: 50%-65%

With these improvements:

- focused MVP;
- pilot LOI;
- legal taxonomy;
- Trustless Work/Soroban escrow integration plan;
- testnet demo;
- transaction forecast;
- $65k-$90k budget.

### Strong Probability: 65%-75%

With these additional signals:

- one real energy market participant committed to shadow settlement;
- live demo on testnet or mainnet;
- clear stablecoin settlement path;
- compliance advisor named;
- one Stellar ecosystem partner identified;
- public documentation showing how the product creates on-chain impact.

## 8. Recommended Grant Size

### Recommended Ask: $75,000

This is the best balance between ambition and credibility.

Why:

- recent comparable awards for focused products cluster around $79k-$110k;
- EnergyPay has heavier domain complexity but less proven traction;
- asking below the $150k maximum signals discipline;
- $75k is enough to build a credible MVP and pilot without overpromising.

### Acceptable Range

**$65,000-$90,000**

Use the range depending on readiness:

- $65k if no pilot LOI yet;
- $75k with a clear demo and strong milestone plan;
- $90k with pilot LOI, legal memo, and ecosystem integration commitment.

### Avoid Asking For $150,000 Today

A $150k ask would be difficult to justify unless EnergyPay has:

- real pilot customer;
- detailed legal memo;
- working Soroban contracts;
- credible custody model;
- clear transaction projections;
- production-ready roadmap;
- named ecosystem integrations.

## Suggested SCF Milestone Plan

### Tranche 0: Product and Compliance Definition

Budget: 10%

Deliverables:

- final MVP spec;
- ICP and user journey;
- legal taxonomy memo;
- Stellar architecture plan;
- pilot partner outreach summary.

### Tranche 1: Testnet Settlement MVP

Budget: 20%

Deliverables:

- contract workspace;
- settlement obligation registry;
- Stellar testnet payment flow;
- collateral status model;
- audit evidence export.

### Tranche 2: Soroban Collateral Prototype

Budget: 30%

Deliverables:

- Soroban escrow/collateral contract;
- deposit/lock/release/claim states;
- role-based permissions;
- event indexing;
- demo settlement cycle.

### Tranche 3: Pilot and Mainnet Readiness

Budget: 40%

Deliverables:

- shadow settlement pilot with at least one energy-market workflow;
- mainnet-ready payment evidence flow;
- transaction metrics dashboard;
- pilot report;
- plan for stablecoin/BRL settlement integration.

## Recommended Application Narrative

### One-Liner

EnergyPay is a Stellar-based settlement and collateral workspace for Brazilian bilateral electricity contracts, using Stellar payments and Soroban escrow to create verifiable settlement evidence and reduce counterparty risk.

### Why Stellar

Stellar gives EnergyPay:

- low-cost recurring settlement transactions;
- issued assets and stablecoin rails;
- ledger-based audit evidence;
- Soroban collateral logic;
- ecosystem escrow, wallet, and compliance primitives.

### Why Now

Brazil's free energy market is expanding, bilateral settlement complexity is increasing, and market participants need better tools for collateral, payment confirmation, and auditability.

### What SCF Funds

SCF funds the first production-grade MVP:

- permissioned bilateral settlement workspace;
- Soroban collateral escrow prototype;
- audit evidence package;
- pilot with a real or shadow Brazilian energy contract workflow.

## Final Recommendation

EnergyPay should apply to SCF after one short preparation sprint.

Before applying, complete:

- focused MVP brief;
- legal taxonomy memo;
- simple testnet demo;
- pilot LOI or documented discovery;
- transaction forecast;
- integration plan with existing Stellar primitives.

Best SCF fit:

> Build Award, Integration Track.

Recommended ask:

> $75,000 in XLM, with a range of $65,000-$90,000 depending on pilot readiness.

Funding verdict:

> Fundable, but not yet obvious. EnergyPay's strongest path is to prove it can turn a real Brazilian energy settlement workflow into recurring Stellar settlement, collateral, and audit transactions.

## Sources Reviewed

- SCF homepage: https://communityfund.stellar.org/
- SCF Awards page: https://communityfund.stellar.org/awards
- SCF funded projects: https://communityfund.stellar.org/projects
- SCF Handbook: https://stellar.gitbook.io/scf-handbook
- SCF #40 recap: https://medium.com/stellar-community/scf-40-round-recap-c01b44d85a04
- DeFarm project page: https://communityfund.stellar.org/project/defarm-tuy
- Eara project page: https://communityfund.stellar.org/project/eara-european-regulated-rwa-ecosystem-dmu
- Boundless project page: https://communityfund.stellar.org/project/boundless-xqk
- ApiCharge project page: https://communityfund.stellar.org/project/apicharge-djv
