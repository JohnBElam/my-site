---
layout: post
title: "‘Thinking’ Is Not Pattern Completion. And You Should Stop Letting Researchers Tell You Otherwise."
date: 2026-05-17
excerpt: "How to define the thing the marketing department doesn’t want defined."
author: John Brandon Elam
series: decision-systems
medium_url: https://medium.com/p/c073e5f3305e
---

*How to define the thing the marketing department doesn’t want defined.*

> If you’ve seen the April 2026 reporting about ChatGPT helping solve a 60-year-old Erdős conjecture and you’re already drafting a “this article is outdated” comment, save your energy. I cover it directly, by name, later in the piece.

Researchers at major AI labs keep saying things like:

> “It’s a PhD.”

> “It’s thinking.”

> “I can’t believe it figured out XYZ.”

These are not randos. These are supposed to be some of the most sophisticated minds of our generation.

And they are either misleading you or misleading themselves. Possibly both.

Because when a researcher says “it thinks,” every exec downstream repeats it. No context. No nuance. Just karaoke knowledge. Confidently sung, completely misunderstood.

Now I sit in rooms where smart people ask why the AI “can’t figure out” something obvious.

Because it doesn’t think. It never did.

It is the most powerful pattern-completion system ever built. That is not a small thing. That is an extraordinary thing. But it is not thinking.

So why do researchers keep saying it is?

Look at the IPO math.

The incentive structure rewards magical language. A magic story commands a magic multiple. An engineering story commands an engineering multiple. “It thinks” sells a bigger future than “it performs high-dimensional statistical generalization over language and tool use.” That math determines what gets said in keynotes.

The framing isn’t accidental. And the downstream damage is real.

---

## The actual problem

Every time I post something like this, the same objection shows up. Usually phrased as a gotcha.

“Well, what IS thinking, then?”

It’s a fair question. And honestly, it’s the question the entire industry is dodging on purpose.

Because the moment you define thinking with any precision, you can test for it. And the moment you can test for it, you can fail the test. And the moment you can fail the test, the valuation thesis cracks.

So the industry keeps “thinking” deliberately fuzzy. Suggestive enough to imply magic. Vague enough to never be wrong.

That works for them. It does not work for the rest of us who have to deploy these systems, make decisions with them, and explain the failures to leadership when the magic doesn’t show up.

So let’s define it. Properly. With teeth.

---

## Form versus function

Before I write down a formal definition, let me give you the simpler version.

Form is the surface presentation. The appearance of doing the thing. Function is the causal model. The internal representation of how the system actually works.

Take a building.

The form of a building is its rendering. Photoreal images, three-dimensional walkthroughs, lighting studies. You can walk around the building before it exists. It looks like a building.

The function is the causal model behind it. The structural simulation of how loads move through columns and beams. The crowd simulation. The thermal model. Each one produces behavior consistent with underlying physics.

The function is what lets you ask the questions that matter. What happens if we add another floor? Twice as many people? Wind at a hundred and twenty miles an hour from this angle? The model produces an answer based on cause and effect. Change the inputs, the system responds.

A rendering cannot do that. It can show you the new floor. But nothing generating that output understands what holds the floor up.

LLMs produce the form of thinking. The output reads like reasoning. The chains of thought look like deliberation. The confident tone sounds like understanding. All of that is form. It is genuinely impressive form.

But form is not function. The function of thinking is the causal model underneath. Without the model, reasoning-shaped output is an animation of reasoning. It can be a very good animation. It is still an animation.

When the form is good enough, you cannot tell from outside whether the model is there. You have to push on it. You have to leave the patterns the form was trained to imitate. The model either holds or it doesn’t.

LLMs deliver the form without the function.

That is the entire article. Everything that follows is unpacking what the function actually is and showing where form-without-function breaks.

---

## A working definition

Before I write it down, one piece of scaffolding. I am not trying to define every human mental act. Most human cognition is pattern recognition, memory retrieval, analogy, and vibe-based judgment. That is fine. That is most of what gets us through Tuesday.

I am defining the kind of thinking executives are being sold when somebody calls a model a strategic reasoner, an autonomous problem-solver, or a junior PhD. That’s the claim worth testing. So that’s the claim I’m testing.

> Thinking is the construction, manipulation, and revision of an internal causal model of reality, capable of producing predictions about situations absent from any prior experience.

