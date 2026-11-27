# Exercise 03: Health report

## Goal

Repair a server health report playbook written by an engineer who doesn't
really understand Ansible, so that it runs, passes `ansible-lint` and changes
nothing on the second run.

## Concepts

- **`ansible.builtin.command`**: runs a program directly, without a shell.
  Pipes (`|`), redirects (`>`), `;` and variables like `$HOME` don't work:
  they reach the program as plain arguments. With `argv`, each list item is
  exactly one argument.
- **`ansible.builtin.shell`**: runs the command through a shell, so pipes and
  `;` work. Use it only when you need those.
- **Pipefail**: a pipe returns the result of its last command, so an earlier
  failure goes unnoticed. `set -o pipefail` makes the pipe fail when any part
  fails; it needs `executable: /bin/bash` under `args`.
- **`register`**: saves a task's result in a variable, with `stdout`, `stderr`
  and `rc` (return code).
- **`changed_when`**: decides when a task reports `changed`. Ansible can't
  tell whether a command changed anything, so it always says it did.
- **`failed_when`**: decides when a task fails. By default any return code
  other than 0 fails, but `grep` returns 1 for "no match" and 2 or more for
  real errors.
- **`ignore_errors`**: continues after a failed task, whatever the cause.
- **Modules first**: a module knows the current state and only changes what's
  needed. `ansible.builtin.file` with `state: touch` creates a file; it also
  updates the file's timestamps unless `access_time` and `modification_time`
  are `preserve`.
- **`ansible-lint`**: checks playbooks against best practices. Run it in the
  exercise directory; each rule has a name you can look up in its docs.

## Start

```bash
ssh -p 2220 ansible@localhost
cd exercises/03-health-report
ansible-playbook playbook.yml
ansible-lint
```

The play fails while counting processes, and `ansible-lint` reports
violations.

## Assignment

Fix the playbook step by step; run it after each fix:

1. Getting the uptime doesn't report `changed`.
2. The process count works.
3. The marker file `/tmp/report_done` is created by a module, and the second
   run leaves it unchanged.
4. A missing `PermitRootLogin` line doesn't fail the play, but a real error,
   such as an unreadable file, still does.
5. Run the play with a malicious value:

   ```bash
   ansible-playbook playbook.yml -e 'log_dir="/tmp; echo pwned"'
   ```

   It runs `echo pwned` on the nodes. Make sure the value can only ever be a
   directory name.
6. The engineer's check for failed services at the end of the playbook
   works, and the report shows the number of failed services.

Use `command` or `shell` only where no module does the job.

## Expected result

`ansible-lint` passes, and the play prints the report for both hosts:

```text
TASK [Show the report] *********************************************************
ok: [node1] => {
    "msg": [
        "Uptime:  08:18:46 up 10 days, 23:22,  2 users,  load average: ...",
        "Processes: 14",
        "Root login: not set",
        "Log directory size: 524K",
        "Failed services: 0"
    ]
}
```

A second run shows `changed=0` for both hosts. With the malicious value from
step 5, the task fails with `No such file or directory`.
