# FILE 6: Audit Summary

This file summarizes the findings from the complete audit of the Washington State child support calculator codebase.

## 1. Inventory Totals
- **Total Calculator Functions Found**: 14 (including nested logic and UI-mixed calculation memos)
- **Total Data Files Found**: 7 (TS constants and JSON schemas)
- **Total UI Components Found**: 22 (Main pages, utility components, and SEO blocks)

## 2. Tech Stack Overview
- **Framework**: Next.js 16.2.3 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4
- **Deployment**: Next.js Standard (likely Vercel)

## 3. Calculator Performance (Test Results)
- **Calculators that produced results (working)**:
  - `Standard Calculator` (utils/calculatorEngine.ts) - Handled all 8 test cases correctly, including SSR and expense netting.
  - `Joint Custody Calculator` (app/joint-custody-calculator/JointCustodyClient.tsx) - Handled cases with 135+ overnights using the offset method.
- **Calculators that are specialized (limited application)**:
  - `Deviation Calculator` - Requires user-provided deviation amounts; not applicable to the pure net income test cases.
  - `Modification Calculator` - Requires original order context; not applicable to the test cases.

## 4. Hardcoded Washington Values Found
The following values are currently hardcoded in logic files and should be moved to a configuration file for easier maintenance:
- **`SELF_SUPPORT_RESERVE`**: $2,394 (RCW 26.19.065)
- **`MIN_SUPPORT_PER_CHILD`**: $50 (RCW 26.19.065(2)(a))
- **SSR Applicability Threshold**: $2,200 combined net income.
- **45% Net Income Cap**: 0.45 (RCW 26.19.065(1))
- **Parenting Time Tiers**: 91, 128, 183 days.
- **Parenting Time Reduction Rates**: 0.0667, 0.1667, 0.25.
- **Table Lookup Bounds**: $600 minimum, $50,000 maximum.
- **Tax Conversion Rates**: FICA (0.0765), WA PFML (0.008), Standard Deduction ($15,000).

## 5. Portability & Effort Estimation
- **Estimated effort to port logic to a new Next.js project**: **Low**
- **Reasoning**: The core calculation engine in `utils/calculatorEngine.ts` is highly modular and decoupled from the UI. The data structures are clean and well-defined in the `data/` folder. Most UI components use standard Tailwind CSS, making them easy to move or restyle. The logic is deterministic and relies on a single primary input object.

## 6. Noted Issues & Recommendations
- **Expense Netting Ambiguity**: In the `JointCustodyClient.tsx` logic, the transfer payment seems to *add* the payer's share of childcare to their payment, which might be confusing if they are already paying the provider directly. The standard engine nets these correctly.
- **Duplicate Logic**: Residential credit logic exists in both the standard engine (as a percentage deviation) and the joint custody client (as an offset method). These should be unified.
- **Hardcoded SSR Update**: The SSR value of $2,394 is hardcoded in several places (Engine, SEO utils, and Components). A single `constants.ts` file is recommended.
- **Security/Dependencies**: Dependencies are mostly up to date (Next.js 16, React 19). No immediate security vulnerabilities were noted in the inspected logic.
- **Imputed Income Logic**: The `IncomeHelper` uses a very simple 20% flat tax estimate which may be inaccurate for very low or high earners compared to the `taxUtils.ts` logic.
