---
title: "The Agent Control Plane: Managing Thousands of AI Agents | Nishant Gupta at Agent Conf 2026"
source: "https://www.youtube.com/watch?v=6qchRcjga38"
author:
  - "[[Callstack]]"
published: 2026-09-22
created: 2026-11-27
description: "Operating one agent is a development task. Operating thousands demands lifecycle management, enforceable policies, permissions, evaluation, coordination, observability, and clear escalation paths.Ni"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=6qchRcjga38)

Operating one agent is a development task. Operating thousands demands lifecycle management, enforceable policies, permissions, evaluation, coordination, observability, and clear escalation paths.  
  
Nishant Gupta presents an agent control plane for governing large fleets of AI agents. He starts with production failure modes, maps seven control functions onto a reference architecture, and shows how established distributed-systems practices such as circuit breakers, canary releases, kill switches, and fleet-wide limits apply to agent infrastructure. The talk ends with a crawl, walk, run maturity model for rolling these systems out safely.  
  
In this talk:  
\- Why agent systems fail as they move beyond demos  
\- System design, inter-agent alignment, and verification failures  
\- Seven core functions of an agent control plane  
\- Runtime policies and least-privilege identities  
\- Offline and online evaluation pipelines  
\- Full-fidelity traces for model calls, tools, data, and permissions  
\- Canary releases, kill switches, fleet limits, and anomaly detection  
\- A staged maturity model for production adoption  
  
Chapters:  
00:00 Introduction  
00:52 Three acts of the talk  
01:39 Building agents versus operating them  
02:28 A taxonomy of agent failures  
04:52 Defining the agent control plane  
05:42 Lifecycle management  
07:02 Runtime policy enforcement  
08:18 Permissions and trust boundaries  
09:09 Evaluation pipelines  
10:03 Multi-agent coordination  
10:42 Reasoning and tool observability  
11:18 Human escalation  
12:34 Reference architecture  
13:32 Operating agent fleets at scale  
13:52 Canary and rainbow rollouts  
14:44 Scoped kill switches  
15:33 Fleet-wide cost and rate limits  
15:58 Anomaly detection  
16:28 Crawl, walk, run maturity model  
18:41 Key takeaways  
21:47 Closing  
  
Nishant Gupta is a Tech Lead in Software Engineering at Meta SuperIntelligence Lab.  
  
Agent Conf brought engineers and builders together in Warsaw, Poland, on September 17 and 18, 2026 to explore the agentic way of building software.  
  
See you at another Agent Conf 🎟️ https://clstk.com/4rrdiXJ  
Follow Agent Conf on X to stay up to date 🐦 https://x.com/AgentConf  
Check out Callstack content 📚 https://clstk.com/4hgag3F  
  
#AgentConf #AgenticDevelopment #AIAgents

## Transcript

### Introduction

**0:00** · \[music\] \[music\] Welcome everyone. Thank you for being here.

**0:25** · Uh my name is Nishant Gupta and I work at Meta on building their large-scale distributed training and inference infrastructure to advance their state-of-the-art LLM models and the products we are launching.

**0:38** · And today we are going to not talk about how to build agents, but rather how do you manage and safely operate tens of thousands, hundreds of thousands of AI agents without losing control.

### Three acts of the talk

**0:52** · So, to make it easily digestible, I have divided the talk in three acts.

**0:57** · In act one, we'll talk about why agents fail comes fail outside demos. Here I will introduce the failure taxonomy and some of the failure modes we have seen in production at scale.

**1:08** · Followed by act two, which is the core of this talk, where I will introduce the agentic control plane and its seven governing functions, each of which maps to a real-world capability we can all build or buy.

**1:21** · And lastly, in act three, we will zoom out and discuss about how do you actually enforce how do you actually scale these agentic systems and have the best roll out and safety patterns.

**1:34** · And we will leave with a maturity model we all can adopt.

### Building agents versus operating them

**1:39** · So, I want to start I want to reframe I want to plant a reframe early on before we move on.

