# FILE 3: UI Components Audit

This file lists every UI component in the project and details its rendering, logic, and styling.

## 1. High-Level Page Components

### `HomeCalculator` (`components/HomeCalculator.tsx`)
- **What it renders**: The main interactive child support estimator with income inputs, toggles, and live results.
- **Calculation logic mixed in**: **Yes** (calls `calculateChildSupport`, has "what-if" logic).
- **Can logic be separated**: Yes, the "what-if" calculations could be moved to a hook or utility.
- **Styling system**: Tailwind CSS (plus some inline styles for background images).

### `HomeClient` (`components/HomeClient.tsx`)
- **What it renders**: The main landing page layout, including the hero, feature cards, benchmark table, and FAQs.
- **Calculation logic mixed in**: **Yes** (utility functions for formatting benchmarks).
- **Can logic be separated**: Yes.
- **Styling system**: Tailwind CSS.

### `WorksheetWizard` (`components/WorksheetWizard.tsx`)
- **What it renders**: A multi-step flow for completing the official 8-part AOC child support worksheet.
- **Calculation logic mixed in**: **Yes** (maps form data to derived worksheet line items).
- **Can logic be separated**: Yes, mapping logic could be moved to a dedicated mapper utility.
- **Styling system**: Tailwind CSS / CSS Variables.

### `JointCustodyClient` (`app/joint-custody-calculator/JointCustodyClient.tsx`)
- **What it renders**: Specialized calculator UI for residential credit / joint custody scenarios.
- **Calculation logic mixed in**: **Yes** (Residential credit offset formula).
- **Can logic be separated**: Yes.
- **Styling system**: Tailwind CSS.

### `DeviationClient` (`app/deviation-calculator/DeviationClient.tsx`)
- **What it renders**: specialized calculator for upward/downward deviation reasons.
- **Calculation logic mixed in**: **Yes** (deviation sum and direction logic).
- **Can logic be separated**: Yes.
- **Styling system**: Tailwind CSS.

### `ModificationClient` (`app/modification-calculator/ModificationClient.tsx`)
- **What it renders**: special calculator to check if modification thresholds are met.
- **Calculation logic mixed in**: **Yes** (15% change and 3-year time logic).
- **Can logic be separated**: Yes.
- **Styling system**: Tailwind CSS.

### `ComparisonTool` (`components/ComparisonTool.tsx`)
- **What it renders**: A side-by-side scenario comparison tool.
- **Calculation logic mixed in**: **Yes** (scenario comparison and joint custody logic).
- **Can logic be separated**: Yes.
- **Styling system**: Tailwind CSS.

---

## 2. Utility & Supporting UI Components

### `IncomeHelper` (`components/calculator/IncomeHelper.tsx`)
- **What it renders**: An expandable helper to estimate net income from gross hourly/annual figures.
- **Calculation logic mixed in**: **Yes** (hourly/annual to net conversion).
- **Can logic be separated**: Yes.
- **Styling system**: Tailwind CSS.

### `ParentingTimeSelector` (`components/calculator/ParentingTimeSelector.tsx`)
- **What it renders**: Inputs for entering overnights and selecting parenting deviation tiers.
- **Calculation logic mixed in**: No (UI only).
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

### `HistoryPanel` (`components/calculator/HistoryPanel.tsx`)
- **What it renders**: A panel to save and recall previous calculation attempts from local storage.
- **Calculation logic mixed in**: No.
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

### `PrintReport` (`components/calculator/PrintReport.tsx`)
- **What it renders**: A print-formatted summary of calculation results.
- **Calculation logic mixed in**: No (accepts pre-calculated values).
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS (print-specific classes).

### `BlogGridClient` (`components/BlogGridClient.tsx`)
- **What it renders**: Filterable grid of blog articles.
- **Calculation logic mixed in**: No.
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

### `GlossaryClient` (`components/glossary/GlossaryClient.tsx`)
- **What it renders**: Searchable glossary of terms.
- **Calculation logic mixed in**: No.
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

### `FAQAccordion` (`components/FAQAccordion.tsx`)
- **What it renders**: An interactive list of frequently asked questions.
- **Calculation logic mixed in**: No.
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

### `Navbar` / `Footer` (`components/Navbar.tsx`, `components/Footer.tsx`)
- **What it renders**: Site navigation and footer.
- **Calculation logic mixed in**: No.
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

### `SearchMock` (`components/SearchMock.tsx`)
- **What it renders**: A search bar that filters Washington counties.
- **Calculation logic mixed in**: No (filtering only).
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

---

## 3. Specialized SEO Components

### `LocalInsight` / `RelatedCalculations` / `AuthoritySidebar`
- **What it renders**: Dynamic content blocks for county-specific and income-specific programmatic pages.
- **Calculation logic mixed in**: No.
- **Can logic be separated**: N/A.
- **Styling system**: Tailwind CSS.

### `CalculatorSchema` (`components/CalculatorSchema.tsx`)
- **What it renders**: JSON-LD structured data for Google search results.
- **Calculation logic mixed in**: No.
- **Can logic be separated**: N/A.
- **Styling system**: N/A (non-visual).
