---
layout: post
title: "Software Built to Save People Effort Is on Its Way Out"
subtitle: "Web applications were built so people could reach backend services. AI agents now do that work, and they build a screen when a person needs one."
description: "Dashboards, marketplaces and even programming languages exist to save people effort. AI agents now do that work. Which of your software is on its way out?"
share-description: "Dashboards, marketplaces and even programming languages exist to save people effort. AI agents now do that work. Which of your software is on its way out?"
date: 2026-12-14
permalink: /software-built-to-save-effort/
share-img: "/assets/images/og-software-built-to-save-effort.png"
tags: [ai, ai-agents, software-architecture, software-engineering, futureofwork, mcp]
discuss:
  linkedin: "https://www.linkedin.com/posts/vikrantj_aiagents-artificialintelligence-softwarearchitecture-share-7538289794070528000-De20"
---


Somewhere in your organisation there is a page that someone keeps rebuilding. It pulls data from several systems onto one screen, so nobody has to open each system separately. Every time one of those systems changes, a ticket appears. The page is never finished.

That page exists because collecting the data by hand was slow and boring for a person.

**An AI agent now does that collecting whenever someone asks. Software built only to save people that kind of effort is on its way out.**

The dashboard is only the easiest example. Marketplaces like Amazon, personalisation products and even the programming languages we write in were built for the same reason.

---

### Every interface was built around one actor

Walk through the history of web applications and one assumption holds at every step.

Server-side multi-page applications rendered a full page for every click. The server decided what the user saw, and the user waited for it. Client-side applications moved that work into the browser. Single-page applications went further, with one page that redraws itself as the user works and never reloads. Then came richer interaction: drag and drop, inline editing, live updates.

Each step answered the same question better. How does a person get what they need with less effort? The architecture changed at every step, and the actor stayed the same. Every usability test and every component library assumed a human on the other side of the glass.

Much of that software existed for one reason: the work was hard, slow or boring for a person. The page from the opening is the clearest case.

### The aggregation page was a static guess

The peak of user-centred design was the aggregation page: the dashboard, the portal, the 360-degree customer view. Its job was to collect information from many sources so the user didn't have to.

It was also a guess. A team decided in advance what a user would want to see together, in what layout, and fixed that decision in code. When the guess was wrong for one group of users, the answer was customisation: another filter, another role-based view, another configurable widget. When a data source changed, the page changed with it. The design was never stable, because the sources were never stable.

An AI agent does the same job without the guess. It goes to whichever sources the question needs, at the moment it is asked, and shapes the answer for the person asking. As I see it, that leaves no layout to maintain and no per-user customisation to build. The aggregation happens fresh for every request.

Personalisation goes the same way. It used to be a discipline of its own, with dedicated teams and whole products written to do it. With an agent it stops being a separate product, because every answer is already shaped for the one person who asked.

### Marketplaces were aggregation pages too

People used to go from shop to shop. Malls put the shops in one place. Online shops removed the trip. Then marketplaces like Amazon put many vendors behind one search box, so nobody had to switch between tabs. Each step saved a person the work of searching, comparing prices and choosing.

An agent can do that work across any vendor, anywhere, without tiring of tabs. I think a site like Amazon.com, in its current form, will become obsolete. What remains is a set of services that agents call: the catalogue, the payment, the delivery and the returns.

Satya Nadella described the same shift for business software. On the BG2 podcast in December 2024 he called business applications "essentially CRUD databases with a bunch of business logic", and said that logic would move to agents. Jakob Nielsen had already described the new way of working: the user states the outcome they want, and the system works out the steps.

### The agent adds a layer of indirection

In the old model, the user talked to the application. In the new one, the user talks to an agent, and the agent talks to the applications. The two models, one above the other, show where the page went.

```mermaid
flowchart TB
  subgraph Before
    direction LR
    U1[User] --> P[Aggregation page]
    P --> S1[CRM]
    P --> S2[Billing]
    P --> S3[Support]
  end
  subgraph Now
    direction LR
    U2[User] -->|states intent| A[AI agent]
    A --> T1[CRM]
    A --> T2[Billing]
    A --> T3[Support]
    A -->|returns the answer| U2
  end
  Before ~~~ Now
```

**Before**, the page sits between the user and the sources, and a team decided in advance what it shows. **Now**, the agent sits there, and it decides at the moment of the question. In that panel, the two arrows that touch the user are where the human interface survives. I'll come back to them.

The previous era made this indirection possible. Single-page applications and mobile apps pushed most backends to expose their data through an API, because the browser and the phone both needed one. Those APIs also made most software readable by a machine. When agents arrived, the doors were already there.

Agents also lower the bar for what counts as a usable door. An API so complex or confusing that nobody would touch it without an SDK used to be a real cost for anyone integrating with it. So did a task buried several UI pages deep. If an agent can reach it and walk through it, the agent pays that cost instead of a person. On OSWorld-Verified, a benchmark of everyday computer tasks, the best reported score in July 2026 was 90.2%. People score 72.4%.

That leaves the question of how the data reaches the agent. MCP, the Model Context Protocol, is an open standard for how an agent calls a tool or reads a data source. It is one route among several. Coding agents already reach many systems through the command-line tools developers use every day. Agents can also write code while they work, for example to pull what they need out of a PDF, a log file or a messy web page.

