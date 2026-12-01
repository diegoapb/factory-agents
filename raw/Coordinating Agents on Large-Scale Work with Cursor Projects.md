---
title: "Coordinating Agents on Large-Scale Work with Cursor Projects"
source: "https://www.youtube.com/watch?v=m1TbcQjPhNw"
author:
  - "[[Cursor]]"
published: 2026-11-17
created: 2026-11-26
description: "In this workshop, Aryaman Khandelwal, Product Manager, and Jon Grigull, Special Projects, at SpaceXSI, show how Cursor Projects lets one coordinator direct a fleet of agents on large-scale work, and h"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=m1TbcQjPhNw)

In this workshop, Aryaman Khandelwal, Product Manager, and Jon Grigull, Special Projects, at SpaceXSI, show how Cursor Projects lets one coordinator direct a fleet of agents on large-scale work, and how multiplayer Projects lets a whole team share that work, with a live look inside a real Project.  
  
Key topics covered:  
• From parallel agents to orchestration: Aryaman traces how AI coding moved from autocomplete and short back-and-forth turns, to running three to five agents in parallel, to Projects, where one coordinator plans the work and delegates it to workers that write the code.  
• Multiplayer Projects and shared context: See how teammates each get their own coordinator in one Project, share a task board and a library of docs and artifacts, and let their coordinators message each other to sort out overlapping work before it turns into a merge conflict.  
• A live look inside a Project: Watch Aryaman walk through the Agents pill, the task board, the shared library, and the PR panel, then start a new Project and connect the docs, task tracker, messaging app, and data sources it needs.  
• Verification loops and environments: Aryaman explains how his team sets up environments, review rules, and how-we-work preferences so agents can test their own changes and open PRs that are ready for a person to review, and he shares his top advice for a first Project, which is to give it enough scope.  
  
Timestamps:  
• 0:00 Welcome and introductions  
• 2:17 How AI coding evolved, from autocomplete to parallel agents  
• 8:44 How Projects work: one coordinator and many workers  
• 10:19 Multiplayer Projects and shared context  
• 12:13 Audience questions on splitting work and managing workers  
• 19:35 Live demo: inside a Project  
• 26:30 Starting a Project: context, connections, and verification loops  
• 35:09 Environments and testing changes  
• 38:07 Creating a new Project  
• 39:24 Rapid-fire questions and how-we-work preferences  
• 46:27 How Projects change team workflows  
• 55:07 Reviewing PRs at scale and advice for your first Project  
  
Helpful resources:  
• Projects docs: https://cursor.com/docs/agent/projects  
• Introducing Projects: https://cursor.com/blog/projects  
• Cursor Projects is now multiplayer: https://cursor.com/blog/projects-multiplayer  
  
For more events like this, check out upcoming workshops at https://cursor.com/workshops

## Transcript

### Welcome and introductions

**0:03** · All right, cool. Should we get started, John?

**0:06** · Yeah, I think we're ready to go. Um, yeah, just for reference everybody, Ari introduced himself already, but Ari go into his role more, but I am John on the Special Projects team at Cursor Space X SI and uh going to be moderating the chat. So as you guys have questions and things that you want to know about, feel free to put them in the chat and I will uh or in the question and answer section and I'll get to them as they come up or bring them up to Ari and then he can go from there. But Ari, if you want to introduce himself. Yeah, use the Q and A module.

**0:35** · Uh hey folks, my name is Ari. I'm product manager at Space X SI. I joined uh when we were still Cursor about 6-7 months ago uh and have now gone through our our acquisition to to be part of SpaceX. Um, I work on a bunch of different things across our product suite, primarily Grokbot and Cursor.

**0:55** · Uh if you've used Projects or Teambots or you know, cloud agents in general, so like that you've you've used something that we have built on our team.

**1:03** · Uh and yeah, I'm excited. Today we're going to talk about what I personally believe is like the biggest thing we have shipped this year with maybe the exception of Grokbot uh and we call that Projects. Um and the goal of today's session is really to talk about how you can use Projects and you know, how you can use the Cursor suite of products to really start coordinating swarms of agents and basically take on much much larger scope.

**1:28** · Um as John mentioned, we are going to like periodically and kind of throughout this presentation start taking questions. So please use the Q and A module uh in uh the bottom of your screen on Zoom to submit questions. John will be reading them as they come up and we you know, we'll pick some of the interesting ones to talk through. There will be some designated time at the end for questions. So uh don't feel the need to like jump in uh immediately, but if you have things, please put them in there and we'll address them as they come up.

**1:55** · Just some housekeeping that I'm going to do before we get started. Um so SpaceX is a public company. Uh, please do not view anything that's presented in this uh in this presentation as as financial advice. Um, things that we talk about here are still very much actively in development and they are liable to change. Uh, so please take a second, read through this, and we will get started.

### How AI coding evolved, from autocomplete to parallel agents

**2:18** · Cool. Uh, so I I want to take a second and actually talk about, you know, we were talking earlier about when's the first time you used Cursor and it's crazy to think that really AI coding has only really been a thing for three to four years, very generously four years if you really look back to 20 you know, 2022.

**2:34** · And there have been a few waves and like step function changes in how people actually build software using AI. And the first kind of first thing people are trying with AI, uh if you ever used Cursor in its original days, some of you folks who were using it in 2023 and 2024 um you know, we call this just like the purely AI-assisted coding workflow. So this is probably you're using Cursor in the IDE, you were probably just using the tab model, um you know, maybe you were using the side chat to ask questions about things that you were working on.

**3:04** · Um, but the idea here was that, you know, humans are still writing 95% of code. You're using AI as like a slightly better autocorrect and like, you know, for general question and answer purposes, you know, maybe it's not even really writing full lines of code or, you know, multiple lines of code. It's really just autocompleting the current line you're on and they are really as a Q&amp;A tool. This was like the very very early, you know, first version of coding with AI, probably using, you know, ChatGPT uh or Cursor tab uh cuz those were really the only two products that existed that like did this work back in the day.

**3:33** · Um and a few months after that, we moved this idea of synchronous agents. So this is you using an agent, either, you know, in the right sidebar using what's that we now call our agents window or even using Cursor via CLI. And the idea here is that you're still, you know, humans are still writing a lot of the code.

**3:51** · There are short synchronous turns that you're taking with an AI agent that is eventually writing to your file system. So, you know, you send a small message, uh you know, the CLI agent or the agent in the sidebar goes and changes a few lines of code. You go and look at the the diff for the like lines of code that is changed.

**4:08** · You know, then you approve it and then you move on to to the next kind of turn.

**4:12** · These turns are usually short, right?

**4:14** · These are like 30 second, 1 minute, maybe 5 minute max turns. And the idea was that the human is in the loop at every single step of the process, right?

**4:20** · So every small set of changes it makes, the human is reviewing those small set of changes and only really then kind of moving on to the next step.

