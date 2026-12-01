---
title: "AI Agent Governance: Build a Control Plane With Kong AI Gateway"
source: "https://www.youtube.com/watch?v=caPzfiq43do"
author:
  - "[[Kong]]"
published: 2026-10-21
created: 2026-11-29
description: "Agentic AI changes the risk profile of enterprise integration: agents do not just summarize information; they call APIs, update records, move data, and trigger transactions. This session explains how"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=caPzfiq43do)

Agentic AI changes the risk profile of enterprise integration: agents do not just summarize information; they call APIs, update records, move data, and trigger transactions. This session explains how to build an AI control plane for the agentic enterprise using governance, context, coordination, MCP, observability, token cost controls, and Kong AI Gateway as the runtime enforcement layer.  
  
KEY TAKEAWAYS  
• Enterprises need centralized AI governance because project-by-project controls create fragmented policies, inconsistent guardrails, and limited reuse.  
• Agentic systems require the right context so agents call the correct tools, avoid bad transactions, and reduce unnecessary token usage.  
• Persistent's 3C framework organizes agentic integration around core systems, context, and coordination between humans and agents.  
• Kong AI Gateway is used as the control layer for authentication, authorization, PII guardrails, observability, MCP governance, and LLM routing.  
• A governed AI control plane helps teams change models, scale agents, and enforce policies without rebuilding the entire architecture.  
  
TIMESTAMPS  
00:00 - Intro  
00:13 - Agent governance challenge  
01:06 - AI maturity shift  
03:17 - Deployment delays  
05:23 - API governance gaps  
08:13 - Three integration pillars  
11:21 - Governance.AI with Kong  
12:22 - Control plane priorities  
16:00 - Governor.AI architecture  
16:59 - GenAI Hub overview  
20:16 - Demo walkthrough  
22:45 - Customer examples  
23:37 - Healthcare MCP use case  
25:13 - 90-day program  
25:43 - Build and govern  
  
LINKS  
Learn more about governing LLM, MCP, and agent-to-agent traffic with Kong AI Gateway: https://konghq.com/products/kong-ai-gateway  
Read more on why runtime enforcement matters for AI governance: https://konghq.com/blog/enterprise/ai-governance-platform-where-ai-gateway-fits  
  
#AIGovernance #AgenticAI #KongAIGateway #MCP #APIGovernance

## Transcript

### Intro

### Agent governance challenge

**0:13** · So today we're going to talk about governance scale anything how AI control plane for the agentic enterprise. So um take an example while we are sitting here somewhere in your organization an agent is calling your API and it's authenticating using the authentication code that it got around 6 months back an agent not a human right and it will

**0:42** · do it for thousand more times who is governing this I am Rakkeshadi part of persistent I had the integration practice and today we'll talk about that how we will govern these agents. So let's move on.

### AI maturity shift

**1:06** · So let's take a step back and talk about how AI started. So if you go back u 2023 2024 we had AI that answered right so we had co-pilots we had summarizers which used to you know summarize data and which used to give you the information and if \[snorts\] there is some issue with the agent what you

**1:33** · missed you you will miss the information not much I mean it's contained data right I mean even if you miss that's fine right What moved after that is we gave AI the hands. So now what AI does? Okay, AI not only summarizes but it actually drives your transactions.

**1:59** · Okay. So, what it does, it moves your data, moves your money, it updates customer records, you just name it. And if it doesn't have the right context, your agent will end up calling wrong tools, wrong information. So, what are we missing? We are not only missing information, but we will going to miss the transaction. and there will be data loss.

**2:29** · So what we need to do okay we need to make sure that you know we have a right governance in place right context in place what will happen in the future okay we'll give it give it give them a fleet so agents multiple agents will run the applications you know they'll run your workflow they'll run your end toend uh uh uh payment processing

**2:53** · and if you don't have right context right governance then we're going to miss a lot so Today what we'll do is you know we'll talk about first how to design these agents how to contextualize it and how we should make sure that you know they are calling the right tools.

**3:15** · If you go to the next slide the next slide talks about the maturity model. So nine of 10 organizations have delayed their AI deployments. Why they have delayed?

### Deployment delays

**3:29** · Because it was so difficult for them to understand what is my control plane?

**3:35** · What is my how can I control my AI?

**3:39** · It's delayed. It's not canceled.

**3:41** · And delay is approximately about 6 months.

**3:46** · So understand, you know, there's a delay of a funding project for 6 months, right? And as McKenzie says, you know, the trust lacks. So what do you need?

**3:56** · You need three things for your trust.

**4:00** · Strategy, governance and risk. \[snorts\] Unless you have all these things sorted, it's very difficult basically to make sure that you know your agent AI agents will do the right things.

