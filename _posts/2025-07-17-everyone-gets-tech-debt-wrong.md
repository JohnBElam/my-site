---
layout: post
title: "Everyone Gets Tech Debt Wrong"
date: 2025-07-17
excerpt: "Tech debt isn’t “old code.”"
author: John Brandon Elam
series: decision-systems
medium_url: https://medium.com/p/bae584cac466
---

*Tech debt isn’t “old code.”*

It’s not “unsupported packages.”<br>
It’s not your backend being on Python 3.10 when 3.12 just dropped two weeks ago.

**Tech debt is anything that slows or blocks the development of valuable functionality.**<br>
 That includes code, packages, architecture, platforms, data connections, software logic, ML/OR models, and even hardware.

Most people think tech debt is just about sloppy code. But in my experience, bad code-syntax is rarely the culprit. More often, it’s logic that doesn’t scale, brittle infrastructure assumptions, or a design that can’t evolve with the product. That’s the real debt, and it can’t be fixed with a prettier for-loop.

**Tech Debt Isn’t Always Bad**

Let’s clear something up: **tech debt can be good**.

Yes, most of it is harmful, but not all of it.

Sometimes we intentionally take on tech debt to test an idea quickly, to meet funding windows, or to reduce complexity until it’s actually warranted. That’s not sloppiness. That’s product strategy.

<figure>
  <img src="https://cdn-images-1.medium.com/max/800/1*PHh-2-AnmVvlFy560m9fZg.png" alt="" width="718" height="600" loading="lazy">
</figure>

## Think of it like financial debt:

You can use it to invest in something valuable, but only if you pay it back fast.

Wait too long and the interest compounds. Wait way too long and now you’re paying retired COBOL developers $500/hour to migrate off a mainframe that should’ve been sunset in 2010.

**A Real-World Example: Disaster Response Tool**

V1.0 of the tool I built was ugly, fast, and wildly effective.

It replaced a convoluted process of emailing Excel files around with a shared app that mimicked the original spreadsheet logic in a single database table. I translated =IF(VLOOKUP(…)) formulas into PL/SQL and shipped something the team could use instantly.

They loved it. I earned street cred with the users by solving their *real* problem fast.

Then came V2.0, a full rewrite.

I scoped it with the stakeholders, showed them what was possible, and we agreed on a major upgrade. That version included:

- A zip-code proximity search using haversine (no APIs allowed)
- Role-based access and permissions
- Blob file storage
- Email automation
- Proper DB normalization and foreign key structure
- Logging, analytics, and customizable views

V1.0 was built fast, with intentional limitations.<br>
V2.0 was built right, with intention to last.

This experience taught me a core principle:<br>
**It’s okay to build the wrong thing first, if it gets you closer to building the right thing next.**

## Where Remediation Goes Wrong

A few years back, I worked on a team that faced a forced upgrade from Python 3.8 to Python 3.10. On the surface, this seemed harmless, after all, newer must be better, right?

In reality, our existing environment was stable, secure, and perfectly suited to our needs. The upgrade was driven entirely by an arbitrary mandate aimed at “reducing tech debt.” The result was weeks spent resolving compatibility issues with packages, libraries, and internal dependencies that weren’t yet ready for the newer version.

**This is remediation theatre:**

Upgrading purely for the sake of upgrading, without clear performance, security, or functional benefits. It’s the illusion of progress that burns valuable time, frustrates developers, and distracts from addressing more urgent and impactful problems, like retiring legacy systems that genuinely impede progress.

If you’re a manager or leader considering upgrades, here’s a challenge:

Understand the trade-offs. Sit with your developers, see the effort involved, and ensure there’s a meaningful benefit.

If there’s no clear win, you’re not remediating tech debt — you’re creating it.

## Strategic Remediation vs. Theatre

Here’s the difference:

**Strategic Remediation**

- Cataloging and cleaning bad data
- Migrating off legacy systems with limited talent pools
- Improving developer tooling and documentation
- Resolving logic issues that prevent scaling

**Remediation Theatre**

- Upgrading 12,000 servers to hit a number
- Enforcing latest-version adoption across all apps
- Pushing migrations with no performance, security, or functional benefit

Don’t optimize for the most visible problems. Optimize for the ones that slow you down the most.

## Culture: The Real Tech Debt Multiplier

Culture might be the biggest contributor to tech debt.

If your team is in “GO GO GO” mode all the time, you’re accumulating interest whether you know it or not. Especially if people think they won’t be around to clean it up. Temporary staff? Contract devs? Outsourced feature factories? You’re trading speed for future paralysis.

**Good Agile management invites the team to the planning table.**<br>
Not just to estimate tasks, but to define how success should look and what corners *not* to cut.

I’ve had team members convince me to drop features I was adamant about. They showed me edge cases, interdependencies, and implementation realities I hadn’t considered. Instead, we found a creative workaround with another team that took one afternoon. No extra features. Just better listening.

**That’s how you earn trust and ship smarter software.**

## Tech Debt Is a Trade-off, Not a Moral Failure

Tech debt isn’t something to be ashamed of.

It’s a trade-off.<br>
If you’re taking it on consciously, for early value, for MVP testing, for speed with a plan to slow down later, then you’re doing it right.But if you pretend that every rough edge will “just work itself out,” you’re lying to yourself. And your team knows it.

**Ask them how long something will take. Let them scope it.**<br>
 Set the goals, not the timeline.<br>
 Otherwise, you risk trading short-term wins for long-term silence.

[**KISS 2.0: Keep It Simple (To Start)**]({% post_url 2025-04-07-introducing-kiss-2-0-keep-it-simple-to-start %})

Here’s the mantra I live by:

**Don’t build for scale until you need to.**

Hyper-scalable complexity has to earn its place. Most products die long before they need 9-nines uptime or 100k TPS.

Build the minimum lovable version.<br>
 Test it.<br>
 Earn trust.<br>
 Then grow.

This is **KISS 2.0**, simplicity not as a lack of ambition, but as a form of discipline.

## TL;DR

- Tech debt = anything that slows valuable functionality
- It’s not always bad, but it always comes with trade-offs
- Focus remediation efforts on what helps developers go faster
- Culture and collaboration matter more than patch versions
- Start simple. Build trust. Scale only when needed.

If you talk to your team and make intentional decisions, tech debt won’t be something to fear. It’ll be something to manage, like any other resource.

And sometimes, it might even be the reason you win.

---

**About the Author**

John Elam is a Product Owner, engineer, and decision nerd who cares deeply about how teams build software — especially the part no one wants to talk about: tech debt. With years of experience leading data science, AI, and platform teams at Toyota, he’s seen firsthand how smart people can move fast (or get completely stuck) based on the systems and cultures they operate in.

John doesn’t chase the newest framework or obsess over version numbers. He believes progress comes from clarity, trade-offs, and conversations that include the people doing the work. His philosophy? Ship something simple, earn trust, then grow it right.

Follow John for more insights on product strategy, tech leadership, and building useful software that actually works.
