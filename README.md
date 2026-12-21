# Rama
Your Life. One Companion.

> Note: The GitHub repository remains `yarvo` and the Android application ID (`appId`) remains `ir.jahani.yarvo`.

## Merge Plan JSON Schema

Rama supports importing daily plans using a JSON merge payload that adds or updates categories and tasks without overwriting existing data.

```json
{
  "date": "2026-12-21",
  "mode": "merge",
  "categories": [
    {
      "id": "cat-work",
      "name": "Work"
    }
  ],
  "tasks": [
    {
      "id": "task-1",
      "categoryId": "cat-work",
      "text": "Review sprint priorities",
      "days": ["mon", "wed"],
      "prioLevel": 1,
      "estMinutes": 30,
      "timeBlock": "morning",
      "subtasks": [
        "Check open pull requests",
        "Update top 3 tasks"
      ]
    }
  ]
}
```

### Fields
- `date`: Target date in `YYYY-MM-DD` format.
- `mode`: Set to `"merge"` to merge with the existing plan.
- `categories`: Array of category objects.
- `tasks`: Array of task objects containing `id`, `categoryId`, `text`, `days`, `prioLevel`, `estMinutes`, `timeBlock`, and `subtasks`.

## Android Release Signing (GitHub Secrets)

To sign Android APK/AAB builds with a persistent release keystore in GitHub Actions (`.github/workflows/build.yml`), configure the following repository secrets under **Settings → Secrets and variables → Actions**:

- `KEYSTORE_BASE64`: Base64-encoded contents of your `yarvo-release-key.jks` keystore file.
- `KEYSTORE_PASSWORD`: Password for the keystore.
- `KEY_ALIAS`: Alias of the signing key inside the keystore.
- `KEY_PASSWORD`: Password for the signing key.

If any of these secrets are missing or empty, the workflow emits a warning and falls back to generating a temporary keystore so CI can still pass. Updates signed with a temporary keystore cannot be installed over previously signed APKs. When secrets are configured, the persistent keystore and secret values are never printed or uploaded as build artifacts.
