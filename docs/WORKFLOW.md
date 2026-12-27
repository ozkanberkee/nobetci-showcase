# Follow one rule through the workflow

Illustrative walkthrough inspired by [Bagisto](../case-studies/BAGISTO.md). This example describes the decisions a team can make.

1. **Scope.** Select the relationship between invoicing and shipment.
2. **Extract.** Record payment and fulfillment as separate dimensions. Ask the owner when completion is allowed.
3. **Plan.** Compare a partially shipped order with a fully shipped control.
4. **Review.** Challenge a plan that checks only payment success. Require an observable order state and obtain approval.
5. **Generate.** Produce readable scenarios and executable steps with independent test data.
6. **Execute.** Check environment readiness before running the selected tests. Keep blocked runs separate.
7. **Investigate.** If an order closes early, verify the shipment setup and actual state before filing a report.
8. **Report.** Inspect the rule link and test result separately. Ask whether cancellation after partial shipment also needs coverage.
