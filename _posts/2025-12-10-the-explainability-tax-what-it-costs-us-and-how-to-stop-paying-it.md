---
layout: post
title: "The Explainability Tax: What It Costs Us and How to Stop Paying It"
date: 2025-12-10
excerpt: "Why companies pay twice for AI systems they barely use, and how to stop funding organizational theater"
author: John Brandon Elam
series: decision-systems
medium_url: https://medium.com/p/e82750e1fbfb
---

*Why companies pay twice for AI systems they barely use, and how to stop funding organizational theater*

Your fraud detection system could catch 95% of fraudulent transactions. The version you actually deployed catches 87%. That 8-point gap costs your company $12 million annually. Why? Because nobody in the approval chain understood gradient boosting well enough to sign off on it. Six months of meetings later, you settled for the explainable model everyone could understand, even though it performs worse.

> Welcome to the Explainability Tax.

I’ve spent years designing decision systems, and explainability always shows up as a constraint. But it’s not just technical explainability (can we audit the model for bias?) that shapes projects. It’s organizational explainability: will the VP sign off on this? Will the team adopt it? Will stakeholders trust it enough to use it? That second form kept showing up as the binding constraint. Not the technology. Not the data. The dynamics of explanation.

There’s a tax we’re paying that doesn’t appear on any balance sheet. It shows up as delayed projects, abandoned innovations, and the grinding friction of explaining sophisticated systems to people who feel overwhelmed by technical complexity. This is the Explainability Tax: the price organizations and society pay to keep things understandable, even when understanding comes at the cost of progress.

This tax comes in two distinct flavors, and understanding the difference between them is the first step toward paying only the one that’s actually worth paying.

## The Two Flavors of Explainability Tax

**Flavor One: The Compliance Tax** This is the explainability we owe to regulators, consumers, and society. When a bank denies your mortgage application, you deserve to know why. When an algorithm determines your insurance premium or influences a hiring decision, transparency isn’t just nice. It’s necessary. This tax exists because we’ve learned, painfully, what happens when powerful systems operate without accountability. Redlining. Discriminatory lending. Algorithmic bias that perpetuates historical injustices.

**Flavor Two: The Organizational Tax** This is the explainability you owe your VP who never took a statistics course, the executive who trusts a McKinsey deck more than the PhD data scientist on staff, the leadership team that demands interpretable models not because of regulatory requirements but because complex systems make them uncomfortable. This tax is self-imposed, paid in endless PowerPoint decks, dumbed-down analyses, and innovations that never ship because nobody in the approval chain feels confident enough to green-light them.

One of these taxes is worth paying. The other is costing us more than we realize.

## What This Tax Actually Costs

The Explainability Tax isn’t metaphorical. It has real, measurable costs:

<figure>
  <img src="https://cdn-images-1.medium.com/max/800/1*sNV6e9RwwdTzjVheePY15A.png" alt="" width="2816" height="1536" loading="lazy">
</figure>

**Performance Gap**: The delta between what’s technically possible and what actually gets deployed. Your fraud detection system could catch 95% of fraudulent transactions, but the explainable version catches 87%. That 8-point gap? That’s the tax.

The numbers tell a sobering story. Research across the industry shows that 80% or more of machine learning projects stall before ever deploying a model. Among the 20% that do make it to production, the average time from completion to deployment is 18 months. Only 11% of data scientists report that their models are always deployed.

Think about that for a moment. Organizations hire talented people, those people build working solutions, and then those solutions sit in a repository somewhere while committees deliberate. The technical work is done. The value is proven in testing. But the organizational explainability tax keeps it from ever reaching production.

**Time Delays**: The model that takes three days to build but six months to get approved. Data science teams spending more time making slides than making discoveries.

**Resource Drain**: Top engineers stuck in explanation mode instead of building mode. Teams that exist primarily to translate technical work into language executives will accept.

**Innovation Suppression**: The projects that never start because everyone knows “we could never get approval for this.” The opportunity cost is invisible but enormous.

**Who Pays?** Everyone. Companies pay in slower time-to-market and competitive disadvantage. Consumers pay through worse products and services. Society pays through slower innovation. Technical talent pays in frustration, often by leaving for organizations that feel like better fits.