**4:27** · The biggest kind of limitation of this workflow is that it's single threaded, right? So if you're involved in every single turn and the turns are short, you don't really have enough time to parallelize, right? You're spending all of your time talking to one chat, you know, and having that agent do the work that you expected to do.

**4:43** · Over the last kind of year to 6 months, we have seen this like second wave of of coding with AI. And this is what I like to call the parallelism age.

**4:51** · And it was really the idea that, okay, you're going to give larger chunks of work to your agents. Uh you're probably only going to review the final output, right? You're going to like look at the PRs that it's putting up. And the turns are getting longer, right? So, you know, maybe you're going to send off a message and like, you know, be willing to wait 25 to 30 minutes while it goes and does all the work. You might still start with synchronous planning turns, right? As like the agent tries to figure out what are the requirements of the thing that you're shipping, but the actual coding work is getting done in longer turns and, you know, the user is much more comfortable just reviewing the end output.

**5:22** · Uh and the key here is that when there are turns that are, you know, 25 30 minutes, maybe an hour long, you now have the ability to parallelize, right?

**5:28** · You can kick off an agent, then go on to the next agent that takes on the next chunk of your work, then maybe, you know, manage three to five agents at once. Um typically the way people were doing this are are either by using cloud agents, right? Cloud agents are naturally parallelized. They have their own VM, they have their own file system. There's no possibility of conflicts until you're actually merging PRs.

**5:47** · Or maybe you're doing it locally, you know, using something like git work trees or, you know, if you're really really bold, you know, having synchronous agents work on the same file system without a work tree. Um but you're still kind of limited by how many turns and how many agents you can kind of keep the context for in your head at any given point in time.

**6:04** · Uh and usually this was around three to five agents. You know, people who are working with cloud agents or even with Git work trees are typically working with a maximum of five concurrent agents. Uh and you know, more likely that it's something like two or three uh that actually allow you to get your work done.

**6:18** · Um but once you start using cloud agents, you can start using, you know, smaller agent-assisted workflows at different steps of the process. You can use something like Bugbot or automations of the Cursor mobile app, all of which can control cloud agents and all of which can allow you to do, you know, different parts of the software development life cycle uh using AI.

**6:36** · I now think that in the last two to three months, we've entered what I like to call the orchestration era. Uh and I'll talk about this in a little bit more depth, but the core idea of the orchestration era is like how do we scale the human's context window to go from managing three to five agents to managing 10 agents, to managing 20 agents, to maybe even managing 50 agents.

**6:55** · And so the way we code today is typically, you know, multiple people, you know, an engineer, a designer, and a PM, all have their sets of agents that they work with that all have independent contacts uh and all kind of work separately from one another. So, you know, your agents might kick off other agents, right? You might have this, you know, kind of sub-agent chained workflow or you know, your agents actually hanging off full new agents themselves.

**7:17** · But these agents don't really communicate with each other. They have their own contacts and they work independently. So, there's two levels of kind of separation here. The first is agents don't communicate with each other, right? So, you have every individual is managing their own set of agents that don't really communicate.

**7:29** · And then individual's agents, you know, actual user's agents don't talk to each other either, right? So, you know, the engineer's set of agents do not communicate with the designer's set of agents. It's the people who are responsible for coordinating with one another. So, there are a few problems that come up with this kind of working model. The first is, you know, your agents don't talk to each other, right?

**7:47** · So, uh if you're doing work that's stacked or has dependencies or has like some complex graph of like interactions between each other, your agents work in isolation and they might end up making decisions that don't work well together, right? So, if you can imagine you have some big feature you want to ship, there's some back-end schema PR and there's some, you know, UI front-end and two different workers are working on this these like two streams of work. The back end agent in the process of building what it's building might realize like, oh, you know, the initial schema we decided upon wasn't actually ideal for this this use case. We need to change the schema in XYZ fashion.

**8:19** · The UI will need to read this new schema, but we'll have, you know, the UI worker will have no idea that this is something that needs to happen. And what you will have to do as a human being is at the end of this work, you'll have to go tell the worker that's working on the UI to be like, hey, we changed the data schema. Here's how it's changing. Please go make these changes.

**8:35** · That's really inefficient, right? It results in you the human being being the bottleneck. And that's not great because again, that limits the amount of context that you can manage all at once. So, this is where I like to talk I get to talk about my favorite part of all of Cursor today, which is projects.

### How Projects work: one coordinator and many workers

**8:51** · So, projects actually allow you to solve one layer of this problem, which is how do we get all of your agents that are working on a some, you know, scope feature set to be able to communicate with each other and be able to organize work. And the way we help you do that is via a coordinator or an orchestrator.

**9:07** · And the idea is you talk to one agent, which is the coordinator, and that coordinator kicks off workers that actually do the work, right? So, you can imagine a situation in which, you know, we have some new feature that we want to build. This I talk to the coordinator about, hey, I want to build this new feature.

**9:23** · Here's what it's going to do. Here's the spec. The coordinator will talk to me about what exactly we're trying to build so we're all on the same page. And then what the coordinator will do is say like, hey, let me go kick off three workers to actually go and implement this feature. And so maybe one worker is focused on updating, you know, creating the correct helpers. So, we have this shared data layer. There's a second worker that's going to go change the API interface and a third worker that 's going to go actually change the UI.

**9:45** · And the cool part of this is that the coordinator is actually responsible for keeping these workers in line. So, if the data helper decides that it needs to go change the schema in some way, it will notify the coordinator and the coordinator can push an update to the API and UI workers to let them know that, hey, you know, there's some changes to the schema that are coming along. Please update the work that you are doing to reflect that. And so this takes off a lot of the coordination and orchestration costs that a human typically has to do, and kind of hands it off to the agent such that the agent can just, you know, orchestrate these these independent work streams by itself.

### Multiplayer Projects and shared context

**10:20** · So that takes us to the second layer of of this kind of coordination that we are building with projects. So, you know, we talked about this first layer, right? So coordinators can manage a whole set of agents.

**10:32** · And so you have individual coordinators for individual people. They manage a whole fleet of agents and they make sure that those agents are kind of all rowing in the same direction, working together, and, you know, getting constantly updated when things are changing in other parts of of the the stack.

**10:47** · And what you can actually do with projects is take this one step further and actually invite multiple users to the same project. And what this means is that A, you use a shared context. So all of the folders and files and markdown notes and plans, decisions, artifacts, memories, all of the stuff that makes this project coordinator really really good at orchestrating a whole swarm of agents.

**11:09** · Those can actually those things can actually be shared across multiple coordinators now.

**11:13** · And the cool part about a multiplayer project is that your coordinators can actually message each other. So just like a worker can talk to a coordinator to try to let it know what's going on, your coordinator can message your teammate's coordinator to let it know like, hey, we've made XYZ product decision, you should update your work to reflect that. Or, hey, you know, you're working on some feature, I'm working on a very similar feature, we should consolidate who should actually own this. You know, the agents can go work with themselves to actually like split up this work, make sure there are no conflicts, make sure that the work is landing in the correct in the correct order.

