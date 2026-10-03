# VASP licensing readiness — AML/CFT operations checklist (Kenya & Nigeria)

*Prepared by Provd, October 2026. A practical self-assessment for compliance teams preparing for licensing
under Kenya's VASP Act 2025 / VASP Regulations 2026 and Nigeria's SEC (ARIP) and CBN AML/CFT supervision.
This is not legal advice. Confirm every obligation with your counsel and the primary texts. Items marked
**[verify]** are reported by secondary sources but were not confirmed in a primary text.*

## Key dates
- **Kenya:** the transition for existing operators closes **4 November 2026** (VASP Act s.47). Regulators have up to
  30 days to decide a *complete* application (Reg. 6(4)). Incomplete applications don't start the clock.
- **Nigeria:** SEC ARIP admission is the entry path. Minimum capital of ₦2bn for exchanges/custodians is due by
  **30 June 2027** (SEC Circular 26-1). CBN pilot participants file monthly AML KPI reports.

## 1. Governance
- [ ] Compliance officer appointed by the board, at management level, with direct board access.
- [ ] Board-approved AML/CFT/CPF policy covering virtual-asset-specific risks (mixers, privacy coins, cross-chain).
- [ ] Documented enterprise-wide risk assessment: customers, products, chains, fiat rails, geographies.
- [ ] Annual independent AML audit planned; staff training records kept.

## 2. Customer due diligence
- [ ] KYC/KYB with risk-based tiers; enhanced due diligence for high-risk customers and PEPs.
- [ ] **Account-name matching on the fiat leg:** the M-Pesa or bank account sending or receiving funds belongs to the
      verified customer. (Third-party payments are the main P2P fraud and money-laundering pattern.)
- [ ] Ongoing CDD: periodic refresh, trigger-based reviews.

## 3. Transaction monitoring, on both legs
On-chain monitoring alone misses the fiat side, where most local fraud shows up.
- [ ] **Crypto leg:** exposure to sanctioned or high-risk addresses, mixers, stolen-fund clusters; unusual
      volumes or velocity.
- [ ] **Fiat leg (M-Pesa / bank):** third-party payers, mule-account patterns (many customers paying from or to one
      account), reversals and chargebacks, structuring just below thresholds, rapid in-out.
- [ ] **Cross-leg scenarios:** fiat in from one party → crypto out to an unrelated wallet; crypto in → fiat out to
      many accounts.
- [ ] Documented scenarios and thresholds with rationale; tuning reviewed at least quarterly.
- [ ] Alert handling: who reviews, SLAs, escalation, decision recorded **with reasons**.

## 4. Sanctions and targeted financial sanctions
- [ ] Screening of customers and counterparties (UN, plus local designations) at onboarding and on list updates.
- [ ] **Kenya:** freeze-and-report procedure for designated persons. Revised terror-financing/sanctions rules
      gazetted 7 Sep 2026 require freezing within hours and reporting within ~24h, with fines up to KSh 20M
      for entities. **[verify exact hours and the Legal Notice number]**
- [ ] Wallet-address screening against sanctions lists.

## 5. Reporting to the FIU (goAML)
- [ ] Registered on goAML with the FRC (Kenya) / NFIU (Nigeria). NFIU registration is a condition of ARIP entry.
- [ ] STR process: from alert to filed report, with named approvers. **Kenya: within two days [verify]**;
      **Nigeria: 24–48 hours (sources differ) [verify]**.
- [ ] STRs map to goAML report types and categories. Nigeria's upgraded goAML has six STR categories.
- [ ] Cash/threshold reporting where applicable. **Kenya: ≥ USD 15,000 [verify]**; Nigeria: ₦5m individuals /
      ₦10m corporates (crypto-specific threshold pending).
- [ ] Tipping-off controls; STR register kept and protected.

## 6. Travel Rule
- [ ] Ability to collect and transmit originator/beneficiary information for VASP-to-VASP transfers.
- [ ] Policy for transfers to and from unhosted wallets.
- [ ] **Thresholds:** no Kenya-specific threshold found and the gazetted regulations don't explicitly reference
      the Travel Rule **[verify]**. Nigeria's $1,000 threshold isn't gazetted yet. Plan for it anyway: CBN
      pilot firms must show implementation plans.

## 7. Records and audit trail
- [ ] Records kept **7 years** (Kenya; Nigeria: 5 years under the MLA or 7 under NTAA 2025, so plan for 7).
- [ ] For every alert and every STR decision: the data seen, the rule triggered, the reviewer, the decision and
      the reasons, retrievable for the regulator.
- [ ] Data protection: lawful basis, processor agreements with vendors, Kenya ODPC / Nigeria NDPC obligations.

## 8. Incidents and reporting cadence
- [ ] Cyber incidents reported within **24 hours** (Kenya; Nigeria's proposed SEC rules say the same).
- [ ] Nigeria CBN pilot: monthly AML KPI pack on the CBN template.
- [ ] Management information: monthly alert, STR and case statistics for the board.

## Quick self-score
Count the unchecked boxes in sections 3, 5 and 7. Those are the areas regulators test in operation, not just on
paper. If more than five are open with your deadline under three months away, prioritise them now.

---
*Questions or corrections: hello@provd.tech. We're talking to compliance teams across Kenya and Nigeria
about where licensing work is hardest. Happy to compare notes.*
