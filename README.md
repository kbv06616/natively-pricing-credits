# Natively AI App Builder: Full Pricing, Credits, Publishing Process, and What It Actually Costs to Ship (Now Called Newly)

If you searched for "Natively AI app builder," here's the first thing to know: Natively rebranded to **Newly** (newly.app). It's the same product, same team, same promise — describe an app in plain language, and an AI agent writes one React Native + Expo + TypeScript codebase that compiles to a real native iOS app and a real native Android app. This guide covers everything you'd otherwise have to piece together from their pricing page, docs, and customer stories: the full plan list, how credits actually get spent, what publishing to the App Store and Google Play really involves, and who this tool is — and isn't — for.

Quick note on my links: they're affiliate links, so if you subscribe through this page I earn a commission at no extra cost to you. That doesn't change any price you see on their site, and everything below is checked against Newly's own official pages.

**👉 [Try Newly (formerly Natively) — plans start at $25/month](https://newly.app/?ref=li1t)**

## Every plan, side by side

Newly's pricing is a single credit system: every plan gives you 4 credits per $1, and the only difference between tiers is how many credits land in your account each month. There is no ongoing free plan — a new account starts at 0 credits, and you need a plan, a top-up, or credits from Newly before the agent can build anything.

| Plan | Price | Credits/month | Best for | Subscribe |
| --- | --- | --- | --- | --- |
| Apex | $25/mo | 100 | First app, testing the waters | ** [Start with Apex](https://newly.app/?ref=li1t)** |
| Apex | $50/mo | 200 | Small app with ongoing iteration | ** [View the $50 plan](https://newly.app/?ref=li1t)** |
| Apex | $100/mo | 400 | Regular building + a live backend | ** [View the $100 plan](https://newly.app/?ref=li1t)** |
| Apex | $200/mo | 800 | Multi-feature app, heavier agent work | ** [View the $200 plan](https://newly.app/?ref=li1t)** |
| Apex | $400/mo | 1,600 | Serious ongoing development | ** [View the $400 plan](https://newly.app/?ref=li1t)** |
| Apex | $800/mo | 3,200 | Multiple apps or a team | ** [View the $800 plan](https://newly.app/?ref=li1t)** |
| Apex | $1,600/mo | 6,400 | High-volume usage | ** [View the $1,600 plan](https://newly.app/?ref=li1t)** |

Three billing details that matter and that most reviews skip:

- **Plan credits don't roll over.** Whatever you don't use expires at the end of each monthly allowance. If your usage is spiky, size the plan to your worst month, not your average one.
- **Top-ups cost about 16% more per credit** than plan credits (today, a top-up runs from $5.80 to $2,900 and adds $5 to $2,500 of credit), but they last 12 months instead of one billing cycle. You can only buy one-time credits once you have a plan.
- **Only the organization owner can buy credits or change plans.** Admins and members on projects have no billing rights at all. If you're building with other people, the person paying needs to be the one who opens Billing.

## How credits are actually consumed

This is the part where people get surprised, so let's be precise. Credits pay for two things only:

1. **Agent work.** A message has no fixed cost — it depends on how much the agent reads, writes, and builds in that turn. Short questions cost less than big feature builds. Newer's docs are explicit about this: you're billed by work done, not by message count.
2. **Newly Backend hosting.** If your app uses Newly's built-in backend (sign-in, a Postgres database, file storage, an API service), hosting is billed hourly for what each environment — dev and prod — actually used.

What **doesn't** touch your credits: cloud simulators (they run iPhone 17 Pro and Pixel 8 simulators streamed into your browser), native builds, and TestFlight uploads. So previewing and publishing mechanics are effectively free once you're on a plan; credits go to building.

One practical limit to know: a single agent turn has a three-hour cap. Time the agent spends waiting for your answer doesn't count, so this rarely bites, but it's why very large requests are better split into smaller ones.

## How building actually works

You chat with the agent at app.newly.app in any language (it replies in your language, keeps the code in English). Three modes exist — **Build, Plan, and Ask** — so you can have the agent execute directly, plan first before touching code, or just answer questions. Queued messages run one at a time in the mode you picked, and every step the agent takes is visible: expand a step in the chat to see the code or diff it wrote, with file paths. "Restore to here" lets you roll back any change, which is the safety net when an iteration goes sideways.

While the agent works, your app runs on cloud simulators — nothing to install on your machine. The agent tests its changes on its own simulator view, separate from yours. You can also scan a QR code to run the app on your actual phone.

For a backend, you describe what you need — logins, saved data, file uploads — and the agent wires up Newly Backend: sign-in service, Postgres database, file storage, API. Supabase is also supported as a backend option if you prefer it.

## Getting into the App Store and Google Play

Here's the honest process, because "AI builds and publishes your app" oversells what's automated:

**iOS:** You need your own Apple Developer account ($99/year). Once you connect it, Newly builds your app and uploads it to TestFlight. You then submit for App Store review yourself in App Store Connect. Apple's review typically takes 1–3 days.

**Android:** You need your own Google Play Console account ($25, one-time). After connecting it, Newly builds, signs, and uploads your app to Google Play internal testing; guided help covers the first Play Console upload. You can also ask the agent for a standalone APK to sideload onto an Android phone before publishing.

So Newly removes all the Xcode/Android Studio/signing work, but you remain the store-account holder and the person who hits the final submit button. If a platform claims to do even that for you, you're giving up something in exchange — usually ownership or control.

## What real timelines look like

Newly's own customer stories give the most grounded numbers available:

- **Parth Patel, LokaLinc** (a community app for Indian expats in Germany): initial prototype in about **three hours**, roughly **two and a half months** to publication on both iOS and Android — and that longer period included iteration, testing, admin work, and store preparation. He reports **500+ users within the first three weeks** after launch.
- **Tina, Linen**: about **four months** from starting with Newly to App Store publication, built while raising three children, including a three-month pilot with a group from her church to gather feedback.
- **Hatton Humphrey**, a developer with 30 years in tech and architecture, uses Newly for AI-assisted iteration alongside GitHub integration and direct access to the source code.

Neither timeline is a guarantee — they're individual cases. But the pattern is clear: the prototype is fast, and the store process is where the months go. Budget accordingly.

## You own the code. This matters more than it sounds.

Full source code ownership is one of Newly's sharpest differences from most no-code platforms. You can download the project as a ZIP, pull it with the `newly` CLI, or sync two ways with GitHub. The output is standard React Native / Expo / TypeScript — you can open it in any IDE, hire any React Native developer to extend it, or move hosting elsewhere. If you cancel your Newly subscription, your app doesn't die with it. That's genuinely rare in this category, and it's the reason the rebrand-era pricing being credits-only is more defensible than it sounds: you're paying for building help, not rent on your own product.

## Who should pick something else

Fairness cuts both ways. Three situations where Newly is the wrong tool:

- **You mainly need a website or web app.** Newly is built for iOS and Android only — it doesn't build websites. A web-first builder (Lovable, Bolt, v0) fits better there. Those tools generate code you maintain yourself and mostly stop at web deployment, but if web is the goal, that's fine.
- **You want a free plan.** Newly has none. If you want to test before paying, Adalo's AI builder (Ada) lets you try with 5 prompts a month and 500 records per app on a free tier, and its Builder plan at $65/month includes native IPA/AAB publishing with a built-in relational database and no usage caps. The tradeoff: Adalo apps live inside Adalo's platform and you don't get React Native source code out the other end.
- **You're building a content app or shop and want everything handled.** GoodBarber is built for media, communities, courses, and mobile commerce, with hosting, payments, push, and 240+ extensions included — AI there builds custom features *inside* a managed platform rather than generating a whole app from scratch. It's not designed for games or heavily custom business logic, and you don't own the underlying codebase the way you do with Newly.

For everyone else — especially anyone whose end goal is a genuine native app they could hand to a developer or sell — the credit-based model plus full code export is a strong combination.

## What current users say

Newly holds a **4.0 on Trustpilot** from 27 reviews, with recent reviews praising speed and accuracy of the builds ("just tell them what you want and in no time, you have it"). The honest counterweight comes from a Reddit user a few weeks deep into building a complex app: impressed overall, found some things clunky, and noted support "was not a speedy response" though they did get back — consistent with a young startup that's stretched thin. His verdict on value is worth quoting: on a comparable web builder he felt the credits he paid for got eaten by error-fixing, whereas with Newly he "can get a lot done with the credits" he pays for. And one cancellation note from Trustpilot: there's a cancel button under Billing & Credits if you need it — subscriptions can be cancelled anytime.

**200k+ projects** have been created on the platform.

## The complete cost picture

If you're budgeting, here's the whole stack:

- **Newly plan:** from $25/month (100 credits). Credits are consumed by agent work and backend hosting; simulators, builds, and TestFlight uploads are included.
- **Apple Developer account:** $99/year, required for App Store publication.
- **Google Play Console:** $25 one-time, required for Google Play publication.
- **That's it** for the essentials. Domains and connected third-party services cost extra if you use them.

The realistic total for a first native app on both stores: the $25 plan to start, possibly a top-up during heavy build weeks, and $124 in first-year store fees. If the app grows and your agent usage climbs, the plan ladder goes up in clean $1→4-credit steps, so scaling costs are predictable.

## Bottom line

Natively — now Newly — is the right pick if you want a true native app (not a webview wrapper), want to own the actual source code, and are comfortable paying for building help through usage-based credits rather than a flat seat fee. It's the wrong pick if you need a website, demand a free tier, or would rather have a fully managed content/commerce platform where AI only customizes the edges.

**👉 [Start building with Newly (formerly Natively)](https://newly.app/?ref=li1t)** — plans start at $25/month, and you can cancel anytime from Billing & Credits.