**11:42** · And what we have found internally when we use you know, multiplayer projects like this is that we are probably five to 10 X more productive and are able to ship way way faster than you know, than than agents, even projects working independently, much less, you know, everyone working on their own agents individually without a coordinator.

**12:04** · Okay, so I have I have talked for 15 straight minutes. I'm going to pause for a second here and see if there are any good questions.

### Audience questions on splitting work and managing workers

**12:14** · Yeah, I think there a few. I think um in the context of when you are thinking about like the way these split up work, let's say you're using team projects hypothetically and you're working on the best way to scale this across like an organization to work in this relatively novel way of doing things.

**12:28** · How do you think about the like the orchestration portion of it, the talking to the original project agent and then the bringing in of other people? At what stage does that happen? How do the tickets get split up? All that certain stuff.

**12:40** · Yeah, that's a great question. Um so the way we we do things ourselves really is typically whoever is the, you know, tech lead or lead eng or you know, lead PM on a particular feature is usually the person who starts the project, right?

**12:53** · They'll usually start the project on like ideating on what to build, right?

**12:56** · So we start off with this ideation phase where whoever is kind of leading the charge for saying, hey, we should ship this, is talking to a project to essentially plan out what to build, right? So this might involve things like mocking up some some prototypes of like what this feature would look, writing up docs on like different product behavior, writing up a feature spec, maybe even writing something like, you know, a tech plan or architecture plan. Uh and then typically that person will come and, you know, pitch that idea to the the the broader org, right? They'll be like, hey, I think we should ship this feature. Here are the reasons why.

**13:25** · Here are some mocks of what it would look like. Here's how we would build this. And, you know, they present that to the wider, you know, cursor product org to figure out if we should build this or not.

**13:37** · Uh if we do actually decide to build this, typically that's the point at which we invite the team that's going to start working on this feature to that project. So immediately when people get invited to the project, they already can start querying, you know, talking to their coordinators about what exactly they're building, right? They can get a very quick idea of like what were the product decisions made, what are the prototypes that are made, um you know, how the like initial user was thinking about building this project. They can give their own feedback. They can modify docs. They can change the plans based on their own area of expertise. And, you know, that's how this like context layer kind of evolves as more people join.

**14:10** · Typically after that, this is when like work actually starts, starts, So uh will start working on actually building, you know, engineers and designers will start working on how the feature should look and how the feature should be built. Um and this part kind of just naturally happens. Uh so we found that the kind of initial steps of setting up good verification loops, making sure you've established what the PR shipping process and velocity looks like in a project, um you know, setting preferences for when the agent should notify you, when it should open PRs, and what it should do before it opens a PR.

**14:40** · Ideally, it's great to have all of that kind of set up in advance, but you know, it all like those kinds of rules will kind of naturally be built as you start working with the project and as users in the projects start giving it feedback on what they like and don't like. So eventually, hopefully in a few days, you'll have a system already in which, you know, you have a standardized way for how PRs are getting open, for what needs to be done for a user to review them, and for what the criteria is to actually get them merged. And, you know, your coordinators and workers are all working together to actually result in no one doing duplicate work and making sure that decisions made by one person are flowing throughout the entire system.

**15:12** · Um yeah, so we have we have that's kind of the process of us going from ideation to starting to ship something. Uh we have found that this is typically, you know, projects in a multiplayer capacity are most useful when they're like three to eight people in them, you know, a small pod of like very focused people who are working on, you know, one period of piece of shared work.

**15:33** · Um the last part of this process for us is usually when we're ready to launch. That's when we'll invite marketing and GTM to the project to typically ask questions, you know, typically marketing and go to market will ask us questions on the the EPD side on like how does this feature work? I have this question from this customer trying to figure out, you know, how this feature works with respect to what this customer is asking.

**15:52** · And we have found that it's most useful to just invite them to the project. They can ask the project those questions and whenever the like you know, their project coordinator doesn't know an answer, it automatically can ping, you know, a product manager or an engineer who is working on the future to to get even more information about how it should be shipped. I will take one more question.

**16:17** · Um There is a question already about how like assuming that I I guess just like discussion between how the orchestrator is managing all these different sub agents, how it knows to spin them up correctly, how to ensure that if a sub agent takes an incorrect path, how that does not pollute the kind of general orchestrator.

**16:44** · I think a lot of that is handled in the way that the harness for the orchestrator works, but if you want to talk about like the interactions between the two, how the shared context works, that could be helpful as well.

**16:53** · Yeah, so we've done a lot of work to make the coordinator worker interaction like really great, right? So essentially your coordinator will farm out any kind of longer form work to a worker. The worker is responsible for keeping the coordinator updated on decisions it's making and things that it changes and the coordinator will, you know, in turn update you about those things and like decisions and changes that it's making.

**17:14** · And so the first thing is like it's very unlikely that unless you've set a preference to like allow the project to just ship things without your input, it's very unlikely that it'll make decisions that are different from decisions that you have made unless, you know, it is asked you first and you've approved those decisions. So that's the first part of it.

**17:31** · How do worker how do workers get spawned and when do they get spawned? The coordinator decides.

**17:36** · And the second part of the question was like how do we make sure the context doesn't get polluted? The worker will ask the coordinator, the coordinator will ask you when there are product questions to be answered. And the nice part about our harness for projects is that anytime a decision like this is made, a document will be updated likely or a task will be updated. And so the shared context store is kind of always up to date with these decisions and things that are getting done under the hood.

**17:59** · And so your project and all the other users in your project will always be kind of synced up on on what the latest is.

**18:09** · Cool. I will do one more question here. So I have a question here in the chat actually, which is I find my local environment has more credentials than a project. How do you plan for the flow between a high human touch workflow and the worker? So uh your project coordinator can actually spin up local agents as well. So if you have a bunch of credentials that that work locally and don't work in cloud, so this is kind of frequently true for like running the dev server for example. You might not have all the credentials you need to run your dev server in the cloud VM.

**18:38** · I highly recommend you set up an environment with them. It's like a transformative experience, but let's say you don't have that set up. Um your project can actually kick off local agents to actually you know use everything that you have set up locally.

**18:51** · It can use your you know terminal and everything that you have set up uh locally kind of by default. And so uh you always have the option to be like hey please kick off a local agent to go test my changes because you know the dev server can only be run locally. And in fact your project will remember that in the future likely. So once you ask it to do that once, it'll remember that hey whenever I need to run the dev server I need to do so locally and I will kick off a local agent to do it.

**19:17** · Cool. I'm going to do a quick demo. Um I am uh very much anti-slides and very pro-demo. So I did the slides part of it. I'm going to do the demo which is what I always like to do. Uh but we'll keep taking questions. Don't worry. I'm not going to stop taking questions just yet.

**19:34** · Cool.

### Live demo: inside a Project

