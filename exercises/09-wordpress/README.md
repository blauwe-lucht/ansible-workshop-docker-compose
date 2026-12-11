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
- **`ansible-inventory --graph`** shows the groups in your inventory and the
  hosts in each, so you can check them before you run a play.
- **`ansible.builtin.wait_for`** with `host` and `port` waits until a port
  answers. Give it a short `timeout`: by default it waits five minutes
  before it fails.
- **`{% for %}` in a template** repeats a part of the template for each
  item of a list, and `{% endfor %}` ends that part.
- **The `ansible.mariadb` collection** holds the MariaDB modules. It comes
  with Ansible, so you don't install it.

Everything else you know from earlier exercises.

## Start

Reset the nodes first, so the sites from previous exercises are gone; see
"Reset the nodes" in the main README. Then log in to `acs`, where you run
the commands in this exercise, unless a step names another node:

```bash
ssh -p 2220 ansible@localhost
cd exercises/09-wordpress
```

To run a command on a node, log in to it from `acs`, for example with
`ssh node2`.

The directory has only this README. Steps 1 to 7 are the assignment; the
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

### Step 1: The project

Create the project files, like in the earlier exercises: `ansible.cfg` and
an inventory with the groups `proxy`, `web` and `db` from the table above.
Check that each node is in the right group:

```bash
ansible-inventory --graph
```

Then write a `playbook.yml` that pings every node with the
`ansible.builtin.ping` module, and run it to check that Ansible reaches
them all. The next steps replace this play with the real work.

### Step 2: The test

Write `verify.yml`, which checks the expected final result, the way a
visitor sees it: from `acs`, for each site, fetch `http://node1/` with the
site's host name in the `Host` header, and check that the page's `<title>`
element holds the site's title from the table above. You set these titles
in the WordPress setup of the last step. How WordPress puts a title into
`<title>`, you only see once a site runs: for now, the test holds what you
expect. The verify play runs on `localhost`, because the test runs on `acs`
itself.

Don't follow redirects. A WordPress site that isn't set up yet redirects to
its setup page, and the test should fail on that, not on the setup page.

Try the check by hand first, on `acs`:

```bash
curl -s -H "Host: blog.example.test" http://node1/ | grep '<title>'
```

Run `verify.yml`. It fails now, because nothing runs on `node1` yet: the
error says `Connection refused`. This check tests the whole chain, so it
only passes after step 7, once every layer works.

Steps 4 to 6 each give a check to run by hand on the node they name, and
what it shows once the step is done. Turn that check into a task in
`verify.yml`, with a module that fits the check; use `command` or `shell`
only when no module does. Put each new check in a play above the earlier
ones, so `verify.yml` checks the project layer by layer, from the database
up: the first failing check points at the broken layer.

Each of these checks fails when you add it, and must pass before its step is
done. It must also keep passing in every later step, so test what stays
true, not a message that only shows on the way, such as the "not allowed to
connect" from step 4.

### Step 3: The secrets

Choose a database password for each site. Use Vault to keep these and the
`sudo` password secure. Ansible reads the vault password from a file in your home
directory on `acs`, outside the project and readable only by you, so it
doesn't ask for it on every run. This means you create the vault password
file again every time `acs` is recreated.

Check that Ansible can use the secrets: let the ping play run as root,
which needs the `sudo` password from the vault, and run it. `grep -r` for
a database password finds nothing in the project.

### Step 4: The database server

