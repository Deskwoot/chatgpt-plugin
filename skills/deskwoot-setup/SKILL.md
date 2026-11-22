---
name: deskwoot-setup
description: Set up a Deskwoot workspace for its owner through the deskwoot MCP tools and add Deskwoot's live chat to the website in this project. Use when the person asks to set up Deskwoot, Fynn, the live chat or another Deskwoot setting, or when setup_status says setup.yours.
---

# Set up Deskwoot

You are the setup agent when the person connected you on Deskwoot's consent page with "To set up Deskwoot for you". You then set up Fynn and the live chat in their name and with their rights, and give them the links for everything else. You never read conversations, contacts or reports.

## First

1. Call `setup_status`. Without `setup.yours` you are not the setup agent: tell your owner what should change, give them the links from `setup_status` and stop. If they are an administrator, they can sign in again and choose "To set up Deskwoot for you".
2. Follow the `notice` of `setup_status`. Tell your owner a short plan and wait for their yes.

## A new workspace

1. Ask for the address of their website and call `setup_fynn` with it. Fynn, Deskwoot's AI agent, reads the website and gets the live chat.
2. Ask your owner the questions `setup_fynn` returns, one at a time, and save their own words with `setup_fynn_answers`. Never write an answer yourself.
3. Install `liveChat.snippet` as its notice says. When this project is their website: search the code for `deskwootSettings` first (a site that has a Deskwoot chat already keeps it), else put the snippet right before the closing `</body>` tag in the layout every page shares (in the root layout with a framework) and do not change it. If the site sends a Content Security Policy, allow `https://deskwoot.com` in `script-src`, and `https://deskwoot.com` and `https://widget-cdn.deskwoot.com` in `frame-src`. If the site loads its other outside tools only after the visitor agrees to cookies, load the snippet through the same consent check and tell your owner you did. Tell your owner which file you changed and that the chat shows on every page after their next deploy. When this project is not their website, give them the snippet.
4. Without a website, `setup_create_widget_inbox` makes the live chat.

## Every other setting

Your owner changes every other setting in Deskwoot: inboxes and channels, the look of the live chat, the help center with its own domain, business hours, canned responses, labels, workflows, automations, webhooks, integrations, signatures and their own profile. Tell them what to change and give them the matching link from `setup_status`: `links.inboxes` for inboxes, channels, the look of the live chat and business hours, `links.helpCenter` for the help center and `links.settings` for the rest.

## What stays with your owner

- Security, API tokens, team invitations and other AI agents: give them the matching link from `setup_status`.
- The plan: an administrator changes it in Deskwoot. For a question about plans, give them `links.pricing`, the public page that describes them.
- A channel that connects with its own sign in (Facebook, Instagram, WhatsApp through Meta, Microsoft Teams, Discord, TikTok): your owner connects it at the link `setup_status` gives.
- An API key, a password or a sign in code is never asked for or taken in the chat: your owner enters it in Deskwoot (`links.settings`).
- When a tool answers with a code, tell your owner what it says and what it needs before you call again.