**19:35** · So I'm going to share screen quick and I'm going to show you the project that actually helped ship this multiplayer project feature.

**19:48** · Cool. So here is Cursor. Uh if you haven't seen it yet uh this is the primary Cursor interface. Uh you can see we focus on the set of chats and projects that you're working on on the left sidebar and then you know your main chat interface to actually communicate with agents. So you can see that this is a we're actually in a project right now.

**20:04** · Uh the basic experience looks very similar to kind of any normal cloud agent, but there are some kind of notable differences. Uh the first thing you'll see is that you have this like agents pill. Uh so if you click on this you can see all the agents that this project is currently coordinating. So you can see I'm currently you know there are 23 active workers that have done various sets of work in this project for me so far. Uh I can click into them at any given point in time if I want to drill into the actual work that the the workers are doing. Typically I find that I I actually never drill into what the workers do.

**20:33** · I rely on just the coordinator to surface decisions from the worker that that need me and to keep me updated on the work that the worker is doing and so I very rarely end up needing to actually kind of click into a worker and do work there, but you do have the option to do it if you ever need to.

**20:48** · Uh and the coolest part of projects is this right hand sidebar. And so you can see the base view for our project looks very different from the right hand sidebar for Cursor. Uh it actually starts with this task view. So you can see I can look at kind of all the tasks that this project is currently tackling for me.

**21:04** · Um and so you can see there's, you know, stuff I'm working on on like various different features that all kind of just show up as individual tasks uh assigned to me.

**21:13** · Uh I can go in and change, you know, who owns these tasks. So first I can click into a task and open PRs and docs that are associated with them. So you can see here I can click into the spec. The spec will open up um the doc that uh me and my project were kind of collaborating on uh to ship um, you know, this new feature I have an idea for. So, you know, here's an example of the shared context. It's tied to a task uh and I can always open it up, comment on it, and change it. This is also editable, so we can do like, you know, change whatever we want in these uh markdown files just by typing into them.

**21:46** · Uh and I'll go back to our tasks view.

**21:55** · So that's one thing. The second thing is I can go in and actually modify who owns an individual task. So, you know, if I can say like, hey, I don't think I should own this PR anymore, I think John Capon should own it, I can just go in and change the the task's uh owner at any given point in time. I can also go in and change the task status. So, you know, if we have decided not to do a particular set of work uh you know, I can go in and change this task to Cued instead of In Progress. I can go to a Cued task and move it back up to uh you know, In Progress.

**22:25** · Uh and I can kind of treat this like a linear or Jira style task board for all the work I have to actually do.

**22:32** · Um the second thing I talked about a lot was this shared context store. So if you look in this library tab, here's actually the shared context store that the project works with. You can kind of imagine this as uh you know a Google Drive that the like the your agents can just work in at any given point in time.

**22:48** · This is the thing that's shared with all of your teammates. So you can see here I have a ton of artifacts. These are all you know mostly demos of features we have shipped uh or you know mocks of features that we were planning to ship. Uh all of which exists uh that anyone in my team can access and all of their agents can also access.

**23:05** · This is super useful for things like hand off. So when I am kind of coming up with a feature idea and then I want to give it to our designer to like you know polish and refine further. Uh now what I do is I just invite them to the project and I say hey here are the mocks I was working on. Can you come back to me with like more polished higher fidelity mocks that are you know well designed and better designed than I can do. And he can go in look in the library see what I've been working on open those up suggest edits and his agents can go in and just kind of modify them to be uh you know however they are. So that's artifacts. We also like to write docs.

**23:35** · So projects uh you know try to document their work as much as possible. So decisions that are made uh you know specifications that are written especially for larger chunks of work. Uh the project will write a doc first to try to get approval from you on like the the the like the direction that it's trying to take.

**23:52** · Um again these docs are shared. So decisions that are made uh by one person in one coordinator chat are kind of shared with everyone else across all of their coordinator chats. Uh and so you know decisions that are made in one place get synced automatically across the entire team.

**24:06** · Uh we also give you a nice grid view of this um just like we do for tasks. So if you actually want to kind of look at this in a Kanban style view uh you also have the option to do that and you have the same way to do so with our library.

**24:19** · Uh the final thing I'll walk through is the PR panel. Uh so this just shows you just like a list of all of the things that you have up you know PRs that you have up and you need to either review, uh need to get through the line or like just that you need to merge. Uh and so you can see here I have a ton of PRs open uh that my project was working on overnight that I now need to go in and review myself and then kind of get reviewed and merged.

**24:43** · Uh cool. The last thing is that pretty much every other thing that you would get on the right hand side for cursor is still available on a project. So you know, the PR page for example is still available. Uh if you use things like our side chat view, uh that's also still available. Um although I don't use it a ton and this one isn't working.

**25:01** · This is the downside of doing live demos. Uh but pretty much everything else that you would do on the right hand side is something that is actually going to be available. So things like a browser, things like creating a new canvas, all of these are things that you can uh still do in a project.

**25:15** · Uh oh, I actually didn't get to the multiplayer part of this. Uh so you can actually invite other people into your project and in fact if I look at the tasks for this project and switch to all tasks, you can see that there's work that other people are doing uh that are assigned to them also in this same project. Uh and again, this is how our coordinators are able to keep track of who's working on what uh and you know, make sure that they're able to reach out to the right person when things conflict. Uh they have access to this shared task board. They know who is currently working on what and what the status of that work is and they can use that to unblock the work that they actually do.

**25:46** · Uh cool. I once again talked for quite a hot second, so I will pause here and see if we have any questions to take.

**25:56** · I think there's like a general like you talked about the kind of evolution from uh the managing a few agents with longer turns locally, whatever it might be to shifting to projects.

**26:10** · Do you want to talk about like when you are starting a project, how often are you interacting with the orchestrator?

**26:15** · What are you doing to the orchestrator to begin with with like a greenfield project or some sort of big rewrite you're doing and then from the perspective of how it grows from there, when do you start asking the work to start kicking out workers and starting to build something from there?

**26:27** · Like what is the best practice on and sort of things?

### Starting a Project: context, connections, and verification loops

**26:30** · Yeah, great question. Um, so, I think the first question is like the decision to start a project. I saw a few kind of Q&amp;A questions about this too. Uh, typically I have a good sense of like when something is going to be a large scope of work and all large scopes of work I start as a project.

**26:45** · Um, not all of my projects make it to actually ship, right? So I I I frequently have ideas for things that don't actually make it to to shipping and so that's the point at which I would archive a project before it actually gets going.

**26:56** · So that's the first step is deciding to actually create a project. The second step is feeding it the necessary context. So uh, typically if this is something we've already discussed and there's already documentation on, there's already PRDs or designs or Slack conversations about it, there are a few things I would like I always like to give it information on. The first is docs. So all my projects are connected to Notion because we use Notion internally. If you use Google Docs or Confluence or whatever, I would highly recommend connecting that MCP server so that your projects can kind of read through your docs. So the first thing I'll do is I'll give it the set of docs that I expect it to have information on.

