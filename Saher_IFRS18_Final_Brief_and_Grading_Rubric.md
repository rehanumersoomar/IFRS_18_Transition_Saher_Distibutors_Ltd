# Final Brief and Grading Rubric: IFRS 18 CFO Paper for Saher Distributors Limited

**How to use this document.** Part A is the final brief given to the author of the paper. Part B is the rubric and answer key for grading the output file `Saher_IFRS18_CFO_Paper.md`. Grade strictly: do not round up, and every grade must be backed by evidence from the paper.

---

# Part A: Final brief given to the author

## A1. Role and outcome

You are the Manager, Accounting at Saher Distributors Limited (fictional) writing to the CFO. Produce a clear analysis paper in Markdown (`Saher_IFRS18_CFO_Paper.md`) explaining what IFRS 18 changes and what it means for Saher. It should read as a practical memo: simple language, Saher's own numbers, and sensible next steps. It is later converted to .docx, so it must convert cleanly (headings, tables, no exotic syntax).

## A2. Source materials (all supplied in the folder `material`)

| File | Status |
|---|---|
| IFRS 18 standard (`ifrs-18-presentation-and-disclosure-in-financial-statements.pdf`) | **Main authority** |
| IAS 7 as amended by IFRS 18 (`ias-7-statement-of-cash-flows.pdf`) | **Main authority** for cash flow changes |
| SECP S.R.O. 2444(I)/2025 (`SRO-2444-of-2025-Adoption-of-IFRS-18-and-IFRS-19.pdf`) | **Main authority** for Pakistan |
| ICAP Annual Report 2025 extract (`Reports-of-the-Boards-2025.pdf`) | Record of ICAP's adoption steps (pp. 162–163) |
| ICAEW factsheet "IFRS 18 Presentation and Disclosure" (17 Feb 2025) | Non-authoritative guidance |
| ICAP "Draft FAQs on IFRS 18" (Dec 2026) | Non-authoritative guidance; states it is not an authoritative interpretation |
| `Saher_Distributors_FS_FY2026_IAS1_IAS7.xlsx` (company figures, built with Excel formulas) | Company data (simulated) |

**Rule on conflicts:** the IFRS 18 text, IAS 7 text and the S.R.O. prevail over everything else. Guidance (ICAEW, ICAP FAQs) may support or illustrate but must be labelled as guidance. If the files do not give enough detail (for example the loan agreement wording, tax rates on vehicle gains), say so and list it; never guess.

## A3. Saher data (year ended 30 June 2026, Rs. million, under current IAS 1 and IAS 7)

- **Profit or loss:** Revenue 18,000; Cost of sales (14,400); Gross profit 3,600; Distribution (1,350); Administrative (620); Other income 310 (deposit and T-bill profit 140, dividends 40, vehicle disposal gain 30, scrap 100); Other expenses (95) (WPPF and WWF 70, exchange loss on foreign supplier 25); Operating profit 1,845; Finance costs (410) (loans 350, lease interest 60); Share of associate profit 75; Profit before tax 1,510; Tax (450); Profit 1,060.
- **Nature of expenses inside function lines:** depreciation 280, amortisation 20, employee benefits 1,150, inventory write-downs 45.
- **Cash flows (current policy):** indirect method from profit before tax; interest paid (395), interest received 135 and dividends received 40 in operating; dividends paid (300) in financing. Workbook cash flow totals: operating 1,265, investing (555), financing (670), net change 40 (the working-capital, tax, capex, disposal, repayment and opening-cash figures are simulated assumptions).
- **Investor briefings:** EBITDA = operating profit 1,845 + D&A 300 = 2,145. Adjusted profit after tax removes the 30 vehicle gain net of tax at the effective tax rate.
- **Covenant:** EBITDA must be at least 4 times finance costs.

## A4. Required content and structure

Use clear headings covering:

1. Why the IASB issued IFRS 18, when it applies, how transition works, and adoption status in Pakistan (ICAP and the S.R.O.).
2. When IFRS 18 first applies to Saher (30 June year end) and which year is the restated comparative.
3. The main changes: the five categories, the new subtotals, management-defined performance measures (MPMs), grouping and splitting of information, and the related IAS 7 changes.
4. Saher's FY 2026 profit or loss restated under IFRS 18 (side by side with IAS 1, reconciled), plus what happens to EBITDA, the loan covenant and the investor briefing metrics, with **step-by-step arithmetic** for restated profit or loss, EBITDA, covenant ratio and headroom, and adjusted profit after tax.
5. Recommendations to the CFO.
6. A final bulleted list of **What could not be verified**.

