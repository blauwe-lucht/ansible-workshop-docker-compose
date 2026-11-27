# Exercise 04: An nginx role

## Goal

Turn a playbook with included task files into a reusable role, then use that
role to run two websites on each node.

## Concepts

- **Role**: a directory with everything for one job, in fixed subdirectories:

  ```text
  roles/nginx/
  ├── defaults/main.yml    default values of the role's variables
  ├── handlers/main.yml    handlers
  ├── tasks/main.yml       the tasks; the entry point of the role
  ├── templates/           templates for ansible.builtin.template
  └── vars/main.yml        values a user isn't meant to change
  ```

  Only the directories you need have to exist. Ansible looks in `roles/`
  next to the playbook.
- **Using a role**: `roles:` in a play runs a role before the play's
  `tasks`. `ansible.builtin.include_role` runs a role as a task, so you can
  use `loop` on it.
- **Role variables**: values in `defaults/main.yml` are the easiest to
  override. Pass other values with `vars:` where you use the role.
  `ansible-lint` requires role variables to start with the role name, such as
  `nginx_`.
- **Files in a role**: tasks in a role find templates in the role's
  `templates/` directory and other task files in its `tasks/` directory,
  without a path.
- **`import_tasks` and `include_tasks`**: `import_tasks` adds the tasks when
  the playbook is loaded, `include_tasks` when the task runs. Only
  `include_tasks` works with `loop`.
- **Roles used twice**: Ansible runs a role only once per play, unless each
  use has different variables.
- **Handlers run once**: however many tasks notify a handler, it runs once at
  the end of the play.

## Start

```bash
ssh -p 2220 ansible@localhost
cd exercises/04-nginx-role
ansible-playbook playbook.yml
curl http://node1:8080
```

The play installs nginx and sets up one website on port 8080 with
`tasks/*.yml` and `templates/`.

## Assignment

### Step 1: Convert to a role

Move everything the play does into a role `nginx`:

1. The play only uses the role: no tasks, handlers or variables of its own.
2. Tasks, handlers, templates and default values each live in their place in
   the role.
3. `ansible-lint` passes.

The role changes how the playbook is organized, not what it does. The nodes
are already set up from the start, so the first run with your role shows
`changed=0`.

### Step 2: Run two websites

Make the role reusable and use it twice, so each node runs two websites:

| Site       | Port | Title            |
|------------|------|------------------|
| `workshop` | 8080 | Ansible workshop |
| `docs`     | 8081 | Workshop docs    |

How nginx runs several websites:

- One nginx service serves all sites. At start, `/etc/nginx/nginx.conf` loads
  every `*.conf` file in `/etc/nginx/conf.d/`.
- Each site gets its own file there, with a `server` block that `listen`s on
  the site's port and serves files from the site's `root` directory.
- Each site needs its own config file, port and `root` directory; otherwise
  one site overwrites or hides the other.
- After a config change, nginx needs a reload to read it.

Reset the nodes before you run step 2; see "Reset the nodes" in the main
README. Ansible only manages what's in the playbook, so the `site.conf` from
step 1 would stay behind. It also uses port 8080, and nginx would keep serving
it instead of `workshop` with only a warning.

## Expected result

`ansible-lint` passes, and each node serves both sites:

```bash
curl http://node1:8080   # ... <h1>Ansible workshop</h1> ...
curl http://node1:8081   # ... <h1>Workshop docs</h1> ...
```

A second run shows `changed=0` for both hosts.
