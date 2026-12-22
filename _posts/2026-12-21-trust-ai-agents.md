---
layout: post
title: "We Never Held People to This Standard"
subtitle: "AI agents can be tricked, and so can people. Organisations manage that risk with limits, accountability and trust earned over time. Agents will most likely get the same. Limits work whichever model runs the agent."
description: "Hidden text tricks AI agents. Fake bosses trick people: business email fraud cost $3B in 2025. We manage people with limits and earned trust. Agents are next."
share-description: "Hidden text tricks AI agents. Fake bosses trick people: business email fraud cost $3B in 2025. We manage people with limits and earned trust. Agents are next."
date: 2026-12-21
permalink: /trust-ai-agents/
share-img: "/assets/images/og-trust-ai-agents.png"
tags: [ai-agents, ai, ai-security, software-architecture, futureofwork]
discuss:
  linkedin: "https://www.linkedin.com/posts/vikrantj_aiagents-artificialintelligence-cybersecurity-share-7541044965158846464-y4DV"
---

In early 2024 a finance employee at Arup's Hong Kong office joined a video call with what looked like the company's chief financial officer and several colleagues. The employee had doubts about the request at first and put them aside. Over 15 transfers, the employee sent $25.6 million to fraudsters. The CFO and the colleagues on the call were deepfakes.

In August 2025 the browser maker Brave published a test of Perplexity's Comet, a browser with an AI agent built in. One hidden instruction in a Reddit comment could make the agent hand the user's account to an attacker.

The two attacks have the same shape. Someone slipped in an instruction that looked legitimate, and the target followed it. One attack cost a company $25.6 million. The other was a demonstration. Yet we file the first under fraud and treat the second as evidence about whether agents can be trusted at all.

**We are holding agents to a standard we never held people to.**

---

### New for agents, old for people

In [the last article](/software-built-to-save-effort/) I argued that the AI agent now stands between the user and the software. That way of working brought problems software didn't have before. An agent has to show a website who it is. Someone has to decide which of its actions need a person's approval. Someone has to answer for what it does. And the agent reads everything put in front of it, including text written to hijack it. That last problem is called prompt injection.

Nobody has a settled answer to any of them yet. OpenAI said in December 2025 that prompt injection is "unlikely to ever be fully solved". The UK's National Cyber Security Centre said it "may never be totally mitigated". Anthropic tested its own browser agent against an attacker who kept adapting. Even with improved safeguards, between 1.4% and 2.4% of attacks worked.

Agents are changing faster than those answers can settle. Much of the effort so far has gone into the agent itself: better safeguards and better filters to make it harder to fool. Those defences are tuned to how today's models behave. I expect many of them to date as the models change. So may the standards built on them. That effort also skips a question. How did we handle these problems in people?

### People were never made impossible to trick

Set Anthropic's figures beside people. KnowBe4, which sells security awareness training, analysed 42 million simulated phishing attacks on 14.8 million employees. Before any training, 33.2% of them were likely to engage with the attack. After a year of training, 4.2% still were.

The two tests measure different things, so treat the figures as a rough comparison. The words used about them compare directly. KnowBe4 says the rate for trained staff falls to "just 4.2%". Anthropic says even 1% "still represents meaningful risk".

Business email compromise is prompt injection aimed at a person. An email, a call or a video meeting appears to come from a boss or a supplier, and it asks for a payment. The FBI's definition includes virtual meeting apps. The Arup call fits it. The FBI received 24,768 complaints about business email compromise in 2025, with reported losses of just over $3 billion. It counts $55.5 billion in exposed losses, in the US and abroad, between October 2013 and December 2023.

Approvals wear down under pressure. In 2022 an attacker broke into Uber. By the attacker's own account, they had an employee's stolen password and needed one more thing: the employee's approval of the login on their phone. They sent approval requests for over an hour. Then they messaged the employee on WhatsApp, posing as Uber IT, and said that accepting one would make the requests stop. The employee accepted.

There is no standard that makes a person impossible to con. I think the reason is that people's work is too dynamic to standardise. Every request arrives with its own context: who is asking, what the money is for, what counts as normal this month. A rule written in advance can't hold all of that. An agent doing the same work meets the same limit: no rule written in advance can make it impossible to con.

The FBI's advice shows what we do instead. It tells businesses to "use secondary channels and/or two-factor authentication to verify requests for changes in account information." That advice puts a check around the person. It expects the person to be fooled some of the time. The Arup employee did use a second channel and checked with the head office in the UK. By then the money had gone. A check has to come before the money moves.

### Organisations limit people, and agents are next

Organisations manage this risk with limits. A company card has a spending cap. A payment above a set amount needs a second signature. Every action leaves a record. A staff badge shows who made it. A named person answers for the result. Each of these shrinks the damage when someone is fooled, or makes the con easier to catch.

The agent versions are already appearing. In April 2025 Mastercard announced Agent Pay, and Visa launched Intelligent Commerce. Both issue payment tokens to agents. Those tokens are the agent's company card. Agent hosts such as Claude and ChatGPT can require a person's approval before an app running inside them triggers an action. That is the second signature, as long as it is kept for the actions that matter.

