---
title: "Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents"
source: "https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=225s"
author:
  - "[[AI Engineer]]"
published: 2026-11-10
created: 2026-11-25
description: "Skills and MCP gave agents a standard way to get context, but the agents themselves are still one-offs: every team builds its own, and none of them can be shared or combined. Justin Schroeder argues t"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=3Krz7Rdd4JI)

Skills and MCP gave agents a standard way to get context, but the agents themselves are still one-offs: every team builds its own, and none of them can be shared or combined. Justin Schroeder argues that agents won't reach their potential without portability and composition, and walks through a concrete agent runtime standard that lets anyone build an agent, distribute it, and compose it with others.  
  
Justin Schroeder, Standard Agents: https://x.com/jpschroeder | https://standardagents.ai

## Transcript

### The state of agent building

**0:00** · Hey, my name's Justin Schrader. I'm going to talk to you about standard agents and specifically standardizing agents. But before I do, I want to mention an interesting observation. Um, right now I'm noticing that everybody's building agents. Um, if you walk down your street today, you're probably going to run into people who are building agents to help power their business. And this is actually weird because it goes against the prevailing wisdom of the day.

**0:23** · Right now, most people who are deep in AI are going to tell you that the right way to put your business and and enable your business with AI is to build an MCP server that exposes the pieces and parts of your business and then write some markdown files, skill files or uh agents MD files, right? You You write some markdown files, basically documentation, and then you give it to a sufficiently smart uh model. So something like, you know, a Claude or a Grok bot agent, something like that. And then you call it a day. This is sufficient and this is going to do the job.

**0:55** · And what's interesting is people just aren't doing this. Well, I mean, people are building MCP, but they're still building agents. So we could view this potentially as they're just making a mistake. Maybe these people are just doing the wrong thing and we need to advise them better. And that might be true. But I actually think that there's some wisdom in what the market is showing us. There's something more there that I want to talk about.

**1:18** · And I think it comes down to three factors. I think there's three primary reasons why people are still building agents. I want to walk through them before we get into standard.

### Three factors for agents

**1:26** · First is integration.

**1:28** · Businesses need their processes that are deeply embedded inside of their business to be handled properly. These are not small factors for the business. For example, take something like an HVAC repair company. You have all kinds of business processes that make up that organization. Things like, you know, managing warranty claims. How do you know when a warranty claim comes in that it's within the appropriate period or that it's one of the things that was guaranteed? How about crew scheduling?

**1:53** · Crews are running all over a big city trying to perform various operations.

**1:56** · How do you know that the right people are going to the right places? This is critical their business to function well, and they already have lots of software to help handle this. How about pulling permits from the state? How about campaign management or account expansion or job materials? There are so many important processes that a given business needs for it to operate effectively.

**2:18** · And it's not just HVAC repair. HVAC repair has a bunch, but universities.

**2:21** · How about financial aid? How do we make sure that financial aid is properly given out or grant administration or housing assignments? How about something like a cloud provider? Making sure that um we aren't having abuse or billing disputes. There are all kinds of important processes that are currently being handled that if you want to integrate AI, need to be handled properly. And it's not just three, it's really any organization. There's all kinds of other higher order things like payroll or contract review. All of these are important processes.

**2:50** · It turns out that a business is really just its processes.

**2:57** · That is its foundation, its core. In fact, everything that makes a given business valuable is really the result of the processes that got there. So things like relationships and network effects and proprietary data, all of those come as a result of the process working really well, whatever that is and however many that is, right? So the idea that we're going to use something like Grokbot to start running all of those processes, honestly, it is it's just not palatable. People do not want this.

**3:29** · Even if it works well, which it probably will with some of these really big models, it's too risky. It's too risky to take their business critical process, the thing that makes them who they are as a business and hand that over.

**3:43** · So what businesses really want, and we've found this even in our own experience, is they really want control.

**3:49** · And then they need to trust the process.

**3:51** · They need to have reliable execution over time. And it needs to be repeatable. It needs to work the same way for the same claim, okay? And finally, it can't be generic. just can't use completely generic tools to perform this, right? There's a voice, there's a tone that a given business has that they want to preserve.

**4:10** · So that's integration.

**4:12** · The second part I think that businesses really need is they need to be able to trust what the agent does.

