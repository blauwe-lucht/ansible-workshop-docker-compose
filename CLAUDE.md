# Ansible workshop

Docker Compose lab for an Ansible workshop: `acs` (control node, Ansible via
pip) and `node1` to `node4` (managed nodes). All are Rocky Linux 9 with systemd,
SSH and static IPs, so they behave like VMs. See [README.md](README.md) for usage.

## Layout

- `compose.yml`, `acs/`, `node/`: the lab; `common/` holds the shared image
  setup.
- `exercises/NN-name/`: `README.md` (Goal, Concepts, Start, Assignment,
  Expected result) plus the full Ansible setup in its starting state,
  working or broken; from exercise 05 on, the README may be the only file.
  The entry point is always `playbook.yml`, run with
  `ansible-playbook playbook.yml`.
- `solutions/NN-name/`: the same directory after the assignment is done
  (no README).

## Exercise rules

- One or more steps per exercise, each with its own goal; related concepts
  may be combined.
- Never refer to the solution; state the goal, not the exact change.
- Only use concepts from the same or an earlier exercise, or taught in class.
- Test each exercise and solution on its nodes, then reset the nodes.
- Add each exercise to the list in README.md.
- Markdown passes markdownlint and playbooks pass `ansible-lint`, with
  default rules.

## Status

Exercise 01 (ping) is the blueprint and awaits the user's refinement.
Exercises 02 (application users), 03 (health report), 04 (nginx role), 05
(Galaxy role), 06 (Vault), 07 (delegation), 08 (refactoring) and 09
(WordPress, the final project) are done and tested.

- [decisions.md](decisions.md)
- [todo.md](todo.md)
