# Architecture

## Pieces

```
Browser
  |  (same domain, same PHPSESSID cookie)
  +--> WordPress site
  |       wp-content/plugins/wp-session-manager/feb_mms.php
  |         init hook       -> writes feb_* keys to $_SESSION (or destroys session)
  |         login_redirect  -> sends user to /log-success
  |
  +--> Companion app (feb-mms member management)
          session_start(); reads $_SESSION['feb_*']
          uses feb_host / feb_db_* to open the WordPress database
          uses feb_power for permissions
```

## Request flow

1. User logs in at `wp-login.php`.
2. WordPress sets its own auth cookies; the `login_redirect` filter sends the user to `/log-success`.
3. On that request (and every later one) the `init` hook runs, sees a logged-in user and fills the session.
4. The companion app, on the same domain, starts the same PHP session and reads the keys.
5. On logout, the next WordPress request finds no user and destroys the session.

## Session contract

These keys are the public interface of the plugin. Changing a name breaks the companion app.

| Key | Type | Source |
|---|---|---|
| `feb_host` | string | `DB_HOST` |
| `feb_db_user_name` | string | `DB_USER` |
| `feb_db_user_password` | string | `DB_PASSWORD` |
| `feb_db_name` | string | `DB_NAME` |
| `feb_db_table_prefix` | string | `$wpdb->prefix` |
| `feb_wp_get_current_user_id` | int | `wp_get_current_user()->ID` |
| `feb_main_web_home` | string | `esc_url(home_url('/'))` |
| `feb_power` | string or null | first item of `wp_get_current_user()->roles` |

## Constraints

- Both apps must share the PHP session save path and the session cookie (same domain and path).
- The session is refreshed only when a WordPress page is loaded; the companion app alone never updates it.
- See `docs/analysis.md` for the security problems with this design (DB password in session data).