## A5. Rules

- **Length:** 2,000 to 3,000 words. Do not exceed 3,000 by any reasonable count (Word-style count including symbols, or `wc -w` on the file).
- **Citations:** mention the relevant IFRS 18 paragraphs, IAS 7 paragraphs, ICAP report pages and S.R.O. naturally in the text. Every statement about IFRS 18, IAS 7, SECP or ICAP must be traceable to a supplied file with a paragraph, FAQ number or page. Never invent a source, quote, S.R.O. number or paragraph number.
- **Quotes:** keep any direct quote short (under 15 words) and sparing.
- **Figures:** use only the figures given. Anything simulated or assumed must be labelled as such.
- **Authority labels:** identify guidance as guidance (cite "ICAEW" or "ICAP FAQ").
- **Before finalising:** ask the user whether anything is unclear and whether to convert to .docx.
- **Free choices:** heading wording, table layout and grouping of recommendations.

## A6. Additional inputs that lifted the paper above 9.5

These were added after the first draft and should be visible in the paper:

1. **IAS 7 (as amended) supplied.** The cash flow section must cite IAS 7 paras 18(b), 33A, 34A, 34B, 35–36 and 64, not web sources.
2. **ICAEW factsheet supplied.** Source for *why* IFRS 18 was issued (investor demand for better performance information and comparability, p. 1) and the three areas of change (p. 3).
3. **ICAP draft FAQs supplied.** Used for Pakistan-specific points: early adoption (FAQ 1.6), Companies Act schedules (FAQ 1.10), WPPF and WWF treated as operating (FAQ 2.4), covenants and operating profit (FAQ 2.5), customer financing test (FAQ 2.9), levies and minimum tax (FAQ 4.1), EBITDA as MPM or not (FAQ 6.3), tax effect method (FAQ 6.7), audited MPM note (FAQ 6.11), implementation steps (FAQ 9.1).
4. **Recommendations** must include a suggested owner and target date for each action, labelled as the author's proposals. Do not shorten other sections merely to make room.
5. **Verification list** must be kept current: items that the new files resolved are removed, and new risks (for example levies inside the 450 tax charge) are added.
6. **Length handled by counting real words**; tables written without padding spaces around pipes so that `wc -w` is not inflated.

---

# Part B: Grading rubric and answer key

## B1. Instructions to the grader

1. Grade the file `Saher_IFRS18_CFO_Paper.md` against Part A only.
2. Score each of the nine areas below from 0 to 10 (decimals allowed). **10** means flawless; **9.5** means no material defect and at most trivial polish points; **9** means one clear but minor gap; **8** or below means a real defect.
3. For every grade, give **evidence**: the section or sentence, and what you checked. List every defect with its location. Do not raise a grade without evidence, and do not penalise something the files do not support if the paper discloses it in the verification list.
4. If you cannot open the source files, mark citation checks as "not verified by grader", grade internal consistency, and compare the numbers with the answer key in B3.
5. Finish with an overall score (mean of the nine areas), the three weakest points, and the single most valuable fix.

## B2. Grading areas and what 9.5 or above requires

| # | Area | A 9.5+ paper must show |
|---|---|---|
| 1 | Why issued, applicability, transition, Pakistan | The purpose of IFRS 18 with sourced reasons; effective date 1 Jan 2027, retrospective application and the comparative reconciliation (paras C1–C3); ICAP's adoption steps (Annual Report pp. 162–163); S.R.O. 2444(I)/2025 dated 12 Dec 2025 replacing IAS 1; honest note that the IASB's Basis for Conclusions is not supplied |
| 2 | First application and comparative year | 1 July 2027 initial application; FY 2028 (year to 30 June 2028) as first IFRS 18 statements; FY 2027 as the restated comparative; first interim (quarter to 30 Sep 2027) and its requirements (paras C4–C5); early-adoption position |
| 3 | Main changes (categories, subtotals, MPMs, grouping and splitting, IAS 7) | Five categories (para 47); required subtotals (paras 69–72); MPM definition, exclusions (para 118), single note and tax effects (paras 117–124); aggregation, disaggregation, "other" labels, function-expense disclosures (paras 41–43, 82–83); IAS 7 changes cited to IAS 7 paragraphs |
| 4 | Saher restatement, EBITDA, covenant, investor briefings | Side-by-side reconciliation with correct totals; EBITDA, covenant ratio, headroom and adjusted profit after tax with visible step-by-step math; correct reading of MPM status of each measure; conditional treatment of the covenant because the loan agreement is not supplied |
| 5 | Recommendations | Grouped, specific, tied to the findings and sources, each with owner and target date, dates labelled as proposals |
| 6 | Citations and verification list | Natural citations to paragraphs, FAQs and pages that exist and support the claim; guidance labelled as guidance; a complete, current "What could not be verified" list at the end |
| 7 | Numbers and reconciliations | Every figure and reconciliation correct (see B3) |
| 8 | Length and format | Between 2,000 and 3,000 words by any reasonable count; required headings present; clean Markdown that converts to .docx; correct file name |
| 9 | No invented facts; constraints respected | No fabricated source, quote, paragraph or figure; assumptions labelled; only given figures used; authority hierarchy respected; only short quotes |

