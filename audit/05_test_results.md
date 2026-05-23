# FILE 5: Test Case Results

This file records the outputs produced by the codebase's calculators for 8 specific test cases.

## Test 1
- **Inputs**: P1 net $5,000, P2 net $3,000, 1 child, 0 overnights, $0 health, $0 childcare.

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $1,270
- **P1 Share (62.50%)**: $793.75
- **P2 Share (37.50%)**: $476.25
- **SSR Adjustment**: $0.00
- **Healthcare Share**: $0.00
- **Childcare Share**: $0.00
- **Final Transfer Payment**: **$793.75**
- **Direction**: Parent 1 pays Parent 2

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Result**: NOT APPLICABLE
- **Reason**: Overnights less than 135 (Residential credit threshold).

---

## Test 2
- **Inputs**: P1 net $5,000, P2 net $3,000, 2 children, 0 overnights, $0 health, $0 childcare.

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $1,920
- **P1 Share (62.50%)**: $1,200.00
- **P2 Share (37.50%)**: $720.00
- **SSR Adjustment**: $0.00
- **Healthcare Share**: $0.00
- **Childcare Share**: $0.00
- **Final Transfer Payment**: **$1,200.00**
- **Direction**: Parent 1 pays Parent 2

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Result**: NOT APPLICABLE
- **Reason**: Overnights less than 135.

---

## Test 3
- **Inputs**: P1 net $5,000, P2 net $3,000, 1 child, 182 overnights, $0 health, $0 childcare.

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $1,270
- **P1 Share (62.50%)**: $793.75
- **P2 Share (37.50%)**: $476.25
- **SSR Adjustment**: $0.00
- **Parenting Adjustment (Tier: Substantial Shared Time)**: -$132.32
- **Final Transfer Payment**: **$661.43**
- **Direction**: Parent 1 pays Parent 2

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Basic Obligation**: $1,270
- **P1 Share**: 62.50%
- **P2 Share**: 37.50%
- **Credit Applied**: Yes (Offset Method)
- **Final Transfer Payment**: **$160.49**
- **Direction**: Parent 1 pays Parent 2

---

## Test 4
- **Inputs**: P1 net $5,000, P2 net $3,000, 1 child, 0 overnights, $200 health (P1 paid), $400 childcare (P1 paid).

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $1,270
- **P1 Share (62.50%)**: $793.75
- **P2 Share (37.50%)**: $476.25
- **SSR Adjustment**: $0.00
- **Healthcare Adjustment**: -$75.00 (P2's share of P1's payment)
- **Childcare Adjustment**: -$150.00 (P2's share of P1's payment)
- **Final Transfer Payment**: **$568.75**
- **Direction**: Parent 1 pays Parent 2
- *Note: In the engine, P1's transfer payment is reduced because they already paid P2's proportional share of the expenses directly to providers.*

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Result**: NOT APPLICABLE
- **Reason**: Overnights less than 135.

---

## Test 5
- **Inputs**: P1 net $15,000, P2 net $8,000, 3 children, 0 overnights, $0 health, $0 childcare.

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $4,956
- **P1 Share (65.22%)**: $3,232.17
- **P2 Share (34.78%)**: $1,723.83
- **SSR Adjustment**: $0.00
- **Final Transfer Payment**: **$3,232.17**
- **Direction**: Parent 1 pays Parent 2

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Result**: NOT APPLICABLE
- **Reason**: Overnights less than 135.

---

## Test 6
- **Inputs**: P1 net $1,500, P2 net $700, 1 child, 0 overnights, $0 health, $0 childcare.

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $477
- **P1 Share (68.18%)**: $325.23
- **P2 Share (31.82%)**: $151.77
- **SSR Applied**: **Yes** (P1 net $1,500 < $2,394 Reserve)
- **SSR Adjustment**: -$275.23 (Reduces P1 share to minimum floor)
- **Final Transfer Payment**: **$50.00**
- **Direction**: Parent 1 pays Parent 2

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Result**: NOT APPLICABLE
- **Reason**: Overnights less than 135.

---

## Test 7
- **Inputs**: P1 net $25,000, P2 net $25,000, 1 child, 0 overnights, $0 health, $0 childcare.

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $3,916 (At Table Maximum of $50,000)
- **P1 Share (50.00%)**: $1,958.00
- **P2 Share (50.00%)**: $1,958.00
- **SSR Adjustment**: $0.00
- **Final Transfer Payment**: **$1,958.00**
- **Direction**: Parent 1 pays Parent 2

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Result**: NOT APPLICABLE
- **Reason**: Overnights less than 135.

---

## Test 8
- **Inputs**: P1 net $5,000, P2 net $3,000, 1 child, 146 overnights, $150 health (P1 paid), $300 childcare (P1 paid).

### Standard Calculator (`calculateChildSupport` in `utils/calculatorEngine.ts`)
- **Basic Obligation**: $1,270
- **P1 Share (62.50%)**: $793.75
- **P2 Share (37.50%)**: $476.25
- **SSR Adjustment**: $0.00
- **Healthcare Adjustment**: -$56.25 (P2 share of P1 payment)
- **Childcare Adjustment**: -$112.50 (P2 share of P1 payment)
- **Parenting Adjustment (Tier: Substantial Shared Time)**: -$132.32
- **Final Transfer Payment**: **$492.68**
- **Direction**: Parent 1 pays Parent 2

### Joint Custody Calculator (`JointCustodyClient.tsx`)
- **Basic Obligation**: $1,270
- **P1 Share**: 62.50%
- **P2 Share**: 37.50%
- **Credit Applied**: Yes (Offset Method)
- **Final Transfer Payment**: **$473.25**
- **Direction**: Parent 1 pays Parent 2 (Result includes P1 share of childcare)
