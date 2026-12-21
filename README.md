# Rama
Your Life. One Companion.

> Note: The GitHub repository remains `yarvo` and the Android application ID (`appId`) remains `ir.jahani.yarvo`.

## Rama Plan Import JSON Schema v3

Rama supports importing unified plans across day, week, month, and year horizons using **JSON Schema v3**. Payloads can either merge into your existing schedule or replace the schedule for the targeted scope.

```json
{
  "schemaVersion": 3,
  "scope": "week",
  "mode": "merge",
  "categories": [
    {
      "id": "cat-work",
      "name": "Work"
    },
    {
      "id": "cat-health",
      "name": "Health"
    }
  ],
  "tasks": [
    {
      "id": "task-1",
      "categoryId": "cat-work",
      "text": "Review sprint priorities",
      "date": "2026-12-21",
      "startDate": "2026-12-21",
      "endDate": "2026-12-27",
      "days": ["mon", "wed", "fri"],
      "prioLevel": 1,
      "estMinutes": 30,
      "timeBlock": "morning",
      "subtasks": [
        "Check open pull requests",
        "Update top 3 tasks"
      ]
    },
    {
      "id": "task-2",
      "categoryId": "cat-health",
      "text": "Evening walk",
      "date": "2026-12-21",
      "startDate": "2026-12-21",
      "endDate": "2026-12-31",
      "days": ["mon", "tue", "wed", "thu", "fri", "sat", "sun"],
      "prioLevel": 2,
      "estMinutes": 25,
      "timeBlock": "evening",
      "subtasks": [
        "Put on walking shoes",
        "Stretch for 5 minutes after walk"
      ]
    }
  ]
}
```

### Fields
- `schemaVersion`: Must be `3`.
- `scope`: Target planning horizon — one of `"day"`, `"week"`, `"month"`, or `"year"`.
- `mode`: Import mode — `"merge"` (add/update items while preserving existing data) or `"replace_schedule"` (replace scheduled items within the target scope).
- `categories[]`: Array of category objects (each with `id` and `name`).
- `tasks[]`: Array of task objects supporting:
  - `id`: Unique identifier for the task.
  - `categoryId`: Matches a category `id` in `categories[]`.
  - `text`: Task title/description.
  - `date`: Single target date in `YYYY-MM-DD` format (used for single-day or anchor dates).
  - `startDate`: Optional schedule start date in `YYYY-MM-DD` format.
  - `endDate`: Optional schedule end date in `YYYY-MM-DD` format.
  - `days`: Array of weekday codes (e.g., `["mon", "wed", "fri"]`) for recurring tasks.
  - `prioLevel`: Numeric priority level (e.g., `1` = highest).
  - `estMinutes`: Estimated duration in minutes.
  - `timeBlock`: Preferred time block (e.g., `"morning"`, `"afternoon"`, `"evening"`).
  - `subtasks[]`: Array of subtask strings.

## Android Release Signing (GitHub Secrets)

To sign Android APK/AAB builds with a persistent release keystore in GitHub Actions (`.github/workflows/build.yml`), configure the following repository secrets under **Settings → Secrets and variables → Actions**:

- `KEYSTORE_BASE64`: Base64-encoded contents of your `yarvo-release-key.jks` keystore file.
- `KEYSTORE_PASSWORD`: Password for the keystore.
- `KEY_ALIAS`: Alias of the signing key inside the keystore.
- `KEY_PASSWORD`: Password for the signing key.

If any of these secrets are missing or empty, the workflow emits a warning and falls back to generating a temporary keystore so CI can still pass. Updates signed with a temporary keystore cannot be installed over previously signed APKs. When secrets are configured, the persistent keystore and secret values are never printed or uploaded as build artifacts.
