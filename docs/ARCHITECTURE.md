# Responsibilities and boundaries

![System overview](../architecture/system-overview.svg)

| Responsibility | Output for the next decision |
| --- | --- |
| Coordinator | Selects the project or change scope, assigns work and resumes paused reviews |
| Repository analyst | Builds a knowledge base of rules and unresolved contradictions |
| Test planner | Proposes examples, test layer and expected state |
| Independent reviewer | Challenges gaps and unsupported assertions without the planner's conversation |
| Automation author | Converts approved examples into executable scenarios and steps |
| Failure analyst | Separates automation issues from behavior requiring investigation |
| Reporting tools | Connect scenario references to rules and display execution outcomes |

The target repository is read-only in this workflow. Test assets and reports live in a separate workspace. The reviewer returns findings to the planner. Human approval is the default. An optional CI policy can handle eligible plan decisions.

Coverage compares the rule inventory with scenario links. It can be computed independently of execution. The diagram shows review order.

```mermaid
flowchart LR
  A[Planner] --> B[Independent review]
  B -->|Gaps| A
  B -->|Ready| C[Human decision]
  C -->|Revise| A
  C -->|Approve| D[Test generation]
```
