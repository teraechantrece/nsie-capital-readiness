# NSIE Credit Regulatory Intelligence — 2026–2027

**Module:** Credit Regulatory Intelligence (CRI)  
**Parent:** NSIE Credit Intelligence System  
**Snapshot date:** 2026-12-21  
**Implementation posture:** Read-only, evidence-first, human approval required  
**Status:** Research-backed specification and official-source snapshot; not legal advice and not yet a production runtime integration.

## 1. Purpose

Add a regulatory intelligence layer to the existing Credit Intelligence System without replacing its Credit Report Intake, Three-Bureau Reconciliation, Credit Audit Engine, Negative Account Analyzer, Dispute Evidence Engine, Credit Score Simulator, Lender Approval Simulator, or Credit Improvement Planner.

CRI converts authoritative legal and enforcement sources into versioned, traceable facts. It must never infer that a debt is invalid, that a tradeline must be deleted, or that a collector is prohibited solely because of a fuzzy company-name match.

## 2. Deliverables in this change

- `data/ftc_banned_debt_collectors_2026-12-21.csv`: complete snapshot of all **242 entries** on the FTC's official Banned Debt Collectors page at capture time, preserving each published entity name, case URL and order URL.
- This specification: Florida legal rules, source hierarchy, monitoring design, account matching, evidence states, and release gates.

The FTC describes these listed companies and people as banned by federal court orders from participating in the business of debt collection. The registry includes companies, individuals, DBAs and aliases; 242 entries does **not** mean 242 separate operating collection companies. Every underlying order must be reviewed for the exact persons/entities, definitions, exceptions and scope. Source: https://www.ftc.gov/legal-library/browse/cases-proceedings/banned-debt-collectors/list

## 3. Florida legal baseline (2026 Statutes)

### 3.1 Florida Consumer Collection Practices Act (FCCPA)

Primary statutes: Fla. Stat. §§ 559.55–559.785.

- **§ 559.55 — definitions.** Defines consumer debt, consumer collection agency and debt collector. The Florida definition is not identical to the federal FDCPA definition; evaluate the applicable statute independently.
- **§ 559.553 — registration.** A consumer collection agency generally must register in Florida and maintain a valid registration. Statutory exemptions include original creditors, Florida Bar members, specified financial institutions and affiliates, licensed real-estate brokers, insurance companies, consumer finance companies and certain other categories. Never flag non-registration without first testing every potentially applicable exemption.
- **§ 559.555 — procedure/renewal.** Registration applications, control-person disclosures, changes and annual renewal requirements apply. Check current Florida Office of Financial Regulation records; a name search alone is not conclusive.
- **§ 559.565 — state enforcement.** Use the current statute and OFR records for enforcement consequences; do not equate a missing search result with proof of unlawful operation.
- **§ 559.72 — prohibited practices.** Examples include impersonating law enforcement/government, threats of violence, improper employer contact, disclosure of reasonably disputed debt without disclosing the dispute, harassment, profanity/abuse, knowingly asserting an illegitimate debt or nonexistent right, simulating legal process, falsely implying attorney involvement, public debtor lists, refusal to identify the collector when requested, communications between 9 p.m. and 8 a.m. in the debtor's time zone (subject to statutory text), and certain contacts when represented by counsel. Evaluate exact facts and statutory elements.
- **§ 559.77 — civil remedies.** Provides a private civil action for violations of § 559.72, actual damages and discretionary statutory damages up to $1,000, plus possible costs/fees and other relief; contains a two-year limitations period and a bona-fide-error provision. Treat remedy/limitations as attorney-review items, not automated legal conclusions.

Official sources:
- https://www.flsenate.gov/Laws/Statutes/2026/559.55
- https://www.flsenate.gov/Laws/Statutes/2026/559.553
- https://www.flsenate.gov/Laws/Statutes/2026/559.555
- https://www.flsenate.gov/Laws/Statutes/2026/559.565
- https://www.flsenate.gov/Laws/Statutes/2026/559.72
- https://www.flsenate.gov/Laws/Statutes/2026/559.77

### 3.2 Florida limitations periods — do not confuse with credit-reporting periods

Fla. Stat. § 95.11 (2026) distinguishes:
- **Five years:** actions on contracts, obligations or liabilities founded on a written instrument (§ 95.11(2)(b)).
- **Four years:** actions on contracts/obligations not founded on a written instrument, including store accounts (§ 95.11(3)(j)).
- **Three years:** an action to collect medical debt for services rendered by a facility licensed under Chapter 395; the period runs from the date the facility refers the medical debt to a third party for collection (§ 95.11(4)).
- **Twenty years:** an action on a judgment or decree of a court of record in Florida (§ 95.11(1)); other judgments require their own statutory classification.

These are litigation limitation periods, not the FCRA's obsolescence period and not automatic deletion rules. Determine the claim type, accrual date, governing law, tolling, payments/acknowledgments, judgment status and any special statutory provision before calculating a deadline. Do not assume a payment resets or revives a limitations period without legal authority specific to the facts.

Official source: https://www.flsenate.gov/Laws/Statutes/2026/95.11

### 3.3 Federal overlays

