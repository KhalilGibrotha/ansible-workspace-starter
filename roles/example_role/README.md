# example_role

Creates a directory and writes a marker file into it. It exists to practice
the lint, run and test loop; replace it with your own role.

## Variables

| Variable | Default | Description |
|---|---|---|
| `example_role_dest` | `/tmp/example_role` | Directory the role creates and writes into |
| `example_role_message` | `Managed by Ansible` | Content of `marker.txt` |

## Change Risk

Low: creates one directory and one file, idempotent, no service impact.
Record your organization's risk classification here for real roles.

## Testing

`molecule test` from the repository root runs the `default` scenario
against the workspace itself.
