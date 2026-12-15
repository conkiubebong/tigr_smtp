# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| Reply parsing | `smtp_reply` | windows-x64 |
| ESMTP/STARTTLS commands | `ehlo`, `starttls` | windows-x64 |
| AUTH PLAIN and DATA | `auth_plain`, `data_body` | windows-x64 |

Public import: `smtp`; install with `daomai install tigr_smtp`. Direct
dependencies: none. Network I/O and TLS are intentionally outside the module.

## Scope

The module ports sans-IO SMTP conversation pieces: reply parsing, commands,
AUTH PLAIN encoding, STARTTLS negotiation and DATA dot-stuffing.

## Upstream references

- `lettre/lettre`, MIT: SMTP transport and extension behavior.
- `emersion/go-smtp`, MIT: RFC 5321 client/server reply and DATA behavior.
- RFC 5321, RFC 3207 and RFC 4954 are normative references.
