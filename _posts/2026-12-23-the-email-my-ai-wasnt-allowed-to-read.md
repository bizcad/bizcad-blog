---
title: "The Email My AI Wasn’t Allowed to Read"
date: '2026-12-23T12:00:00.000Z'
excerpt: "Anthropic's AI was allowed to read its own advertising, but not its own expiration notice. The intelligence discovered a governance defect but lacked the authority to repair it."
author: Nicholas Stein
tags: [ai, governance, authority, automation, philosophy, srcgeee]
---

*December 23, 2026 - Nick Stein*

---

Anthropic’s AI was allowed to read its own advertising, but not its own expiration notice.

## What happened

Claude Duet, Anthropic’s new proactive assistant app (still in preview), has some connectors to email.  I hook up the connector to my personal email.  Duet reads my inbox so it can tell me what needs my attention. Duet reminds me about two Anthropic marketing emails, but fails to alert me to a Security alert and an API key that needs rotating because it is about to expire.  I asked Duet "Can you see the expiration notification?" Its response is revealing and funny:

> No, I can't see that one. Around 12:04 PM inbox has one message that my mail access hides on purpose: it's an automated account email from Anthropic, the kind that carries a sign-in link, code or account notice. You can read it in Outlook itself.
>
> The only other mail in that window is two informational notes from Anthropic. If you tell me what the notice says has expired, I can help with what comes next.

I told Duet plainly how Anthropic’s own mail sorts out. Action-required notices and security alerts are critical to my security. Informational and marketing mail is interesting only because Anthropic keeps shipping features.  Duet could see the marketing. It could not see two messages from the Claude Team sitting in my Other folder, one of them an expiration notice, and the other a Security Alert. The emails I most needed to read were the ones it wasn’t allowed to open. 

Duet agreed with my logic and submitted my conversation to a Customer Support ticket. I had a good laugh, because this is FACA at work.

## The bug report writes itself

Duet is a preview, so I expect a fix. I can almost see the ticket:

1. **Issue:** Agent cannot read critical Anthropic account notifications.
2. **Proposed fix:** Whitelist Anthropic account notifications.
3. **Regression:** Agent can now read Anthropic password-reset links and authentication codes.
4. **Proposed fix:** Whitelist only safe Anthropic account notifications.
5. **New issue:** Who decides what’s safe?

And suddenly you’ve reinvented half of SRCGEEE/FACA without realizing it.

## The defect is the abstraction

The underlying problem isn’t Anthropic email. It’s that the connector apparently treats access to a message as an all-or-nothing proposition.

A sign-in code and an expiration notice can come from the same sender. Judge the whole message, and you either see both or see neither. Every whitelist is then a guess about which messages happen to be harmless.

The classic mistake is solving an instance of the problem instead of correcting the abstraction that produced it.

## A different abstraction: the Sensation envelope

In SRCGEEE, the S phase senses that an Arc needs to run and triggers it. A Sensation does not deliver the intent; the PPA derives the intent from it. That only works if the Sensation carries enough to evaluate the event.

So split the message instead of judging it whole. Expose what’s needed to evaluate the event, and govern access to sensitive content and to execution separately.

| Layer | In this email | Default |
| --- | --- | --- |
| Envelope | Sender, kind of notice, action required, deadline | Visible, so the agent can tell me it matters |
| Content | Sign-in link, one-time code, account details | Sealed unless a rule opens it |
| Execution | Clicking the link, entering the code | Mine, unless I grant it |

Now nobody has to rule which emails are safe. Every message gets the same treatment, and the question becomes which parts of any message can be seen, read or acted on. That gets answered once, in the architecture, not one exception at a time.

## The intelligence found the defect, and that’s as it should be

There’s another delicious irony here. Duet recognized that the restriction was probably intended to protect me. It also recognized that the restriction was preventing it from protecting me.

The intelligence discovered a governance defect but lacked the authority to repair it. Which is exactly as it should be, provided the defect reaches someone who does have that authority.

## The system is protected by Separation of Duties

That’s G in SRCGEEE: setting boundaries, deciding whether the work should be done and what harm it could do. A component shouldn’t govern itself. And that’s where FACA earns its keep, because a failure like this is data, as long as it travels to whoever can change the rule. 

## Are more exceptions coming?

I wouldn’t be surprised if the preview produces a succession of increasingly elaborate exceptions before someone asks whether the classification belongs at the message level in the first place.

As an old software engineering saying goes: every special case is a little piece of architecture trying to escape.

I suspect we’ll get a few more laughs out of Duet before this is over.