**27:28** · That'll give it context on what we're actually trying to build.

**27:30** · The second thing I'll give it is a task tracker. Uh, so we actually have kind of stopped using Linear and Jira. We just kind of use the task tracker built into a project. But if you do use Linear or Jira and you already have well-established tasks that you are, you know, are well bundled and you can kind of immediately give the project to get going, I'd recommend connecting your task tracker so that it can immediately kind of know the the scope of work that you kind of expected to do.

**27:52** · The third is whatever messaging app you use. So if you use Slack or Microsoft Teams, typically a lot of conversations about a feature will happen on those surfaces. So I always make sure I give my my projects access to the messaging service that we use so that, you know, if we have a discussion in Slack, my project is can can be aware of it and can go read the threads uh, whenever necessary to to be up to date on what we're actually trying to ship.

**28:12** · Um, and the final one is like the data sources that it needs. Uh, so, you know, typically this means on the engineering side like Datadog, Sentry, PagerDuty, whatever you're using for alerts and monitoring and logs, uh, it's very very useful for your project to have access to those. Um, and then, you know, on the product side I typically give it access to our metrics warehouses. So Snowflake, Databricks, whatever you're using to uh kind of do analytics work. Um I have found that personally very, very useful.

**28:39** · Um so those are all the like connections and like kind of context I give the agent. The second piece of information is like setting up your workflow. So I think there's two parts of setting up your workflow on a project that are really important. The first is like what are the verification loops that your project should abide by.

**28:53** · And when I say verification loop, I mean, you know, in order for a PR to be ready for a human to look at, such that you can very, very quickly review it and just kind of be confident the agent has done the right work without looking at the code, what actually do you need to have set up? Like what does the agent need to do to make that true?

**29:09** · Um so for us internally, that typically means if it's a UI feature, we expect a video of what that feature will actually look like. That has to be in the PR description. We want all our PRs to be to be directly open. We don't want them to be open in a draft state. We typically want all of our PRs to be constantly monitored by for CI changes.

**29:27** · So if Bugbot leaves a comment, if our security reviewer leaves a comment, if there's a merge conflict, we we have kind of preferences set up to uh on on our project level to to just handle those as they come up without needing to involve the human being or the user uh who's steering the project.

**29:43** · Um so yeah, I'd say like that's the second part of this work, which is like have you set up the correct verification loops and preferences and skills such that uh you know, your project can be as self-driving as possible.

**29:55** · I think there's a lot of other stuff as well about people who are working traditionally in like Jira or Linear or other task management systems and then having that integrate with projects.

**30:03** · What is the best way to kind of ingest all of those things to navigate a traditional epic in Jira if that's what you're getting from? Like how do you think about that stuff?

**30:12** · Yeah

**30:12** · uh I it's been a few years since I've used Jira, but I can give you the story for Linear, which is very, very similar. Uh what we typically do is uh you can just at the beginning of your project let the project know that like our task tracking system exists in this other surface. Um and then you can tell it how you expect it to use that task tracking system, right? So uh we have found our most successful customers uh the way they use their task tracking is to essentially the human being interacts with the task tracking tool, right? So they will always continuously create linear tickets, whatever.

**30:42** · And the project knows what linear project it's kind of supposed to be working on. And as new tasks get created and assigned to the user, the project, you know, should every so often wake, read linear, and then automatically start taking on tasks. Um I think that's been the most successful thing we have seen, right? So that like if you take the time to write good linear tickets and write good uh descriptions of what work you actually need to get done, linear actually becomes your intake system, right? The human being interacts with linear and your project then just every so often will pull linear, pull new tasks, and start working on them.

**31:11** · Um I think we have found that to be the most uh most successful and most self-driving way to to to integrate the two.

**31:22** · And uh I know that we've we've talked about like there's questions about not just using this for the digestion of of tickets and working on tickets, but also like other end-related things and jobs, on-call, things like that. Talk about how projects are kind of working their way into those workflows and what they're emerging as.

**31:38** · Yeah, so we uh a ton of our internal on-call workflows now use projects. Um and the reason is pretty simple, right?

**31:44** · It's like every on-call typically has some handoff process you have to do every week or every two weeks where, you know, the person who's currently on call is like, hey, here are all the things I fixed. Here are the things that were in progress that I didn't get to. Uh you know, they'll usually write some doc or have their agent write some doc and they'll hand that doc over to the other person.

**32:01** · Uh with an on-call project, you don't have to do any of that, right? Whenever the next person's on call, you just invite them to the on-call project. Uh they very, you know, they can just ask the agent, hey, what was the last person working on? What did they finish? What didn't they finish? What's still in progress? What was in the backlog? And kind of you know, your coordinator can just answer those questions for you. So we found on-call to be a really, really great uh kind of use case for for multiplayer projects.

**32:25** · Um the second is just like feature development, right? So having multiple engineers, a designer, uh and a product person, uh you know, whoever is working on your EPD team, maybe including you know, if you're working on a B2B feature, maybe you want some go-to-market folks in there, FDEs, marketing, you know, whatever other teams that are are kind of cross-functionally involved in in shipping a feature. Um, multiplayer products have been really, really great for that use case.

**32:47** · Um, and we have some more interesting ones coming soon that I won't I won't share and talk about just yet.

**32:54** · Yeah, I think there's another aspect of it where like as a as a passenger to the work that's going on in a project, the um we used to have a bunch of channels that are like what's the status on this thing? What's going on with this thing?

**33:05** · And giving GTM or anybody else access to that information is always difficult.

**33:10** · Whenever you guys like even when you put a project in Slack and I'm talking to the team projects project about what the status of team projects are, like very very meta instance of things going on, but I don't have to wait for somebody to answer. I can literally see even as like an engineering manager, you can see where people's turns are at. You can see what stuff they're working on, where there are conflicts, where things are red and green and and yellow on certain aspects. Like it's a very novel way to interact with more linear is and Jira is is very static.

**33:38** · This is like a very very deep look into how people are actually working on stuff. So I think that's been a very new way to to work with things as well.

**33:48** · And the nice part of it is kind of like double clicking on that last part of what you said is that like the project is self-updating, right? The problem with linear and Jira typically is that they're like usually out of date, right?

**33:58** · Like the chances that your engineering team or your EPD team are constantly keeping your task tracker up to date are actually pretty low.

**34:05** · But the nice part of the project is it's actually managed by the agents that are shipping the work, right? So the project is always up to date. It always knows what's actually in flight, what PRs are up, uh you know, what's being worked on, what decisions are being made. And so you get a much richer view of what's actually going on uh via the project than you would by, you know, having someone from go-to-market go look at a linear board and try to understand what the state of of a particular feature is, which is hard enough for a a product manager who's working on the feature, much less someone who has like very little context on what's actually shipping.

