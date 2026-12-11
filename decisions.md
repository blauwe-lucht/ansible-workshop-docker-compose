# Decisions

## Lab

- **Rocky Linux 9 base image** for all containers (`rockylinux/rockylinux`,
  published by the Rocky project): closest free match to the students' RHEL 9
  environment. UBI 9 lacks openssh-server in its free repos.
- **All machines run systemd** (`9-ubi-init` image) so they behave like VMs
  and can run services. systemd needs a writable cgroup tree: `cgroup: host`
  plus a read-write `/sys/fs/cgroup` mount, which is less than `privileged`.
- **Images set up like a regular Rocky install** via `common/setup.sh`: the
  `ubi-init` image is minimized (no docs, `coreutils-single`, few tools).
  Students get man pages, tab completion, the usual tools and RHEL's
  `ll`/`l.` aliases, plus Ubuntu-style `l` and `la` from `common/aliases.sh`.
- **`ansible` is in `wheel`** and needs its password for `sudo`, like a regular
  VM user.
- **Four managed nodes**: exercise 09 needs a proxy, two web servers and a
  database server. Exercises 01 to 08 list only `node1` and `node2` in their
  inventories, so the other nodes stay idle there.
- **Static IPs** on subnet `172.30.0.0/24` so machines have fixed addresses like
  VMs. Other subnets may clash with existing Docker networks or VPNs.
- **SSH login from the host** as `ansible`/`ansible` on `127.0.0.1:2220`
  (acs), `:2221` and `:2222` (nodes): simplest for students, and it matches
  how they reach a control node at work; the ports are only reachable from
  the local machine. Port mapping also works on Docker Desktop, where
  container IPs are not reachable from the host.
- **Ansible from pip in a venv** (`/opt/ansible`, Python 3.12, version pinned
  in `acs/Dockerfile`): RHEL's `ansible-core` package is too old.
- **`ansible-lint` in the same venv** (version pinned): students check their
  playbooks against the same rules as the exercises. The venv has no `lib64`
  symlink, which would make ansible-lint report every collection twice.
  `ANSIBLE_HOME` is set explicitly on acs: without a `.git` above the
  exercises, ansible-lint otherwise caches in the unwritable `/.ansible`.
- **Ansible environment in `/etc/profile.d/`** on acs: login sessions under
  systemd don't inherit Docker `ENV` variables.
- **SSH key in a shared named volume** (`ssh-keys`): `acs` generates the key
  at first boot, nodes install the public key at boot. The key survives
  container recreation.
- **Host keys accepted automatically** via `acs/ssh_config`: nodes get new host
  keys on rebuild, and exercise `ansible.cfg` files stay free of SSH settings.
- **User `ansible` with UID 1000** on all containers: matches the host user, so
  students can edit the bind-mounted exercises with their own editor.
- **The lab targets Rancher Desktop on Windows** with the dockerd (moby)
  engine: that's the students' setup, and it provides `docker compose`.
- **`ANSIBLE_CONFIG=.` on acs**: Windows bind mounts look world-writable, and
  Ansible skips `./ansible.cfg` in a world-writable directory. An explicit
  `ANSIBLE_CONFIG` bypasses that check, so students can clone on Windows.
- **LF line endings via `.gitattributes`**: Git for Windows checks out CRLF by
  default, which breaks the shell scripts in the containers.
- **Builds without provenance attestations** (`provenance: false`): they give
  every build a new image ID, so `docker compose up -d --build` would recreate
  all containers after any change. The images stay local, where nobody
  verifies provenance.

## Exercises

- **Exercise instructions in English**, matching Ansible docs and module names.
- **Exercise structure**: an exercise starts from a working setup, a broken
  one, or an empty directory, and has one or more steps, each with its own
  goal. The solution is the exercise directory after all steps. Every
  exercise has `playbook.yml` as its entry point, so students always know
  what to run.
- **Exercises use concepts from earlier exercises or from class**: some
  concepts are taught orally, without an exercise of their own.
- **From exercise 05, an exercise may start from an empty directory** with
  only `README.md`: by then students know the boilerplate (`ansible.cfg`,
  inventory, `group_vars`), and writing it themselves shows they remember it.
  The README then states every requirement.
- **Exercises don't point to solutions**, and `solutions/` is not mounted in
  `acs`: students try first instead of looking up the answer. Assignments
  state the goal, not the exact change.
- **Markdown follows markdownlint and playbooks follow `ansible-lint` default
  rules**, including 80-character Markdown lines; warnings are fixed, not
  suppressed.
