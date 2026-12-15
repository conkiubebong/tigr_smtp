# tigr_smtp

Sans-IO SMTP/ESMTP reply parser and command builder for greeting, STARTTLS,
AUTH PLAIN, envelope, and dot-stuffed message submission. It never opens a
socket or stores credentials.

See [the documentation](smtp/docs/README.md).

## Install

```sh
daomai install tigr_smtp
```

## Import

```python
import smtp
```

## Origin

lettre/lettre (MIT) and emersion/go-smtp (MIT)

## Capabilities

- `smtp_reply`: parses single- and multi-line SMTP replies.
- `ehlo`, `starttls`, `auth_plain`: builds extension and authentication
  commands without retaining credentials.
- `data_body`: dot-stuffs message data and terminates DATA safely.

Runtime: DaoMai/Tigr on Windows x64; no third-party module dependencies. The
caller owns sockets, TLS, credential lifetime and server policy.