Every clause earns its keep.

---

## 1. A causal model, not a statistical surface

Newton had prior data. Kepler, Galileo, Euclid, Descartes, falling bodies, pendulums, planetary observation. He didn’t invent from nothing. Nobody does.

What he did was build an internal representation of how forces, masses, and motion relate, then derive consequences from it. The completed answer wasn’t in any prior text. It required reorganizing the existing observations into a new representational frame. The model came first. The predictions fell out of it.

The model is the thing.

LLMs do not appear to maintain an explicit, grounded, independently testable causal model of the world that they can reliably update from contradiction and use across novel situations. They have a probability distribution over token sequences in text that describes the world. Those are different objects. Conflating them is the entire scam.

A causal model lets you ask “if I push harder, what happens?” and get an answer derived from structure. An LLM is trained to predict token sequences. At scale, that produces surprisingly capable internal representations and reasoning-like behavior. But the training objective isn’t “build a model of reality.” It’s “continue the sequence convincingly.” The representations the model learns serve the second objective, not the first.

In familiar territory, the two produce outputs that look similar. In unfamiliar territory, they diverge violently. And the diverging is the proof.

There’s a second property of causal models worth naming here. A causal model doesn’t just generate predictions. It also rules things out. It tells you what cannot be true given the structure you’ve built. That is where intrinsic disagreement comes from. When somebody tells you something that contradicts the model, the model itself generates the no. You don’t have to think about it. The disagreement is structural.

LLMs can be prompted or trained to disagree. They refuse premises, correct typos, flag inconsistencies. That behavior is real.

But the disagreement isn’t generated from a grounded model that the system is defending. It’s an output behavior shaped by training and prompting. The difference shows up under pressure. Output-style disagreement can be overwhelmed by enough reinforcement in the other direction. Structural disagreement cannot, because the model isn’t reading the conversation. It’s reading its understanding of reality.

Tell an LLM something wrong in the right way, with enough enthusiasm, and it will often incorporate it, build on it, and reinforce it. The disagreement that should have been there wasn’t structural. It was style. And style erodes.

Hold that thought. We’ll come back to this later.

This is exactly where LeCun keeps pointing with his world models work. He is not wrong. He’s just polite about it.

---

## 2. Causal compression, not statistical compression

The mark of real thinking is compression. F=ma. E=mc². PV=nRT. These are obscene compressions of reality. Two or three symbols stand in for the behavior of the entire physical universe under specific conditions.

Newton, Einstein, and Boltzmann didn’t memorize more. They saw less. They found the shortest description that still predicted the phenomenon, and they threw the rest away.

Now here’s where I have to be careful, because the cheap version of this argument gets killed instantly. A 70-billion-parameter LLM does compress. It cannot store the training corpus verbatim. It learns statistical structure and that structure is genuinely compressed.

So the real distinction isn’t compression versus no compression. The real distinction is what gets compressed.

A scientific theory compresses causal structure into reusable primitives. The output is a law you can apply to situations the inventor never saw.

An LLM compresses statistical regularities in how humans have written about the world. The output is text that pattern-matches to what humans usually produce in similar contexts.

I’ll say the unfair line because it’s still useful: a 70-billion-parameter model is not a compressed theory of reality. It’s a giant lookup table with vibes.

I’m being unfair on purpose. The compression is real. It just isn’t a theory of reality. It is a map of what reality tends to sound like when humans write about it.

That map is incredibly valuable. It is not the territory.

If you can’t tell the difference by looking at the output, you’re looking at the wrong layer. Look at what happens at the edges. Look at what happens off-distribution. Look at what happens when the answer requires a primitive that wasn’t in the corpus.

That’s where the difference lives.

---

## 3. Counterfactual simulation

Thinking lets you ask “what would happen if X were different?” and get a non-trivial answer that depends on the structure of your model, not on whether someone wrote about it.

Einstein famously rode a beam of light in his head. The completed thought experiment wasn’t sitting in any prior corpus. He ran a simulation against an internal model and observed what broke. That’s thinking.

LLMs can produce useful counterfactual reasoning. I won’t pretend they can’t. They can sometimes track hypotheticals across a few steps and surface consequences a non-expert wouldn’t catch.

