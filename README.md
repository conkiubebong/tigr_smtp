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