**1:45** · Uh building a single agent at this point is largely a solved problem. I think all of us can build a simple agent even during my talk. But, the main and of course we can build one agent, we can build two, 500, 400, but as we start building these thousands of agents, one of the major operational problem that comes into picture is how do we answer the question on what data is being touched by which agent.

**2:11** · What kind of access each agent has? Who is responsible and accountable for what decision? Which agents have access to the personally identifiable information of your organization?

**2:21** · So to answer those questions, we have to look at the agenda control plane.

### A taxonomy of agent failures

**2:28** · So let's talk about briefly talk about the these three error categories we have observed. Uh this is easily digestible.

**2:34** · The first major category, this is these numbers are based on the research UC Berkeley did a couple of months back.

**2:40** · So the first major category of issues we see are in the system design.

**2:44** · This is not the model itself, this is the infrastructure. For example, an agent can disobey its task or rule specification or it can be stuck in a continuous loop and start using a lot of resources the organization has or it might not be aware of the terminating conditions because you have not defined one.

**3:02** · The second category of issues is when we have multiple agents communicating with communicating with each other, which is the inter-agent misalignment.

**3:10** · This is where agents are not aware of their responsibilities and they have conflicts in the shared state. For example, the if three agents are communicating with each other, they might not know which is authoritative agent making all the decisions which are then it's executing.

**3:27** · And we want to avoid these kind of issues.

**3:29** · And the last one is, okay, we have defined we have a state-of-the-art infrastructure, there's a we have each agent knows its responsibility, but there's no verification, right? We want to be confident that the decisions the agents are making, right? This is what our we intended to as a policy decision.

**3:46** · So this is where we talk about some of the hallucination issues, how we can solve it, and how I want to make sure that we have defined these terminating conditions.

**3:57** · So, when we talked about all these issues, I think one of the common themes that emerged is what we have solved in the last couple of years already is that we're easily able to solve for Okay, this thing works for a single instance, but how do you manage hundreds or 10,000 of such instances? For example, in compute a couple of years back, we were able we went from hypervisors to Kubernetes control plane to be able to manage the life cycle of our clusters.

**4:21** · Same for networking, we don't manually configure our routing tables. We have a software-defined networking control plane. Same for identity access management and data pipelines. And the common theme that's emerging even for the agents is that we want to go away from isolated demos, and we want to build this agentic control plane where we have the data plane with a task, compute, identities, and we have a control plane managing the life cycle, identity, observability.

**4:49** · Oh, wait.

**4:51** · So, the way I define the agentic control plane in simple language is it's kind of a governing layer which is separate from the agents themselves, and it's responsible for at least seven of these basic functions. Of course, you can define more. There's a list There are tens of more of these functions, but these are the bare minimum for us to be able to create a minimum viable product.

### Defining the agent control plane

**5:13** · And these are life cycle management, policy enforcement, permissions, evaluations, coordination, multi-agent coordination in our context, observability, and escalation which involves humans.

**5:28** · So, let's talk about each of these a little bit in detail so that we all have a shared mental model because I want to put each of these in a single reference architecture which we all can use as a reference point.

**5:40** · So, talking about the first function of the control plane is the life cycle management. It might sound very mundane, very simple, but this is really, really important if you have again tens of hundreds and thousands of agents.

### Lifecycle management

**5:54** · And we have to make sure we do create a fleet wide inventory which is unified, which is easily searchable, so that we can answer questions such as okay, which agents own what data? Which agent is responsible for a function X or function Y?

**6:10** · So, our leaders, our engineers, right?

**6:13** · We don't reinvent the wheel because a lot of times we have already solved the problem. It's just a discovery problem.

**6:18** · It's similar to the service discovery platforms like Zookeeper.

**6:23** · The second thing we have to make sure is that we have defined the life cycle of the agents. This is about similar to what we do for our orchestration. We have to make sure each agent has a separate life cycle of its provision, it's tested, it's evaluated, it's being rolled out, or it's duplicated because again it's not longer applicable and we have a new version.