## The Compliance Tax: Worth Paying

Let’s be clear: the compliance version of the Explainability Tax is worth paying. In fact, it’s one of the better investments we make as a society.

People deserve to understand the systems that govern their lives. When an algorithm affects your ability to get a loan, rent an apartment, or get a job, you have a right to know why. This isn’t feel-good rhetoric. It’s foundational to a functioning democracy.

Explainability creates accountability. When we can see *why* a system made a decision, we can identify when it’s wrong. Black boxes can perpetuate errors indefinitely because nobody can see inside to fix them.

We’ve seen what happens when powerful decision-making systems operate without transparency. Redlining systematically denied mortgages to people in predominantly Black neighborhoods. Discriminatory lending practices were hidden in opaque criteria. The black box has been abused before, often deliberately. Requiring explainability is how we prevent history from repeating.

I’d rather have slightly less precise models that are more understandably fair than perfect black boxes we can’t audit. That’s a tax worth paying. Non-technical people (like applicants for housing loans or job candidates) should not be subject to models and outcomes that literally no one can explain.

The compliance tax protects people from systems they don’t control and didn’t choose. It’s expensive, sometimes frustratingly so, but it’s the right kind of expensive.

## The Organizational Tax: A Self-Imposed Wound

Now we get to the more challenging part: the explainability tax that organizations inflict on themselves. This is the tax paid when technical teams spend more time making PowerPoint decks than making discoveries. When innovation dies in committee because nobody feels confident enough to approve it.

This version of the explainability tax is paid entirely by companies, and unlike the compliance tax, it’s entirely optional.

## The Root Causes

Understanding how we got here helps us see the path forward:

**The Comfort Gap**: Somewhere along the way, being uncomfortable with quantitative topics became socially acceptable in a way that other knowledge gaps aren’t. Imagine someone in a leadership role saying “I don’t do reading” or “I’m not a writing person.” We’d find it concerning. But discomfort with numbers and algorithms often gets a pass, even as we build an economy that runs on data.

**The Hype-Complexity Industrial Complex**: Executives struggle to trust their technical teams partly because they’ve been repeatedly oversold on technology. Consulting firms sell AI magic while simultaneously making it sound so mysterious that internal teams seem incapable of handling it. They profit from both sides: create 200-page decks that make straightforward concepts sound like arcane magic, then charge substantial fees to explain it. Your data scientist could have conveyed the same information in a 30-minute conversation, but after the hype cycle has been so relentless, it’s hard to distinguish healthy skepticism from learned helplessness. The key difference: vendors have sales quotas and consultants don’t live with the consequences. Your technical people do.

## The Real Costs

**Competitive Asymmetry**: While your team spends six months navigating approval processes for a basic machine learning model, more agile competitors may have already shipped three iterations. The organizational explainability tax creates competitive imbalance. Organizations that trust their technical teams move faster than those that don’t.

**Talent Erosion**: Your best technical people notice when their time is being used inefficiently. When data scientists spend 70% of their time making simplified presentations instead of doing actual data science, they start looking elsewhere. They migrate to companies that trust them, companies that value their expertise rather than constantly questioning it.

**Innovation Theater**: The fancy AI lab that never ships anything. The “center of excellence” that produces reports instead of results. The innovation team that exists primarily to signal that the organization values innovation. This is what emerges when organizations want the appearance of technical sophistication without the willingness to actually trust technical judgment.

## What You Can Do About This

The solution is straightforward but requires some discomfort: either trust your technical people more, or build your own understanding. Ideally both.

## For Organizations: Building Technical Literacy

**Substantive Technical Education**: Not “AI Fundamentals for Executives” sessions that avoid the hard parts. Actual technical education that includes working with data, understanding trade-offs, and sitting with the discomfort of not immediately grasping something. If you’re making decisions about ML systems, understanding concepts like loss functions and bias-variance tradeoffs becomes valuable: not because you’ll build models yourself, but because you’ll make better decisions about them.

