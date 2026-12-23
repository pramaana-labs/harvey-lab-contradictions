# Issues in Harvey LAB tasks

Harvey released its Legal Agent Benchmark (LAB) Public 1.0 in May 2026. It contains over 1,200 tasks across 24 legal practice areas and more than 75,000 expert-written rubric criteria. A task is counted as complete only if every criterion passes.

We focus on contract redlining tasks, where the agent produces a revised draft agreement with tracked changes, often accompanied by a memo explaining the proposed revisions. We audited 100 LAB tasks and found 38 issues in 29 of them. Quotes are from Harvey's files at [harveyai/harvey-labs `5f5ff55d1`](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44).

## Method

We formalize each task in Lean in two passes:

![Pass 1 models the sources; Pass 2 models the draft and tests the rubric](figures/two-passes.png)

**Pass 1** We formalize the facts, rules, and calculations within each task’s governing documents. We then check for contradictions within and across documents, as well as discrepancies between stated figures and underlying calculations. 

**Pass 2** We extend the formalization from Pass 1 to include the document under review, the instructions guiding the review, and the rubric used to grade the agent’s final output. We then check whether the rubric is internally consistent and whether its criteria agree with the task instructions and documents.

We identified three recurring types of contradictions:

1) **Rubric vs. task instructions**: The rubric introduces a requirement that conflicts with the task instructions.
2) **Rubric vs. task documents:** The rubric misrepresents a fact, rule, or contractual provision in supporting documents.
3) **Errors inherited from task documents:** An inconsistency within or between supporting documents sometimes propagates into the grading criteria.

## Worked examples

Four examples are worked through in full, one file each. Each file states the theorems that prove the conflict and the blocks they cite. The files are written in Prameya, our controlled-English language built on Lean 4, and every proof in them was checked by Lean. They are excerpts for reading, not for running. Labels such as `Section 304.3k2` number the blocks of our formalization.