- **Explicit `interpreter_python = /usr/bin/python3`** in exercise
  `ansible.cfg` files, introduced in exercise 01: it removes the discovery
  warning and keeps the interpreter fixed, unlike `auto_silent`, which only
  hides the warning.
- **Plain-text `ansible_become_password` in `group_vars`** when a play needs
  root, until exercise 06 moves it into the vault: `ansible` needs its
  password for `sudo`, and the command stays `ansible-playbook playbook.yml`
  without prompts.

## Per exercise

- **Exercise 02 covers concepts taught orally** (`become`, `group_vars`,
  loops, conditionals): the students learned them in class.
- **Plain-text `vault.yml` in exercise 02**: Vault isn't taught yet, but the
  `vault_` variables already follow its convention, so exercise 06 only has
  to encrypt the values.
- **Exercise 03 starts from a broken playbook**: the `command`/`shell`
  lessons are failure modes, so every student must run into each of them.
  A commented-out trial at the end makes students apply the fixes without
  lint guidance.
- **Exercise 03 requires modules over `command`**: `ansible-lint` doesn't flag
  `command: touch`, so the assignment states it.
- **Exercise 04 uses one nginx with a site per role use**: the exercise is
  about roles, not nginx; separate nginx processes would need custom systemd
  units. Students choose how to use the role twice (`roles:` or
  `include_role`).
- **Exercise 04 step 1 is checked with `changed=0`**: a refactor into a role
  must not change the nodes. Before step 2 the nodes are reset, because the
  step 1 site would linger on port 8080.
- **Exercise 05 uses `geerlingguy.nginx` 3.3.1**: it works on Rocky 9 and is
  idempotent. Students first search and compare roles themselves, then all
  use this one for a common base. Its `meta/main.yml` lists no EL platforms
  although it works, which shows that only testing proves support.
- **`.ansible-lint` excludes `~/.ansible/roles/`** in exercise 05:
  `ansible-lint` also lints installed Galaxy roles, and code you don't
  maintain isn't yours to fix.
- **Exercise 06 starts from the exercise 02 solution**: the work is about
  Vault, not rebuilding.
- **Exercise 06 encrypts values with `encrypt_string` and a TLS key as a
  whole file**: variables keep readable, searchable names, while a key is a
  secret as a whole and deployed as-is. Doing both shows when to use which.
  The solution commits a meaningless test key, encrypted.
- **Exercise 06 has students retrieve a secret with an ad-hoc command**,
  introduced in its concepts: no earlier exercise uses one, and `debug`
  shows a variable without logging in on a node. `ansible-vault view`
  refuses a vars file with inline values, which shows that only the values
  are encrypted.
- **Exercise 06 checks the encryption with `grep -r password group_vars`**:
  it lists every secret, the `sudo` password included, and skips the
  README, which mentions the plain values.
- **Exercise 06 starts with a vault password file, then replaces it**: the
  file makes the first steps easy, and finding an alternative teaches that a
  stored password undoes the encryption. The solution uses
  `ask_vault_pass = true`.
- **Solutions use vault password `workshop`**: the trainer can open and run
  them; students choose their own.
- **Exercise 07 starts from a working playbook built on `local_action`**:
  `ansible-lint` flags it, so students would never write it from scratch,
  yet they meet it in existing code. Its nginx is a plain install with the
  default site: the exercise is about delegation, not nginx.
- **Exercise 07 covers only delegation basics**: where a task runs, as which
  user, and delegating to other nodes. Each node writes its own report, so a
  report for the whole group, with `hostvars`, `groups`, several plays and a
  Jinja loop, stays out. `hostvars` and `groups` are taught orally, and
  exercise 09 introduces the Jinja loop.
- **Exercise 07 leaves out `run_once`**: it runs once per batch and not at
  all once with `strategy: free`, which is too much fine print for a basic
  course, and `ansible-lint` flags every use.
- **Exercise 08 tests with an Ansible playbook, `verify.yml`**: it uses only
  concepts students know, and it's what Molecule runs as its default
  verifier. Testinfra would add pytest and Python; Molecule needs throwaway
  machines, which means Docker inside the lab.
- **Exercise 08's `verify.yml` types out its expected values**: a test that
  reads the playbook's variables changes along with a mistake in them.
- **Exercise 08's start passes `ansible-lint`**: the smells are ones lint
  doesn't catch, which shows that passing lint isn't the same as easy to
  change.
- **Exercise 08's unconditional restart is fixed in its own step**: it's a
  behavior change, and keeping it apart from the refactoring teaches to
  never refactor and fix at once.
- **Exercise 08 recommends a commit after each green step**: a commit is a
  checkpoint to return to. Students commit on their own machine, where Git
  is installed.