Consider making technical literacy a development focus for senior leadership involved in technology decisions. Not a two-hour workshop: a structured program where executives work through real problems, complete exercises, and develop hands-on familiarity with how these systems actually work.

Consider tying leadership success metrics to successful ML deployments that deliver business value, not just “AI initiatives started” or “models built.”

**Immersion Programs**: Create opportunities for VPs to shadow data scientists for extended periods. Have them participate in sprint planning, sit in on technical discussions, observe how decisions actually get made. Exposure builds understanding. Understanding enables trust.

**Hire for Learning Velocity**: “Doesn’t know statistics yet but will learn” can be more valuable than “will resist learning new things.” Consider making intellectual curiosity and willingness to engage with technical complexity part of your leadership criteria.

## Or: Trust Your Technical People

If building technical literacy across leadership feels like too heavy a lift right now, the alternative is to extend more trust to the people you hired for their expertise.

**Trust Them More Than Your Vendors**: Your data scientists don’t have sales quotas. Your vendors do. When there’s a conflict between internal technical judgment and vendor promises, consider defaulting to your people.

**Trust Them More Than Consultants**: External consultants can provide valuable perspective, but they don’t live with the consequences of their recommendations. Your team does. When there’s disagreement between an external consultant and your lead ML engineer, the person who has to make it work might deserve more weight.

**Measure Results, Not Understanding**: If you can’t evaluate the technical approach, evaluate the track record. Does the side-by-side comparisons show this approach is more effective? Did the last three initiatives this team recommended work? That history might warrant trusting them on the fourth, even if the technical details feel opaque.

## For Individuals: Building Your Own Foundation

**You Can Learn This**: The math underlying most practical ML isn’t mystical. Linear algebra, calculus, probability, statistics. This is undergraduate material. It’s challenging, yes, but it’s not mysterious. If you can understand a P&amp;L statement or a legal contract, you have the intellectual capacity to learn how gradient descent works.

**Read Primary Sources**: You don’t need to read full research papers, but consider moving past watered-down business press summaries. Read the official abstracts and executive summaries from actual research. Learning the terminology smooths every subsequent conversation. When your data scientist says “we’re seeing high variance” or “the model is overfit,” understanding what that means lets you engage more meaningfully rather than nodding uncomfortably.

## For Technical Contributors

If you’re a data scientist or ML engineer stuck in an organization paying the explainability tax, you need to do two things simultaneously: get better at communicating and prepare to leave if nothing changes.

Business decisions get made emotionally first, then justified logically. Work with this reality. Instead of leading with “I trained a gradient boosted decision tree with 0.94 AUC,” lead with “This will catch $12 million in fraud we’re currently missing, and here’s how I validated that.” Tell stories about the fraudster who got away, the customer you’ll protect, the competitor who’s already doing this.

<figure>
  <img src="https://cdn-images-1.medium.com/max/800/1*MzmDD4dnCb80l6iphV97vQ.png" alt="" width="2816" height="1536" loading="lazy">
</figure>

Consider inviting leadership to strategic technical discussions: not to oversee, but to learn. Bring them into conversations where they can observe how you think and what trade-offs you’re navigating. The goal is for them to recognize where their knowledge gaps are and realize they either need to trust you or invest in building their own understanding.

But here’s the reality: if you’re certain your ideas have merit and they’re not being considered earnestly because of organizational explainability tax rather than legitimate technical concerns, leave. Find a company that trusts technical judgment. You’re investing your time and expertise somewhere it’s not valued. Better communication helps, but it won’t fix an organization that fundamentally doesn’t want technical solutions it can’t immediately understand. Life’s too short to spend it translating good work into PowerPoint decks that get ignored.

## For Non-Technical Stakeholders

If you’re not in a technical role but find yourself evaluating or approving AI systems, here’s the reality: the future involves AI systems supporting most day-to-day decisions that humans used to make alone. You don’t need to become a data scientist, but developing some literacy around these systems will serve you well.

Right now, when you don’t understand how something works, you face two uncomfortable options: trust blindly or reject defensively. Neither serves you well. Vendors may take advantage of blind trust. Defensive rejection might cause you to block genuinely good solutions because they feel unfamiliar.

