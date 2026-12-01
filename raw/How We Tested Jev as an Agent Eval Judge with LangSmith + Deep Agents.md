---
title: "How We Tested Jev as an Agent Eval Judge with LangSmith + Deep Agents"
source: "https://www.youtube.com/watch?v=9mNnoPdT0q0"
author:
  - "[[LangChain]]"
published: 2026-11-25
created: 2026-11-29
description: "Seán Roche, Education Engineer at LangChain, walks through how he and Daniel Shea tested TypeSafe AI's Jev as a judge for agent evals, in this talk from the LangChain SF Meetup with TypeSafe AI. They"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=9mNnoPdT0q0)

Seán Roche, Education Engineer at LangChain, walks through how he and Daniel Shea tested TypeSafe AI's Jev as a judge for agent evals, in this talk from the LangChain SF Meetup with TypeSafe AI. They stored five frozen traces from a Deep Agents weather agent in LangSmith and scored them 100 times with Jev and three LLM judges (GPT-5.6 Luna, GPT-5.6 Terra, and Claude Sonnet 4.6). On a continuous 0 to 1 score, the LLM judges' mean variance was 92 to 913 times Jev's, and Jev was also the quickest and cheapest judge they tested.  
  
Chapters:  
0:00 Jev as a judge and how the experiment started  
1:23 What agent evals are  
2:23 Code-based evaluators and their limits  
3:44 LLM-as-a-judge and who evaluates the evaluator  
5:05 Why Jev's primitives look like evaluators  
6:16 Jev evaluators in LangSmith  
6:48 The setup with Deep Agents and LangSmith experiments  
8:33 Accuracy versus precision  
9:28 Consistency on binary pass or fail scores  
10:09 Continuous scores and the 92x to 913x variance gap  
11:12 Cost and latency results  
12:19 Why eval cost matters for monitoring  
13:21 Limits of a small test and why alignability matters  
14:53 Where to find the blog and the GitHub repo  
  
Resources:  
→ Jev as a judge blog post, with the repo and setup: https://www.langchain.com/blog/jev-agent-evals-langsmith  
→ LangSmith evaluation: https://www.langchain.com/langsmith/evaluation  
→ Deep Agents: https://www.langchain.com/deep-agents  
→ Jev docs from TypeSafe AI: https://docs.typesafe.ai/introduction

## Transcript

### Jev as a judge and how the experiment started

**0:03** · My name is Sean Roach. I'm an education engineer here at LangChain.

**0:06** · We actually Mustapha and the alley were joking earlier, um, that sort of by happenstance the the three talks of tonight kind of flow one into another.

**0:16** · We had Sydney at the talk at the start talking about decision models and how to use decision models. Then we had uh, sort of alley with a snap back don't call them decision models. Um, they're actually judgment models and this is about uh, Jev as a judge. So they kind of one after another. Um, when when when Jev first came out one of the really cool things about working for a company like LangChain where you kind of have a lot of people that are ear to the ground and very passionate about what they do is when something like Jev comes out which is uh, pretty ground shaking.

**0:48** · You kind of have this like grassroots swell of people with their own ideas of things they want to do. Uh, very quickly one of those was Daniel who had this idea of basically just testing out Jev as a judge and I saw his project that I was really cool. I was like we should make a blog out of this. Uh, so together we wrote this blog back in September.

**1:06** · Uh, so I'm going to say we a lot that is 100% taking uh, Daniel's work. I was just the the person that wrote the blog and put the slides together. Uh, Daniel Shay is one of our deployed engineers in New York. So uh, some questions I may not may not be able to answer but uh, he'll be your guy for that.

### What agent evals are

**1:23** · So uh, first of all what are agent evals? We all know about agent evals whether we love them or hate or hate them. Uh, they've become a huge part of the way that we develop agents. Uh, they're used both to test agents before production. So changes we make to our agents uh, and then basically monitor agents in production, right? So when we have live traces or live traffic coming in uh, assigning scores keeping an eye on our traces in that way. Uh, the way we think about the the components of an eval if we break down what an eval is there's sort of inputs or examples.

**1:52** · These could be like example questions from a user uh, or live questions from a user uh, example tasks.

**2:00** · Those to an agent, which gives its best go at that work. And then it it it has its final output, right? So in these cases we have example questions, they might be example responses.

**2:12** · Uh and then we assign scores to those responses and those scores are assigned by evaluators.

**2:19** · Uh for the past as long as Agen Evals have been around, there have been two types of uh evaluators in the Eval space. Uh the first is code-based and these have been around longer than LLMs have been around. These have been around longer than codas. These are typical software tests. Uh we could take uh a trace here on the left, which is sort of the um the back and forth between an agent and the user and the decisions an agent make. We call it trace, something we store.

### Code-based evaluators and their limits

**2:49** · We could take an agent trace and apply a a deterministic check to that. If the thing we're checking for is deterministic, like let's say for example we in this case we have a user question, what's the weather in SF?