**4:12** · So the delay is from organ or organization side to make sure that there is a right control on your AI adoption.

**4:26** · But that delay is not stopping your developers, your project people to adopt any LLM model, right? Any AI or creating any AI agent. So what is happening every project because you know there is a mandate to use AI every project is using AI right they are making sure that you know there is some governance so they are making their own governance. So let's take an example. If you have five projects, five projects will have their own governance model.

**4:56** · So what is happening? It's a reusable it's not a reusable component anymore.

**5:02** · Everybody is creating their own their own uh AI policies. So we'll see that you know how we can control that, how we can make sure that it is enterprisewide, right? So this is the problem statement.

**5:17** · Just remember this slide, okay? because we're going to we're going to talk about this slide again and again.

### API governance gaps

**5:23** · So what is the issue right the API that we built in the past right so there are three things right determinism the API that we have built we built it you know for a particular schema you remember those days right you know when we used to build the APIs and we used to have handshake calls so people sitting in a room and you know they they used to just run the API okay click the user

**5:48** · screen and then API will used to send the data and then we used to check whether we received the data or not on then we say oh you know what this particular field is missing right so it was basically you know made for a click right or some kind of discovery but discovery by human somebody who is calling that particular API so that is nothing but you know your determinism then the discovery of course the discovery is you have list of customers

**6:14** · that will going to call your API take an example of airline right okay if you have to if you have to book a ticket right you'll call that API. So we know that you know what is the parameter that we'll that we going to that we're going to send and what the output that we're going to get right. So it's all everything is defined there's no issue but what will happen in a new in a new scheme of things there are agents agents doesn't know that there is a list that you know you need to call.

**6:45** · So what we need to do is you know agent should have a right context otherwise you know the the output that they'll generate okay will be something different and you know there'll be hallucinations and then ultimately we'll be doing lot of you know calls to make sure that you know we get a right result and ultimately we're going to use tokens. So and the third thing is of course uh that we talked about is evidence.

**7:10** · So once we have these you know the entire agent model one should know that you know which agent is calling which agent and what is the output right you know in a old school we used to have the observatory platform I don't know if you have worked you know I'm ext

**7:29** · dashboard or hog dashboard or RT view that used to have you know and we used to get like you know everything uh on the on the screen saying that you know oh you know JMSs messages are uh you know filling up fast or there is an enterprise ID using that enterprise ID we used to just track the audit but that is no more important that will be there

**7:52** · correct but what we need is you know at this particular level which agent has called which other agent and what kind of transaction has been executed and how many tokens have been used for that particular transaction whether that is efficient for me or not whether the context is right or not so that's what we're going to talk about today, right?

### Three integration pillars

**8:13** · But people say, you know what, I built APIs, right? And I have uh you know I have governance on APIs but that governance has changed because now there are no list there are no set of consumers who will going to you know call your APIs.

**8:37** · So what we have done you know we as persistent if you see the see the theme of persistent we are AFS company and what we bring to the table is our point of view so what we have is three pillars three C's is what we call core context and coordination core all

**8:57** · our APIs that we are building all the connectors all the files all the cues streams JMS whatever you talk about right those are nothing but our integration backbone that we have been doing it from decades and we are all good at it. Okay, we all have been you know developers we all are good at it right now in a new

**9:17** · agent world if we want to mcpify those APIs we have to make sure that know there is a right context to those APIs the semantics are correct the tools that you're creating should able to give you the right result right so that's what called as context and we'll show you that you know how we are creating the context as well and the third thing is coordination so coordination is how agents and humans are working together and decomposing the work.

**9:45** · So what happens is of course human is running let's say you know loan application form or you know claim processing right but there is of course a human in the loop so human in the loop will make sure that you know this particular application that is running or this particular order that is running okay is correct or not.

**10:05** · So there will be m checker, there will be workflow uh check-ins that we're going to do. Okay. So that is nothing but the coordination. So if you want to take something home you know from this entire presentation is these three three C's of integration that we have that is the offering from persistent. Now if agent is calling core without the right context you know what will happen right? Ultimately you'll get a wrong you'll get wrong results. the token cost will go high.

**10:34** · So the context part everybody talk about but you know we have to make sure that how exactly we have to contextualize and see this is this is also dependent on three things.

**10:51** · First is the knowledge of integration that you have. The second is domain right and third is the protocol that you're using. So these three three things are very important. How are we converting all the HTTPS or you know all these schemas that we have all the canonical models that we have right into the right MCPS basically. So we'll talk we'll we'll discuss that uh how we have been doing it for multiple customers in subsequent slides.

### Governance.AI with Kong

**11:21** · Let's go to the next. So what we have done is we have collaborated with Kong to build something that we called it called as governance.AI I'll not talk about the tools right now but what we want to do is govern once scale and optimize right and then if there are any changes behind the scene then we don't have to change the entire architecture or you know entire framework. So let me explain you in detail that you know what is it.

