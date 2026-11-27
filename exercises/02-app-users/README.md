# Exercise 02: Application users

## Goal

Create the groups and users of an application from one variable, each user
with a `db.pass` file holding their database password.

## Concepts

- **`become`**: runs tasks as root through `sudo`. User `ansible` needs its
  password for `sudo`, which Ansible takes from `ansible_become_password`.
- **`group_vars/all/`**: variables in these files apply to every host.
  `vars.yml` holds `ansible_become_password` and `app_groups`, and
  `vault.yml` holds the passwords `app_groups` refers to.
- **`ansible.builtin.group` and `ansible.builtin.user`**: create groups and
  users, with a fixed GID or UID.
- **`ansible.builtin.copy`**: with `content`, writes text to a file, with the
  given `owner`, `group` and `mode`.
- **Loops**: `loop` repeats a task for each item of a list. In
  `loop_control`, `label` sets what the output shows per item, `loop_var`
  names the item variable (default `item`) and `index_var` names a variable
  holding the item's position, counting from 0.
- **`ansible.builtin.include_tasks`**: runs the tasks of another file. With
  `loop`, it runs them once per item, so a loop in the included file becomes
  a nested loop. Each loop then needs its own `loop_var`, or the inner `item`
  hides the outer one.
- **Conditionals**: `when` skips a task, or one loop item, when its condition
  is false.

## Start

```bash
ssh -p 2220 ansible@localhost
cd exercises/02-app-users
ansible-playbook playbook.yml
```

The play shows the groups in `app_groups`.

## Assignment

Extend the playbook so each host gets, for every enabled group in
`app_groups`:

1. The group, with GID `base_uid`.
2. Its users, with the group as primary group. The users get the UIDs after
   `base_uid` in list order: `base_uid + 1`, `base_uid + 2`, and so on.
3. A file `db.pass` in each user's home directory, holding their
   `db_password`. Only the user can read or write it. A user without a
   `db_password` gets no file.

Disabled groups and their users don't get anything. Show only the group or
user name per loop item in the output.

Requirement: use nested loops. The playbook loops over the groups with
`include_tasks`, and the users of a group are handled in a loop inside the
included tasks.

## Expected result

On both nodes, for example on `node1`:

```bash
ssh -p 2221 ansible@localhost
id alice                # uid=2001(alice) gid=2000(developers) ...
id frank                # no such user
sudo sh -c 'ls -l /home/*/db.pass'
```

```text
-rw-------. 1 alice developers ... /home/alice/db.pass
-rw-------. 1 bob   developers ... /home/bob/db.pass
-rw-------. 1 carol analysts   ... /home/carol/db.pass
-rw-------. 1 erin  operations ... /home/erin/db.pass
```

Running the playbook again reports `changed=0` for both hosts.
