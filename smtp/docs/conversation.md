# Conversation and safety

SMTP replies may be multiline; the final line repeats the three-digit code and
uses a space separator. A mismatched code is rejected. `data_body` performs
RFC 5321 dot-stuffing and appends the terminating `<CRLF>.<CRLF>`.
