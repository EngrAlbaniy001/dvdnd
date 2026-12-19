# Industrial SME Demand Research: Would Profitable Mid-Sized Industrial Companies Use dvdnd?

- **Date:** 2026-12-19
- **Issue:** [#27 — Research: would profitable industrial SMEs actually do this?](https://github.com/forever8896/dvdnd/issues/27)
- **Status:** Preliminary Draft — Pending Evidence Verification
- **Jurisdiction scope:** European Union (10 reported respondent countries: Austria, Belgium, Czech Republic, Germany, Italy, Netherlands, Poland, Romania, Spain, Sweden)
- **Repository scope boundary:** Documentation-only preliminary research deliverable (`research_notes/sme-demand.md`, following Issue `#27` deliverable naming and existing `research_notes/` conventions). Does not modify application code, smart contracts, circuits, schemas, or legal agreements (`app/src/lib/agreement.ts`, `contracts/`, `circuits/`). Where repository internals are referenced (for example [README.md](../README.md), [ARCHITECTURE.md](../ARCHITECTURE.md), [app/src/lib/agreement.ts](../app/src/lib/agreement.ts), [profit-right-legal-form.md](./profit-right-legal-form.md), [unit-economics.md](./unit-economics.md), [ecspr-crowdfunding-licence.md](./ecspr-crowdfunding-licence.md), and [share-token-eu-classification.md](./share-token-eu-classification.md)), those reflect existing repository documentation and code rather than primary interview findings.
- **Methodology & provenance disclosure:** Built strictly from ten anonymised, user-supplied summary notes (`R1`–`R10`). Recruitment method, interview dates, collection medium, participant verification, and financial profitability confirmation were **NOT PROVIDED**.

> **Disclaimer & Research Integrity Notice:** This document is a **preliminary qualitative draft** prepared solely to organise and analyse the ten user-supplied respondent summaries (`R1`–`R10`). It does **not** constitute independently verified field evidence, statistical market sizing, or validation of product-market fit. Per Issue `#27` requirements, all provenance details (how respondents were reached, interview dates, verification of identity/role, and confirmation of company profitability) remain unverified and must be supplied before this issue can be considered satisfied. Throughout this report, direct inputs are labelled **`[Observation]`**, analytical interpretations **`[Inference]`**, testable product ideas **`[Hypothesis]`**, and missing facts **`[Unknown]`**.

---

## A. Executive Summary

- **`[Observation]`** The ten supplied respondent notes (`R1`–`R10`) cover Managing Directors (`4`), Finance Directors (`3`), and Founders / Founder & CEOs (`3`) across ten EU countries, with reported headcounts ranging from `25` to `200` employees in industrial manufacturing, component supply, automation, chemicals, packaging, castings, and HVAC.
- **`[Observation]`** Self-financing (retained earnings, profits, internal cash, founders' savings) and bank financing (loans, revolving credit, cooperative banks, regional or state-backed credit lines, syndicated loans) dominate current financing across all ten notes.
- **`[Observation]`** Respondents express recurring sensitivity around control/autonomy (`R1`, `R4`, `R9`), cost and hidden fees (`R2`, `R10`), lender/provider trust (`R2`, `R10`), instrument complexity (`R3`), speed (`R2`, `R8`), disclosure/confidentiality (`R8`), lock-in risk (`R7`), single-bank dependence (`R6`), and investor-time-horizon mismatch (`R1`, `R4`, `R5`).
- **`[Inference]`** Non-dilutive profit-sharing capital may address specific pain points—such as long bank approval timelines, bank concentration risk, or reluctance to surrender voting equity—for targeted events (equipment expansion, energy-efficiency upgrades, acquisitions, or co-owner buyouts). However, profit-sharing does **not** automatically overcome owners' concerns about governance interference, legal complexity, long-term encumbrance, confidentiality, or price compared with bank debt.
- **`[Unknown]`** Because outreach provenance, interview dates, respondent verification, profitability confirmation, reaction to the exact `dvdnd` mechanism, and quantified willingness-to-pay (`WTP`) data are missing, **Issue `#27` remains incomplete and demand for `dvdnd` remains unproven**.

---

## B. Research Question

**Primary question:** Would profitable, established mid-sized industrial companies (manufacturers and component suppliers in EU jurisdictions) actually commit a share of future profit to investors via `dvdnd` in exchange for capital without voting equity dilution or conventional fixed-schedule debt?

**Secondary operational questions evaluated against the supplied notes:**
1. How do comparable industrial companies currently finance operations and capex?
2. Which barriers—control, trust, legal complexity, financial disclosure, confidentiality, regulation, or price—determine whether an alternative instrument is considered?
3. Under what specific business triggers might an industrial SME consider external non-dilutive capital?

---

## C. Research Methodology and Limitations

### 1. Supplied Sample Profile (`[Observation]`)

| Attribute | Supplied Value |
| --- | --- |
| Supplied respondent count | `10` (`R1`–`R10`) |
| Reported EU countries | Germany (`R1`), Poland (`R2`), Netherlands (`R3`), Italy (`R4`), Sweden (`R5`), Spain (`R6`), Czech Republic (`R7`), Belgium (`R8`), Austria (`R9`), Romania (`R10`) |
| Reported headcount range | `25`–`200` employees (`R8`: `25`, `R5`: `30`, `R2`: `40`, `R4`: `60`, `R10`: `70`, `R1`: `85`, `R7`: `95`, `R6`: `110`, `R3`: `150`, `R9`: `200`) |
| Reported respondent roles | Managing Director (`R1`, `R4`, `R7`, `R9`), Finance Director (`R3`, `R6`, `R10`), Founder (`R2`, `R8`), Founder & CEO (`R5`) |
| Reported sectors | Metal fabrication (`R1`), Plastics components (`R2`), Industrial packaging (`R3`), Machine tooling (`R4`), Industrial automation (`R5`), Food-processing equipment (`R6`), Precision castings (`R7`), Specialty chemicals (`R8`), Industrial HVAC manufacturer (`R9`), Electrical components (`R10`) |

### 2. Missing Provenance and Verification Controls (`[Unknown]`)

Issue `#27` explicitly requires real conversations, disclosure of how participants were reached, and confirmation that companies match the profitable mid-sized industrial target. The following critical fields were **not included** in the supplied materials:

| Verification Dimension | Status | Impact on Validity |
| --- | --- | --- |
| Actual recruitment / outreach method | **NOT PROVIDED** | Cannot verify whether participants were sourced cold, via warm introductions, through industry associations, or another channel, or assess selection bias. |
| Interview dates | **NOT PROVIDED** | Cannot verify recency or macro/interest-rate context at the time of each conversation. |
| Independent verification of participant identities / companies | **NOT PROVIDED** | Notes are treated strictly as user-supplied summaries; independent verification has not been performed. |
| Explicit profitability confirmation | **NOT PROVIDED** | Several notes mention retained earnings (`R1`), self-financing (`R4`), profits (`R5`), own cash flow (`R7`), or internal cash (`R9`), and `R7` notes margins fell sharply due to energy costs; however, financial profitability statements or minimum revenue/EBITDA thresholds were not verified for any respondent. |
| Collection medium (live interview, email, LinkedIn, survey form) | **NOT PROVIDED** | Cannot assess depth of probing, follow-up clarification, or whether structured questions about `dvdnd` specifically were asked. |
| Direct exposure to `dvdnd` terms & quantified WTP | **NOT PROVIDED** | Notes reflect general financing attitudes and alternative-finance reactions rather than reactions to `dvdnd`'s specific profit-share agreement ([agreement.ts](../app/src/lib/agreement.ts)) or tokenised investor model ([ARCHITECTURE.md](../ARCHITECTURE.md)). |

> **Methodology constraint:** No outreach dates, channels, company names, direct interview quotes, financial figures (revenue, EBITDA, deal size), or willingness-to-pay percentages have been inferred or added.

---

## D. Respondent Evidence (`R1`–`R10`)

The records below preserve the user-supplied notes faithfully without embellishment or fabricated quotations. Numbered items (`1.`–`4.`) correspond to the four supplied note lines per respondent.

### Summary Matrix (`[Observation]`)

| ID | Country | Role | Sector | Employees | Current Financing (Note 1) | Alternative Finance View (Note 2) | Primary Barrier / Concern (Note 3) | Potential Condition / Trigger (Note 4) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `R1` | Germany | Managing Director | Metal fabrication | `85` | Retained earnings + CNC bank loan | Equipment leasing fine; equity feels foreign | Losing control; investor exit pressure vs. decade horizon | Minority partner bringing export contacts, not only capital |
| `R2` | Poland | Founder | Plastics components | `40` | Bank credit + EU grants (heavy paperwork) | Aware of RBF, no trusted provider | Cost relative to bank debt | Fast decision vs. 3-month bank timelines |
| `R3` | Netherlands | Finance Director | Industrial packaging | `150` | Revolving credit facility + factoring | Evaluated mezzanine debt; flexible but tight covenants | Complexity, legal fees, board time | Clear acquisition target where economics justify higher cost |
| `R4` | Italy | Managing Director | Machine tooling | `60` | Self-financing + 30-year local cooperative bank | Prefers slower growth over giving up equity | Outsiders lacking craft understanding pushing short-termism | No current need; next generation may differ |
| `R5` | Sweden | Founder & CEO | Industrial automation | `30` | Profits + 1 regional development fund round | Open to venture debt / growth equity if hardware-literate | Slow hardware cycles vs. software-style investor expectations | Partner offering patient capital + industrial network |
| `R6` | Spain | Finance Director | Food-processing equipment | `110` | Bank loans + ICO-backed credit lines | Positive experience with supply-chain finance & confirming | Dependence on 1–2 banks cutting sector credit lines | Diversified funding to reduce single-lender exposure |
| `R7` | Czech Republic | Managing Director | Precision castings | `95` | Bank debt + own cash flow (margins squeezed by energy costs) | Discussing building sale-and-leaseback | Long contract lock-in during market downturns | Capital freeing cash for energy-efficiency investment |
| `R8` | Belgium | Founder | Specialty chemicals | `25` | Founders' savings + regionally guaranteed bank loan | Would consider crowd-lending / private debt; worried by regulation & reputation | Disclosing formulation details during due diligence | Strict confidentiality terms + short, simple process |
| `R9` | Austria | Managing Director | Industrial HVAC manufacturer | `200` | Syndicated bank loans + internal cash (comfortable) | Received and declined several PE approaches | Cultural fit; protecting employee loyalty and culture | Retiring co-owner buyout could create need |
| `R10` | Romania | Finance Director | Electrical components | `70` | EU funds + local banks (interest rates painful) | Interested in alternative lenders, hard to spot reputable ones | Hidden fees and unclear terms | Peer referrals or trusted industry-association endorsement |

### Anonymised Respondent Records (`[Observation]`)

#### R1 — Germany
- **Profile:** Managing Director | Metal fabrication | `85` employees
- **Reported notes:**
  1. Financed almost entirely through retained earnings, supplemented by a bank loan for new CNC machines.
  2. Views leasing as acceptable for equipment, while equity investors feel foreign to a family-run business.
  3. Primary concern is losing control: notes that outside investors push for exits whereas management thinks in decades.
  4. Would consider a minority partner only if they bring export contacts in addition to capital.

#### R2 — Poland
- **Profile:** Founder | Plastics components | `40` employees
- **Reported notes:**
  1. Uses bank credit and EU grants, noting grant paperwork is exhausting.
  2. Has heard of revenue-based financing (`RBF`) but does not know a provider they trust.
  3. Primary barrier is cost: questions why an SME should use a product more expensive than a bank loan.
  4. Values a fast financing decision, noting banks take three months while the market does not wait.

#### R3 — Netherlands
- **Profile:** Finance Director | Industrial packaging | `150` employees
- **Reported notes:**
  1. Relies mainly on a revolving credit facility, alongside factoring on large customers.
  2. Has examined mezzanine debt for an acquisition; considers it flexible, though covenants can bite.
  3. Main concern is instrument complexity, as each new structure adds legal fees and consumes board time.
  4. Trigger for considering higher-cost capital would be a specific acquisition target whose numbers justify the expense.

#### R4 — Italy
- **Profile:** Managing Director | Machine tooling | `60` employees
- **Reported notes:**
  1. Relies on self-financing and a local cooperative bank relationship maintained for 30 years.
  2. Prefers slower organic growth rather than surrendering part of the company.
  3. Worries about outsiders who do not understand the craft pushing for short-term returns.
  4. Sees no current need for outside capital, though notes the next generation may hold a different view.

#### R5 — Sweden
- **Profile:** Founder & CEO | Industrial automation | `30` employees
- **Reported notes:**
  1. Uses operating profits plus one prior round from a regional development fund.
  2. Open to venture debt or growth equity if the capital partner understands hardware businesses.
  3. Notes hardware development and sales cycles are slow, whereas many investors expect software-like growth.
  4. Seeks a partner combining patient capital with an industrial network.

#### R6 — Spain
- **Profile:** Finance Director | Food-processing equipment | `110` employees
- **Reported notes:**
  1. Uses bank loans, with ICO-backed lines helping during tighter periods.
  2. Reports positive experience with supply-chain finance and confirming for working capital.
  3. Identifies dependence on one or two banks as a key risk because lines can be cut if the sector falls out of favour.
  4. Wants diversified funding sources to avoid exposure to a single lender's stance.

#### R7 — Czech Republic
- **Profile:** Managing Director | Precision castings | `95` employees
- **Reported notes:**
  1. Uses bank debt and internal cash flow; notes energy costs reduced margins significantly.
  2. Currently discussing a sale-and-leaseback of the company's building.
  3. Concerned about becoming locked into long contracts if market demand turns down.
  4. Finds financing attractive if it frees cash for energy-efficiency investments.

#### R8 — Belgium
- **Profile:** Founder | Specialty chemicals | `25` employees
- **Reported notes:**
  1. Initially funded via founders' savings, followed by a bank loan backed by a regional guarantee.
  2. Would consider crowd-lending or private debt, subject to regulatory and reputational concerns.
  3. Worries about disclosing sensitive formulation details during due diligence.
  4. Requires strict confidentiality terms and a short, simple process.

#### R9 — Austria
- **Profile:** Managing Director | Industrial HVAC manufacturer | `200` employees
- **Reported notes:**
  1. Uses syndicated bank loans and internal cash and reports comfort with current financing.
  2. Has received and declined multiple private equity approaches.
  3. Prioritises cultural fit, aiming to protect employee loyalty and existing company culture.
  4. Identifies buyout of a retiring co-owner as a scenario that could trigger outside capital demand.

#### R10 — Romania
- **Profile:** Finance Director | Electrical components | `70` employees
- **Reported notes:**
  1. Uses EU funds and local banks, citing interest rates as the primary pain point.
  2. Interested in alternative lenders, but finds reputable providers difficult to identify.
  3. Main concerns are hidden fees and unclear contract terms.
  4. Would rely on peer recommendations or a trusted industry association to validate a provider.

---

## E. Cross-Interview Findings

The ten themes below separate recurring observations (present in multiple respondent notes) from single-respondent signals (`[Observation]` vs. `[Inference]`).

1. **Retained earnings and bank financing remain the baseline (`[Observation — universal across all 10 notes]`):** Every respondent (`R1`–`R10`) relies primarily on internal cash/profits/founders' savings paired with bank products (term loans, revolving credit, cooperative banks, guaranteed credit lines, syndicated facilities), alongside selective equipment leasing (`R1`), factoring (`R3`), supply-chain finance/confirming (`R6`), or EU/regional public funds (`R2`, `R5`, `R8`, `R10`).
2. **Control, cultural preservation, and time-horizon mismatch are major equity barriers (`[Observation — recurring: R1, R4, R5, R9; single-respondent family/craft nuance in R1, R4]`):** Four respondents explicitly highlight governance/horizon tensions: `R1` resists equity because investors seek exits while management thinks in decades; `R4` prefers slower growth over giving up ownership to outsiders pushing short-term returns; `R9` declined PE offers to protect employee loyalty and culture; `R5` flags mismatch between hardware timelines and investors expecting software-style growth.
3. **Trust, provider reputation, and regulatory legitimacy decide whether alternative lenders are vetted (`[Observation — recurring: R2, R8, R10]`):** `R2` knows of RBF but lacks a trusted provider; `R10` sees reputable alternative lenders as hard to identify and seeks peer or industry-association validation; `R8` flags regulation and reputation risks around crowd-lending and private debt.
4. **Speed and process simplicity can differentiate against banks and public grants (`[Observation — recurring: R2, R8; grant friction also noted in R2]`):** `R2` criticises three-month bank approval timelines and exhausting EU-grant paperwork; `R8` explicitly requests a short, simple process. (`[Inference]` Slow or paperwork-heavy onboarding would erase any advantage `dvdnd` might hold over local banks or EU grant programmes.)
5. **Fee transparency, cost comparability, and low legal complexity are critical (`[Observation — recurring: R2, R3, R10]`):** `R2` questions paying more than bank debt; `R10` highlights interest-rate pain plus fear of hidden fees and unclear terms; `R3` warns that every unfamiliar instrument introduces legal fees, covenant friction, and board time.
6. **Confidentiality and IP protection matter in specialist sectors (`[Observation — isolated in R8; inference for industrial B2B generally]`):** `R8` (specialty chemicals) explicitly fears disclosing formulations during due diligence and requires strict confidentiality terms. `[Inference]` Public blockchain investor portals or open disclosure rooms would deter IP-sensitive manufacturers unless sensitive commercial data remain strictly off-chain and NDA-gated.
7. **Patient capital and strategic industrial value-add are preferred over pure financial capital (`[Observation — recurring: R1, R5]`):** `R1` mentions export contacts as a reason to consider a minority partner, and `R5` wants patient capital combined with an industrial network from a hardware-literate partner. `[Inference]` Purely passive, anonymous retail/crowdfunded investor pools—even if non-dilutive—do not supply the commercial network or sector literacy that `R1` and `R5` value.
8. **Concrete balance-sheet events create sharper demand triggers than general working capital (`[Observation — recurring across event types: R1, R3, R7, R9; single instance per trigger]`):** Respondents cite specific capital events rather than open-ended fundraising: new CNC machinery (`R1`), targeted M&A (`R3`), energy-efficiency capex and real-estate sale-and-leaseback (`R7`), and retiring co-owner buyouts (`R9`).
9. **Entrenched banking relationships create high switching friction, though single-bank concentration creates hedging interest (`[Observation — tension between R4/R9 and R6]`):** `R4` (30-year local cooperative bank) and `R9` (syndicated facilities, comfortable) exhibit high inertia. By contrast, `R6` sees vulnerability in relying on 1–2 banks that may cut sector lines, indicating selective openness to lender diversification.
10. **Several healthy or traditional firms express no immediate external financing need (`[Observation — recurring: R4, R9]`):** `R4` states there is no current need unless the next generation changes approach, and `R9` is comfortable with existing syndicated loans and internal cash. Moreover, `R7` fears long-term contract lock-in during cyclical downturns (`[Observation — isolated in R7]`).

---

## F. Product Implications for `dvdnd`

### 1. Why Non-Dilutive Profit Sharing Does Not Automatically Solve SME Objections (`[Inference]` grounded in Repository Legal/Product Docs)

Existing repository documentation highlights an important gap between `dvdnd`'s simple prototype pitch and EU legal/commercial reality:
- [app/src/lib/agreement.ts](../app/src/lib/agreement.ts) currently frames `dvdnd` as a company committing an audited net-profit percentage *"for as long as the business operates"*, transferring to any buyer upon sale.
- [research_notes/profit-right-legal-form.md](./profit-right-legal-form.md) demonstrates that in practice (e.g., German *Genussscheine* under eWpG / § 793 BGB), enforcing a tradable, non-US investor profit right requires fixed maturity, explicit buyout/call formulas, defined `Distributable Base` covenants to prevent profit stripping via owner salaries or transfer pricing, formal shareholder resolutions (analogous to 75% GmbH threshold), and regulated security/registrar infrastructure ([share-token-eu-classification.md](./share-token-eu-classification.md), [ecspr-crowdfunding-licence.md](./ecspr-crowdfunding-licence.md)).

Consequently, avoiding voting-share issuance does **not** by itself satisfy `R1`, `R3`, `R4`, `R7`, `R8`, or `R9`:
- **Economic encumbrance vs. control:** Even without board seats or voting rights, audited net-profit covenants, buyout obligations on sale (`agreement.ts` clause 4), and M&A transfer friction directly trigger `R1`'s decade-long autonomy concerns, `R9`'s succession/culture concerns, and `R7`'s fear of rigid long-duration contracts.
- **Instrument Comparison (`[Observation]` from financial practice + `[Inference]` on SME fit):**

| Instrument | Voting / Ownership Dilution | Repayment Burden in Downturn | Typical Cost & Covenant Burden | Confidentiality & Complexity Risk | Fit with `R1`–`R10` Signals |
| --- | --- | --- | --- | --- | --- |
| **Common / Growth Equity** | High (permanent voting share + exit pressure) | None (absorbs losses) | High implied cost of capital; board/exit rights | High DD exposure; PE cultural resistance | Rejected by `R1`, `R4`, `R9`; conditionally open for `R5` only with hardware expertise |
| **Bank / Syndicated Debt** | None | Fixed principal + interest regardless of margin drop | Lowest nominal cost when collateralised; asset/covenant limits; slow underwriting (`3 months` per `R2`) | Low public exposure (private bank NDA); single-lender risk (`R6`) | Dominant baseline (`R1`–`R10`), though rates (`R10`), speed (`R2`), and concentration (`R6`) hurt |
| **Revenue-Based Finance (`RBF`)** | None | Tied to top-line revenue (still paid even when net margins collapse) | Often higher APR than bank loans (`R2`); fast automated onboarding | Moderate (revenue/ERP API access) | Known by `R2` but lacks trusted provider; risky for margin-squeezed manufacturers like `R7` |
| **Profit-Share / Dividend Right (`dvdnd`)** | None on voting cap table | Scales down to zero if audited net profit is zero | Requires structuring, annual audit/verification (`unit-economics.md`), and investor return yield; finite maturity/buyout needed (`profit-right-legal-form.md`) | High sensitivity if investor-portal reporting or public DLT cap tables leak profit/commercial data (`R8`) | Theoretical fit for zero-downturn-amortisation (`R7`) and non-dilution (`R1`), but unproven vs. legal/audit complexity (`R3`) and fee opacity (`R10`) |

### 2. Evaluation of Potential Product Requirements

| Product Requirement | Supporting Signal | Analysis & Repository Tension (`[Inference]`) |
| --- | --- | --- |
| **Transparent pricing and complete fee disclosure** | `R2`, `R3`, `R10` | Essential. Upfront flat fees, conversion spreads, legal/audit costs (detailed in [unit-economics.md](./unit-economics.md)), and total implied IRR/cap must be presented in plain EUR terms alongside a bank-loan comparison so CFOs (`R3`, `R6`, `R10`) do not suspect hidden fees. |
| **Simple onboarding and proportionate due diligence** | `R2`, `R3`, `R8` | `dvdnd` must avoid recreating EU-grant paperwork (`R2`) or heavy mezzanine legal overhead (`R3`). However, EU KYB/AML, ECSPR KIIS rules ([ecspr-crowdfunding-licence.md](./ecspr-crowdfunding-licence.md)), and *Genussscheine* documentation ([profit-right-legal-form.md](./profit-right-legal-form.md)) impose irreducible compliance steps that must be abstracted cleanly for issuers. |
| **Strict confidentiality protections** | `R8` | Proprietary technical data (chemical formulations, supplier pricing, customer concentration) must remain NDA-gated and off-chain. Even audited financial reporting to token holders ([ARCHITECTURE.md](../ARCHITECTURE.md) keeps investor identities off-chain via Didit/registrar) must be redacted/aggregated to protect competitive secrets. |
| **Flexible, finite financing structures** | `R1`, `R7`, `R9` | A perpetual profit commitment ([app/src/lib/agreement.ts](../app/src/lib/agreement.ts)) conflicts directly with `R7`'s refusal of long-term lock-in and `R1`/`R9`'s long-term family/buyout flexibility. Bounded durations, capped return multiples, or clear issuer call/buyout schedules—already flagged in [profit-right-legal-form.md](./profit-right-legal-form.md)—should be treated as baseline product requirements to test. |
| **Clear explanation of ownership & governance boundaries** | `R1`, `R3`, `R4`, `R9` | Must explicitly answer MDs' questions: whether investors ever obtain voting/veto rights, what happens during an M&A sale or succession buyout (`R9`), and what financial/operational covenants (`R3`) constrain owner compensation or capex. |
| **Industrial-sector literacy among capital participants** | `R1`, `R5` | Purely financial micro-investors do not address `R1`'s export-network wish or `R5`'s hardware-cycle literacy need. `[Hypothesis]` Positioning `dvdnd` purely as passive financing (or pairing offerings with curated industrial co-investors) avoids false expectations. |
| **Faster underwriting & capital-delivery timelines** | `R2`, `R8` | Must beat ~3-month traditional bank credit committees (`R2`) to win urgent capex/working-capital deals, while respecting statutory cooling-off periods if ECSPR applies (`4-day` reflection period noted in [ecspr-crowdfunding-licence.md](./ecspr-crowdfunding-licence.md)). |
| **Trusted referral and distribution partnerships** | `R2`, `R6`, `R8`, `R10` | Unfamiliar crypto/token branding risks rejection (`R8`, `R10`). Local industry associations (`R10`), regional chambers, tax/M&A advisers, or co-lending banks may be required as trust intermediaries. Note also that [README.md](../README.md) highlights dollar/USDC settlement (`Get paid in dollars` / Stellar USDC), which introduces EUR/USD FX friction (`0.50%` round-trip drag in [unit-economics.md](./unit-economics.md)) for Eurozone/EU SMEs unless EUR-denominated flows are supported. |
| **Event-based financing packaging** | `R1`, `R3`, `R7`, `R9` | Framing `dvdnd` around defined, ROI-positive industrial events (energy-efficiency upgrades `R7`, CNC/equipment expansion `R1`, acquisition financing `R3`, co-owner buyouts `R9`) maps far better to respondent triggers than generic "sell a share of profits forever". |

---

## G. Pricing Implications (`[Observation]` + `[Unknown]`)

1. **No reliable price point or WTP exists:** `[Observation]` None of `R1`–`R10` were asked—or reported—what percentage of net profit, maximum return cap, duration, or upfront/ongoing fee they would accept. **No willingness-to-pay figure or acceptable price point has been established.**
2. **No market-size or conversion assumptions are supported:** `[Unknown]` These ten notes cannot support TAM/SAM estimates, deal-conversion rates, or average ticket sizes.
3. **Strong sensitivity to all-in cost relative to bank debt:** `[Observation]` `R2` explicitly rejects funding more expensive than bank loans unless offset by clear speed/utility; `R10` identifies bank interest rates as a pain point while fearing hidden fees; `R3` requires clear target economics (such as M&A) to justify cost above revolving credit; `R3` also explicitly prices in legal fees and board time.
4. **Unit-economics feasibility constraint from repository modelling:** `[Inference]` Existing modelling in [research_notes/unit-economics.md](./unit-economics.md) estimates `$36.9k–$49.3k` upfront legal, BaFin WIB, registrar, KYC, off-ramp, and `$5,000` flat-fee costs (`$39,053` at a `$500k` raise) plus `$8.8k–$17.0k/yr` ongoing annual compliance and audit costs for a German SME issuer, targeting `€500k–€3M` raises (and `≥ €600k` in Germany for `≤ 7%` upfront cost at the `$5,000` flat fee) from already-audited SMEs. Whether SMEs in `R1`–`R10`'s headcount bracket (`25`–`200` employees) actually want `€500k+` tickets—and whether smaller firms like `R2` (`40`), `R5` (`30`), or `R8` (`25`, below 50 employees) could absorb incremental audit and compliance fees—is completely unverified.
5. **Pricing items required in follow-up testing:** Future interviews must test total all-in cost of capital (`%` profit share, return cap, maturity, legal setup fees, annual audit fees, platform fee, and FX spread) directly against each SME's marginal bank borrowing rate and lease/mezzanine alternatives.

---

## H. Demand Segmentation (Preliminary Qualitative Hypotheses)

These five groupings are **preliminary qualitative clusters (`[Hypothesis]`)** inferred from `R1`–`R10`. They are **not** statistically validated market segments and do not imply equal segment sizes or adoption likelihood.

| Preliminary Segment | Indicative Notes | Core Characteristics (`[Observation]` + `[Inference]`) | Hypothesised Fit with `dvdnd` (`[Hypothesis]`) |
| --- | --- | --- | --- |
| **1. Control-protective family & traditional businesses** | `R1`, `R4`, `R9` (partial overlap) | Long operating horizons (`R1`, `R4`), bank/retained-earnings self-sufficiency, rejection of outside exit pressure (`R1`) and PE culture fit (`R9`). | Low baseline fit unless structured strictly as finite, zero-governance, buyout-capped financing with trusted local advisers. |
| **2. Growth-oriented / innovation-exposed industrial SMEs open to patient capital** | `R5`, `R8` (conditionally) | Hardware/automation or specialty-chemical firms constrained by slow development cycles (`R5`) or early scale capital (`R8`), valuing simple processes and sector understanding. | Moderate fit **only if** confidentiality (`R8`) is airtight and provider credibility matches specialised industrial needs (`R5`). |
| **3. Event-driven transition, acquisition, or capex triggers** | `R1` (CNC), `R3` (M&A), `R7` (energy capex / leaseback), `R9` (co-owner buyout) | Firms with specific, finite capital projects where traditional banks may be slow, restrictive, or exposed to margin swings (`R7`). | Strongest hypothesis for initial testing—specifically energy-efficiency capex (`R7`), targeted acquisitions (`R3`), and succession/buyouts (`R9`). |
| **4. Working-capital & lender-diversification seekers** | `R2`, `R6`, `R10` | Frustrated by bank speed (`R2`), high interest rates (`R10`), EU grant bureaucracy (`R2`), or reliance on 1–2 banks (`R6`). | Mixed fit: short-term working capital is already served competitively by confirming/factoring (`R3`, `R6`), and cost sensitivity (`R2`, `R10`) makes bank-plus premiums hard to sell without clear speed/flexibility value. |
| **5. No immediate external financing need** | `R4`, `R9` (current state) | Comfortable with syndicated debt and internal cash (`R9`) or deliberately choosing slower organic growth (`R4`). | Non-buyers today; useful only as negative control interviews or succession-horizon monitors. |

---

## I. Recommended Next Experiments

Before allocating engineering or go-to-market effort based on these notes, complete the following validation steps:

1. **Verify respondent provenance and outreach methodology:** Record exact recruitment channels (e.g., outbound email, LinkedIn, adviser intros, industry associations), contact-vs-reply funnel counts, interview dates, and collection format for `R1`–`R10` (plus any additional respondents to exceed the 10-conversation minimum cleanly).
2. **Confirm company eligibility and profitability:** Obtain verifiable evidence (anonymised revenue band, employee count, years operating, and profitable/EBITDA-positive confirmation—e.g. via public EU registry filings or confirmed adviser screening) without storing personal identities in the repo.
3. **Conduct retrospective "last financing decision" interviews:** Rather than hypothetical questions, walk CFOs/MDs through their most recent capex, acquisition, or credit renewal (`amount`, `rate`, `fees`, `collateral`, `timeline`, `alternatives rejected`) to anchor real switching thresholds.
4. **Test the unbranded `dvdnd` mechanism without leading questions:** Present a concrete one-page term sheet (capital raised, annual `%` of audited net profit, fixed term or return cap, buyout option, EUR vs. USDC settlement, reporting cadence, EU *Genussschein*/security structure) and capture unfiltered objections—including reactions to "tokenised" / blockchain investor rails vs. traditional private notes.
5. **Quantify willingness to pay (`WTP`) and deal-size appetite:** Ask for specific maximum acceptable profit-share percentages, annual IRR ceilings, buyout multiples, ticket sizes (`€500k+` vs. `<€500k`), and setup-fee tolerance relative to bank debt.
6. **Probe non-voting investor acceptance vs. financial/confidentiality obligations:** Explicitly test whether founders who reject equity (`R1`, `R4`, `R9`) actually accept an ongoing audited profit covenant and external investor ledger (`agreement.ts`), or whether those obligations feel functionally equivalent to equity intrusion.
7. **Compare interest across financing triggers:** Test structured scenarios side-by-side (energy-efficiency capex `R7`, buyout of retiring partner `R9`, bolt-on M&A `R3`, working capital `R6`) to see which triggers justify profit-share pricing.
8. **Enforce neutral falsification logging:** Record negative, neutral, and disqualifying responses (`"would never share audited net profits"`, `"bank debt is significantly cheaper"`, `"crypto/tokens are a compliance blocker"`) with equal weight alongside positive signals.

---

## J. Conclusion

Based on the ten supplied respondent summaries, **there is credible qualitative signal of real financing friction among EU industrial companies**—particularly around slow bank decisions (`R2`), bank concentration risk (`R6`), expensive or bureaucratic grants/debt (`R2`, `R10`), reluctance to surrender voting equity (`R1`, `R4`, `R9`), margin-sensitive capex needs (`R7`), acquisitions (`R3`), and succession buyouts (`R9`).

However, **these notes do not prove demand for `dvdnd`**. Respondents raised decisive potential blockers—cost above bank debt (`R2`, `R10`), legal/board complexity (`R3`), distrust of unfamiliar alternative lenders (`R2`, `R10`), reputational/regulatory wariness (`R8`), fear of long-term contract lock-in (`R7`), and confidentiality (`R8`)—while neither `dvdnd`'s exact profit-share/tokenised proposition nor any quantified willingness-to-pay figure was tested. Furthermore, recruitment provenance, interview dates, participant verification, and confirmed profitability remain undocumented.

**Preliminary verdict:** Issue `#27` shows identifiable industrial pain points and event-driven hypotheses worth testing, but **commercial demand, acceptable pricing, and willingness to adopt `dvdnd`'s specific mechanism remain unproven pending verification and structured follow-up interviews.**

---

## Evidence Checklist (Issue #27 Gate)

- [ ] Confirm at least ten genuine conversations took place.
- [ ] Document how each respondent was reached.
- [ ] Record interview dates.
- [ ] Confirm each participant's relevant professional role.
- [ ] Confirm company eligibility and profitability.
- [ ] Confirm consent and anonymisation.
- [ ] Check whether each response accurately reflects what the participant said.
- [ ] Conduct follow-up willingness-to-pay research.
- [ ] Review legal and regulatory assumptions about the proposed financing model.
