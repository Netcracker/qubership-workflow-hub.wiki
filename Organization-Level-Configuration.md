
All of our “common” workflows rely on a standard set of secrets and variables defined at the organization level.  You don’t need to add these yourself if you’re under `Netcracker/*`; they’re already in place.

| Secret/Var              | Purpose                                                     |
| ----------------------- | ----------------------------------------------------------- |
| `CLA_ACCESS_TOKEN`      | Used by the CLA workflow to access the central CLA storage. |
| `MAVEN_USER`            | Username for publishing to Maven Central.                   |
| `MAVEN_PASSWORD`        | Password/token for publishing to Maven Central.             |
| `MAVEN_GPG_PRIVATE_KEY` | PGP key for signing Maven artifacts.                        |
| `MAVEN_GPG_PASSPHRASE`  | Passphrase for the GPG private key.                         |

_Originally from the root README_ :contentReference[oaicite:0]{index=0}
