# Exercise 07: Delegation

## Goal

Make a web server playbook pass `ansible-lint`, give its reports on `acs` the
right owner, and check every site from the other nodes.

## Concepts

- **`delegate_to`**: runs a task on another host than the one it's for. The
  task still belongs to the original host: `inventory_hostname` and the other
  variables are that host's, but the connection goes to the delegated host.
  The output shows both, as `[node1 -> node2]`.
- **`local_action`**: an older shorthand for a task delegated to `localhost`,
  with its own syntax. You'll meet it in existing code. `delegate_to` is a
  keyword like any other, works on any task and sends it to any host.
- **Implicit `localhost`**: Ansible knows `localhost` without an inventory
  entry, and runs tasks on it without SSH. On `acs`, that's `acs` itself.
- **`become` on a task**: `become` works on a play and on a single task. It
  applies on the host the task runs on, so a delegated task in a play with
  `become: true` runs as root there too.
- **`ansible_play_hosts`**: the list of hosts in the current play.

## Start

Reset the nodes first, so the sites from exercise 05 are gone; see "Reset the
nodes" in the main README.

```bash
ssh -p 2220 ansible@localhost
cd exercises/07-delegation
ansible-playbook playbook.yml
ansible-lint
ls -l ~/report-*.txt
```

The play runs, but `ansible-lint` reports violations, and the reports on `acs`
are owned by `root`.

## Assignment

### Step 1: Where does a task run?

Find in the output which tasks run on the nodes and which on `acs`. Then make
`ansible-lint` pass; the tasks still run where they ran before.

### Step 2: The reports belong to you

The reports in your home directory on `acs` are owned by `root`. Find out
why, and make sure they're owned by `ansible`, while the tasks on the nodes
still run as root.

Remove the reports before you run the play again: a task that doesn't set an
owner leaves the owner of an existing file as it is.

### Step 3: Check from the neighbour

The play checks each site from `acs`. Also check it from every other node, so
you know the nodes can reach each other.

## Expected result

The output shows where each check runs:

```text
TASK [Check the site] **********************************************************
ok: [node1 -> localhost]
ok: [node2 -> localhost]

TASK [Check the site from the other nodes] *************************************
skipping: [node1] => (item=node1)
ok: [node1 -> node2] => (item=node2)
ok: [node2 -> node1] => (item=node1)
skipping: [node2] => (item=node2)
```

The reports on `acs` are owned by `ansible`:

```bash
$ ls -l ~/report-*.txt
-rw-r--r--. 1 ansible ansible 17 ... /home/ansible/report-node1.txt
-rw-r--r--. 1 ansible ansible 17 ... /home/ansible/report-node2.txt
$ cat ~/report-node1.txt
node1: Rocky 9.8
```

Your Rocky version may differ. `ansible-lint` passes.