**11:55** · So we talked about slide number three where every because there's a delay in you know uh adoption of AI adoption of uh uh deployment of AI people have started working and using different models and they they started creating their own controls uh project wise.

**12:13** · So what we'll do in this case is we'll make sure that you know first controls are created every organization that want to be successful in the AI world first what

### Control plane priorities

**12:29** · you need to do is you know you have to make sure that you know you have a right control panel so that's the first the governance has to be very solid the authorization that we are doing the controls that we have the PII you know standards that you know you want to follow or let's take an example if some some some particular uh API or you know MCP is calling HIPPO standard for example, right?

**12:51** · So make sure that you know everything is concised in our one layer which is nothing but governance and that layer sits in front of your API layer where you already had you know your API polic policy so on and so forth right.

**13:06** · Then the second thing that is very important okay as part of control plane is you know what is what will be your spent per model per project if you don't know your spend you cannot plan it and then if you don't plan it then finance will cap it so if I'm executing three projects in one of one of the lobs you know I should know that you know one particular project will need let's say you know $2,000 worth of token to get the right result so on and so forth Right?

**13:37** · It might be 10 20% here and there but ultimately what we need to do is you know we have to make sure that you we plan and then if you want to scale then ultimately you'll scale right because you have tools like Kong okay which which will allow you to scale the last thing is change without rebuilding.

**13:54** · So what happens is you know if you have a control plane that has all your controls that has all your validations done at the AI layer right you have your spend sorted saying that you know any project that comes in this particular pattern okay this is what they spend then the third thing is of course you know the LLM adoption and the rout routing that you have somebody's using open AI somebody will might use you know copilot I mean I'll just give an example in integration space we write prompts for migrating with due respect

**14:26** · mulesoft to springboard just to give an example right or let's say apoge to kong so what happens you know we have we have a curated prompts my prompt runs fantastically well in cloud code okay gives right results now if somebody has co-pilot right and I want to test it on

**14:45** · copilot I realize that you know c-ilot gives better result than cloud code so what I want to do I might use cloud code at some customer I'll use I'll use a co-pilot at some customer right but mind you if tomorrow some open LLM comes right and it gives you the right result at the lower cost I want to change it so

**15:05** · that you can do without changing your framework because the AI framework is set that that LLM that you'll have okay will go through your same policies right same cost that we have okay as part of this particular framework so let me know if you have any questions but you know 1 2 3 are the steps. First, we have to make sure that you know we have a solid governance, solid control, okay, on policies, external APIs, you know, MCPS, you know, we have we should have a kill button, right? If my uh agent has gone rogue, so that's the first thing.

**15:37** · The second, right, we have the policy set that okay, this is the spend model 10 20% here and there, right? And then if you want to scale, then how we'll scale? Of course, you know, we're going to scale because, you know, we'll have less human and more more agents. Of course, there will be human in the loop, but you know, we'll scale. So, these are the three points that, you know, I wanted to bring it.

**15:58** · And then if you go to the next slide, right? This is what we have built. So, we have governor.ai as part of our offering.

### Governor.AI architecture

**16:10** · We have our own in-house development kit that is called as Genai hub where we have been building agents. We have been you know doing you know routing from like 2 years or 3 years right it has matured.

**16:26** · What we have done is we have put con as the control panel as the you know your uh uh authentication prompt governance PII guardrail mechanism in

**16:45** · front of that and we'll show you a demo that how we have been doing it for multiple customers with this I would like to invite my chief architect Satish Pagare to take it over and talk more about it and uh go for the demo So what is uh the governor.ai AI as part of the offering from persistent. It is a end to end jihub studio that we had built in the past. Uh as Rakkesh mentioned almost 3 years we've been building it.

### GenAI Hub overview

**17:13** · The product is fairly matured now but we started with a opensource totally open-source technology. So we started with of course the langraph the lang chains of the world and as part of the security or trust layer we uh evaluated quite a few open source project because we wanted to stay on the open source. So and finally we chose Elite LLM as the trust layer and the security layer.

**17:34** · Eventually we we figured out that there are a lot of really good uh players in the agentic uh AI gateway space and we internally we evaluated multiple of these uh open-source as well as uh the the vendor or the licensed gateways and we we did a kind of a fair comparison at a very technological level and finalized that Kong suits uh the fits the bill very well for us and that's where we we

**18:04** · partnered with Kong And then we replaced uh the trust layer that we had the security level layer that we had with Kong which is essentially going to provide all these policy boundaries the apps a I mean you've been hearing a lot of the new features around uh Kong and in fact in today afternoon's session there was a very wonderful uh discussion around uh the YAML based or the manifest based CI/CD using the agents.