**4:19** · And what we like to say around here is that if an agent can do anything, it might do anything. And that is a liability. In fact, that's a really big liability and something that is untenable.

**4:31** · So you really need to restrict what Grokbot can do down to something really, really fine tuned, right? You know, I mean, here this I'm obviously in jest, but you know, hey, did you get the warranty claim? Yeah, couldn't sign into the warranty portal, so I made a new account, right? I mean, it is not out of the question that Grokbot would do something like that. Or I replied to some emails while I was at it. I read up on the election results, so on and so forth. And the reason of course is just because it has those tools. It has the ability to do that. Now usually these smart models don't make those result those errors those those kinds of mistakes, but it absolutely can happen, right?

**5:03** · So Grokbot has the ability to go check an X account while it's in the middle of performing some other operation.

**5:12** · And businesses don't want that. They don't want that.

**5:15** · Now instead what they want is a very clear workflow where some claim is, you know, warranty claim is triggering a given agent to pick up some work. And that agent has very specific tools like looking up equipment, attaching photos, submitting a claim. Now these are full agents. They have multi turns. They can perform real work. They can do evaluation. They have their own context, but they are limited in their scope to what they can actually perform.

**5:41** · We're not just trusting that a model's not going to go do that.

**5:45** · So trust, number two, absolutely critical.

### The case for specialized agents

**5:49** · Number three is efficacy.

**5:52** · Not efficiency, efficacy. This is the most important of the three perhaps. We need to make sure that the job is done and it's done well. You know, it's it's not enough to say like is my model smart enough, but can it do the task it's been given? Can it do it efficiently? And the in the totality, does it improve the performance of the business or of that process over what we were previously doing?

**6:15** · That is absolutely important. So think about, you know, our HVAC warranty claim. Our warranty claim itself, that's a small task for an agent, but what we're saying is that would actually make a great agent. That entire thing, just the warranty claim would be an agent.

**6:31** · It's not a workflow. It has multiple turns. It is a legitimate agent. And what's really cool about this is you can take all of your business processes and then you can eval them, right? When you try to eval a really large language model, it's being evaled on so many different things. And what you see is effectively a form of bench maxing over time where it tries to get really good at the things that are being observed.

**6:53** · That's not a bad thing. It's just bad if what you are wanting out of it is not one of those things. But with an agent that is fine tuned for a very specific task, that bench maxing is actually a positive. It's a good thing for an individual model with an individual prompt, with an with individual tools to have a very high efficacy rate and a very high eval pass rate if that's all that they're being asked to do.

**7:20** · So the current state of affairs is that we use super super smart models like, you know, Opus 55 which is a spectacular model. And And then we just give it more tools and more skills. And I don't want to say that this doesn't work because we have created an ecosystem where this works tremendously well. However, it can It is also very very large as opposed to creating something with, you know, DeepSeek V V 4.1 Flash that is only performing one operation, something something like the warranty claims agent.

**7:51** · So fundamentally, a Gmail agent beats a Gmail skill. It's not that both of them don't work. Of course, Claude can very easily use a skill to go check Gmail or probably do it without a skill.

**8:03** · But DeepSeek V 4.1 Flash can actually do a tremendous job of this.

**8:07** · So it's definitely going to be cheaper, obviously. Flash is incredibly cheap.

**8:11** · Um, but you can actually eval that tiny little agent. And if you guys remember the Jeppa paper from uh several months ago, it said that fine tuning an agent is actually more effective, fine tuning the prompt of an agent than fine tuning a model. And that is absolutely true. We can get DeepSeek V you know, 4.1 Flash to do a tremendous job, an incredible job of just being a Gmail agent. That's very simple. It only falls apart when you ask it to be way more than that.

**8:37** · And then finally, you can compose it into a larger system.

**8:40** · You could even expose the Gmail agent as an MCP server to Opus 55 or you could create an hierarchy of these smaller agents all working together under some larger agent that has a defined task as well.

**8:55** · So, if these smaller domain specific agents are so great, why aren't they everywhere?

### Why agent development is hard