**2:59** · Uh the tool call is a web search, the tool result is 62° Fahrenheit, and the agent answer, maybe we want to check, did the agent actually search the web or did it just hallucinate and try to make up the results? So that's a very deterministic check. Did the agent search for uh on the web? So we can turn that into a code-based evaluator. Uh these are really really handy because they cost next to nothing, they're super quick to run. They are very reliable in that they are deterministic, um but their versatility is limited.

**3:27** · Uh the world of agents is a world of semantics, as I think you've heard a couple of times today.

**3:35** · Um it is not always something that we can break down into deterministic checks.

**3:40** · So uh in those cases code-based evaluators are not the answer and we need something else. So the answer has always been LLM as a judge using an LLM to test another LLM, quite meta.

### LLM-as-a-judge and who evaluates the evaluator

**3:53** · Um and in these cases if we were to ask something like did the agent answer the user's original question, that is not something that we could deterministically turn into a lot of if and else statements very easily. So, instead we can get a LLM to uh answer that kind of question, right? And that is very simple. Yes, in this case it did answer the user's original question.

**4:14** · So, its versatility is fantastic in that case. Uh but two things that have kind of kept it back or it's not the perfect, we'll say, evaluator. Uh one is speed and cost. We are now and Sini talked about this quite a lot. We are now putting an LLM in our in our system and that comes with its own cost of running the LLM and um speed if we really care about speed there.

**4:37** · And also reliability, obviously we are now using an LLM to test another LLM, but who's testing the tester, right? Who uh who evaluates the evaluator?

**4:47** · Um so that is something that uh we need to constantly keep on top of is aligning the LLMs results with our own human feedback and our team's human feedback. That's something we're going to talk about again in just a little bit.

**5:01** · So, um this is the the current landscape. Uh Jev comes around and a reminder these are the um primitives, I believe was the the word that was used earlier.

### Why Jev's primitives look like evaluators

**5:13** · It can either uh think of it like sort of category like a choice, choose an item. It can play something on a score, so a continuous scale or it can basically answer true and false. This is a probably a gross simplification of uh some of the things we can uh signs basically confidence to each of these and and extra things. But if we take a look at that, these look an awful lot like evaluators, don't they? Right? So, the idea of Jev as a judge sprang up pretty naturally from quite a lot of different people.

**5:44** · So, uh if we were to apply Jev as a judge in this case based on everything people had seen almost immediately, there was this general consensus that this could definitely help with the speed and cost aspect of it.

**5:57** · Would it help with the reliability aspect of it?

**6:00** · That was yet to be determined. Um so basically we wanted to push sort of one and two to the test, uh, confirm one and then see what the what the story is with reliability.

**6:14** · Around the, uh, same time just after Jev was released, so I checked Jev was released on September 15th, I believe, is the date. So, uh, within a week or that weekend we kind of, um, made motion in in two directions. One is we added Jev evals to LangSmith, so um, Jev as an option for the built-in evaluators in LangSmith. That's our uh, observability and evals platform was supported within six days, but just a day before that we released our blog.

### Jev evaluators in LangSmith

**6:42** · We basically wanted to test the uh, effectiveness of Jev on agent evals. So, uh, that is the uh, general idea. That's the rest of this presentation. So, the methodology there was we had uh, five frozen traces, so five examples of a complete agent run. Uh, this was a weather agent built on Deep Agents, very much like a toy example uh, of an agent not quite production.

### The setup with Deep Agents and LangSmith experiments

**7:12** · So we had five examples of that and we stored that on LangSmith.

**7:15** · Uh, LangSmith kind of acted as like the central hub for this whole experiment as you'll see.

**7:21** · So we stored these five traces on LangSmith and then using the uh, LangSmith SDK we ran experiments with these five traces over and over again, basically getting evals to score these five traces um, on these two scoring uh, sort of metrics. We'll talk about those in just a second. So the four models we just got to look at, uh, we took a look at Jev obviously and then we compared it to GPT-4.6, Terra and Luna, which were kind of the um, the the frontier were brand new at that time.

**7:51** · Claude Sonnet 4.6, which was not uh, brand new at the time, so we were really not being fair to Anthropic in some of these comparisons you'll see. Um, and we basically ran this exact experiment 100 times for repeatability and the scientific method.

**8:09** · So all of those results are then stored in Langsmith, and we could query those results directly again using the SDK and run some analysis on it. All of these results, latency and cost, were computed automatically by Langsmith.

**8:27** · So we just had to run the average there, and then we kind of wanted to see consistency. When we think about reliability, when we think about reliability, there's there's there's two things. We'll take a step back. There is accuracy and precision, right? Accuracy, do we agree with its decision? And precision, how often is it going to make the same decision?

### Accuracy versus precision

**8:48** · Um yeah. So we kind of took a look at precision, and I'll talk about that in just a second.

**8:56** · Why we mainly looked at that. We looked at both, but I think precision's more important. But yeah, so we wanted to see consistency over time. Will each of these models make the same judgment 100 times, and which ones do it better than others?

