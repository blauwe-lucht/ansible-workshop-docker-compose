# Ansible workshop

A lab with one Ansible Control Server (`acs`) and four managed nodes
(`node1` to `node4`), all on Rocky Linux 9.

## Start the lab

```bash
docker compose up -d --build
```

## Log in

All machines run systemd and behave like VMs.
Log in as `ansible` with password `ansible`:

```bash
ssh -p 2220 ansible@localhost   # acs
ssh -p 2221 ansible@localhost   # node1
ssh -p 2222 ansible@localhost   # node2
ssh -p 2223 ansible@localhost   # node3
ssh -p 2224 ansible@localhost   # node4
```

On `acs`, the exercises are in `~/exercises`. Edit the files on your own
machine or inside `acs`.

| Host  | IP          |
|-------|-------------|
| acs   | 172.30.0.10 |
| node1 | 172.30.0.11 |
| node2 | 172.30.0.12 |
| node3 | 172.30.0.13 |
| node4 | 172.30.0.14 |

On Linux you can also reach the machines directly on their IP,
e.g. `ssh ansible@172.30.0.11`.

## Windows (Rancher Desktop)

- Select the **dockerd (moby)** container engine in Rancher Desktop.
- Clone the repo anywhere, e.g. on `C:\git`.

## Exercises

1. [Ping your hosts][ex1]: control and managed nodes, inventory,
   `ansible.cfg`, playbook, ping, Python interpreter.
2. [Application users][ex2]: `become`, `group_vars`, users, groups and
   files, nested loops with `include_tasks`, conditionals.
3. [Health report][ex3]: `command` vs `shell`, pipefail, `register`,
   `changed_when`, `failed_when`, `argv`, modules first, `ansible-lint`.
4. [An nginx role][ex4]: role layout, `defaults`, role variables, using a
   role twice with different variables.
5. [A role from Galaxy][ex5]: choosing a role, `requirements.yml`, role
   variables, `.ansible-lint`; a project from scratch.
6. [Vault][ex6]: encrypted values and files, retrieving secrets, vault password
   file and alternatives, `no_log`.
7. [Delegation][ex7]: `delegate_to`, `local_action`, implicit `localhost`,
   `become` on delegated tasks, several plays, `hostvars`.
8. [Refactoring][ex8]: infra tests with `verify.yml`, `assert`, test first,
   code smells, small steps with commits, `changed=0` on a rerun.
9. [Two WordPress sites][ex9]: inventory groups, a reverse proxy, a
   database server, collections; a final project from scratch.

[ex1]: exercises/01-ping/README.md
[ex2]: exercises/02-app-users/README.md
[ex3]: exercises/03-health-report/README.md
[ex4]: exercises/04-nginx-role/README.md
[ex5]: exercises/05-galaxy-role/README.md
[ex6]: exercises/06-vault/README.md
[ex7]: exercises/07-delegation/README.md
[ex8]: exercises/08-refactoring/README.md
[ex9]: exercises/09-wordpress/README.md

## Reset the nodes

Recreate the nodes to undo everything Ansible or you changed on them:

```bash
docker compose up -d --force-recreate node1 node2 node3 node4   # all nodes
docker compose up -d --force-recreate node1                     # one node
```

`acs`, the exercises and the SSH key stay as they are.

The nodes get new host keys, so `ssh` from your own machine warns that the host
key changed. Remove the old key and log in again:

```bash
ssh-keygen -R "[localhost]:2221"   # node1 via port
ssh-keygen -R 172.30.0.11          # node1 via IP
ssh-keygen -R "[127.0.0.1]:2221"   # node1 on Windows
```

## Stop the lab

```bash
docker compose down      # keeps the SSH key
docker compose down -v   # also removes the SSH key
```
