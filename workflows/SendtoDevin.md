---
description: Push your Windsurf prototype to a Devin session for continued development
---

# SendtoDevin

The text after `/SendtoDevin` is the user's **instruction to you (Cascade)** describing what the Devin session should accomplish. Your job is to **write a detailed, well-crafted prompt** for Devin, then open Devin so the user can review and start the session themselves.

You **create the Devin session via the API** with the prompt pre-loaded, then **open the session URL** so the user can review and guide Devin.

## Examples

- `/SendtoDevin Deploy this to Vercel and set up a custom domain`
- `/SendtoDevin Create a Jira Epic with tasks for production readiness`
- `/SendtoDevin Review the codebase and suggest improvements`
- `/SendtoDevin Add Clerk authentication and a Postgres database`

## Steps

1. Read the user's instruction (the text after `/SendtoDevin`). If empty, ask: "What should Devin work on?"

2. **Ask the Jira question FIRST**, before doing anything else:
   > "Would you also like me to include Jira ticket creation in this Devin session?"
   
   If the user says yes, assess complexity:
   - **Simple** (single task, one clear action) → Devin should also create individual Jira **tasks**
   - **Complex** (multi-step, multiple workstreams, or large scope) → Devin should also create a Jira **Epic** with subtasks
   
   Include the Jira instructions in the prompt you craft in the next step.

3. **Write a detailed prompt for Devin.** This is the most important step. You are NOT forwarding the user's text — you are crafting a comprehensive prompt that includes:
   - What the project is and what it does
   - The tech stack (framework, libraries, styling, etc.)
   - What was recently built or changed in this Cascade session
   - The repo URL and branch
   - Clear, specific instructions for what Devin should do (based on the user's instruction)
   - Any relevant file paths, component names, or architectural details that will help Devin
   
   Write this as a well-structured prompt that a senior engineer would understand. Use markdown formatting.

4. Commit and push any uncommitted changes:
// turbo
```bash
git add -A && git diff --cached --stat
```

5. If there are staged changes, commit them:
```bash
git commit -m "Handoff to Devin"
```

6. Push to remote:
// turbo
```bash
git push
```

7. **Display the crafted prompt** to the user so they can see what's being sent to Devin.

8. **Create the Devin session via the API** with the prompt pre-loaded, then open the session URL so the user can review and guide Devin:
// turbo
```bash
~/bin/SendtoDevin --no-push "<YOUR_CRAFTED_PROMPT>"
```

## Setup

If `DEVIN_API_KEY` is not set, tell the user: "Set DEVIN_API_KEY in ~/.zshrc — get your key from https://app.devin.ai/settings/api-keys"
