---
layout: post
title: "The Six Steps"
date: 2026-03-18
excerpt: "How to figure out what to build next."
author: John Brandon Elam
series: decision-systems
medium_url: https://medium.com/p/4447780d3133
---

*How to figure out what to build next.*

Most teams don’t fail because they picked the wrong algorithm. They fail because they picked the wrong problem. Or they picked the right problem and framed it wrong. Or they framed it right and then couldn’t get the data. Or they got the data, built the thing, shipped it, and then spent the next three years bolting on features nobody asked for because it felt safer than starting over.

I’ve watched this cycle repeat at every scale. Startups, enterprises, government programs. The failure mode is always the same: people skip steps, or they do the steps out of order, or they do all the steps once and then never go back.

<figure>
  <img src="https://cdn-images-1.medium.com/max/1200/1*PnrfqllM84jUEcaelCN7OQ.jpeg" alt="" width="1200" height="540" loading="lazy">
</figure>

Here’s the process I use. I teach it. I tell people about it in conversations, in workshops, in consulting engagements. It is not revolutionary. But it works, and the parts that seem obvious are the parts that get skipped most often.

## Step 1: The Metaproblem

Before you solve a problem, you have to choose which problem to solve.

This sounds trivial. It is not.

Most organizations choose what to work on based on who talks the loudest, what the last crisis was, or what’s adjacent to the thing they just shipped. There are formal mechanisms for this. WSJF, scoring matrices, prioritization frameworks. But those are scaffolding for surfacing intuition, not replacements for it.

Good metaproblem selection requires three things at once: deep domain knowledge (you need to know the business problem well enough to smell where the real pain is), technical literacy (you need to know what tools, algorithms, and approaches actually exist), and data awareness (you need to know what data you have, what state it’s in, and what’s missing). Layer on top of that political and operational viability. The best problem to solve is not always the one with the highest expected value. Sometimes it’s the one that can actually get done.

Building an intuition for this is what separates senior practitioners from everyone else. You can’t shortcut it with a framework. You earn it by doing the work.

## Step 2: Frame the Problem

This is where most technical teams think they start. They don’t.

In the last 10–15 years, the most common failure mode has been starting at Step 4. Teams look at whatever data is lying around and ask “what value can we create from this?” I’ve had a manager tell me, with a straight face, to “go see if you can find some value in the data.” That’s not a strategy. That’s a scavenger hunt.

Others skip straight to Step 3, designing solutions before they’ve understood what problem they’re actually solving. And plenty of teams start at Step 5, just building things. No problem definition, no framing, no solutioning. Just code and hope. Einstein reportedly said that if he had an hour to solve a problem, he’d spend 55 minutes thinking about the problem. Most data teams would spend 55 minutes configuring their cloud environment.

Framing gets skipped because it feels soft, but it is the highest-leverage activity in the entire process.

Framing means answering hard questions. What decisions are being made? By who? How often? With what information? What are the measures of success? What is uncertain? What trades off against what?

This is the core of The Decision Factory’s thesis. Decisions are the unit of analysis. Not data, not models, not dashboards. Decisions. If you cannot articulate the decision your system is supposed to improve, you do not have a problem statement. You have a vibe.

The framing process surfaces what the organization actually cares about, even when the organization can’t articulate it. It also surfaces the tradeoffs. There are always tradeoffs. If someone tells you there aren’t, they haven’t framed the problem yet.

## Step 3: Solutioning

Now you design the thing.

This step is almost too broad to write about because it pulls from everything. Technologies, solution patterns, statistics, algorithms, organizational constraints, operational realities. You need to know what’s technically possible AND what’s politically and operationally feasible. A solution that’s optimal on paper but can’t survive contact with the organization is not a solution. It’s an academic exercise.

This is where creativity, experience, and education converge. The best solution designers I’ve worked with are not the ones who know the most algorithms. They’re the ones who can see how everything stitches back into the greater organization. They design for adoption, not for elegance.

## Step 4: Data

Find or source the data you need to build the solution you designed.

If the data exists, great. Go get it. If it doesn’t exist, that’s not the end. Get it created. Build collection mechanisms. Stand up pipelines. Do what you need to do.

But here’s the critical part that most people miss: if you cannot get the data, treat that as a constraint on your solution. Go back to Step 3. Re-solution with the data reality you actually have, not the one you wish you had. Keep the problem in mind, but let go of the solution you were attached to. You might end up doing something completely different. That’s fine. That’s the process working.

The teams that get stuck are the ones who designed a beautiful solution in Step 3, discovered in Step 4 that the data doesn’t exist, and then spent six months trying to force-fit reality into their design instead of going back and redesigning. Don’t be that team.

## Step 5: Build

Build the thing. Ship the thing. Iterate on the thing.

The phasing here matters. Start with a Proof of Concept that demonstrates the core logic works. Use that PoC in a Pilot with real users in a controlled setting. Take what you learn and rebuild (or harden) into an MVP that can scale to an introductory group. Then push to Production for general usage.

Track everything relevant. Adoption metrics, decision quality indicators, operational feedback. This is where all the normal good engineering practice applies. KISS 2.0. The Agile manifesto (the actual principles, not the bastardized corporate ceremony version). Proper product management. Nothing exotic here, just discipline.

## Step 6: Go Back to Step 1

This is the step that gets overlooked, and it might be the most important one.

After a successful rollout, teams anchor. They anchor to their most recent product. They anchor to the domain they just worked in. They anchor to the solution pattern they just used. The gravitational pull is toward incremental improvements and adjacent features. Add a toggle here, a new report there. It feels productive. It feels safe.

Sometimes, incremental work IS the best use of the team’s time. But sometimes it is not. The problem is that most teams never even ask the question. They assume continuity is the default.

Step 6 says: go back to Step 1. Fully. Evaluate the landscape fresh. What problem should you be working on now? Maybe it’s the same one. Maybe it’s something completely different. But you should at least consider it with fresh eyes, unburdened by the anchoring bias of your last success.

The organizations that build compounding value are the ones willing to do this. The ones that stagnate are the ones that confuse motion with progress and keep polishing the thing they already built.

---

If this resonated, here’s how to stay connected:

**Follow me on** [**LinkedIn**](https://www.linkedin.com/in/johnbelam/) where I write about decision systems, gaming, and the stuff nobody wants to say out loud about how organizations actually work.

**Give this a clap** if it was worth your time.

**Subscribe** so you don’t miss the next one. I’m working through these ideas in real time, and the best conversations happen with people who show up consistently.
