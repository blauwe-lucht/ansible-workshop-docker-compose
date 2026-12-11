# Exercise 06: Vault

## Goal

Encrypt the secrets of the application users project from exercise 02, so
they can safely be stored in Git, and keep them out of Ansible's output.

## Concepts

- **Ansible Vault**: encrypts secrets with a password you choose. Ansible
  decrypts them when it needs them, if it knows the vault password.
- **`ansible-vault encrypt_string`**: encrypts one value. With
  `--stdin-name vault_alice_db_password`, it asks for the value and prints a
  variable you paste into a vars file in place of the plain value:

  ```yaml
  vault_alice_db_password: !vault |
            $ANSIBLE_VAULT;1.1;AES256
            6137383235...
  ```

  Type the value, don't press Enter, and press Ctrl-D twice: an Enter becomes
  part of the secret. Typing the value instead of passing it as an argument
  keeps it out of your shell history.
- **`ansible-vault encrypt`, `view` and `edit`**: encrypt a whole file, show
  its decrypted content, or open it decrypted in an editor and encrypt it
  again on save.
- **Encrypted files in tasks**: `ansible.builtin.copy` with `src` pointing to
  an encrypted file decrypts it on the fly. `src` is looked up in `files/`
  next to the playbook.
- **`vault_password_file`**: a setting in `ansible.cfg` that points to a file
  holding the vault password. Keep that file outside the project, readable
  only by you, and never put it in Git.
- **`vault_` prefix**: the encrypted variables start with `vault_`, and
  `vars.yml` refers to them, as `app_groups` already does. You can then still
  find every variable with `grep`, even though its value is encrypted.
- **`--diff`**: shows what a task changes in a file, including its content.
- **`no_log: true`**: hides a task's arguments and result from the output.
- **Ad-hoc commands**: `ansible` runs a single module on hosts from the
  inventory, without a playbook, for example
  `ansible node1 -m ansible.builtin.ping`. `-a` passes the module's
  arguments, as in `ansible node1 -m ansible.builtin.ping -a "data=hello"`.
  It uses `ansible.cfg` and the variables from `group_vars`, like a
  playbook.

## Start

```bash
ssh -p 2220 ansible@localhost
cd exercises/06-vault
ansible-playbook playbook.yml
grep -r password group_vars
```

The project is the result of exercise 02. The play runs, and `grep` shows
the passwords in plain text: the database passwords in
`group_vars/all/vault.yml` and the `sudo` password in `vars.yml`.

## Assignment

### Step 1: Encrypt the secrets

This step is completely manual. Don't create a playbook for it.

Start by choosing a vault password and put it in a file in your home directory on
`acs`. Point `ansible.cfg` to that file. Then encrypt every secret separately:

1. Each database password in `vault.yml`.
2. The `sudo` password: it comes from the vault too, through a `vault_`
   variable.

The play still runs, and `grep -r password group_vars` shows no plain
passwords: only `!vault` values and references to `vault_` variables.

### Step 2: Encrypt a secret file

The application needs a TLS private key on each node. Create one manually on `acs`:

```bash
mkdir files
openssl genpkey -algorithm ed25519 -out files/app.key
```

Encrypt the file as a whole using `ansible-vault`, and extend the playbook to deploy it to
`/etc/pki/tls/private/app.key` on each node, owned by `root` and readable
and writable only by `root`.

### Step 3: Retrieve a secret

Erin forgot her database password. Find its plain text on `acs` with an
ad-hoc ansible command, without running the playbook or logging in on a node. Find
out why `ansible-vault view` works on `files/app.key` but not on `vault.yml`.

### Step 4: Without a password file

A password file is convenient, but anyone who can read it can decrypt your
secrets. Manually remove the file and the setting, and search the Ansible docs for
another way to give Ansible the vault password. Make sure the password isn't stored
anywhere on `acs`. Check that `ansible-lint` still works: it needs the vault
password too.

### Step 5: Change a password

Manually change Bob's database password to a new value.
Encrypt the new value with the same vault password as the other secrets:
Ansible can't decrypt a value encrypted with another one.
Check the new value using the method you found in step 3.
The next playbook run only changes Bob's `db.pass`.

### Step 6: Keep secrets out of the output

Change a password again, and run the playbook with `--diff`. The output shows
the old and the new password in plain text, even though the vault encrypts
them. Reset a node, see "Reset the nodes" in the main README, and run the
play with `--diff` again: the output shows the TLS key too.

Change the playbook to make sure the output shows neither.

Finally, think about this: when do you encrypt a single value, and when a
whole file?

## Expected result

- `grep -r password group_vars` shows no plain passwords, and
  `head -1 files/app.key` shows `$ANSIBLE_VAULT;1.1;AES256`.
- On each node, `sudo openssl pkey -in /etc/pki/tls/private/app.key -noout`
  succeeds, and `sudo ls -l /etc/pki/tls/private/app.key` shows
  `-rw-------. 1 root root`.
- Running the play asks for the vault password, and nothing on `acs` stores
  it.
- After changing Bob's password, the run shows `changed=1` for both hosts.
- With `--diff`, the output shows no passwords and no key.
- A second run shows `changed=0`, and `ansible-lint` passes.
