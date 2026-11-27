# Exercise 07: Delegation

## Goal

Repair a web server playbook whose checks and report run on the control node,
so that it passes `ansible-lint`, writes one correct report and also checks
the sites from the other nodes.

## Concepts

- **`delegate_to`**: runs a task on another host than the one it's for. The
  task still belongs to the original host: `inventory_hostname` and the other
  variables are that host's, but the connection goes to the delegated host.
  The output shows both, as `[node1 -> node2]`.
- **`local_action`**: an older shorthand for a task delegated to `localhost`.
  The module and its arguments go into one string.
- **Implicit `localhost`**: Ansible knows `localhost` without an inventory
  entry, and runs tasks on it without SSH. On `acs`, that's `acs` itself.
- **`become` on a delegated task**: `become` applies on the host the task runs
  on, so a delegated task runs as root there too.
- **Several plays in one playbook**: each play has its own `hosts` and
  keywords, and the plays run in order.
- **`hostvars`**: the variables and facts of every host, such as
  `hostvars['node1']['ansible_facts']`. A later play can read the facts an
  earlier play gathered.
- **`groups` and `ansible_play_hosts`**: `groups['all']` lists every host in
  the inventory, and `ansible_play_hosts` the hosts of the current play.

## Start

Reset the nodes first, so the sites from exercise 05 are gone; see "Reset the
nodes" in the main README.

```bash
ssh -p 2220 ansible@localhost
cd exercises/07-delegation
ansible-playbook playbook.yml
ansible-lint
ls -l ~/nodes-report.txt
cat ~/nodes-report.txt
```

The play runs, but `ansible-lint` reports violations, and the report on `acs`
shows a single node.

## Assignment

### Step 1: Where does a task run?

Find in the output which tasks run on the nodes and which on `acs`. Then make
`ansible-lint` pass; the tasks still run where they ran before.

### Step 2: The report belongs to you

The report in your home directory on `acs` is owned by `root`. Find out why,
and make sure it's owned by `ansible`, while the tasks on the nodes still run
as root.

### Step 3: One report for all nodes

Run the play a few times and watch the report and the `changed` count. Make
the report list every node, one line each, and leave it unchanged on the
second run.

### Step 4: Check from the neighbour

The play checks each site from `acs`. Also check it from every other node,
so you know the nodes can reach each other. The check keeps working when you
add a node to the inventory.

Finally, think about this: why does `ansible-lint` prefer `delegate_to` over
`local_action`? Try the other ways to write a `local_action` task, and
compare them with the other tasks in the playbook.

## Expected result

The output shows where each check runs:

```text
TASK [Check the site] **********************************************************
ok: [node1 -> localhost]
ok: [node2 -> localhost]

TASK [Check the site from the other nodes] *************************************
ok: [node1 -> node2] => (item=node2)
ok: [node2 -> node1] => (item=node1)
```

The report on `acs` lists both nodes and is owned by `ansible`:

```bash
$ ls -l ~/nodes-report.txt
-rw-r--r--. 1 ansible ansible 34 ... /home/ansible/nodes-report.txt
$ cat ~/nodes-report.txt
node1: Rocky 9.8
node2: Rocky 9.8
```

A second run shows `changed=0` for every host, and `ansible-lint` passes.
