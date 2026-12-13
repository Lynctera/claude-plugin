# Lynctera

Work with your Lynctera cases from a conversation with Claude. Lynctera runs structured work for professional firms as
cases: reviews of documents, research briefs, and matters kept as records. This plugin teaches Claude how cases,
email, commitments and your daily inbox work in Lynctera, through the Lynctera connector, so it opens the right kind
of case, follows its run, drafts replies in your voice for you to send, checks what you owe and are owed, and sends you
to the right page in Lynctera for the steps that happen there.

## What it needs

**The Lynctera connector**, from Claude's connector directory (search for **Lynctera**), added to your Claude account
first. The plugin does not add it for you. You sign in with your Lynctera account, and the connector acts only as you, in the workspaces you already belong to, and only within the
tool families your workspace's administrator has turned on (in Lynctera, under Integrations › AI assistants). A skill
whose tools your workspace has not turned on tells you so rather than doing the job another way.

**Skills turned on in Claude.** Under **Settings › Capabilities**, turn on **Code execution and file creation** (called
**Create and edit files** in the newer layout). On a Claude Team or Enterprise plan, an owner turns on **Cloud code
execution and file creation** and **Skills** (being renamed **Plugins**) under **Policy** in Organization settings.
Without them, plugins do not load in Claude.

## What it contains

- **Seven skills** that teach Claude how Lynctera works:
  - `lynctera-cases`: choosing a kind of case, opening it, getting documents in, starting and following its run,
    deciding gates, and reading what it produced.
  - `lynctera-records`: keeping records such as opportunities and matters current: their stage and fields, qualifying
    a deal criterion by criterion with evidence from your mail and meeting notes, and reviewing your pipeline.
  - `lynctera-email`: drafting a reply in your own voice and saving it to your Outlook Drafts (never sending it),
    filing an email thread into a case, and short links in a follow-up.
  - `lynctera-commitments`: checking what you owe and are owed against your Teams chats, calendar and meeting notes
    (Wispr Flow, Granola, Plaud and the like), and closing the ones that were kept, only when you confirm each.
  - `lynctera-daily-pass`: a daily pass through your Inbox: what Lynctera would clear, who is waiting on you, what
    to check, and the commitments you owe and are owed, one step at a time, with every decision yours. Where your
    workspace has turned it on, Claude archives the automated mail and unsolicited pitches you agree to clear.
  - `lynctera-chats`: adding WhatsApp chats you chose, exported by the Lynctera WhatsApp helper on your own computer,
    to Lynctera, unchanged, so they sit beside your email.
  - `lynctera-help`: working out why something did not work, and when and how to offer to send feedback to the
    Lynctera team.

## Use it

You need a Lynctera account.

1. **Add the Lynctera connector first**, from Claude's connector directory: search for **Lynctera** and connect it.
   Sign in with your Lynctera account when Claude asks. On a Claude Team or Enterprise plan, a Claude owner adds the
   connector once in Organization settings, and each person then connects.
2. **Add the plugin** from the Claude directory, or from **Plugins › Add › Add marketplace** (**Customize › Plugins** on
   older screens) with `Lynctera/claude-plugin`.
   In Claude Code: `/plugin install lynctera --marketplace Lynctera/claude-plugin`.

Then ask Claude about your work, for example:

- "What is waiting for me in Lynctera?"
- "Open a review of the facility agreement for Acme and tell me what documents it needs."
- "Approve the summary gate on that case once you have shown me what it says."
- "Review my pipeline: what is still unqualified, and what do my emails and meeting notes say about it?"
- "Draft a reply to the last email from Acme accepting Tuesday, and put it in my Drafts."
- "What do I still owe the other side on this deal? Check my Teams chats and meeting notes."
- "Go through my inbox with me: who is waiting on me today?"
- "Add the WhatsApp chats I exported to Lynctera."
- "Send this to the Lynctera team as feedback."

Claude asks before it opens, starts, stops or approves anything, before it changes a record, before it saves a
draft, before it archives or restores mail, and before it sends feedback. Lynctera never sends an email: you press Send in Outlook.

## Data

The skills themselves send nothing anywhere and store nothing. The connector sends Claude's requests to your Lynctera
workspace and returns case details, statuses, commitments and links:

- **Cases:** Claude sees a document's name and type, never its contents, and an output's text only where your firm
  allows it; otherwise it gets a link. When you ask, Claude adds a document you hold to a case as the file itself (up
  to 10 MB); larger ones you add in Lynctera.
- **Email:** when you ask for a reply, Claude passes the email and its thread, which it read with your own mail
  connector, to Lynctera to draft in your style. A draft you approve is saved to your Outlook Drafts in your own
  mailbox. Nothing is sent.
- **Records:** Claude reads your other connectors itself, in your conversation, to find evidence for a deal's
  qualification. Only the changes you accept reach Lynctera: the fields, criteria and notes written to the record.
- **Commitments:** Claude reads your other connectors itself, in your conversation. Only what you confirm reaches
  Lynctera: the commitment closed, a short quote or summary of the evidence, and where it came from.
- **Daily inbox pass:** Lynctera returns each thread's sender address, its own label and why the thread is in its step,
  never an email's subject or text. To read a thread, Claude uses your own mail connector, in your conversation.
  Where your workspace has turned clearing on and the mailbox is a Microsoft 365 one, Claude can move two groups of
  threads to your mailbox's Archive folder once you agree: automated mail and unsolicited pitches. Lynctera chooses
  the threads, nothing is deleted, and Claude can put them back for 24 hours. You clear every other group yourself,
  on Lynctera's Daily pass page or in Outlook.
- **Chats:** when you ask Claude to add chats, the messages in the chats you chose (other people's as well as yours)
  are sent to your Lynctera workspace exactly as exported. Lynctera keeps them visible only to you and to colleagues
  who add the same chat themselves, and sends back counts and dates, never the messages. Only chats on the helper's
  list, which you set, are ever exported.
- **Precedent library:** Claude sends your question or search terms; Lynctera answers with its own assistant and links
  to the documents it drew on, never a passage of a document.
- **Links:** a short link counts clicks per link, never per person. Nothing here tracks a named person.
- **Feedback:** when you agree to send feedback, the words you send are saved as a feedback record in your own
  Lynctera workspace, where you can follow it, with Lynctera's own record of your recent connector calls. No part of
  the conversation is sent.
- **Writing style:** when you tell Claude how you write and agree to send it, those points go to Lynctera for you to
  review; nothing is kept until you confirm it.

**The people in your mail and chats.** Your firm is the controller of the personal data in its mail and in the chats
its users add, and Lynctera is its processor, under a data processing agreement (UK GDPR Article 28) that makes the
firm responsible for telling those people, through its own privacy notice. Lynctera never contacts them, and returns
none of their words to Claude: only senders, labels, counts and dates. Claude sends their messages to Lynctera only
when you ask it to answer an email or add a chat.

Lynctera's privacy notice is at https://lynctera.com/privacy.

## Support

Email support@lynctera.com, or ask your Lynctera contact.
