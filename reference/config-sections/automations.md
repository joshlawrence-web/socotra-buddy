# Automations Configuration

> **Beta Feature**: This feature is currently in beta and may be subject to change.

Automations allow you to implement custom business logic, create your own API endpoints, and respond to events within the Socotra platform.

## Folder Structure

```
socotra-config/
├── automations/
│   └── PluginName/
│       └── config.json
└── secrets/
    └── SecretRefName/
        └── config.json
```

Each folder in `automations/` represents a separate automation plugin implementation.

## Configuration Schema

### Basic config.json

```json
{
    "actions": {
        "actionName": {
            "timeout": 3,
            "request": {
                "fieldName": {
                    "displayName": "Field Display Name",
                    "type": "string"
                }
            },
            "response": {
                "result": {
                    "displayName": "Result",
                    "type": "boolean",
                    "defaultValue": "true"
                }
            }
        }
    }
}
```

### With Webhooks Enabled

```json
{
    "enableWebhooks": true,
    "actions": {
        "processData": {
            "timeout": 10,
            "request": { ... },
            "response": { ... }
        }
    }
}
```

> **Note**: Only one automation plugin can have `enableWebhooks: true`.

### With Secrets Reference

```json
{
    "secret": "ExternalServiceSecretName",
    "actions": { ... }
}
```

## Action Properties

| Property | Required | Description |
|----------|----------|-------------|
| `timeout` | Yes | Execution timeout in seconds |
| `request` | No | Request object fields (omit if action takes no input) |
| `response` | No | Response object fields (omit if action returns nothing) |

## Request/Response Field Types

Use the same types as Data Extension Types:

| Type | Description |
|------|-------------|
| `string` | Text values |
| `decimal` | Numeric values |
| `boolean` | True/false |
| `date` | Date values |
| `datetime` | Date and time values |

Each field requires:
- `displayName`: Human-readable name
- `type`: Data type
- `defaultValue` (optional): Default value for response fields

## Secrets Configuration

To use secrets in an automation plugin:

1. Create the secret folder structure:
```
socotra-config/secrets/ExternalService/config.json
```

2. Define the secret schema:
```json
{
    "items": {
        "url": {
            "dataType": "string"
        },
        "apiToken": {
            "dataType": "string"
        },
        "timeOutSeconds": {
            "dataType": "int"
        }
    }
}
```

3. Reference the secret in your automation config:
```json
{
    "secret": "ExternalService",
    "actions": { ... }
}
```

Secret values are set via the Secrets API after deployment.

## Complete Example

### AttachDocument/config.json

```json
{
    "actions": {
        "attachCertificateOfInsurance": {
            "timeout": 3,
            "request": {
                "contactName": {
                    "displayName": "Contact Name",
                    "type": "string"
                },
                "policyNumber": {
                    "displayName": "Policy Number",
                    "type": "string"
                }
            },
            "response": {
                "result": {
                    "displayName": "Result",
                    "type": "boolean",
                    "defaultValue": "true"
                }
            }
        },
        "attachReport": {
            "timeout": 10,
            "request": {
                "reportType": {
                    "displayName": "Report Type",
                    "type": "string"
                },
                "reportName": {
                    "displayName": "Report Name",
                    "type": "string"
                }
            },
            "response": {
                "result": {
                    "displayName": "Result",
                    "type": "boolean",
                    "defaultValue": "true"
                }
            }
        }
    }
}
```

## API Endpoint Pattern

After deployment, actions are accessible at:
```
plugin/{tenantLocator}/automation/{pluginName}/{actionName}
```

Supports both GET and POST requests. GET requires a response object to be defined.
