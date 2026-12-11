# Exercise 08: Refactoring

## Goal

Make a working web server playbook easy to change, without changing what it
does on the nodes, and prove that with tests you write first.

## Concepts

- **Refactoring**: changing the structure of code without changing its
  behavior. Fixing a bug or adding a feature changes behavior; do that in a
  separate step, so you always know which change broke what.
- **Infra tests**: a playbook such as `verify.yml` that checks the nodes from
  the outside, the way a user sees them. It checks the result, not the
  code.
- **Characterization tests**: tests that describe what the code does today,
  written before you change it. They're your safety net.
- **Test behavior, not implementation**: the test holds its own expected
  values, such as ports and titles, typed out. If it read them from the
  playbook's variables, a site you dropped by mistake would drop out of the
  test too. Duplication is fine in tests.
- **A test that never fails proves nothing**: break something on purpose and
  see the test fail.
- **Test first**: for a new feature, first add a test, watch it fail, then
  make it pass.
- **`ansible.builtin.assert`**: fails a task unless every condition in `that`
  is true.
- **Jinja expressions in `that`**: like `when`, each condition in `that` is
  already a Jinja expression, so it takes no `{{ }}`. Join strings with `~`,
  such as `'Served by ' ~ inventory_hostname`.
- **`return_content: true`** on `ansible.builtin.uri`: puts the page in the
  result's `content`.
- **`register` with `loop`**: the registered variable holds a list in
  `results`, one result per item. Each result's `item` is the loop item.
- **Idempotent**: running a play again leaves the nodes in the same state.
  That doesn't make every run harmless: a play that restarts a service on
  every run is idempotent, yet interrupts the service each time. A play that
  only changes what needs changing shows `changed=0` on nodes that are
  already set up.
- **`--check --diff`**: shows what a run would change, without changing it.
- **Code smells**: signs that code is hard to change, such as duplicated
  tasks, values typed out in several places, tasks for one host only, and
  tasks that change something on every run. `ansible-lint` doesn't find them.
- **Small steps**: change one thing, run the playbook and the tests, and
  commit on your own machine while everything is green. If a step goes
  wrong, `git restore` takes you back.

## Start

Reset the nodes first, so the sites from previous exercises are gone; see
"Reset the nodes" in the main README.

```bash
ssh -p 2220 ansible@localhost
cd exercises/08-refactoring
ansible-playbook playbook.yml
ansible-lint
curl http://node1:8080
curl http://node2:8081
```

The play sets up two sites on each node, and `ansible-lint` passes. Each home
page names the node and its datacenter: `node1` is in Amsterdam, `node2` in
Rotterdam.

## Assignment

### Step 1: Write the safety net

Write `verify.yml`, a playbook that checks from `acs` that each node serves:

| Port | Title            |
|------|------------------|
| 8080 | Ansible workshop |
| 8081 | Workshop docs    |

and that each home page shows `Served by <node> in <datacenter>.` Run it
with `ansible-playbook verify.yml`.

Prove that the test can fail: stop nginx on `node1`, or change a title on
`node2`, and run `verify.yml`. Run `playbook.yml` to repair the node, check
that `verify.yml` passes again, and commit your changes to Git.

### Step 2: Find the smells

Read `playbook.yml` and list what makes it hard to change. For each *code smell*,
think about what you'd have to edit to add a site or a node.

### Step 3: Refactor

Remove the smells, one at a time. When you're done, adding a site or a node
means adding data, not tasks. After each change:

1. `ansible-playbook playbook.yml --check --diff` shows no changes to files:
   your play would leave the nodes as they are.
2. `ansible-playbook playbook.yml` runs, and `verify.yml` passes.
3. `ansible-lint` passes, and you commit.

Leave the behavior alone, even where it's wrong: that's for step 4.

### Step 4: Fix the behavior

The play restarts nginx on every run, which interrupts the sites, and it
never reports `changed=0`. Make it restart nginx only when that's needed.
`verify.yml` keeps passing, and a second run shows `changed=0`. Commit.

### Step 5: Add a site, test first

Add a third site to each node:

| Port | Title        |
|------|--------------|
| 8082 | Workshop API |

First extend `verify.yml` and watch it fail. Then change the playbook until
it passes. How many lines did you need, compared with the playbook at the
start?

Finally, think about this: would a role, as in exercise 04, make this
playbook easier to change, or harder?

## Expected result

Each node serves three sites:

```bash
curl http://node1:8080   # ... <h1>Ansible workshop</h1> ... Amsterdam ...
curl http://node1:8081   # ... <h1>Workshop docs</h1> ... Amsterdam ...
curl http://node2:8082   # ... <h1>Workshop API</h1> ... Rotterdam ...
```

`ansible-playbook verify.yml` passes for both hosts. A second run of
`playbook.yml` shows `changed=0` for both hosts, and `ansible-lint` passes.
Your Git history shows one commit per green step.