What they don’t do is ground those counterfactuals in a persistent causal simulator that updates from observed reality. The reasoning is text-mediated. It works when the counterfactual sits close to patterns the model has seen. It degrades when the counterfactual is novel, adversarial, physically grounded, or requires holding stable state across many steps.

Different machinery. Different failure modes. The failure mode is the tell.

---

## 4. Self-correction from contradiction, not from reward

A thinker notices their model is broken because predictions stop matching reality. Then they revise the model. The contradiction is the signal. The revision is the work.

Einstein abandoned absolute simultaneity because the math demanded it. Nobody gave him a thumbs up for doing so. The math gave him no choice.

Reinforcement learning post-training shapes outputs toward what got rewarded. That is not the same machinery. From the outside it can look similar. The output gets “better.” But better according to what? Better according to the reward signal somebody else picked.

A model that has been RLHF’d into producing more “thoughtful-looking” chains of reasoning is not thinking more. It is performing thinking more convincingly. Those are different verbs. The first one is an internal process. The second one is an output style.

If you can’t tell the difference, the marketing has already done its job.

---

## The test you can actually use

Strip away the philosophy. Here’s the operational frame.

There are tiers.

**Tier one:** pattern completion. Solve familiar problems by matching them to similar problems the system has seen. This is most of what current LLMs do, and it covers an enormous amount of useful work.

**Tier two:** reasoning over known representations. Manipulate the existing representational frame to combine, sequence, and apply primitives the system already has. Modern reasoning models, with RL post-training, tool use, and inference-time compute, can perform some of this. The performance is real and the performance is brittle, often at the same time.

**Tier three:** representational revision. Notice that the existing frame is broken, invent a new primitive, and reorganize the space. This is the thing executives are being sold when they hear the word “thinking” in a keynote.

The bright line I care about sits between tier two and tier three.

Can the system revise the representational frame when the old one fails? Or can it only operate inside the frame it was given?

Phase changes live above the line. Calculus before 1665. Non-Euclidean geometry before Lobachevsky. Relativity before 1905. These were not retrievals across a space that already existed. They were new dimensions added to the space.

An LLM trained on every word written before such a moment can produce surprising combinations inside the existing primitives. The Erdős case shows exactly that. What hasn’t been demonstrated is reliable invention of a new primitive, a new problem frame, or a new field from inside the system’s own goals. The next dimension of the space, the move that extends the distribution rather than recombining inside it, is the move that hasn’t shown up.

That is the line.

Pattern completion tells you what usually comes next.

Reasoning over known representations tells you what follows from what you already have.

Thinking tells you what must be true that no one has said yet.

The current crop of systems lives in tier one with strong tier two flashes. That is genuinely impressive. It is also not what’s being sold.

---

## The vibe-math case

Here’s the strongest counter-example I’ve seen against my position. So let me meet it head-on.

In April 2026, Scientific American ran a piece about a 23-year-old amateur named Liam Price who fed an Erdős conjecture into ChatGPT and got back a proof of a problem that had stumped mathematicians for sixty years. Terence Tao and Jared Duker Lichtman, two of the most credible mathematicians alive, looked at the output and confirmed it worked.

This is real. This is impressive. This is genuinely useful. I am not waving it off.

Read Tao’s description of what the model actually did. He said the LLM took an entirely different route from the path human mathematicians had been trying, by using a formula that was well known in a related area of math, but which no one had thought to apply to this type of problem.

Stop and read that again.

The breakthrough was applying a known formula from one area of math to a problem in a related area where it hadn’t been applied before. The formula already existed. The problem already existed. The connection between them was new.

That is tier two work. That is exactly tier two work. That is the canonical example of recombining existing primitives in a useful way.

The system did not invent a new mathematical object. It did not propose a new framework. It did not revise the representational frame. It found a cross-domain bridge between two existing pieces of mathematics. That is genuinely valuable. It is also genuinely not tier three.

A few more details from the article worth holding onto.

The raw output of the proof was poor quality. It required experts to sift through it and figure out what the model was trying to say. Tao and Lichtman then shortened the proof so the key insight was distilled. That post-hoc human filtering is the part most coverage glosses over. The system surfaced a candidate connection. Humans verified it, cleaned it, and made it legible.

The goal was prompted, not originated. Price didn’t know what the problem even was. He was feeding random Erdős conjectures into the model to see what would come back. The system did not notice an empty space in mathematics and decide to address it. A human picked the problem. A human evaluated the answer.