**34:38** · Um, are the the like thing that I think is also relevant is when you're talking about the environment. And we talked about it a little bit. Like, how important is the environment that you're giving these things access to?

**34:47** · What is the expectation for like a very well-running project that would be great to have?

**34:52** · And then in tandem, like how would you play that into let's say you have an environment, but it's scoped to only a subset of things and then maybe you have self-hosted runners that are access to a different prod database that's like on prem or something and then maybe some local access. How does the project handle all that stuff?

### Environments and testing changes

**35:09** · Yeah, great question. So, just just for folks who might not know, when we say environments, what we mean is like the state of the VM, right? So, for a cloud agent to be really really successful, it needs to know how do I run your dev server? Like how do I interact with your application? It needs to have some secrets for test accounts so that it can log in. All of this kind of we call an environment.

**35:31** · And so if you have not used Cursor before, especially if you've not used cloud agents before, the first time you start working on a repo, we'll prompt you to set up an environment. And what the agent will do is we'll go through your repo and then try to essentially run run your application in the cloud.

**35:45** · And it will ask you for the things that it 's missing, right? So, it will try to figure out how we can get a successful build of your application and it'll tell you like, hey, I need you know, Databricks API key secret or I need Datadog CLI login secret, right?

**35:58** · I'll need XYZ things in order to run your application. And so that's what I say when I'm saying environment.

**36:06** · We have found environments to be really really helpful when it comes to projects because environments are really what let this agents handle the full software development lifecycle, right?

**36:16** · Without an environment, the best an agent can do is like run unit tests, maybe run some end-to-end tests, and kind of statically analyze the code and hope that it does what you expected it to. When you have an environment set up, the agent can actually use the product and use the feature it has shipped, try to figure out like do a QA pass, figure out what is working, what is not working, find edge cases, fix them, and then come back to you with just a video of like, hey, here's how this feature is going to work. Is this the expected product behavior? And we have found that that dramatically uh increases our like PR merge rate and and reduces our time to PR merge.

**36:47** · And so think probably the number one thing you can do to increase your dev velocity is is set up your your cloud environments well.

**36:56** · The last part of that question was about um you know what happens if you have different machines you want to run things on. The nice thing is that projects can coordinate workers across you know across cloud agents, across local agents, across workers running on a on a self-hosted pool or on your on you know a different set of machines. So you can see we have this um little picker in the bottom uh left corner of a project's chat uh which

**37:18** · actually tells you what environments that you know it has already kicked off workers in or already has access to and you can add and change and modify those right and I can also do that for machines right so if I want to work on our mobile Android Linux pool I can do that. I can use this Mac or any folder on my Mac um you know and use any of the the self-hosted workers we have set up.

**37:38** · Uh and as the agent works and if it realizes hey you know I need I probably need to update docs and docs live in a different repo and in a different environment it will ask you like hey can I kick off a worker in this new environment? Can we add this environment to this project scope? And so uh your your project will be smart about recognizing when it needs to kick off work in other environments or on other machines.

**38:00** · Do you want also just show like the setup of a new project kind of and like let's say you were starting from scratch uh what you do from there?

### Creating a new Project

**38:08** · Yeah

**38:08** · so uh here's what this new project flow looks like. Let's say we're working on new project onboarding. Um so you can see it's pretty simple. Uh you can choose a a little icon for the work that you're working on. You can give it a name uh and then you can select a repository to serve as kind of the default repository to work on. So uh we typically work in our our massive mono repo.

**38:29** · Um the first thing the project will do is it will actually ask me it'll you know ask me what we're trying to ship um and uh yeah it'll tell me hey what are we trying to work on? Uh it'll ask me if there's any chats or files that will give it context on what we're trying to do. Uh and then that's pretty much it.

**38:48** · We are actually going to ship a new onboarding flow relatively soon, which will be a little bit more guided. It will guide you towards kind of adding your docs, adding your task tracking tools, adding, you know, DataDog and whatever your your data providers are. And you know, we'll kind of guide you through a little bit more of the setup process, but for now it's super easy.

**39:09** · It's very open-ended.

**39:11** · And you can essentially just dump any context into it that that you would like. Okay, I'm going to try to rapid fire some of these questions. Can you a project spin off another project? Not today, but we are thinking about it and so that might be something that's possible in the future. Can it run a cloud Mac OS computer? It cannot today. So our cloud managed VMs are currently like Linux only.

### Rapid-fire questions and how-we-work preferences

**39:42** · But we are currently working on supporting multiple other OS's. So stay tuned. There'll be things to come soon.

**39:54** · Do projects have to be connected to a GitHub repo or can this create an interim repository for the duration of the project to enable this multiplayer flow?

**40:01** · They do not have to be connected to a GitHub repository. It can work purely locally if you would like to. So if you want to work on a repo that's that and you don't want to connect GitHub, it can work primarily locally. I would highly recommend connecting GitHub though. It makes the the flow much much better if you're able to work in the cloud.

**40:17** · And yes, you can use this for something that's not engineering related. Projects are very good at just like breaking down hard complex tasks and just working on them. And so you do not need to add a repository. You can start with no repo and just kind of use this as a way to manage larger form work.

**40:38** · Do we have a template or bot for the task tracker? We do not. The task tracker comes inbuilt with projects. So you don't need to like recreate the task tracker from scratch. The task tracker is just a part of the the the the feature and you can can kind of start working it working on it immediately. The the agent will create its own tasks and create its own work streams as you keep prompting it.

**40:58** · Um there is no limit one of the questions is there a limit to PR sizes? There's no limit to PR sizes. Our kind of my personal favorite project internally over 15 days 11 people worked on it and it shipped 972 PRs. So we have been really stretching the limits to like how much individual people can ship with a project and we have not yet found a great ceiling.

**41:25** · Um oh I realized I'm reading from the chat and not from Q&amp;A.

**41:30** · I think that there's also an interesting thing like the orchestrator can write to the context pool that exists across all the different runners that are happening. So in theory if there is a behavior that you would like to instill like somebody asked about adversarial review you could have the orchestrator have kind of like a rule within its own context where it is always running adversarial review on any PRs that are created just instinctually or like

**41:53** · they're also able to subscribe to PRs or subscribe to other events such that it can like follow something all the way through deployment and make sure that it's not causing any regressions and if it is then it updates it maybe alert somebody you could do a ton of things.

**42:05** · But the general idea is like if you do want to instill some behavior into the project you can just tell the orchestrator to take on that behavior and then it should inflict that across all the different work that's being done within the project.

**42:17** · Yeah

**42:17** · so here's like here's our little how we work preferences. So you can see we have our own encoded versions like internally for the the team I work on on like how we like the projects to work and what we expect a PR to include what it should and shouldn't do. So yeah you can set project-wide preferences that will be respected by all of the coordinators and all of the users who are in the project.

**42:38** · This is a nice way to standardize some workflows too right so if you have a team that is trying to ship really really fast typically you want to standardize workflow and how work is getting done on that team and so products are a really good way to to that. But and across their agents too and not just the human beings.