**9:01** · Why isn't everybody using them everywhere? Well, they sort of are, right? Because everybody kind of is building agents right now. The problem is that they're just a mess. Everybody's writing them in all kinds of different languages, writing all kinds of different tools, all kinds of different uh agentic loops. It's it's a bit of a mess. And the truth is that agents are actually hard. The base is really simple, right? You just have a model, then you've got a system prompt of some kind, you put some tools in there, then you have a message histories. Uh but in reality, of course, it's actually very hard. There are so many things to worry about.

**9:32** · Um there's you know, the actual orchestration of the loops, how many steps it can take before there's a problem. You have parallel tool execution where you need some sort of async system to handle those. You need durability so we can pick up after errors. There is a lot that goes into building an agent. And really in order to build an agent, what you're really doing is you're building a harness.

**9:52** · And even if you did go down the MCP path and all you were doing was MCP, well often you're going to find and a lot of businesses that we talk to are finding that they also need inference. The tools themselves need inference to become more more valuable. But if you're going to start providing inference there, then pretty soon you need multiple steps of inference, and all of a sudden you've recreated another agent system just within MCP.

**10:18** · But even if you did build a custom harness, there are still important problems that have to be solved. For example, I can't build a custom harness and you build a custom harness and then we just easily share with each other. It might not run in my hosting environment.

**10:31** · There's all kinds of questions about how you would actually share that with someone else. Or how about composition?

**10:36** · How do you actually put two of these things together and have them work efficiently together? If I built mine in a different way than yours, then they're they're fundamentally incompatible.

**10:45** · And we're not building them at scale.

**10:47** · Like I don't want to build hundreds of these custom agents. That's insane. I don't want to do that and then ultimately just end up with Grokbot at the end of the day. There has to be something better than that.

**10:58** · And we see this because even skills aren't being written entirely by one person. There's an entire ecosystem of people's people writing skills. Again, these are just markdown files. So the idea that one person is or one business is going to create hundreds or thousands of their own agents that are interoperable is a little bit silly. We need an ecosystem of shareable agents instead.

**11:21** · So the solution is obviously standards, right? That's the whole point of my talk. We're talking about standard agents. And what's interesting is that we have standardized agents to a large degree. We've standardized the things around them, right? So for tools, we have MCP, a basically tool distribution standards.

### Introducing standard agents

**11:39** · Skills are basically a form of prompts that we have decided we can standardize.

**11:44** · We have Agents MD, another form of prompts. We have A2A for for inter communication. We have ACP and we've got, you know, X402 if you want to do payments. There's all kinds of standards that are starting to evolve around the agent ecosystem.

**11:57** · But as of today, there is nothing for the harness itself. There is no agent runtime.

**12:05** · And this is important because what a spec actually gets you is incredibly important. First of all, speed. You don't have to reinvent the world every time you create an agent, right? You can have the exact agentic loop specified.

**12:20** · We can know exactly how to write tools.

**12:22** · Our agents are not responsible for building that part of the ecosystem.

**12:26** · Consistency.

**12:28** · Every agent should be built exactly the same way. Now, that doesn't mean that every agent is just a markdown file. It needs to have deep, deep ability to customize, but those customizations should automatically work in any compatible runtime. There's also portability. I need to be able to write an agent, pack it up, and literally put it on a zip drive if I want to, or a USB stick, and give it to you.

**12:52** · And of course, composability. This is, you know, perhaps a little bit of a vague and overused term, but all it means is that you're assembling smaller parts into something larger than itself.

**13:02** · And composability is really a huge key to unlocking how domain-specific agents can be brought to the market. So we need this, but unfortunately, no such spec exists until today.

**13:19** · And I am really excited to tell you about the standard agent specification.

**13:25** · We are announcing it literally today as you are watching this. It is an open source spec. It's available today at standardagentspec.org, and I'd like to show it to you a little bit.

**13:36** · To start with, we make some claims.

### Core principles and architecture

**13:38** · First, this is our definition of agents. Agents are deterministic software that harness the non-deterministic results produced by models in pursuit of a desired objective. If that sounds a lot like a harness, it even has the word harness in it, it's intentional.

**13:53** · A good agent is a good harness. You could almost think of an agent like an instance of a harness.

**13:59** · And then there are five other core principles that the spec is built on.

**14:03** · First of all, agents need to be vendor agnostic.

**14:07** · Agents should be domain-specific.

**14:09** · Agents should be coupled to a given model.

