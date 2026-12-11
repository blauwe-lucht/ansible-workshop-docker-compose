# Exercise 05: A role from Galaxy

## Goal

Choose an nginx role from Ansible Galaxy and use it to run the two websites
from exercise 04, in a project you set up from scratch.

## Concepts

- **Ansible Galaxy** ([galaxy.ansible.com](https://galaxy.ansible.com)):
  the public hub for roles and collections that others wrote. A role on
  Galaxy is named `namespace.role_name`, where the namespace is its author.
- **Roles and collections**: a collection bundles roles, modules and plugins.
  This exercise uses a single role.
- **`requirements.yml`**: lists the roles a project needs, each with a
  `name` and a `version`. Install them with
  `ansible-galaxy role install -r requirements.yml`. Pin the version, so a
  new release can't change your playbook's behavior unannounced.
- **Roles path**: Ansible installs and looks for roles in `roles/` next to the
  playbook and in `~/.ansible/roles`, among others.
  `ansible-config dump | grep ROLES_PATH` shows the full list.
- **Configuring a role**: you don't edit a role from Galaxy; you set its
  variables. Its `README.md` and `defaults/main.yml` list them.
- **`meta/main.yml`**: describes the role, including the platforms it
  supports.
- **Order in a play**: `roles:` run before `tasks:`.
- **`.ansible-lint`**: configures `ansible-lint` for a project.
  `exclude_paths` lists paths it skips, such as code you don't maintain.
- **Trust**: a role runs as root on your machines. Read its tasks before you
  use it.

## Start

The directory has only this README. You set up the whole project yourself in
step 2, like in the earlier exercises. Reset the nodes first, so the sites from
exercise 04 are gone; see "Reset the nodes" in the main README.

## Assignment

### Step 1: Choose a role

Search Galaxy for nginx roles. Compare two or three on:

- the date of the latest release and the activity in its repository;
- the number of downloads;
- the platforms in `meta/main.yml`: does it support Rocky Linux 9?
- how well its `README.md` documents the variables;
- whether it has tests.

Pick one and write down why. Then compare your choice with
`geerlingguy.nginx`: that's the role we'll use for step 2.

### Step 2: Build the project

In this directory, create a project with `playbook.yml` as the entry point.
Pin `geerlingguy.nginx` version 3.3.1 in a `requirements.yml`, and install
it before you run the playbook. The project:

1. Uses the role to run two sites on each node:

   | Site       | Port | Title            |
   |------------|------|------------------|
   | `workshop` | 8080 | Ansible workshop |
   | `docs`     | 8081 | Workshop docs    |

2. Gives each site a home page with its title and the host's name, like in
   exercise 04.
3. Removes nginx's default site, so port 80 doesn't answer.
4. Passes `ansible-lint` without changes to the Galaxy role.

Finally, think about this: when would you write your own role, as in
exercise 04, and when would you use one from Galaxy?

## Expected result

```bash
curl http://node1:8080   # ... <h1>Ansible workshop</h1> ...
curl http://node1:8081   # ... <h1>Workshop docs</h1> ...
curl http://node1:80     # curl: (7) Failed to connect ...
```

The same goes for `node2`. A second run shows `changed=0` for both hosts,
and `ansible-lint` passes.
