`POST /risks`

#### Description

Creates a new third-party risk assessment with the specified attributes, such as name and initial status. khalid8

#### Notes and caveats

- `name` is required.
- If `status` is omitted, the assessment is created in the `draft` state. khalid 9

```bash
POST https://api.expent.ai/apis/v2/risks
Content-Type: application/json

{
  "name": "Acme Corp annual review",
  "status": "draft"
}
```
