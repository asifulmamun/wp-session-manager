# Structure

```
wp-session-manager/
├── feb_mms.php                  # The whole plugin: header, init hook, login redirect
├── README.md                    # What it is, history, how to run
├── AGENTS.md                    # Main guide for AI agents
├── CLAUDE.md                    # Links to AGENTS.md
├── .gitattributes               # LF normalisation
├── skills/
│   └── task-log-manage/
│       └── SKILL.md             # How to manage plans, tasks and logs
└── docs/
    ├── analysis.md              # Behaviour and known problems
    ├── architecture.md          # Flow and session contract
    ├── structure.md             # This file
    ├── plans/index.md           # Plans table (empty)
    ├── tasks/index.md           # Tasks table (empty)
    └── logs/
        ├── index.md             # Logs table (do not read by default)
        └── 2026-12-20-repo-analysis-and-docs.md
```

## feb_mms.php

| Lines | Part |
|---|---|
| 1-9 | Plugin header |
| 16-55 | `wp_check_logged_in()` on `init`: session fill or destroy |
| 63-66 | `login_redirect()` filter: always `/log-success` |
