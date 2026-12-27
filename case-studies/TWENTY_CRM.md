# Twenty CRM · When is a failure a defect?

## Project Context
CRM users rely on permissions, records and background workflows. A response immediately after a change can give an incomplete picture of the final state.

## Testing Scope
Role management, record lifecycle, workflow events, REST validation and file handling.

## Approach
Compare the requested action with the persisted outcome and the API response. For delayed work, check when the observation was taken and how the result was retrieved.

## Findings
In #32713, an invalid list limit surfaced a database error. The upstream change rejects the input. In #32708, upstream found the copied steps and trigger. That challenged the way the test identified the copy.

## Verified Results
17 reports. Eleven have merged closing PRs. Six have other dispositions, including two marked completed without a fix counted here. [Counting rules](../docs/RESULTS.md)

## Business Value
The team can separate API contract changes from tests that need a better observation window or a corrected expectation.

## Public Evidence Links

| Report | Observation | Upstream fix or reason excluded |
| --- | --- | --- |
| [#32365](https://github.com/twentyhq/twenty/issues/32365) | Blank role label | [Merged #32759](https://github.com/twentyhq/twenty/pull/32759) |
| [#32366](https://github.com/twentyhq/twenty/issues/32366) | Self-removal of role management | Recovery by admin considered sufficient |
| [#32367](https://github.com/twentyhq/twenty/issues/32367) | Permission points to another object's field | [Merged #32756](https://github.com/twentyhq/twenty/pull/32756) |
| [#32368](https://github.com/twentyhq/twenty/issues/32368) | Unknown member returns server error | [Merged #32999](https://github.com/twentyhq/twenty/pull/32999) |
| [#32704](https://github.com/twentyhq/twenty/issues/32704) | Workflow triggers itself | Repeat triggers can be intentional |
| [#32705](https://github.com/twentyhq/twenty/issues/32705) | Restore event missing | [Merged #32838](https://github.com/twentyhq/twenty/pull/32838) |
| [#32706](https://github.com/twentyhq/twenty/issues/32706) | Permanent deletion event unavailable | [Merged #32836](https://github.com/twentyhq/twenty/pull/32836) |
| [#32707](https://github.com/twentyhq/twenty/issues/32707) | Invalid schedule and activation state | Additional validation declined |
| [#32708](https://github.com/twentyhq/twenty/issues/32708) | Duplicate appears empty | Upstream reproduced a successful copy |
| [#32709](https://github.com/twentyhq/twenty/issues/32709) | Cannot rename a run | [Merged #32835](https://github.com/twentyhq/twenty/pull/32835) |
| [#32710](https://github.com/twentyhq/twenty/issues/32710) | Run fails immediately after creation | [Merged #32898](https://github.com/twentyhq/twenty/pull/32898) |
| [#32711](https://github.com/twentyhq/twenty/issues/32711) | Delayed run appears stuck | Scheduled cleanup explained |
| [#32712](https://github.com/twentyhq/twenty/issues/32712) | Updates to trashed records | Allowed behavior |
| [#32713](https://github.com/twentyhq/twenty/issues/32713) | Decimal page limit exposes database error | [Merged #32755](https://github.com/twentyhq/twenty/pull/32755) |
| [#32714](https://github.com/twentyhq/twenty/issues/32714) | Upload to incompatible field | [Merged #32998](https://github.com/twentyhq/twenty/pull/32998) |
| [#32715](https://github.com/twentyhq/twenty/issues/32715) | Invalid filename reported as access denial | [Merged #32758](https://github.com/twentyhq/twenty/pull/32758) |
| [#32716](https://github.com/twentyhq/twenty/issues/32716) | Duplicate file loses distinct labels | [Merged #32910](https://github.com/twentyhq/twenty/pull/32910) |

## Limitations
The six exclusions are separate product and test decisions. They do not constitute a measured false-positive rate. No production impact or independent post-fix pass is claimed.