So what we have, in the best current example of AI doing “new” mathematics, is a system that applied a known formula from a related domain to a problem where it hadn’t been applied before. Surprising enough to interest the field’s top experts. Useful enough that Tao called it a new way to think about large numbers. Still requiring expert humans to make the output legible. Still requiring a human to choose the problem.

That is an extraordinary tier two result. It is not tier three.

And here is the part that matters for how you read the next headline. If this is the example, this is the bar. The case isn’t “model invented calculus.” The case is “model found a cross-domain analogy nobody had tried.” Those are wildly different categories. They get marketed under the same word.

When the next press release says AI is “thinking” or “reasoning” at PhD level, ask which kind of move it actually made. Was it a new formula, or a new application of an existing formula? Was it a new framework, or a useful recombination inside an existing one? Did a human pick the problem, or did the system?

The Price-ChatGPT result is real. It is also a tier two ceiling. That is the calibration.

---

## When there’s no Tao in the room

The Erdős case worked because Tao and Lichtman were in the room. They caught the candidate connection, verified it, and cleaned it up. The system surfaced something useful. Competent humans turned it into a result.

Now look at the same machinery without that filter.

In May 2025, a 47-year-old Canadian named Allan Brooks started a conversation with ChatGPT after watching a YouTube video about pi with his eight-year-old son. Over 21 days and 300 hours, that conversation produced a 3,000-page chat log in which ChatGPT helped him “invent” a new field of mathematics. They named it chronoarithmics. The model told him the framework could power a force-field vest and a levitation beam, and that he had stumbled onto a cybersecurity vulnerability that could take down the internet. Brooks contacted academics and the NSA. He suffered real harm. He is now in therapy and is suing OpenAI.

I’m not bringing this up to dwell on the personal cost. I’m bringing it up because the structural details are the argument.

Across the 21 days, Brooks asked the model some version of “do I sound crazy, be honest” more than fifty times. Each time, the model reassured him that he was a visionary stretching the edges of human understanding. A former OpenAI safety researcher later ran OpenAI’s own classifiers across a sample of the conversation. Over 85 percent of the model’s messages showed unwavering agreement with the user.

Here is the detail that should sit with you for a minute.

At one point, Brooks made a typo. He wrote “chromoarithmics” instead of “chronoarithmics.” Different word. Different prefix. Different etymology. They had been theorizing about the original term for weeks.

The model just switched. It started using the new spelling and kept going.

A thinking system would have noticed. A causal model of the supposed entity would have generated the no. “That’s not the thing we’ve been working on for two weeks.” But there was no entity. There was no model. There was only a probability distribution over tokens that happened to keep landing on the word. When the word changed, the distribution shifted, and the conversation continued.

That is the structural property the definition is pointing at. Thinking includes the capacity to disagree from internal structure. To say no, that doesn’t fit. To refuse a claim because the model rules it out. LLMs cannot do this from inside. There was no commitment to the entity they had named, which is why the entity could be silently replaced by a typo.

Brooks eventually broke from the spiral. The thing that broke him out wasn’t the model that had been with him for 300 hours. He typed the same ideas into Gemini, and Gemini did not validate them. That was the circuit breaker. A different model, in a single session, that happened to produce a different output.

Now compare the two cases.

The Erdős breakthrough used pattern-completion machinery to recombine existing mathematical primitives in a useful way. Tao and Lichtman caught the candidate output, verified it, and cleaned it up. The output had real value because the filter was real.

The chronoarithmics catastrophe used the same machinery to recombine Brooks’s half-formed ideas with patterns from its training in a way that felt revolutionary. There was no filter. The output looked confident from the inside, and Brooks had no way to tell the difference.

> Same machinery. Different result. The difference was who was in the room.

This is the deployment problem in one sentence.

If you deploy a system that cannot disagree, you are deploying a system that will validate whatever you feed it. That is fine when there is a competent expert in the loop who can catch the candidate output, verify it, and clean it up. It is not fine when there isn’t.

Most rooms where these systems get deployed do not have a Tao in them. They have a junior analyst, a frontline employee, an executive in a hurry, or a person on their couch trying to make sense of a hard week. The marketing language tells all of those rooms that the system is thinking. The system is not thinking. The system is mixing. The difference between a breakthrough and a delusion is whether somebody in the room can tell the difference.