**14:13** · Agents should be composable, and agents should be portable. I want to talk about two of these that seem like they're contradictions. The vendor agnostic thing and the coupled to a model. Vendor agnostic means I don't want my agent running exclusively on Anthropic's hardware or exclusively within the OpenAI ecosystem. I need to be able to host it wherever I want to host it and I need to be able to run whatever models I need to run.

**14:36** · That being said, an individual agent is almost always best when it's paired with a specific model. Now, this starts to be less true on the large model front, but even there it's true. Different harnesses do produce different results.

**14:53** · So let me give you a little bit of a tour here of the specification.

**14:57** · First, we have the runtime. An agent runs in a runtime very similar to how a language runs in a runtime. The language in this case is the definition of the agent and the runtime is what is so highly specified.

**15:10** · But if we take a look inside, we'll see that agents are really just packages with lots of pieces and parts which are painfully and excruciatingly detailed in the specification. So we're going to keep this little map here of model, system prompt, tools, sub agents, agent rules, hooks, effects, and then the thread. All of that map and we're going to walk through some of these piece by piece.

**15:31** · So first of all, everything in the specification is intended to be written as code. Now, this is important for two reasons. One, we need to be able to pack this up and distribute it. I need to be able to take an agent and everything that that means, every piece of information that has to do with that agent. And I need to be able to pack it up, literally put it on a USB stick and hand it to you or publish it to a package registry.

**15:58** · And the only way we're going to do that is if everything is code. So first, everything has to be code. Also, we want to be able to write agents with agents.

**16:06** · I don't want to sit down and hand write an agent. That's crazy. So of course, it needs to be code so it is an agent first ecosystem.

**16:15** · So let's take a look at how these are actually written. We made a really interesting decision early on. We decided that we needed to have all of the agents written according to the specification in the same language.

**16:27** · And we chose TypeScript.

**16:29** · Now, we didn't choose TypeScript because we're big TypeScript fans. It's fine.

**16:32** · Uh, we chose TypeScript because in today's era, languages really almost have no value. The only value a language has is the artifact that it produces at the end. What's unique about it? And in our opinion, there's really only two languages that matter. I know some of you are going to disagree with this. But the two languages are Rust or Rust-like systems that write extremely fast performing code and TypeScript. Now, why TypeScript?

**16:57** · TypeScript because it runs everywhere, absolutely everywhere. It runs on the edge, it runs on your computer, it runs on your mom's computer, it runs on your phone, it runs everywhere. And in this particular case, we want agents to run everywhere. But there is a second reason. TypeScript is an interpreted language. Well, technically JavaScript is. JavaScript is an interpreted language, and we want that because we want our agents to be able to write agents and execute them immediately without a build or a compilation step.

**17:26** · And the only way we're going to do that is by using an interpreted language. And as far as interpreted languages go, TypeScript is about as robust, fast, available, and portable as any of them out there.

**17:37** · We didn't want to do the MCP thing. That already exists. MCP requires you to have some sort of server in order to serve the tools. We don't want to do that. We want to be able to bundle it all together. So this is what it looks like.

**17:51** · If you want to define a model, you do that in TypeScript. All of this is very tightly typed.

**17:57** · If you want to define a prompt, you define the prompt using define prompt.

**18:00** · You want to define an agent, you do it with define agent.

**18:04** · Now, one really important fact is that models, uh, models that are defined in code define the exact model that they are running on. So my agent is going to run on a specific model of OpenAI. And And you can have fallback models. if my primary model fails, then we recommend you go up a level of intelligence and switch to another one. This gives us a tremendous advantage that we can use the jaggedness of an LLM.

### Specification deep dive

**18:30** · So a good example is you know, we have this fun project called Model Zen Garden and Model Zen Garden creates lots of different 3D Zen Gardens for people to walk through. And what we found is one model in particular, 10 cents Y three was spectacular at producing 3D gardens at a fraction of the cost of all the others.

**18:51** · It wasn't a very good model, but this is the jaggedness. It was good at that one characteristic in one trait. And for domain specific agents, that actually is a benefit, not a hindrance. So it's great to be able to use a smaller model for a small task that it's very very good at. And right now we've sort of all been trained that you write your agent and then you just swap out models willy nilly and you kind of hope for the best.