**42:55** · Um Yeah, so I see a few questions about like are you able to collaborate on the inputs and like basically steer a shared session?

**43:07** · Uh we found that that's actually not very useful. Um so we we did kind of play around with an internal version of everyone having kind of this like group chat like experience where everyone talks to the same session and you can kind of collaborate live. In practice, it's actually very very confusing and hard to track because projects can do so much work concurrently. It actually is like a huge cognitive load on a human being to understand not only your own work but other people's work that's getting kicked off in this kind of shared session.

**43:35** · That's kind of why we shift this like coordinator to coordinator messaging instead. We found that like 99% of things you'd want to do by collaborating on inputs uh the coordinators can actually figure out uh themselves by talking to each other. And so you can all talk in your individual chats. Your coordinators will work together to kind of come to the like shared conclusions that they need to. Um and that can even be synchronous, right? Your coordinators can like live prompt someone else to be like, hey, can you answer this question for me?

**44:02** · Um Cool. Uh Yeah, I see this question about how will teams stay motivated if everything they do becomes invisible to their manager?

**44:14** · They're just communicating with an AI agent coordinator like everyone else and all their individual ideas and contributions get blended together. So that's not how it works actually. That's kind of why we have this idea that like everyone has their own coordinator that they talk to. Um you can still attribute work as a result. So your PRs are still open as you. It's very clear like, you know, our task tracking assigns work to individual people. So if you are concerned about, you know, I want to make sure that I'm getting credit for the work I do in a shared project, there are a lot of ways to do that. All the metrics that you would look at, commits, PRs, merges, specs, features, architecture docs, diagrams, all that stuff.

**44:45** · Any artifact you do would still be attributed to you. Um just like it would be if you were kind of working with Cursor uh individually to to kind of do those do those things.

**44:56** · Um, this is a question we've I've been asked a lot. Is it recommended to create a project per feature that is being shipped in iteration or is it recommended to have the project as the container of multiple related features that are being built in multiple iterations?

**45:08** · It does kind of come down to your own personal preference.

**45:11** · I have found that if it's the same set of people that are working on a shared surface, typically you can continue the same project. So, you know, we're building a lot of updates and advances to team projects, like cool new features. We're going to continue using this team projects project for that, you know, additional work because it already has all the context from all of our team and how we like to work, the preferences we have.

**45:35** · It has context on this huge feature we've built already. And so, you know, this project is the right project to continue working on this feature. If, you know, tomorrow I started working on you know, a different part of Cursor, like Grokbot or you know, the Cursor CLI, I would likely create a new project for that because, you know, none of the decisions and context from this previous project will really transfer over.

**45:57** · John, any other good questions you see?

**45:59** · I see a ton of them here. I'm trying to read through them as fast as I can.

**46:01** · Yeah, there's there's there's many different directions, I think.

**46:04** · One thing that I think people are thinking about is like, okay, so what is this objectively change in the way that like work is being done from like a team's perspective? Like are you giving people more work?

**46:20** · Is it they're taking on like larger tasks? How does this tend to roll out in terms of like giving people more autonomy, whatever it is?

### How Projects change team workflows

**46:27** · Yeah, I think it's basically what we have found is that people who use projects just are able to handle much broader scope, right? So, a feature that would have taken one engineer one and a half or two weeks to ship can now be shipped in a day or two, right?

**46:42** · And so, as a result, we've seen that people who use projects are A able to just like take on way more scope. I think the stat I like to talk about is if you use project people Cursor users who use projects ship three to five more PRs per unit time than people who don't use projects. So, it is just like again, a step function improvement in how much work you can get done. And if you can get a lot more work done, suddenly that means that you can take on more scope, right? You're able to do more things by yourself. so yeah, use projects if you're trying to get promoted at work. That's going to be my tagline.

**47:17** · There's also a lot of talks about like the question like the context in general. Like if you're working in a multiple team projects, how does it handle conflicts of of things? How does it handle merge conflicts? All these different structures? And then also like what does the context become long term? Is it more just like a long lived thing that people can reflect back to?

**47:36** · Does it then become used in other portions of work? Like how do you think about the context stuff?

**47:41** · Yeah.

**47:42** · So if there are like I think there's two ways there can be like merge conflicts in this workflow. The one is you guys have made different product decisions, right? It's not actually a code level like merge conflict. It's just like hey, I decided the data schema should look like this. You decided the data schema should look like this. And you know, as a result we have now diverged and now at some point in the future we're going to have some merge conflict.

**48:04** · Projects actually start stop that from happening before it even occurs, right?

**48:08** · So if I have already started working on a data schema and you start talking to your project to do so, the project will be smart enough to recognize hey, someone else has already started work on this. You should probably check with them before you make a a different decision. Then what will happen is that like your project coordinator will send a message to my project coordinator and say hey, you know, John has started working on the data schema. He has these ideas for how it should be changed. What do you think about these? Should we change them? Were there reasons why we didn't? If my coordinator can answer that question without needing my input just on the basis of like kind of our chat history, it will just answer and kind of unblock John.

**48:42** · If it needs me to answer because maybe you know, some of these decisions are in my head and it doesn't know why I made them, it will kind of ask me hey, Ari, like do you think you know, John's changes, proposed changes are correct?

**48:52** · Here's the doc that his agent wrote on like what the changes should be like can you approve or or or or request changes?

**48:58** · And so my coordinator will actually prompt me to ask me even before a conflict happens to make sure that a conflict doesn't. If there is some merge conflict at the end of the day, again, our coordinators can communicate with each other to kind of solve the merge conflict and still address everyone's individual concerns.

**49:12** · And so kind of since we started working in a multiplayer project, I have not really had merge conflicts with other people that that are working from currently with me.

**49:22** · I think there's an interesting thing as well like the if you think about pre projects, what life was like and let's say you're working locally, like not even not in the cloud in this context, what were you kind of blocked by? Most of it is like if you were going to take the next step to productivity, you were blocked by running the number of agents you could run in parallel just due to like the hardware your machine was on, the way that you managed those agents, like the cognitive load it took to manage multiple agents running at a time, to know when certain things are done, when things are waiting on other actions, all that stuff.

**49:51** · And then also the context shared between those different agents, whatever they're working on. So projects addresses all of those things in theory. I think the additional thing that it does is like because you are working in a silo, those that shared context is even less accessible to anybody else working on a similar thing. So it then in theory tries to solve that as well through via the team project aspect.

**50:10** · So this is like when we talk about the next layer of productivity, you are no longer limited by your machine, assuming you're running cloud based, you are not limited by the cognitive load to orchestrate these things, you are not limited by potential merge issues or conflicts with people working on the same thing. That is really what projects is kind of designed to address. And that in theory should push you like already said to like use projects to get promoted.

**50:34** · You can work in like a totally novel way because most of the things that were holding you back before are being handled by this orchestration layer associated with it and the shared context.