- **FDCPA / Regulation F:** 15 U.S.C. §§ 1692–1692p and 12 C.F.R. Part 1006. Scope depends on the statutory definition and facts; original creditors are not automatically covered as FDCPA debt collectors, though FCCPA and other laws may apply. Validation notice, dispute rights, communications, harassment, misrepresentation, time-barred litigation and furnishing-before-contact requirements must be tested against the current rule text.
- **FCRA:** 15 U.S.C. §§ 1681–1681x. Analyze accuracy, completeness, permissible purpose, reinvestigation and furnisher duties separately. Furnishers receiving CRA dispute notice have duties under § 1681s-2(b); direct-dispute rules have their own scope and exceptions. Inaccurate/incomplete/unverifiable information may require modification, deletion or blocking as appropriate after a legally sufficient investigation—not merely because a debt is disputed.
- **Medical debt:** CFPB's 2025 federal medical-debt rule was vacated on July 11, 2025. Do not implement it as a nationwide current ban. Evaluate FCRA requirements and any applicable state/local protections independently.
- **Credit-repair provider compliance:** CROA, 15 U.S.C. §§ 1679–1679j, governs covered credit-repair organizations, including prohibitions on deceptive claims, advance payment, written-contract and cancellation requirements. The Telemarketing Sales Rule has separate payment restrictions for covered telemarketed credit-repair services.

Official sources:
- https://www.consumerfinance.gov/rules-policy/debt-collection-practices-regulation-f-compilation/
- https://www.consumerfinance.gov/compliance/compliance-resources/other-applicable-requirements/debt-collection/debt-collection-rule-faqs/
- https://uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title15-section1681s-2
- https://www.ftc.gov/legal-library/browse/statutes/fair-credit-reporting-act
- https://www.consumerfinance.gov/rules-policy/final-rules/prohibition-on-creditors-and-consumer-reporting-agencies-concerning-medical-information-regulation-v/
- https://www.ftc.gov/legal-library/browse/statutes/credit-repair-organizations-act
- https://www.ftc.gov/business-guidance/resources/complying-telemarketing-sales-rule

## 4. Source hierarchy and monitoring

### Tier 1 — controlling/primary
1. Enacted federal statutes and current U.S. Code.
2. Current CFR / Federal Register final rules and effective-date notices.
3. Signed federal/state court orders, judgments, injunctions and docket entries.
4. Current Florida Statutes and Florida Administrative Code.
5. Official FTC, CFPB, Florida OFR, Florida Attorney General and other state AG enforcement records.

### Tier 2 — official explanatory material
Agency compliance guides, FAQs, annual reports, enforcement press releases and official registries. These help interpret or discover issues but do not override statutes, regulations or orders.

### Tier 3 — discovery only
News, trade publications, court-monitoring services and consumer complaints. They create leads, never final legal status.

### Monitoring schedule
- Daily: FTC banned-collector page and new FTC debt-collection cases; federal court order updates for open enforcement matters; CFPB enforcement/rule updates; Florida OFR enforcement/registration notices.
- Weekly: Florida AG and other state AG consumer-protection actions; federal/state court dockets for tracked entities; Federal Register proposed/final rules.
- Monthly: reconcile all source snapshots, aliases, status changes, superseded guidance and broken links.
- Event-driven: re-check source and court order immediately before any account-level recommendation.

Every source record must store: source URL, issuing authority, jurisdiction, source type, publication/effective/order date, retrieval timestamp, version/hash, document title, case/docket identifier, status, exact text excerpt, parser version, and reviewer.

### Change states
`PROPOSED` → `FINAL_PUBLISHED` → `EFFECTIVE` → `AMENDED` / `STAYED` / `VACATED` / `WITHDRAWN` / `EXPIRED`.

Court actions additionally need `TEMPORARY_RESTRAINING_ORDER`, `PRELIMINARY_INJUNCTION`, `CONSENT_ORDER`, `FINAL_JUDGMENT`, `PERMANENT_INJUNCTION`, `APPEAL_PENDING`, and `REVERSED`. Never translate an allegation, complaint, settlement proposal or temporary order into a permanent ban.

## 5. Account-level matching rules

### 5.1 Normalize without destroying source identity
Capture separately:
- exact displayed collector/furnisher name;
- legal entity name, DBA/alias, former name;
- corporate suffix and punctuation normalized name;
- state of formation, jurisdiction, address, phone, website/domain;
- NMLS/state registration identifiers where relevant;
- control persons and parent/subsidiary relationships only when supported by authoritative records;
- original creditor, current owner/debt buyer, servicer, collector, law firm and bureau furnisher as distinct roles.

Do not collapse similarly named businesses, people, subsidiaries or unrelated companies into one identity.

### 5.2 Match confidence
- **Exact legal-name + authoritative identifier:** candidate exact match; inspect order scope.
- **Exact name only:** possible match; human verification required.
- **Alias/DBA:** possible match only when the source order or authoritative corporate record establishes the relationship.
- **Fuzzy name / shared address / shared phone / common owner:** lead only; never a prohibited-entity determination.
- **No match:** no match found in this snapshot; not proof of authorization or good standing.