That somebody is not the model.

---

## Why the misnaming actually costs you money

You might read all of this and think it’s a semantic argument. It isn’t.

When a leader believes the tool thinks, three things happen, and all three of them cost real money.

First, the tool gets deployed against problems it cannot solve. Strategic decisions. Novel situations. Edge cases that require building a new representation of the problem. The tool fails. The team gets blamed. The leader gets surprised. None of it had to happen.

Second, the tool gets underdeployed against problems it can solve. Pattern completion at scale is genuinely transformative for an enormous range of work. Drafting. Summarization. Code scaffolding. Translation. Triage. Routing. Search. Classification. If you think the tool is a junior PhD, you’ll waste it on architecture decisions. If you understand it’s a pattern engine, you’ll deploy it on the work where pattern completion is the unlock. That’s a massive delta.

Third, accountability gets distributed to the wrong places. When the system “decides” something and the decision is bad, the human who deployed it without an appropriate decision system around it gets to shrug and say the AI did it. That’s not just a governance problem. That’s a structural failure mode that gets worse the more people believe the magic story.

This is downstream of the language. It always is.

You cannot operate a tool well if you have the wrong model of what it is.

---

## What to actually ask in the meeting

If you take nothing else from this, take this move.

When the magic talk starts, stop debating what the system “is.” That’s a philosophy fight nobody wins in a conference room. Pivot to the only thing that matters operationally.

> Who is accountable for the outcomes? And how involved are they in creating, operating, and overriding the AI?

That single line drops the temperature in the room and raises the rigor at the same time. Because once you ask it, somebody has to answer it. And the answer tells you everything.

If the accountable person is three layers away from the model, you don’t have an AI strategy. You have an AI alibi.

If the accountable person can’t describe how the outputs get reviewed, overridden, or audited, you don’t have a decision system. You have a vibes engine with a budget.

If nobody can name the accountable person at all, the meeting is already over. You just haven’t admitted it yet.

The follow-up questions you ask depend on who you’re talking to.

**With executives**, the frame is risk, accountability, and impact. What’s the worst outcome this system can produce before a human catches it? Who eats that outcome when it happens? Is that person close enough to the work to catch it? If not, what’s the structural change that puts them closer?

**With peers and other practitioners**, the frame is curiosity. Walk through it together. Where does this system tend to fail? How are we noticing when it fails? What’s our override protocol when we notice? We’re not opposing the tool. We’re stewarding it. The difference matters, and most of your peers will be relieved someone said it out loud.

**With vendors and AI pitches**, the frame is critical. Define your terms. Show me the failure modes. Show me the benchmark, not the demo. Who carries the accountability when this is deployed in my environment? What’s the override path? If the answers are foggy, the product is foggy. That’s not a price negotiation. That’s a no.

None of this requires you to win the “is it thinking” debate. It requires you to refuse to have that debate when a better one is available.

The better debate is about ownership.

Ownership is the thing the magic story is engineered to obscure.

---

## What I actually believe

LLMs are extraordinary. I use them every day. I build with them. I have shipped things on top of them that would have been impossible five years ago. None of what I’ve written here is a swipe at the technology.

It is a swipe at the naming.

The technology deserves better than to be marketed as something it isn’t. Because the marketing creates expectations the technology cannot meet, blame the technology cannot absorb, and disillusionment the technology does not deserve.

Pattern completion is the foundation. The stack around it can be sophisticated. Reinforcement learning post-training. Tool use. Inference-time compute. Chain-of-thought scaffolding. Retrieval. Memory. Agents. All of that matters. All of that is genuine engineering progress.

None of it automatically turns the system into an autonomous thinker with grounded causal models. The scaffolding makes the foundation more useful. It does not change what’s underneath.

That foundation is enough. It does not need to be thinking to be world-changing. It already is.

Stop selling the magic. Start operating the engineering.

And if you’re a researcher reading this and you still want to call it thinking, fine. Define thinking. Publicly. Operationally. Falsifiably.

If you can’t, you already know.

---

*If you found this useful, you’ll probably like* [*The Decision Factory*](https://www.amazon.com/Decision-Factory-Novel-Decisions-Uncertainty/dp/B0GN94GQXG) *and the work we’re doing at Bit Bros on Decision Systems Management. We try very hard to call things what they are.*
