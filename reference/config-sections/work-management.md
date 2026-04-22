# Work Management Configuration

**Location**: `workManagement/tasks/[Category]/[TaskName]/config.json`

Define task types for work management. Tasks represent discrete work activities that users perform in relation to system entities.

## Basic Structure

```json
{
  "defaultDeadlineDays": 2,
  "blocksUnderwriting": false
}
```

## Folder Structure

Tasks are organized by category:

```
workManagement/
└── tasks/
    ├── underwriting/
    │   └── uwReferral/
    │       └── config.json
    ├── operations/
    │   └── documentReview/
    │       └── config.json
    ├── billing/
    │   └── paymentFollowUp/
    │       └── config.json
    └── customerService/
        └── customerCallback/
            └── config.json
```

The category is the parent folder name, and the task name is the child folder name.

## Properties Reference

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `defaultDeadlineDays` | number | Yes | Days until task deadline (can be decimal, e.g., 1.5) |
| `blocksUnderwriting` | boolean | Yes | If true, creates underwriting block flag on linked quotes/transactions |
| `numberingPlan` | string | No | Reference to a numbering plan for task numbers |
| `numberingString` | string | No | Custom numbering string pattern |

## Common Categories

| Category | Use Case |
|----------|----------|
| `underwriting` | Risk assessment, inspections, referrals |
| `operations` | Document review, policy amendments |
| `billing` | Payment follow-ups, collections |
| `customerService` | Callbacks, inquiries, complaints |
| `claims` | Claim-related tasks |

## Underwriting Blocks

When `blocksUnderwriting: true`:
- An underwriting flag of type `block` is created on linked Quote or Policy Transaction entities
- Completing or cancelling the task automatically clears the flag
- Clearing a flag manually does NOT complete the task

## Task Lifecycle

Tasks can be:
- Created via API or programmatically via plugins
- Assigned to users
- Have deadlines changed
- Have references added/removed
- Be completed or cancelled
- Be linked to underwriting flags

## Task States

| State | Description |
|-------|-------------|
| `active` | Task is open and deadline is in the future |
| `pastDeadline` | Task is open but deadline has passed |
| `completed` | Task has been marked complete |
| `cancelled` | Task has been cancelled |

## Examples

### Underwriting Referral (Blocking)
```json
{
  "defaultDeadlineDays": 2,
  "blocksUnderwriting": true
}
```

### Document Review (Non-Blocking)
```json
{
  "defaultDeadlineDays": 3,
  "blocksUnderwriting": false
}
```

### Urgent Customer Callback
```json
{
  "defaultDeadlineDays": 0.5,
  "blocksUnderwriting": false
}
```

### Inspection Review with Numbering
```json
{
  "defaultDeadlineDays": 5,
  "blocksUnderwriting": true,
  "numberingPlan": "TaskNumberingPlan"
}
```

## Creating Tasks via Underwriting Flags

Tasks can be created as part of underwriting flag creation by including the `taskCreation` property in an `UnderwritingFlagCreateRequest`. This links the task to the flag automatically.

## Task Diaries

Tasks support associated Diaries for tracking notes and communications. Enable `tasks` in your diary reference types configuration.

## Use Cases

| Task Type | Category | Blocks UW | Deadline |
|-----------|----------|-----------|----------|
| UW Referral | underwriting | Yes/No | 1-3 days |
| Property Inspection | underwriting | Yes | 5-7 days |
| Document Verification | operations | No | 2-3 days |
| Payment Follow-up | billing | No | 1 day |
| Customer Callback | customerService | No | 0.5-1 day |
| Claim Investigation | claims | No | 3-5 days |
