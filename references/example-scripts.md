# GWS Admin & Automation Example Scripts

## 1. Admin-Reports: List Login Activities
```bash
gws admin-reports activities list \
  --params '{"userKey": "all", "applicationName": "login", "maxResults": 10}' \
  --format table
```

## 2. Admin-Reports: Customer Usage
```bash
gws admin-reports customerUsageReports list \
  --params '{"date": "2026-06-15"}'
```

## 3. Events: Subscribe using Helper
```bash
gws events +subscribe \
  --target "spaces/AAAA1234567" \
  --eventTypes "google.workspace.chat.message.v1.created"
```

## 4. Script: Create a New Project
```bash
gws script projects create \
  --json '{"title": "My Automation Script"}'
```

## 5. Script: Retrieve Source Code
```bash
gws script projects getContent \
  --params '{"scriptId": "1aBcD_eFgHiJkL..."}' \
  --format json
```

## 6. Workflow: Generate a Daily Standup Report
```bash
gws workflow +standup-report --format markdown
```

## 7. Workflow: Announce File in Chat
```bash
gws workflow +file-announce \
  --fileId "1aBcD_eFgHiJkL..." \
  --space "spaces/AAAA1234567" \
  --message "Please review this document."
```