The solution isn’t becoming technical. It’s developing enough literacy that you can ask the right questions. Can you distinguish between a vendor overselling capabilities and your team making a reasonable recommendation? Can you identify when someone is hiding behind jargon versus when the work is genuinely complex?

You don’t need to know how to code. You need to know enough that when someone says “the model has high bias,” you can ask “what does that mean for our business outcomes?” instead of nodding along or shutting down the conversation.

This isn’t about keeping up with the technical team. It’s about not getting misled. It’s about being able to participate meaningfully in decisions that affect your work. It’s about preparing yourself for a world where these systems are as common as spreadsheets are today.

Start small. Take one course. Read one book. Sit in on one technical discussion and ask questions when you don’t understand. The goal isn’t mastery. The goal is moving from “I don’t understand any of this” to “I understand enough to know what questions to ask.”

## Learn Enough to Be Effective

You don’t need to become an expert. You need basic competence in statistics and foundational ML concepts. From there, you can ask informed questions and go deeper on your own. That basic foundation gets you surprisingly far.

**Start with statistics:**

- [Seeing Theory](https://seeing-theory.brown.edu/) (Brown University): Interactive visualizations that make probability and statistics intuitive
- [StatQuest](https://www.youtube.com/c/joshstarmer) (YouTube): Clear explanations of statistical concepts without the fluff

**Then learn foundational ML:**

- [3Blue1Brown’s Neural Networks series](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi): Visual explanations that build real intuition
- [Fast.ai](https://www.fast.ai/): Build actual models from day one, understand theory as you go

That’s it. These four resources will give you enough foundation to have informed conversations, ask smart questions, and recognize when someone is overselling you. You don’t need a PhD. You need to decide to build basic literacy and spend a few weeks on it.

The barrier isn’t access or difficulty. It’s the decision to start.

## Leading Technical Transformation

Here’s an uncomfortable truth for enterprises: everyone is emphasizing the importance of using AI, but many of the people making that emphasis don’t yet understand how AI works, even at a foundational level.

You cannot strategically deploy technology you don’t understand. You cannot evaluate proposals you lack the background to assess. You cannot lead technical transformation if you’ve decided that technical understanding is someone else’s job.

**Not This**: “AI Fundamentals for Executives” (2-hour workshop with no math, heavy on buzzwords, light on substance)

**This**: A structured 12-week program where executives take actual courses, complete exercises, build at least one simple ML model themselves, and present technical work to peers for feedback. Make it rigorous. Make it meaningful for leadership involved in technical decisions. Make it clear that intellectual engagement with technology is now a core leadership competency, not an optional nice-to-have.

## Conclusion: Two Taxes, Two Responses

The Explainability Tax comes in two flavors, and they deserve different responses.

Pay the compliance tax. It protects people from opaque systems they didn’t choose. It creates accountability. It enables trust. In high-stakes domains where fairness matters, this tax is an investment in a functioning society.

Stop paying the organizational tax. It’s optional, paid by choice through cultures that value credentials over competence and comfort over progress.

Here’s what happens if organizations keep paying the organizational tax: competitors who trust their technical teams will move faster. Top technical talent will migrate to companies that value their expertise. “AI strategies” will produce reports, not results. Millions will go to consultants explaining things internal teams already understand. The gap will widen while everyone insists they’re being prudent.

The economy increasingly runs on science and technology. You can’t lead what you don’t understand. You can’t deploy what you can’t approve. And you can’t confidently approve what feels too complex to evaluate.

The resources exist. The path is clear. What’s needed is the decision to build understanding rather than staying in the comfort zone.

The opportunity is there.

---

**If you’ve paid the explainability tax (either flavor), I want to hear about it. Drop a comment with your story.**

**Want more on decision systems, AI strategy, and building things that actually work? Follow me here and subscribe to get new posts in your inbox.**

---

**Further Reading:**

- [Seeing Theory](https://seeing-theory.brown.edu/): Interactive probability and statistics visualizations
- [Fast.ai](https://www.fast.ai/): Learn practical deep learning
- [3Blue1Brown](https://www.3blue1brown.com/): Beautiful math explanations