**50:44** · Yeah. Can I say it better myself?

**50:46** · And also no more no more handoff docs between agent chats.

**50:50** · Yeah.

**50:51** · Uh yeah, we basically have not written a handoff doc since we have started using multiplayer projects. The agent manages the handoff. It has docs of its own and you know, a human doesn't really need to do the to just like summarize the work that has already been done to to share with someone else.

**51:09** · How does the How is the people are asking more about the context. Like how is it actually stored and and what's the the structure around it?

**51:17** · So it's not stored currently in any accessible way to you. We store ourselves similarly how we would store your conversation history for virtual cloud agents for example. What we will be shipping soon is an agent store API so that you will be able to programmatically modify kind of elements of the agent store if you would like to.

**51:37** · This will also probably ship with the projects API so you will be able to kind of if you wanted to kind of create templates for projects that your team can kind of just like quickly start off with that could be preloaded with a set of skills and preloaded with an agent store and preloaded with a set of preferences.

**51:51** · So yeah, this is I saw some questions about it. It's not stored in Git or it's like not in in version control. You can again just like you could ask the project to use a different task tracking tool. You can ask it to to commit all of its docs to the codebase.

**52:05** · Typically I I would recommend against that actually internally and I think we recommend all of our customers to move documentation outside of the codebase. It is actually more confusing to the agents in the codebase than not and the reason is that like now there are two things that the agent has to keep up to date. You know, there's documentation in the codebase and the code itself.

**52:25** · The project is nice because it's usually short-lived, right? It exists for maybe a month, two months while you're working on a particular project. If you ship something into the codebase, it will exist in the codebase forever and you are taking on an infinite maintenance burden to make sure that that doc remains up to date.

**52:40** · We have found that agents are very very good at just like reading the code and understanding what decisions were made on the basis of that now and so that's kind of why we like keeping our docs and this agent store separate from the codebase because you know, we don't have to keep them up to date forever.

**52:55** · Oh, we also are getting some Grokbot questions. I know this is like an interesting thing because in terms of abstraction and like where projects can play into it. I guess already how do you think about the Grokbot angle coordinating projects within Grokbot? I think that's a very common practice that we have uh internally.

**53:12** · Yeah, people love coordinating projects with Grokbots. So projects are like really really great for like large-scale hard-coding tasks and Grokbots are very well good at using projects. So uh if you ask your Grokbot to like, hey, can you do this work in a project? It will do it in a project. Uh and then you know, you can always go back to the cursor UI if you want to take it over and and start using it yourself completely. But yeah, we found this to be a very very successful workflow. It is a little token expensive. Again, you're doing like multiple layers of interaction, but we are actively working on making that that interaction cheaper.

**53:48** · Cool. I think we have time for one more question, maybe two more questions.

**53:59** · Uh yes, projects are able to talk to each other. Uh you can have them hand off work.

**54:09** · Uh from a single-player perspective, is there a benefit to using projects? Yes, I think when you're going into that coordination aspect, like if you're just using Cloud Agents plus Linear and GitHub, you are already benefiting from a lot of the parallelization thing. What you are not benefiting from is the ability to coordinate across those things effectively if you're running a lot of things in parallel. So what Ari talked about like if you have one thing working on a back-end schema that's going to affect your front-end agents that are working, you are essentially using your brain to coordinate those things, which takes up a lot of mind share. The orchestrator can take that off of your plate.

**54:36** · It can also do novel things like the subscriptions to PRs, the interactions in different ways. And having that context for a long time is a very valuable thing. So I think that's a big part of it.

**54:51** · Cool. Let's do one more.

**55:03** · Um I I uh one thing that you said me the other day was like at the rate that you are going, you kind of had to change the way the verification worked because you couldn't objectively review all these things like in the same way that you would previously. How do you think about now that the volume has increased like things like review, things like how do you use the agents to do the verification?

### Reviewing PRs at scale and advice for your first Project

**55:27** · What is the transition been and and what are you actually looking at while you're managing your projects in some way?

**55:32** · Yeah, it basically is impossible to go through line by line and reviewed code output from PRs if you're like using projects to your full list. You know, if my project ships, let's say you know, that that project of my favorite project I was talking about was shipping 65 PRs a day.

**55:48** · If I was trying to review, you know, let say I'm only responsible for reviewing even a third of those. Like I I can't review 20 PRs a day and go through each line of code. It's just like not really possible. And so instead it becomes like how do we ship this in like the least risk way possible that still allows us to ship with confidence and you know, allows us to manually review the things that that need it.

**56:08** · So first step is having good PR review processes. So we run bug bot and security reviewer on every one of our PRs. So we have one step of like agentic review kind of built into it already, right? Bug bot and security reviewer will run on every PR. The project or its workers will will subscribe to those CI updates and constantly make changes that are updated on the basis of of those PRs.

**56:29** · The second is defining what it takes for a future to be like successful or work.

**56:34** · And so for each of our product services, we we have a skill that just talks through like what it would take to like confirm that a future actually works. So for cloud agents, typically that means like you need to log in with the test account, you need to be able to kick off a cloud agent, you need to be able to use the new UI you have shipped. All of that needs to work. And we have some we have a skill about how to like programmatically control the cursor interface so that it doesn't actually have to do computer use and like click through elements on the screen. It can kind of programmatically control the the cursor UI.

**57:03** · So we can test the like end-to-end workflow without actually having to wait for each individual computer use step.

**57:11** · And the final is just like defining our preferences for like which PRs need review and which ones don't. So we have an agented code owners policy which like evaluates the risk of our particular PR and then automatically pulls in the necessary reviewers. So if it's a database schema change, it is not going to get approved identically. It will require a human reviewer, probably from the security or data team to actually look at the database schema and be like, yes, this is a migration we want to make.

**57:37** · If I'm changing a UI behind a flag, probably will not need a human review, right? It's not actually going to go out to users. It's behind a flag. It has a very easy kill switch. And so yeah, that kind of change probably will not need a review.

**57:52** · And I guess last thing or if if you had some advice to somebody like setting up their first projects, best things to do, best practices, quick stuff, what would you say?

**58:00** · I would say the number one piece of of advice I'd give is like give it enough scope. I think people who are doing one off random tasks will sometimes kick off a project to do it and then you might find that you're not like it's not that cool and you're not going to get the magical experience. Products are best when you actually really have a large scope of work to do that's going to like last for some you know, relatively medium term time horizon.

**58:24** · And so that would be my recommendation. And then give it a shot. Let us know what the feedback is. We aggressively monitor all of our feedback channels. You can at mention me on Twitter. You can leave cursor feedback. You can email us and someone will get back to you.

**58:38** · You can add me too as well. I'm less exciting, but I'll I'll I'll direct the right things.

**58:44** · Yeah, I will I will throw my Twitter in here if anyone wants to leave feedback. But otherwise it was it was great. I'm I'm glad you guys all came out and would love to to get you guys using products.