More and more, the agent reads the page, and the person reads whatever the agent says about it.

### Indirection moves power

Indirection has a cost for whoever built the application. You no longer own the screen.

OpenAI launched apps inside ChatGPT in October 2025. In January 2026, MCP gained its first official extension, MCP Apps. It lets a tool return a small interactive interface, such as a form or a chart, for the agent to show inside the conversation. The host runs that interface in a sandbox. The host decides when it appears. The host can also require the user's approval before your interface triggers an action.

So the vendor now ships two things: a set of tools for the agent, and a small piece of interface for the moments a person needs to see something. Everything around them belongs to ChatGPT, Claude, Gemini or whichever host the user picked. Power has moved from the application to the host.

I think that is a phase. I expect models capable enough to act as agents to run on the user's own device. An agent like that works for the user alone. It talks to outside services, and to other companies' agents, to get what it needs. A2A, an open protocol for agents to talk to each other, reached version 1.0 in March 2026. By April 2026 more than 150 organisations supported it. The picture I see is communities of agents, much like communities of people, with no single host in the middle.

### What the early failures show

Two products look, at first, like evidence against all this.

OpenAI launched its Atlas browser in October 2025. In July 2026 it announced that Atlas was being wound down. OpenAI also launched Instant Checkout in ChatGPT in September 2025, starting with Etsy, so people could buy without leaving the chat. In March 2026 it said it would let merchants use their own checkout and would focus on product discovery. Forrester said US consumer adoption of Instant Checkout stayed low and stagnant from launch to discontinuation.

Look at what each one was. Atlas was a browser: an interface built for a person to look at web pages, with AI working behind it. That is the old model with an assistant attached. OpenAI kept the agent and dropped the standalone browser. Browsing moved into the ChatGPT desktop app, a cloud browser and a Chrome extension. The AI came out from behind the scenes and became the thing the user talks to.

Checkout is the harder case. Walmart said its in-chat conversion was about three times lower than when it sent shoppers to its own site. People were happy to let the agent find the product. They weren't ready to let it pay. That is a trust gap.

There is evidence that people are learning to work with agents. Adobe measures shoppers whom an AI tool sends to a retail site, where they pay on the retailer's own page. In August 2025 they converted 9% worse than other visitors. By September 2026 they converted 90% better. The agent has become good at finding the product and sending a ready buyer. Paying is the step people still keep for themselves. The failures so far are the early failures that any new idea goes through.

### What is left of the user interface

Web applications were built so a person could talk to backend services. An agent now does that talking. I think agents are becoming the new web application. The backend stays and becomes the agent's tools.

Repetitive tasks and bulk operations once justified hand-built screens. An agent does that work without tiring. When a person needs to see or shape something, the vendor's tool can return a small screen through MCP Apps. The agent can also build the screen for that moment, and even sketch a design to explain its view.

Google Research described an early example in November 2025: Gemini building a custom interactive page for each request. Human raters ranked those pages close to sites made by expert designers. Today, generating one can sometimes take a minute or more.

The user is still in the picture, in a different role. The user used to operate the software. Now the user gives the agent its orders and answers for the result.

That role still needs an interface. It is smaller than before, and today it has three jobs. The first and the last follow the two arrows that touch the user in the earlier diagram.

**Stating intent.** The agent needs to know what you want, within what limits, and how far it may go on its own. I wrote earlier that [an AI agent will carry out a weak plan very well](/collaborate-with-your-ai-agent/). The interface for stating intent is where a weak plan gets caught, or doesn't.

**Approving actions.** OpenAI says its agent asks the user's permission before actions with real-world consequences, such as making a purchase.

**Checking results.** The agent builds its answer from sources the user never saw. The interface has to show where each part came from and let the user check it.

### Our own tools are next

The tools we build with were made to save people effort too. High-level languages and frameworks were shaped around how people think and design, so a developer could learn them quickly and get results fast. When an agent writes the code, that reason fades. I think the language will then follow the real requirement. Where a system needs speed and a small memory footprint, that can mean a low-level language that is cheaper to run.

Teams already work to win that speed back. Some write a system in Java, then compile it to a native application so it starts faster and uses less memory. Even then, it may fall short of a program written natively. The team chose Java for the people writing it. An agent writing the code could go native from the start.

Agents already shape which languages people pick. GitHub reported that in August 2025 TypeScript overtook Python and JavaScript as the most used language on its platform. It linked the rise to "typed languages that make agent-assisted coding more reliable in production." TypeScript is still a high-level language. It suits an agent today, while the agent works alongside people who read and review the code. Once agents control the whole process, I expect them to choose how to talk to the hardware. That choice may not be a high-level language at all. A tool that helps a person start fast but costs an agent more to work with is on the extinction list too.

### The actor has changed

Every era of interface design asked how a person gets what they need with less effort. The answers kept improving, and they all assumed the person was the one doing the work. That assumption has expired. The person still decides what they want and still answers for the result. The agent does the rest.

I think we are heading toward a user experience where AI is in front, talking to the user directly. The software we used to design screens for becomes the thing the agent talks to.

The test for any piece of software is now simple. **Does it exist only to save a person work that an agent can do?**

So before your team rebuilds that dashboard one more time, ask who it is for. If the answer is still "the user", check whether the user will ever open it again.
