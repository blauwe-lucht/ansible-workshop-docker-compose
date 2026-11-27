# Decisions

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
- **Static IPs** on subnet `172.30.0.0/24` so machines have fixed addresses like
  VMs. Other subnets may clash with existing Docker networks or VPNs.
- **SSH login from the host** as `ansible`/`ansible` on `127.0.0.1:2220`
  (acs), `:2221` and `:2222` (nodes): simplest for students, and it matches
  how they reach a control node at work; the ports are only reachable from the local
  machine. Port mapping also works on Docker Desktop, where container IPs are
  not reachable from the host.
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
  at first boot, nodes install the public key at boot. The key survives container
  recreation.
- **Host keys accepted automatically** via `acs/ssh_config`: nodes get new host
  keys on rebuild, and exercise `ansible.cfg` files stay free of SSH settings.
- **User `ansible` with UID 1000** on all containers: matches the host user, so
  students can edit the bind-mounted exercises with their own editor.
- **Exercises don't point to solutions**, and `solutions/` is not mounted in
  `acs`: students try first instead of looking up the answer. Assignments
  state the goal, not the exact change.
- **Students use Rancher Desktop on Windows** with the dockerd (moby) engine:
  it provides `docker compose`.
- **`ANSIBLE_CONFIG=.` on acs**: Windows bind mounts look world-writable, and
  Ansible skips `./ansible.cfg` in a world-writable directory. An explicit
  `ANSIBLE_CONFIG` bypasses that check, so students can clone on Windows.
- **LF line endings via `.gitattributes`**: Git for Windows checks out CRLF by
  default, which breaks the shell scripts in the containers.
- **Explicit `interpreter_python = /usr/bin/python3`** in exercise
  `ansible.cfg` files, introduced in exercise 01: it removes the discovery
  warning and keeps the interpreter fixed, unlike `auto_silent`, which only
  hides the warning.
- **Builds without provenance attestations** (`provenance: false`): they give
  every build a new image ID, so `docker compose up -d --build` would recreate
  all containers after any change. The images stay local, where nobody
  verifies provenance.
- **Exercise 02 covers concepts taught orally** (`become`, `group_vars`,
  loops, conditionals): the students learned them in class without exercises.
  Exercises for them may come before it later.
- **Plain-text `vault.yml` in exercise 02**: Vault isn't taught yet, but the
  `vault_` variables already follow its convention, so a later exercise only
  has to encrypt the file.
- **Plain-text `ansible_become_password` in `group_vars`** when a play needs
  root: `ansible` needs its password for `sudo`, and the command stays
  `ansible-playbook playbook.yml` without prompts.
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
- **From exercise 05, an exercise may start from an empty directory** with
  only `README.md`: by then students know the boilerplate (`ansible.cfg`,
  inventory, `group_vars`), and writing it themselves shows they remember it.
  The README then states every requirement.
- **Exercise 05 uses `geerlingguy.nginx` 3.3.1**: it works on Rocky 9 and is
  idempotent. Students first search and compare roles themselves, then all
  use this one for a common base. Its `meta/main.yml` lists no EL platforms,
  which makes a good discussion on metadata versus testing.
- **`.ansible-lint` excludes `~/.ansible/roles/`** in exercise 05:
  `ansible-lint` also lints installed Galaxy roles, and code you don't
  maintain isn't yours to fix.
- **Exercise instructions in English**, matching Ansible docs and module names.
- **Exercise structure**: each exercise starts from a working setup and asks
  one small change. The solution is the full exercise directory after that
  change. Every exercise has `playbook.yml` as its entry point, so students
  always know what to run. An exercise only uses concepts from itself and
  earlier exercises.
- **Markdown follows markdownlint and playbooks follow `ansible-lint` default
  rules**, including 80-character Markdown lines; warnings are fixed, not
  suppressed.
