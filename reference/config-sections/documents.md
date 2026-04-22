# Documents Configuration

**Location**: `documents/[DocumentName]/config.json`

Define document templates and generation settings.

## Basic Structure

```json
{
  "displayName": "Document Display Name",
  "format": "pdf",
  "rendering": "dynamic",
  "scope": "policy",
  "trigger": "issued"
}
```

## Optional Properties

```json
{
  "selectionTimeBasis": "policyStartTime",
  "pageSize": "letter",
  "portrait": true,
  "customFonts": [],
  "templateSnippets": []
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable document name |
| `format` | string | Output format |
| `rendering` | string | Rendering mode |
| `scope` | string | Document scope |
| `trigger` | string | When to generate |
| `pageSize` | string | Page size |
| `portrait` | boolean | Page orientation |

## Format Options

| Format | Description |
|--------|-------------|
| `pdf` | PDF documents |
| `html` | HTML documents |
| `text` | Plain text |
| `csv` | CSV files |
| `xlsx` | Excel files |

## Rendering Options

| Rendering | Description |
|-----------|-------------|
| `dynamic` | Generated from template |
| `prerendered` | Pre-rendered static document |

## Scope Options

| Scope | Description |
|-------|-------------|
| `transaction` | Transaction-level documents |
| `policy` | Policy-level documents |
| `term` | Term-level documents |
| `segment` | Segment-level documents |
| `invoice` | Invoice documents |

## Trigger Options

| Trigger | Description |
|---------|-------------|
| `validated` | When entity is validated |
| `priced` | When entity is priced |
| `accepted` | When entity is accepted |
| `underwritten` | When entity is underwritten |
| `issued` | When entity is issued |
| `generated` | When invoice is generated |

## Selection Time Basis Options

| Value | Description |
|-------|-------------|
| `policyStartTime` | Evaluate at policy start |
| `termStartTime` | Evaluate at term start |
| `transactionEffectiveTime` | At transaction effective time |
| `currentTime` | At current time |

## Examples

### Policy Document
```json
{
  "displayName": "Policy Document",
  "format": "pdf",
  "rendering": "dynamic",
  "scope": "policy",
  "trigger": "issued",
  "pageSize": "letter",
  "portrait": true
}
```

### Invoice Document
```json
{
  "displayName": "Premium Invoice",
  "format": "pdf",
  "rendering": "dynamic",
  "scope": "invoice",
  "trigger": "generated",
  "pageSize": "letter"
}
```

### Certificate of Insurance
```json
{
  "displayName": "Certificate of Insurance",
  "format": "pdf",
  "rendering": "dynamic",
  "scope": "policy",
  "trigger": "issued",
  "pageSize": "letter",
  "portrait": true
}
```

### Quote Summary
```json
{
  "displayName": "Quote Summary",
  "format": "pdf",
  "rendering": "dynamic",
  "scope": "transaction",
  "trigger": "priced"
}
```

### Declarations Page
```json
{
  "displayName": "Declarations Page",
  "format": "pdf",
  "rendering": "dynamic",
  "scope": "term",
  "trigger": "issued",
  "selectionTimeBasis": "termStartTime"
}
```

## Bootstrap Deployment

Document templates can be deployed automatically during tenant creation using the bootstrap directory.

Place template files in `bootstrap/resources/resourceFiles/documentTemplates/` (.liquid or .velocity/.vm files) and configure in `bootstrap/resources/config.json`.

For template snippets, use `bootstrap/resources/resourceFiles/documentTemplatesSnippets/`.

For static documents, use `bootstrap/resources/resourceFiles/staticDocuments/` (.pdf or .html files).

See: `./bootstrap.md` for full bootstrap configuration details