### 5.3 Prohibition gate
A `PROHIBITED_ENTITY_MATCH` can be assigned only after:
1. the named party matches the account actor, not merely a similarly named company;
2. the underlying signed order is retrieved and reviewed;
3. the order is current and not stayed, vacated, modified or reversed;
4. the exact party, affiliates, successor or conduct is within the order's scope;
5. the actor's role and conduct are within the prohibited activity;
6. a human reviewer records the rationale and supporting citations.

A registry hit does **not** automatically void the debt, establish ownership failure, require credit-bureau deletion, or prohibit a separate lawful owner from collecting through a permitted agent. Escalate for legal review.

### 5.4 Debt and tradeline checks
For each bureau/account, reconcile:
- original creditor and account type;
- current owner and chain of title/assignment where relevant;
- collector, servicer, law firm and furnisher roles;
- account number (masked), dates opened/placed/first delinquency/last payment/charge-off;
- balance, principal, interest, fees and itemization;
- date of first delinquency and FCRA reporting-age calculation;
- debt validation notice, mailing/communication history, dispute date and delivery evidence;
- CRA dispute submissions, results, ACDV/response records if available;
- court case, judgment, service, venue and status;
- Florida registration and exemptions if relevant;
- applicable state/federal rules and effective dates.

No account-level legal conclusion without the underlying report, account documents and relevant communications.

## 6. Required finding taxonomy

- `VERIFIED_ORDER_SCOPE_MATCH`: signed/current order reviewed; party and conduct within scope.
- `POSSIBLE_ENTITY_MATCH`: name/alias candidate; insufficient identity proof.
- `REGISTRATION_CHECK_REQUIRED`: Florida registration or exemption unresolved.
- `POTENTIAL_FCCPA_ISSUE`: evidence suggests a § 559.72 element may be met; legal review required.
- `POTENTIAL_FDCPA_ISSUE`: evidence suggests federal FDCPA/Reg F issue; scope and elements unresolved.
- `FCRA_DATA_DISCREPANCY`: bureau fields materially conflict or are inaccurate/incomplete.
- `OWNERSHIP_OR_AUTHORITY_UNVERIFIED`: chain/authority not established by available documents.
- `TIME_LIMITATION_REVIEW`: potential statute-of-limitations issue; not a reporting-age determination.
- `NO_MATCH_IN_SNAPSHOT`: no registry match in captured dataset; not a clean bill of health.
- `INSUFFICIENT_EVIDENCE`: missing documents or dates.
- `NO_VIOLATION_ESTABLISHED`: evidence reviewed does not establish a violation.

Every finding must include evidence references, rule citations, confidence rationale, missing facts, reviewer and next review date.

## 7. Human-control and safety rules

- Default read-only; no disputes, letters, payments, settlements, calls, or external submissions without explicit user authorization.
- Never generate a dispute asserting facts not supported by the consumer's documents.
- Never advise disputing accurate information solely because it is negative, old, inconvenient, or listed by a regulator in an unrelated case.
- Do not state that an account is deleted, invalid, uncollectible, or legally barred without sufficient evidence and legal review.
- Separate legal status from credit-reporting status and debt validity.
- Preserve original source snapshots and SHA-256 hashes; log every transformation.
- Provide an ELI15 explanation alongside technical findings.

## 8. Acceptance tests

1. Registry import count equals the source snapshot count (242); no empty names/case/order links.
2. Exact source names and URLs are preserved; no silent alias expansion.
3. Fuzzy name alone cannot produce `VERIFIED_ORDER_SCOPE_MATCH`.
4. A complaint, press release, TRO or proposed rule cannot become a permanent ban.
5. A court order's scope and current status are required before a prohibited-entity finding.
6. Florida registration check applies statutory exemptions before raising a flag.
7. Florida limitation engine distinguishes 5-year written, 4-year unwritten/store-account, and 3-year covered medical-facility debt litigation periods; no hard-coded generic 4-year rule.
8. Medical-debt 2025 federal rule is recorded as vacated, not an active nationwide prohibition.
9. FCRA reporting-age analysis is separate from state lawsuit limitation analysis.
10. Every output has provenance, evidence, legal version and human-review status.

## 9. Known implementation boundary

This pull request adds a source-backed regulatory specification and a dated FTC registry snapshot. It does **not** deploy a crawler, database migration, scheduler, user interface, legal rules engine or production alerting service. Those require a separate implementation plan, runtime/database verification and tests. Do not represent this documentation/data commit as a live operational module.

## 10. Review checklist

- [ ] Legal reviewer confirms Florida and federal rule interpretations before production use.
- [ ] Engineering maps the schemas to the existing NSIE Credit Intelligence data model.
- [ ] Verify Florida OFR registration lookup source/API and permitted use.
- [ ] Add automated ingestion with snapshot diff, source hashes and alerting.
- [ ] Add court-order status refresh and manual scope review workflow.
- [ ] Run acceptance tests and attach evidence before enabling any account-level flags.

---
**Source note:** This document is a technical research baseline, not legal advice. The controlling text and the exact court order govern. Re-verify statutes and orders at the time of each decision.
