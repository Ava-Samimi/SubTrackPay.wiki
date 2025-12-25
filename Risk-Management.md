# Risk Management

SubTrackPay follows a fail-fast, risk-driven development approach. Only domain-specific risks are considered.

---

## Risk 1: Incorrect renewal calculations
- Probability: Medium
- Impact: High
- Mitigation: Strict billing models and validation
- Contingency: Manual correction and recalculation

## Risk 2: User error in manual data entry
- Probability: High
- Impact: Medium
- Mitigation: Input validation and confirmation previews
- Contingency: Editable subscriptions

## Risk 3: Date handling edge cases
- Probability: Medium
- Impact: Medium
- Mitigation: Standard date libraries and edge-case testing

## Risk 4: Local-only scalability limitations
- Probability: Certain
- Impact: Low
- Mitigation: Documented as a design trade-off
