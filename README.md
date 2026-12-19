# wp-session-manager (FEBRUARY Member Management System bridge)

A small WordPress plugin that passes the logged-in WordPress user to a separate PHP application through PHP sessions.

When a user is logged in to WordPress, the plugin starts a PHP session and stores the user's ID, role, the site home URL and the WordPress database connection details in `$_SESSION`. A second app on the same domain (the "feb-mms" member management system) can then read those values and treat the WordPress login as its own login. After login, every user is sent to the page `/log-success`.

- Plugin name (in the header): **FEBRUARY MEMBER MANAGEMENT SYSTEM**
- Main file: `feb_mms.php`
- Version: 1.0
- Language: PHP (WordPress plugin API)

## Who made it and when

- Author: **Al Mamun ([asifulmamun](https://github.com/asifulmamun))**
- Written between **21 November 2018** (first commit) and **1 July 2019** (last commit), 11 commits, all by the author.
- The GitHub repository itself was created on 26 July 2022, when the existing history was pushed here.

## What it stores in the session

| Session key | Value |
|---|---|
| `feb_host` | `DB_HOST` from `wp-config.php` |
| `feb_db_user_name` | `DB_USER` |
| `feb_db_user_password` | `DB_PASSWORD` |
| `feb_db_name` | `DB_NAME` |
| `feb_db_table_prefix` | `$wpdb->prefix` (for example `wp_`) |
| `feb_wp_get_current_user_id` | Current user ID |
| `feb_main_web_home` | Site home URL |
| `feb_power` | The user's first role (for example `administrator`) |

When nobody is logged in, the plugin destroys the PHP session on every request.

Read [docs/analysis.md](docs/analysis.md) before using this on a live site: it copies the database password into session storage and has a few other known problems.

## Requirements

- WordPress (any version with `wp_get_current_user`, `home_url` and the `login_redirect` filter; tested era: WordPress 4.9/5.x)
- PHP 5.6 or newer with sessions enabled
- The companion app must run on the same domain, so it receives the same PHP session cookie

## How to open and run it

### 1. Get the code

```bash
git clone https://github.com/asifulmamun/wp-session-manager.git
```

Open the folder in any editor (VS Code, PhpStorm). There is no build step and no dependencies.

### 2. Start a local WordPress

Use any of these:

- **LocalWP / XAMPP / Laragon**: create a WordPress site the usual way.
- **Docker** (official images):

```bash
docker network create wpnet
docker run -d --name wpdb --network wpnet -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=wordpress mysql:8
docker run -d --name wp --network wpnet -p 8080:80 \
  -e WORDPRESS_DB_HOST=wpdb -e WORDPRESS_DB_USER=root -e WORDPRESS_DB_PASSWORD=root -e WORDPRESS_DB_NAME=wordpress \
  -v "$PWD/wp-session-manager:/var/www/html/wp-content/plugins/wp-session-manager" \
  wordpress:php8.2-apache
```

Then open http://localhost:8080 and finish the WordPress install. (These credentials are for local testing only.)

### 3. Install the plugin

1. Copy the `wp-session-manager` folder into `wp-content/plugins/` (the Docker command above already mounts it).
2. In WordPress admin go to **Plugins** and activate **FEBRUARY MEMBER MANAGEMENT SYSTEM**.
3. Create a page with the slug `log-success`. After login, every user is sent there.

### 4. Check that it works

1. Log in to WordPress. You should land on `/log-success`.
2. In your companion app (same domain), call `session_start()` and read the keys, for example `$_SESSION['feb_wp_get_current_user_id']` and `$_SESSION['feb_power']`.
3. Log out. On the next WordPress page load the session is destroyed and the keys are gone.

To turn the plugin off, deactivate it in **Plugins**. It has no settings page and creates no database tables.

## Project docs

- [docs/analysis.md](docs/analysis.md): what the code does and the known problems
- [docs/architecture.md](docs/architecture.md): how WordPress, the plugin and the companion app fit together
- [docs/structure.md](docs/structure.md): files in this repository
- [AGENTS.md](AGENTS.md): guide for AI coding agents
