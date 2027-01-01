# Pokam Mail

Give your AI agent its own email inbox. It can search, read, draft, send, reply to, sort and delete email, and you decide how much it may do.

## Set up

1. Install this plugin in your AI app. In Claude Code:

   ```
   /plugin install pokam-mail --marketplace nordible/pokam-plugin
   ```

2. Sign in on the page that opens. Create a free inbox there, or use one you already have on Pokam Mail.
3. Choose the access: full, drafts only, or read only.

No key or password goes into this plugin. Steps for each app: https://pokam.app/connect

## What it can do in your name

With **full access**, your AI app can act for you in the one inbox you connect:

- **Send email.** `send_email`, `reply_to_email` and `send_draft` send at once to the people your app names, with attachments if you ask for them. Sent email can't be taken back.
- **Delete email.** `delete_emails` moves email to the deleted items. You can get it back from there.
- **Change email.** `mark_emails` marks email as read, unread or starred. `move_emails` moves it to another folder.

With **drafts only**, it can read email and save drafts, but it can't send, delete, move or mark anything. With **read only**, it can only read. You choose the access when you sign in, and the mail server enforces it.

It can't pay for anything, publish anything on the web, or change your password or who has access.

## All tools

| Access | Tools |
| --- | --- |
| Read only | `get_inbox`, `search_emails`, `read_email`, `read_conversation`, `download_attachment` |
| Drafts only | The tools above and `save_draft` |
| Full | The tools above and `send_email`, `reply_to_email`, `send_draft`, `mark_emails`, `move_emails`, `delete_emails` |

## Try it

- "Check my inbox. Who is waiting for an answer?"
- "Find the newest invoice and tell me when it is due."
- "Save a friendly reply to the last email as a draft."

## What it connects to

The plugin contains one short skill and the address of one server, `https://pokam.app/mcp`. It runs no code on your computer. Your app sends its requests to that server, such as search words and the emails it writes, and gets back email from the one inbox you chose. Privacy policy: https://pokam.app/privacy

To end a connection, open Settings in your Pokam webmail and delete the app password with the name of your app. It stops working at once.

## Help

https://pokam.app/contact

Pokam Mail is made by Nordible Solutions.

## For developers

The `claude` folder holds the plugin for Claude. The files beside it are for the other apps. The skill, the server address, the license and the setup text are in both places, so change them together.
