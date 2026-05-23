# FILE 1: Calculator Functions Audit

This file lists every function in the codebase that performs calculations, including business logic, utility functions, and UI-mixed logic.

## 1. Primary Calculation Engine (`utils/calculatorEngine.ts`)

### `calculateChildSupport`
- **What it calculates**: The complete Washington State Child Support obligation including gross-to-net sums, proportional shares, SSR adjustments, and various deviations.
- **Input parameters**: `formData: Record<string, ParentValues>`
- **What it returns**: `ChildSupportResult` object (contains net incomes, shares, obligations, breakdown, etc.)
- **Washington-specific**: Yes
- **Hardcoded Washington values**:
  - `SELF_SUPPORT_RESERVE = 2394`
  - `MIN_SUPPORT_PER_CHILD = 50`
  - Logic for 45% Net Income Cap (RCW 26.19.065(1))
  - Logic for Parenting Time Deviation tiers (91, 128, 183 days)
  - Parenting Time reduction rates (0.0667, 0.1667, 0.25)

### `sum` (nested in `calculateChildSupport`)
- **What it calculates**: Sums up numeric values from a list of form fields for a specific parent.
- **Input parameters**: `fields: (ParentValues | undefined)[]`, `parentKey: 'p1' | 'p2'`
- **What it returns**: `number` (total sum)
- **Washington-specific**: No
- **Hardcoded Washington values**: No

### `applySSR` (nested in `calculateChildSupport`)
- **What it calculates**: Adjusts a parent's obligation if it reduces their income below the Self-Support Reserve.
- **Input parameters**: `share: number`, `netIncome: number`, `isPayer: boolean`
- **What it returns**: `number` (adjusted obligation)
- **Washington-specific**: Yes
- **Hardcoded Washington values**:
  - `SELF_SUPPORT_RESERVE = 2394`
  - `MIN_SUPPORT_PER_CHILD = 50`
  - `combinedIncome < 2200` (threshold for SSR applicability)

### `apply45Cap` (nested in `calculateChildSupport`)
- **What it calculates**: Caps the total obligation at 45% of the parent's net income.
- **Input parameters**: `obligation: number`, `netIncome: number`
- **What it returns**: `number` (capped obligation)
- **Washington-specific**: Yes
- **Hardcoded Washington values**:
  - `0.45` (45% cap)
  - `MIN_SUPPORT_PER_CHILD = 50`

---

## 2. Table Lookup Logic (`data/washingtonTable2026.ts`)

### `roundIncome`
- **What it calculates**: Rounds combined income to the nearest $100 per WSCSS instructions.
- **Input parameters**: `income: number`
- **What it returns**: `number` (rounded income)
- **Washington-specific**: Yes
- **Hardcoded Washington values**:
  - Rounding rule: `remainder >= 50 ? base + 100 : base`

### `findBracket`
- **What it calculates**: Finds the closest income bracket in the table (floor match).
- **Input parameters**: `effectiveIncome: number`
- **What it returns**: `number | undefined` (bracket value)
- **Washington-specific**: No
- **Hardcoded Washington values**: No

### `getExactSupport`
- **What it calculates**: Determines the per-child support amount using the economic table, handling low-income and high-income edge cases.
- **Input parameters**: `income: number`, `children: number`, `debug: boolean`
- **What it returns**: `SupportCalculationResult` (union type with status and amounts)
- **Washington-specific**: Yes
- **Hardcoded Washington values**:
  - `600` (Low income threshold for manual determination)
  - `50000` (Table maximum)
  - `MIN_SUPPORT_PER_CHILD = 50`

### `getSupport`
- **What it calculates**: Wrapper for `getExactSupport` returning just the total support.
- **Input parameters**: `income: number`, `children: number`
- **What it returns**: `number | null`
- **Washington-specific**: Yes
- **Hardcoded Washington values**: No

### `getFamilyTotalSupport`
- **What it calculates**: Wrapper for `getExactSupport` returning the family total.
- **Input parameters**: `income: number`, `children: number`
- **What it returns**: `number | null`
- **Washington-specific**: Yes
- **Hardcoded Washington values**: No

---

## 3. Tax Utilities (`utils/taxUtils.ts`)

### `convertGrossToNet`
- **What it calculates**: Estimated monthly net income from annual gross income using 2026 tax projections.
- **Input parameters**: `annualGross: number`
- **What it returns**: `number` (monthly net)
- **Washington-specific**: Yes (Includes WA-specific PFML)
- **Hardcoded Washington values**:
  - `ficaRate = 0.0765`
  - `waPFML = 0.008` (WA Paid Family & Medical Leave)
  - `15000` (Estimated standard deduction)
  - Federal brackets: `0.10`, `0.12`, `0.22`, `0.24` and their thresholds (`11600`, `47150`, `100525`)