**9:09** · So I mentioned two different types of scoring methods we took a look at. One was the binary pass fail, yes or no.

**9:16** · Does this answer pass our rubric?

**9:19** · And another one is like kind of a continuous zero to one.

**9:22** · How good was this agent's answer based on a pre-defined set of of rubrics as well? So here are the results on consistency across the models. So on the binary zero to one, you'll notice a bit of jumpiness when things vary. So essentially what you're looking at here, don't really worry about the Y axis, but flat means consistent, right? So over 100 models or 100 experiments, a very very flat line means consistent model.

### Consistency on binary pass or fail scores

**9:52** · So Jev, very consistent. Cloud Sonnet 4.6, very consistent. 5.6 Terra, if you know, is the more powerful version of Luna, pretty consistent was called out within experimental error. And the cheaper, quicker Luna, not quite as consistent, right? So that was for binary. Now let's take a look at continuous.

### Continuous scores and the 92x to 913x variance gap

**10:13** · And yes, so definitely more staggering results here.

**10:18** · So Jev, you would be if you're especially if you're at the back of the room, would be understood in thinking that we are still doing a binary evaluator here because that is basically a flat line.

**10:29** · The rest of them are pretty jumpy.

**10:32** · I think this more than anything tells you why you shouldn't use a continuous evaluator whenever possible because the variance in LLMs here. But yeah, Jev was very, very consistent especially in this continuous zero to one evaluator.

**10:44** · So if we make everything relative to Jev across that continuous evaluator, this is the the factor of of difference in what we called mean variance here. So for Sonnet was closest about 92 times, but Luna and Terra at 433 and 913 times. Jev was pretty staggering. So definitely a point to Jev on the precision index there.

### Cost and latency results

**11:15** · Let's take a look at cost and speed.

**11:18** · Everyone is expecting these results. No massive surprises in that Jev was the quickest and the cheapest.

**11:26** · Maybe surprised in how close maybe the the battle was between it and Luna, but definitely orders of magnitude quicker and also maybe a surprise that Sonnet 4.6 was quicker than Luna. But in general, we're seeing yeah, a cheaper, quicker model and precision in particular. So taking a look at all these results together, if we take a look at the average latency, we can see this here.

**11:54** · If we were to sort of scale the cost per call, which is a very, very small number out to the monthly cost if you're doing 10,000 traces a day, you can see how the cost of evaluation adds up pretty quickly, especially on monitoring, right?

**12:09** · So this in in in the past has been has been an issue. We We We talk about the agent development lifecycle a lot.

### Why eval cost matters for monitoring

**12:21** · Here like the four stages of the agent development lifecycle, which is very similar to the software development lifecycle, building uh testing, deploying, monitoring. Once your agent is production um you monitor your agent with traces, with evals to see if something is up.

**12:38** · Once you've identified that, you can patch a fix, you can test it with offline evals and then deploy it. So monitoring is a a huge portion there and when you're testing apparatus costs $8,000 a month uh you have to choose between stuff like okay, am I sampling 10% of my traces or am I spending uh you know, am I spending the salary of another engineer to uh to cover 50% of my traces. So um having evaluators that are cheaper and cheaper is a net benefit.

**13:09** · Speed also important, but I definitely think uh cost is something that is uh probably more important when we think about evaluation. That is my hot take there.

### Limits of a small test and why alignability matters

**13:21** · Two more thoughts I had here. Um definitely this was a a small test. I think there's a lot more testing can be done uh on all different types of evaluators, different types of testing scoring methods.

**13:36** · Um we have no idea why Jev is more precise. I wonder if Ali has any ideas about this. We just saw that Jev was more precise in this exact uh state. You'll also notice we didn't really talk about accuracy here.

**13:49** · Um this uh this blog, which I'll show up there in a second, uh goes over this experiment in a little bit more details and we do talk about accuracy there a little bit.

**13:59** · That's something we did look at and I'm not burying it because it doesn't support my uh you know, narrative that Jev was a better agent evaluator and our test it did actually perform better, but I think when we think of accuracy we really need to be thinking of alignment. I think any any evaluator that can be aligned with human review could be an inaccurate evaluator. We didn't test alignability and I think that's probably a more important thing to test.

**14:27** · If we think about alignability, there's reasons Jev could be a better or worse evaluator. I think Jev producing a a a native probability score makes it a good candidate for a good evaluator. I think Jev not producing text or reasoning as to why it made a certain decision makes it harder to align. So we didn't take a look at alignability, but we did take a look at precision and that is sort of half the battle there.

### Where to find the blog and the GitHub repo

**14:53** · So I will take any small questions. One thing I would implore you to do is check out the blog if you're interested in these results and in particular if you're interested in repeating these results or taking the baton and and running yourself with them, which I would implore you to do, all of that information's at the bottom of this blog, the GitHub repo, our testing setup.

**15:17** · \[applause\]