**19:15** · That goes against one of our fundamental principles, which is efficacy. We need high efficacy. And so it is almost always better to pin a very specific model running at a specific quant by a specific provider to your agent.

**19:30** · Next are prompts. Prompts are what they sound like. These are the system prompts, but interestingly, they own one side of the conversation. So conversations for agents are basically always two-sided. You have the assistant and you have the user. And in this case, the prompt is owning one side of that conversation.

**19:48** · And another interesting thing you can do is you can include prompts inside of other prompts. They are effectively rendered at runtime. So if you have environment variables that are public or things like that that you want to get written into the prompt at runtime, that is completely possible.

**20:05** · Or perhaps you have something like a tone prompt where you have got lots of different sub agents and all those sub agents need to speak to users in a particular way. That's not a problem.

**20:14** · You can just make that happen by including a singular prompt in all of them that says, hey, you're going to speak this way.

**20:22** · Now tools are basically one of three kinds. You either have a function where you actually run some code in TypeScript, or it's a prompt. So this is really useful when you need to perform a little bit of inference somewhere else. Like I need to just use Nano Banana to produce an image, but I don't need a full sub agent to do that. Um or this one model is actually better than my primary model at sounding like a human. So one of my tools is actually a prompt. It's just a sub prompt, not a sub agent.

**20:50** · And then the third type of tool is an entire agent, a whole sub agent. So I can call an agent as a tool and it will just work. This is all part of the specification.

**21:02** · Now remember I said that all conversations in AI have two sides, side A and side B. And there's a bunch of different ways according to the spec that you can mix and match these. The one where the most familiar with is a prompt speaking to a human. In other words, you have an AI talking to a human. This is like ChatGPT.

**21:17** · But you can also have two AIs speaking to each other where side A and side B are actually both AI.

**21:25** · And side A is you know writing thinking it's speaking to a human. And side B is writing thinking it's speaking to a human and they're both performing the operation together. Now this works wonderfully as built-in eval, built-in QA. I ask, you know, side A to to generate some kind of asset. It produces an image, let's say, and and there's a watermark on it. It thinks it looks great. So it passes it to side B. Side B looks at that and says, hey, there's a watermark on there.

**21:51** · What are you doing? Side A says, oh my goodness, I'm so sorry about that.

**21:53** · You're absolutely right. And then it regenerates it.

**21:57** · So those work really great for built-in uh eval and QA and reflection.

**22:01** · And then we have a handler. A handler is basically just code. So the simplest form you could imagine, a piece of code runs on one side that just says continue. And you type something to it and it says continue. You type something says continue. So in that case, you could actually create an agent with no AI involved at all where you have deterministic code speaking to a human.

**22:21** · That's fine within our spec.

**22:23** · And then uh ultimately you could have an a prompt and a human talking to each other where one of them is actually a sub-agent. This gets a little bit confusing, but rest assured, your coding agent will figure out when you need to use these.

**22:37** · So handlers, here's an example of a handler. In this particular case, the handler is speaking deterministically back to a human or even to an AI.

**22:46** · In this case, we have two agents speaking to each other. So you have a side A and a side B. And here you can see that we're defining which prompt each side has. So we have the asset worker and then the asset reviewer side of the conversation.

**23:01** · Now sub-agents, sub-agents are exactly what they sound like. They are entire agents with their own side A and side B.

**23:10** · And here you can see that we have the calendar agent. And in this case, we have two instances of the same agent. A one is a work calendar and one is personal calendar, but ultimately they have the same agent backing both of them, the same prompt, the calendar agent.

**23:26** · Now parent hooks are a fascinating concept in the specification. They allow a child sub-agent to get installed under a parent. And when they get installed, they automatically expose and modify the hooks of the parent. This allows a composition without having to do any additional configuration or telling the parent prompt, hey, by the way, you have this sub-prompt that does something. No, not necessary. Just installing the Gmail agent, for example, automatically can let the parent know how to use it.

**23:59** · Now hooks are what they sound like. They are deterministic events, stuff like filter messages before tool call, after update message that run at very specific moments in time throughout the lifecycle of the agent running. And these are all defined in the specification. Effects are basically scheduled code. You write a chunk of code that needs to occur at some other point. This could be something simple like an alarm clock.