**6:42** · This way we will have a clear ownership that can survive the team changes, that can survive a new frameworks coming in picture, and it won't matter whether, you know, someone else built a new agent or it's an already old agent. We have this unified inventory and this this really, really helps us move much, much faster.

### Runtime policy enforcement

**7:02** · Second is the runtime policy enforcement. Uh so, I think when we start building this agent, it's one of the common themes that emerges.

**7:11** · Every organization, they want to define policies regard which aligns with their business objectives. But defining policies is one thing.

**7:19** · Making sure it's is enforceable, is consistently enforceable, that's really, really critical. So, one of the major ways we For example, a policy might be that an agent A can only consume X tokens or this much budget of computer resources in a particular period of time. And in order to enforce it, it's very, very important, for example, we'd implement circuit breakers.

**7:39** · It's It's a pattern we've already implemented in our distributed systems already, but circuit breakers usually allow us to enforce this policy at very very easily, and we can define these costs and the rate ceilings, and uh the good thing about this policies they don't need to be part of the prompt itself. We can define it as a easily standardized configuration, and it's again policy as a code similar to what we have like infrastructure as a code.

**8:06** · And if the organization's objective changes, we can change the policy, and since we have a system which is enforcing this policy, we don't need to make changes in the agentic workflow itself.

### Permissions and trust boundaries

**8:18** · Moving on to the permissions and trust boundaries, this I think this is really simple. It's about we have to treat agent identity as a privileged account now. So, we don't need to treat as a bot. It's like any other human or any other identity.

**8:31** · And the basic principles of least privilege, scoped uh ephemeral identities, they all still apply here.

**8:38** · So, we have to make sure that our identity and access management, we have defined these permissions for each of the agents, agent A, agent B, agent C.

**8:46** · And uh a when agents are communicating even with each other, they have to make sure that they're able to perform this action I, action X on resource Y.

**8:56** · So, it's very very important that we treat these identities very critically because a lot of issues have happened in the past when agent has pseudo permissions, which it should not have, which causes issues.

### Evaluation pipelines

**9:09** · Function four, it's about agent evaluation pipelines. So, I think one of the common issues and all we have observed is that we generally do evaluations before launching something. But here, we have to make sure we are doing both the offline and the online evaluations. So, offline evaluations is, okay, we've defined our golden data set of evals, and uh we are making sure that, okay, whatever capability we are building, uh we have if If have 20 evaluations, again, those evaluations are passing.

**9:38** · But, in the online evaluations, we are still sampling the real world traffic because, again, real world traffic and the user queries gives us more value.

**9:47** · And we are again evaluating them either by human or I think preferred way is LMS as a judge. And we are making sure that our data set of evals, gold data set, it's being continuously updated with the new failure modes we are discovering.

### Multi-agent coordination

**10:03** · Function five, it's about the multi-agent patterns. So, I think the key takeaway here is mostly about that coordination needs to be explicit to have an explicit control. It needs to have a protocol defined. It can't be in a simple English language. For example, we have Google has A2A protocol, which is agnostic of the framework or the model or the tool you are using.

**10:25** · And this way, all the agents, they are basically speaking the same language, and they are able to make progress, and they are able to define the failure modes, they are able to make we are able to make decisions on what happens if this failure mode happens.

### Reasoning and tool observability

**10:42** · Function six, it's about observability for reasoning and tool execution. So, this is not a traditional observability in the sense that we store just the agent logs. This is about the full fidelity traces using OpenTelemetry, OTEL. And we are basically in the full

**10:59** · trace, we have spans for each model call, tool call, each data exchange, each permissions, so that these traces can be used if for fine-tuning a model or understanding where the failures are happening or for the operational engineer to understand exactly how to debug issues.

### Human escalation

**11:18** · And lastly, we have human in the loop escalation.

**11:20** · So, this is about So, when we talked about agentic automation, I think one of the key takeaways here is that automation cannot solve everything. It's not like we don't need humans, right?

