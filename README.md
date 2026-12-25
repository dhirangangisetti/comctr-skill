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

Claude creates the two documents in your own Google Drive, fills in your links, and gives you a version for each AI you use.

If Claude can't open the link, copy everything in [SETUP.md](SETUP.md) and paste that instead.

## How it works

Your AIs don't talk to each other. They share two Google Docs that only you can open:

| Document | What it holds | When it changes |
|---|---|---|
| **Shared context** | Where things stand, what's next, and the last ten finished tasks | When a task is finished |
| **Working page** | The one task in progress, in detail | After every step, then cleared when finished |

1. **Start:** type `@commc` in any of your AIs. It reads both documents and tells you where things stand.
2. **Work:** it notes each step on the Working page as it goes.
3. **Switch:** if it runs out of tokens, open another AI and type `@commc`. It carries on from the next step.
4. **Finish:** one line goes into Shared context, and the Working page is cleared. Short pages use fewer tokens.

## Which AIs work

- **Claude:** as a skill. It edits the documents through the Google connectors.
- **Gemini:** as a skill, in Customize > Skills.
- **Other AIs:** paste the text into custom instructions, or at the start of a chat. If an AI can't edit Google Docs, it gives you the text to paste in yourself.

## Good to know

- If `@commc` does nothing, pick **comctr** from the skills menu.
- Never put passwords, account numbers or confidential work in the documents.
- Cleared something by mistake? In Google Docs, use File > Version history.
- Your documents stay in your own Drive. Nothing is sent to this repository.
