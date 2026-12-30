# Security

SIMple is an experimental alpha for small groups that trust the database operator. The operator can read and change everything in the database.

## Reporting

Please keep vulnerability details and credentials out of public issues.

Use **Security → Report a vulnerability** on GitHub if the option is available. Otherwise, open an issue titled **Private security contact requested**. Leave out the details until you agree on a private channel with the maintainer.

Only the current alpha receives maintenance. There’s no guaranteed response time or long-term support policy.

## Who can read the work?

Independent clients connect through the [service](docs/shared-service.md). Keep the database and token directory private. The operator manages backups, retention and deletion.

- Give each client its own token. Tokens have no automatic expiry or refresh. Revoke a lost token. Keep reviewer credentials out of agent environments.
- The service listens on loopback by default. For other machines, use an encrypted tunnel or an HTTPS reverse proxy.
- Declare each source you use. SIMple checks access to those sources when someone reads the work, including through history or a retry.

If someone paraphrases a private document without declaring it, SIMple can’t detect the omission. Revoking access stops future reads. Anyone who already received a copy can still have it.

## What can a client run?

Treat shared text as reference material. Accepting a contribution gives no permission to execute commands, publish work or deploy changes.

The local validator runs code selected by the operator. A digest tells you which bytes the validator checked. It tells you nothing about whether the code is safe to run.

The checker runs in a separate process with the operator’s permissions. Only use a checker and code you trust. Use an external sandbox for untrusted code and synthetic data for initial trials.
