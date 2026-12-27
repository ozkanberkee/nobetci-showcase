# Bagisto · When is an order complete?

## Project Context
In an e-commerce back office, payment and fulfillment progress independently. An order can be paid while goods are still outstanding.

## Testing Scope
Sales administration, order status, invoice transitions, reorder controls and concurrent checkout.

## Approach
Vary shipment and payment independently. Check the resulting order state after payment. For concurrent operations, check that separate purchases receive distinct identifiers.

## Findings
In #11633, paying the invoice moved a partially shipped order to completed. The regression question is whether outstanding shipment work remains visible after payment.

## Verified Results
6 reports. All six carry the upstream Bug Fixed label and link to five closing commits and one merged PR. [Counting rules](../docs/RESULTS.md)

## Business Value
A product owner can turn the split-shipment example into a release criterion shared by finance and fulfillment.

## Public Evidence Links

| Report | Observation | Upstream fix or reason excluded |
| --- | --- | --- |
| [#11627](https://github.com/bagisto/bagisto/issues/11627) | Untranslated payment status | [Merged #11630](https://github.com/bagisto/bagisto/pull/11630) |
| [#11628](https://github.com/bagisto/bagisto/issues/11628) | Concurrent checkout and duplicate order numbers | [Closing commit](https://github.com/bagisto/bagisto/commit/ae1c7a6a7e66f813839daa9a4e7aeb88e250f9d2) |
| [#11632](https://github.com/bagisto/bagisto/issues/11632) | Paid invoice returned to pending | [Closing commit](https://github.com/bagisto/bagisto/commit/280d57d636a707280c7896c109e65135b8fc2dbb) |
| [#11633](https://github.com/bagisto/bagisto/issues/11633) | Partial shipment marked complete after payment | [Closing commit](https://github.com/bagisto/bagisto/commit/12428f04a893f43167fa5cfaf0a764cf0bd6de16) |
| [#11634](https://github.com/bagisto/bagisto/issues/11634) | Admin reorder setting bypassed | [Closing commit](https://github.com/bagisto/bagisto/commit/17cb728f00efbea92f291d6bcebbfd690de8a3f7) |
| [#11652](https://github.com/bagisto/bagisto/issues/11652) | Cancellation failure under concurrent checkout | [Closing commit](https://github.com/bagisto/bagisto/commit/44c1e63a51c270e19e634fdd16c756398f0df73d) |

## Limitations
The closing changes do not establish behavior on every database or release. No production impact or independent post-fix pass is claimed.