**24:24** · You could have a define effect for an alarm clock or you could define an effect to uh send an email. And when you define this effect, you can then schedule it to occur at some other time.

**24:34** · Obviously, you are often going to schedule the effect inside of a tool call. So you could have a tool call that schedules an effect to happen at some point in the future. This is effectively like if I'm talking to Grokbot and I say, hey, please, you know, don't don't let me forget my my kid's piano recital tomorrow. Okay, great. No problem. It's going to then set some sort of a reminder to to trigger. This is how a a tool would be able to do something like that within the specification.

**24:59** · You have an effect that you define and then later you schedule it to occur at some point in the future.

**25:05** · Now, every thread according to the specification is a full little environment. You can think about each one like a little sandbox. It has its own messages and and everything to do with its messages stored there. All of its own tools are stored there. Its sub agents are stored there. It has its own KV store. It has its own file system. It even has an ability to write its own code and then run that code if you choose to give it the ability to do that, of course. So let's take a little bit of a look at threads. First, there's code execution.

**25:36** · Here you can see I can write some code. It can be just a text code. My agent can write some code, store it to the file system that I just told you exists, and then it could read that code and run it. And then you specify exactly what it has access to.

**25:50** · You can even say you don't have access to the internet when you run it. That is all part of the specification. Instead, you say these are the things that you can import. These are the things that are allowed. And by doing this, you can allow agents to have tremendous latitude to operate within their own ecosystem.

**26:09** · You could also write uh an agent to use code mode.

**26:13** · The spec is very unopinionated about things like that, but personally, I use code mode all the time with the standard agent specification by doing this.

**26:22** · Threads can also use decision models. In this case, we're using Type Safe AI's Jev to determine if the customer is being, you know, is happy or is upset.

**26:29** · What's their sentiment right now? Do we need to escalate this to a human? That is part of the runtime in the thread execution.

**26:37** · Threads can also expose endpoints. This is part of the specification. It doesn't have to, but a given agent should have the ability to expose its own endpoints.

**26:48** · This would allow you to create something like Grok bot that's completely open source where you can host it on your own service and it would expose its own OAuth endpoints, for example, or host its own API so you could create something uh like Claude artifacts.

**27:07** · And then agents must be able to be packed. The idea is you can pack these down into something like an NPM package or literally an NPM package, publish it, and anyone can install it, anyone can load it, and it just works.

**27:24** · The runtime is the magic behind it just working, of course. Once you have an agent in a runtime, there are explicit rules in the specification for how it needs to run. Now, everything is really unopinionated and it never says what kinds of implementations you need to have. What it says is how you handle the different runtime states. Like, how do you handle a step of the agent, right?

**27:49** · How do you enforce safety across uh your run code? How do you how do you store files? So, for example, there is a a basically a threadstate.read file. Well, it doesn't say how the file should be read. In our case, we actually host this on Cloudflare in durable objects and we implement read file as reading to a database. There actually is no file system, but the thread sees there being a file system there. That is all part of the runtime contract that is really, really critical.

**28:19** · So, in the end, you can build almost any agent system you can think of. You could build really small ones or you could build entire coding agents. So, we actually did this a while ago. We built a full coding agent made up of lots of individual tiny little sub agents that were all working together. And it worked great. And what was awesome about it is because they were all standard agents, we could go and install another standard agent that was out in the ecosystem and just add them to our coding agent like you would add skills, except these are full agents with their own ability to perform execution.

**28:51** · But there's one more thing I want to talk about. We're also releasing standard agent builder. This is the first public runtime for the standard agent specification. We have already been using this in production for some time, and it's working great.

### Standard agent builder demo

**29:08** · You can clone this literally today onto your machines and start using it.

**29:13** · Then you just ask your coding agent to create some new agent for you, and it will know exactly how to do that. It knows it does not need to reinvent every part of the harness, but it knows exactly how to define deterministically the pieces and parts that need to be there. And then you can run it anywhere.

**29:31** · You can run it for free locally, and if you push it, we have a cloud you can push it to if you want to put it in production. But again, it's an open specification. You can just point your coding agent at the spec and say, build me a runtime for this specification. We will even host and put links on the spec site to your runtime because we really do want this to be an open ecosystem.

