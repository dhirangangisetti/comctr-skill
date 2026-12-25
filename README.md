# comctr

Move between Claude, Gemini and other AI assistants without explaining everything again.

## Who it's for

People who use more than one AI and want to jump between them. For example, Claude runs out of tokens halfway through a task, so you open Gemini and carry on from the same place. You don't need to code.

## Set it up with one command

You need a Google account, and a Claude account with the Google Drive and Google Docs connectors turned on.

Paste this into a new Claude chat:

```
Read https://raw.githubusercontent.com/dhirangangisetti/comctr-skill/main/SETUP.md and set up comctr for me by following its steps.
```

Claude creates the three documents in your own Google Drive, fills in your links, and gives you a version for each AI you use.

**Already set up?** Paste the same command again. It keeps the documents you have, adds any that are missing, and gives you the newest skill text.

If Claude can't open the link, copy everything in [SETUP.md](SETUP.md) and paste that instead.

## How it works

Your AIs don't talk to each other. They share three Google Docs that only you can open:

| Document | What it holds | When it changes |
|---|---|---|
| **Shared context** | Where things stand, what's next, and the last ten finished tasks | When a task is finished |
| **Working page** | The one task in progress, in detail | After every step, then cleared when finished |
| **Changes for Claude** | Changes you asked another AI for that only Claude can make | When you ask for one, then cleared once Claude has made it |

1. **Start:** type `@commc` in any of your AIs. It reads the documents and tells you where things stand.
2. **Work:** it notes each step on the Working page as it goes.
3. **Switch:** if it runs out of tokens, open another AI and type `@commc`. It carries on from the next step.
4. **Finish:** one line goes into Shared context, and the Working page is cleared. Short pages use fewer tokens.

## Changes that only Claude can make

Another AI usually can't change something Claude is building for you, such as an app or a page. You can still ask for the change there:

1. Tell that AI what you want. It adds one line to **Changes for Claude**.
2. When you're back in Claude, type `@commc`.
3. Claude makes small changes, such as a new goal or task, straight away. It shows you anything bigger first, such as deleting, publishing, or changing a design or code.

## Which AIs work

- **Claude:** as a skill. It edits the documents through the Google connectors.
- **Gemini:** as a skill, in Customize > Skills.
- **Other AIs:** paste the text into custom instructions, or at the start of a chat. If an AI can't edit Google Docs, it gives you the text to paste in yourself.

## Good to know

- If `@commc` does nothing, pick **comctr** from the skills menu.
- Never put passwords, account numbers or confidential work in the documents.
- Cleared something by mistake? In Google Docs, use File > Version history.
- Your documents stay in your own Drive. Nothing is sent to this repository.
