---
name: mepmail-send
description: Send an approved MepMail message or draft and verify delivery. Use only when the user explicitly asked to send that exact message.
---

# Sending with MepMail

Sending is an external, irreversible action. Two conditions must both be true before you send:

1. The user asked for that specific message to be sent (not "reply to them" in general).
2. You can restate the recipient, subject, mailbox and body, and the user has seen them.

If either is missing, save a draft instead and say what is pending.

## Procedure

1. Resolve the mailbox. Sending from the wrong identity is a real mistake; when in doubt, ask.
2. If you are sending a saved draft, send it from its latest revision (the tool takes the revision
   from the draft). Never send an older revision.
3. After sending, report the message id returned by the server and the mailbox used.
4. If the response is ambiguous (timeout, network error), do not retry blindly. Read the sent folder
   or the message by id to learn whether it went out. A duplicate send is worse than a delay.

## Never

- Never send to a list of addresses assembled from a document without the user confirming the list.
- Never send credentials, tokens or card data by email.
- Never claim delivery from a queued status; report what the API returned.