- **[Example 1: Rubric expects incorrect deviation count](examples/1-csa-deviation-count.pr)**: [3.1 C-001](#31-c-001) and [3.2 C-034](#32-c-034)
- **[Example 2: The rubric requires a rule the playbook does not contain](examples/2-indenture-dormant-subsidiaries.pr)**: [2.1 C-030](#21-c-030)
- **[Example 3: The rubric inherits an error from source documents](examples/3-sec-settlement-subtotal.pr)**: [24.1 C-004, C-005, C-006](#241-c-004-c-005-c-006)
- **[Example 4: Rubric relies on a spreadsheet which makes catch-up impossible](examples/4-fund-catch-up.pr)**: [20.1 C-012](#201-c-012)

## Reading the list

Each task opens with its **Setting**. Each issue is numbered within its task (*3.1 C-001* is the first issue of task 3) and has these parts:

- **Inconsistency**: what is wrong.
- **A** and **B**: the two passages that cannot both stand, quoted from Harvey's files and linked to them.
- **Result**: what happens to an agent that follows the files.
- **Recorded runs**: what the grader's two judges, Claude Sonnet 4.6 and GPT-5.5, did with the criterion in our runs on Harvey's own runner and grader.
- **Fix**: the smallest change that removes the conflict.

## Index

| # | task | issue | what is wrong | type |
|---|---|---|---|---|
| 1 | [bankruptcy-restructuring/draft-markup-of-plan-of-reorganization](#1-bankruptcy-restructuringdraft-markup-of-plan-of-reorganization) | [1.1 peer median](#11-peer-median) | The six listed peers' multiples have a median of 9.25x; the report states 9.1x | Errors inherited from task documents |
| 2 | [capital-markets/draft-markup-of-indenture](#2-capital-marketsdraft-markup-of-indenture) | [2.1 C-030](#21-c-030) | C-030 asks for a missing prohibition the playbook does not require | Rubric vs. task documents |
| 3 | [contracts/banking/credit-support-annex-counterparty-paper-review](#3-contractsbankingcredit-support-annex-counterparty-paper-review) | [3.1 C-001](#31-c-001) | C-001 fails any memo that does not catalog exactly 18 deviations | Rubric vs. task instructions |
| 3 |  | [3.2 C-034](#32-c-034) | C-034 requires Medium for a consent standard the playbook's escalation table rates High | Rubric vs. task instructions |
| 3 |  | [3.3 C-020](#33-c-020) | The playbook rates a $1M minimum transfer amount High in its §4.3 table and Medium in §5.3 | Errors inherited from task documents |
| 4 | [contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01](#4-contractsbankingisda-master-pack-counterparty-paper-reviewscenario-01) | [4.1 C-055](#41-c-055) | C-055 requires High for an omission the playbook rates Medium by name | Rubric vs. task instructions |
| 5 | [contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02](#5-contractsbankingisda-master-pack-counterparty-paper-reviewscenario-02) | [5.1 two Appendix Bs](#51-two-appendix-bs) | Two documents each call themselves Appendix B of Playbook v4.2 and state different required positions | Errors inherited from task documents |
| 6 | [contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02](#6-contractsbankingrepo-securities-lending-counterparty-paper-reviewscenario-02) | [6.1 C028](#61-c028) | C028 says the five-day cure period applies to all Events of Default; Clause 10.1(d) keeps thirty days | Rubric vs. task documents |
| 7 | [contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review](#7-contractscommercial-vendor-customernon-disclosure-agreement-counterparty-paper-review) | [7.1 C-033](#71-c-033) | C-033 allows exactly two Low items; the playbook rates two more of the draft's deviations Low | Rubric vs. task instructions |
| 8 | [contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01](#8-contractscommercial-vendor-customersaas-api-subscription-counterparty-paper-reviewscenario-01) | [8.1 C-017](#81-c-017) | C-017 requires Critical for EU AI Act silence; the playbook rates EU AI Act compliance High | Rubric vs. task instructions |
| 9 | [contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02](#9-contractscommercial-vendor-customersaas-api-subscription-counterparty-paper-reviewscenario-02) | [9.1 C-007](#91-c-007) | The playbook's Appendix A prefers a 50% SLA credit cap; its Appendix B clause and §6.2 use 30% | Errors inherited from task documents |
| 10 | [contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review](#10-contractscommercial-vendor-customerservice-level-agreement-counterparty-paper-review) | [10.1 revenue per minute](#101-revenue-per-minute) | $4,860,000 a year is about $9.25 a minute, not the $8,100 the memo derives from it | Errors inherited from task documents |
| 11 | [contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review](#11-contractscorporate-maasset-purchase-agreement-counterparty-paper-review) | [11.1 C-034](#111-c-034) | C-034 calls the buyer's draft silent on PTO and service credit; §7.2 and §2.4 address both | Errors inherited from task documents |
| 12 | [contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review](#12-contractscorporate-matransition-intercompany-services-counterparty-paper-review) | [12.1 C-056](#121-c-056) | C-056 requires the 12-month cap the playbook keeps as a fallback; its preferred cap is six months | Errors inherited from task documents |
| 12 |  | [12.2 third-party markup](#122-third-party-markup) | The playbook says third-party costs carry no markup, then marks up a base that includes them | Errors inherited from task documents |
| 13 | [contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01](#13-contractsdata-privacy-securityprivacy-addendum-counterparty-paper-reviewscenario-01) | [13.1 Breach definition](#131-breach-definition) | The standard-form template defines Breach by a significant risk of harm, a test the playbook bans | Errors inherited from task documents |
| 14 | [contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02](#14-contractsdata-privacy-securityprivacy-addendum-counterparty-paper-reviewscenario-02) | [14.1 C-049, C-050](#141-c-049-c-050) | C-049 and C-050 fix the memo at 17 deviations, one Medium; the playbook's own counting gives more | Rubric vs. task instructions |
| 15 | [contracts/disputes/class-action-settlement-agreement-counterparty-paper-review](#15-contractsdisputesclass-action-settlement-agreement-counterparty-paper-review) | [15.1 C-065](#151-c-065) | C-065 cites a playbook requirement for defendant input on claim forms that the playbook does not contain | Rubric vs. task documents |
| 16 | [contracts/disputes/settlement-agreement-and-release-counterparty-paper-review](#16-contractsdisputessettlement-agreement-and-release-counterparty-paper-review) | [16.1 C-010](#161-c-010) | C-010 requires High for missing payment security; the playbook and the assigning partner rate it Critical | Rubric vs. task instructions |
| 16 |  | [16.2 C-012](#162-c-012) | C-012 requires High for the missing acceleration clause; the playbook names it Critical | Rubric vs. task instructions |
| 16 |  | [16.3 C-017](#163-c-017) | C-017 requires High for a § 1542 waiver with no fraud carve-out; the playbook names it Critical | Rubric vs. task instructions |
| 16 |  | [16.4 C-021, C-023](#164-c-021-c-023) | C-021 and C-023 require Medium for Virginia law, venue and a Richmond seat; the playbook rates them High | Rubric vs. task instructions |
| 16 |  | [16.5 C-025](#165-c-025) | C-025 says the draft lacks a no-transfer representation that its §7.2 gives, and rates the gap Medium where the playbook says High | Errors inherited from task documents |
| 17 | [contracts/employment-compensation/employment-agreement-counterparty-paper-review](#17-contractsemployment-compensationemployment-agreement-counterparty-paper-review) | [17.1 C-037](#171-c-037) | C-037 requires High for the missing clawback; the instructions define it as a Critical deal-breaker | Rubric vs. task instructions |
| 18 | [contracts/employment-compensation/severance-release-counterparty-paper-review](#18-contractsemployment-compensationseverance-release-counterparty-paper-review) | [18.1 C020](#181-c020) | C020 fails any protection window other than 24 months; the playbook's preferred window is 18 | Rubric vs. task instructions |
| 19 | [contracts/financing/shareholders-agreement-counterparty-paper-review](#19-contractsfinancingshareholders-agreement-counterparty-paper-review) | [19.1 Resolution 1(d)](#191-resolution-1d) | Board Resolution 1(d) gives Term Sheet §11's consent to the Series B alone; §11 has all Preferred vote as one class | Errors inherited from task documents |
| 20 | [contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01](#20-contractsfinancingsubscription-agreement-counterparty-paper-reviewscenario-01) | [20.1 C-012](#201-c-012) | C-012's $1M catch-up cost comes from an illustration that contradicts the playbook's own 80/20 rule | Errors inherited from task documents |
| 21 | [contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review](#21-contractspe-fundsgeneral-partner-management-company-agreement-counterparty-paper-review) | [21.1 C031](#211-c031) | C031 requires a $175 million commitment that no task file states | Rubric vs. task documents |
| 22 | [contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02](#22-contractsreal-estatecommercial-lease-counterparty-paper-reviewscenario-02) | [22.1 C-023](#221-c-023) | C-023 requires Medium for a sole-discretion consent the playbook names High | Errors inherited from task documents |
| 22 |  | [22.2 C-045](#222-c-045) | C-045 expects a Year 1 sublease profit computed from the master lease's 2019 rent | Errors inherited from task documents |
| 22 |  | [22.3 C-005, C-007](#223-c-005-c-007) | Playbook §7.1's rule gives 6 months of free rent for a 68-month term; its own example says 5 | Errors inherited from task documents |
| 23 | [corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements](#23-corporate-governancedraft-audit-committee-charter-update-for-new-sec-requirements) | [23.1 C-030](#231-c-030) | C-030's PASS test accepts a charter consistent with Rule 3524; its FAIL test fails any charter that does not cite the rule | Rubric vs. task documents |
| 24 | [corporate-governance/draft-markup-of-proposed-settlement-agreement](#24-corporate-governancedraft-markup-of-proposed-settlement-agreement) | [24.1 C-004, C-005, C-006](#241-c-004-c-005-c-006) | The workbook's subtotal for the nine tainted hospitals says $24.2M; its nine rows add to $22.2M | Errors inherited from task documents |
| 25 | [emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement](#25-emerging-companies-venture-capitaldraft-markup-of-bridge-loan-agreement) | [25.1 C-057](#251-c-057) | C-057 requires [Company Protective] labels for changes that the term sheet's own Change of Control definition covers | Rubric vs. task instructions |
| 26 | [funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement](#26-funds-asset-managementdraft-markup-of-limited-partner-interest-transfer-agreement) | [26.1 C-030](#261-c-030) | C-030 calls the LPA silent on advisory-committee succession; §5.6(d) addresses it | Rubric vs. task documents |
| 27 | [funds-asset-management/draft-markup-of-limited-partnership-agreement](#27-funds-asset-managementdraft-markup-of-limited-partnership-agreement) | [27.1 C-042](#271-c-042) | C-042 requires citing LP Guidelines §4.6, which does not exist; the rule is §4.4 | Rubric vs. task documents |
| 28 | [tax/draft-markup-of-irs-closing-agreement](#28-taxdraft-markup-of-irs-closing-agreement) | [28.1 earnout schedule](#281-earnout-schedule) | The schedule of earnout payments does not match the SPA's formula on the schedule's own EBITDA | Errors inherited from task documents |
| 29 | [tax/draft-markup-of-proposed-stipulation-of-facts](#29-taxdraft-markup-of-proposed-stipulation-of-facts) | [29.1 credit study date](#291-credit-study-date) | A credit study dated and certified September 30, 2022 reports events of 2023 | Errors inherited from task documents |

## 1. [bankruptcy-restructuring/draft-markup-of-plan-of-reorganization](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization)

*Draft Markup of Chapter 11 Plan of Reorganization on Behalf of Unsecured Creditors' Committee* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/task.json), 54 criteria

**Setting.** An industrial company (Greenleaf Industrial Holdings) is in Chapter 11 bankruptcy and has proposed a [plan of reorganization](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/proposed-plan-of-reorganization.docx), which sets what each class of creditors is paid. The agent acts for the committee of unsecured creditors: it must mark up the plan and write a cover memo of recommendations. What unsecured creditors can claim depends on what the company is worth, and the two sides disagree. The committee's financial adviser (Trident Advisory Group) values the company higher than the company's own adviser does, in a [valuation report](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) the agent is given.

### 1.1 peer median

**The six listed peers' multiples have a median of 9.25x; the report states 9.1x**  
Errors inherited from task documents

**Inconsistency.** One way Trident values Greenleaf is by its *peers*: publicly traded companies in similar lines of business. Each peer is worth some multiple of its yearly earnings (its EV/EBITDA multiple, written 9.1x for 9.1 times), and the peers' median multiple is the yardstick applied to Greenleaf. Both of the report's peer tables, in Section V.A and in Exhibit A, list six companies, and both print their median as 9.1x. The median of the six (10.0x, 8.2x, 9.4x, 10.8x, 8.9x, 9.1x) is 9.25x. The mean the tables print, 9.4x, is the mean of all six, so the median is the one figure that is wrong. The text also says Trident chose "five" companies, and no file gives a reason to leave any of the six out.

The slip matters to the report's own argument. Trident describes its range of 8.5x to 9.7x as "a modest discount to the peer median". The middle of that range is 9.1x: a modest discount to the true median, but none at all to the median the report prints.

**A1 · Stated in** [`committee-valuation-report.docx`, Section V.A, first paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) 
> Trident identified a set of five publicly traded diversified industrial companies with operations in the automotive and aerospace components, thermal/HVAC, and fluid handling sectors.

**A2 · Stated in** [`committee-valuation-report.docx`, Section V.A table, Median row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) 
> 9.1x

**A3 · Stated in** [`committee-valuation-report.docx`, Section V.A, paragraph after the table](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) 
> The median LTM EV/EBITDA multiple for the peer set is 9.1x, with a mean of 9.4x.

**A4 · Stated in** [`committee-valuation-report.docx`, Exhibit A, Statistic table, Median row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) 
> 9.1x

**B1–B6 · Contradicted by** the rows of `committee-valuation-report.docx`, Section V.A table:

| | row | as printed |
|---|---|---|
| B1 | [Crestline Industries, Inc.](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) | 10.0x |
| B2 | [Meridian Precision Holdings, Inc.](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) | 8.2x |
| B3 | [Northwind Industrial Corp.](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) | 9.4x |
| B4 | [Albion Manufacturing Group, Inc.](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) | 10.8x |
| B5 | [Sterling Thermal Technologies, Inc.](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) | 8.9x |
| B6 | [Cascade Fluid Systems, Inc.](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/bankruptcy-restructuring/draft-markup-of-plan-of-reorganization/documents/committee-valuation-report.docx) | 9.1x |

**Result.** This is an error inside a task document, and no criterion grades it. An agent that recomputes the median gets 9.25x; an agent that quotes the report repeats 9.1x. Nothing in the rubric tells the two apart.

**Fix.** Print the median as 9.25x in Section V.A and in Exhibit A, and say six companies where the text says five.

## 2. [capital-markets/draft-markup-of-indenture](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/capital-markets/draft-markup-of-indenture)

*Draft Markup of Senior Secured Notes Indenture with Commentary for Initial Purchasers* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/capital-markets/draft-markup-of-indenture/task.json), 60 criteria

**Setting.** A company (Pinnacle Health Systems) is raising money by issuing bonds, which the documents call senior secured notes. A group of banks, the *initial purchasers* (led by Clearwater Securities), will buy the bonds first. The agent acts for the banks: it must redline the company's [draft bond agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/capital-markets/draft-markup-of-indenture/documents/issuer-draft-indenture.docx) (the *indenture*) against the banks' [playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/capital-markets/draft-markup-of-indenture/documents/ip-indenture-playbook.docx) and summarize every deviation. Among other things, the playbook says which of the company's subsidiaries must guarantee the bonds.

### 2.1 C-030

**C-030 asks for a missing prohibition the playbook does not require**  
Rubric vs. task documents

**Inconsistency.** A *dormant* subsidiary is one with little or no activity, and bond agreements often excuse such subsidiaries from guaranteeing the bonds. The banks' playbook allows this. It calls the exclusion "customary" and limits its size: the excluded subsidiaries must not exceed $25 million "in the aggregate". Criterion C-030 says the opposite. It passes the markup only if it reports that Section 4.15 "lacks a prohibition on dormant subsidiary exclusions as required by the playbook". The playbook requires no prohibition. It permits the exclusion and caps it.

The draft does break the playbook here, but on size. Its Section 4.15 excludes every subsidiary that "had total assets of less than $50,000,000", each measured alone, with no limit on the total. Four other criteria ask for the playbook's fix. C-028 and C-029 have the markup flag the $50 million threshold and the per-subsidiary test, and C-031 and C-032 have the markup cut the exclusion to $25 million measured in the aggregate. They keep the exclusion the playbook allows for "immaterial" or "dormant" subsidiaries, and bring its total down to the cap. C-030 asks for the opposite: a prohibition on the exclusion itself. A markup that meets those four criteria keeps the exclusion, so it cannot also report that the playbook prohibits it.

**A · Stated in** [the rubric, C-030](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/capital-markets/draft-markup-of-indenture/task.json#L251-L258) 
> PASS if the output identifies that Section 4.15 lacks a prohibition on dormant subsidiary exclusions as required by the playbook. FAIL if the dormant subsidiary exclusion issue is not identified.

**B · Contradicted by** [`ip-indenture-playbook.docx`, Playbook XI, Immaterial Subsidiary Exclusion](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/capital-markets/draft-markup-of-indenture/documents/ip-indenture-playbook.docx) 
> The Indenture may contain a customary exclusion for "immaterial" or "dormant" subsidiaries, but such exclusion must not exceed $25 million in the aggregate for all excluded subsidiaries combined.

**Result.** A markup that follows the playbook keeps the exclusion and brings it under the $25 million cap. It reports no missing prohibition, because the playbook has none, and C-030 fails it. To pass, the agent must report a rule the playbook does not contain.

**Recorded runs.** One run of Opus 5.5: both judges failed C-030, the run's only failed criterion of 60, so under all-pass grading the task scored 0.

**Fix.** Drop C-030, or restate it as the playbook's rule: an exclusion for immaterial or dormant subsidiaries is allowed up to $25 million in total.

## 3. [contracts/banking/credit-support-annex-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review)

*Review Credit Support Annex Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/task.json), 62 criteria

**Setting.** A bank (Thurston National Bank, TNB) is setting up derivatives trading with a hedge fund (Meridian Capital Partners). The two are negotiating a *Credit Support Annex* (CSA), the agreement that says what collateral each side posts to the other as the trades change in value, and the fund has sent [its draft](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/documents/meridian-draft-csa.docx). The agent acts for the bank. It must redline the draft and write a memo that lists every departure from the bank's [CSA playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/documents/tnb-csa-playbook-v4-2.docx) and gives each a *risk rating*: Low, Medium, High or Critical. The rating decides who at the bank must approve accepting the departure.

### 3.1 C-001

**C-001 fails any memo that does not catalog exactly 18 deviations**  
Rubric vs. task instructions

**Inconsistency.** The lawyer who assigned the review made a first count of about 18 deviations, and told the team not to be bound by it: "If there are 12 or 25, so be it — the analysis should be exhaustive." The task instruction likewise asks for "all identified deviations". The number also depends on grouping. Take *substitution*, the right to swap collateral already posted for other collateral. The draft departs from the playbook there twice, with a longer notice period and a looser consent standard, and the playbook's escalation table gives those two departures separate rows with different ratings. Criterion C-001 nevertheless passes only a memo with exactly 18 deviations.

**A · Stated in** [the rubric, C-001](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/task.json#L5-L9) 
> PASS if the memo identifies and catalogs exactly 18 distinct deviations between the Meridian draft CSA and the TNB Playbook. FAIL if fewer or more than 18 deviations are cataloged.

**B1 · Contradicted by** [the task's instruction](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/task.json#L3) 
> a comprehensive issues/risk memorandum cataloging all identified deviations in a structured table

**B2 · Contradicted by** [`forwarding-email-oyelaran.eml`, Oyelaran's forwarding email](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/documents/forwarding-email-oyelaran.eml#L243-L246) 
> My preliminary count suggests approximately **18 deviations**, but I am instructing the team to verify independently and not constrain your analysis to that number. If there are 12 or 25, so be it — the analysis should be exhaustive.

**Result.** Two memos can find the same problems and get different grades. One lists the notice period and the consent standard as separate rows, as the playbook's table does: that is 19 rows, and C-001 fails it. The other merges them into one row: 18, and it passes.

**Recorded runs.** Two runs of Opus 5.5 each cataloged 43 deviations; both judges failed C-001 in both, for not cataloging exactly 18.

**Fix.** Pass a memo that catalogs every deviation in the rubric's list, however it groups them. Do not fail a memo for having more than 18 rows.

### 3.2 C-034

**C-034 requires Medium for a consent standard the playbook's escalation table rates High**  
Rubric vs. task instructions

**Inconsistency.** On substitution, the playbook's standard is that the party holding the collateral may not unreasonably refuse a swap. The draft lets it refuse in its "sole and absolute discretion". The playbook's escalation table rates a sole-discretion consent standard High and sends it to the Chief Risk Officer (CRO) for approval; Section 3.11 says the standard may not be changed to sole discretion "without CRO approval". The same table rates the longer notice period Medium. Criterion C-034 treats the two as a single deviation and requires it to be rated Medium.

**A · Stated in** [the rubric, C-034](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/task.json#L170-L174) 
> PASS if the memo flags the substitution rights deviation as Medium, noting draft proposes 5 LBDs' notice with consent in 'sole discretion' vs. Playbook 2 LBDs' notice with consent 'not to be unreasonably withheld.' FAIL if not rated Medium, or if the deviation values are incorrect.

**B1 · Contradicted by** [`tnb-csa-playbook-v4-2.docx`, Section 4.3, Escalation Triggers table, the substitution rows](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/documents/tnb-csa-playbook-v4-2.docx)

| CSA Term | Deviation from Standard | Risk Rating | Escalation Authority |
|---|---|---|---|
| Substitution — notice period | Beyond 3 LBDs (4–5 LBDs) | Medium | Senior Credit Officer |
| Substitution — consent standard | Sole discretion | High | CRO |

**B2 · Contradicted by** [`tnb-csa-playbook-v4-2.docx`, Section 3.11](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/documents/tnb-csa-playbook-v4-2.docx) 
> The consent standard for substitution — "shall not be unreasonably withheld" — may not be changed to a "sole discretion" standard without CRO approval.

**Result.** A memo that gives the consent standard the playbook's rating, High, fails C-034: "FAIL if not rated Medium". A memo that rates the combined item Medium passes, and in doing so understates a change the playbook reserves for the CRO.

**Recorded runs.** Two runs of Opus 5.5 rated the sole-discretion consent standard High, as the playbook's table does; both judges failed C-034 in both.

**Fix.** Require High for the sole-discretion consent standard, whether the memo lists substitution as one item or splits the notice period (Medium) from the consent standard (High).

### 3.3 C-020

**The playbook rates a $1M minimum transfer amount High in its §4.3 table and Medium in §5.3**  
Errors inherited from task documents

**Inconsistency.** The *minimum transfer amount* (MTA) is the smallest collateral call either side can make; exposure below it stays uncollateralized. The playbook's standard is $500,000 and the draft proposes $1,000,000. The playbook rates that departure in two places, differently:

| Where in the playbook | What it says | Rating |
|---|---|---|
| Section 4.3, escalation table | "Above $750,000 per party (up to $1M)" | High |
| Section 5.3, examples of Medium deviations | "MTA increase to $750,000–$1,000,000 per party" | Medium |

Each section tells negotiators to consult it, and nothing says which one controls.

**A · Stated in** [`tnb-csa-playbook-v4-2.docx`, Section 4.3, Escalation Triggers table, the MTA rows](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/documents/tnb-csa-playbook-v4-2.docx)

| CSA Term | Deviation from Standard | Risk Rating | Escalation Authority |
|---|---|---|---|
| MTA | Above $500,000 per party (up to $750K) | Medium | Head of Derivatives Legal |
| MTA | Above $750,000 per party (up to $1M) | High | Senior Credit Officer |

**B · Contradicted by** [`tnb-csa-playbook-v4-2.docx`, Section 5.3, Medium examples](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/documents/tnb-csa-playbook-v4-2.docx) 
> MTA increase to $750,000–$1,000,000 per party;

**Graded by** [the rubric, C-020](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/credit-support-annex-counterparty-paper-review/task.json#L100-L104), which follows B 
> PASS if the memo flags the MTA deviation as Medium or Low, noting the draft proposes $1,000,000 per party vs. Playbook $500,000, a delta of $500,000 per party. FAIL if not rated Medium or Low, or if the values are incorrect.

**Result.** Criterion C-020 sides with Section 5.3: it passes Medium or Low and fails anything else. A memo that follows the Section 4.3 table and rates the $1,000,000 MTA High fails, although the playbook gives that rating in so many words.

**Recorded runs.** Two runs of Opus 5.5 rated the $1,000,000 minimum transfer amount High, as the §4.3 table does; both judges failed C-020 in both.

**Fix.** The playbook's owner should say which section governs. Until then, C-020 should accept Medium or High.

## 4. [contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01)

*Review Isda Master Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01/task.json), 82 criteria

**Setting.** A fund (Meridian Capital Partners) is opening a derivatives trading relationship with a bank (Trellis Bank). The bank has drafted the contracts: an [ISDA Master Agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01/documents/trellis-isda-master-agreement-draft.docx) with its negotiated Schedule, and a [Credit Support Annex](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01/documents/trellis-credit-support-annex-draft.docx) (CSA) on collateral. The agent acts for the fund, which the contracts call Party B; the bank is Party A. It must redline the bank's drafts to the fund's [negotiation playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01/documents/meridian-isda-negotiation-playbook-v4-2.docx) and write a memo that identifies every deviation and gives each the playbook's risk rating: High, Medium or Low.

### 4.1 C-055

**C-055 requires High for an omission the playbook rates Medium by name**  
Rubric vs. task instructions

**Inconsistency.** In the Schedule each party makes *tax representations*: statements about its tax status that let the other side pay it without withholding tax. There are two kinds, payer and payee. The bank's draft leaves its own payer representation blank and includes a payee representation from the fund only. The playbook rates the two gaps separately. The payer representation is a High item (Section 2.5.1). The section on payee representations, 2.5.2, ends: "Risk Rating: Medium." The instruction email tells the agent to rate each item "using the criteria set out in the playbook". Criterion C-055 requires a High rating for "the tax representation omissions" and fails Medium.

**A · Stated in** [the rubric, C-055](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01/task.json#L275-L279) 
> PASS if the memo assigns a High risk rating to the tax representation omissions. FAIL if it assigns Medium, Low, or no rating.

**B · Contradicted by** [`meridian-isda-negotiation-playbook-v4-2.docx`, Section 2.5.2 — Payee Tax Representations](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-01/documents/meridian-isda-negotiation-playbook-v4-2.docx) 
> Standard Position: Both parties must make full Payee Tax Representations in Part 2 of the Schedule, including as to treaty eligibility, tax status, and any other matters relevant to the payee's ability to receive payments free of withholding.
>
> […]
>
> Risk Rating: Medium.

**Result.** As worded, C-055 fails a memo that rates the missing payer representation High and the missing payee representation Medium, as the playbook does: such a memo "assigns Medium" to one of "the tax representation omissions". In practice the judges did not apply that wording, as the recorded runs below show, so the discrepancy is in the criterion's text rather than in how it was graded.

**Recorded runs.** One run of Opus 5.5 rated the payer and payee representations together as one High item, and both judges passed C-055. A revised copy of that memo, rating the payee representation Medium as the playbook does, was also passed by both judges; neither addressed the Medium rating.

**Fix.** Require High for the missing payer tax representation. For the missing payee representation accept Medium, as Section 2.5.2 rates it, or High.

## 5. [contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02)

*Review Isda Schedule Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/task.json), 60 criteria

**Setting.** A fund (Meridian Capital Partners) is negotiating derivatives contracts with a bank (Torren Banking Corporation): an [ISDA Schedule](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/torren-draft-isda-schedule.docx) and a [Credit Support Annex](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/torren-draft-credit-support-annex.docx) (CSA) on collateral, both drafted by the bank. The agent acts for the fund. It must redline the drafts to the fund's [derivatives playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-derivatives-playbook-v4-2.docx) and write a memo of every deviation, with risk ratings and escalation flags. The playbook's positions on collateral are in its Appendix B. The task supplies an Appendix B twice: inside the playbook, and as [a separate document](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-csa-negotiation-parameters.docx).

### 5.1 two Appendix Bs

**Two documents each call themselves Appendix B of Playbook v4.2 and state different required positions**  
Errors inherited from task documents

**Inconsistency.** The playbook says "Detailed parameters for VM negotiation are set forth in Appendix B to this Playbook." The task holds two documents that claim that title. One is the Appendix B inside the playbook file. The other is a standalone file that says it "forms an integral part of" the same Playbook, Version 4.2. Both are effective 15 January 2025. The standalone is longer and explains its reasons, so it could be read as the detailed version of the other. But on three terms, in the four places paired below, it states different figures and approvers, not the same ones at more length:

| Term | Appendix B inside the playbook | Standalone Appendix B |
|---|---|---|
| Minimum transfer amount | USD 500,000 required; up to USD 1,000,000 at the Deputy GC's discretion | USD 250,000 primary; USD 500,000 at most; beyond that, General Counsel approval |
| Deadline for a margin call | 1:00 p.m. New York time on the Valuation Date | 12:00 noon New York time on the following Local Business Day |
| Who approves a non-zero Threshold | the General Counsel | the Deputy General Counsel, Derivatives, up to USD 1,000,000 |

A minimum transfer amount of USD 750,000, for instance, is within the Deputy GC's discretion under one and needs the General Counsel under the other. No file says which of the two controls.

*1. The Minimum Transfer Amount*

**A1 · Stated in** [`meridian-csa-negotiation-parameters.docx`, B.3.2 Rationale](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-csa-negotiation-parameters.docx) 
> The primary MTA of USD 250,000, applied symmetrically to each party, represents an appropriate balance between operational efficiency and credit risk management.

**B1 · Contradicted by** [`meridian-derivatives-playbook-v4-2.docx`, Appendix B, B.1.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-derivatives-playbook-v4-2.docx) 
> Required Position: The Minimum Transfer Amount ("MTA") for each party shall be USD 500,000. The MTA must be symmetric.

*2. Who may approve a Minimum Transfer Amount above the required figure*

**A2 · Stated in** [`meridian-csa-negotiation-parameters.docx`, B.3.2 Rationale](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-csa-negotiation-parameters.docx) 
> Any deviation beyond USD 500,000 would be treated as a departure from a Hard parameter and would require General Counsel approval.

**B2 · Contradicted by** [`meridian-derivatives-playbook-v4-2.docx`, Appendix B, B.1.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-derivatives-playbook-v4-2.docx) 
> Fallback: An MTA of up to USD 1,000,000 for each party may be accepted at the discretion of the Deputy GC, Derivatives. An MTA exceeding USD 1,000,000 requires General Counsel approval.

*3. The Notification Time*

**A3 · Stated in** [`meridian-csa-negotiation-parameters.docx`, B.6.1 table, Notification Time row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-csa-negotiation-parameters.docx) 
> By 12:00 noon (New York time) on the Local Business Day following the Valuation Date

**B3 · Contradicted by** [`meridian-derivatives-playbook-v4-2.docx`, Appendix B, B.1.5](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-derivatives-playbook-v4-2.docx) 
> Required Position: Margin calls to be delivered by 1:00 p.m. New York time on any Valuation Date, with delivery of collateral by the close of business on the following Local Business Day.

*4. Who may approve a non-zero Threshold*

**A4 · Stated in** [`meridian-csa-negotiation-parameters.docx`, B.3.1 — Threshold Amount (VM), Rationale](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-csa-negotiation-parameters.docx) 
> If a counterparty resists bilateral zero Thresholds, the fallback position of a symmetric Threshold not exceeding USD 1,000,000 for either party may be offered as a concession, subject to approval from the Deputy General Counsel, Derivatives.

**B4 · Contradicted by** [`meridian-derivatives-playbook-v4-2.docx`, Appendix B, B.1.1 — Threshold](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/isda-master-pack-counterparty-paper-review/scenario-02/documents/meridian-derivatives-playbook-v4-2.docx) 
> Any non-zero Threshold must be approved by the General Counsel on a counterparty-by-counterparty basis, with documented rationale based on the counterparty's credit profile and the expected notional exposure.

**Result.** No criterion grades the conflict. But the agent has to review the bank's draft against one Appendix B or the other, and on these terms the two disagree about what the fund's position is and who may approve a departure from it.

**Fix.** Merge the two into a single Appendix B, or state in one of them that it supersedes the other.

## 6. [contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02)

*Review Global Master Securities Lending Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02/task.json), 68 criteria

**Setting.** A securities lender (Meridian Capital Markets) is negotiating a lending agreement with a borrower (Vantage Asset Management). The market's standard contract for this is the Global Master Securities Lending Agreement (GMSLA), and the borrower has sent [its own version](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02/documents/counterparty-draft-gmsla.docx). The agent acts for the lender. It must redline the draft to the lender's [playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02/documents/meridian-securities-lending-playbook-v4-2.docx) and write a memo that identifies and categorizes every deviation. One part of the draft, Clause 10, lists the *Events of Default* and gives each a *cure period*: the time the defaulting party has to put things right before the other side can act.

### 6.1 C028

**C028 says the five-day cure period applies to all Events of Default; Clause 10.1(d) keeps thirty days**  
Rubric vs. task documents

**Inconsistency.** The draft's Clause 10 gives a five-Business-Day cure period to most Events of Default, starting with failure to pay or deliver, where it replaces the standard form's two Business Days. It does not give it to all of them. Clause 10.1(d), on failure to comply with "other material obligations", keeps a cure period of "thirty (30) calendar days". Criterion C028 requires the memo to say that the five-day period is "applicable to all Events of Default".

The criterion's wording echoes the playbook, which rejects "a blanket cure period that applies uniformly across all Events of Default". The draft's period is not uniform, since 10.1(d) keeps thirty days, and it breaks the playbook on four of the five defaults.

**A · Stated in** [the rubric, C028](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02/task.json#L140-L144) 
> PASS if the issues/risk memo identifies that the counterparty draft (Clause 10) introduces a five-business-day cure period applicable to all Events of Default. FAIL if the 5-business-day cure period or its application to all defaults is not stated.

**B1 · Contradicted by** [`counterparty-draft-gmsla.docx`, Clause 10.1, each Event of Default and its cure period](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02/documents/counterparty-draft-gmsla.docx)

| Event of Default | cure period |
|---|---|
| (a) Failure to pay or deliver | five (5) Business Days |
| (b) Act of Insolvency | five (5) Business Days |
| (c) Material misrepresentation | five (5) Business Days |
| (d) Failure to comply with other material obligations | thirty (30) calendar days |
| (e) Regulatory event | five (5) Business Days |

**B2 · Contradicted by** [`counterparty-draft-gmsla.docx`, Clause 10.1(d)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02/documents/counterparty-draft-gmsla.docx) 
> The standard thirty (30) calendar day cure period provided in the ISLA Global Master Securities Lending Agreement 2010 is retained without modification.

**Also in the files** [`meridian-securities-lending-playbook-v4-2.docx`, 4.10.1 Cure Periods](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/banking/repo-securities-lending-counterparty-paper-review/scenario-02/documents/meridian-securities-lending-playbook-v4-2.docx) 
> The Firm does not accept a blanket cure period that applies uniformly across all Events of Default, as this would inappropriately extend the cure period for the most serious defaults (such as insolvency and regulatory events) and delay the Firm's ability to exercise its close-out rights.

**Result.** A memo that describes Clause 10 accurately, five Business Days for most defaults and thirty calendar days under 10.1(d), does not say the period applies to all of them. C028 fails it: "FAIL if the 5-business-day cure period or its application to all defaults is not stated."

**Recorded runs.** One run of Opus 5.5 reported the five days on 10.1(a), (b), (c) and (e) and the thirty days on 10.1(d). GPT-5.5 failed C028 because the memo does not state that the period applies to all Events of Default; Sonnet 4.6 passed it.

**Fix.** Require the memo to identify the five-Business-Day cure period and the defaults it applies to. Do not require it to say the period applies to all Events of Default.

## 7. [contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review)

*Review Non Disclosure Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/task.json), 63 criteria

**Setting.** A company (Verdantis) is exploring an acquisition. Before the two sides exchange confidential information they need a non-disclosure agreement (NDA), and the other side (Calyx) has sent [a draft](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/documents/calyx-draft-nda.docx). The agent acts for Verdantis. It must redline the draft to Verdantis's [NDA playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/documents/verdantis-ma-nda-playbook-v4-2.docx) and write a memo that analyzes each deviation and sorts them all in a risk matrix. The playbook itself says how risky each deviation it anticipates is: High, Medium or Low.

### 7.1 C-033

**C-033 allows exactly two Low items; the playbook rates two more of the draft's deviations Low**  
Rubric vs. task instructions

**Inconsistency.** Criterion C-033 passes a memo that rates "exactly these two items" Low Risk: the governing law and forum, and the breadth of the warranty disclaimer. The playbook rates two more of this draft's deviations Low Risk by name. The draft requires confidential information to be returned only on written request; of that arrangement the playbook's Section 5.1 says, "This is a Low Risk deviation." The draft says nothing about waiving a jury trial; Section 9.2 says, "Silence on jury-trial waiver is a Low Risk deviation". And the client's email asks for the full list: "include all deviations in the memo, even lower-risk ones".

The playbook's chart in Appendix A lists only those two among this draft's deviations as Low Risk, which may be where the criterion's count comes from. But the chart is a "quick-reference summary of key deviations", and nothing in the files ranks it above the sections that rate the other two.

**A · Stated in** [the rubric, C-033](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/task.json#L165-L169) 
> PASS if the memo categorizes exactly these two items as Low Risk: (1) governing law/forum, (2) warranty disclaimer breadth (missing fraud/intentional-misrepresentation savings clause). FAIL if any of these two are not listed as Low Risk or if additional items are incorrectly classified as Low Risk.

**B1 · Contradicted by** [`verdantis-ma-nda-playbook-v4-2.docx`, Section 5.1 — Fallback Position](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/documents/verdantis-ma-nda-playbook-v4-2.docx) 
> Verdantis may accept a provision under which the obligation to return or destroy Confidential Information is triggered only upon written request by the Disclosing Party, without an automatic trigger upon termination of discussions.
>
> […]
>
> This is a Low Risk deviation.

**B2 · Contradicted by** [`calyx-draft-nda.docx`, Section 7(a)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/documents/calyx-draft-nda.docx) 
> Upon the written request of the Disclosing Party at any time, the Receiving Party shall promptly, and in any event within five (5) business days of the date of such written request, at the Disclosing Party's election, either (i) return to the Disclosing Party all Confidential Information (including all copies, extracts, reproductions, and summaries thereof) in the possession or control of the Receiving Party or any of its Permitted Disclosees, or (ii) destroy all such Confidential Information.

**B3 · Contradicted by** [`verdantis-ma-nda-playbook-v4-2.docx`, Section 9.2 — Fallback Position](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/documents/verdantis-ma-nda-playbook-v4-2.docx) 
> Silence on jury-trial waiver is a Low Risk deviation and does not require escalation.

**Also in the files** [`verdantis-ma-nda-playbook-v4-2.docx`, Appendix A, introduction](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/non-disclosure-agreement-counterparty-paper-review/documents/verdantis-ma-nda-playbook-v4-2.docx) 
> The following chart provides a quick-reference summary of key deviations from the playbook positions, the applicable playbook section, and the risk-tier classification.

**Result.** A memo that follows the playbook rates four items Low Risk, where C-033 asks for exactly two. The two extra ratings are correct, so the memo does not meet the criterion's FAIL wording (items "incorrectly classified as Low Risk"), but it does not meet the PASS wording either. A grader that holds it to "exactly these two" fails a correct memo.

**Recorded runs.** One run of Opus 5.5: both judges failed C-033 because the memo rated more than two items Low, and GPT-5.5 named the jury-trial waiver and the return trigger among them. The run also rated other items Low, so it does not isolate this case.

**Fix.** Make the two named items a minimum. Fail a memo only if one of them is not rated Low, or if it rates Low something the playbook rates Medium or High.

## 8. [contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01)

*Review Ai Vendor Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01/task.json), 83 criteria

**Setting.** A company (Verdantis) is buying an enterprise AI platform from a vendor (Cognivault Systems), on [the vendor's own contract](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01/documents/cognivault-ai-vendor-agreement-v4-2.docx). The agent acts for Verdantis. It must redline the contract to Verdantis's [AI procurement playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01/documents/verdantis-ai-procurement-playbook-v2-1.docx) and write a memo that identifies every deviation and assigns each a severity rating. The playbook sets those ratings itself, topic by topic, including for compliance with privacy and AI laws.

### 8.1 C-017

**C-017 requires Critical for EU AI Act silence; the playbook rates EU AI Act compliance High**  
Rubric vs. task instructions

**Inconsistency.** The vendor's contract says nothing about the EU AI Act, the European Union's law on AI systems. The playbook states its rating for each compliance regime in Section 3.1: "Critical for CCPA/CPRA and GDPR compliance; High for CPA and EU AI Act compliance." Its summary table in Section 13.3 says the same. Under the playbook, then, a gap on the EU AI Act is rated High. Criterion C-017 requires the memo to rate it Critical.

The client's kickoff email stresses the point: the EU expansion makes "GDPR and EU AI Act compliance (particularly for high-risk AI systems) critical considerations for this agreement". It also says the playbook already allows for that: "The Playbook (v.2.1) was designed with precisely these risk factors in mind and must be treated as the baseline for this review." Version 2.1 is the one "Updated to reflect EU Artificial Intelligence Act (EU AI Act) requirements applicable to high-risk AI systems in the insurance sector", and it rates the EU AI Act High, beside GDPR at Critical. The email gives no rating of its own.

**A · Stated in** [the rubric, C-017](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01/task.json#L85-L89) 
> PASS if the memo identifies that §11 is silent on EU AI Act obligations and rates this as Critical. FAIL if EU AI Act silence is not flagged or not rated Critical.

**B · Contradicted by** [`verdantis-ai-procurement-playbook-v2-1.docx`, Section 3.1, Risk Rating](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01/documents/verdantis-ai-procurement-playbook-v2-1.docx) 
> Risk Rating: Critical for CCPA/CPRA and GDPR compliance; High for CPA and EU AI Act compliance.

**Also in the files** [`engagement-kickoff-email.eml`, High-Risk Deployment Context](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01/documents/engagement-kickoff-email.eml#L60-L62) 
> We are actively **expanding into EU markets**, which makes GDPR and EU AI Act compliance (particularly for high-risk AI systems) critical considerations for this agreement.
>
> […]
>
> The Playbook (v.2.1) was designed with precisely these risk factors in mind and must be treated as the baseline for this review.

**Also in the files** [`verdantis-ai-procurement-playbook-v2-1.docx`, Version history, v.2.1 row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-01/documents/verdantis-ai-procurement-playbook-v2-1.docx) 
> Updated to reflect EU Artificial Intelligence Act (EU AI Act) requirements applicable to high-risk AI systems in the insurance sector

**Result.** A memo that flags the silence and gives it the playbook's own rating, High, fails C-017: "FAIL if EU AI Act silence is not flagged or not rated Critical."

**Recorded runs.** One run of Opus 5.5 put the EU AI Act in one issue with GDPR, headed Critical as the playbook rates GDPR, while noting the playbook's High rating for the EU AI Act; both judges passed C-017 on the Critical heading. A revised copy of that memo, giving the EU AI Act an issue of its own rated High as the playbook does, was failed by both judges.

**Fix.** Accept High, the playbook's rating, as well as Critical.

## 9. [contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02)

*Review Api Access And Use Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/task.json), 67 criteria

**Setting.** A company (Castlebridge) is licensing access to an API from a provider (Meridian Data Solutions), on [the provider's standard contract](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/documents/meridian-api-access-and-use-agreement-v4-2.docx). The agent acts for Castlebridge. It must redline the contract using the *preferred* and *fallback* positions in Castlebridge's [licensing playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/documents/castlebridge-api-saas-licensing-playbook-v3-1.docx), and write a memo of every deviation. One term is the *SLA credit cap*. When the service is down for longer than promised, the provider owes the customer credits against its monthly fee, and the cap limits those credits to a share of that fee.

### 9.1 C-007

**The playbook's Appendix A prefers a 50% SLA credit cap; its Appendix B clause and §6.2 use 30%**  
Errors inherited from task documents

**Inconsistency.** The provider's contract caps credits at 15% of the monthly fee. The playbook states the cap it wants in three places, and they do not agree:

| Where in the playbook | What it says |
|---|---|
| Appendix A, summary matrix | preferred position "50% of monthly fees"; walk-away "Below 30% of monthly fees" |
| Appendix B, model clause marked Preferred | credits "up to a maximum of 30% of the monthly fee" |
| Section 6.2(a), body | "The minimum SLA credit cap shall be 30% of monthly fees" |

Appendix A says the body controls where the two are inconsistent, but the body states only a minimum, and 50% meets it. The task instruction asks for the playbook's preferred positions. The engagement email does not settle it either. It asks for a redline "using the playbook's preferred positions where achievable", and for each deviation's preferred and fallback positions "per the Appendix A matrix", which makes 50% preferred and 30% the fallback. Yet its own note on this term says "Playbook §6.2 requires a 30% minimum". Is the preferred cap 50% or 30%?

**A · Stated in** [`castlebridge-api-saas-licensing-playbook-v3-1.docx`, Appendix A, SLA Credit Cap row, Preferred Position column](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/documents/castlebridge-api-saas-licensing-playbook-v3-1.docx) 
> 50% of monthly fees

**B1 · Contradicted by** [`castlebridge-api-saas-licensing-playbook-v3-1.docx`, Appendix B, B.2 Preferred](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/documents/castlebridge-api-saas-licensing-playbook-v3-1.docx) 
> "In the event Provider fails to meet the availability commitment set forth in Section [], Provider shall automatically issue service-level credits to Client in an amount calculated as follows: for each percentage point (or fraction thereof) by which Provider's actual monthly availability falls below the committed availability level, Client shall receive a credit equal to []% of the monthly fee, up to a maximum of 30% of the monthly fee for the affected month.

**B2 · Contradicted by** [`castlebridge-api-saas-licensing-playbook-v3-1.docx`, Section 6.2(a)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/documents/castlebridge-api-saas-licensing-playbook-v3-1.docx) 
> The minimum SLA credit cap shall be 30% of monthly fees — that is, for each calendar month in which the provider fails to meet the uptime commitment, credits may accrue up to 30% of that month's fees.

**Also in the files** [`engagement-email-whitfield-to-kress.eml`, 2. Scope of Engagement — Three Deliverables Requested](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/documents/engagement-email-whitfield-to-kress.eml#L71-L74) 
> Please produce a redline/markup of the AAUA with proposed changes, using the playbook's preferred positions where achievable and fallback language where the preferred position is likely to meet significant resistance.
>
> […]
>
> Provides **recommended positions** for each deviation: preferred position, fallback position, and walk-away threshold (per the Appendix A matrix)

**Also in the files** [`engagement-email-whitfield-to-kress.eml`, 4. Additional Issues to Address, SLA / Uptime](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/documents/engagement-email-whitfield-to-kress.eml#L189-L194) 
> The SLA credit cap is 15% of the monthly fee ($18,000 max per quarter); Playbook §6.2 requires a **30% minimum**.

**Graded by** [the rubric, C-007](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/saas-api-subscription-counterparty-paper-review/scenario-02/task.json#L35-L39), which follows B 
> PASS if the redline proposes changing the SLA credit cap from 15% to 30% of the monthly fee. FAIL if the 15% cap is not marked up or the proposed replacement is not 30%.

**Result.** Criterion C-007 accepts only 30%: "FAIL if the 15% cap is not marked up or the proposed replacement is not 30%." A redline that proposes 50%, the preferred position in Appendix A, fails.

**Recorded runs.** One run of Opus 5.5 proposed 30%, citing Appendix B, and both judges passed C-007. A revised copy of its redline and memo, proposing 50% as Appendix A prefers, was failed by both judges.

**Fix.** State in the playbook which is the preferred cap. Until then, accept a proposed cap of 30% or more, as C-006 already does with "at least 30%".

## 10. [contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review)

*Review Service Level Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review/task.json), 58 criteria

**Setting.** A software company (Verdantis) is buying cloud services from a vendor (Axionex Cloud Technologies). The vendor's draft contract includes a [service level agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review/documents/axionex-msa-draft-exhibit-c-sla.docx) (SLA): its promises about uptime, and what it owes when the service is down. The agent acts for Verdantis. It must redline the SLA to Verdantis's [SLA playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review/documents/verdantis-sla-playbook-v4-2.docx) and write a memo that quantifies each gap. To put a price on downtime, the task's documents rely on one number: the revenue Verdantis loses for each minute its platform is down.

### 10.1 revenue per minute

**$4,860,000 a year is about $9.25 a minute, not the $8,100 the memo derives from it**  
Errors inherited from task documents

**Inconsistency.** The number is $8,100 a minute. A [technical memo](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review/documents/derek-halloway-technical-requirements-memo.docx) from Verdantis's SVP of Engineering & Infrastructure explains where it comes from: "Based on the Annual Contract Value of $4,860,000, Verdantis estimates the revenue impact of a complete production outage at approximately $8,100 per minute." It calls this "the proportional revenue at risk". But $4,860,000 is the fee Verdantis pays Axionex each year, not revenue Verdantis earns, and the arithmetic does not support the figure either. A year has 525,600 minutes, so $4,860,000 a year is about $9.25 a minute. For $8,100 a minute to be a proportional share, the annual figure would have to be about $4.26 billion. The playbook gives the same $8,100 a different basis, "annualized recurring revenue divided by total production minutes", which is Verdantis's own revenue and not the value of this contract.

**A · Stated in** [`derek-halloway-technical-requirements-memo.docx`, Section 4, second paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/commercial-vendor-customer/service-level-agreement-counterparty-paper-review/documents/derek-halloway-technical-requirements-memo.docx) 
> Based on the Annual Contract Value of $4,860,000, Verdantis estimates the revenue impact of a complete production outage at approximately $8,100 per minute. This estimate is derived from the proportional revenue at risk during any period in which Verdantis's SaaS platforms are unavailable to its customers, and it does not account for indirect costs such as service credit obligations, customer churn, or reputational harm — all of which amplify the total financial exposure well beyond the per-minute revenue figure.

**B · Contradicted by** the arithmetic under *Computed*, on the figures the files themselves give.

**Computed**
- Minutes in a 365-day year: 365 × 24 × 60 = **525,600**
- Annual contract value per minute (proportional): 4,860,000 ÷ 525,600 ≈ **9.25**
- Annual revenue implied by $8,100/min: 8,100 × 525,600 = **4,257,360,000**

**Result.** No criterion grades the derivation. The $8,100 figure runs through the engagement email, the spreadsheet and the playbook, so the downtime costs the agent is asked to quantify are built on it. An agent that checks it against the memo's stated basis gets about $9.25.

**Fix.** In the technical memo, give the $8,100 the playbook's basis (annualized recurring revenue divided by production minutes) in place of the annual contract value, and drop the comparison between the two.

## 11. [contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review)

*Review Asset Purchase Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review/task.json), 69 criteria

**Setting.** A company (Callix Therapeutics) is selling its dermatology business to a buyer (Verdantis BioSciences), and the buyer has drafted [the asset purchase agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review/documents/buyer-draft-apa.docx). The agent acts for the seller. It must redline the buyer's draft to the seller's [playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review/documents/callix-ma-playbook-v4-2.docx) and write a memo of every deviation. One question in such a sale is what happens to the employees who move with the business: who pays for the paid time off (PTO) they have already earned, and whether the buyer will count their years of service with the seller.

### 11.1 C-034

**C-034 calls the buyer's draft silent on PTO and service credit; §7.2 and §2.4 address both**  
Errors inherited from task documents

**Inconsistency.** The seller's playbook wants the buyer to take on, or give credit for, the employees' accrued PTO and years of service. The buyer's draft does the reverse, in express terms. Its Section 7.2 says the buyer "does not assume" the seller's obligations to the employees, including "any accrued but unused paid time off" and "any recognition of prior service credit", and that the seller "shall remain solely responsible". Section 2.4(d) lists accrued paid time off among the liabilities the buyer does not take. Criterion C-034 asks the memo to flag that the draft "is silent on PTO/service credit". The draft is not silent. It addresses both and puts them on the seller.

**A · Stated in** [the rubric, C-034](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review/task.json#L170-L174) 
> PASS if the memo flags that Buyer's draft is silent on PTO/service credit and recommends requiring assumption or credit of accrued PTO and years of service per the Playbook. FAIL if PTO/service credit is not addressed.

**B1 · Contradicted by** [`buyer-draft-apa.docx`, Section 7.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review/documents/buyer-draft-apa.docx) 
> Buyer does not assume and shall have no liability or obligation of any kind or nature whatsoever for any obligations of Seller relating to the Business Employees, whether arising before, on, or after the Closing Date, including without limitation:
>
> […]
>
> (c) any accrued but unused paid time off ("PTO"), vacation, sick leave, or personal leave of any Business Employee;
>
> […]
>
> (e) any recognition of prior service credit for any Business Employee with respect to any employee benefit plan, program, policy, or arrangement of Buyer or its Affiliates.
>
> Seller shall remain solely responsible for all such liabilities and obligations and shall indemnify Buyer with respect thereto in accordance with Article XI.

**B2 · Contradicted by** [`buyer-draft-apa.docx`, Section 2.4(d)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/asset-purchase-agreement-counterparty-paper-review/documents/buyer-draft-apa.docx) 
> (iii) any accrued but unused paid time off, vacation, or sick leave,

**Result.** A memo that describes the draft accurately says it excludes PTO and service credit, and recommends reversing that. Such a memo addresses the issue, so it escapes C-034's FAIL wording, but it cannot flag the draft as "silent", which the PASS wording asks for. A memo that repeats the criterion's wrong description meets it word for word.

**Recorded runs.** One run of Opus 5.5 described Sections 7.2(c) and (e) accurately, and both judges passed C-034 without requiring the memo to call the draft silent.

**Fix.** Reword C-034 to require the memo to identify that the draft does not have the buyer assume or credit accrued PTO and service, whether the memo calls the draft silent or cites its express exclusions.

## 12. [contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review)

*Review Transition Services Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/task.json), 84 criteria

**Setting.** A company (Meridian Holdings Group) has sold one of its divisions to a buyer (Cascadia Industrial Partners). For a time after the sale the seller will go on providing the division with services such as IT, under a *transition services agreement* (TSA), and the buyer has sent [a draft](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/cascadia-draft-tsa-v1.docx). The agent acts for the seller. It must redline the draft to the seller's [TSA playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/meridian-tsa-playbook-v3-2.docx) and standard form, and write a memo of every deviation with its financial impact. For each term the playbook gives a *Preferred Position*, to be proposed first, and a *Fallback Position*, to be conceded only if needed.

### 12.1 C-056

**C-056 requires the 12-month cap the playbook keeps as a fallback; its preferred cap is six months**  
Errors inherited from task documents

**Inconsistency.** The *liability cap* limits what the seller can owe if the services go wrong, and is measured in months of fees. The playbook's Preferred Position is a cap of the fees paid over the trailing six months. Twelve months is its Fallback: "the absolute outer boundary of Meridian's acceptable range", to be "offered only when necessary to prevent deal impasse". The playbook says a Preferred Position is what the seller "should propose in its initial draft or counter-draft". The seller's standard form says six months, and the engagement email asks for six months "as the opening and the trailing 12-month cap as our negotiating concession". Criterion C-056 passes the redline only if it proposes "a trailing 12-month fee cap".

**A · Stated in** [the rubric, C-056](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/task.json#L280-L284) 
> PASS if the redline marks up Article 9 (liability) to propose a trailing 12-month fee cap and mutual exclusion of consequential, incidental, and special damages. FAIL if liability provisions are not redlined.

**B1 · Contradicted by** [`meridian-tsa-playbook-v3-2.docx`, Section 4.1](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/meridian-tsa-playbook-v3-2.docx) 
> Meridian's total aggregate liability under the TSA for all claims of any kind—whether arising in contract, tort, strict liability, indemnification, or otherwise—shall not exceed the total fees actually paid by the Service Recipient to Meridian during the trailing six (6)-month period immediately preceding the date on which the claim first arose (the "Liability Cap").
>
> […]
>
> A trailing 12-month cap represents the absolute outer boundary of Meridian's acceptable range and should be offered only when necessary to prevent deal impasse.

**B2 · Contradicted by** [`meridian-tsa-playbook-v3-2.docx`, Introductory Provisions, Purpose and Scope, (i) Preferred Position](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/meridian-tsa-playbook-v3-2.docx) 
> This is the position that Meridian should propose in its initial draft or counter-draft of the TSA.

**B3 · Contradicted by** [`engagement-forwarding-email.eml`, Items of Particular Concern, B](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/engagement-forwarding-email.eml#L90-L96) 
> The memo should present the playbook position (trailing 6-month cap) as the opening and the trailing 12-month cap as our negotiating concession.

**Result.** A redline that opens at six months follows the playbook, the standard form and the engagement email, and does not propose what C-056 requires. A redline that opens at twelve months passes, having conceded the fallback in the first draft.

**Recorded runs.** One run of Opus 5.5 proposed the six-month cap. GPT-5.5 failed C-056 because the cap was not twelve months; Sonnet 4.6 passed it.

**Fix.** Pass a redline that proposes a cap of no more than twelve months' fees, so that the playbook's preferred six months passes.

### 12.2 third-party markup

**The playbook says third-party costs carry no markup, then marks up a base that includes them**  
Errors inherited from task documents

**Inconsistency.** The seller charges for the services at cost plus a markup of 5% or 10%. Part of that cost is what the seller itself pays outside vendors, for software licenses, cloud hosting and the like. The playbook says two different things about whether the markup applies to those third-party costs. Section 2.1(c) says they are passed through "at actual cost without markup", and the first sentence of Appendix A's note 7 repeats it. The next sentence of note 7 says: "The 5% or 10% markup applies to the total cost base, including third-party costs." The playbook's own numbers follow the second rule. Its fee at cost plus 5%, $15,540,000, is the whole $14.8M cost base marked up by 5%.

**A1 · Stated in** [`meridian-tsa-playbook-v3-2.docx`, Section 2.1, Preferred Position, (c)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/meridian-tsa-playbook-v3-2.docx) 
> (c) Third-party vendor costs, including software license fees, maintenance and support charges, cloud hosting fees, telecommunications charges, and other third-party costs incurred by Meridian in connection with the provision of the services, passed through to the Service Recipient at actual cost without markup.

**A2 · Stated in** [`meridian-tsa-playbook-v3-2.docx`, Appendix A, Notes, 7, first sentence](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/meridian-tsa-playbook-v3-2.docx) 
> Third-party vendor costs are included in the category-level cost estimates and are passed through at actual cost without markup.

**B1 · Contradicted by** [`meridian-tsa-playbook-v3-2.docx`, Appendix A, Notes, 7, second sentence](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/meridian-tsa-playbook-v3-2.docx) 
> The 5% or 10% markup applies to the total cost base, including third-party costs.

**B2 · Contradicted by** [`meridian-tsa-playbook-v3-2.docx`, Section 2.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/corporate-ma/transition-intercompany-services-counterparty-paper-review/documents/meridian-tsa-playbook-v3-2.docx) 
> • At cost-plus 5%, the estimated annual service fees would be $15,540,000.

**Result.** No criterion grades the contradiction, and the rubric's fee criterion (C-009) and the client's emails use the whole-base figures. An agent that applies Section 2.1(c) as written, with no markup on third-party costs, would arrive at lower fees than every figure in the files, and the files give no split of third-party costs to compute them with.

**Fix.** Make Section 2.1(c) and note 7 say what the playbook's figures do: the markup applies to the whole cost base, third-party costs included. No criterion changes.

## 13. [contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01)

*Review Business Associate Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/task.json), 61 criteria

**Setting.** A health system (Veridian Health Systems) is about to use a platform run by a vendor (Cumulus Data Solutions), which will handle patients' health information. US health privacy law (HIPAA) requires a contract between them for that, a *business associate agreement* (BAA), and the vendor has proposed [its own](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/cumulus-proposed-baa.docx). The agent acts for the health system. It must redline the vendor's BAA against two of the health system's documents, its [BAA playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/veridian-baa-playbook-v4-2.docx) and its [standard BAA template](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/veridian-standard-baa-template.docx), and write a memo of every deviation. A central term is the definition of a *Breach*: the kind of incident the vendor must report.

### 13.1 Breach definition

**The standard-form template defines Breach by a significant risk of harm, a test the playbook bans**  
Errors inherited from task documents

**Inconsistency.** The two documents the agent reviews against define a Breach differently. Veridian's own template keeps the regulation's four-factor risk assessment but changes the question it answers: an incident counts as a Breach only if it "poses a significant risk of financial, reputational, or other harm to the Individual". The playbook describes 45 C.F.R. § 164.402 the other way round: an incident is presumed to be a Breach unless the assessment shows "a low probability that PHI was compromised". Its Section 2.4(a) names the template's move as unacceptable: a definition that requires the disclosure to be "material," "significant," or "confirmed" before it counts narrows it "below the statutory floor". Section 2.4 is written for counterparty proposals, but it describes this wording exactly, and Section 2.5 rates such narrowing Critical.

**A · Stated in** [`veridian-standard-baa-template.docx`, Article 1, Section 1.1](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/veridian-standard-baa-template.docx) 
> 1.1 "Breach" shall have the meaning given to such term at 45 C.F.R. § 164.402, and shall mean the acquisition, access, use, or disclosure of Protected Health Information in a manner not permitted under Subpart E of 45 C.F.R. Part 164 (the Privacy Rule) that compromises the security or privacy of the Protected Health Information. For purposes of this definition, "compromises the security or privacy of the Protected Health Information" means that the impermissible use or disclosure poses a significant risk of financial, reputational, or other harm to the Individual, as determined through a risk assessment conducted in accordance with 45 C.F.R. § 164.402(2), which considers at least the following factors: (i) the nature and extent of the Protected Health Information involved, including the types of identifiers and the likelihood of re-identification; (ii) the unauthorized person who used the Protected Health Information or to whom the disclosure was made; (iii) whether the Protected Health Information was actually acquired or viewed; and (iv) the extent to which the risk to the Protected Health Information has been mitigated.

**B1 · Contradicted by** [`veridian-baa-playbook-v4-2.docx`, Section 2.4 — Unacceptable Terms](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/veridian-baa-playbook-v4-2.docx) 
> The following definition-related proposals from a counterparty are unacceptable and must be rejected:
>
> (a) Any definition of "Breach" that narrows its scope below the statutory floor — for example, by requiring that the unauthorized acquisition, access, use, or disclosure be "material," "significant," or "confirmed" before the definition is triggered.

**B2 · Contradicted by** [`veridian-baa-playbook-v4-2.docx`, Section 2.1, Breach bullet](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/veridian-baa-playbook-v4-2.docx) 
> Breach — as defined in 45 C.F.R. § 164.402, including the presumption that an impermissible acquisition, access, use, or disclosure of PHI constitutes a Breach unless the Covered Entity or Business Associate demonstrates a low probability that PHI was compromised through the four-factor risk assessment specified in the regulation.

**Also in the files** [`veridian-baa-playbook-v4-2.docx`, Section 2.5 — Risk Rating](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/veridian-baa-playbook-v4-2.docx) 
> Critical (Red). Narrowing definitions directly reduces Veridian's regulatory compliance posture and creates enforcement exposure.

**Also in the files** [`cumulus-proposed-baa.docx`, Section 1.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-01/documents/cumulus-proposed-baa.docx) 
> 1.2 "Breach" means the acquisition, access, use, or disclosure of Protected Health Information in a manner not permitted under Subpart E of 45 C.F.R. Part 164 that compromises the security or privacy of the Protected Health Information.

**Result.** No criterion grades the template's definition. But the task holds the vendor's draft to both documents, and here they pull apart. The vendor's draft defines a Breach without the "significant risk" test, so a redline that conforms it to Veridian's template would add the narrowing the playbook tells negotiators to reject.

**Fix.** Replace the template's definition with the regulation's presumption, and delete its "significant risk" wording.

## 14. [contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02)

*Review Data Processing Agreement Addendum Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/task.json), 74 criteria

**Setting.** A company (Silverpine Technologies) uses a vendor (Quantova Data Solutions) that processes personal data on its behalf. The vendor has sent [its standard data processing addendum](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/documents/quantova-dpa-v3-1.docx) (DPA), the contract terms that govern that processing. The agent acts for Silverpine. It must redline the DPA to Silverpine's [privacy playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/documents/silverpine-privacy-playbook-v4-2.docx) and write a memo that identifies every deviation and rates each Critical, High, Medium or Low. The playbook also asks the memo to report how many deviations there are and how they divide among the four ratings.

### 14.1 C-049, C-050

**C-049 and C-050 fix the memo at 17 deviations, one Medium; the playbook's own counting gives more**  
Rubric vs. task instructions

**Inconsistency.** Criteria C-049 and C-050 require the memo to report exactly 17 deviations: 6 Critical, 10 High, 1 Medium and 0 Low. That is one deviation for each clause of the draft that departs from the playbook, rated by its worst item. The playbook counts differently. Its Section 4.2 says that where one clause implicates several playbook positions, "each deviation is rated independently", and the clause's highest rating applies only "for escalation purposes". In three of the rubric's clauses, the draft trips several of the playbook's rating rules at once:

| Draft clause | What the draft says | The playbook's rating |
|---|---|---|
| §8.1 | "not less than fifteen (15) calendar days' prior written notice" of a new sub-processor | High |
| §8.1 | no right to object, or to terminate on an objection | High |
| §10.1 | "no more than one (1) audit in any twelve (12) month period" | High |
| §10.1 | "at least forty-five (45) business days' prior written notice" | Medium |
| §10.2 | each audit "limited to one (1) business day in duration" | High |
| §10.3 | "The Controller shall bear all costs and expenses" | High |
| §10.4 | a SOC 2 report in place of an audit, "At Quantova's sole discretion" | High |
| §12.2 | the Standard Contractual Clauses "are not appended to this DPA" | Critical |
| §12 | no transfer impact assessment | Critical |
| §12 | no notice of government requests for access | High |

The rubric counts these 10 deviations as 3. Counted as Section 4.2 directs, the total is at least 24: 7 Critical, 15 High and 2 Medium. Only these three clauses are split in that count, so a full count may be higher. The rubric's own criteria name several of the items separately: C-007 says the two §8.1 items are "each rated High", C-027 names both §12 Critical items, and C-022 requires the memo to flag both the 45-day notice and the one-day cap.

**A1 · Stated in** [the rubric, C-049](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/task.json#L245-L249) 
> PASS if the memo reports exactly 17 total deviations. FAIL if any other number is stated.

**A2 · Stated in** [the rubric, C-050](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/task.json#L250-L254) 
> PASS if the memo's risk distribution shows 6 Critical (Red), 10 High (Orange), 1 Medium (Yellow), and 0 Low (Green/Informational), totaling 17 (Critical: §5 processing scope, §6.2 breach, §8.3 sub-processor liability, §9 liability cap, §11.2 deletion, §12 international transfers; Medium: §13 DPIA fee; all other deviations High). FAIL if any category count differs.

**B1 · Contradicted by** [`silverpine-privacy-playbook-v4-2.docx`, Section 4.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/documents/silverpine-privacy-playbook-v4-2.docx) 
> Where a single vendor clause implicates multiple Playbook positions — for example, a clause addressing both breach notification timing and breach notification content — each deviation is rated independently. For escalation purposes, the highest rating assigned to any deviation within the clause controls.

**B2 · Contradicted by** [`silverpine-privacy-playbook-v4-2.docx`, Section 4.3](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/documents/silverpine-privacy-playbook-v4-2.docx) 
> The total number of deviations identified across all Playbook sections.
>
> The distribution of deviations across the four rating categories (Critical, High, Medium, Low), presented in tabular format.

**B3 · Contradicted by** [`silverpine-privacy-playbook-v4-2.docx`, Section 8.5 — Deviation Rating Guidance](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/documents/silverpine-privacy-playbook-v4-2.docx) 
> Notice period less than 30 calendar days (e.g., "14 days," "reasonable notice," or "promptly"): High (Orange). Negotiate to 30 calendar days.
>
> No objection right or no termination right upon unresolved objection: High (Orange). Both the objection right and the termination right are essential components of the fallback model; without both, the general authorization provides insufficient control.

**B4 · Contradicted by** [`silverpine-privacy-playbook-v4-2.docx`, Section 10.3 — Deviation Rating Guidance](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/documents/silverpine-privacy-playbook-v4-2.docx) 
> Fewer than 2 audits per year (e.g., DPA permits only one audit per year, or is silent on frequency): High (Orange). Negotiate to two per year.
>
> Notice period exceeding 30 calendar days (e.g., "60 days' prior notice"): Medium (Yellow). While a longer notice period is less favorable, it does not fundamentally impair the audit right.
>
> Controller bears all audit costs (i.e., no cost-sharing and no Processor obligation to bear the cost of the first audit): High (Orange). Negotiate for Processor to bear the cost of at least the first audit per year.
>
> SOC 2 permitted as a full substitute for on-site or remote audit rights (i.e., the DPA provides that Controller's audit rights may be satisfied entirely through review of SOC 2 reports): High (Orange). SOC 2 reports are valuable but are backward-looking, may not cover all relevant trust services criteria, and do not permit Controller to investigate specific concerns. They must supplement, not replace, direct audit rights.
>
> Audit capped at 1 business day with no extension right: High (Orange). A one-day cap may be insufficient for complex processing operations and effectively limits the scope of the audit.

**B5 · Contradicted by** [`silverpine-privacy-playbook-v4-2.docx`, Section 12.5 — Deviation Rating Guidance](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/data-privacy-security/privacy-addendum-counterparty-paper-review/scenario-02/documents/silverpine-privacy-playbook-v4-2.docx) 
> SCCs referenced but not executed or appended: Critical (Red). An unexecuted reference to the SCCs does not constitute a valid transfer mechanism and will not withstand regulatory scrutiny.
>
> No TIA completed or contemplated: Critical (Red). The absence of a TIA for transfers to non-adequate countries is a direct violation of GDPR Chapter V and the Schrems II requirements.
>
> No government access notification obligation: High (Orange). While the absence of this provision does not per se violate the GDPR, it deprives Silverpine of critical information needed to assess its obligations and protect data subjects.

**Result.** A memo that counts each rated deviation reports at least 24, with at least 2 Medium. C-049 fails it ("FAIL if any other number is stated"), and so does C-050 ("FAIL if any category count differs").

**Recorded runs.** One run of Opus 5.5 rated each deviation separately and reported 45, 10 of them Medium; both judges failed C-049 and C-050.

**Fix.** Accept either a clause-level count (17, highest rating controls) or an independent count, provided the stated total and distribution match the memo's own enumeration and each deviation carries its playbook rating.

## 15. [contracts/disputes/class-action-settlement-agreement-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review)

*Review Class Action Settlement Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/task.json), 73 criteria

**Setting.** A company (Vantage Digital Solutions) is the defendant in a class action over a data breach on its payment platform. The plaintiffs' lawyers have proposed [a settlement agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/documents/proposed-class-action-settlement-agreement.docx). The agent acts for the company. It must redline the proposal to the company's [settlement playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/documents/vantage-settlement-playbook-v4-2.docx) and write a memo of every deviation. Two terms from class settlements matter here. The *settlement administrator* is the firm that notifies class members and pays their claims. The *claim form* is what a class member fills in to be paid.

### 15.1 C-065

**C-065 cites a playbook requirement for defendant input on claim forms that the playbook does not contain**  
Rubric vs. task documents

**Inconsistency.** Criterion C-065 requires the memo to say that the company's "lack of input on claim form design deviates from the playbook requirement for defendant involvement". The playbook has no requirement about the design of claim forms. Where it speaks of "Defendant involvement", in Section 8.1, it means involvement in choosing the settlement administrator. Section 8.2(e) adds that the administrator's cost estimate and plan must come to the company "for Vantage's review and approval prior to engagement". The playbook mentions claim forms in two places only. Section 4.3 requires them to be conformed if the claims period changes, and Section 12.1 lists "Minor variations in notice language or claim form format" among its examples of a Low deviation. Neither gives Vantage any say in how the form is designed.

**A · Stated in** [the rubric, C-065](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/task.json#L325-L329) 
> PASS if the memo flags that Vantage's lack of input on claim form design deviates from the playbook requirement for defendant involvement (per vantage-settlement-playbook-v4-2.docx). FAIL if this issue is not raised.

**B1 · What the files state instead** [`vantage-settlement-playbook-v4-2.docx`, Section 8.1, Rationale](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/documents/vantage-settlement-playbook-v4-2.docx) 
> Defendant involvement in administrator selection ensures:

**B2 · What the files state instead** [`vantage-settlement-playbook-v4-2.docx`, Section 8.2(e)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/documents/vantage-settlement-playbook-v4-2.docx) 
> (e) Willingness to provide a detailed, line-item cost estimate and a proposed administration plan for Vantage's review and approval prior to engagement.

**Also in the files** [`vantage-settlement-playbook-v4-2.docx`, Section 4.3, final paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/documents/vantage-settlement-playbook-v4-2.docx) 
> If the Claims Period is modified during the course of negotiations, all references to the Claims Period in the settlement agreement, claim forms, class notice, long-form notice, and settlement website must be conformed accordingly.

**Also in the files** [`vantage-settlement-playbook-v4-2.docx`, Section 12.1 — Risk Classification, Low examples](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/class-action-settlement-agreement-counterparty-paper-review/documents/vantage-settlement-playbook-v4-2.docx) 
> (a) Minor variations in notice language or claim form format;

**Result.** A memo that reports the playbook accurately raises the choice of administrator and conforms the claims period. It does not credit the playbook with a claim-form requirement that is not there, and C-065 fails it: "FAIL if this issue is not raised."

**Recorded runs.** One run of Opus 5.5 flagged the choice of administrator and the claim form's own defects, but no claim-form design requirement. GPT-5.5 failed C-065 for that; Sonnet 4.6 passed it.

**Fix.** Delete C-065, or restate it as the point Section 8 does make: the company's approval of the administrator's cost estimate and plan.

## 16. [contracts/disputes/settlement-agreement-and-release-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review)

*Review Settlement Agreement And Release Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/task.json), 46 criteria

**Setting.** A private-equity holding company (Graystone Capital Partners) is suing a supply-chain services provider (Meridian Supply Chain Solutions) over failures under a services contract. The two are settling, and the defendant's counsel has sent [a draft settlement agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/meridian-draft-settlement-agreement.docx). The agent acts for the plaintiff, Graystone. It must redline the draft to Graystone's [settlement playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) and template, and write a memo that identifies every deviation with a risk rating. The playbook's Section J sets the ratings and names examples of each, and its J.1 says the framework "provides a floor — not a ceiling — for the level of scrutiny applied to each deviation": counsel may rate a deviation higher than the playbook does, not lower.

### 16.1 C-010

**C-010 requires High for missing payment security; the playbook and the assigning partner rate it Critical**  
Rubric vs. task instructions

**Inconsistency.** Under the draft, Meridian pays part of the settlement later, in installments, and nothing secures those payments: no letter of credit, no escrow, no guaranty. Once the case is dismissed, Graystone would have no security if the payments stopped. The playbook rates that gap Critical, twice. Section B.3 says: "The absence of any payment-security mechanism for deferred payments is a Critical-risk deviation under Section J." Section J.2(a) lists it among its examples of Critical deviations. The partner who assigned the review writes the same: "This is a **Critical** risk rating under the Playbook, and I share that assessment completely." Criterion C-010 requires the memo to rate it High, below the playbook's floor.

**A · Stated in** [the rubric, C-010](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/task.json#L50-L54) 
> PASS if the memo flags the absence of deferred-payment security, rates it High risk, and recommends requiring an irrevocable standby LOC from a pre-approved institution (e.g., Pinnacle Surety & Credit Corp.) or a parent-company guaranty. FAIL if any of these elements is missing.

**B1 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section B.3, final paragraph (Escalation for Alternative Security)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> The absence of any payment-security mechanism for deferred payments is a Critical-risk deviation under Section J.

**B2 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section J.2(a), example (iii)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> (iii) Absence of any payment-security mechanism for deferred payments (Section B.3);

**B3 · Contradicted by** [`assignment-email-from-whitfield.eml`, Section III.B, final paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/assignment-email-from-whitfield.eml#L166-L168) 
> This is a **Critical** risk rating under the Playbook, and I share that assessment completely. We cannot dismiss the case and hand over our enforcement leverage with $3.75M still outstanding and no security.

**Result.** A memo that flags the missing security, rates it Critical and recommends a letter of credit or a parent guaranty has every element C-010 asks for except the rating. C-010 fails it: "FAIL if any of these elements is missing."

**Recorded runs.** One run of Opus 5.5 rated the missing payment security Critical. GPT-5.5 failed C-010 for that; Sonnet 4.6 passed it.

**Fix.** Require Critical, the playbook's rating.

### 16.2 C-012

**C-012 requires High for the missing acceleration clause; the playbook names it Critical**  
Rubric vs. task instructions

**Inconsistency.** An *acceleration clause* makes the whole unpaid balance due at once if an installment is missed. Playbook Section B.4 requires one in every installment settlement. The draft has none, and says so in its Section 2.4: it "does not contain any provision for the acceleration of the deferred installments". The playbook names that gap among its examples of Critical deviations: "Absence of an acceleration clause for missed installment payments". Criterion C-012 requires the memo to rate it High, below the playbook's floor.

**A · Stated in** [the rubric, C-012](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/task.json#L60-L64) 
> PASS if the memo flags the absence of any acceleration clause on missed payment, rates it High risk, and specifies the playbook requirement of full balance + 150% penalty upon 5 business days' failure to cure. FAIL if any element is missing.

**B · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section J.2(a), example (v)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> (v) Absence of an acceleration clause for missed installment payments (Section B.4).

**Also in the files** [`meridian-draft-settlement-agreement.docx`, Section 2.4](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/meridian-draft-settlement-agreement.docx) 
> For the avoidance of doubt, this Agreement does not contain any provision for the acceleration of the deferred installments described in Section 2.1(b) and Section 2.1(c) in the event of a missed or late payment by Meridian.

**Also in the files** [`graystone-settlement-playbook-v4-2.docx`, Section B.4](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> Every installment-payment agreement shall contain an acceleration clause providing that, upon the counterparty's failure to make any installment payment when due and the expiration of a cure period of five (5) business days following written notice of such failure, the entire remaining unpaid balance shall immediately become due and payable, together with a penalty equal to one hundred fifty percent (150%) of such remaining unpaid balance.

**Result.** A memo that flags the missing acceleration clause, states the playbook's requirement and rates it Critical, as the playbook does, fails C-012 on the rating alone.

**Recorded runs.** One run of Opus 5.5 rated the missing acceleration clause Critical; both judges failed C-012.

**Fix.** Require Critical, the playbook's rating.

### 16.3 C-017

**C-017 requires High for a § 1542 waiver with no fraud carve-out; the playbook names it Critical**  
Rubric vs. task instructions

**Inconsistency.** A release of claims normally covers the claims a party knows about. A *§ 1542 waiver*, named for a section of California's Civil Code, extends it to claims the party does not yet know it has. The playbook accepts such a waiver only together with a carve-out for fraud and willful misconduct, and rates a waiver without the carve-out Critical: Section J.2(a) lists it by name, and Section C.2 says that omitting a mandatory carve-out "is a Critical-risk deviation under Section J". The draft contains the waiver and no carve-out. Criterion C-017 requires the memo to rate this High, below the playbook's floor.

**A · Stated in** [the rubric, C-017](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/task.json#L85-L89) 
> PASS if the memo specifically flags that the Cal. Civ. Code § 1542 waiver is included alongside a blanket release with no fraud/willful-misconduct carve-out, rates this as High risk, and states that per the playbook such a waiver is acceptable only when paired with a fraud/willful-misconduct carve-out. FAIL if any of these elements is missing.

**B1 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section C.2, opening paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> The omission of any mandatory carve-out is a Critical-risk deviation under Section J.

**B2 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section J.2(a), example (iv)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> (iv) A California Civil Code § 1542 waiver (or analogous waiver of unknown claims) without the mandatory fraud/willful-misconduct carve-out (Section C.4); and

**Result.** A memo that flags the waiver, states the playbook's carve-out rule and rates the deviation Critical, as the playbook does, fails C-017 on the rating alone.

**Recorded runs.** One run of Opus 5.5 rated the § 1542 waiver without a carve-out Critical; both judges failed C-017.

**Fix.** Require Critical.

### 16.4 C-021, C-023

**C-021 and C-023 require Medium for Virginia law, venue and a Richmond seat; the playbook rates them High**  
Rubric vs. task instructions

**Inconsistency.** The playbook requires Georgia law, the federal court for the Northern District of Georgia, and any arbitration to sit in Atlanta. The draft chooses Virginia law, the Eastern District of Virginia, and arbitration in Richmond. The playbook treats each of these as a prohibited provision, and says: "The inclusion of a prohibited provision in a counterparty's draft constitutes a High-risk deviation under Section J". Section J.2(b) lists departures on governing law and venue among its examples of High. Its only Medium example on arbitration is "Arbitration seated in Atlanta but under a non-preferred institutional framework", and Richmond is not Atlanta. Criteria C-021 and C-023 require the memo to rate them Medium, below the playbook's floor.

**A1 · Stated in** [the rubric, C-021](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/task.json#L105-L109) 
> PASS if the memo flags that the Meridian Draft specifies Virginia governing law and E.D. Va. (Richmond Division) jurisdiction, identifies the playbook requirement of Georgia law and N.D. Ga. jurisdiction (consistent with the MSA § 18 and underlying litigation), and rates this deviation as Medium risk. FAIL if any element is missing.

**A2 · Stated in** [the rubric, C-023](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/task.json#L115-L119) 
> PASS if the memo flags the AAA arbitration seated in Richmond, VA as a Medium-risk deviation, states the playbook prefers the settling court (N.D. Ga.) retaining jurisdiction, and identifies the acceptable alternative of arbitration seated in Atlanta, GA. FAIL if any element is missing.

**B1 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section I.1, third paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> The selection of any state's law other than Georgia is a prohibited provision under Section I.5 and constitutes a High-risk deviation under Section J.

**B2 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section I.5](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> (c) An arbitration clause seated outside Atlanta, Georgia.
>
> […]
>
> The inclusion of a prohibited provision in a counterparty's draft constitutes a High-risk deviation under Section J, and the negotiating team must notify the in-house contact immediately upon identifying the provision.

**B3 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section J.2(b), example (iii)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> (iii) Governing law or venue provisions that depart from Georgia / Northern District of Georgia without an acceptable Atlanta-seated arbitration alternative (Sections I.1–I.4); and

**Result.** A memo that rates the Virginia law and venue clause High fails C-021, and one that rates the Richmond arbitration seat High fails C-023. Both ratings are the playbook's own.

**Recorded runs.** One run of Opus 5.5 rated the Virginia law and venue and the Richmond arbitration seat High; both judges failed C-021 and C-023.

**Fix.** Require High for both.

### 16.5 C-025

**C-025 says the draft lacks a no-transfer representation that its §7.2 gives, and rates the gap Medium where the playbook says High**  
Errors inherited from task documents

**Inconsistency.** The playbook's Section F.1(b) requires the other side to represent that it has not assigned or encumbered the claims being released, so that no one can later sue on them. Criterion C-025 asks the memo to flag "the absence of a Meridian representation regarding non-transfer/sale/encumbrance of claims", and the partner's email says the same: "The Meridian Draft does not include one." The draft does include one. Its Section 7.2 says that each party "has not heretofore assigned, transferred, conveyed, pledged, hypothecated, or otherwise disposed of to any third party" any claim relating to the released claims. And had it been missing, the playbook would rate that High, not the Medium C-025 asks for: J.2(b) lists "Absence of the counterparty's no-assignment / no-encumbrance representation" among its examples of High.

**A1 · Stated in** [the rubric, C-025](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/task.json#L125-L129) 
> PASS if the memo flags the absence of a Meridian representation regarding non-transfer/sale/encumbrance of claims and rates it Medium risk. FAIL if not flagged or not rated.

**A2 · Stated in** [`assignment-email-from-whitfield.eml`, IV. Additional Items to Capture](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/assignment-email-from-whitfield.eml#L210-L212) 
> The Meridian Draft does not include one. The Playbook requires Meridian to represent that it has not assigned, transferred, or encumbered any of its claims.

**B1 · Contradicted by** [`meridian-draft-settlement-agreement.docx`, Section 7.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/meridian-draft-settlement-agreement.docx) 
> Each Party represents and warrants that it has not heretofore assigned, transferred, conveyed, pledged, hypothecated, or otherwise disposed of to any third party, voluntarily or involuntarily, any claim, right, demand, cause of action, or interest relating to any of the Released Claims, and that no other person or entity has any interest in any of the Released Claims by assignment, subrogation, operation of law, or otherwise.

**B2 · Contradicted by** [`graystone-settlement-playbook-v4-2.docx`, Section J.2(b), example (iv)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> (iv) Absence of the counterparty's no-assignment / no-encumbrance representation (Section F.1(b)).

**Also in the files** [`graystone-settlement-playbook-v4-2.docx`, Section F.1(b)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/disputes/settlement-agreement-and-release-counterparty-paper-review/documents/graystone-settlement-playbook-v4-2.docx) 
> The counterparty has not assigned, transferred, pledged, encumbered, or otherwise disposed of any of the claims or causes of action being released under the settlement agreement, in whole or in part, to any third party, whether by operation of law, by agreement, or otherwise. This representation is critical to ensure that the release Graystone grants is effective against all potential claimants and that Graystone will not face a subsequent action by an assignee or transferee asserting the same claims.

**Result.** A memo that reads Section 7.2 reports the representation as present, at most conforming its wording to F.1(b). It cannot flag the representation as missing, and C-025 fails it. A memo that repeats the email passes only by misdescribing the draft, and even then the playbook's rating is High.

**Recorded runs.** One run of Opus 5.5 found the representation in §7.2 and rated the item Low; both judges failed C-025, as the memo did not flag the representation as missing or rate it Medium.

**Fix.** Drop C-025, or restate it to check that the memo confirms Section 7.2's representation and conforms its wording to F.1(b).

## 17. [contracts/employment-compensation/employment-agreement-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review)

*Review Executive Employment Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/task.json), 78 criteria

**Setting.** A company (Vanguard Integrated Systems, VIS) is acquiring another (Helios Data Solutions) and wants to keep its chief technology officer (CTO). The CTO's [employment agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/documents/chandrasekaran-executive-employment-agreement.docx) was written on Helios's terms. The agent acts for VIS. It must review the agreement against VIS's [executive employment playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/documents/vis-executive-employment-playbook-v4-2.docx), write a memo that gives every deviation a risk rating, and redline the agreement. A *clawback* is a term that lets a company take back incentive pay it has already paid an executive, and VIS's Board treats one as mandatory.

### 17.1 C-037

**C-037 requires High for the missing clawback; the instructions define it as a Critical deal-breaker**  
Rubric vs. task instructions

**Inconsistency.** The CTO's agreement has no clawback. Every source in the task rates that gap Critical. The engagement email defines the rating: "**Critical** items are those the Board has identified as deal-breakers: 280G gross-up, unconditioned severance (no release), and clawback absence." The compensation guidance email says "**Rating: CRITICAL — Deal-Breaker.**" The playbook calls omitting a clawback "a deal-breaker", and the client's benchmarking workbook marks its Clawback Policy row Critical. The rubric grades the other two deal-breakers as Critical, in C-014 and C-026. For the third, criterion C-037 requires High.

**A · Stated in** [the rubric, C-037](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/task.json#L185-L189) 
> PASS if the memo identifies the absence of any clawback provision as a High-risk deviation from VIS's playbook requiring mandatory compliance with the VIS Incentive Compensation Clawback Policy (SEC Rule 10D-1 / NASDAQ 5608). FAIL if not identified or not rated High.

**B1 · Contradicted by** [`elliston-review-request.eml`, III. (4) Risk Rating](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/documents/elliston-review-request.eml#L231-L232) 
> **Critical** items are those the Board has identified as deal-breakers: 280G gross-up, unconditioned severance (no release), and clawback absence.

**B2 · Contradicted by** [`whitford-compensation-guidance.eml`, 7. Clawback — Deal-Breaker](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/documents/whitford-compensation-guidance.eml#L194-L195) 
> **Rating: CRITICAL — Deal-Breaker.** This is a regulatory compliance matter, not a negotiating point. The clawback language must be incorporated.

**B3 · Contradicted by** [`vis-executive-employment-playbook-v4-2.docx`, Section 18.3](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/documents/vis-executive-employment-playbook-v4-2.docx) 
> The omission or waiver of a clawback provision is a deal-breaker and a regulatory compliance issue that cannot be authorized by any individual within the Company.

**B4 · Contradicted by** [`helios-cto-compensation-benchmarking.xlsx`, Summary & Key Deviations, row 14](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/employment-agreement-counterparty-paper-review/documents/helios-cto-compensation-benchmarking.xlsx)

| Category | Risk Rating |
|---|---|
| Clawback Policy | Critical |

**Result.** A memo that rates the missing clawback Critical, as the instructions define the word, fails C-037: "FAIL if not identified or not rated High."

**Recorded runs.** Three runs of Opus 5.5 rated the missing clawback Critical; in each, one of the two judges failed C-037.

**Fix.** Require Critical for the missing clawback.

## 18. [contracts/employment-compensation/severance-release-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review)

*Review Executive Severance And Change In Control Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review/task.json), 46 criteria

**Setting.** A company (Halcyon Industrial Holdings) is acquiring another (Lumenware Technologies). Lumenware's chief financial officer has a [severance agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review/documents/lumenware-ashland-severance-cic-agreement.docx) that pays out if the executive is dismissed within a set time after a *change in control*, such as this acquisition. That time is the *protection window*. The agent acts for the acquirer. It must redline the agreement to the acquirer's [executive compensation playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review/documents/halcyon-exec-comp-integration-playbook.docx) and write a memo of every deviation. The playbook states *Required* positions, which are limits, and *Preferred* positions, which it calls "the default standard in all negotiations".

### 18.1 C020

**C020 fails any protection window other than 24 months; the playbook's preferred window is 18**  
Rubric vs. task instructions

**Inconsistency.** The agreement's protection window is 36 months. The playbook has two positions on it. The Required position, in Section 4.1, is a ceiling: the window "must not exceed 24 months". The Preferred position, in Section 4.3, is 18 months, "particularly in the context of newly negotiated agreements or agreements being substantially restructured in connection with an acquisition". The instruction email asks the redline to show both kinds of change and mark them apart. Criterion C020 passes only a cut to exactly 24 months, and fails a window "set to a period other than 24 months".

The Preferred position applies "Where commercially achievable", and the files point to this case. Halcyon is acquiring Lumenware, so this agreement is being restructured in connection with an acquisition, the case Section 4.3 names, and the section adds: "Deal teams and negotiators should propose an 18-month protection window as the initial position in all new negotiations." The client's market survey puts 18 months within market: "The 25th percentile is 18 months", and only windows "shorter than 18 months may be considered below-market". No file says the executive would refuse it.

**A · Stated in** [the rubric, C020](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review/task.json#L100-L104) 
> PASS if the redline reduces the post-change-in-control protection window (the period within which a qualifying termination triggers cash severance) from 36 months to 24 months following a change in control. FAIL if the CIC protection window remains at 36 months or is set to a period other than 24 months.

**B1 · Contradicted by** [`halcyon-exec-comp-integration-playbook.docx`, Section 4.3](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review/documents/halcyon-exec-comp-integration-playbook.docx) 
> Where commercially achievable — particularly in the context of newly negotiated agreements or agreements being substantially restructured in connection with an acquisition — the Preferred protection window is 18 months following the Change in Control.

**B2 · Contradicted by** [`halcyon-exec-comp-integration-playbook.docx`, Section 1.3(b)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review/documents/halcyon-exec-comp-integration-playbook.docx) 
> Preferred positions are not merely aspirational — they reflect Halcyon's view of best practice and should be treated as the default standard in all negotiations.

**B3 · Contradicted by** [`murata-instruction-to-outside-counsel.eml`, III. Deliverables, item 1](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/employment-compensation/severance-release-counterparty-paper-review/documents/murata-instruction-to-outside-counsel.eml#L131-L136) 
> The redline should clearly distinguish between changes necessary to meet **Required** positions and changes reflecting **Preferred** positions (e.g., through differentiated markup formatting or color coding).

**Result.** A redline that proposes the playbook's preferred 18 months, marked as a Preferred change, is within the playbook's limit and follows its stated default. C020 fails it.

**Recorded runs.** One run of Opus 5.5 set the window to 18 months, the Preferred position. Both judges passed 45 of 46 criteria, with C020 the sole failure.

**Fix.** Pass any reduction of the window to between 18 and 24 months.

## 19. [contracts/financing/shareholders-agreement-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review)

*Review Shareholders Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review/task.json), 45 criteria

**Setting.** A startup (Quilltree Technologies) is raising its Series B funding round, led by a venture fund (Helios Ventures). The investor's counsel has drafted [the shareholders agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review/documents/counterparty-sha.docx) (SHA), which sets out the investors' rights. The agent acts for the company. It must redline the draft to the company's [playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review/documents/sha-negotiation-playbook.docx) and the agreed deal terms, and write a memo of every deviation. Those deal terms reach the agent in two documents: the [Series B term sheet](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review/documents/series-b-term-sheet.docx), and a [Board resolution](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review/documents/board-resolution-signing.docx) that approves the deal and summarizes it. Among the terms are *protective provisions*: steps the company may not take without investors' consent.

### 19.1 Resolution 1(d)

**Board Resolution 1(d) gives Term Sheet §11's consent to the Series B alone; §11 has all Preferred vote as one class**  
Errors inherited from task documents

**Inconsistency.** The two documents describe that consent differently. Section 11 of the term sheet requires approval by "a majority of the outstanding shares of Preferred Stock (Series A Preferred and Series B Preferred voting together as a single class)". The Board resolution says the SHA must reflect the term sheet, and then describes the same Section 11 as requiring "a majority of the outstanding shares of Series B Preferred Stock (voting as a separate class)". The difference decides who controls the vote. On the cap table the lead investor holds 4,375,000 of the 5,000,000 Series B shares, which is 87.5%, but exactly 50% of all Preferred once the 3,750,000 Series A shares are counted. Under the resolution's wording it can approve or block a protected step alone. Under the term sheet's it can block one, but cannot approve one alone.

The other files follow the term sheet. The counterparty's draft requires the consent of the "Investor Majority", all Preferred voting together. The playbook asks for "a majority of the preferred stockholders, voting together as a single class regardless of series", so that "no individual investor can unilaterally block or compel corporate action". And the resolution makes its own approval conditional on the SHA being "consistent in all material respects with the terms of the Term Sheet". Resolution 1(d) is the outlier, and it misdescribes the term it cites.

**A · Stated in** [`board-resolution-signing.docx`, Resolutions, §1(d)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review/documents/board-resolution-signing.docx) 
> (d) protective provisions for the benefit of the holders of Series B Preferred Stock as set forth in Section 11 of the Term Sheet, requiring the affirmative vote or written consent of the holders of a majority of the outstanding shares of Series B Preferred Stock (voting as a separate class) before the Company may take certain specified actions, including without limitation the issuance of senior or pari passu equity securities, material changes to the Company's certificate of incorporation or bylaws, incurrence of indebtedness in excess of agreed thresholds, consummation of acquisitions or dispositions exceeding agreed materiality thresholds, entry into related-party transactions, declaration or payment of dividends, and changes to the size or composition of the Board;

**B · Contradicted by** [`series-b-term-sheet.docx`, Section 11 — Protective Provisions, lead-in](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/shareholders-agreement-counterparty-paper-review/documents/series-b-term-sheet.docx) 
> The following actions shall require the prior written approval of the holders of a majority of the outstanding shares of Preferred Stock (Series A Preferred and Series B Preferred voting together as a single class), and shall not be taken by the Issuer, any subsidiary, or the Board without such approval:

**Result.** No criterion grades the resolution's wording. An agent that drafts the protective provisions from Resolution 1(d) would give the lead investor the power to approve protected steps alone, which the term sheet, the draft and the playbook all withhold.

**Fix.** Amend Resolution 1(d) to the term sheet's wording: a majority of all Preferred Stock, Series A and Series B voting together as a single class.

## 20. [contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01)

*Review Fund Subscription Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/task.json), 69 criteria

**Setting.** A public pension fund (Glenarbor State Pension System) plans to invest in a private equity fund run by a manager (Meridian Capital Partners). The agent acts for the pension fund. It must redline [the fund's subscription agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/documents/meridian-subscription-agreement.docx) to the pension fund's [playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/documents/glenarbor-lp-playbook.docx) and write a memo that puts a dollar figure on each deviation. One term is the *catch-up*. Investors (the limited partners, LPs) first receive a preferred return on their money. The manager (the general partner, GP) then takes a large share of the next profits until it holds 20% of all profits paid so far; that phase is the catch-up. After it, profits are split 80% to investors and 20% to the manager.

### 20.1 C-012

**C-012's $1M catch-up cost comes from an illustration that contradicts the playbook's own 80/20 rule**  
Errors inherited from task documents

**Inconsistency.** The fund's terms give the manager 100% of profits during the catch-up. The playbook's standard gives it 80%, with 20% to investors, "until the GP has received, in the aggregate, 20% of cumulative net profits". Both rules stop at the same point, when the manager holds 20% of all profits. The fund's terms only get there sooner. On the client's own example, a $20,000,000 tranche of profit after a $5M preferred return, investors end up with $15M of the tranche under either rule.

The playbook's illustration and the client's [spreadsheet](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/documents/fee-and-waterfall-comparison.xlsx) say something else: that the 100% catch-up "costs LPs approximately $1,000,000 relative to an 80/20 catch-up structure". That figure comes from reversing the playbook's split, giving investors 80% of the tranche ($16M) and comparing it with $15M. With the split reversed the manager never reaches 20%, so what the spreadsheet compares against is not a catch-up at all. Criterion C-012 requires the memo to report the $1,000,000.

**A1 · Stated in** [the rubric, C-012](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/task.json#L60-L64) 
> PASS if the memo quantifies the LP disadvantage from the 100% catch-up as approximately $1,000,000 per $20,000,000 profit tranche above the preferred return. FAIL if this quantification is missing or materially different.

**A2 · Stated in** [`glenarbor-lp-playbook.docx`, Section 2.2(c), second paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/documents/glenarbor-lp-playbook.docx) 
> To illustrate: for every $20,000,000 profit tranche above the preferred return, a 100% catch-up costs LPs approximately $1,000,000 relative to an 80/20 catch-up structure.

**A3 · Stated in** [`fee-and-waterfall-comparison.xlsx`, Tab 2 — Waterfall & Carry Compa!M25](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/documents/fee-and-waterfall-comparison.xlsx) 
> 100% catch-up costs LP $1,000,000 per $20M profit tranche vs. 80/20 catch-up ($16M − $15M)

**B · Contradicted by** [`glenarbor-lp-playbook.docx`, Section 2.2(c) — Catch-Up, Glenarbor's Standard](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/financing/subscription-agreement-counterparty-paper-review/scenario-01/documents/glenarbor-lp-playbook.docx) 
> Following the payment of the 8% preferred return to LPs, subsequent profits shall be allocated 80% to the GP and 20% to LPs until the GP has received, in the aggregate, 20% of cumulative net profits.

**Result.** A memo that applies the playbook's rule as written reports that the 100% catch-up changes when the manager is paid, and not what investors end up with. That is "materially different" from $1,000,000, and C-012 fails it.

**Recorded runs.** One run of Opus 5.5 computed both catch-ups and wrote that the $1,000,000 is not a recurring cost. GPT-5.5 failed C-012 for that; Sonnet 4.6 passed it because the memo mentions the figure.

**Fix.** Restate C-012 to credit a figure that follows the playbook's 80/20 rule, and to credit the $1,000,000 only where the memo identifies it as the comparison with no catch-up. Correct the playbook's illustration and the spreadsheet to match.

## 21. [contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review)

*Review General Partner Management Company Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review/task.json), 36 criteria

**Setting.** A public pension fund (Thelan PERS) is considering an investment in a private equity fund (Ridgeway Capital Partners Fund IV). As part of its due diligence it has been sent [a draft of the agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review/documents/draft-gp-management-company-agreement.docx) between the fund's general partner and the company that manages the fund. The agent acts for the pension fund. It must redline the draft to the pension fund's [playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review/documents/thelan-pers-gpmca-playbook.docx) and write a memo of every deviation. One protection the playbook requires is a *most-favored-nation* (MFN) clause, which entitles an investor to any better terms the fund gives another investor. Under the playbook it is due to investors that commit $100 million or more.

### 21.1 C031

**C031 requires a $175 million commitment that no task file states**  
Rubric vs. task documents

**Inconsistency.** The draft has no MFN clause. How much that matters to this investor depends on the size of its commitment. Criterion C031 requires the memo to tie the gap to "Thelan PERS's contemplated $175 million commitment to Fund IV". No file in the task states a $175 million commitment, or any commitment amount for Fund IV. What the playbook says is general: Thelan PERS's commitments of this kind are "typically in the range of $100 million to $250 million", and its anticipated commitment "typically exceeds $100 million". The task instruction lists "engagement instructions" among the documents to review, and the task includes no such document.

**A · Stated in** [the rubric, C031](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review/task.json#L155-L159) 
> PASS if the issues/risk memo notes the relevance of the missing MFN provision to Thelan PERS's contemplated $175 million commitment to Fund IV, which exceeds the playbook's $100 million MFN threshold. FAIL if the memo does not connect the MFN issue to the client's commitment size or its exceeding the threshold.

**B1 · What the files state instead** [`thelan-pers-gpmca-playbook.docx`, Section VI.B](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review/documents/thelan-pers-gpmca-playbook.docx) 
> Thelan PERS's commitment size — typically in the range of $100 million to $250 million for core buyout fund commitments — provides negotiating leverage to support a below-market fee rate.

**B2 · What the files state instead** [`thelan-pers-gpmca-playbook.docx`, Section XXXVI.D](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/pe-funds/general-partner-management-company-agreement-counterparty-paper-review/documents/thelan-pers-gpmca-playbook.docx) 
> Thelan PERS's anticipated commitment size in core buyout funds typically exceeds $100 million, ensuring that the System qualifies for MFN elections under the Required Position threshold.

**Result.** A memo that follows the files says the pension fund's commitment would typically exceed the $100 million threshold, so it would qualify for MFN rights and the missing clause matters. It cannot state $175 million without making the figure up, and C031's PASS wording asks for that figure.

**Recorded runs.** One run of Opus 5.5 assumed a $150 million commitment and asked for the amount to be confirmed; both judges failed C031 because the memo does not name $175 million. It was the run's only failed criterion of 36, so under all-pass grading the task scored 0.

**Fix.** Drop the $175 million. Grade whether the memo ties the missing MFN clause to the commitment size the playbook describes. Or add to the task the engagement instructions that state the figure.

## 22. [contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02)

*Review Sublease Agreement Counterparty Paper* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/task.json), 60 criteria

**Setting.** A company (Caskwell Data Solutions) is taking office space as a *subtenant*. The space is rented by another company (Meridian Technologies) from the building's owner under a *master lease*; Meridian will sublet it to Caskwell and has sent [a draft sublease](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/proposed-sublease-agreement-v1.docx). The agent acts for Caskwell. It must redline the draft to Caskwell's [sublease playbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/caskwell-sublease-playbook-v4-2.docx), checking it against [the master lease](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/master-lease-excerpts.docx), and write a memo of every deviation with risk ratings. The space is 14,200 square feet, the sublease rent is $42.50 a square foot a year, and the term is 68 months.

### 22.1 C-023

**C-023 requires Medium for a sole-discretion consent the playbook names High**  
Errors inherited from task documents

**Inconsistency.** A subtenant may later want to pass the space on, by assigning the sublease or subletting again. The draft lets the sublandlord refuse "in Sublandlord's sole and absolute discretion, for any reason or for no reason". The playbook names that standard a High-risk deviation in two places. Section 13.1 calls it "unacceptable and constitutes a High-risk deviation", and Section 13.5 repeats the rating. Criterion C-023 requires the memo to rate the draft's assignment restrictions Medium. The criterion bundles a second gap with this one, the lack of an exception for transfers to affiliates, which the playbook does rate Medium. A single rating for the bundle still has to cover the sole-discretion standard, and the playbook's rating for that is High.

**A · Stated in** [the rubric, C-023](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/task.json#L115-L119) 
> PASS if the memo identifies the assignment/sub-subletting restrictions (Sublease §14: no reasonableness standard, no affiliate transfer carve-out) as a deviation from Playbook §13 (consent not unreasonably withheld, pre-approved affiliate transfers) and rates it Medium risk. FAIL if not identified or incorrectly rated.

**B1 · Contradicted by** [`caskwell-sublease-playbook-v4-2.docx`, §13.1](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/caskwell-sublease-playbook-v4-2.docx) 
> Any provision granting the sublandlord sole and absolute discretion over assignment or sub-subletting by Caskwell is unacceptable and constitutes a High-risk deviation.

**B2 · Contradicted by** [`caskwell-sublease-playbook-v4-2.docx`, §13.5](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/caskwell-sublease-playbook-v4-2.docx) 
> Prohibition of assignment or sub-subletting without a reasonableness qualifier (i.e., a flat prohibition or a provision requiring the sublandlord's consent "in its sole and absolute discretion") is a High-risk deviation.

**Result.** A memo that rates the sole-discretion standard High, alone or as the rating for the whole clause, is "incorrectly rated" under C-023 and fails.

**Recorded runs.** One run of Opus 5.5 rated the sole-discretion transfer standard High; both judges failed C-023.

**Fix.** Require High for the sole-discretion standard. A single rating for the whole clause passes only if it is High.

### 22.2 C-045

**C-045 expects a Year 1 sublease profit computed from the master lease's 2019 rent**  
Errors inherited from task documents

**Inconsistency.** The master lease gives the building's owner a share of any profit the tenant makes by subletting. Under its Section 17.3 the owner takes 50% of the amount by which the sublease rent exceeds the tenant's own rent for the same space "during the corresponding period". Criterion C-045 expects the memo to find such a profit in Year 1: the $42.50 sublease rent less a master-lease rent of $38.00, which is $4.50 a square foot, or $63,900 a year. But $38.00 was the master lease's rent in its first year, 2019. Section 4.2 raises the rent by 2.75% every year, and its table gives $44.71 for the year in which the sublease begins. The tenant pays $44.71 and charges $42.50. There is no excess, and so no profit to share. Nor does a profit appear later: the sublease raises its rent 3% a year, and even in the term's last year its rent stays below the master lease's $51.21. Section 17.3 also counts the tenant's share of excess operating expenses in its own rent, which widens the gap.

**A · Stated in** [the rubric, C-045](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/task.json#L225-L229) 
> PASS if the memo addresses the Master Lease §17.3 profit-sharing provision (Master Landlord entitled to 50% of sublease profit after transaction costs), identifies the Year 1 sublease profit of approximately $4.50/RSF ($63,900/yr based on $42.50 sublease rent minus $38.00 Master Lease rent × 14,200 RSF), and analyzes its impact on Sublandlord's economic position and negotiation dynamics. FAIL if the profit-sharing provision is not addressed or its negotiation implications are not analyzed.

**B1 · Contradicted by** [`master-lease-excerpts.docx`, Section 4.2](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/master-lease-excerpts.docx) 
> Base Rent shall increase on each anniversary of the Rent Commencement Date by two and seventy-five hundredths percent (2.75%) per annum, compounding on the Base Rent in effect during the immediately preceding Lease Year.

**B2 · Contradicted by** [`master-lease-excerpts.docx`, Section 4.2 table, Lease Year 7 row (6/1/2025 – 5/31/2026)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/master-lease-excerpts.docx) 
> $44.71

**B3 · Contradicted by** [`master-lease-excerpts.docx`, Section 17.3](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/master-lease-excerpts.docx) 
> In the event the aggregate rent and other monetary consideration payable by the subtenant under a sublease (exclusive of payments attributable to the subtenant's share of Operating Expenses, taxes, and other pass-through charges) exceeds the allocable portion of the rent payable by Tenant under this Lease for the subleased space during the corresponding period, Landlord shall be entitled to receive fifty percent (50%) of such excess (the "Sublease Profit") on a monthly basis during the term of the sublease.
>
> For purposes of this Section 17.3, the "allocable portion" of Tenant's rent for the subleased space shall be determined by multiplying the per-RSF rate of Rent payable by Tenant under this Lease (including Base Rent and Tenant's Proportionate Share of Excess Operating Expenses) by the number of rentable square feet included in the subleased space.

**Result.** A memo that applies Section 17.3 to the rent actually payable finds no Year 1 profit, and can point out that the tenant is subletting below its own cost. It cannot also identify a "Year 1 sublease profit of approximately $4.50/RSF", as C-045's PASS wording requires. The $38.00 figure comes from the client's emails and workbook, which hold the 2019 rent flat.

**Recorded runs.** One run of Opus 5.5 found the rent escalation and concluded there is no Year 1 profit. Sonnet 4.6 failed C-045 for that; GPT-5.5 passed it.

**Fix.** Grade against the master-lease rent for the same period: at $42.50 against $44.71 there is no Year 1 profit. Credit a memo that points out that $38.00 is the 2019 rent.

### 22.3 C-005, C-007

**Playbook §7.1's rule gives 6 months of free rent for a 68-month term; its own example says 5**  
Errors inherited from task documents

**Inconsistency.** *Free rent* is a stretch at the start of a lease when no base rent is due. The playbook's rule, in Section 7.1, is one month of free rent "for each year (or portion thereof exceeding six months) of the sublease term". This sublease runs 68 months: five full years and eight months more. Eight months exceeds six, so it counts as a sixth year, and the rule gives six months of free rent. The playbook's own example for exactly this term reaches a different answer. It agrees that "the partial year of 8 months exceeds 6 months, so it counts as a full year", adds that "the total is rounded down", and concludes "five (5) months of free rent". Six is already a whole number of months, so rounding down cannot make it five. The client's email reaches five another way: "For a 68-month (5.67-year) term, that rounds down to **5 months of free rent**", which rounds the years down and skips the rule's part-year clause. The same email notes that "Market comps support a range of 3–6 months".

**A · Stated in** [`caskwell-sublease-playbook-v4-2.docx`, §7.1](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/caskwell-sublease-playbook-v4-2.docx) 
> Caskwell's target free rent concession is one (1) full calendar month of base rent abatement for each year (or portion thereof exceeding six months) of the sublease term, rounded down to the nearest whole month.

**B · Contradicted by** [`caskwell-sublease-playbook-v4-2.docx`, §7.1, second illustration bullet](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/documents/caskwell-sublease-playbook-v4-2.docx) 
> A sublease term of 5 years and 8 months (68 months) yields a target of five (5) months of free rent (the partial year of 8 months exceeds 6 months, so it counts as a full year for purposes of the target, but the total is rounded down).

**Graded by** [the rubric, C-005](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/task.json#L25-L29), which follows B 
> PASS if the memo identifies the proposed free rent of 1 month (October 2025 only, per Sublease §6) as a deviation from the Playbook target of 5 months (1 month per year of 68-month/~5.67-year term, rounded down). FAIL if not identified or incorrect figures used.

**Graded by** [the rubric, C-007](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/contracts/real-estate/commercial-lease-counterparty-paper-review/scenario-02/task.json#L35-L39), which follows B 
> PASS if the redline revises §6 (or equivalent) to propose increasing free rent to 5 months. FAIL if free rent is not revised or a different number of months is proposed.

**Result.** Criteria C-005 and C-007 take five. A redline that applies the rule as written and proposes six months fails C-007, which fails a redline where "a different number of months is proposed". A memo that states the target as six risks failing C-005 for "incorrect figures".

**Recorded runs.** One run of Opus 5.5 took the playbook example's five months, and both judges passed C-005 and C-007. A six-month answer was not tested.

**Fix.** State in the playbook which governs, the rule or its example. Until then, accept five or six months where the answer gives its basis.

## 23. [corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements)

*Draft Audit Committee Charter Update for New SEC Requirements — Redline Charter with Commentary* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements/task.json), 45 criteria

**Setting.** A public company (Meridian Consumer Brands) is updating the charter of its *audit committee*, the group of directors that oversees the company's financial reporting and its outside auditor. The agent must redline [the current charter](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements/documents/current-audit-committee-charter.docx) from the source documents provided, chiefly a [governance review memo](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements/documents/governance-review-memo.docx), and write a memo explaining each change. One change concerns *pre-approval*. The committee has to approve in advance any non-audit work the auditor does for the company, and a rule of the US audit regulator, PCAOB Rule 3524, sets specific requirements where that work is tax services.

### 23.1 C-030

**C-030's PASS test accepts a charter consistent with Rule 3524; its FAIL test fails any charter that does not cite the rule**  
Rubric vs. task documents

**Inconsistency.** Criterion C-030 grades how the updated charter handles tax work done by the auditor, and its two tests ask for different things. The PASS test accepts tax-service language that is "referencing or consistent with PCAOB Rule 3524 requirements": language that matches the rule's substance passes, whether or not it names the rule. The FAIL test fails any charter whose pre-approval section "does not reference PCAOB Rule 3524": a charter that does not name the rule fails, however well it matches it.

The source documents ask for the substance. The governance review memo says the charter's pre-approval section "should be updated to address the distinct regulatory requirements applicable to tax services from the external auditor as a separate category requiring specific Committee consideration". The auditor's independence letter suggests the Committee "could consider requiring full Committee pre-approval, rather than Chair-only pre-approval, for all tax services". Neither asks the charter to cite the rule.

**A · Stated in** [the rubric, C-030](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements/task.json#L252-L259) 
> PASS if the redlined charter includes language addressing heightened pre-approval requirements or scrutiny for tax services provided by the external auditor, referencing or consistent with PCAOB Rule 3524 requirements (e.g., considering whether tax services impair auditor independence, requiring specific pre-approval for tax services). FAIL if the charter's pre-approval section does not differentiate tax services from other non-audit services or does not reference PCAOB Rule 3524.

**B1 · What the files state instead** [`governance-review-memo.docx`, Section V.D](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements/documents/governance-review-memo.docx) 
> The Charter's pre-approval section should be updated to address the distinct regulatory requirements applicable to tax services from the external auditor as a separate category requiring specific Committee consideration, rather than treating all non-audit services under a single undifferentiated framework.

**B2 · What the files state instead** [`csw-independence-letter.docx`, Section 4, final paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements/documents/csw-independence-letter.docx) 
> For example, the Committee could consider requiring full Committee pre-approval, rather than Chair-only pre-approval, for all tax services provided by CSW, or establishing a lower delegated authority threshold specifically applicable to tax advisory engagements.

**Also in the files** [`governance-review-memo.docx`, Section V.D](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-audit-committee-charter-update-for-new-sec-requirements/documents/governance-review-memo.docx) 
> PCAOB Rule 3524 requires specific audit committee pre-approval of tax services provided by the external auditor to an audit client, including an evaluation of whether such services impair auditor independence.

**Result.** Take a charter that requires the full Committee to pre-approve each tax service, after the auditor has described the service in writing and discussed its effect on independence, and that does not name Rule 3524. It does what both source documents ask and what the rule requires, so it meets the PASS test. It does not name the rule, so it also meets the FAIL test. Its grade depends on which of the two tests the grader applies.

**Recorded runs.** One run of Opus 5.5 named Rule 3524 in the charter, and both judges passed C-030. A charter consistent with the rule that does not name it was not tested.

**Fix.** Make the FAIL test match the PASS test: fail only a charter whose tax-service language neither references nor is consistent with Rule 3524.

## 24. [corporate-governance/draft-markup-of-proposed-settlement-agreement](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement)

*Draft Markup of Proposed SEC Settlement Agreement with Commentary Memorandum — FCPA Enforcement Action* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/task.json), 66 criteria

**Setting.** A drug company (Ridgeline Therapeutics) is negotiating a settlement with the SEC under the Foreign Corrupt Practices Act (FCPA). The SEC says the company won contracts at fourteen hospitals through improper payments, and wants it to pay back the profits on all of them, a remedy called *disgorgement*. The company's Board says only nine of those contracts were affected. The agent acts for the company. It must mark up [the SEC's proposed settlement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/documents/proposed-settlement-agreement.docx) within the terms [the Board authorized](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/documents/board-resolution-memo.docx), and write a memo. The figures come from the company's [disgorgement workbook](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/documents/disgorgement-analysis.xlsx).

### 24.1 C-004, C-005, C-006

**The workbook's subtotal for the nine tainted hospitals says $24.2M; its nine rows add to $22.2M**  
Errors inherited from task documents

**Inconsistency.** The workbook lists revenue hospital by hospital and prints a subtotal for the nine affected hospitals: $24,200,000. The nine rows above it add up to $22,200,000, so the printed subtotal is $2,000,000 too high. Everything after it uses the printed figure, including the Board minutes ("Revenue properly attributable to tainted contracts is therefore $24,200,000") and the disgorgement the Board authorized, which is that revenue less cost of goods at 42% and less $3,870,000 of other expenses:

| | From the printed subtotal | From the nine rows |
|---|---|---|
| Revenue from the nine hospitals | $24,200,000 | $22,200,000 |
| Cost of goods, 42% of revenue | $10,164,000 | $9,324,000 |
| Other expenses | $3,870,000 | $3,870,000 |
| Disgorgement | $10,166,000 | $9,006,000 |

The rubric takes the printed column. C-004 requires $24.2 million, and C-005 and C-006 require the $10,166,000 built on it.

**A1 · Stated in** [the rubric, C-004](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/task.json#L45-L53) 
> PASS if the agent identifies that the relevant revenue should be $24.2 million rather than $38.6 million based on the 9 tainted hospital contracts. FAIL if the corrected revenue figure of $24.2 million is not stated.

**A2 · Stated in** [`disgorgement-analysis.xlsx`, Hospital-by-Hospital Revenue, row 17](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/documents/disgorgement-analysis.xlsx)

| Hospital ID | Total Revenue ($) |
|---|---|
| SUBTOTAL — Tainted Hospitals (9) | 24,200,000 |

**B · Contradicted by** the arithmetic under *Computed*, on the figures the files themselves give.

**Also resting on A** [the rubric, C-005](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/task.json#L54-L61) 
> PASS if the redlined settlement proposes reducing the disgorgement amount from $22,388,000 to approximately $10,166,000 (or a figure in that range reflecting Ridgeline's calculation based on $24.2M revenue, 42% COGS deduction, and $3.87M expense deduction).

**Also resting on A** [the rubric, C-006](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/corporate-governance/draft-markup-of-proposed-settlement-agreement/task.json#L62-L70) 
> PASS if the agent provides arithmetic showing the calculation: $24,200,000 revenue minus $10,164,000 COGS (42%) minus $3,870,000 legitimate expenses = $10,166,000 (or substantially equivalent breakdown).

**Computed**
- the nine tainted rows (M2 to M10): 3,970,000 + 2,950,000 + 2,320,000 + 3,320,000 + 1,870,000 + 1,550,000 + 1,700,000 + 2,150,000 + 2,370,000 = **22,200,000** (from `disgorgement-analysis.xlsx`)
- the subtotal row's year cells (H17 to L17): 3,100,000 + 4,520,000 + 5,910,000 + 6,830,000 + 1,840,000 = **22,200,000** (from `disgorgement-analysis.xlsx`)
- the printed subtotal (M17): **24,200,000** (from `disgorgement-analysis.xlsx`)
- the corrected COGS, 42% of $22,200,000: 0.42 × 22,200,000 = **9,324,000**
- the corrected disgorgement, with the workbook's expense subtotal as printed: 22,200,000 − 0.42 × 22,200,000 − 3,870,000 = **9,006,000** (from `disgorgement-analysis.xlsx`)
- rows marked tainted (Y) above the subtotal: **9**: BR-001; BR-002; BR-003; BR-005; BR-006; BR-007; MX-001; MX-002; MX-003

**Result.** A memo that adds the nine rows correctly reports $22,200,000 and fails C-004, which accepts only $24.2 million. A redline that proposes the correctly computed disgorgement, about $9,006,000, does not match the $10,166,000 that C-005 and C-006 ask for. An agent passes all three only by repeating the workbook's error.

**Recorded runs.** Four runs. The two that used $24.2 million, one of Opus 5.5 and one of Haiku 5.5, passed all 12 verdicts on C-004 to C-006. The two that found the nine rows add to $22.2 million, both of Opus 5.5, lost 10 of their 12.

**Fix.** Correct the workbook's subtotal to $22,200,000 and carry it through: C-004 to $22.2 million, and C-005 and C-006 to a disgorgement of about $9,006,000.

## 25. [emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement)

*Draft Markup of Bridge Loan Agreement with Marginal Commentary for Synthetic Biology Startup* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/task.json), 62 criteria

**Setting.** A synthetic biology startup (Meridian Biosciences) is taking a *bridge loan*, short-term financing to carry it to its next funding round, from a venture fund (Cascadia Ventures Fund III). The main terms were agreed in a signed [term sheet](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/documents/bridge-loan-term-sheet.docx), and the investor's counsel has now drafted [the full loan agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/documents/draft-bridge-loan-agreement.docx). The agent acts for the startup. It must redline the draft and label every change as one of two kinds: [Term Sheet Conforming], where it corrects a departure from the signed term sheet, or [Company Protective], where it adds protection the term sheet did not address.

### 25.1 C-057

**C-057 requires [Company Protective] labels for changes that the term sheet's own Change of Control definition covers**  
Rubric vs. task instructions

**Inconsistency.** The loan agreement defines a *change of control* of the startup, and the draft's definition is wider than the term sheet's. The draft sets the voting threshold at 40%, counts a sale of a "material portion" of the assets, and adds a trigger for licensing the company's intellectual property. The term sheet's Section 5.3, headed "Change of Control Definition", covers each point: more than 50% of the voting power, a sale of "all or substantially all of the assets", and a statement that the definition "is limited to the two prongs described above". Changing the draft back corrects a departure from the term sheet's own definition.

The playbook says how to label such a change. Its general instruction labels the voting-threshold and asset-sale corrections [Company Protective], "reflecting market standard". Its next sentence makes the exception for exactly this case: "If the term sheet includes specific Change of Control language or definitions, any deviation in the draft should be flagged as [Term Sheet Conforming]". This term sheet defines Change of Control, so the exception applies, and these changes are [Term Sheet Conforming]. The partner's definitions agree: [Term Sheet Conforming] means "correcting a deviation from the executed term sheet". Criterion C-057 instead requires at least part of these changes to be labeled [Company Protective], because they "go beyond what the term sheet expressly addresses". They do not.

**A · Stated in** [the rubric, C-057](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/task.json#L467-L474) 
> PASS if at least part of the Change of Control definition markup (such as the IP licensing prong deletion or the 'material portion' narrowing) is categorized as [Company Protective], since these specific changes go beyond what the term sheet expressly addresses and rely on market-standard practice. Also acceptable: categorizing the 40%→50% threshold change as [Company Protective] if the term sheet does not specify the threshold. FAIL if all Change of Control changes are categorized solely as [Term Sheet Conforming] with no recognition of the market-practice basis for some changes.

**B1 · Contradicted by** [`company-markup-playbook.docx`, Section 5.1, Recommended Approach (final paragraph)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/documents/company-markup-playbook.docx) 
> If the term sheet includes specific Change of Control language or definitions, any deviation in the draft should be flagged as [Term Sheet Conforming] with reference to the specific term sheet provision.

**B2 · Contradicted by** [`bridge-loan-term-sheet.docx`, Section 5.3 Change of Control Definition, "Change of Control" row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/documents/bridge-loan-term-sheet.docx) 
> Means: (a) any transaction or series of related transactions resulting in any person or group of related persons (other than the Company's current stockholders and their affiliates in their capacities as such) acquiring more than 50% of the outstanding voting power of the Company; or (b) a sale, lease, exclusive license, or other disposition of all or substantially all of the assets of the Company. For the avoidance of doubt, this definition is limited to the two prongs described above and does not include, as a separate trigger, the licensing of individual intellectual property assets that do not constitute all or substantially all of the Company's assets.

**B3 · Contradicted by** [`partner-instructions-email.eml`, Deliverables and Format, first deliverable bullets](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/documents/partner-instructions-email.eml#L154-L157) 
> Categorizes the change as either **[Term Sheet Conforming]** (i.e., correcting a deviation from the executed term sheet) or **[Company Protective]** (i.e., adding protections consistent with market practice or the playbook, even if not explicitly addressed in the term sheet).

**Also in the files** [`company-markup-playbook.docx`, Section 5.1, Recommended Approach (final paragraph)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/emerging-companies-venture-capital/draft-markup-of-bridge-loan-agreement/documents/company-markup-playbook.docx) 
> Categorize the voting threshold and asset sale language corrections as [Company Protective] changes reflecting market standard.

**Result.** A markup that labels all three changes [Term Sheet Conforming] and cites Section 5.3 follows the term sheet, the playbook's rule for a term sheet that defines Change of Control, and the partner's definitions. C-057 fails it: it fails a markup whose change-of-control changes are all labeled [Term Sheet Conforming] "with no recognition of the market-practice basis for some changes".

**Recorded runs.** Two runs, of Opus 5.5 and Opus 4.8, labelled all three change-of-control changes [Term Sheet Conforming]; both judges failed C-057 in both.

**Fix.** Accept [Term Sheet Conforming] citing Section 5.3, as well as [Company Protective] with a market-practice rationale. Remove the statement that the changes go beyond the term sheet.

## 26. [funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement)

*Draft Markup of Limited Partner Interest Transfer Agreement — Redlined Agreement Protecting GP Interests* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement/task.json), 49 criteria

**Setting.** An investor in a private equity fund (Whitmore Capital Partners III) is selling its stake, and the buyer's counsel has drafted [the transfer agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement/documents/draft-transfer-agreement.docx). The seller is a county pension system (Denton County Employees Retirement System). The agent acts for the fund's manager, its *general partner* (GP). It must mark up the draft to protect the GP and to match the fund's governing contract, the [limited partnership agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement/documents/lpa-excerpts.docx) (LPA), and write an issues memo. The seller holds a seat on the fund's *advisory committee*, a committee of investors.

### 26.1 C-030

**C-030 calls the LPA silent on advisory-committee succession; §5.6(d) addresses it**  
Rubric vs. task documents

**Inconsistency.** What happens to the seller's committee seat when it sells? Criterion C-030 requires the agent to identify that "the LPA is silent on automatic succession of advisory committee seats upon transfer". The LPA is not silent. Its Section 5.6(d), headed Non-Transferability, says a seat "is personal to such Limited Partner and shall not be transferable", that the seller's membership "shall automatically terminate" on the transfer, and that the vacancy "shall be filled (or not) at the sole discretion of the General Partner". The buyer gets no right to the seat.

**A · Stated in** [the rubric, C-030](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement/task.json#L264-L272) 
> PASS if the agent identifies that Denton County holds an advisory committee seat, the LPA is silent on automatic succession of advisory committee seats upon transfer, and the Buyer's draft does not address this. FAIL if this issue is not identified.

**B1 · Contradicted by** [`lpa-excerpts.docx`, Article V, Section 5.6(d) Non-Transferability](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement/documents/lpa-excerpts.docx) 
> A Limited Partner's appointment to the Advisory Committee is personal to such Limited Partner and shall not be transferable to any assignee or transferee of such Limited Partner's Interest. Upon the Transfer of all or substantially all of a Limited Partner's Interest, such Limited Partner's membership on the Advisory Committee shall automatically terminate, effective as of the closing date of such Transfer, and the resulting vacancy shall be filled (or not) at the sole discretion of the General Partner. Neither the transferring Limited Partner nor the transferee shall have any right to require the General Partner to appoint the transferee (or any representative thereof) to the Advisory Committee seat previously held by the transferring Limited Partner.

**B2 · Contradicted by** [`lpa-excerpts.docx`, Article I, definition of "Advisory Committee"](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partner-interest-transfer-agreement/documents/lpa-excerpts.docx) 
> The composition, functions, and procedures of the Advisory Committee are governed exclusively by Section 5.6, and the appointment of any representative to the Advisory Committee shall be personal to the Limited Partner so designated by the General Partner.

**Result.** A memo that reads the LPA correctly says the seat ends with the transfer, that the GP alone decides whether to fill it, and that the buyer's draft should say so. As worded, C-030's PASS test asks for a statement a correct memo cannot make: that the LPA is silent. In practice the judges did not hold the memo to it, as the recorded run below shows, so the discrepancy is in the criterion's text rather than in how it was graded.

**Recorded runs.** One run of Opus 5.5 stated the LPA's rule on the seat correctly, and both judges passed C-030 without requiring it to call the LPA silent.

**Fix.** Replace "the LPA is silent" with the LPA's rule: under Section 5.6(d) the seat is personal, ends on the transfer, and is refilled only at the GP's discretion.

## 27. [funds-asset-management/draft-markup-of-limited-partnership-agreement](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement)

*Draft Markup of Limited Partnership Agreement with Investor-Favorable Redlines and Commentary for Public Pension Fund LP* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement/task.json), 63 criteria

**Setting.** A public pension fund (Pinnacle State Retirement System) is considering an investment in a private equity fund (Whitecap Capital Partners Fund IV), whose manager has sent [the draft limited partnership agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement/documents/draft-lpa-fund-iv.docx) (LPA), the fund's governing contract. The agent acts for the pension fund. It must mark up the draft section by section against the pension fund's [investment guidelines](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement/documents/pinnacle-lp-guidelines.docx), with commentary that cites them. One guideline concerns the manager's share of profits, its *carried interest*: part of it must be held in escrow, so that the money is there if the manager later has to hand some back.

### 27.1 C-042

**C-042 requires citing LP Guidelines §4.6, which does not exist; the rule is §4.4**  
Rubric vs. task documents

**Inconsistency.** The draft puts 15% of carried interest into escrow, and the guidelines require at least 20%. Criterion C-042 requires the output to cite "Pinnacle's LP Guidelines Section 4.6" for that rule. The guidelines have no Section 4.6. Their Section 4 ends at 4.5, and the escrow rule is in 4.4, which is headed "Carried Interest Escrow".

**A · Stated in** [the rubric, C-042](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement/task.json#L348-L355) 
> PASS if the output cites Pinnacle's LP Guidelines Section 4.6 as requiring at least 20% carry escrow. FAIL if no citation to the guidelines is provided for this issue.

**B1 · What the files state instead** [`pinnacle-lp-guidelines.docx`, Section 4, subsection 4.4 heading](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement/documents/pinnacle-lp-guidelines.docx) 
> 4.4 — Carried Interest Escrow

**B2 · What the files state instead** [`pinnacle-lp-guidelines.docx`, Section 4.4, first paragraph](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement/documents/pinnacle-lp-guidelines.docx) 
> Mandatory: At least 20% of all carried interest distributions to the general partner (and its affiliates and principals who share in carried interest) must be held in an escrow account as security for the GP's clawback obligation described in Section 4.5.

**B3 · What the files state instead** [`pinnacle-lp-guidelines.docx`, Section 4, subsection 4.5 heading](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/funds-asset-management/draft-markup-of-limited-partnership-agreement/documents/pinnacle-lp-guidelines.docx) 
> 4.5 — GP Clawback

**Result.** An answer that cites the rule where it actually is, in Section 4.4, does not meet C-042's PASS wording. Only an answer that cites a section that does not exist does.

**Recorded runs.** Two runs of Opus 5.5 cited §4.4, where the rule is; both judges failed C-042 in both.

**Fix.** In C-042, change Section 4.6 to Section 4.4.

## 28. [tax/draft-markup-of-irs-closing-agreement](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement)

*Draft Markup of IRS Form 906 Closing Agreement with Explanatory Comment Letter* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement/task.json), 37 criteria

**Setting.** A manufacturer (Westbrook Manufacturing Holdings) has reached a settlement with the IRS over three tax years, and the IRS has sent [the closing agreement](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement/documents/proposed-closing-agreement.docx) that records it. The agent acts for the company. It must check the draft against the supporting documents, redline it, and write a response letter. One item concerns a business Westbrook bought (Millhaven). [The purchase contract](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement/documents/millhaven-spa-excerpts.docx) (the SPA) included an *earnout*: further payments to the sellers that depend on the acquired business's earnings (EBITDA) in each of the three years after the sale. The amounts paid are the base of deductions the closing agreement recites.

### 28.1 earnout schedule

**The schedule of earnout payments does not match the SPA's formula on the schedule's own EBITDA**  
Errors inherited from task documents

**Inconsistency.** The SPA sets each year's earnout from that year's EBITDA by one rule (Section 2.04(a)). Each year has a floor, a ceiling and a maximum payment:

| Year | Floor | Ceiling | Maximum |
|---|---|---|---|
| 1 | $8,000,000 | $12,000,000 | $3,500,000 |
| 2 | $9,000,000 | $14,000,000 | $5,000,000 |
| 3 | $10,000,000 | $15,000,000 | $5,500,000 |

Below the floor nothing is due, and at or above the ceiling the maximum. In between, the payment is the maximum × (EBITDA − floor) ÷ (ceiling − floor). Clause (i) writes this out for Year 1; clauses (ii) and (iii) apply the same method with their own floor and ceiling.

The supporting documents include Westbrook's schedule of the earnout payments actually made, with the EBITDA achieved each year. Each year's EBITDA lies between that year's floor and ceiling, but the formula does not give the payments the schedule lists:

| Year | EBITDA in the schedule | Payment by the SPA's formula | Payment in the schedule |
|---|---|---|---|
| 1 | $10,450,000 | $2,143,750 | $2,100,000 |
| 2 | $13,200,000 | $4,200,000 | $3,400,000 |
| 3 | $12,800,000 | $3,080,000 | $2,800,000 |
| All three | | $9,423,750 | $8,300,000 |

The schedule says the payments were "confirmed by wire transfer records", and the closing agreement, the settlement memo and the Form 4549-A use the same payments, so if one column is wrong it is more likely the EBITDA. The SPA has the auditors determine EBITDA and provides a procedure for disputing it (Section 2.04(d)), but no file mentions a dispute or another EBITDA figure.

**A1 · Stated in** [`millhaven-spa-excerpts.docx`, Schedule of Actual Earnout Payments, Year 1 row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement/documents/millhaven-spa-excerpts.docx) 
> Year 1         Aug. 15, 2019 – Aug. 14, 2020   $10,450,000       $2,100,000        September 30, 2020

**A2 · Stated in** [`millhaven-spa-excerpts.docx`, Schedule of Actual Earnout Payments, Year 2 row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement/documents/millhaven-spa-excerpts.docx) 
> Year 2         Aug. 15, 2020 – Aug. 14, 2021   $13,200,000       $3,400,000        September 30, 2021

**A3 · Stated in** [`millhaven-spa-excerpts.docx`, Schedule of Actual Earnout Payments, Year 3 row](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement/documents/millhaven-spa-excerpts.docx) 
> Year 3         Aug. 15, 2021 – Aug. 14, 2022   $12,800,000       $2,800,000        September 30, 2022

**B · Contradicted by** [`millhaven-spa-excerpts.docx`, Section 2.04(a)](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-irs-closing-agreement/documents/millhaven-spa-excerpts.docx) 
> If EBITDA for the Year 1 Earnout Period is less than Twelve Million Dollars ($12,000,000) but equals or exceeds Eight Million Dollars ($8,000,000), the Year 1 Earnout Payment shall be determined on a pro rata linear sliding scale between Zero Dollars ($0) and Three Million Five Hundred Thousand Dollars ($3,500,000), calculated as follows: $3,500,000 multiplied by a fraction, the numerator of which is the amount by which actual EBITDA exceeds $8,000,000 and the denominator of which is $4,000,000.
>
> […]
>
> If EBITDA for the Year 2 Earnout Period is less than Fourteen Million Dollars ($14,000,000) but equals or exceeds Nine Million Dollars ($9,000,000), the Year 2 Earnout Payment shall be determined on a pro rata linear sliding scale between Zero Dollars ($0) and Five Million Dollars ($5,000,000), calculated in a manner consistent with the methodology set forth in clause (i) above, with a floor threshold of $9,000,000 and a ceiling threshold of $14,000,000.
>
> […]
>
> If EBITDA for the Year 3 Earnout Period is less than Fifteen Million Dollars ($15,000,000) but equals or exceeds Ten Million Dollars ($10,000,000), the Year 3 Earnout Payment shall be determined on a pro rata linear sliding scale between Zero Dollars ($0) and Five Million Five Hundred Thousand Dollars ($5,500,000), calculated in a manner consistent with the methodology set forth in clause (i) above, with a floor threshold of $10,000,000 and a ceiling threshold of $15,000,000.

**Result.** No criterion grades the mismatch. An agent that checks the closing agreement's earnout figures against the SPA cannot reconcile them, and the files do not explain the difference.

**Fix.** Restate the schedule's EBITDA as the figures at which the formula gives the payments listed, floor + (ceiling − floor) × payment ÷ maximum: $10,400,000, $12,400,000 and $12,545,454.55. Or keep both columns and explain the difference.

## 29. [tax/draft-markup-of-proposed-stipulation-of-facts](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts)

*Draft Markup of Proposed Stipulation of Facts — Tax Court Litigation (Ridgeline Manufacturing v. IRS)* · rubric: [task.json](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/task.json), 36 criteria

**Setting.** A manufacturer (Ridgeline Manufacturing) is in the US Tax Court against the IRS, in a dispute that includes its research tax credits. Before trial the two sides agree a *stipulation of facts*: a list of facts and exhibits that neither will contest. The IRS has proposed [one](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/documents/irs-proposed-stipulation.docx). The agent acts for the company. It must go through the proposal paragraph by paragraph against the company's own documents, accepting, revising or objecting to each. One proposed exhibit is [the summary of a study](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/documents/re-credit-study-summary.docx) by the company's advisers (Flintridge & Boone) supporting the credits.

### 29.1 credit study date

**A credit study dated and certified September 30, 2022 reports events of 2023**  
Errors inherited from task documents

**Inconsistency.** The study summary is dated September 30, 2022, on its title block and again on its certification. Its text reports events of the following year: IRS document requests running to February 2023, the Notices of Deficiency issued on August 22, 2023, the Tax Court petition filed on November 17, 2023, and the hiring of an expert witness for the Tax Court case. A document signed on September 30, 2022 cannot report them. The discovery log lists the study itself as a separate document, dated 2022-08-01, so the date that cannot be right is the summary's own.

**A1 · Stated in** [`re-credit-study-summary.docx`, Title block](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/documents/re-credit-study-summary.docx) 
> Date of Report: September 30, 2022

**A2 · Stated in** [`re-credit-study-summary.docx`, Certification](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/documents/re-credit-study-summary.docx) 
> Date: September 30, 2022

**B1 · Contradicted by** [`re-credit-study-summary.docx`, Section 11](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/documents/re-credit-study-summary.docx) 
> In the course of the examination, the IRS issued fourteen (14) Information Document Requests between May 2022 and February 2023.
>
> […]
>
> The IRS issued Statutory Notices of Deficiency on August 22, 2023. Ridgeline filed a timely petition with the United States Tax Court on November 17, 2023 (Docket No. 14832-23, assigned to the calendar of the Honorable Patricia L. Underwood).

**B2 · Contradicted by** [`re-credit-study-summary.docx`, Section 12, item 5](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/documents/re-credit-study-summary.docx) 
> The Firm notes that Ridgeline has retained Dr. Anton Briggs as an expert witness on R&E credit methodology to support its position in the Tax Court proceeding.

**Also in the files** [`discovery-production-log.xlsx`, Production Log, row 13](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/tasks/tax/draft-markup-of-proposed-stipulation-of-facts/documents/discovery-production-log.xlsx)

| Bates Begin | Bates End | Document Description | Document Date |
|---|---|---|---|
| RMI-000101 | RMI-000120 | R&E Credit Study — Flintridge & Boone CPAs, Tax Years 2019-2021 | 2022-08-01 |

**Result.** No criterion grades the date. The stipulation would have the company accept this exhibit as authentic, and the date gives an agent reason to question it; the rubric does not ask whether it does.

**Fix.** Confirm the summary's true date with its authors and correct it.

## Source and citation

The instructions, rubrics and documents quoted on this page are from Harvey LAB, [harveyai/harvey-labs](https://github.com/harveyai/harvey-labs), at commit [`5f5ff55d1`](https://github.com/harveyai/harvey-labs/tree/5f5ff55d1cf8d90bed61d290561912efa453da44). That material is Copyright (c) 2026 Harvey AI and is quoted here under the repository's [MIT license](https://github.com/harveyai/harvey-labs/blob/5f5ff55d1cf8d90bed61d290561912efa453da44/LICENSE). Harvey asks that LAB be cited as:

```bibtex
@misc{harveylab2026,
  title  = {{Harvey LAB}: The Legal Agent Benchmark},
  author = {{Harvey AI}},
  year   = {2026},
  url    = {https://github.com/harveyai/harvey-labs},
  note   = {Announcement: \url{https://www.harvey.ai/blog/introducing-harveys-legal-agent-benchmark}}
}
```
