# Social Intents Slack live chat: what it costs, channel vs. Threaded Mode, and the setup traps that decide whether it fits your team (full plan table)

Social Intents puts a live chat widget and an AI chatbot on your website and delivers each conversation into Slack, so agents reply from a channel they already have open instead of another dashboard. Plans run from **$21/month billed annually** for a single-seat Lite account to **$199/month billed annually** for Business, and every tier from Basic up includes unlimited agents. The trial lasts 14 days and doesn't require a credit card.

Two things decide whether it fits. The first is volume, because every plan caps conversations per month rather than seats. The second is a single admin setting inside Slack that turns each chat into its own channel or into a thread inside one channel. Pick the wrong layout for your volume and the workspace either floods with channels or your team quietly stops reaching visitors.

> **Short version.** One person, one site: Lite at $21/month annual (60 conversations). A small team that wants unlimited seats plus WhatsApp and SMS: Basic at $69/month annual. You need help desk tickets, the email channel, Zapier or white label: Pro at $99/month annual. 👉 [Compare the plans and start the 14-day trial](https://blog.socialintents.com/pricing.html?fpr=li-488859)

## All plans, prices and what changes between them

Prices below are the published list, monthly first and annual-billing rate second. Annual billing is one payment for the whole year, so Basic at $69 works out to $828 upfront.

| Plan | Price (monthly / annual per month) | Seats and conversations | What else changes | Start |
| --- | --- | --- | --- | --- |
| Lite | $29 / $21 | 1 seat, 60 chats/month | 1 widget, one site | [Start with Lite](https://blog.socialintents.com/signup.do?plan=lite&fpr=li-488859) |
| Starter | $49 / $39 | 4 seats, 250 chats/month (help docs still list 3 seats and 200 chats) | 1 widget, 1 domain, 200 AI-trained URLs | [See Starter](https://blog.socialintents.com/pricing.html?fpr=li-488859) |
| Basic | $79 / $69 | Unlimited seats, 1,000 chats/month | 2 widgets, WhatsApp and SMS (1 number each), CSAT and AI topic analytics, outbound campaigns | [See Basic](https://blog.socialintents.com/pricing.html?fpr=li-488859) |
| Pro | $132 / $99 | Unlimited seats, 5,000 chats/month | 5 widgets, help desk ticketing, email channel, Zapier and CRM, white label, custom AI actions | [See Pro](https://blog.socialintents.com/pricing.html?fpr=li-488859) |
| Business | $265 / $199 | Unlimited seats, 10,000 chats/month | 10 widgets, 10 WhatsApp and SMS numbers, custom chatbots, real-time translation, priority support | [See Business](https://blog.socialintents.com/pricing.html?fpr=li-488859) |
| Enterprise / Agency | Custom | Custom | Contact sales; the agency route adds a reseller dashboard and volume pricing | [Ask about Enterprise](https://www.socialintents.com?fpr=li-488859) |

The Slack integration itself isn't a paid add-on. The plan documentation lists Slack, Microsoft Teams, Google Chat, Zoom and Webex under every plan, so even Lite gets live chat in Slack. What the higher tiers buy you is capacity and the surrounding tooling.

WhatsApp and SMS start at Basic, one number of each. Pro is where the product stops being just a chat pipe: tickets with status and assignment, an email channel, Zapier and CRM connections, white label for client work, and custom AI actions such as sending a booking link mid-conversation. If you run several client sites, Starter's single widget and single domain rule you out immediately, and Basic's two widgets may as well.

One number to check yourself: Starter shows 4 seats and 250 conversations on the pricing page, while the help documentation still describes 3 agents and 200 chats. The account you create will show one of them.

## How a website chat actually becomes a Slack conversation

You embed one line of JavaScript, or install the plugin for WordPress, Shopify, Wix, Webflow, Squarespace, BigCommerce, Joomla or Drupal. After that, where the conversation lands depends on the conversation layout, and there are two real options.

**Dedicated Channels (the default).** A visitor sends a message, a notification appears in your default channel such as `#live-chat`, and a new channel named after the visitor gets created for that chat. Agents join it, reply, and when the conversation ends, or someone types `/end`, the channel is archived.

**Threaded Mode.** No new channels. A parent message with the visitor's details appears in your notification channel, and every visitor message and agent reply lives as a reply inside that thread. When the chat ends, a closing message lands in the thread.

|  | Dedicated Channels | Threaded Mode |
| --- | --- | --- |
| Where a chat lives | Its own channel | A thread in your notification channel |
| Channels created | One per conversation | None |
| Cleanup | Archived at the end | Thread stays where it is |
| Effect on Slack limits | Counts against your channel limit | No effect |
| AI escalation | Notification in the target channel, agents join the chat channel | New thread in the target channel with the full AI transcript |
| Fits | Low to medium volume, heavy multi-agent discussion, strict separation per chat | High volume, one-screen triage, workspaces near the channel cap |

Slash commands work in both: `/end`, `/transcript` and `/chatbot`. Older integration builds expose a `/livechat` family instead (`/livechat end`, `/livechat online`, `/livechat offline`, `/livechat status`), so if one form does nothing, try the other.

Switching happens under **Settings › Channels › Slack settings › Conversation layout**, and only an admin sees it. Saving applies to every Slack-connected widget at once, though each widget still posts to whichever notification channel you assigned it. Conversations already running keep their old layout until they close. A third option, one permanent channel per WhatsApp contact, sits next to the other two.

Pick Threaded Mode if your team handles many chats at once, if your workspace is anywhere near Slack's channel limit, or if agents work best scanning one channel and grabbing what's open. Stay on Dedicated Channels if you typically have two or three people deliberating inside a single customer conversation, or if you rely on Slack search across archived channels for old transcripts. The visitor's experience doesn't change either way.

## Three things that break the setup

**Replying outside the thread.** In Threaded Mode, agents must answer inside the thread. A message posted to the channel itself, outside the thread, is never delivered to the visitor. Nothing errors out, the agent sees their own reply on screen, and the customer sees silence. Anyone new to the layout will do this at least once.

**Choosing a private channel.** The setup flow asks you to pick a public channel. Pick a private one, or convert a private channel to public afterwards, and chat requests may stop arriving correctly. If you need privacy, invite the bot into the channel by typing `/invite @livechat` or mentioning `@LiveChat` there. To change the receiving channel later you have to remove the app from Slack (Apps & Integrations › Manage › Live Chat › Remove App) and run Add to Slack again.

**Assuming Slack keeps your transcripts forever.** Social Intents works on free and paid Slack, but on Slack's free plan older messages can be hidden after 90 days. If chat history doubles as your support record, that's a reason to be on paid Slack before you start, and it changes the total cost more than any Social Intents tier upgrade will.

## AI first, human second

The chatbot trains on material you supply: documents, FAQ pages or website URLs. It handles the routine tier of questions, and when it can't answer or the visitor asks for a person, the conversation escalates into Slack with the full AI transcript attached, so the agent isn't asking the customer to start over. With escalation routing, that handoff lands in a specific department channel, and in Threaded Mode it opens as a new thread there with the transcript included.

The model list needs a footnote that most reviews skip. The models included in your subscription are OpenAI ones (currently GPT-6 Luna, GPT-5.6 Luna, GPT-4o and GPT-4o Mini in the pricing copy). Claude, Gemini, and any OpenAI model outside that list run on your own API key, and that provider bills you separately. So "supports ChatGPT, Claude and Gemini" is true on every plan, but the Claude and Gemini part carries a second invoice.

Social Intents' own pages claim the AI resolves around 75% of inquiries. There's no independent figure behind that, and resolution rates depend entirely on how clean your documentation is, so treat it as a target to test during the trial rather than a forecast.

## What this costs against per-seat pricing

Social Intents' comparison page puts standalone live chat tools at $15–50 per agent per month. Run your own headcount against the flat plans:

- 5 agents on Basic: $69/month annual, or **$13.80 per agent**
- 10 agents on Pro: $99/month annual, or **$9.90 per agent**
- 25 agents on Pro: **$3.96 per agent**

The gap widens with team size, which is the whole argument for this pricing model. A five-person team on a $30-per-seat tool pays $150/month before it answers a single chat.

Two adjustments keep the math honest. Annual billing advertises "up to 25% off," but the real discount varies by tier: about 13% on Basic ($120 a year), 20% on Starter, 25% on Pro and roughly 28% on Lite. And if you already pay for Slack, you're adding a Slack seat for anyone who answers chats, which for a small team can exceed the Social Intents bill.

Hitting your conversation cap doesn't switch the widget off. The account keeps working, you get a notice and a suggestion to upgrade, and unused conversations don't roll over to the next month. What counts as a conversation is worth confirming on your own account, because the help center counts missed chats and offline messages while the pricing FAQ says human-only conversations don't count toward the AI limit.

On refunds, the public pages don't line up. One detailed breakdown of the pricing page reports a 30-day money-back promise, while the terms of service state that subscription fees aren't refunded unless a separate written agreement says otherwise. Get the answer in writing before you pay for a year. 👉 [Check the current plan details and trial terms](https://blog.socialintents.com/pricing.html?fpr=li-488859)

## Who shouldn't buy this

If your team doesn't live in Slack, the core benefit evaporates. Teams and Google Chat are supported, so a Microsoft Teams shop isn't locked out, but the product's pull comes from answering inside a tool that's already open all day.

If you need one static contact form and a reply within a business day, a form plugin does that for nothing. If email is your primary channel and chat is an afterthought, a helpdesk built around email will fit better than a chat tool with a ticket feature bolted on at Pro.

And if you're on Slack's free plan with a compliance reason to keep years of transcripts, sort out the Slack side first. The 90-day message limit will undercut the record-keeping regardless of which Social Intents plan you pick.

## Before you pay

Match the plan to the constraint that will actually bite:

- **One person, one site, under 60 chats a month** → Lite at $21/month annual.
- **Up to four people on a single website, under 250 chats** → Starter. Confirm whether your account shows 4 seats or 3.
- **You want the whole workspace answering, plus WhatsApp and SMS** → Basic at $69/month annual.
- **You need tickets, the email channel, Zapier or CRM sync, or white label for clients** → Pro at $99/month annual.
- **Ten or more widgets, 10,000 conversations, or non-English traffic that needs live translation** → Business.

Two things to confirm before the trial ends. Check that your Slack workspace is on a paid plan if conversation history matters, and ask support in writing what counts toward your conversation cap on the plan you're buying.

Setup takes about five minutes: connect Slack, pick a public channel, paste the embed code. 👉 [Start the 14-day free trial, no credit card needed](https://www.socialintents.com/slack-chat-widget.html?fpr=li-488859)
