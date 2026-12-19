# AGENTS.md

Main guide for AI coding agents working in this repository. `CLAUDE.md` only links here.

## Project

`wp-session-manager` is a single-file WordPress plugin (`feb_mms.php`, plugin name "FEBRUARY MEMBER MANAGEMENT SYSTEM", v1.0). On every `init` it copies the logged-in WordPress user's ID, role, the home URL and the WordPress DB connection details into `$_SESSION`, so a separate PHP app on the same domain (feb-mms) can reuse the login. It also redirects every login to `/log-success`.

## Read first

- `docs/analysis.md`: behaviour and known problems
- `docs/architecture.md`: request flow and session contract
- `docs/structure.md`: file map
- `docs/tasks/index.md`: open tasks (create a task before code work)

Do not read `docs/logs/` by default. Open a log only when `docs/logs/index.md` or a task points to it.

## Rules

- Keep the session key names (`feb_*`) stable: the companion app depends on them. Any rename is a breaking change and needs a note in `docs/architecture.md`.
- Never commit real credentials. The plugin reads them from WordPress constants; keep it that way.
- Prefix new functions (for example `feb_mms_`) to avoid clashes with WordPress core, themes and other plugins.
- Escape output, check capabilities and use nonces for anything new that writes data.
- No build tools or dependencies. Plain PHP that runs on PHP 5.6 to 8.x unless a task says otherwise.
- Docs are in English.

## Tasks and logs

Use the `skills/task-log-manage` skill: plan in `docs/plans/`, track work in `docs/tasks/`, and when a task is done turn it into a log in `docs/logs/` with a row in `docs/logs/index.md`.

## Testing

No automated tests. Test by hand on a local WordPress (see README, "How to open and run it"): log in, check the `feb_*` keys from a PHP file on the same domain, log out and check they are gone.