**11:31** · Again, we can make sure automation is able to cover 95, 96, 98% of our workflows, our requests, but still there are some examples such as, for example, if you have a refund system for a ticket booking system, and if the agent is if he wants to issue a refund more than X dollars or euros, right? Let's say $5,000. So, this is where the human comes into picture to at least review what decisions and how the agent can came to that conclusion.

**11:59** · So, basically, for the resumable approval workflows, human in the loop escalation is really critical.

**12:05** · But, the key takeaway here is that these escalation triggers should be defined in advance, more or less, in the sense that when we're defining a policy, we're defining, okay, these are the cost ceilings, these are the token ceilings.

**12:16** · We have to also define the when is a human looped in and what point of time. For example, if a agent in workflow is stuck calling the same tool call 10 times, if the guardrails, the circuit breakers, the fallbacks, they're also not working, then of course, loop in the human.

### Reference architecture

**12:34** · Now, let's try to put everything we've talked about in one slide just so that it's easily understandable and digestible.

**12:41** · In the bottom, we have the data plane, and the data plane is again all the agents you build, the tools and MCV servers the agents have access to, the models, organizations data, and the systems, the traditional systems.

**12:56** · And above it, we have the agentic control plane, and these are the seven functions we talked about.

**13:02** · The agentic control plane here is responsible for enforcing all the constraints we just discussed, these constraints, and it's also responsible for instrumenting all getting all the traces, all the data, and feeding it up.

**13:15** · And at the top layer, we have the operators, site reliability engineers, compliance and product teams, which is able to go on and observe via these agentic control planes and make decisions and enforces decisions.

### Operating agent fleets at scale

**13:32** · Now, let's talk about let's go into act three and talk about how do you operate these agentic systems at scale.

**13:37** · Uh these some of these practices I think I think most of us would have already been following but in our traditional systems but I still want to spend some time here because I think even though they might seem simple they have worked they work wonders.

**13:51** · First is the canary and the or the rainbow rollouts. Basically here a key takeaway here is that whenever we have a new agent versions and we might have new agent versions we because again we have a new model version or new checkpoint after we have done the training or it's a new capability we're introducing or we are changing the policies. It could be any any change. Any change leads to a new agent version.

### Canary and rainbow rollouts

**14:15** · So, before it starts serving again the major 100% of the traffic it should start serving a small percentage of traffic for a small duration of time and then we should have a system which is able to compare and contrast what results the production agentic version versus a new agentic version have on the KPIs the key performance indicators which might be your cost, the latency between tokens, might be the throughput per GPU or could be any KPI you have defined.

### Scoped kill switches

**14:44** · The second is about the scoped kill switches. So, this is the capability we build in our workflows to disable one agent or disable one tool or one MPC server in like across all the tenants or a specific tenants in a couple of seconds rather than just taking you know all of our user traffic down.

**15:04** · So, this comes in handy because for various scenarios for example if you have you know tenant A and tenant B and tenant A might be a business customer tenant B might be a non-business customer and you want to provide a much higher SLA to business customer but you have you don't have sufficient resources and you cannot auto scale. So, in that case you can have kill switches to be able to, you know, kill the agentic capability for the non-business customer. Or there can be a number of scenarios such like that.

### Fleet-wide cost and rate limits

**15:33** · The third is the fleet level cost and the rate ceilings.

**15:36** · This is about I think what we discussed in the control plane as well, about making sure that we don't just have the agentic level cost and the rate ceilings on the tokens, on the computer resources. We have it across the entire fleet because ultimately there can be one runaway workflow which can slightly silently consume a lot of resources.

### Anomaly detection

**15:58** · And last, it's about the anomaly detection on the fleet itself and not just for the agents. So, this is where we have the systems which are able to understand, analyze, continuously analyze, and understand, and escalate on any anomalies on the sudden cost and sudden spikes in cost or sudden spikes in the latency or changes in for example when you're doing the online evaluations, changes in the evaluation accuracy.

### Crawl, walk, run maturity model

**16:28** · Now, let's talk about uh a specific road map. I I think I like the specific specific meta model because it's easily easy to digest and it it's it's applicable for any large scale system or kit product we are building.

