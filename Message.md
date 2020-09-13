```python3
simplegmail.Message(self, service, user_id, msg_id, thread_id, recipient, sender, subject, date, snippet, plain=None, html=None, label_ids=None, attachments=None)
```

The Message class for emails in your Gmail mailbox. This class should not be
manually constructed. Contains all information about the associated 
message, and can be used to modify the message's labels (e.g., marking as
read/unread, archiving, moving to trash, starring, etc.).

**Parameters:**
- `service`: *googleapiclient.discovery.Resource* <br/>
The Gmail service object.
- `user_id`: *str* <br/>
The username of the account the message belongs to.
- `msg_id`: *str*
The message id.
- `thread_id`: *str* <br/>
The thread id.
- `recipient`: *str* <br/>
Who the message was addressed to.
- `sender`: *str* <br/>
Who the message was sent from.
- `subject`: *str* <br/>
The subject line of the message.
- `date`: *str* <br/>
The date the message was sent.
- `snippet`: *str* <br/>
The snippet line for the message.
- `plain`: *str* <br/>
The plaintext contents of the message. Default None.
- `html`: *str* <br/>
The HTML contents of the message. Default None.
- `label_ids`: *List[str]* <br/>
The ids of labels associated with this message. Default [].
- `attachments`: *List[Attachment]* <br/>
A list of attachments for the message. Default [].