- **Exercise 08 checks a refactoring by its effect on the nodes**
  (`--check --diff` and `verify.yml`), not by the recap's `changed` count:
  the count depends on how the tasks are structured, which is exactly what
  a refactoring changes.
- **Exercise 08 teaches `~` for strings in `assert` conditions**: beginners
  put `{{ }}` in `that`, which ansible-core 2.21 accepts with a deprecation
  warning and `ansible-lint` doesn't flag.

- **Exercise 09 is the final project**: two WordPress sites behind a proxy
  with a shared database server, built from scratch. Each node has its own
  job, unlike the earlier exercises where all nodes do the same.
- **Exercise 09 gives the Linux, web and database facts**: the students are
  engineers with little to medium knowledge of those, and two hours alone
  leave no time to research them. The README states what each part needs,
  so the work left is the Ansible.
- **Exercise 09 uses `ansible.mariadb`**: `community.mysql` warns that its
  MariaDB support is deprecated and points to it. It's in the Ansible
  package, so students install nothing.
- **Exercise 09 uses Rocky's default PHP 8.0 and httpd**: WordPress 7.1.5
  needs PHP 7.4 or later, and Rocky's `php` package connects PHP to httpd by
  itself. nginx on the web servers would need extra PHP-FPM setup.
- **Exercise 09 finishes the WordPress setup with a given `curl` command**:
  the title is stored in each site's database, so `verify.yml` checking it
  through the proxy proves the routing and the separate databases. Doing it
  in the playbook is an extra.
- **Exercise 09's database users are limited to their server's IP address**:
  MariaDB sees the client's IP, and Docker's reverse lookup doesn't return
  the node name. The IP comes from the facts.
- **Exercise 09's role creates its site's database and user**, delegated to
  the database server: each WordPress server uses its own variables and
  facts, without `hostvars` loops or a fixed play order, adding a site
  leaves the database play alone, and the final project uses delegation
  from exercise 07. The database play runs first, as the web servers need
  it.
- **Exercise 09's `verify.yml` grows with each step**: each step gives a
  manual check, run on the node it names, and the student turns it into a
  task with a fitting module. That's how infra tests come about in
  practice, and it gives every step a red-to-green cycle. The checks stay
  true until the end, such as `install.php` answering 200 before and after
  the setup, and run from the database up, so the first failure points at
  the broken layer.
- **Exercise 09 checks the database port with Bash's `/dev/tcp`**: the nodes
  have no `nc`, `telnet` or MariaDB client, and Rocky's minimal `curl` has
  no telnet support. MariaDB's greeting shows whether the host may connect.
- **Exercise 09 uses a vault password file**: `playbook.yml` and
  `verify.yml` both load the vault and run often, and a prompt on every run
  slows the final project down. Students keep the file outside the project,
  readable only by them, as exercise 06 teaches. The solution keeps
  `.vault-password` next to the playbook: its password `workshop` isn't a
  secret, and the trainer can run it straight away.
- **Exercise 09 builds the project and the test in separate steps**, each
  with its own check: a beginner then knows the project works before
  writing the test, and which failure the test should show. The project
  step checks connectivity with a ping play, not an ad-hoc command, so
  `playbook.yml` exists and runs from the start.
- **Exercise 09's README doesn't show the rendered `<title>`**: students
  write the test from the site table, then compare it with the real page
  after the setup. That's the real-world case of a test whose exact
  expected value depends on another system's output, and it teaches to
  decide whether the expectation or the system is wrong, never to copy the
  output into the test.
- **Exercises introduce handy commands where they fit**, such as
  `ansible-inventory --graph` in exercise 09: students pick up tools for
  daily work along the way.
- **Exercise 09 asks for a proxy play that needs no change for a new site**
  in the proxy step itself: stated only at the end, it would make students
  rewrite a proxy config they typed out per site.
- **Exercise 09's Vault step is checked by a ping play run as root**:
  nothing else uses the secrets yet, and every step needs a check.
- **Exercise 09 names the `ansible.mariadb` collection as preinstalled**:
  after exercise 05, students would otherwise add it to a
  `requirements.yml`.
- **Exercise 09's role step hints at delegation without naming it**: it
  says the database lives elsewhere than where the role runs. Without that,
  beginners reach for a `hostvars` loop in the database play.
- **Exercise 09's role step has a check halfway**, a redirect to
  `setup-config.php` once WordPress runs without settings: the step is big,
  and a single check at the end doesn't show which half failed. The check
  stops being true later, so it stays out of `verify.yml`.
- **Exercise 09's reference comes after the steps**, and each step links to
  the part it needs: students reach the assignment without first reading
  every Linux, web and database fact.
