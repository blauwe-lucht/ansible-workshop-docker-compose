# Exercise 09: Two WordPress sites

## Goal

Set up two WordPress sites behind one reverse proxy, with a shared database
server, in a project you build from scratch. Each node has its own job, and
the project shows what you learned in this course.

## Concepts

- **`ansible.builtin.unarchive`** with `remote_src: true` downloads and
  unpacks an archive on the node. With `creates`, it skips that when the
  given file exists, so a rerun doesn't download again.
- **`headers` and `follow_redirects: none`** on `ansible.builtin.uri`: send
  your own request headers, and check a redirect instead of following it.

Everything else you know from earlier exercises.

## Start

Reset the nodes first, so the sites from previous exercises are gone; see
"Reset the nodes" in the main README. Then log in to `acs`, where you run
every command in this exercise:

```bash
ssh -p 2220 ansible@localhost
cd exercises/09-wordpress
```

The directory has only this README. Steps 1 to 6 are the assignment; the
extras are for when you have time left. The [reference](#reference) below the
steps has the facts about WordPress, MariaDB and nginx: read each part when a
step needs it.

## How it fits together

```text
                                +-------------+
  curl -H "Host: ..."           | node2: blog | ---+
  ------------------> node1 --> +-------------+    |
                      nginx     +-------------+    +--> node4: MariaDB
                      proxy --> | node3: shop | ---+
                                +-------------+
```

| Node  | Group   | Job                                           |
|-------|---------|-----------------------------------------------|
| node1 | `proxy` | nginx; forwards each host name to its server  |
| node2 | `web`   | WordPress site `blog`, on httpd with PHP      |
| node3 | `web`   | WordPress site `shop`                         |
| node4 | `db`    | MariaDB, with a database and user per site    |

| Site   | Host name           | Server | Title         |
|--------|---------------------|--------|---------------|
| `blog` | `blog.example.test` | node2  | Workshop blog |
| `shop` | `shop.example.test` | node3  | Workshop shop |

`.test` names are reserved for testing, and only the proxy knows them. Your
machine and `acs` don't, so you send the name yourself in the `Host` header:

```bash
curl -H "Host: blog.example.test" http://node1/
```

## Assignment

### Step 1: The project and its tests

Set up the project with the inventory groups above. Then write `verify.yml`
for the end result, before anything else: through the proxy, the home page
of each site shows its own title. Don't follow redirects: a site that's not
set up yet redirects to its setup page, and the test should then fail with a
clear status code. Run it and watch it fail.

### Step 2: The secrets

The `sudo` password and the database password of each site come from the
vault. Ansible reads the vault password from a file in your home directory
on `acs`, outside the project and readable only by you, so it doesn't ask
for it on every run.

### Step 3: The WordPress servers

Write a role `wordpress` and use it for both WordPress servers; see
[The WordPress servers](#the-wordpress-servers). What differs per site lives
with the server it belongs to. Check each server, such as
`curl http://node2/wp-admin/install.php`: it can't reach a database yet.

### Step 4: The database server

Set up MariaDB with a database and user per site; see
[The database server](#the-database-server). Each user may only connect from
its own WordPress server. The install page from step 3 now has the title
`WordPress &rsaquo; Installation`.

### Step 5: The proxy

Forward each host name to its WordPress server; see [The proxy](#the-proxy).
Check both sites through the proxy with `curl -H "Host: ..."`.

### Step 6: Finish and check

Run the WordPress setup for both sites; see
[The WordPress setup](#the-wordpress-setup). Now `verify.yml` passes. A
second run of `playbook.yml` shows `changed=0`, and `ansible-lint` passes.

Adding a site takes a new node in `web` and its own variables, but no other
change. Check your project for that: what would you change for a site
`wiki` on a `node5`?

### Extras

- Automate the WordPress setup in the playbook: it only runs while a site
  isn't set up yet, and a second run still shows `changed=0`.
- Add a play that writes a report on `acs` with one line per site: its host
  name, its server and its database.
- Think about this: you'd like two WordPress servers for `blog`, so the site
  stays up when one fails. What would that take, and why isn't it just a
  second node in `web`?

## Expected result

```bash
curl -s -H "Host: blog.example.test" http://node1/ | grep '<title>'
# <title>Workshop blog</title>
curl -s -H "Host: shop.example.test" http://node1/ | grep '<title>'
# <title>Workshop shop</title>
```

`verify.yml` passes, the passwords are encrypted, a second run of
`playbook.yml` shows `changed=0` for every host, and `ansible-lint` passes.

## Reference

### The WordPress servers

- The packages `httpd`, `php` and `php-mysqlnd` provide the services
  `httpd` and `php-fpm`; start both. httpd serves `/var/www/html`, and the
  `php` package connects PHP to httpd.
- WordPress 7.1.5 is at `https://wordpress.org/wordpress-7.1.5.tar.gz`. The
  archive holds a directory `wordpress/`; its contents go straight into
  `/var/www/html`, owned by `apache`. Unpacking with
  `extra_opts: ["--strip-components=1"]` leaves out that directory.
- WordPress reads its settings from `/var/www/html/wp-config.php`, owned by
  `root`, group `apache`, mode `0640`. This is all it needs; fill in the
  values in `<...>`:

  ```php
  <?php
  define( 'DB_NAME', '<database>' );
  define( 'DB_USER', '<user>' );
  define( 'DB_PASSWORD', '<password>' );
  define( 'DB_HOST', '<database server>' );
  define( 'DB_CHARSET', 'utf8mb4' );
  define( 'DB_COLLATE', '' );

  $table_prefix = 'wp_';

  if ( ! defined( 'ABSPATH' ) ) {
      define( 'ABSPATH', __DIR__ . '/' );
  }

  require_once ABSPATH . 'wp-settings.php';
  ```

- `curl http://node2/wp-admin/install.php` shows a page with the title
  `WordPress &rsaquo; Installation` once WordPress reaches its database, and
  `Error establishing a database connection` until then.

### The database server

- The package `mariadb-server` provides the service `mariadb`. It accepts
  connections from other hosts on port 3306 out of the box.
- The `ansible.mariadb.mariadb_db` and `ansible.mariadb.mariadb_user` modules
  need the package `python3-PyMySQL` on the database server. On a fresh
  install, `root` has no password and logs in through a socket: give the
  modules `login_unix_socket: /var/lib/mysql/mysql.sock`.
- Each site gets a database and a user with the site's name, for example
  `blog`. A user is a name plus the host it may connect from, such as
  `blog` from `172.30.0.12`. MariaDB sees the IP address of the WordPress
  server, which is in that server's facts:
  `ansible_facts['default_ipv4']['address']`.
- `priv: "blog.*:ALL"` gives the user all rights on database `blog` only.

### The proxy

- Each site gets a `server` block in a file in `/etc/nginx/conf.d/`. nginx
  picks the block whose `server_name` matches the `Host` header:

  ```nginx
  server {
      listen 80;
      server_name blog.example.test;

      location / {
          proxy_pass http://node2;
          proxy_set_header Host $host;
      }
  }
  ```

- `proxy_set_header Host $host` passes the site's name on to WordPress.
  Without it, WordPress gets `node2` as its name and sends the browser
  there.
- After a config change, nginx needs a reload.

### The WordPress setup

A fresh WordPress redirects every page to its setup page, where you choose
the site's title and an admin account. This command does that for `blog`;
change the name and title for `shop`:

```bash
curl -H "Host: blog.example.test" \
  "http://node1/wp-admin/install.php?step=2" \
  --data-urlencode "weblog_title=Workshop blog" \
  -d user_name=admin -d admin_password=workshop \
  -d admin_password2=workshop -d pw_weak=on \
  -d admin_email=admin@example.test
```

The title is stored in the site's database, not in the playbook.