---

## 4. UI-Mixed Logic

### `results` (useMemo in `components/ComparisonTool.tsx`)
- **What it calculates**: Compares multiple scenarios, including joint custody offset and custom deviations.
- **Input parameters**: Uses `scenarios` state.
- **What it returns**: Array of objects with `basicObligation`, `transferPayment`, and `annualTotal`.
- **Washington-specific**: Yes
- **Hardcoded Washington values**:
  - `365` (days in year)
  - `135` (Joint custody day threshold)

### `highlights` (useMemo in `components/ComparisonTool.tsx`)
- **What it calculates**: Identifies the minimum and maximum transfer payments among scenarios.
- **Input parameters**: Uses `results` memo.
- **What it returns**: `Record<string, "min" | "max" | null>`
- **Washington-specific**: No
- **Hardcoded Washington values**: No

### `derivedData` (useMemo in `components/WorksheetWizard.tsx`)
- **What it calculates**: Maps and computes specific line items for the 8-part AOC worksheet.
- **Input parameters**: Uses `calculation` (from `calculateChildSupport`) and `formData`.
- **What it returns**: `Record<string, { p1: number; p2: number; reason?: string }>`
- **Washington-specific**: Yes
- **Hardcoded Washington values**:
  - `0.45` (45% cap)
  - `0.25` (25% basic support reference)

### `calculateResult` (in `app/joint-custody-calculator/JointCustodyClient.tsx`)
- **What it calculates**: Joint custody residential credit using the offset method.
- **Input parameters**: `pAAnn`, `pBAnn`, `childCount`, `pAD`, `pBD`, `hasCC`, `mCC`
- **What it returns**: Detailed object with adjusted obligations and shares.
- **Washington-specific**: Yes (RCW 26.19.080)
- **Hardcoded Washington values**:
  - `1.25` (Income helper multiplier)
  - `365` (days in year)
  - `135` (Residential credit threshold)

### `result` (useMemo in `app/deviation-calculator/DeviationClient.tsx`)
- **What it calculates**: Support obligation adjusted by custom deviation reasons and direction.
- **Input parameters**: Uses `obligorAnnual`, `obligeeAnnual`, `selectedReasons`, etc.
- **What it returns**: Object with `standardObligation`, `totalDeviation`, `adjustedObligation`, etc.
- **Washington-specific**: Yes (RCW 26.19.075)
- **Hardcoded Washington values**:
  - `1.25` (Income helper multiplier)

### `result` (useMemo in `app/modification-calculator/ModificationClient.tsx`)
- **What it calculates**: Determines if a modification is warranted based on 15% change or 3 years passed.
- **Input parameters**: Uses `originalP1Net`, `currentP1Net`, `orderDate`, etc.
- **What it returns**: Object with obligations, percentage change, and booleans for thresholds.
- **Washington-specific**: Yes (RCW 26.09.170)
- **Hardcoded Washington values**:
  - `0.15` (15% threshold)
  - `3` (3 year threshold)
  - `365.25` (days in year for calculation)

### `calculateMonthlyNet` (in `components/calculator/IncomeHelper.tsx`)
- **What it calculates**: Quick estimated net income from hourly wage or annual salary.
- **Input parameters**: `mode`, `hourlyWage`, `hoursPerWeek`, `annualGross`
- **What it returns**: `number` (estimated monthly net)
- **Washington-specific**: No (generalized estimate)
- **Hardcoded Washington values**:
  - `52` (weeks/year)
  - `12` (months/year)
  - `0.80` (20% flat tax estimate)

---

## 5. Other Utilities

### `getUniqueInsights` (`utils/contentRotator.ts`)
- **What it calculates**: A deterministic hash-based selection of 3 unique legal insights.
- **Input parameters**: `slug: string`
- **What it returns**: `LegalInsight[]`
- **Washington-specific**: No (but content is WA-legal)
- **Hardcoded Washington values**: No

### `getHash` (`lib/getVariant.ts`)
- **What it calculates**: Java-style String.hashCode().
- **Input parameters**: `str: string`
- **What it returns**: `number`
- **Washington-specific**: No
- **Hardcoded Washington values**: No

### `cleanEmDashContent` (`lib/textOptimizer.ts`)
- **What it calculates**: Cleans and replaces em dashes in text for SEO readability.
- **Input parameters**: `text: string`
- **What it returns**: `string`
- **Washington-specific**: No
- **Hardcoded Washington values**: No