Identity is the agent's staff badge. An IETF draft called Web Bot Auth lets an agent sign its requests, so a website can tell who is calling. The draft is clear that a signature proves identity and says nothing about whether the agent is allowed to act. A badge also shows who you are and leaves open what you may sign for.

The named person who answers is the least settled part. In August 2026 a US appeals court ruled in Amazon's case against Perplexity over Comet shopping on Amazon. The court held that "it is the user who 'accesses' Amazon's computers" and that the agent "is a tool, not a person for statutory purposes." It also said there is "little to no existing caselaw" on how to assign responsibility for an AI agent. It left open whether Perplexity can avoid liability for what the agent does. The ruling covers an early stage of one case. For now, the question of who answers for an agent is open in law as well as in practice.

When the limits fail, insurance can cover part of the loss. A business can insure against an employee being tricked into sending money. That cover is often capped at $250,000 or less. Some policies require the employee to confirm new bank details by a separate call or email. Skipping that check can put the claim at risk. Insurers expect people to be fooled. They build that into the price.

For AI, insurers are still deciding. In January 2026 new standard wording let US insurers remove generative AI from the cover in business liability policies. By April, five large insurers, among them Chubb, Travelers and AIG, had filed to use it or their own version. An executive at the broker Aon described the fear: insurers can absorb a $400 million loss at one company, but not an agentic AI mishap that triggers 10,000 losses at once. Insurers also have little loss history for AI to price from.

Specialist cover has started to appear. In March 2026 HSB, part of Munich Re, introduced AI liability insurance for small businesses. It can pay for AI-related losses that some general liability policies exclude. I think insurers are treating agents like a new hire with no track record. As the record builds, the cover will follow.

### Most approvals are temporary

Many approvals exist because the agent lacks the context to make the call alone. I think that gap closes.

If I had a lot of money and no picture of what my family and I need now and in the future, I would buy anything I liked, however costly, as long as the money was there. With our plans and requirements in front of me, I would spend it the way they say. An agent is in that position too. Give it the full context behind a request, the plans and the requirements, and it can make the call I would have made.

If the agent is also built to act only in my interest and keeps the long-term plan in view, I think it can make a better call than I would. It never tires of checking each purchase against the plan. A con can still fool it, as it can fool any of us. I think the odds will be lower than for a person. Against a con, the limits described earlier do the work.

The approval screen is already a weak check. Anthropic reported in August 2026 that users approve 97% of Claude Code's permission prompts. It read that as a sign that many people click through "reflexively". The Uber employee shows the weakness in a person: asked often enough, a person approves just to make the asking stop.

In a controlled study Anthropic ran, people reviewing commands caught 13.6% of the dangerous ones. Anthropic's automated check, which reviews each action before it runs, caught 89%. Alongside those figures, Anthropic made the automated check the default in Claude Code on several of its plans. For those users, the check has already moved from the person to an automated reviewer.

The attacker brings AI too. At Arup a deepfake call beat a person judging alone. Against an attacker with AI, I think the automated reviewer is now the stronger check.

People earn their way out of approvals. A new employee is checked on everything. A trusted one gets a budget and is left to run it. The checks fade as the track record grows and the person learns the context. Agents will most likely follow that path. The second signature above a threshold stays. A trusted employee still needs one for a large payment. I think a signature requested only for large payments gets a real look.

### Where the comparison breaks down

Two differences look real, and a sceptic is right to raise them. The first is reach. A con artist has to reach each target. A hidden instruction on a popular page waits for every agent that reads it, and the attacker writes it once. Insurers fear the same thing: one mishap that triggers 10,000 losses at once.

I think that difference comes from the job we give the agent. A shopping agent is expected to read popular pages and act on what it finds. We don't expect a finance team to act on a public web page without proof. An agent sent to act on public pages needs the same rule: what it reads is information, and acting on it needs a check the page can't supply.

The second is what the agent can do. A browsing agent can leak what it sees, as Brave showed with Comet. An agent that runs commands, or writes and runs its own code, can change the systems it works on.

Both differences call for tighter limits on agents that read the open web or run code. These are the limits we already set for people, made tighter: a smaller budget, a narrower set of permitted actions, and a check before anything that can't be undone.

### What lasts

Some of today's defences depend on how current models behave. Injection filters, approval prompts on every action and the classifiers that replace them are built on what we understand about agents today. The automated reviewer is the stronger check for now. It may still date with the next model. I may have the pace wrong in either direction.

I think the agent's company card and staff badge will outlast those defences. Each copies a control we already use for people. We never needed to know how an employee thinks to cap their spending. The same cap works on an agent, whichever model runs it.

Those controls answer questions that hold however capable the model becomes. Who does the agent act for? Who pays when it spends? Who answers when it gets something wrong? We already answer those questions for every employee we hire.

Before your team adds another approval screen for every action, ask what you would give a new hire in the same seat: a budget, a second signature above a threshold, a record of what they did, and a person who answers for them. Give the agent the same, and give it the context to earn the rest.