**16:41** · Uh I think the way I've defined it is in three stages. Stage one is crawl, stage two is walk, and stage three is run.

**16:47** · And in stage one crawl, it's similar to what we call as proof of concept, let's say. We If you're building a multi-agentic system uh where we have, let's say, 10 agents interacting with each other.

**16:59** · We first start with only a single agent given one clear task. And for every consequential consequential action, we have a human approval because then we can understand whether the model and the infrastructure is working.

**17:13** · But we have the full tracing from day one because this tracing allows us to understand how the agent is thinking, right? End to end.

**17:21** · So, once you have the stage one of crawl for let's say a couple of days to weeks, depending upon your threshold for failures and uh the blast radius you can tolerate, we move on to stage two, which is walk.

**17:33** · This is where we start building two to five agents. We don't create again 20, 50, 70 agents. We still have manageable number of agents. It's still again explicit task boundaries that agent A is responsible for, let's say, collecting data or, you know, doing data analysis. Agent B is responsible for X function. And we give them what we discussed previously, scoped least privilege permissions.

**17:57** · And uh we start doing evals, automated evals, to understand you know, against the real user traffic, how are the agent existence behaving.

**18:07** · And af- after you have, you know, you staged your system is in stage two for again couple of days, you finally then you move on once you have enough confidence that you can sleep soundly at night without actually monitoring the system manually, you move on to the last stage, which is again policy as a code control plane across the whole fleet, where we define we do the canary rollouts, we have the scoped kill switches, we have the org-wide inventory of all the agents, observability and all the things we just discussed.

### Key takeaways

**18:41** · Now, lastly, I want to talk about some of the key takeaways of what we have talked about in the last 15-20 minutes.

**18:48** · The first takeaway here is that uh the architecture of the agent control plane which we are defining and creating, it it across if you see any major AI lab, it's already being converged to the what we already discussed, the data plane, control plane, and the seven governing governing functions. So, it's very important that at least we all try to build all of those seven important functions of identity, observability, because this allows us to scale it really really well.

**19:15** · Second key takeaway is the operational patterns for these large scale deployments, which is we have to make sure they are getting rolled out. We have to make sure they are offline evaluations and in my personal opinion offline evaluations are very very critical because this allows us to actually look into a system and understand what's happening.

**19:35** · We have of course the cost ceilings and the inventories, but I think uh one of the things which allows us to create establish this flywheel more or less, it's our ability to understand like observability what's happening the system. It's our ability to understand how the models are thinking.

**19:52** · And it's our ability to feed create a feedback loop and use those traces and improve the workflow itself either through supervised fine-tuning or through some other mechanisms.

**20:04** · Third takeaway is that uh thing what we discussed that we have to define these of server systems not just in a particular model like you know in a model what's happening, but we have to also discuss about the surfaces, right?

**20:17** · Uh and uh we didn't touch touch touch touch a lot about this per surface evaluation, but this is about we have to do evaluations on whether for example the prompt the prompt which is coming from the user or any other upstream agent whether it has gone through all the parsing, it has removed all the personally identifiable information, whether it's not storing any secure information.

**20:40** · So, we have to do these evaluations as well not just uh what's happening what's observable to the users, but what's observable between the agent boundaries itself.

**20:51** · The fourth takeaway is about these my again the multi-agent failure modes we discussed and we have to make sure that these we define for whatever application you're building you define your failure modes early on. You do do a pre-mortem or post-mortem. Post-mortem is when issues happen, but we do a pre-mortem. We understand what failure modes can actually happen for your system, and we start doing failure injection. We start understanding, okay, what happens, how the system behaves even after doing everything under these failure modes.

**21:22** · And we inject them, and we try to solve them, and we try to increase our golden set of evaluations. So that whenever a new agent version comes, it's able to pass all these evaluations.

**21:32** · And the last takeaway is these production-ready agent platforms, they are rarely built at once. They We should all build it in stages.

**21:41** · Again, the crawl, walk, and run stage.

**21:43** · And uh yeah.

### Closing

**21:47** · Thank you, everyone.

**21:49** · \[applause\]