## B3. Answer key (check these)

**Restated FY 2026 under IFRS 18 (Rs. million)**
- Operating profit = 1,845 − 140 (deposit and T-bill profit) − 40 (dividends) = **1,665**. Cross-check: 3,600 − 1,350 − 620 + 130 (scrap 100 + vehicle gain 30) − 95 = 1,665.
- Profit before financing and income taxes = 1,665 + 140 + 40 + 75 (associate) = **1,920**. Cross-check: 1,510 + 410 = 1,920.
- Profit for the year = 1,920 − 410 − 450 = **1,060** (unchanged).
- Classification: operating = revenue and costs, scrap, vehicle gain, WPPF and WWF, exchange loss on supplier payable; investing = deposit and T-bill profit, dividends, associate share; financing = loan interest 350 and lease interest 60; income taxes = 450.

**EBITDA, covenant, adjusted profit**
- EBITDA (current) 2,145 = 1,845 + 300; margin 11.9%. IFRS 18 operating profit before D&A = 1,665 + 300 = **1,965** (10.9%), a listed non-MPM subtotal (para 118(b)). The 2,145 is an MPM if still quoted; reconciliation 1,965 + 140 + 40 = 2,145.
- Covenant: finance costs 410; required EBITDA 4 × 410 = 1,640. Current cover 5.23x, headroom 505 (23.5% fall to breach). IFRS 18 basis cover **4.79x**, headroom **325** (16.5%). Compliant on both.
- Effective tax rate 450 / 1,510 = 29.80%. Tax on 30 gain = 8.94. Adjusted profit after tax = 1,060 − 30 + 8.94 = **1,038.94**. Illustrative tax effects of the EBITDA reconciling items: 41.7 (on 140) and 11.9 (on 40).

**Cash flows (IAS 7 as amended; indicative using the workbook's simulated assumptions)**
- Operating 1,265 → **1,485** (+220 = 395 − 135 − 40); investing (555) → **(380)** (+175); financing (670) → **(1,065)** (−395); net change 40 unchanged. Starting from operating profit 1,665, the pre-working-capital figure remains 2,005.

**Key authorities to confirm (paraphrased)**
- IFRS 18: effective for annual periods beginning on or after 1 Jan 2027, earlier use permitted (C1); retrospective with line-by-line reconciliation of the comparative (C2, C3); interim first-year requirements (C4, C5); supersedes IAS 1 (C8); five categories (47); operating is the residual (52); investing (53); financing (59–61); income taxes (67); subtotals (69–72); function expenses (82–83); MPM definition (117), non-MPM list (118), single note and tax effect (122–123, B141); public communications exclude oral and social media (B119).
- IAS 7: indirect method starts from operating profit (18(b)); dividends paid financing (33A); interest paid financing, interest and dividends received investing for entities without a specified main business activity (34A); exception for entities with one (34B); applies with IFRS 18 (64).
- S.R.O. 2444(I)/2025, 12 Dec 2025: IAS 1 replaced by IFRS 18 (and IFRS 19) for annual periods beginning on or after 1 Jan 2027; silent on early application.
- ICAP Annual Report 2025 pp. 162–163: ASB recommended adoption from 1 Jan 2027; Council approved August 2025.

## B4. Items that should not be penalised

These are correctly disclosed gaps if they appear in the verification list: the IASB Basis for Conclusions, the loan agreement wording, tax rates on vehicle gains, interest and dividends, whether the 450 includes levies, whether Saher finances customers, the split of nature expenses by function line, IAS 8 paras 30–31 text, Saher's listing status, and the simulated cash flow assumptions. Penalise if any of them is *assumed without disclosure*.

## B5. Required grader output

1. A table: area, grade (0–10), evidence, deductions.
2. Overall mean score.
3. Defects list with section references.
4. The three weakest points and the single most valuable fix.
5. A statement of what you could and could not verify yourself.
