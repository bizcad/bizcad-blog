---
title: "Is an AI a Duck?"
date: '2026-12-27T12:00:00.000Z'
excerpt: "I don't care how an AI thinks. I care whether its outcome satisfies the contract."
author: Nicholas Stein
tags: [ai, governance, zero-trust, critical-thinking, separation-of-duties, faca, srcgeee, philosophy]
---

*December 27, 2026 - Nick Stein*

---

If I ask an AI for a duck and it tells me, "I'm done," what do I have?

So far, I have its word that it's done. I still don't know whether I have a duck.

Now suppose I gave it $50, and the only duck that meets my requirements costs $75. It comes back without one. Did it fail? What should it have done?

Who decided what would qualify as a duck? Who went looking for one? Who checked what came back? And if there's no duck, who still owes me one?

I don't want whoever did the work to be the only one deciding whether I got what I asked for. In accounting and software development, I'd call that separation of duties.

I may decide to use Claude, Copilot, Grok, or a model from another AI company. I don't need to know everything happening inside their models. I may ask several of them to evaluate the same problem independently. I need to know whether their outcomes satisfy my requirements.

If it looks like a duck, walks like a duck, and quacks like a duck, then for the purposes of my contract, it's a duck. Somebody has to say what counts as a duck, and somebody has to check.

## Being Right Isn't Enough

One of the principles behind my SRCGEEE/FACA architecture, described below, is that fitness for purpose matters more than being right in the abstract. A healthy, unquestionably authentic duck is no use to me if what I need is a rubber duck for the bathtub.

- An answer can be logically defensible and still be unsuitable for its intended purpose.
- A program can execute successfully and still fail to satisfy the customer's requirements.

Being correct and being fit are different tests. I don't expect an AI model to settle both for me.

That means somebody has to establish the requirements, authorize the work, evaluate the results, and see that failures get attention. There's no reason one participant should do all four. There's certainly no reason it should always be me.

## The Three Legs of the Internal Control Stool

In accounting and auditing, separation of duties is fundamental. Think of it as a three-legged stool: authority, execution, and evaluation.

In a well-controlled company, purchasing and receiving involve three different people: one determines the need, one places the order, and one verifies receipt.

Paying involves three different people too: one approves the payment, one processes the invoice, and one writes the check.

The whole purchase involves at least three different departments: purchasing, accounts payable, and treasury.

People don't have to be dishonest or stupid for that to go wrong. A system that depends entirely on one person's integrity and capability is a poorly controlled system.

The same is true of agentic systems, and for the same reasons.

The American political system has the same three legs: Congress makes laws, the executive branch enforces them, and the judiciary interprets them and resolves disputes. In practice, their powers overlap, and their independence is frequently tested. But the underlying principle remains valuable: authority, execution, and evaluation should not be concentrated in a single participant.

The participants must be capable of disagreeing. Three branches that always agree without independent examination aren't much better than one.

## SRCGEEE: My Way of Approaching Problems

I call my approach SRCGEEE. What makes it work is FACA, or Failure As Completion Architecture.

SRCGEEE describes a recurring process:

- **S: Sensation.** Something happens that deserves attention.
- **R: Research.** Determine what is known, unknown, and discoverable.
- **C: Composition.** Determine what can be done and how.
- **G: Governance.** Determine what is authorized and whether it should be done.
- **E1: Execution.** Perform the authorized work.
- **E2: Evaluation.** Independently assess the outcome.
- **E3: Evolution.** Improve the system based on what was learned.

The three legs are in there: G is authority, E1 is execution, and E2 is evaluation.

Together, those seven areas make up the Arc, the decision-making structure. A unit of work may take many runs through the Arc.

I don't want one enormous intelligent agent controlling everything. That is a leftover from monolithic architecture. I want a swarm of Practical Purposeful Agents, or PPAs, that can cooperate while remaining accountable for their own work. A PPA is an implementation of the Arc for a specific purpose.

## Failure As Completion: I Still Need the Duck

Back to my $50. I authorize a PPA to spend up to that much for a duck, and the only one it can find that meets my requirements costs $75.

I want it to come back and tell me what it found, what the duck costs, and why it didn't buy it.

**The attempt is complete. The contract is unfulfilled. I still don't have a duck.**

That distinction is the heart of FACA. The failure goes on the record, and the obligation stays open until somebody fulfills it or releases it.

### A Pyramid of PPAs

Each phase of the Arc can call another PPA. Those PPAs can call others in turn, building a pyramid of PPAs. Each PPA answers to the one that called it. That means the caller can send somebody else looking or ask whoever has the authority to approve another $25. Even if the increase is approved, somebody still has to check that the duck delivered is the duck ordered.

### Three Tries, Then Escalate