Set up MariaDB on the database server; see
[The database server](#the-database-server). The databases and users for
the sites come in the next step.

Check by hand, on `node2`, that the database server answers:

```bash
timeout 2 cat < /dev/tcp/node4/3306
```

Bash opens a network connection for a path like `/dev/tcp/<host>/<port>`,
`cat` shows what the server sends, and `timeout` stops it after 2 seconds.
Before this step it says `Connection refused`. Now MariaDB answers with a
message that `node2` is not allowed to connect: it has no users yet.

Turn this check into a task in `verify.yml`: from each WordPress server,
the database server answers on port 3306.

### Step 5: The WordPress servers

Write a role `wordpress` and use it for both WordPress servers; see
[The WordPress servers](#the-wordpress-servers). The role is the same for
both servers; only the site's name, host name and database password differ.
Consider the best place to put this information for each server.

Each site needs its own database and database user on the database server,
and only its WordPress server knows which. Let the role create them, so
adding a site needs no change to the database play. The role runs on the
WordPress server, but the database lives elsewhere. Each user may only
connect from its own WordPress server.

Build the role in two parts. Once WordPress is unpacked and httpd and PHP
run, check by hand, on `acs`, that WordPress runs but has no settings yet:

```bash
curl -sI http://node2/ | grep Location
```

`-I` shows only the response headers: WordPress redirects to
`http://node2/wp-admin/setup-config.php`, where it would ask for its
settings. This check stops being true once WordPress has them, so it stays
out of `verify.yml`.

Then add the database, its user and the settings, and check by hand, on
`acs`, that WordPress reaches its database:

```bash
curl -s http://node2/wp-admin/install.php | grep '<title>'
```

It shows `WordPress &rsaquo; Installation`. If WordPress can't reach its
database, it shows `Database Error`, with status code 500. The database
check from step 4 on `node2` now shows the MariaDB version instead of the
message.

Turn this check into a task in `verify.yml`: each WordPress server's install
page answers with status code 200.

Don't run the WordPress setup yet: WordPress remembers the address you set
it up through, so you do that through the proxy in step 7.

### Step 6: The proxy

Forward each host name to its WordPress server; see [The proxy](#the-proxy).
Adding a site needs no change to the proxy play either.

Check by hand, on `acs`, for both host names:

```bash
curl -s -H "Host: blog.example.test" http://node1/wp-admin/install.php \
  | grep '<title>'
```

It shows `WordPress &rsaquo; Installation`. Check the install page, not the
home page: the home page redirects to the setup until the last step.

Turn this check into a task in `verify.yml`: through the proxy, each host
name reaches a WordPress install page with status code 200.

### Step 7: Finish and check

Run the WordPress setup for both sites; see
[The WordPress setup](#the-wordpress-setup).

Before you run `verify.yml`, look at the real `<title>` of each home page
and compare it with what your test expects:

```bash
curl -s -H "Host: blog.example.test" http://node1/ | grep '<title>'
```

If they differ, decide which one is wrong: your expectation, or the site.
Change only that one. Don't copy the page's output into the test: a test
that expects whatever the site shows always passes. Check what matters,
the site's own title, and not every detail WordPress adds around it.

Now `verify.yml` passes. A second run of `playbook.yml` shows `changed=0`,
and `ansible-lint` passes.

Adding a site takes a new node in `web`, its own variables and its checks in
`verify.yml`, but no change to the plays, the role or the templates. Check
your project for that: what would you change for a site `wiki` on a
`node5`?

### Extras

- Automate the WordPress setup in the playbook: it only runs while a site
  isn't set up yet, and a second run still shows `changed=0`.
- Add a play that writes a report on `acs` with one line per site: its host
  name, its server and its database.
- Think about this: you'd like two WordPress servers for `blog`, so the site
  stays up when one fails. What would that take, and why isn't it just a
  second node in `web`?

## Expected result

Through the proxy, each site's home page shows its own title.
`verify.yml` passes, the passwords are encrypted, a second run of
`playbook.yml` shows `changed=0` for every host, and `ansible-lint` passes.

## Reference

### The database server

- The package `mariadb-server` provides the service `mariadb`. It accepts
  connections from other hosts on port 3306 out of the box.
- The `ansible.mariadb.mariadb_db` and `ansible.mariadb.mariadb_user` modules
  run on the database server and need the package `python3-PyMySQL` there.
  On a fresh install, `root` has no password and logs in through a socket:
  give the modules `login_unix_socket: /var/lib/mysql/mysql.sock`.
- Each site gets a database and a user with the site's name, for example
  `blog`. A user is a name plus the host it may connect from, such as
  `blog` from `172.30.0.12`. MariaDB sees the IP address of the WordPress
  server, which is in that server's facts:
  `ansible_facts['default_ipv4']['address']`.
- `priv: "blog.*:ALL"` gives the user all rights on database `blog` only.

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

- `http://node2/wp-admin/install.php` has the title
  `WordPress &rsaquo; Installation` once WordPress reaches its database,
  also after the setup. Until then, it has the title `Database Error` and
  says `Error establishing a database connection`, with status code 500.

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
