# recommendations.json schema (v1)

```json
{
  "schema_version": 1,
  "generated_at": "ISO 8601 timestamp with timezone",
  "device": { "name": "Orange Pi Zero 2", "ram_mb": 1024, "arch": "arm64" },
  "sources": [ { "name": "string", "url": "string" } ],
  "recommendations": [
    {
      "id": "stable-kebab-case-id",
      "name": "string",
      "category": "monitoring | notifications | security | network | personal | utilities | media | other",
      "tagline": "one line, what it is",
      "ram_estimate_mb": 0,
      "arm64": true,
      "install": "docker | native | either",
      "links": { "site": "string", "source": "string" },
      "source": "selfh.st | r/selfhosted",
      "is_new_this_week": false,
      "score": 0
    }
  ],
  "avoid": [ { "name": "string", "reason": "string" } ]
}
```

Notes for consumers:
- `recommendations` is sorted by `score` descending (10 = deploy first).
- `ram_estimate_mb` is an estimate, not a measurement. Unknown values are `null`, never omitted.
- `is_new_this_week` marks items first surfaced in the latest Self-Host Weekly or r/selfhosted sweep.
- Fields are additive within a schema version; check `schema_version` before parsing.
- This is a public feed: recommendation items only, no personal or deployment-specific details.