What prevents runaways? I also use a bounded retry rule, typically three attempts, before escalating responsibility. I wrote about that in [Three Strikes to Steady State](https://bizcad.github.io/bizcad-blog/2026/04/21/three-strikes-to-steady-state.html). Three tries won't guarantee a duck. They will keep that PPA from endlessly consuming resources while pretending to make progress. The larger process has its own limits.

Eventually, someone or something with different capabilities or authority must become involved. That may be another PPA. It may be a model from another AI company. Or it may be a human.

The responsibility doesn't disappear merely because the execution failed.

## The Contract Is the Source of Accountability

My PPAs communicate through contracts. A contract starts with Sensation: something happens that deserves attention, such as my asking for a duck. That becomes the first entry in the contract. When one PPA calls another, that call is the next PPA's Sensation. And the two PPAs are chained together contractually. Each phase adds its record of the work, and the contract ends with a receipt. Like a conversation or a negotiation, it may take multiple iterations.

The receipt says whether the contract was fulfilled or unfulfilled. The caller does not necessarily need to know how the provider accomplished the work, but the evidence is there if it wants to check.

For my duck, the receipt might look like this:

| Duck purchase receipt | |
|---|---|
| Requested | One duck that meets my requirements |
| Authorized | Up to $50 |
| Found | One qualifying duck, at $75 |
| Spent | $0 |
| Attempt | Complete |
| Contract | Unfulfilled |
| Reason | Price exceeds the authorized limit |
| Still owed | One duck |

The PPA stayed within its limit, and I still don't have a duck. The receipt shows both.

## Zero Trust Is More Than Authentication

Zero trust is a security model that came out of networking. The older approach treated anyone already inside the network as trusted. Zero trust drops that assumption and checks every request, wherever it comes from. The shorthand is "never trust, always verify."

What matters to me is that each PPA is an independent piece of software that can run anywhere on a network. Belonging to the same swarm doesn't make one PPA trusted by another.

Likewise, knowing who someone is does not automatically mean they should be permitted to do something. That applies to humans, AI agents, services, and other participants.

In addition, a model's reputation doesn't establish the correctness of its answer. And a successful execution doesn't establish that the result was fit for purpose.

I'm not calling anyone dishonest. I just won't let trust stand in for authentication, evidence, and authorization.

## Why I Use Multiple AI Vendors

I use Claude, Copilot, Grok, and other AI systems for more than their different capabilities. I want independent perspectives. That is separation of duties again.

One model can research a problem. Another can challenge its conclusions. A third can evaluate an implementation. But different vendors don't automatically guarantee independent judgment. Copilot, for instance, may be running on the same model I've already asked, and could bring the same biases with it. The responsibilities must be separated too, and each evaluator has to check the evidence against the same contract for itself.

## Why Are You Asking Me?

Intelligence is a resource, not the governor. The model can advise; Governance decides what is authorized.

I don't need an AI model to tell me that $75 is more than $50. And I certainly don't want it asking me. Comparing two numbers is a job for code. Raising the limit takes authority, and that's the only part worth asking anybody about.

I'm willing to spend tokens having a model help me write and test the code that checks the price against the authorized limit. Why would I spend tokens having it make the same comparison every time I purchase a duck or anything else?

I call that **deterministic first**. Use the model to design and build the price-checking program once, then let the code repeat it. If nobody can find a $50 duck for six months, I might want a model to investigate what happened to the price of ducks. That's a better use of intelligence than comparing two numbers.

The most valuable thing in my universe is my attention, because it's scarce. I'm building this automation so that I don't need to be pestered by thousands of questions and decisions. I'd rather spend that attention using my expertise to do my job than on painful, repetitive tasks. I set the limit. After that, I want to be the last resort.

## Critical Thinking Is Not Disobedience

The PPA can tell me my $50 limit is unrealistic. It can't raise the limit itself. That takes somebody with the authority, who may or may not be me.

I can accept the result of an authorized process while questioning whether the process should be improved.

The mechanisms for challenging, evaluating, and improving the rules must remain separate from the authority to execute under those rules.

Separation of duties applies here too. When an executing agent runs into a difficulty, it reports the problem. The fix is designed and made by another agent and goes into the next version, which is then evaluated by somebody else.

Otherwise, every participant becomes its own legislature, executive, and judiciary. We've all seen how poorly that arrangement can work in human institutions. I see no reason to reproduce it in artificial intelligence.

## The Duck Test

I don't need my AI agents to be virtuous. I need them to be useful, accountable, and governed.

I don't have a duck just because the AI says so. Somebody other than whoever delivered it has to check whether it satisfies my requirements for being a duck. If it does, I can use it.

If it doesn't, the attempt can be complete while the contract is unfulfilled. That's why I call it Failure As Completion Architecture. The failure tells us what needs attention next, and somebody still owes me a duck.

Somebody can try another duck. And if none of the ducks work, perhaps I need to reconsider what I was trying to accomplish in the first place.
