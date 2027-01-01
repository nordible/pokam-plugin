# Pokam Mail

Give your AI agent its own email inbox. It can search, read, draft, reply to and send email, and you decide how much it may do.

## Set up

1. Install this plugin in your AI app. In Claude Code:

   ```
   /plugin install pokam-mail --marketplace nordible/pokam-plugin
   ```

2. Sign in on the page that opens. Create a free inbox there, or use one you already have on Pokam Mail.
3. Choose the access: full, drafts only, or read only.

No key or password goes into this plugin. Steps for each app: https://pokam.app/connect

## What it can do

| Access | Tools |
| --- | --- |
| Read only | `get_inbox`, `search_emails`, `read_email`, `read_conversation`, `download_attachment` |
| Drafts only | The tools above and `save_draft` |
| Full | The tools above and `send_email`, `reply_to_email`, `send_draft`, `mark_emails`, `move_emails`, `delete_emails` |

`delete_emails` moves email to the deleted items, where you can get it back.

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
