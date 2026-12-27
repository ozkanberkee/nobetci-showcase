# Four-minute guided demo

Use a synthetic order example. Show real, sanitized outputs only. Italic directions are for the presenter. Allow short pauses for each selection.

### 0:00–0:30 | The decision
*Frame a demo order and its two status fields.*

Imagine you are deciding whether to release a change to order processing. This customer has paid in full, but only part of the order has shipped. What should the operations team see? I built Nöbetçi to connect questions like that to test evidence a product owner can review.

### 0:30–1:00 | Analysis
*Select the sales scope and show a safe summary of the extracted rules.*

I start with a focused area of the application. The analysis looks for actions, states and rules that relate them. The knowledge base gives each expectation a place we can refer back to. If the implementation and the product description disagree, I want to surface that question before generating tests.

### 1:00–1:40 | Plan and challenge
*Show the proposed cases, the reviewer summary and the decision in sequence.*

The planner can propose two examples. Both orders are paid, but only one is fully shipped. Now a separate AI reviewer examines the plan without the author's conversation. I want it to ask whether the check would actually catch an early completion. A successful payment response alone would miss it. I review the expected order state with the owner, resolve any disagreement and approve the plan when the examples express the intended rule.

### 1:40–2:10 | Generation
*Show generated scenario names and counts. Keep editors closed.*

The approved plan becomes readable scenarios with executable Playwright steps. The automation lives in a separate test workspace. Here I check that the cases still describe the distinction we approved. I also want separate data for each example so that completing one order cannot change the outcome of the other.

### 2:10–2:45 | CI
*Start a configured demo job. Cut to a labeled completed run of the same revision.*

Before interpreting a result, I check whether the environment was ready. If a dependency was unavailable, the team needs to know that testing was blocked. Once the checks run, I look at the selected scope and the outcome together. A passing suite only answers the questions we actually ran.

### 2:45–3:20 | Failure classification
*Select a genuine failed demo case and show the sanitized category.*

A failed check starts an investigation. Did the test find the right order? Was the shipment really partial? Did the application report completion? If the setup was wrong, I correct the test. If the observed state conflicts with the agreed rule, I preserve the assertion and bring the evidence to product review.

### 3:20–4:00 | Coverage and close
*Open rule coverage, pause on a gap and finish on the public results table.*

On the board I look for rules without scenarios, then check the outcomes of the linked tests. Those are different questions. For example, we might cover payment and still need a decision about cancellation. Across the Bagisto and Twenty CRM pilots, I filed twenty-three reports. Seventeen have linked upstream fixes. The remaining six are useful too. They show where product decisions or better observation changed how I interpreted a result.
