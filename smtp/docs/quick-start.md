# Quick start

Send commands returned by `ehlo`, `mail_from`, `rcpt_to` and `data_start` over
your transport, parse server bytes with `smtp_reply`, then send `data_body`.
Upgrade the transport only after a successful `STARTTLS` reply.