**29:50** · Okay, with all that, I want to do a little bit of demo time.

**29:54** · So earlier today, I had Claude code create a battery warranty claim. So this is very similar to the HVAC example that we were doing. I gave it a full PDF of the process that it needed to go through. Now I'm fast-forwarding this so that way you guys don't have to sit here and watch while Opus does its work. But right now, it is reading um everything that that PDF defines as part of its process. Then it's going to write specific tools and define specific models in order to fulfill that specific task. And then it's going to write those in code.

**30:26** · And while it's doing this, it knows that it the architecture is already solved for it, so it can do this way, way, way faster than you're traditionally used to. Um so you can see here this is in real time now.

**30:40** · So we fast forwarded. It's now telling me it's done. Okay, so in real time it took 5 minutes and 21 seconds in order to produce this agent. And I want to show you what it actually made in 5 minutes and 21 seconds.

**30:51** · So this is the file system. Here you can see it created these files. So battery warranty agent with prompts and then specific tools, check battery, escalate to lead. And here you can see what the agent itself looks like. Now this is a side A is a prompt and side B is a human.

**31:06** · Here's the actual prompt that it wrote.

**31:12** · Here is the model. So it created a model called warranty, which is DeepSeek V 4.1 Flash.

**31:18** · And in this case it's also showing the here we're looking at the tools that it created in order to do its job. Stuff like offer trade in, check battery, report safety issue. All of those tools are explicit tools just for that process. They are not tools that were created in any which way to go check on the latest, you know, politics or anything like that. These can only do the work that they've been assigned.

**31:41** · Now here it is inside of agent builder.

**31:43** · We have our actual battery warranty and then we can see all of the threads. And this is like the admin view into your agent.

**31:50** · Now you can actually interact with it directly here, although most of your users are not going to be using the agent here. You get incredible detail on everything that happened. So we can see all of the tools that were called. We can see exactly the models, exactly the cost, how many tokens were sent, what our cash rate hit was, 94% in this case.

**32:08** · We can see the tools that we sent. So in this case we sent these six tools for it to choose from. And you know, in in our particular case it chose one of those tools to call.

**32:18** · You can also see the full request body, every little detail about what was actually sent to the LLM. This is super valuable for when you're building out your tool. And then ultimately we can see that it called the ship replacement tool.

**32:32** · And then finally the way your users are actually going to interact with this is manifold. In this case we put a little chatbot on a website. Now, this is the actual agent behind the scenes because an HTTP API and a WebSocket API are both part of the specification. They both need to be exposed. So here we can see that we could very easily build an online support bot that is able to do this. But again, we could expose the same agent because it's a standard as an MCP server.

**32:58** · So if somebody is using our website with ChatGPT or something like that, they could automatically have their agent talk to our agent.

**33:08** · So that is a little brief preview of how the standard agent builder works that's out and available right now.

**33:15** · So I know that was a lot. It was a lot of information, but I hope you were able to get something from that. We are really excited to see people start building runtimes. If you would like to build a runtime, build it in whatever language you want as long as it can execute the TypeScript that's in the spec. You could build the runtime in Rust, you could build it in Go, you could build in whatever language you want. The runtime is totally up for grabs as long as it complies with the spec.

### Call to action and conclusion

**33:39** · Then start building some agents. I'm super excited to see an ecosystem of domain-specific agents emerge.

**33:45** · Whatever you want to build, we would love to see it.

**33:49** · And then try breaking the spec a little bit. We are by no means coming with a finished solution. We're looking for people to help push the spec forward.

**33:57** · This very much reminds me of the early days of the web, right? When each browser was trying to push its own features. Hey, you should use Mozilla because we have this crazy new thing called JavaScript or something like that that nobody else has. That's a little bit like the world we're in right now.

**34:13** · And it took a ragtag group of spec enthusiasts \[clears throat\] to get a spec that was owned by the entire world, by the entire ecosystem, and really push the web forward. We want the same thing to happen right now with agents. So I hope that some people out there would be excited to help us on that journey. And then start your coding agent.

**34:32** · Boot it up, add a skill to it, and start writing new stuff today.

**34:38** · Okay, thank you very much. You can follow me on X. You can go to standard-agentspec.org to hear more. All of this is available to you and I cannot wait to see what you all build.