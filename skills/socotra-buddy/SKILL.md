---
name: socotra-buddy
description: Socotra platform expert with two knowledge sources: a bundled mirror of docs.socotra.com (corpus) and a curated config reference (schemas, workflows, rules). Use for any Socotra question — configuration work, Java plugin review, API reference, compliance checks, or multi-step planning. Trigger whenever the user asks about Socotra products, coverages, exposures, config structure, plugin development, or platform behavior.
---

# Socotra Buddy

Two knowledge sources are bundled in this plugin:

| Source | Path | Best for |
|--------|------|----------|
| **Config reference** | `${CLAUDE_PLUGIN_ROOT}/reference/` | Config structure, field types, quantifiers, workflows, critical rules — handcrafted and actionable |
| **Corpus** | `${CLAUDE_PLUGIN_ROOT}/corpus/` | Official docs backing, API specs, platform behavior, anything not in the config reference |

**Lookup priority:** For configuration questions, check `reference/` first — it's faster and more specific. Cross-reference corpus for official justification or when reference doesn't cover it. For Java plugins or API questions, go straight to corpus.

**Never** use or cite `ccdocs.socotra.com` (EOL). Do not browse the web when this plugin has the answer.

> **Path note:** If `${CLAUDE_PLUGIN_ROOT}` is not resolving, locate the corpus with: `find ~/.claude/plugins -path "*/socotra-buddy/corpus/manifest.json" 2>/dev/null`

---

## Config reference index

Handcrafted schemas and rules for each config section. Read the relevant file before making or reviewing any config change.

| Component | Reference file |
|-----------|---------------|
| Accounts | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/accounts.md` |
| Auto Renewal Plans | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/auto-renewal-plans.md` |
| Automations | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/automations.md` |
| Bootstrap | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/bootstrap.md` |
| Charges | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/charges.md` |
| Coverage Terms | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/coverage-terms.md` |
| Coverages | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/coverages.md` |
| Delinquency Plans | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/delinquency-plans.md` |
| Disbursements | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/disbursements.md` |
| Documents | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/documents.md` |
| Exposure Groups | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/exposure-groups.md` |
| Exposures | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/exposures.md` |
| Installment Plans | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/installment-plans.md` |
| Numbering Plans | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/numbering-plans.md` |
| Payments | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/payments.md` |
| Policy Lines | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/policy-lines.md` |
| Products | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/products.md` |
| Settings | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/settings.md` |
| Tables | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/tables.md` |
| Work Management | `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/work-management.md` |
| Data types | `${CLAUDE_PLUGIN_ROOT}/reference/data-types.md` |
| Quantifiers | `${CLAUDE_PLUGIN_ROOT}/reference/quantifiers.md` |
| Validation checklist | `${CLAUDE_PLUGIN_ROOT}/reference/validation-checklist.md` |

---

## Corpus layout

| Path | Contents |
|------|----------|
| `${CLAUDE_PLUGIN_ROOT}/corpus/manifest.json` | Index: `resources[]` with `id`, `url`, `title`, `derived_relpath`, `summary_relpath`, `sha256` |
| `${CLAUDE_PLUGIN_ROOT}/corpus/resources/derived/` | AI-ready Markdown from docs.socotra.com — primary corpus source |
| `${CLAUDE_PLUGIN_ROOT}/corpus/summaries/` | Per-page outline + excerpt — use as a fast hint, confirm in `derived/` |

> **Raw HTML not included.** Search `derived/` first — it covers the vast majority of content.

Paths in `manifest.json` are relative to the corpus root. Resolve as `${CLAUDE_PLUGIN_ROOT}/corpus/` + `derived_relpath`.

**Searching the corpus:**
1. Grep `manifest.json` for matching `title` or `url` keywords
2. Grep `resources/derived/` for symbols, field names, or phrases
3. Open the matching `derived/` file for full content
4. Use `summaries/` as a hint only; confirm critical facts in `derived/`

---

## Working with configurations

This plugin assumes the user has a **folder-based config** pulled from a deployed tenant.

### Config folder structure

```
socotra-config/
├── config.json                    # Global configuration settings
├── accounts/
├── automations/
├── bootstrap/                     # Resource files (tables, docs, secrets)
├── autoRenewalPlans/
├── charges/
├── coverageTerms/                 # Coverage term definitions (limits, deductibles)
├── coverages/
├── dataTypes/
├── delinquencyPlans/
├── disbursements/
├── documents/
├── exposureGroups/
├── exposures/
├── installmentPlans/
├── numberingPlans/
├── payments/
├── policyLines/
├── products/
├── tables/                        # Rating/lookup tables
├── transactionTypes/
└── workManagement/
    ├── qualifications/
    ├── tasks/
    └── userAssociationRoles/
