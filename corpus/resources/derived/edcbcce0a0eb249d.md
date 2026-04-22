# JSON (large)

This file is large (225309 characters). Verbatim content is in `resources/raw/`.

## Preview (truncated)

```json
{
  "info": {
    "_postman_id": "2706a86e-7f44-4e7b-b618-23321f45b3e1",
    "name": "Socotra Sample Collection",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
    "_exporter_id": "36395988",
    "_collection_link": "https://socotra.postman.co/workspace/Socotra-EC-Getting-Started-Guid~d145f2ef-c6ea-4d3a-9b8e-b6e2b1b45d51/collection/36395988-2706a86e-7f44-4e7b-b618-23321f45b3e1?action=share&source=collection_link&creator=36395988"
  },
  "item": [
    {
      "name": "Auth",
      "item": [
        {
          "name": "Roles",
          "item": [
            {
              "name": "Create Role",
              "event": [
                {
                  "listen": "test",
                  "script": {
                    "exec": [
                      ""
                    ],
                    "type": "text/javascript",
                    "packages": {}
                  }
                }
              ],
              "request": {
                "method": "POST",
                "header": [
                  {
                    "key": "Content-Type",
                    "value": "application/json",
                    "type": "default"
                  }
                ],
                "body": {
                  "mode": "raw",
                  "raw": "{\n    \"name\": \"Resources\",\n    \"permissions\": [\n        \"resources.*\"\n    ],\n    \"description\": \"Example description\"\n}"
                },
                "url": {
                  "raw": "{{url_api}}/auth/roles",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "roles"
                  ]
                }
              },
              "response": []
            },
            {
              "name": "List Roles",
              "request": {
                "method": "GET",
                "header": [],
                "url": {
                  "raw": "{{url_api}}/auth/roles/list",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "roles",
                    "list"
                  ]
                }
              },
              "response": []
            },
            {
              "name": "List Role Permissions",
              "protocolProfileBehavior": {
                "disableBodyPruning": true
              },
              "request": {
                "method": "GET",
                "header": [],
                "body": {
                  "mode": "raw",
                  "raw": ""
                },
                "url": {
                  "raw": "{{url_api}}/auth/roles/permissions",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "roles",
                    "permissions"
                  ]
                }
              },
              "response": []
            },
            {
              "name": "Update Role",
              "request": {
                "method": "PATCH",
                "header": [],
                "body": {
                  "mode": "raw",
                  "raw": "{\n    \"addPermissions\": [\n            \n    ],\n    \"removePermissions\": [\n        \"resources.*\"\n    ],\n    \"version\": 0\n}",
                  "options": {
                    "raw": {
                      "language": "json"
                    }
                  }
                },
                "url": {
                  "raw": "{{url_api}}/auth/roles/:roleLocator",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "roles",
                    ":roleLocator"
                  ],
                  "variable": [
                    {
                      "key": "roleLocator",
                      "value": "{{roleLocator}}"
                    }
                  ]
                }
              },
              "response": []
            },
            {
              "name": "Delete Role",
              "request": {
                "method": "DELETE",
                "header": [],
                "url": {
                  "raw": "{{url_api}}/auth/roles/:roleLocator",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "roles",
                    ":roleLocator"
                  ],
                  "variable": [
                    {
                      "key": "roleLocator",
                      "value": "{{roleLocator}}"
                    }
                  ]
                }
              },
              "response": []
            }
          ]
        },
        {
          "name": "Tenants",
          "item": [
            {
              "name": "Describe Tenant",
              "request": {
                "method": "GET",
                "header": [],
                "url": {
                  "raw": "{{url_api}}/auth/tenants/:tenantLocator",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "tenants",
                    ":tenantLocator"
                  ],
                  "variable": [
                    {
                      "key": "tenantLocator",
                      "value": "{{tenantLocator}}"
                    }
                  ]
                }
              },
              "response": []
            },
            {
              "name": "List Tenants",
              "event": [
                {
                  "listen": "test",
                  "script": {
                    "exec": [
                      ""
                    ],
                    "type": "text/javascript",
                    "packages": {}
                  }
                }
              ],
              "request": {
                "method": "GET",
                "header": [],
                "url": {
                  "raw": "{{url_api}}/auth/tenants/list",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "tenants",
                    "list"
                  ]
                }
              },
              "response": []
            },
            {
              "name": "Retire Tenant",
              "request": {
                "method": "PATCH",
                "header": [],
                "url": {
                  "raw": "{{url_api}}/auth/tenants/:tenantLocator/retire",
                  "host": [
                    "{{url_api}}"
                  ],
                  "path": [
                    "auth",
                    "tenants",
                    ":tenantLocator",
                    "retire"
                  ],
                  "variable": [
                    {
                      "key": "tenantLocator",
                      "value": "{{tenantLocator}}"
                    }
                  ]
                }
              },
              "response": []
            },
            {
              "name": "Update Tenant",
              "event": [
                {
                  "listen": "test",
                  "script": {
                    "exec": [
                      ""
                    ],
                    "type": "text/javascript",
                    "packages": {}
                  }
                },
                {
                  "listen": "prerequest",
                  "script": {
                    "packages": {},
                    "type": "text/javascript"
                  }
                }
              ],
              "request": {
                "
```

_Preview truncated. Do not treat the preview as complete._

_Source: `https://docs.socotra.com/_downloads/068ee666d2474e4a3f9e4bd5980cc4e5/Socotra-Sample-Collection.postman_collection.json`_
