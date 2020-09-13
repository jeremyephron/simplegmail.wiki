# simplegmail.Gmail

```python3
simplegmail.Gmail(client_secret_file='client_secret.json')
```

The Gmail class which serves as the entrypoint for the Gmail service API.

**Parameters:**
- `client_secret_file`: *str* <br/>
The name of the user's client secret file. Default to "client_secret.json" if not provided.

---

```python3
Gmail.send_message(sender, to, subject='', msg_html=None, msg_plain=None, cc=None, bcc=None, attachments=None, signature=False, user_id='me')
```

Sends an email.

**Parameters:**
- `sender`: *str* <br/>
The email address the message is being sent from.
- `to`: *str* <br/>
The email address the message is being sent to.
- `subject`: *str* <br/>
The subject line of the email.
- `subject`: *str* <br/>
The subject line of the email.
- `subject`: *str* <br/>
The subject line of the email.
- `subject`: *str* <br/>
The subject line of the email.
- `subject`: *str* <br/>
The subject line of the email.
- `subject`: *str* <br/>
The subject line of the email.