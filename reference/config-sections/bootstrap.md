# Bootstrap Configuration

**Location**: `bootstrap/resources/`

Deploy resource files (tables, documents, secrets) automatically during tenant creation.

## Overview

Bootstrap is an **optional** component that allows including resource instance files and resource group definitions within a tenant configuration. These are automatically deployed as part of tenant creation.

> **Important:** The bootstrap directory only applies on tenant creation. It is ignored for subsequent redeployments.

## Directory Structure

```
bootstrap/
└── resources/
    ├── config.json
    └── resourceFiles/
        ├── tables/                      # .csv files only
        ├── constraintTables/            # .csv files only
        ├── documentTemplates/           # .liquid or .velocity/.vm files only
        ├── documentTemplatesSnippets/   # .liquid or .velocity/.vm files only
        ├── staticDocuments/             # .pdf or .html files only
        ├── customFonts/                 # .ttf or .otf files only
        └── secrets/
            └── config.json
```

## config.json Structure

```json
{
  "resourceInstances": {
    "ResourceFileName": {
      "staticName": "ConfigResourceName"
    }
  },
  "resourceGroups": {
    "groupName": {
      "selectionStartTime": "1970-01-01T00:00:00Z",
      "resourceNames": ["ResourceFileName"]
    }
  }
}
```

## Properties Reference

### resourceInstances

| Property | Type | Description |
|----------|------|-------------|
| `staticName` | string | Name of the resource as defined in main config (e.g., table name) |

### resourceGroups

| Property | Type | Description |
|----------|------|-------------|
| `selectionStartTime` | string | ISO timestamp when this group becomes active |
| `resourceNames` | array | List of resource instance names to include in this group |

## File Types by Directory

| Directory | Allowed Extensions | Config Reference |
|-----------|-------------------|------------------|
| `tables/` | `.csv` | `tables/` folder definitions |
| `constraintTables/` | `.csv` | `constraintTables/` folder definitions |
| `documentTemplates/` | `.liquid`, `.velocity`, `.vm` | `documents/` folder definitions |
| `documentTemplatesSnippets/` | `.liquid`, `.velocity`, `.vm` | `templateSnippets/` folder definitions |
| `staticDocuments/` | `.pdf`, `.html` | Static document definitions |
| `customFonts/` | `.ttf`, `.otf` | Custom font files |
| `secrets/` | `config.json` | Secret definitions |

## Validation Rules

Bootstrap is triggered only if:

1. The `bootstrap` directory is present in the config
2. At least one valid ResourceInstanceRef in `config.json` has a matching file in `resourceFiles/`
3. File type and directory align with the main config resource declaration
4. All names in `resourceInstances` are unique
5. All names in `resourceGroups` are unique
6. All `staticName` values correspond to valid resource declarations in main config
7. All names in `resourceGroups.resourceNames` are declared in `resourceInstances`

## Example

### Directory Structure

```
bootstrap/
└── resources/
    ├── config.json
    └── resourceFiles/
        ├── tables/
        │   ├── BaseRate.csv
        │   └── TerritoryFactors.csv
        └── documentTemplates/
            └── PolicyDeclarations.liquid
```

### config.json

```json
{
  "resourceInstances": {
    "BaseRate": {
      "staticName": "BaseRate"
    },
    "TerritoryFactors": {
      "staticName": "TerritoryFactors"
    },
    "PolicyDeclarations": {
      "staticName": "PolicyDeclarations"
    }
  },
  "resourceGroups": {
    "initial": {
      "selectionStartTime": "1970-01-01T00:00:00Z",
      "resourceNames": [
        "BaseRate",
        "TerritoryFactors",
        "PolicyDeclarations"
      ]
    }
  }
}
```

### Matching Main Config

For the bootstrap to work, you need corresponding definitions in your main config:

**tables/BaseRate/config.json:**
```json
{
  "selectionTimeBasis": "termStartTime",
  "columns": {
    "tier": { "dataType": "string", "isKey": true },
    "baseRate": { "dataType": "decimal", "isKey": false }
  }
}
```

**tables/TerritoryFactors/config.json:**
```json
{
  "selectionTimeBasis": "termStartTime",
  "columns": {
    "territory": { "dataType": "string", "isKey": true },
    "factor": { "dataType": "decimal", "isKey": false }
  }
}
```

## Common Use Cases

1. **Pre-populate rating tables** - Include CSV data for tables defined in config
2. **Deploy document templates** - Include Liquid/Velocity templates for documents
3. **Set up initial resource groups** - Group resources with a selection start time

## Notes

- The file name in `resourceFiles/` (without extension) becomes the resource instance name
- The `staticName` must match a resource defined in the main configuration folders
- Resource groups allow versioning of resources with different effective dates