**18:28** · Now I mean the point I'm talking trying to make here is uh Kong is doing quite innovative and quite aggressive uh uh very aggressive on their innovation front and that is why we have we have the trust layer or the security security layer as Kong I guess I'll just uh jump into the demo right away but before All right.

**19:05** · Okay. There is no audio here.

**19:22** · It's like a playground \[music\] for persistent. So we have the playground built in as part of our Chennai Hub Studio platform. \[music\] You can do all your chats. It has a rag builtin. You can talk with your \[music\] uh documents or images or your Excel reports etc.

**19:43** · And \[music\] then I mean I we'll uh do some demo also but this is just a recording right now. And then this is the Kong control plane \[music\] and the connect uh the request uh observity uh dashboard essentially. Okay. So let's quickly go onto the demo part.

**20:08** · Yeah.

### Demo walkthrough

**20:16** · So this is this is how it looks like the offering that we have uh which is the genihub studio under the hood it is the Kong AI gateway so we can host multiple these uh such agents or your application or uh you know the first class agentic applications on top of this the jihub.persistent.com persistent.com. So within your organization you can have various agentic workflows or agentic applications that you can develop using this studio and they will be available as a marketplace. So this is the marketplace that we have.

**20:47** · I mean we we have multiple uh customers who are actually running this in production. Uh so you get the the marketplace you can onboard your agents. So let's uh try one of the application that I have here. So this is one of our MCP accelerator. Of course this is you know I mean it is generated using maybe I I use Kimmy for this.

**21:20** · Okay. So I I did something. So this application is running and then let's go here.

**21:27** · So this is my gateway. This is the uh con connect uh and you could see my consumption everything I mean nothing new here I guess everybody understand what I'm talking about here and you have the observated dashboard here you can see all the MCPA calls all the uh tool calling all the agent call uh uh interaction that is happening and everything as Rakkesh already talked about.

**21:49** · So the a single control plane gen studio is the studio and the trust layer is within below which is securing all your o the the arbback the fine grain controls across all the agentic workflows that are managed by Kong because Kong we feel Kong is the good good fit over there. Yeah. So this is the JAB studio built by persistent and secured by Kong. And with that I will hand it over to Rakkesh.

**22:22** · Thank you so much Satish. Right. So u thank you Satish that was a good demo and what we are doing is you know we are doing it for multiple customers you know uh we can connect oneonone and I can share more information about you leading us financial institutes. They're creating AI agents and MCP is using our tool and you know we are making sure now that it is secured by Kong AI gateway.

**22:44** · Global digital asset intelligent firm you know doing the same thing and then national digital transformation authority you know has started doing the exactly same but I want to give you one example okay that is very very relevant. One of the largest healthcare provider called us couple of weeks back and they told us that they have lot of vendors and they want to mcpify their APIs. So take an example service now Salesforce just to give some example right.

### Customer examples

**23:16** · So the APIs that they have what we need to do is you know we need to make sure that we have a right context built for that. So what we have done is you know we have our own 3C framework and we have built the control panel. Now what we need to do is you know we have to contextualize those APIs and create the MCPS.

### Healthcare MCP use case

**23:41** · So the first thing that I'm talking about is 30 to 50% gain that we have is because we are not building controls project by project. We build the control for that particular healthcare provider for that particular LOB.

**23:58** · So what happens if there are 200 projects running which has let's say you know 500 agents and 10 MCP servers which is you know categorized as lobs is governed by one particular gateway that we have so that's the reason you know we have saved time okay the control that we governed weeks to days so what happened the LMS that they were using were not that efficient

**24:27** · and what Satish mentioned that you know We came up with a new LLM and if we used to change the LLMs using the old days it used to take like a quarter because you know we wanted to test it in a right way. What we did you know with our implementation it got converted into a sprint and that sprint was 2 weeks.

**24:46** · So that is just to give you an example that you know how fast it is right and confidence to scale because there is a kong ai gateway already present and if you want to create more more agents using the same guardrails using the same authentication right so we were able to uh make sure that the I mean 10 to 25% is little this you know we were able to do it by 30%.

**25:09** · And how we have done that right so when customer calls so what we do is you know there is a 90-day program that we have so 0 to 30 we understand their estate we understood what kind of APIs that they have what kind of context we need to create we categorize those into lobs and we made sure that okay we create the MCPS and we govern them in a right way.

### 90-day program

**25:33** · I know we are uh uh um over \[clears throat\] the hour but I just want to give one punch line that you should understand is build with persistent and govern with Kong the 3C framework that you have if you go to persistent site or you know if you follow persistent you'll find it everywhere. Thank you so much for attending. If you have any questions you know happy to take oneonone. Thank you.