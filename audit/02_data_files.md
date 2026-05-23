# FILE 2: Data Files Audit

This file lists every JSON or TypeScript file that contains data structures used throughout the application.

## 1. `data/washingtonTable2026.ts`
- **What data it contains**: The official 2026 Washington State Child Support Economic Table. Contains raw basic support amounts per child for combined monthly net incomes from $2,200 to $50,000.
- **How many rows/entries it has**: 781 rows in `RAW_TABLE` ($2,200 to $50,000 in $100 increments, plus legacy entries).
- **Is it Washington-specific**: Yes
- **Last modified date**: Not explicitly visible in file content, but refers to "Effective January 1, 2026".

## 2. `data/wa_csw_2026_schema.json`
- **What data it contains**: The structural schema for the 8-part Washington State Child Support Worksheet (AOC format). Defines field IDs, labels, types, and descriptions for every line item.
- **How many rows/entries it has**: 8 main parts containing a total of 58 field definitions.
- **Is it Washington-specific**: Yes
- **Last modified date**: Not visible.

## 3. `data/washingtonCounties.ts`
- **What data it contains**: A comprehensive list of all 39 Washington counties, including courthouse addresses, filing fees, clerk phone numbers, and local tips.
- **How many rows/entries it has**: 39 entries (one for each WA county).
- **Is it Washington-specific**: Yes
- **Last modified date**: `LAST_REVIEWED_DATE = "April 9, 2026"`.

## 4. `data/glossary.ts`
- **What data it contains**: Glossary terms and definitions for Washington child support legal and financial concepts. Includes legal definitions, RCW citations, and examples.
- **How many rows/entries it has**: 15 detailed glossary term objects.
- **Is it Washington-specific**: Yes
- **Last modified date**: Not visible.

## 5. `data/blogs.ts`
- **What data it contains**: Full content for the site's legal guides and blog posts. Includes HTML content, excerpts, and metadata.
- **How many rows/entries it has**: 14 blog post entries.
- **Is it Washington-specific**: Yes
- **Last modified date**: Dates range from April 9, 2026 to May 18, 2026.

## 6. `lib/contentVariants.ts`
- **What data it contains**: Programmatic content variations (introductions, calculations, SSR explanations, etc.) used to generate unique SEO pages for different income/child combinations.
- **How many rows/entries it has**: 5 categories with 10 variations each (50 total strings).
- **Is it Washington-specific**: Yes
- **Last modified date**: Not visible.

## 7. `utils/contentRotator.ts`
- **What data it contains**: `INSIGHTS_LIBRARY` containing 10 expert legal insights for unique content generation.
- **How many rows/entries it has**: 10 entries.
- **Is it Washington-specific**: Yes
- **Last modified date**: Not visible.
