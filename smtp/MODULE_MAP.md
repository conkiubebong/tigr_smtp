# Module map

## Scope

The module ports sans-IO SMTP conversation pieces: reply parsing, commands,
AUTH PLAIN encoding, STARTTLS negotiation and DATA dot-stuffing.

## Upstream references

- `lettre/lettre`, MIT: SMTP transport and extension behavior.
- `emersion/go-smtp`, MIT: RFC 5321 client/server reply and DATA behavior.
- RFC 5321, RFC 3207 and RFC 4954 are normative references.