```

**Key insight:** Folder name = entity name. Each folder contains a `config.json` with the entity's properties.

### Change workflow

Before ANY change:
1. List the directories to see what entities exist
2. Read the relevant reference file for that component type (see Config reference index above)
3. Identify all files that need editing and what references them

| Task | Files to edit |
|------|---------------|
| Add a coverage | Create `coverages/NewCoverage/config.json` + update parent's `contents` |
| Add a field | Edit the entity's `config.json`, add to `data` section |
| Add a coverage term | Create `coverageTerms/NewTerm/config.json` + update coverage's `coverageTerms` |
| Change options | Edit the entity's `config.json` |
| Make optional | Change quantifier in parent's contents (e.g., `"Foo"` → `"Foo?"`) |

Present a clear plan, wait for approval, then edit only the necessary files and update all cross-file references.

After any removal, verify all `contents`, `coverageTerms`, and `charges` arrays still reference existing entities.

### Validate after changes

```bash
./gradlew validateConfig
```

Always run after making changes to catch schema or reference errors before deployment.

---

## Common operations

### Adding a coverage

1. Create `coverages/NewCoverage/config.json`:
```json
{
  "displayName": "New Coverage",
  "charges": ["Premium"],
  "abstract": false
}
```
2. Update the parent (product, policy line, or exposure) `contents`:
```json
"contents": ["ExistingCoverage!", "NewCoverage?"]
```

### Adding a field

Edit the entity's `config.json`, add to the `data` section:
```json
{
  "displayName": "...",
  "data": {
    "newField": {
      "displayName": "New Field",
      "type": "decimal",
      "min": "0",
      "max": "100"
    }
  },
  "abstract": false
}
```

### Adding a coverage term

1. Create `coverageTerms/NewDeductible/config.json`:
```json
{
  "type": "deductible",
  "displayName": "New Deductible",
  "options": {
    "*standard": { "displayName": "$500", "value": 500 },
    "high": { "displayName": "$1000", "value": 1000 }
  }
}
```
2. Reference it from the coverage or product:
```json
"coverageTerms": ["ExistingTerm!", "NewDeductible?"]
```

### Changing cardinality

| Change | Before | After |
|--------|--------|-------|
| Required → Optional | `"Collision"` | `"Collision?"` |
| Optional → Required | `"Liability?"` | `"Liability"` |
| Optional → Auto-created | `"Basic?"` | `"Basic!"` |
| Allow multiple | `"Driver"` | `"Driver+"` or `"Driver*"` |

---

## Critical config rules

### Use `decimal` for ALL numeric fields
```json
// WRONG
"vehicleYear": { "type": "integer", "min": "1900", "max": "2030" }

// CORRECT
"vehicleYear": { "type": "decimal", "min": "1900", "max": "2030" }
```

### Min/max must be strings
```json
"min": "1",    // correct
"max": "180",  // correct
"min": 1,      // WRONG
```

### All entities need `abstract: false`
```json
{ "displayName": "...", "abstract": false }
```

### Default options for coverageTerms use `*` prefix
```json
"options": {
  "low": { "displayName": "$250", "value": 250 },
  "*standard": { "displayName": "$500", "value": 500 },
  "high": { "displayName": "$1000", "value": 1000 }
}
```

### Platform-managed fields — never create these as custom fields
- **Dates:** policyStartDate, policyEndDate, effectiveDate, expirationDate
- **Identifiers:** policyNumber, quoteNumber, policyId
- **Status:** status, state, cancellationDate
- **Audit:** createdAt, updatedAt, createdBy, updatedBy
- **Financial:** totalPremium, writtenPremium, balance

---

## Data field types

| Type | Description | Constraints |
|------|-------------|-------------|
| `string` | Text values | `minLength`, `maxLength`, `options` |
| `decimal` | All numeric values | `min`, `max`, `precision` |
| `date` | Date values | `min`, `max` (ISO format) |
| `boolean` | True/false | None |

Make a field optional by adding `?` to the type: `"type": "string?"`

---

## Quantifiers

| Suffix | Meaning | Example |
|--------|---------|---------|
| (none) | Exactly one, required | `"Liability"` |
| `!` | One, auto-created | `"BasicCoverage!"` |
| `?` | Zero or one, optional | `"Collision?"` |
| `*` | Zero or more | `"AdditionalDrivers*"` |
| `+` | One or more, required | `"Vehicle+"` |

Auto-created (`!`) elements must have no required fields or coverage terms without defaults.

---

## Java plugin review

When writing or reviewing Enterprise Core Java plugins:

- Respect platform APIs and lifecycle; validate inputs; handle failures and nulls without leaking sensitive data in logs
- Align with documented hook points, job phases, and threading expectations — verify in corpus
- Treat plugin changes like production code: readability, tests where appropriate, explicit compatibility notes
- Confirm behavior against corpus docs for the relevant classes and integration surface before calling work done

---

## Configuration compliance

When evaluating a Socotra product configuration against the official docs:

- Tie every requirement to corpus `derived/` content and cite the `manifest.json` URL — no unsupported assertions
- Named references (products, perils, coverages, exposures, documents, charges, transaction types, locales) must line up across the config; surface orphans, wrong product/version, env drift
- Flag configs that validate but contradict documented behavior or underwriting intent as mirrored in the corpus
- When recommending edits, list dependent config or env changes for a coherent deployment

---

## Corpus edge cases

- **Large OpenAPI JSON:** `derived/` has overview + path subset only; full spec requires re-ingest locally
- **Static `.js` files:** Derived file is a Markdown wrapper; actual behavior is in vendor scripts
- **Stale corpus:** Check `fetched_at` timestamps in `manifest.json` to gauge how current the snapshot is

---

## Quick reference

**Config reference:**
- Component schemas → `${CLAUDE_PLUGIN_ROOT}/reference/config-sections/<component>.md`
- Data types → `${CLAUDE_PLUGIN_ROOT}/reference/data-types.md`
- Quantifiers → `${CLAUDE_PLUGIN_ROOT}/reference/quantifiers.md`
- Validation checklist → `${CLAUDE_PLUGIN_ROOT}/reference/validation-checklist.md`

**Corpus:**
- Index → `${CLAUDE_PLUGIN_ROOT}/corpus/manifest.json`
- Grep-friendly text → `${CLAUDE_PLUGIN_ROOT}/corpus/resources/derived/`
- Summaries (hints only) → `${CLAUDE_PLUGIN_ROOT}/corpus/summaries/`

**Forbidden:** `ccdocs.socotra.com`
