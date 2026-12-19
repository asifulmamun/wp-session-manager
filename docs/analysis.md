# Analysis

Analysed on 2026-12-20 (Asia/Dhaka). Docs only: no code was changed.

## Summary

- Type: WordPress plugin, one PHP file (`feb_mms.php`, 74 lines).
- Header: "FEBRUARY MEMBER MANAGEMENT SYSTEM", version 1.0, author Al Mamun (asifulmamun).
- History: 11 commits from 2018-11-21 to 2019-07-01, all by the author. GitHub repo created 2022-07-26. No branches besides `master`, no tags, no license file.
- Purpose: single sign-on bridge. WordPress handles login; the plugin hands the user and the DB connection to a separate PHP app ("feb-mms", the February member management system) through `$_SESSION`.
- Dependencies: none. No build step, no tests, no database tables, no settings page.

## Behaviour

1. `add_action('init', 'wp_check_logged_in')`
   - Logged out (`$current_user->ID == 0`): `session_start()` then `session_destroy()` on every request.
   - Logged in: `session_start()` and set eight `feb_*` keys: DB host, DB user, DB password, DB name, table prefix, user ID, home URL, first role. See the table in the README.
2. `add_filter('login_redirect', 'login_redirect', 10, 3)`
   - Always returns `home_url('/log-success')`, for every user and every login.

Commit history shows the redirect was first pointed at `/feb-mms/`, then commented out (2019-02-05), and finally set to `/log-success` (2019-02-12).

## Secrets check

No passwords, keys or tokens are written in the code or in git history. The plugin reads credentials from WordPress constants (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`) at runtime.

## Known problems

Recorded for later. None were fixed in this pass.

| # | Severity | Problem |
|---|---|---|
| 1 | High | The WordPress DB password (and host, user, name) is copied into `$_SESSION` on every logged-in request. PHP writes session data to disk in plain text (often a shared `/tmp` on shared hosting), so anyone who can read session files gets the DB password. The companion app should read its own config instead. |
| 2 | High | Function names are not prefixed. `login_redirect` is a very common name; if a theme or another plugin defines the same function, PHP stops with "Cannot redeclare" and the site goes down. `wp_check_logged_in` uses the `wp_` prefix that WordPress core uses. |
| 3 | Medium | `session_start()` runs on every request without checking `session_status()` or `headers_sent()`. This can raise warnings when another plugin already started a session, and it sends a session cookie on every page, which breaks most page caching. |
| 4 | Medium | For logged-out visitors the plugin starts and destroys a session on every request, which also wipes any session another plugin was using. |
| 5 | Medium | The login redirect ignores `$redirect_to`, so links like `wp-login.php?redirect_to=...` stop working and admins never land on the dashboard. The `/log-success` page must exist or users get a 404. |
| 6 | Low | Role is `array_shift($current_user->roles)`: only the first role is passed, and a user with no role gets `null`. |
| 7 | Low | The session ID is not regenerated after login, and the session is not tied to WordPress auth cookies, so a stale PHP session can outlive a WordPress logout until the next WordPress page load. |
| 8 | Low | File ends with `?>` followed by blank lines; stray whitespace after it can cause "headers already sent". |
| 9 | Low | No `readme.txt`, text domain, uninstall handling or license. Plugin URI points to a Facebook profile. README text has a typo ("Thsi"). |

## Related

The companion app that reads these session keys is probably the author's `feb-mms` repository (inferred from the plugin and key names; not checked in this pass).
