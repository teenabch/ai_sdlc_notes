Well, that's a relief.

You decided to come back.

You weren't put off by me spending an entire day talking about the industry

changing and job confusion.

You've decided, I'll stick at this.

I'll give it one more day.

Well, you've picked a great day.

You've picked the coding agents crash course day.

Let's get started.

Now, in my other courses, I like to start each day with a quick recap,

take stock of where we are.

But because this course is very short and sharp, we're not going to do that.

I'm just going to put up the 10 objectives I covered yesterday

and just benchmark ourselves against those 10.

And as yesterday was about setting the scene,

I'm just going to put a partial tick in the first and last boxes here.

We covered the role of humans in this new world with coding agents.

We're responsible for the intent, judgment, taste,

and being accountable for the deliverable.

And in that last box,

you've started to get a sense for the AI-native engineer following an AI SDLC

and what that might entail.

And maybe you've started on your homework assignment to read through

that rather long document from Anthropic.

So what do I have in store for you today?

Well, look, people that are taking this course might come

from a very wide variety of backgrounds.

And my goal for today, for week one, day two,

is to get everyone to the same level so that if you aren't as experienced

with this field, I'm going to give you this crash course.

And if you are,

you just zip through this and make sure that everything makes sense and

that you're ready to go.

That's the objective for today.

So I'm going to cover this in three parts.

The first part is going to cover the basics of LLMs and agents.

And I do imagine that like 80% of you know this already.

So you will be able to just zoom through that.

The second part is about coding agents.

And the third part is finishing off the crash course

and getting everything set up and ready to go.

And look, I'm very aware that many of you know this stuff already, and if you do,

this could be quite boring, and my suggestion, my request, my plea,

is that you speed me up.

Find the control and speed me up.

I'm not going to tell anyone if you don't.

Put it on 2x, if Udemy even has a 2x.

Maybe 1.5x might be more realistic.

Whatever works for you.

Speed me up.

Zoom through the rest of this, and anytime I'm prattling on too much, like right now,

you can just speed me up, of course.

For the others, you should have me on 1x if you're new to this.

And if it becomes a bit too much, remember, there is the other course.

There's the AI Coder course that might give you more of the foundations.

And without further ado, let's dive into part one,

which is all about LLMs and agents,

starting with this very simple question of what exactly is an LLM?

Now everyone has a different answer to this question.

What is an LLM?

And my answer might surprise you, because actually,

I don't get into the nitty-gritty of a deep neural network,

the transformer architecture, because I think that's something of a red herring.

When people ask, what's an LLM, what they're really thinking of is, look,

I just used ChatGPT, and it's just amazing.

How is it doing that?

And so I like to explain that something like ChatGPT is in fact a number

of different technologies built on top of each other.

And I would describe it as three different layers of technology.

And the first layer, the bottom layer, is of course the LLM itself,

the large language model.

And this, yes, it is a deep neural network, and yes,

it follows the transformer architecture, typically.

But basically, it's just really good predictive text.

It's a statistical program that has been trained of tons and tons of data,

trillions of pieces of data from the internet and all over the place.

And it's found patterns in that data.

And when it's then given a new input that it's not seen before,

it predicts what is most likely to come next.

And it predicts that based on patterns it's found in all

of the training data that it's seen in the past.

And these LLMs are particularly good at something called generalizing.

Generalizing, that is the goal of data science,

to build models like this that can generalize.

Generalize means that it's able to give good answers,

not only on data that already had in its training data, but also on new examples,

new inputs that it's never seen before.

It's able to spot these patterns in the training data,

such that it does well on completely new examples, too.

And there are a number of different ways you could think

of building a model like this.

One of them, which is probably what phones do when you do predictive text,

just looks at counts of words.

If you've used the same few words in a row a lot,

and then you've always followed it with another word,

then maybe that's the most likely next word.

That would be a very simple model.

The LLM is this deep neural network with the transformer architecture.

It's more sophisticated, but it's basically the same kind of thing,

a statistical pattern matching predictor.

And built on top of the LLM is this second layer that I call the software.

It's the code written by people like you and me that repeatedly calls an LLM

and uses that output for some kind of a business purpose.

It's what we would call LLM inference, operating the LLM.

And finally, using that software, there is a third layer,

which I'm just calling the products here.

These are end-user applications that use the software that uses the LLM.

And then you'll be familiar, I'm sure, with this,

but just to fill in some boxes here, within the large language model box,

we could give examples like GPT, GPT-6.1 is the latest for me, GPT from OpenAI,

Claude from Anthropic,

where we have Opus 5.5 and Fable 5.1 are the latest ones for me, and then Gemini,

the latest is Gemini Carbon, that for me came out today,

and so that is the latest one.

It's not yet openly available for everyone,

but it's a strong model out today, Gemini 4 Carbon.

And the crazy thing about this industry is that probably for you, Gemini 4 Carbon,

it's like ancient history.

It's a relic. For me, it's brand new today, and I'm super excited.

And I'm sorry if it's months old for you.

Maybe you have something even better.

Maybe you're already on Gemini 14.

I don't know, but I'm excited about Carbon.

Alright, so what are examples of the software layer?

Well, this is things like the OpenAI platform and the OpenAI API,

where people like you and me can write code that calls OpenAI.

AWS has Bedrock, which is their inference provider, and then there's OpenRouter,

which actually doesn't run inference itself,

it routes to other people that run inference for it,

but it gives you that API.

And then in that third level,

you have ChatGPT and other chat products like claude.ai.

You have Claude Code and Copilot and Codex and Cursor.

And then you have other end-user products.

Atlassian has Atlassian Rovo.

Duolingo has Duolingo Premium.

There are a lot of products built on top of software, built on top of LLMs.

But I expect you knew all this already, so why have I taken your precious time,

even if you have me sped up,

two minutes of your time to tell you what you already know?

I just want to make the point that a lot of people,

when they're explaining what LLMs are, maybe to their business people,

they focus on that orange box.

Most explanations focus on that layer, but actually,

a lot of what makes products like ChatGPT and Claude Code as powerful as they are,

is more about what's going on in these layers.

And we need to focus some of the explanation on those layers as well,

in order that everyone has a good mental model about what's actually going on.

And to really make this concrete, I like to explain the six different steps,

the six tricks that get you from an LLM like GPT into a product like ChatGPT.

And the first trick is called autoregression.

And you probably know this one well.

Sometimes people call it the inner loop.

It's the fact that an LLM only actually takes an input

and predicts what will come next, the very next token to follow this input.

If it's what's the capital of France, then what it might say is the,

because it might be wanting to think the capital of France is.

The might be the most likely next token.

And of course, what it actually does is it doesn't predict the word the, the,

it gives a probability for every possible next token.

The word the gets probability.

So does the word bananas.

But hopefully the word the gets a higher probability than the word bananas.

And typically you pick the highest probability word or you sample

from some of the top words.

And then you call the LLM a second time.

And now you call it with the whole input.

What's the capital of France?

And with the first word it predicted, the.

And now you run it again to predict the next token.

And you repeat and repeat and repeat.

And as a result, it spews out this answer.

The capital of France is Paris.

And you see that familiar typewriter animation that you see in ChatGPT

when it appears to be typing out the answer to you,

because it's generating its prediction token by token.

And the second trick is called Chat or Instruct.

This was OpenAI's big invention that paved the way for the ChatGPT release

in November 2022.

Before this trick,

LLMs just used to predict what is most likely to come next after some input.

So if you said, what's the capital of France?

It might come up with, this is a good but simple question.

Or something like that.

Just something that's plausibly going to come after that.

What OpenAI did was they decided to train an LLM some more

with information structured in a particular way.

A kind of question, answer, question, answer.

And it's typically written as user assistant, user assistant.

And by training a lot that way,

they got it into a mode where it could be asked a question

and it would typically provide the answer.

It could chat.

And of course, as the pros know,

this went hand in hand with a new kind of post-training technique called RLHF,

Reinforcement Learning from Human Feedback.

And that was also the big innovation that paved the way for ChatGPT.

And then the next technique is this really surprising technique called reasoning,

which is kind of hard to fathom.

It's so simple, but the results are so surprising.

It turned out in the early days when we were prompting ChatGPT

to get good answers,

people discovered that if at the end

of your prompt you put please think step by step,

so that the most likely next tokens will be some kind

of a thought process first and then the answer, you tended to get better answers.

You tended to get better predictions just as a side effect

of having it first generate some text to describe how it was going

to solve the problem.

And so people have this brainwave

of maybe we could train a model a little bit more so that it always does this.

So that it before it generates its answer,

it also generates some tokens to describe how it's going to come up with the answer.

It's reasoning or it's thinking.

And just as a side effect of doing that, you end up getting better outcomes.

And I have a big rant about why that's so surprising,

but it works that way and you can experiment yourself.

And in my core track, we go through some exercises to really see it in action.

And again, the pros know that this goes hand in hand

with another advanced technique called RLVR.

And RLVR, reinforcement learning with verifiable rewards,

that's something which is really considered to be one

of the breakthrough techniques that have allowed coding agents

to get as strong as they are.

And the fourth technique that turns an LLM into a product

is what I call the illusion of memory.

Most people know this, but everyone forgets it from time to time.

It's so easy to forget this.

Every time you call an LLM, you give it an input,

and it generates the most likely next token,

or the probability distribution of next tokens, it is completely stateless.

It's receiving that input.

It doesn't have any memory of previous times it was called,

apart from the cache that we'll get to later,

but that's more of a performance optimization.

But other than that, every input is like a fresh input.

It has no knowledge.

If you say, hi, my name is Ed, and you say, what's my name?

As two different calls to an LLM, it's just gonna say, I don't know.

I don't know how to respond to this.

And of course the simple trick is that you don't just call an LLM

with what's my name at the end of it.

You always call an LLM and pass in as the input the entire conversation so far.

The input is like, user, my name is Ed.

Assistant, hi Ed. User, what's my name?

And it's predicting the most likely tokens to follow that.

And so that's why it says, you just told me your name's Ed,

because that's most likely to follow this input with the whole conversation so far.

And that's what we call the illusion of memory.

And that's why ChatGPT appears to be able to hold a conversation,

to refer back to what it just said, to even know who you are.

It's because it gets the whole conversation every time it's called.

And perhaps you're saying, hang on, that's not true.

I can have a conversation with ChatGPT and it remembers something

that we were talking about the other day.

And that's, of course, because of another trick.

That's because every time you call an LLM, in addition to the conversation history,

you can pass in some extra context.

You can put in some information,

like something relevant from prior conversations

that might be helpful as the LLM considers the most likely tokens

to follow this particular input.

So that trick is about putting relevant context into the input.

And it's also the trick that sits behind the RAG technique that's so popular.

And the sixth one is the one that sounds quite mysterious.

Tools. This is the idea that an LLM is designed to generate tokens,

but you can have it do other things too.

You can equip it with the ability to search the internet or read

and write files on your computer.

And that sounds super weird.

And how exactly does that work if it's predicting probabilities

and now it's suddenly connecting to the internet?

And of course, as you probably know, it has a very mundane,

simple explanation that we will get to shortly.

And now that you've got that super clear, let me go through some quick definitions.

We've already spoken about a token.

A token is a fragment of text.

It's usually a few characters.

It might be a word. It might be two words.

It's just a way to break up text in a way that turns out to be really efficient

with LLMs.

And on average, if you have a thousand tokens,

that's about 750 words of normal English.

That's how they map usually.

Then there's input tokens, also known as the input context.

So this is just the name of all of the information that's

in the input that's passed to the LLM to which it is predicting what

is most likely to come next.

And there's various components to this input,

and many of them we've discussed already.

So, for example, the input includes the conversation history so far.

The user saying, hi, my name's Ed.

Assistant saying, hi, Ed.

It also contains something called the system prompt.

The system prompt, also known as the instructions,

is just setting the scene for the LLM.

Telling the LLM its role and what style it should follow and things like that.

So, ChatGPT probably has a system prompt that says, you are ChatGPT.

You help the user. You're a friendly assistant.

And Claude Code has something that says,

you are a coding agent that writes great software.

And the user prompt is the actual message that the LLM is responding to,

which is something like, what's my name?

To which it will respond, you just told me, your name's Ed.

And then relevant context would be any extra information

that might enable the LLM to generate tokens consistent with, for example,

a prior conversation.

And as I'm sure many of you know,

the system prompt might include things like tool definitions

and structured output schema.

And then the output tokens is what we call the result of generating all this content.

It's the result of running this inner loop of repeatedly calling the LLM

and token by token generating the output.

Those become the output tokens.

And of course the pros will know

that there's also something called the reasoning tokens or thinking tokens,

which are the output tokens that

are generated while the model thinks through how it will respond.

Sometimes they're just treated as output tokens,

sometimes they're quoted separately as thinking tokens.

And finally, the context window is a constraint.

A given LLM is only able to support a maximum size of input.

And that maximum size needs to include all of the input tokens and also all

of the output tokens.

Because remember, it generates them one by one and they get passed in again

and again. So it needs to be able to fit all of that

in this constraint within this context window.

And so that's something that people using coding agents are very aware of.

How much are we filling up that context window?

And when you're looking at the costs of these models,

they're typically quoted in terms of the cost per million input tokens

and per million output tokens.

And often that output includes the reasoning or thinking tokens as well.

Something to watch out for.

So that's how the prices are quoted.

And for the smaller models,

it adds up to be pretty cheap for an individual API call.

But it can build up if you're making many API calls,

which of course we do with coding agents.

Now, if you make two calls to an LLM,

and the beginnings of both of your inputs are the same, the first, let's say,

200 tokens are the same for both of your requests, then typically,

the LLM provider, the company like OpenAI, can save some money,

they can be efficient by caching some of the calculations they had to do with

that first request and reusing them in the second request,

and that's known as prompt caching.

And because of this,

many of the LLM providers will charge you less if they're able to take advantage

of prompt caching.

So you'll see they'll have two different prices,

a price per input token and a price per cached input token, a much lower price.

And often if you're building an app like a chatbot,

this doesn't make a huge amount of difference,

particularly as you're not always calling it that often and

because the inputs aren't that long and aren't that similar.

But in the case of coding agents,

you are often repeatedly calling the LLM again and again

with very significant inputs,

which do have a lot of the same content every single time.

So coding agents take enormous benefit of prompt caching.

Now, many of us using coding agents, certainly me and probably you,

are using a subscription plan.

Subscription plan is like having a gym membership.

You pay a monthly amount and you get benefit from the fact that there

are some other people paying the monthly amount that aren't using the gym.

And that's why it's a pretty good deal if you are using the gym.

And we're going to use the gym.

But unlike a gym membership, you don't get unlimited use.

These subscription plans come with a quota, a usage quota.

When you make repeated calls to the AI, you're not spending more money,

but you are consuming your quota.

And typically these quotas reset periodically.

You get some quota for every four hours, some every day,

some every week in the case of Anthropic.

And so you get used to sometimes having to sit around

and wait until you have more quota.

Or alternatively, if you feel impatient,

there's usually the option to spend against the API instead of waiting

for your quota to reset.

And a question I get all the time, and you probably do too, is which is the best LLM?

And of course, the right answer is there's no such thing as the best LLM.

There's the right LLM for the task at hand.

You should pick the one that suits your requirements.

And it's not just about the intelligence of a model for a task.

You also need to think about the speed and the cost.

And an absolutely amazing website that brings all this data together for you

is called Artificial Analysis at artificialanalysis.ai.

And you should bring it up now and see how yours compares to mine right now.

As I say, just today,

Gemini 4 Carbon was released and it is top

of the leaderboard as the most intelligent model on the planet.

But it's not yet available to everyone over the API, including me.

But maybe it's now available to you or maybe we're way beyond Gemini 4 Carbon.

And in second place for me is Claude Opus 5.5, followed by GPT-6 Astra.

You might have a different list.

And this diagram is the single most powerful diagram on all

of artificialanalysis.ai.

It shows you this scatterplot of models, where the y-axis is how smart are they,

higher is better, more intelligent.

The x-axis is how much do they cost on a logarithmic scale.

So basically, you're looking for models that are more to the left and further up,

because they are cheaper and smarter.

And a big caveat here is that this intelligence on the y-axis,

this is a blended metric that Artificial Analysis has come up with based

on a number of different tests.

And so it's just their view.

To be sure about the right model for your business task,

you need to test the model against your business task.

Never trust benchmarks too much, they can be gamed.

And also it's a blended number anyway.

But putting that caveat to one side,

the most important information on this chart is that dotted line,

sometimes called the Pareto line or the Pareto front.

It's showing you for any particular budget you might have,

what is the best model you could choose if the intelligence index,

this blended metric, is good enough for what you want to do.

But the shocking news for me today that I just learned a few moments ago

that you see right here is that for a long time,

Anthropic has dominated the top side, the top right of the Pareto front.

But it's just been dethroned.

The new Gemini 4 Carbon is slightly cheaper

and slightly smarter than Claude Opus 5.5,

and so it is the new entrant on the Pareto front.

But the action on you right now is to bring up artificialanalysis.ai,

find this chart, it's buried a few charts down, but you'll find it,

and then see who is dominating the Pareto line, who is on the top right of it.

My bet is that Anthropic will have taken it back by the time you see it,

but who knows, you should go and check it out right now.

All right, we've almost wrapped up this scene-setting part.

We're just going to finish it off with AI agents.

What are they?

For a long time,

there was a meme going around about an AI agent could be whatever you wanted it

to be. Sam Altman and OpenAI used to describe it as AI systems

that can do work for you independently.

But it's a bit of a hand-wavy definition.

It's quite intangible.

We sort of know what it's getting at, but it doesn't feel concrete.

And then in early 2025, Hugging Face, Anthropic, some others,

came up with a tighter definition.

Agents are AI systems where an LLM controls the workflow.

So if you're looking to do three things,

then if you write Python code that says do A, do B, do C, then that is not an agent.

But if you prompt an LLM and say, hey, you can do three things, A, B, and C,

which do you want to do?

And it replies and says, I want to do C, then that is an agent.

That is an LLM controlling the workflow,

deciding in which order to do different things.

But for technical people, this is still a bit too vague.

And a tighter definition came about later in 2025.

And it's the definition that everyone uses these days.

And that definition is as follows.

An agent is an LLM with tools in a loop to achieve a goal.

It's an LLM with tools in a loop to achieve a goal.

And when you think of something like Claude Code,

you can really appreciate that Claude Code is where you have an LLM.

It's clearly got tools that can do things like read the internet and read

and write code. It's in a loop.

It's going again and again and again and it has a goal.

And that's what makes it an agent.

So before we go further, let me just fully demystify what is this idea of a tool,

and I fully appreciate that 80% of you know this only too well,

but for the others, I need to do this reveal.

The first time you encounter tool calling, it seems almost magical.

You've got a user, they are able to call the software that you're running,

it's able to call an LLM, and that LLM,

which was designed to predict the next tokens,

has been expanded in what it can do.

Not only can it predict the next tokens,

but also it can now do things like search the internet, query a database,

even run some Python code.

It can do all of that in addition to generating tokens.

But of course, it's not actually magical at all.

Like many things with LLMs, it's more of a conjuring trick.

This is what actually happens in practice, and it's rather more mundane.

The software prompts an LLM, and in that input, it puts something like,

if you would like me to retrieve a web page for you, reply with the web address,

with the URL.

And the LLM just generates tokens, and those tokens might be a URL,

in which case the software will retrieve that web page and call the LLM again

with the contents of the web page.

It's not the LLM connecting to the internet, it's the software.

An LLM just predicts the most likely next tokens.

And I'd like to say to people, if you don't believe me,

you can try this for yourself.

Bring up ChatGPT and put in a prompt like this.

Something like, you have three special abilities.

They're called A, B, and C.

If you want to use one of your abilities, say, like,

use A if you want to use ability A.

Now, please use all three abilities.

And it replies right there.

Use A, use B, use C.

And that is tool calling.

So going back to that definition of an agent as an LLM with tools in a loop

to achieve a goal. This picture is what it feels like.

I put the word harness under software,

because harness is the new trendy word that people are using

to describe the software that's driving the LLM in this way, like Claude Code.

And it very much feels like this when you're using Claude Code.

That's how it feels, but it's not what's going on.

As well you know, this is what's really going on.

We've got some software, it's repeatedly calling an LLM,

and based on the response from the LLM,

it may or may not be repeatedly doing things like searching the web,

running code, querying a database, and then calling the LLM again.

This is the agent loop, this is what an AI agent is,

and this is what an agent harness is.

It's the software that repeatedly calls LLMs and tools.

And so to bring everything together that we've covered so far one more time,

what is the definition of an AI agent?

If you could say it out loud with me.

I got someone on my FDE course that told me in the chat that I've said this

so many times that he now dreams it overnight.

But hopefully I don't make you dream it, but you can at least say it for me now.

An agent is where you have an LLM with tools in a loop to achieve a goal.

It's an LLM with tools in a loop to achieve a goal.

And another way to say the same thing, which is very fashionable these days,

is that an agent is an LLM in a harness.

An LLM plus a harness.

The harness is everything around the LLM that allows it to achieve its goal.

In other words, this is the harness.

It's the tools, the loop, the goal, all controlled by that software box.

That's the harness that the LLM is in.

And so if that's an agent, then what is a coding agent?

Well, a coding agent is just an agent that's optimized for writing software.

And so a coding agent, it's the same thing.

It's an LLM with tools in a loop to achieve a goal.

Or you could say that a coding agent is an LLM in a harness, but in particular,

it's a harness optimized for writing code.

So you might call it a coding agent harness.

And it is, of course, the tools, the loop,

and achieving a goal designed for writing software.

That is a coding agent harness.

Okay, that's a wrap on part one.

We're all on the same page about LLMs, agents, and coding agents.

I just want to finish with one observation.

That is that with agents, there are in fact two different loops going on.

There's an inner loop and an outer loop.

The outer loop is the agent loop that we've just discussed.

It's this calling an LLM repeatedly with tools to achieve a goal.

The inner loop is that every time we call the LLM,

there's this autoregression thing happening.

It doesn't just generate all of its output in one shot,

but rather it's called repeatedly for every single output token.

That inner loop is happening inside the bigger outer loop for each

of the different tool calls.

So it's worth keeping that in mind to make sure you really understand what's going

on when you use a coding agent.

So now it's time for part two, the coding agents.

And I've hopefully convinced you at this point that a coding agent is an LLM

in a harness.

So when you're going about picking which coding agent to use,

there are two decisions to be made.

There's which harness do you use and what LLM is going to be in that harness.

And some of the harnesses are designed and optimized to be used

with a particular family of LLMs, and some of them are agnostic to which LLM you use.

And so we'll be looking at all of the harnesses I'm listing there.

Claude Code, of course, designed for the Anthropic Claude models,

Codex for the OpenAI models, GitHub Copilot supports many different LLMs,

Cursor, first and foremost are its models,

which are the Grok models now that it's owned by SpaceX,

but also you can use it with other models too.

And then OpenCode and Pi are the open source frontrunners,

and they can be used with almost any model too.

And on the right, I've got some of the latest LLMs for me,

but you probably have even better models now.

I have Claude Opus 5.5, you might have something better, GPT-6 Astra.

Now I put Gemini 4 Argon there,

and you know that Gemini 4 Carbon has just been released for me,

but it's not yet available, not on its API and not even in Antigravity.

So I'm not counting it on my slide.

There's Grok 4.7, there's Kimi K3.1 for me,

and Qwen3.8-Max from Alibaba Cloud.

These are all really strong models.

And I do want to make one quick final point about terminology,

which is that usually now when you say the agent harness,

you are referring to the Claude Code, the harness.

But this word is a bit overloaded.

Sometimes people can use that word to mean the combination of the harness

and the LLM that you've picked.

And also often when you're talking about harness engineering,

you talk about not just the harness you choose, but also how you configure it.

The decisions you make about things like permissions and sandboxes

and the different tools that you pick.

That is the broader use of the name harness.

Not just the coding agent harness you choose, but also how you set it up.

And indeed, day four is going to be all about harness engineering,

which is this new practice of configuring your harness

for the best possible outcomes.

Now this is confusing, but coding agents come in four different flavors,

four different ways that you might interact with them.

And here they are.

Some of them come in the form of a desktop application that you install and launch,

and then you talk to the agent in the desktop app to build your product.

Some of them come as an IDE, as a code editor,

an interactive development environment,

where you can come in and see the different files in your project

and also interact with a coding agent.

And some of them you can bring up a web browser and connect

to the agent remotely running in the cloud and you can chat

with it through a browser.

And then finally,

some of them you can chat with directly in a terminal using something called the CLI,

a command line interface.

And to give the classic examples of these, well, of course,

the first one really was GitHub Copilot.

There was an extension to VS Code, so it was an IDE.

It was a clear example.

For desktop apps, I guess Cursor would come to mind.

But perhaps most famously was this idea of the terminal, the CLI,

in the form of Claude Code.

But to show you where we stand now,

basically all of the main players offer a different surface,

a different product in each of these different types,

each of these different modes.

Claude Code, while it started out as the terminal, the CLI, the first terminal,

it's now available in all of these other forms as well.

And GitHub Copilot is too, and so is Codex, and so is Cursor.

For the open source platforms, OpenCode basically does it too.

And the odd one out is Pi, which is a bit of a fan favorite.

Pi is this very lightweight,

easygoing platform that tries to stay out of the way, unopinionated and light,

and it comes only in a terminal CLI form.

And it's worth saying that the terminal seems like an unusual success story.

It's strange that it's taken off in the way that it has and that

so many people are comfortable with this very basic user interface.

There's a throwback to the kind of 1980s.

At least it feels that way sometimes.

And of course, it's completely intentional.

This retro-style user interface just feels great to use.

It was originally a side project from an Anthropic superstar engineer,

Boris Cherny, and he built Claude Code, and it just took off.

People love it because it's a really great agent harness, the model is really strong,

and the user interface is productive and satisfying.

The simplicity of the terminal,

without needing to move your mouse around and drag and drop and click buttons

and menus, you just fire commands into the terminal and off goes Claude.

It's great to use.

And so all the other vendors were somewhat surprised by the success,

but then decided to follow suit.

And so everyone now offers a similar CLI experience.

And I'm a total sucker for these terminal UIs, these CLI experiences.

So that's what I'm going to use.

I'm going to use Claude Code and a terminal for this course.

But you should use whatever you have access to.

Some enterprises haven't enabled the CLI for GitHub Copilot,

so you might have to use it through the screens.

But it's much the same functionality.

You just don't get that retro UI.

And it's hard to understate the shocking rise in intelligence and capability

of these coding agents over the course of 2024 to 2025 to 2026.

It all started with GitHub Copilot in 2024.

We had Claude Code that really hit mainstream in early 2025.

Codex later in 2025.

And Cursor was also early in 2024.

With Cursor, of course, now owned by

Mr. Musk and SpaceX.

And it's been a very strange time

to be a software engineer during these three years.

It's been a roller coaster, to say the least.

In 2024, there was so much hype and promise,

but the reality did not live up to it.

While companies were pitching 10x developer productivity improvements

in 2024, people that were using them were finding a very different story.

Hallucinations, making API calls that don't exist, and endlessly apologizing.

And this difference between the hype and the reality caused a huge amount

of frustration in the engineering community.

Some people lost confidence with LLMs to write code,

and it's been hard to win that trust back.

But there was a point of inflection around November 2025,

around the time of the Claude Opus 4.5 release,

when suddenly these coding agents started to get really, really good.

It's a combination of stronger LLMs and better harnesses to run the LLMs.

And it's resulted in these coding agents being able to work

for several hours independently on a task and build out a large,

challenging project.

We've gone far beyond the kind of prototypes and demo apps of 2024

and early 2025.

Even as of today, the community is still divided.

There are some strong advocates, there are some naysayers.

As we'll see,

the reality is that these coding agents are really very strong for many tasks,

but there are still some tasks that they're not ready for,

and that there's very clearly a role for the human in this process, too,

and you can still have fun building software, working with coding agents,

as we will.

Now this course is about using any coding agent.

You can pick whatever coding agent you want to follow along,

but there's four different paths you could choose to take.

I personally use Claude Code, and I use the Terminal User Interface, the CLI,

and I do it within VS Code.

Within the IDE VS Code, that's where I can browse my files and look at the code,

but then I can open a terminal window and use Claude Code there.

And it's a really common approach, and I think it's the best of both worlds.

So it's what I recommend,

but it would set you back $20 a month if you don't already have a subscription,

and it's completely optional.

But if you have your own paid plan with one of the other providers,

then you should just use that.

This course will support all coding agents.

Use the one that you've got.

You'll find detailed instructions in the course repo.

And if you need extra instructions for your coding agent, just let me know.

And the third option is to use open source and go either very cheap

or maybe even free.

You could use OpenCode with OpenCode Zen for some free models

and some very cheap models.

You could use Pi with OpenRouter, again, free or cheap.

Now, there will be rate limits, particularly if you go free.

You need to have a lot of patience and go a step at a time, a little bit,

and then wait for your quota to reset.

You'd also have to be very patient in terms of getting bad results

and trying again until you get your prompts right and you get good results.

It's possible to work with very cheap or even free models.

You just need to have a lot of patience.

But actually, there's a better option if you don't want to spend anything.

There is a fourth option, and it is to live vicariously through me.

I don't just mean watch me.

What I'm going to do is, as I go along, as I run Claude Code,

I'm going to always check in all of my code to different branches in the repo

and give you instructions so you can catch up to where I am at each point.

So it's basically the same as if you ran Claude Code yourself.

You're seeing me typing in the command.

You could watch me doing it and then collect the results of that.

You're just taking my Claude Code run and taking the benefits of that.

It's a perfectly valid way to run through this course.

You're still going along there with me.

You're still taking the code at each point.

You're just not running Claude Code yourself.

You're relying on me to do that for you.

And as long as you spend time looking through the code,

seeing what happens at each point, then it's not cheating.

It's just a great way to save on tokens and save on time.

So feel free to go that fourth route if you would prefer.

Well, we've arrived at the part that's everyone's favorite part,

which is environment setup.

But I tell you, this time it's super easy and painless.

And for most of you, you're going to have all of this set up for you already.

And the first thing to do is to find the link to the repo in GitHub.

It's in the course resources.

You can also just go to it by going

to github.com slash ed-donner slash accountable.

This will come up.

You can scroll down and see some of the details of the repo,

see how you can get in touch with me and my LinkedIn or my YouTube or whatever.

But also you can find the setup instructions and that's

where we're going to go right now.

And they are so easy.

And the first step of the instructions is just to install VS Code

if you don't have it already, but I'm sure you do.

But if you don't, follow this link up, you'll get to the VS Code page,

and you can download it for the Mac or PC.

It should come up with the right platform for you by default.

Press on that and download and install and launch VS Code.

And the first time you launch VS Code, it should come up something like this.

And if it doesn't, you can press Ctrl Shift N on a PC,

or Command Shift N on a Mac, and then it should look like this.

And next, you're going to go to the View menu and choose Terminal.

View Terminal. It's also Control and a backtick symbol,

which is usually on the top left of your keyboard or the bottom left around there.

There we go. That's what I get if I do Control, backtick.

And you can move this up and down by dragging here.

And this is showing you a terminal.

And now type the command git, G-I-T, dash dash, version, like that.

And as you're a software engineer,

I imagine you have Git installed on your computer.

But some of you might not if you're coming into this relatively new,

in which case if you're on a Mac, it will automatically install Git.

If you're on a PC,

you should paste in this command that you'll find in the setup instructions,

a winget install, and that will then install Git for you right there.

Now, after you've installed Git,

you might need to quit VS Code and launch it again before git --version will work

for you. And in fact,

you might also need to press this plus button here to open a new terminal.

And you might even need to restart your computer.

So you might need to do any one of those things,

but for sure after you've done that,

you should find that git --version works just fine.

Next, to check that you have Node installed, do node --version.

And hopefully, like me, you'll find that you have Node version 26 point something.

And if you don't have Node at all, or if you want to have Node version 26, like me,

you will need to install it.

And so if you need to install Node on a PC, you run this command,

which is in the setup instructions, winget install, and then Node like that,

and it will install it for you.

And again, you might then need to quit and relaunch VS Code.

And on a Mac, you go to nodejs.org, which is linked in the setup instructions.

You press Get Node, you come to this page,

and then you choose to Get Node version 26, whatever is marked as LTS for macOS.

Use nvm with npm as it says there, it should be the default,

and then it gives you the instructions right here.

You just run these instructions in the terminal.

And then finally, uv --version will tell you if you have uv installed,

the Python package manager.

And if not, you just take that one line from the setup instructions for a Mac,

it's this line, and you run it to make sure that you've got uv installed.

And if you're on a PC, it will be this line right here,

straight from the setup instructions.

And when you've done all of that, you should be able to bring up a new terminal.

You might need to quit and relaunch VS Code,

but you should be able to do a git --version, and a node --version,

and a uv --version.

And now you are ready to manage code on your computer, to run JavaScript in Node,

and to run Python with the uv package manager.

The setup instructions are mostly done.

Now it's time to install the coding agent that you will use on this course

if you don't already have it installed.

And I've gone back to the setup instructions right here in GitHub,

linked in the resources.

And I'm now going to go to this other folder called coding_agents.

And if I open up this folder,

you'll see that there's a separate file here for each

of the different main coding agents.

Claude Code, Codex, Cursor, GitHub Copilot, OpenCode and Pi,

with step-by-step instructions to install them and sign in to their platforms.

So you should pick your poison,

pick whichever one you want and follow those instructions.

I'm going to follow the Claude Code ones right now.

And if you want to use a different coding agent that's not here,

then just message me and I will add in the instructions for you.

And I also want to mention

that these markdown files don't just contain the setup instructions

for your coding agent.

They also contain all of the details of the different features in

that coding agent and how it might differ from Claude Code

and what you might need to do instead at various points in the course.

So this should be very useful for you to keep to hand.

And do let me know if you have any problems with your coding agent,

if there's anything missing that I can add in.

But here are the instructions for installing Claude Code if you choose

to go the same route as me.

You go to claude.ai to sign up for a subscription plan.

The $20 a month plan, the Pro plan is great for this.

Then you install it, claude.com/claude-code has the one-liner,

or you can just take it straight from the setup instructions.

And then you can use the word claude to start it and /login to sign into it,

as we will in just a second.

The other agents, as I say,

you'll find the guides in the coding_agents folder in the repo.

All right, but before we try out Claude Code or any of the others,

I'd first like to clone the repo.

So I've gone back to the terminal in VS Code to do that.

We were looking a moment ago at the repo in GitHub, Accountable,

and now we're going to clone it,

which means we're going to take that repo and put it on our computers.

So first things first, I need to go to my home directory,

make that my current directory.

And I do that by going cd for change directory, and then a space,

and then a tilde, which is a hyphen that is curly.

It's normally on the top left or bottom left of your keyboard with the shift key.

To get that tilde, cd ~, and I'm now in my home directory.

And I can tell that by doing pwd, print working directory, and see where I am.

And if you're on a Mac, you'll see something like me,

like slash users slash ed, but not ed, unless your name's Ed.

If you're on a PC,

it will be c colon backslash users backslash and your username.

That's what you should have in your home directory.

Now, it's very common for developers to have a directory called projects

that you've created in the past.

If you have done that, you can do cd projects,

and you'll go into that directory.

And now, if I do pwd, you can see I'm in /Users/ed/projects.

Now, if you haven't got that directory, then when you try and do cd projects,

it will give you an error and say there's no such directory projects,

in which case you have to create one.

And you create one by doing mkdir, make a directory, projects.

And then when you do that, I won't do that because I've got one,

you will then have a projects directory and you can then do cd projects

to go into your projects directory.

And you know you've done this right when you do pwd,

you see something like slash users slash your username slash projects

or c colon backslash users backslash your username backslash projects.

Congratulations.

And now finally you run this command, git clone, and then this link, https,

github.com, slash ed-donner, slash accountable.

You do that while you're in users ed projects, and when you run it,

it will then clone that repo, it will put it in your local disk,

and you can now do cd accountable,

and you will find that you are the proud owner of an accountable directory,

and if you do ls to list its contents,

you'll see you have a bunch of directories,

including the course directory that contains that coding agent information.

And now that we've cloned this repo accountable,

it's time to open it in VS Code.

And I've got rid of my terminal by pressing Ctrl+backtick again

to get rid of it. And now I'm going to go to here to go to Open.

On a PC, this says Open Folder, but it's the same thing.

Press Open.

And you should be looking at a file dialog like this to select a file.

And you need to navigate your way around until you find your projects directory.

Your projects directory, which should be within your home directory.

So hopefully that's easy to find.

And when you've done that, there's one little fiddly thing you need to do.

You need to find Accountable,

which might be your only project or you might have lots like me.

You need to select it so that it's highlighted like this.

It is the selected item on this list.

And then you come down and on a Mac, this says Open.

On a PC, it says Open Folder.

And you press that.

And when you do that, lo and behold,

the Accountable project opens up and you know that you've done the right thing

when the word on the top left in this file browser here is the word Accountable.

That means you've come to the right place.

And more likely you might see a screen more like this, more blank.

You might have a Copilot window over here on the right,

in which case you can just exit out.

But you should see the file browser here with Accountable.

If you don't see Accountable there, then you've opened the wrong project.

Go back, close this down, open up a new window with File, New Window,

and go back to that Open screen and make sure that you select Accountable

and then press Open or Open Folder.

And this is what you should see.

And now we're going to start our coding agent in the Accountable project.

So in VS Code, open a terminal with Ctrl+backtick,

and then launch Claude by typing claude.

The first time it'll ask you if you trust this folder, you should say yes,

and we'll be inside Claude Code.

So here we are in Claude Code, and I can say something like, hi there.

I can just be chatty.

I type it out, I press enter, and Claude will think, and will spend a few tokens,

and it says, hi, I'm in the Accountable repo on main,

and the working tree's clean.

It's very much to business right away.

Okay, thank you, Claude.

So Claude's not feeling chatty, but nor are we.

We're not going to chat with it.

Instead, we're going to fire off a few commands.

And the way you do a command is you start with a slash, a slash like that,

a divided by sign. And when you do slash, you can then run a different command.

And in fact, it prompts you for the possible commands.

And so this is like a built-in help.

You can press the down button to skim through all the possible commands

with what they do explained to you.

This is a great way to find out immediately all the commands

that you can run.

And I'm going to show you that /model is a quick way to select which model,

which underlying LLM you want to use.

I'm on Opus 5.5, you could use a model like Sonnet,

that will work perfectly well and would give you a little bit more juice.

It would allow you to have less usage level for the same amount of work,

so that might be a smart choice.

But I'm going with Opus 5.5 for now.

And it's also telling me right there that I'm on extra high effort.

That's the amount of reasoning that it will do, the amount of thinking.

And I can change that by pressing the left and right button.

I can go between, you can see low to medium to high to extra high to max,

which you should only use for really hard tasks because it takes forever.

So I'm leaving it on extra high.

And then when I'm done, I'm going to press enter and we're done.

You can also use /effort to set that reasoning effort directly.

You can use /context to have a look at how much

of the context you're using up.

And we'll talk more about this later.

You'll see all the different things that could be used in your input context.

Everything that could go in here.

And we'll be covering things like MCP tools and memory and skills all

in good time.

And actually, on the topic of memory, if you're using Claude Code,

I'd like you to go to the memory option by doing /memory like this,

and take a look to see whether auto memory is set to true.

And if so, press up to get to auto memory,

and turn it off by pressing right or space.

And then when you're done, escape comes out of this,

and we've turned off auto memory.

It's better to have auto memory off, in my opinion.

Auto memory means that it automatically keeps track

of various things between your projects somewhere else,

and I find it kind of confusing,

and I don't want it to have leakage between different projects I work on.

I want to have complete control over the memory, so I turn auto memory off.

And a few other things.

If you're finding that you're starting to run out of room in your context,

then /compact will compact it and we'll talk more about that later.

If you want to see how you're doing against your usage budget,

you do /usage to see how you're doing.

And the current session is only just beginning.

The current week for me is 10% used up and I'm not using the Fable model

that has its own dial right here.

So this shows you how much you've used of your quota and is worth keeping an eye on.

And I'm also going to quickly show you some of the other coding agents

that I've installed.

You can just use the instructions if you wish.

And I'm just going to go into Codex by typing codex

because I've got it installed.

Up it comes. This is Codex.

You can see I'm using GPT-6 Astra xhigh.

If I wanted to change that as the underlying LLM that this harness is using,

I would type /model just as with Claude and I get something

that looks pretty similar.

And in case you haven't seen it before, this is what OpenCode looks like,

the open source coding agent.

And as usual, you can type a slash to see all the slash commands.

One of them is /connect, and /connect allows you to choose a model provider.

OpenCode itself offers you free and cheap models, their set of models.

They also have a subscription plan with OpenCode Go,

and you can connect to a provider like OpenAI.

And this is GitHub Copilot.

It also has a distinctive look and feel and a lot of similarities with the others.

And again, slash brings up the slash commands and /model.

I think it's actually /models for OpenCode,

but /model here is where you get to choose which model you're connected to

for the Copilot CLI.

But you should use whichever one you want, and instructions are in the repo.

And if you prefer, or if it's all your enterprise allows,

you don't need to use one of these terminal CLI-based coding agents.

Here in VS Code, if you click over here,

it opens up the Copilot chat that was probably already there when you opened it.

And if it's not here, you can install it using the instructions in the repo.

But here we are in Copilot,

and you can now chat with Copilot through this UI widget,

just as you can through the CLI.

But you get a menu option to choose the model you want to work with

and the reasoning level.

Menu options are very modern.

And you can just put your chat message in there.

And guess what?

If you prefer to use slash commands instead of these menus,

you can also just put a slash and then go through

and type your commands this way as well so you still have access to those kinds

of commands too.

And that's a wrap on part two of this monstrosity of a three-parter.

You're two-thirds of the way through.

We're almost done.

But come back to your coding agent of choice, whichever one it is,

whether it's Claude Code like me,

and just as your assignment for finishing off part two,

press the slash key for the slash commands and just scroll through them

and read up on them.

And if you want, try one out that sounds interesting,

that doesn't sound dangerous in any way.

Try one out, see what it does.

Get a sense of the different slash commands available to you.

And I will see you for part three.

Okay, you're on the home stretch.

In part one, we did a super fast tour of all things LLM and agents.

In part two,

we set up your environment and we covered the major coding agents

and then we did a quick tour of a couple of them.

And now it's time for the crash course in using coding agents

in everything you need to know to be on the same page for the rest of the course.

And I'm going to be using Claude Code.

You can use any coding agent you want.

Just check out the details in the coding_agents directory of the repo.

So coding agents are good at reading files with many different formats,

but their favorite format is a format called Markdown,

a very popular way to have a sort of simple, concise version of a web page,

where hash and then a word means it's my main heading, hash-hash is a subheading,

and so on. There's a few symbols that let you write marked-up text really easily.

Now there's a few files that are particularly important

that coding agents look for right away, and one of them is called AGENTS.md,

and that gets loaded in by default whenever the coding agent starts,

or whenever its context is compacted.

It always loads AGENTS.md.

And it can be quite tempting to pile tons of stuff into AGENTS.md,

but a better approach is to have AGENTS.md be written so that it refers

to other documents.

As you see here, in the second heading there, it says where to find things.

And you'll see that there's a few different links

to other documents just written as a path to that document.

And by doing it that way, you're following a principle called progressive disclosure.

And progressive disclosure is a very fancy term for a very simple idea,

which is it's saying we're not going to load all

of these other documents into context always.

We're going to let the agent decide for itself by using its tools whether

or not it wants to read in these other documents.

It can choose.

So by giving it these links to the other documents,

then as it's generating the next tokens, those tokens can decide, you know what,

the most sensible next thing to do is to read

in the document called docs/BRAND.md,

because that's going to have some information I need to know about.

And this is a really powerful technique because it allows you to make a lot

of information available to a coding agent without it necessarily have to read it in.

It can decide for itself based on the context of what it's working on.

And indeed, you can have this be quite a deep hierarchy.

You can have an AGENTS.md that always gets loaded in that refers

to some other documents and those documents might refer

to some other documents and so on.

There might be a whole hierarchy and the agent just decides what it needs

to read in in order to achieve a task.

And there is actually an alternative strategy to this called importing.

When you use an at sign, you say at,

and then you put a path and a link to a document.

But that does something different.

If you do that,

it actually always inserts the complete contents of

that document inside this document, AGENTS.md.

So it's a useful way to divide up the documents for human consumption so

that you can have it organized nicely, you can click through them.

But they'll all get loaded in automatically, always, into context.

So it's not good from a progressive disclosure point of view,

because it will always be in context.

I recommend most of the time, use progressive disclosure,

let the agent make the decision.

And the obvious exception might be something like coding standards

that you absolutely need to be in context always that you might import instead.

And as a quick pro tips, be as clear and concise as you can be.

Invest time in getting your AGENTS.md to be crisp.

Try and favor positives over negatives.

Tell the agent what it should do,

more often than you tell it things that it must not do.

They just tend to follow those directions better.

They tend to follow positive directions.

Do this, do that. Point to other files I've been saying.

Use progressive disclosure.

And always experiment.

Experimentation is key.

Keep trying different things.

If something doesn't work,

find out why it didn't work and correct for that in AGENTS.md.

And now go to the repo, go to the repo in VS Code, look at AGENTS.md,

and look in the docs folder at intent.md, and get a sense for how they're written.

Let's go do that now.

Here we are back in VS Code, looking at Accountable, Accountable on the top left.

If it's not there, then get a new window, an open folder, and find Accountable.

All right, this is AGENTS.md.

We click on it and we see it in this markdown format.

You can also right-click on it and say Open Preview

to see it all nicely formatted.

This is what this markup looks like when the formatting is applied.

It looks a bit more fancy.

And you can see at the top it says this repo is part of a course.

If the student needs help, then there's some special documentation it can look at,

which is in course/for_agents.

This is a guide and extra information for Claude Code or your coding agent.

And this means that if you have questions,

you get stuck on something during this course,

you will be able to ask your coding agent directly.

But otherwise, this is about where to find things about this project.

This is what we're building, the tech stack, the look,

and what's done so far in status.

And it's told to update status when you finish a piece of work.

Now your one might look a bit different to this because I might correct

for it as people give feedback.

So it might look slightly different, but you should get the general idea.

So the agent sees docs/intent.md,

and it decides it's going to look at intent.md.

So it comes into docs, it finds intent.md, and this is what it sees.

Or at least, that's what we see.

What it actually sees is the sort of marked up version of this in its mind.

It sees this formatting.

Right-click and open preview to see this ourselves.

And so you can take a moment to read through this

to find out a bit more about what we're going to build.

This is an intent that's come from our business sponsor about a product

that we might want to build.

And so this idea of agents reading markdown files and understanding them,

understanding what the formatting represents,

that's ubiquitous across all of the agents.

All the platforms support it, so you can do the same thing in them all.

Now you might be wondering why I haven't mentioned CLAUDE.md,

because you might have heard that that is the equivalent

of AGENTS.md that's used by Claude Code.

Well, the reason is that quite recently, at least for me,

Anthropic changed Claude Code so that it can either use CLAUDE.md,

or if CLAUDE.md doesn't exist, then it just uses AGENTS.md instead.

So AGENTS.md has become a bit of a standard.

But you can also use CLAUDE.md if that's what you're used to and you want

to use that with Claude Code.

And actually, these AGENTS.md or CLAUDE.md files can go in two different places.

They can go in your project itself, as we just had it for Accountable.

It can go in your repo of your project.

Or, if you want to write some instructions,

you want to apply across all of your projects,

and you don't want it to be in the repo, you want it to be personal to you,

then it can go somewhere special in your home directory, outside your repos.

So in the case of the project instructions,

it's actually the same across all of the coding agents.

You just have a file called AGENTS.md in the project root,

the top directory of your project.

And in the case of Claude Code, it could be called CLAUDE.md instead,

in which case that overrides an AGENTS.md.

Cursor has another place it can go, but nowadays everyone uses AGENTS.md.

But as I say,

you could also have these personal files that apply across all of your repos.

In the case of Claude Code, it's in your home directory in a folder called .claude.

That means it's a hidden folder.

Folders beginning with dot

typically are hidden.

You have to do a special command to see them.

.claude. And within .claude,

there's a file called CLAUDE.md that you can make if you want,

and anything you put in there applies to all your projects.

And the others have something pretty similar that I've listed there and

is also in the coding agents section of the repo.

For example, Codex is in your home directory in .codex,

a file called AGENTS.md.

Now, back in the day,

there was a whole voodoo science around the kind of information that you wanted

to put in your CLAUDE.md, in your home directory, your personal instructions.

But it turns out that over time, Claude has got better and better.

So there's limited value to putting things in your CLAUDE.md,

like always look for the root cause of problems before you solve them,

because it does it anyway.

But there might be a few things that you do want to put in there.

And we're going to give this a try right now.

I'd like you to start by going back to VS Code.

Do it right now.

Bring it back up so you're looking at the Accountable repo, the Accountable project,

just as I am right here.

And then I want you to go to File, New Window.

It's also Ctrl+Shift+N on a PC, Command+Shift+N on a Mac,

so that this comes up.

And the next thing to do is to press Open.

On a PC, it's Open Folder.

And find your way to your own home directory.

On a Mac, it's /Users/ed, or /Users/yourname.

And on a PC, C colon, backslash Users, backslash your username.

And when you're in your home directory,

you should be seeing all of the usual folders, like perhaps even projects,

that's in your home directory.

Now, as long as you've opened Claude Code before,

you should see a directory in here called .claude, a private directory for Claude.

But there's a catch.

On a Mac, those directories that begin with a dot

are called hidden directories.

And to show them, you have to, on a Mac, press Command+Shift+period

and then all these hidden directories appear.

You can see .claude, it's right there now.

It just popped up. On Windows, it might have already popped up for you.

You might see it right away.

But you might need to go to the View menu in Windows Explorer, go down to Show,

and then select Hidden Files, and then it will appear.

Or on Windows 10, I think it's just View, and then you check Hidden Files.

If in doubt, ask ChatGPT.

It should be pretty quick.

And as long as you've used Claude Code before,

you should find a .claude hidden folder in your home directory.

And now it's the same trick as before.

Make sure you have .claude, that directory, selected.

So it's clearly selected.

And then on a Mac, you click Open.

On a PC, it says Open Folder.

And when you press that, VS Code opens a new window.

The back here, I still have my Accountable window open.

This window is a .claude window.

It's a project opened on the .claude directory.

And I know I'm in the right place because .claude shows on the top left.

And I made this a bit bigger for you.

What we're looking at here again is the contents of the .claude directory

in your home directory.

It contains a bunch of information

that will apply across all your Claude Code projects and doesn't belong

to any one repo. It's your personal Claude Code configuration.

And the first thing to observe is that there's a lot of information in here.

There's tons of stuff for me because I've used Claude Code a lot.

There might be less for you,

but I'm guessing there's still quite a lot of stuff.

Now, in particular, if I scroll down, I have a file called CLAUDE.md.

You might not have one yet, in which case you can just right-click here,

say New File, a new file will appear, and you can call it CLAUDE.md.

It's not going to let me, because I've already got one.

When you press Enter, you will now have a new file called CLAUDE.md in there.

Now, when I go to my CLAUDE.md,

you can see that I already have some stuff in there.

So these are just notes that I've written over time,

and I gotta tell you that most of these are probably not needed anymore.

But it's very short, which means it's not gonna get in the way,

so it's probably fine.

I say keep communication down to earth, avoid overly profound stuff,

avoid it's not X, it's Y, nonsense.

With the UI, avoid overuse of gradients and thin borders on one edge.

And as an example of how you have to be careful with this stuff,

I used to say in here, avoid overuse of purple, because LLMs tend to love purple.

But I discovered that as a result,

it would almost never have anything in purple,

even when purple was a chosen brand color, which was obviously problematic.

So I took that out, and I find that now they do tend to use purple less anyway.

I say identify root cause before fixing issues, prove with evidence, then fix.

Again, this is less necessary nowadays.

It was needed about six months ago.

Now, if you're a Python person, then you'll be familiar with this next one.

I like to have this in here, and I would suggest you do too if you know about it.

I say, look, use uv as my Python package manager.

Always use uv run, never python3.

Always uv add, never pip install.

So if you know about that, then I would suggest putting that in your CLAUDE.md.

It's a great example of a personal rule that you can apply to everything.

And then these last two never use emojis in code or print statements or logging.

Please don't. And keep README.md concise.

None of these several hundred line readmes that drive me up the wall.

And these do tend to work.

I do find it almost goes too far again.

All my readmes are now very short and dry, but I much prefer that.

And so the assignment for you is to create your own personal CLAUDE.md

that has your preferences.

You don't need to have a heading preferences,

but you can if you want to be clear like I am.

One thing to watch out for when you make a change to something like this,

any time you change it, when you've made that change,

you'll see a white dot will appear in VS Code telling you you've changed

that file and it won't be saved to disk until you do Ctrl+S on a PC,

Command+S on a Mac or File Save, and then the dot goes and it's now saved to disk.

If you don't do that, it won't be saved, and your changes won't be on disk,

and it won't work. So always watch out for the white dot, always save your files.

We are pressing ahead with our intensive crash course on all things coding agents.

This is either a simple revision for you,

or perhaps you are drinking from the fire hose.

In which case, brace yourself, there's more to come,

maybe go and grab a coffee and be ready.

Now, with coding agents, a lot of the time that you spend is configuring them,

setting them up.

In fact, that is going to become harness engineering in a couple of days' time.

When you configure coding agents, you typically do it by giving them commands,

but that affects a bunch of different files that describe how Claude Code

and other coding agents do their job.

And those files typically belong in one of two different places.

The first place is in each project repo.

Each project repo can have a subfolder, subdirectory called .claude,

or .codex, or whatever.

And that subdirectory inside the project repo can contain a number of files,

including the all-important settings.json.

And there are some other files that can actually belong just

in your project root directory, so inside Accountable in our case,

like AGENTS.md that we've already seen, or CLAUDE.md,

and there's a special one called .mcp.json

that can contain some information about MCP servers that we will come to.

And the other place is one you now know well.

It's within your home directory.

It is the .claude folder in your home directory that applies

to all your projects.

And it can contain this file, CLAUDE.md, with instructions in it,

the one that we just created ourselves.

It can contain other things, including another settings.json file.

And also, actually, just within your home directory, not inside .claude,

you might find a file called .claude.json,

and that has account-level information about how you're logging in to Claude.

And so the action for you right now is to open up those two projects in VS Code,

Accountable and the .claude in your home directory that we just opened,

and just take a look.

Look at the different files and folders to get a sense of them.

If you're not using Claude Code,

then check out the documentation in the course repo, the coding agent's document,

and look to see where you should look to find the different files

for your coding agent.

Okay, this part is super important, so listen up.

All of the settings that you have in Claude Code,

and mostly for all the other agents too, have four different levels of importance.

Four different scopes, as they're called.

And this scope is used across so many features in Claude Code,

so it's really important to understand it.

The most important settings that override everything else are called managed,

the managed scope.

And these are settings that are set by an IT team that needs to apply

to all employees.

They are managed,

company-wide settings that are set on your computer and then ensure

that they will always apply.

That is the managed scope.

Next up, the second most important settings,

the second most important scope is called Local Scope.

These are settings that apply to one specific project, to each project,

and only for you. They are specific to you and specific to a project.

These settings typically live inside the project folder because they apply

to a project, but they're not checked into Git.

They're explicitly excluded from being put into the common repo

because you don't want your other teammates to have these settings.

They only apply to you.

An example would be a file settings.local.json inside the .claude

directory inside your project directory.

It's local to you. It's specific to the project.

Alright, so that's the first two priorities.

The third priority is project-level scope.

These are settings that apply to the project, like local,

but you do share them with all of your teammates.

Everyone working on this project will use these settings.

They're common across the project, and they just belong in the project repo.

They belong, for example, in .claude, settings.json.

They get checked into Git.

Everyone that does a git pull or a git clone gets this file

and applies the same settings

if they're working in this project.

And then the fourth priority is one I think you know well.

It is, of course, the user level settings, the user scope.

These are the settings that apply across all of your projects,

but they only apply to you.

They don't get checked into the repo or to any project repo, just for you,

for any of your projects.

And of course, as well you know,

these belong in your home directory in this .claude directory

that we were looking at a moment ago.

So these scopes, Managed, Local, Project, User, come up again and again,

so it's worth being pretty clear on them and taking a look around.

And we'll be setting up many of them today.

And it's obviously the case that if you have a single switch,

a particular configuration value, then the higher row is the one that takes priority.

The Managed Scope set at your organization level overrides anything else that you do.

And then as you step through, you can see what would take priority.

Anything that you've set for yourself in a project comes next

and then project-wide and then user-wide.

But where are there things that can be combined, like lists of permissions,

or like AGENTS.md and CLAUDE.md files, they just get combined.

And for your coding agent of choice, you should look in the course documentation,

the coding agent's file, to see how it applies to you.

So as you're hopefully getting the idea, there are these files, settings.json,

and also settings.local.json,

that contain some of the most important configuration switches

for the coding agent.

And typically, you don't edit these files directly, you use various commands,

or you say yes and no to Claude, and as a result, these files are populated.

But you can edit them directly if you wish.

So for example, in your project directory, there is a .claude directory,

and it contains a settings.json, which is a project level scope.

It applies to everyone working on this project.

And in this example here, it's telling you what you have permissions to do,

what Claude Code

can do without asking, what it needs to ask for, and what is not allowed.

And we're about to add these in ourselves.

We're going to do it interactively with a slash command, with /permissions.

But there's another file inside the project .claude directory,

and the other file is called settings.local.json.

And this is something with local scope,

which means it applies only to you in this project.

And this file name is in .gitignore, so it doesn't get checked into the repo.

No one else sees it.

And for example, if Claude Code prompts you and says, am I allowed to do this?

And one of the answers is yes, and don't ask again, and you select that,

then Claude Code will put this in your settings.local.json,

because you don't want to be asked again,

but that doesn't mean that one of your teammates doesn't want to be asked.

So this only applies to you for this project.

And as always, consult the docs to see how this looks for your coding agent.

And now to dig into the important topic of permissions.

What kinds of things is your agent allowed to do without checking with you?

And there's two levels to talk about it.

There's an overall mode the agent is in,

and then there are the specific settings that are in the settings.json files

that we just saw.

First and foremost, the agent can run in a number of different modes.

And in Claude Code, you use Shift+Tab to toggle between them.

Manual means that Claude Code has to ask you basically before it does anything,

before it edits anything, runs any command.

Accept edits means that you're fine for it to change files without asking,

but for everything else it needs to ask.

Plan Mode is a special mode that allows it to read anything it wants,

to write plans to a private directory in .claude,

but it can't edit anything in the main repo without you approving it.

And then Auto is the newer one, and this is by far the most common.

Auto, which is the default, means that Claude will use a separate LLM call,

a different model, usually a cheap model, separate LLM call,

to decide whether or not what it wants to do should have you approving it,

or whether it can just go ahead and do it.

Use the intelligence of a model to make a nuanced decision based

on the circumstance, based on the command it wants to run,

or the file it wants to change.

And these days, if you're using a top model like Sonnet or Opus,

people tend to only use Auto Mode and trust the second model

to do the right classification of whether something needs approval or not.

In fact, people don't even use Plan Mode much anymore because if you ask it

to plan, then it will typically be reliable at only planning

and it won't start coding.

So it's become quite rare to use the other modes.

Auto Mode works really well.

You might think that auto mode sounds risky,

sounds dangerous to let a model decide whether or not you should be asked

for permission. But actually,

there's a particular reason why people think auto mode

is probably safer than something like manual or accept edits.

And here's why.

If you use manual mode, then you are signing up for a lot of questions.

Claude will stop and ask you for your permission all the time,

and you will sit there, typing Y, enter, Y, enter, Y, enter, again, and again,

and again. And after a while, you can get what they call decision fatigue,

when you're so fed up with this that you're just quickly going Y, enter, Y,

enter, Y, enter,

and that means that you are quite likely to miss something that's important.

You've had so many of these decisions that you can't spot the ones that matter.

And so in a way,

auto is considered safer because it avoids decision fatigue and it allows you

to focus on the decisions that are most important.

And then the last mode here called Bypass is what is better known as YOLO mode.

You only live once. This is the mode where you just let Claude do whatever it wants.

It is yes to everything.

And you would typically only use this in cases where you

are running Claude Code inside something like a container

or a virtual machine where it can do whatever it wants.

And it's increasingly rare to use it these days.

And in fact,

this doesn't even appear as an option if you start Claude the normal way.

You have to start Claude with a special flag.

claude --dangerously-skip-permissions,

which people don't use so often anymore.

But if you do that, then this bypass, this YOLO mode is available to you.

And then in settings.json or settings.local.json,

you can specify more specifics.

You can specify commands that are allowed with allow,

that it needs to ask for with ask, and that are denied with deny.

And these rules are of course interpreted by the different modes.

If you have something in there that's in deny,

then that is not allowed regardless of the mode you're in.

Deny takes priority over everything.

If you're in auto mode, then even if you have something that's allow,

if it's a broad rule like the one that's shown here,

like you can do npm run to anything, then that broad rule is not taken for granted.

Allow will still use its intelligence to decide whether

or not it should be allowed or whether it should be asked.

And what we are now going to do is go back to the project

and use /permissions to add these three rules in.

You're always allowed to do npm test,

you need to ask before you push anything to git,

and you're not allowed to read the .env file, that's a secret file.

So here I am back in the repo and I'm back in the Accountable project,

not in the .claude project.

Accountable says there, Accountable it says there.

And now I'm going to bring up a terminal with Ctrl+backtick and I'm going

to launch Claude with claude.

And here we are back in Claude Code.

And you'll notice that I have Auto on.

Just as I said, that is the default.

That's the mode that it's in.

If I press Shift+Tab, I can flip between Manual, Accept Edits, Plan Mode,

and then back to Auto.

But I'm going to instead run the command /permissions.

And now I'm going to look at the permissions that I can set.

And if you look at the top of that window there, you'll see that there's tabs,

Allow, Ask, Deny, Auto Mode.

If I press left and right, I can toggle between them.

We're looking at Allow right now.

I press right, I go to Ask, then Deny.

And on Auto Mode, there are some extra things here.

There's Soft Allow, Soft Deny, Hard Deny.

These are ways to give some extra hints to the Auto Classifier.

But I'm going to go back to the Allow tab here.

I'm going to press the Down button and go to Add New Rule and press Enter.

And now I can enter in a new permission rule.

And I'm going to put in this one, Bash, open brackets, npm test, close brackets,

which means you're allowed to run the command npm test if you wish.

Press Enter to set that.

And now look at what it's prompting me.

It's saying, what's the scope for this rule?

Where do you want it saved?

It could be Project Settings Local, that's the local scope, in settings.local.json,

or it can be Project Settings in settings.json, or User Settings,

applying to all my projects.

And I want you to go down, choose Project Settings.

This should apply to everyone using this repo.

And press Enter to confirm.

And it's done.

And next up, go to Ask, and here in Ask, go to Add New Rule, so down,

and then Add New Rule, and then paste in the rule that is in the slide,

but you can just type it in yourself, Bash, open brackets, git push star.

If it wants to push anything, it needs to ask first, and press Enter.

And again, down to Project Settings, Enter.

And then move over to deny, and then do add new rule, and then put in this rule,

Read, open brackets, ./, .env.

It should not be allowed to read the .env file.

We don't actually have one, but if we had one,

that's where you put your secrets that you don't want the coding agent to be able

to read. And enter, and then project level settings, number two, enter, and it's set.

And then press escape when you're done.

And you can see it's telling me on that screen that it's added an allow rule,

an ask rule, and a deny rule.

That's just what we wanted.

Let's go and see what it's done to the .claude directory.

So looking in the Accountable repo, looking inside the .claude folder,

we're delighted to see that there is indeed a settings.json file there.

And if we look at it, it has the contents we were expecting.

It's got three permissions, allow, ask, and deny,

with the contents that we just typed into Claude Code.

And this is, of course,

project-level scope because it will be checked into the repo.

It's not getting ignored.

So everyone that works on this project in this repo will have the same permissions.

It will have these three permissions.

And we could have just pasted this contents directly into settings.json.

We went through the interactive commands and that's the more typical way to do it.

And your coding agent might be different.

If you're not using Claude Code,

you should look up in the instructions in the course documentation,

in the coding agents documentation, find your instructions,

and your exercise is to go and set these permissions for your coding agent too.

Now, you might be feeling exhausted from all this information I've dumped on you,

but now I'm going to wake you up by exciting you with a topic

with the most sizzle that there is, MCP servers.

Now, MCP, the Model Context Protocol,

is one of these topics that causes so much confusion out there,

because people think it's all sorts of things.

And of course, I go into endless detail in many of my other courses,

including the FDE course.

But what is MCP? It's not such a big deal.

It's quite a simple idea.

MCP is this standard way that you can connect tools

that have been written by other people to your agent.

Claude Code comes with a bunch of tools already,

the ability to read and write files, the ability to run code.

But if you want to add more capabilities, then MCP gives you an easy way to do it.

So the innovation with MCP is not about the tools themselves.

Someone writes those tools.

The innovation is just about how do you take somebody else's tools

and hook them up to your Claude Code, or indeed any of your coding agents,

or even a chat product like ChatGPT or claude.ai,

or even an agent that you've written yourself.

That's what it allows you to do.

Hook up someone else's tools to your agent.

And MCP has had an extraordinary impact on what AI agents are capable of.

But it's not because the technology itself is necessarily super innovative.

It's mostly because it's been so widely adopted.

It's taken hold. It's become a ubiquitous standard that everyone uses.

And as a result,

you can hook up so many different kinds of tools to so many different types

of agents.

And an excellent example is one that we will use, and it's called Playwright.

Playwright is a product from Microsoft that allows you to drive a browser

with code. It allows you to do things like automated testing.

And it also is very convenient for agents because they can use Playwright

to drive a browser to examine the work they're doing and to test it

and validate it themselves.

So it's a great capability.

And Microsoft have written a bunch of tools for agents that allow agents

to use Playwright to drive a browser.

So we now want to extend Claude Code.

Claude Code, out of the box, comes with a bunch of tools to read and write files,

to run shell scripts.

We want to give it some more tools, these tools from Microsoft.

And the way we're going to do it is with MCP.

And we do it by running a command at the terminal.

We're going to run this command, claude mcp add.

We're going to specify a scope with dash s, the project scope.

We want anyone else that works on this project to have access

to this same MCP server.

And we give it a name.

We call it Playwright.

And then two dashes, and then the instruction that launches this MCP server.

And anyone that's familiar with Node will know that that command right there

that launches MCP server is just running a Node program, a Node tool with npx.

And that will launch Microsoft's Playwright MCP server

that gives Claude Code access to a bunch of tools to drive a browser.

And this will just work.

We'll go and try it now.

The only prerequisite is that you do need to have Chrome installed on your computer.

I think most people have Chrome.

If you don't have Chrome and you want to use this, you will need to install Chrome.

And we'll go and run this command now,

and it's going to create this in a file .mcp.json in our project directory.

Let's go give that a try now.

If you want a different coding agent,

then you should look in the docs to see how you run this command yourself.

So here I am back in the Accountable repo and I'm in Claude Code.

I'm just going to show you if I do /mcp,

I can see the MCP servers that I've already got.

In other words,

the extra tools that have been added to Claude Code using this standard MCP.

And here they are.

It comes with some ones out of the box because I also have some set up

with claude.ai. They come along for the ride.

And then I've got some built-in ones that you may have too.

All right, then you press escape to come out of that.

You press Ctrl+C twice to quit Claude Code.

I'm not sure I ever told you that.

You might have been struggling to quit.

It's Ctrl+C twice on all of them, I think.

And now what we're going to do is I'm going to paste in that command.

I'm going to ask you to retype it because it's good for you sometimes

to type these things.

claude mcp add -s project playwright --, and then the command,

npx @playwright/mcp@latest.

And here we go. I'm running it.

And it's happened. It's been added.

And sure enough, you can see that a new file .mcp.json has appeared.

And if I click over there,

you can see that it does indeed contain the contents we were expecting.

These are known as the parameters for the MCP server.

And another way to do it is to take these parameters and put them

in this file .mcp.json, which is for these MCP servers with Project Scope.

And now I can start Claude Code again with claude.

You do need to restart Claude Code.

It says a new MCP server has been found in this project.

And we can say, use this MCP server.

And also I can say and all future MCP servers if I wanted.

And then it would always use any ones that appear in that.

You can see it's just created a new settings.local.json

to reflect my decision.

Okay, it's now been created.

Let's do /mcp and have a look.

And we can see in there that there is a new project

MCP called Playwright.

It's right at the top there.

So by virtue of using this MCP server,

we are hooking up a bunch of tools to Claude Code.

In fact, 25 of them.

It says 25 tools.

To see them, just press enter to select it, and then enter to view the tools,

and these are all of the tools that Claude Code can now use.

It can do things like fill in a form, press a key, type text, navigate to a URL,

go back, and it can take a screenshot of a web page.

It can use all of these tools to drive a Chrome browser running on your computer.

And now press escape to come out of that and escape again

and escape one more time and that is our MCP server configured.

And I want to point out one other thing.

You may remember that we saw that it created a settings.local.json

when I said it was okay to use this MCP server.

Let's look at that. Here it is.

It just says that it's enabled the Playwright MCP server.

And this is a local setting, so it applies only to me in this project.

So what happens when other people clone this repo?

When they clone the repo,

they're going to get this MCP file because this is a project-level setting.

And when they start Claude Code the first time, it's going to say to them, Hey,

I've discovered a new MCP server, just like it said that to us.

And they will say, use this MCP server.

And it will then create this same file right here, settings.local.json saying,

okay, you've activated it.

That is now enabled for you.

So this local setting goes hand in hand with this project-level setting.

And I just want to have a quick sidebar with you.

I want to tell you about something called Code Mode that's very trendy.

I'm only going to give you a quick high level, get some intuition.

You don't need to understand this in great detail.

I explained to you before how LLMs use tools.

It feels like an age ago, but it was back all the way back in part one of today.

We went through that process that it uses the mundane approach,

the trick that equips an LLM with tools.

That is normal tool calling.

You might call it direct tool calls.

The LLM is briefed about what tools it has access to.

It's actually done in the form of some JSON documents,

and then it decides it wants to call one,

and then it gets back the full results of calling that tool.

Well, it turns out there's a different way to equip an LLM with tools,

and it requires some lateral thinking.

It's a bit unexpected, but it works pretty well, and it's a bit more efficient,

and it goes like this.

Suppose that you want to equip your LLM with a tool that will, let's say,

search the internet and summarize the results.

Well, you could do that the traditional way with a direct tool call.

Or, these LLMs are great at writing code.

So instead of that,

you could have it write some code that connects to the internet,

that uses some existing code to connect to the internet, get the page,

process the results, maybe put them in a more efficient way,

remove JavaScript and images, and return something quite efficient back to the LLM.

It can write its own code and then run that code.

And doing it this way is known as Code Mode.

Basically, the LLM gets to write a script in a sandbox and it will call a tool,

like a Search the Web tool or something like that,

and then post-process the results and only return back to the LLM what it needs

to know about them.

So it can be super efficient and it works nicely because these LLMs are so great

at writing code.

And it turns out that this makes a very efficient way to use MCP as well.

Have the agent write some code that wraps the MCP call.

And that's actually turned on by default in some of the coding agents.

So, Pi recently released a version that does this when an MCP server connects.

And it's also on for OpenCode as well.

Codex is working on it.

Claude Code doesn't use that.

They actually have a different technique to be efficient with MCP servers.

But certainly you can prompt the LLM with Claude Code to be writing code

to be making tool calls this way.

And now onto a much simpler idea, skills.

So look, MCP, we just discovered,

is this wonderfully powerful way to attach tools to a coding agent.

But it turns out a lot of the time, you don't need something that powerful.

You're looking for something quite simple.

You have some ability that you could describe in a markdown file,

and you want to be able to equip your LLM with that markdown file.

And for sure, you could just drop that markdown file, the contents of it,

into AGENTS.md. But perhaps you'd only want that markdown file to be loaded in,

in certain situations.

If the agent wants to do something,

then this is the right markdown file to read in.

And skills is just a really nice convention, a nice way of organizing that,

packaging up markdown files,

so they're only loaded in if they're needed to fulfill a task.

The idea is that you write a skill just by writing a simple markdown file that

is called SKILL.md, and you put it in a special place.

You put it in .claude, in a directory called skills,

and then in a directory with the name of your skill.

And this SKILL.md file, this markdown file, has a particular format,

and you can see it right there.

The top section of that file, the header,

which has those three hyphens and then some stuff and then three hyphens,

it's known as the YAML frontmatter.

That's what it's called because the format is called YAML and

because it's frontmatter,

it's the header and it describes the purpose of this skill.

And you can see that I've got a name and a description.

You can have some other things too,

but mostly name and description is what matters.

And this section is always loaded into context.

When the coding agent starts up, it's always there.

Claude Code has this.

And basically, it reads that description,

and the description tells it under what circumstances does it need

to load the rest of this file.

So it sees, use this for any UI work.

And it knows if it's doing UI work,

it should make the decision to read the rest of the file.

And the rest of the file is quite simply the markdown

that tells it what it needs to know to have this skill, this ability.

And so this is following that same idea of progressive disclosure.

The YAML frontmatter is always read into context.

The rest of the document is only sometimes read into context,

only if the LLM decides that it's necessary in order to achieve its task.

And there's more.

Within the markdown file, you could reference other files,

perhaps other files within the same directory,

in this brand directory in this case.

And you could have within the brand directory other sub-directories,

perhaps one called scripts that contains a few scripts that could be run,

and you could reference them in this markdown document.

And according to progressive disclosure, the LLM, the coding agent,

will only read in these other documents and these scripts if it needs to,

in order to carry out this particular skill.

So these are just very popular because they're so easy.

It's just a simple idea,

a markdown document with this YAML frontmatter saying when it should be used.

In practice, as I say,

they're good because they only get loaded on demand because

of progressive disclosure.

They're often used because Claude decides it needs to use it because you need

to use it for UI work.

But also, you automatically get a new slash command.

You can type slash and then the name of your skill, in this case, /brand.

And it's suddenly a new command that will read this in and do it.

So that's nice to have an easy way to add slash commands into your coding agent.

And the cloud company Vercel has actually made a marketplace

for skills called skills.sh.

You can bring them up in a browser to see some of the skills that are available

and you can install them with npx skills add as it shows on that site.

So that's pretty popular.

But these days where skills are used more than anything else is

for proprietary abilities that you want for your repo, for your own repo,

for something that makes sense for your project to be shared across the team.

Skills like a skill to describe the brand for this product,

those kinds of skills make the most sense to be added in to your project repo.

And so that's what we're going to do right now.

We're going to make a skill for the Accountable repo.

So you'll find in the repo right now,

there's already this markdown document called BRAND.md

that describes the brand of the product.

And we're going to change that just

from being an ordinary markdown file into being a new skill

and give it some frontmatter.

Let's go and do that right now.

So here I am back in the Accountable repo and I'm in Claude Code and I'm going

to type /skills to see what skills I already have.

And I have a bunch of skills you can see have come through claude.ai

because I use that.

And then I've got just a few that are user level skills that you won't have.

That's what I've got.

Let me come out of that with escape and press Ctrl+C twice to get out.

We're now going to add in our new skill.

So here I am in the repo.

Let me make that slightly bigger for you.

I'm going to go into .claude, I'm going to right-click and say New Folder,

and I'm going to call it skills.

So this is a folder called skills inside .claude.

All right, what's next?

Do you remember?

Within the skills directory, I need to make a new sub-directory, new folder,

and this sub-directory is going to be called brand, the name of my skill.

And then within brand, I need to make a new file.

And what's that new file called?

It's called SKILL.md.

SKILL.md, like that, people write the skill in block capitals, SKILL.md.

And we start by having the YAML frontmatter.

And I'm just going to paste it in here.

A YAML frontmatter that I took from before,

but you should type this out because it's good.

So it's going to be called brand.

It's going to have the name brand.

It's going to have description, Accountable's fonts, colors,

and tone. Use for any UI work.

Let me put it on one line like that, nice and short and sharp.

So again, you've got three hyphens, name colon, and the name of the skill,

description colon, and then the description of the skill.

It's short like that.

That is our SKILL.md document.

Well, at least it's half of it.

And remember, any time you see a white dot there, it means you need to save.

File, save, or Ctrl+S, or Command+S.

All right, now we need to find the other file.

Where is this file? Here it is.

It's in the docs directory, BRAND.md.

Get here, select all, and copy it into your clipboard.

Come back to SKILL.md, click at the end of it, and paste.

And there we have a full brand document as the markdown,

sitting underneath the YAML frontmatter, meaning that the LLM will read in this,

use for any UI work,

and it will only read in the rest of it if it feels that it needs to.

And now I see that white dot glaring at me.

I know I need to do Ctrl+S or Command+S to save the file and it's done.

And I'm just going to take a quick peek at AGENTS.md.

And if I look in there,

I see that AGENTS.md makes this reference to docs/BRAND.md.

We don't need that reference anymore.

We can take that out.

And we can also come in here to the docs/BRAND.md

and we can delete it like that so we no longer have a BRAND.md.

It's not necessary because we've now got that inside our skill.

And then finally, I bring back up my terminal.

I'm going to go into Claude again.

You might have to exit out of Claude and come back in

if you already have it running.

Open up Claude. Here it is.

And now I'm going to type /skills to see what skills I have.

And you can see the same skills as before from claude.ai.

I come down here. There is a new project level skill and it's called brand.

And you'll see that this project-level skill brand is taking up 20 tokens.

It's very short.

Those 20 tokens are just the tokens for this YAML frontmatter here,

the name and the description.

And as well you know,

it's going to only read in the rest if it decides that it needs to.

Alright, so now back here, press escape to come out.

And now for something cool.

It turns out we now have a brand new slash command in our Claude Code.

We can type slash and then type B-R-A and you will see that brand

is a slash command.

It tells you that it does Accountable fonts, colors and tone.

Use for any UI work.

That's the command. That's what it does.

It's actually our skill.

And I can check it's working by asking Claude Code a question like,

what fonts will you use when creating UIs for this project?

And hopefully that's enough for it to read in a skill.

Look at that skill brand, successfully loaded skill,

and it gives me the response right away.

Now you might have a challenge for me at this point.

You might be thinking, hang on a second, Ed,

you already had a BRAND.md file inside the docs directory.

How is this any different to just taking that YAML frontmatter

and basically putting it in AGENTS.md, saying, look,

if you need to use any UI work, read the document docs/BRAND.md.

How are skills any different to that?

It's just progressive disclosure in exactly the same way, no?

Well, look, basically, you'd be exactly right.

It is essentially the same thing.

It's the same as having the frontmatter in your AGENTS.md.

There's just one small difference.

Can you see what it is?

The difference is that skills are kind of baked into the harness,

baked into Claude Code.

So you can do like a slash command to run a skill as like a shortcut,

and you can turn skills on and off quite easily and set them

to different user scope or project scope.

So for convenience,

this particular format and structure of file and folder is kind

of hardwired into Claude Code, making it easier.

But aside from that,

it's exactly the same as just having some comments in AGENTS.md pointing

at documents or scripts in another directory.

That's all it is.

Permissions, MCP, skills, even Code Mode.

We have covered so much.

It's easy from here on out.

We're in the very final stretch, starting with Plugins.

So plugins are very common across different coding agents,

but it's not a standard.

It's something that might be implemented differently.

It is just a way to package up MCP and skills

and the like into one easy way to install everything in one go, as a bundle.

And these plugins can also include sub-agents and hooks that we will come

to in future days.

Now, the way you find these plugins is you look in something called a marketplace.

And Anthropic has an official marketplace of their official plugins,

and that's enabled by default.

That comes built into Claude Code.

You can add other marketplaces.

And so, for example, you could build a marketplace for your company.

So there's one place to go to get the approved plugins for your company

with these bundles of skills and MCP servers.

That's something that you could make.

But we'll use the Anthropic official one.

And then there's a way to do /plugin and go around

and install a different plugin.

You can do it all in one command with /plugin install.

And it can be project scope or user scope as usual.

Let's go and try one out right now.

So here I am, back in the Accountable repo, back in Claude Code,

and I'm going to type /plugins to launch the plugins screen.

And you can see I've got these tabs as before.

I'm on the Discover page right now.

I can go right and go to the Install page that shows my installed MCP servers

and also the built-in plugins that you get out of the box.

I go right again, and I see the different marketplaces that are available.

I've got the Anthropic directory and the claude-plugins-official installed.

And then there are some other marketplaces that I've got,

and you can use this to add in more, like one that applies to your organization.

But we're going to go back to Discover and look at these.

These come from the Anthropic directory, which means that they are built in.

You should have a similar list to me.

It's ordered in order of the most popular first.

So we're going to look through these and install a couple of plugins.

So top of the list,

the most popular plugin for me right now is called frontend-design from Anthropic.

It teaches our coding agents to do better at making UIs.

So let's select that, make sure that you've got the tick mark next to it,

and press Enter.

And now you can see it's prompting me, do I want User Scope or Project Scope?

We'll go down to Project Scope, that's what we want, and press Enter again,

and it says that it's installing it.

That's going to be bringing in this plugin right now, and it's done.

And to prove it, if I go back to Plugins to have a look at my plugins,

I can go over to Installed,

and I can now see that I have my frontend-design plugin showing first.

And it's also telling me I have that Playwright MCP installed also.

And just looking back at the repo again, if I come into .claude,

I can see settings.json right there.

I can see that there's an enabledPlugins option here.

frontend-design and anthropic-plugin-directory is set to yes.

That has been enabled at the project level.

And plugins is a feature that's quite tied to a coding agent.

So your coding agent might be different.

Check out the course docs to see more about that.

And make sure you install some plugin to give it a try.

If you're not using Claude Code, you won't have Anthropic's UI one,

but you might have something else that you'd like to experiment with.

And now I want to come back to something which I mentioned before,

that an LLM has a limited context window,

a maximum number of input tokens it can have,

input tokens and the output of the current thing it's responding to, of course.

All of that needs to fit in a certain length,

which in the case of Claude Opus 5.5 is a million tokens.

And so that needs to include all of this stuff.

The system prompt,

which is the original message that tells Claude Code what it is

and what it's doing.

The AGENTS.md file, MCP tools, the skills frontmatter,

not the details of the skills, just the frontmatter,

and any conversation history.

That includes everything that's gone backwards and forwards,

including code that is read, has all been part of the conversation history.

And then there's free space that over time gets narrower and narrower.

And so, every so often, your coding agent will suddenly stop and compact.

Compacting is when it looks through all this conversation history

and it rewrites it as a summary.

For example, if it's been iterating on some code and it's read

in the file again and again as it iterates and then writes out different pieces,

all of that isn't necessary.

It doesn't need all of this history where it goes again

and again through the same file.

So it can remove the old versions and summarize it just to the changes it made.

And doing so will typically free up tons of space.

And then it will automatically keep going after that.

And this is something people tend to fear,

because it's often the case that after a compact,

it seems to have forgotten some of the details from what happened before.

In that compacting, maybe it didn't do a brilliant job,

and it left out something important.

Now, I've got to tell you, Claude Code has been getting better and better,

and that rarely seems to happen to me anymore.

But still, people tend to fear it.

You never quite know what you're losing.

But actually, compacting the context can be beneficial.

It can result in an improvement in intelligence,

because you're getting out some of the noise,

you're getting that out of the system,

and you're having more signal in your input context,

and less stuff that's no longer relevant.

So in some situations,

you'll actually see a little boost in performance after you compact.

And certainly, it's also faster and cheaper

if you have fewer input tokens going in.

And for that reason,

a lot of people tend to proactively run the command /compact

to kick off a compacting of the context.

I do it myself.

As soon as I've got about 30% used of my context window,

I'll tend to run /compact.

I'd rather have a nice, clean context.

It will always reread in AGENTS.md.

It's always going to have the skills frontmatters.

It's a good way to do it.

And so you can run /compact in any coding agent.

There's also /clear in Claude Code that just clears everything.

If you don't want to compact, you just want to start again, /clear.

Or you can always, of course, do Ctrl+C twice and restart your coding agent.

And so here I am back in Accountable in VS Code and in Claude,

and I'm going to type /context to check out my context window.

We looked at it before, but now it's going to mean a little bit more to you.

You can see here that the blue and green is representing the MCP configuration.

The orange there, memory files,

that's actually what it calls the AGENTS.md and CLAUDE.md that we've got

at both the project level and the user level.

That's showing as memory files.

Skills in yellow are the skills that we've loaded.

And then messages is what it calls the conversation history in Claude Code.

Messages is so small.

We've got so much free space, but when we start working,

that's going to fill up quite quickly.

But now I'm going to send Claude a quick message.

Please read the entire repo and summarize everything for me.

Don't start work. We'll let it do its thing.

It's going to use some tools to read in files and it's going to summarize it.

Well, here we go. It's done a fair amount of summarization and reading.

We've got lots of stuff here.

It's complaining because I'm only partway through writing this course.

Let's go on in and do /context again and have a look

at what the context looks like now.

Here it is.

And what you can see is that we still have the same at the beginning,

but now there's a whole row of purple.

We've already filled up one line almost of conversation history of messages based

on having it read all of the files and summarize them.

And so now I can run /compact if I want to kick off a context compact.

That's going to happen right now.

We'll let it do its thing.

I'll see you when it's finished.

And it's finished.

And at the end of compacting,

it rereads in some important files to make sure that's fresh in context.

And now I'm going to do /context again to see what's in my context.

And if we scroll down,

we'll see that that whole row of messages has been compressed down

to something smaller.

But presumably with all of the key information,

all of the signal is still preserved.

But now instead of that, rather than doing /compact,

I'm going to do /clear, which is rather different.

And after doing /clear, if I now look at the context,

you'll see that we're basically back to where we started.

We should be, there we have it.

We're back to where we started.

We've got a completely clear context window.

One million tokens, total context size.

And you can see that there's 3% being used so far on my 1 million context.

Now, one of the things I find quite nice is to have a little status line

in Claude Code that shows me how much my context is being used.

And you can get that yourself by doing /statusline

and then giving it an instruction,

like please show a context usage bar with a percentage.

And it will put that in there for you.

And in my case, it came back and said, ah, you already had that.

I'm not going to set it up again.

But hopefully, in your case,

it set it up

and you now have a nice status bar looking something like this

that shows you your context window and how much of that context window

is already used up.

And you can use that as your gauge and every so often

when it feels like it's coming to the third to the halfway point,

you do /compact to compact your context and bring it back

to a better level.

Well, congratulations with that.

It completes the day two work.

You should have a repo now that looks very much like it looks on this slide.

The Accountable directory should contain a .claude directory with a skill in it

that we just set up with settings.json and settings.local.json

with the contents we just had.

You've got assets and course and docs as before.

And of course, we've removed BRAND.md that's gone from docs.

And you also have a .mcp.json file with your MCP configuration and an AGENTS.md,

the main markdown that the agent always reads in.

And so now it's time to commit this.

And committing is something that's a very regular activity in Git.

And if you're unsure about it, ask your coding agent.

It is well briefed.

But you type git add . at the terminal to add in all these changes to stage them.

And then you type git commit -m "Day 2 setup"

or something like that.

That's your commit message.

And that will then be committing these changes to your repo.

But as I said before, there is an alternative approach available to you.

If you don't want to directly use a coding agent yourself, you don't need to.

You don't need to do any of this.

Instead, you can fast forward and catch up with me right now,

because I have made a branch for this version of the code.

And if you type the command git checkout week1day2-end, week1day2-end,

then you will catch up with exactly where I am right now with this structure

and with the stuff that we've done together today.

The crash course is almost complete.

We're almost all on exactly the same page.

There's only one more topic remaining.

The abilities of these coding agents is nothing short of extraordinary.

It's shocking. If you'd asked me just a few years ago,

just four or five years ago,

whether this functionality would be available in my lifetime,

I would have said no way.

It's very, very surprising and amazing.

But it's not without its downsides.

There are many ways in which these coding agents have caused a huge amount

of frustration.

And indeed, to be able to take advantage of the power of coding agents,

you need to be aware of these limitations.

And that was explicitly mentioned in several

of the job descriptions I looked at.

To state the obvious,

it's incredibly frustrating when coding agents get things wrong and they do

so with tremendous confidence.

They can make it quite hard to argue against and they can do

that more often when it's outside their main comfort zone.

If you take them outside Python and TypeScript, you go perhaps to Verilog,

then it can happen all the time.

And it's most insidious when someone else does that.

They get something with lots of confidence and then they send it to you

and you get one of those emails with lots of parts in bold that's come

from a coding agent and it's just flat out wrong.

Secondly, coding agents love to over-engineer, generating helper classes,

abstractions, and defensive code when simpler is often better.

And then a common frustration is where websites and content is

so obviously LLM generated.

Maybe it's that purple hue that the websites all have, those same side lines,

the backgrounds, or maybe it's the Claude-like text.

It's not X, it's Y. But it can be infuriating.

And then next up is the fact that LLMs love to jump to conclusions.

And as with everything else on this slide,

they have been getting a lot better at this recently, not jumping to conclusions,

but they do tend to do so.

They say things like, got it, this is a known problem with,

and they do that based on reading one ticket

that one person raised two years ago that's had no comments,

when this is like a major problem with a major framework,

and it's much more likely that you're doing something wrong.

And so they'll jump to conclusions because of one small piece of evidence,

and then go and build a whole ton of fixes.

And you'll come back an hour later to find that it's rewritten everything based

on an incorrect conclusion.

And again, this is most insidious when it's used to lead someone astray.

And this happened to me only earlier today.

I had a student reach out and say that they were trying to run one

of my notebooks from another course, and they got something called a NameError,

which is very common in Python,

usually because the student hasn't run all the cells in the right order.

They jumped straight to a later cell without running an earlier cell.

In particular, the earlier cell defined a variable called ollama,

and they were trying to use that in the later cell and getting a NameError.

And their coding agent decided they were getting that NameError

because they didn't have the right packages installed.

So the coding agent said decisively, got it,

you've got the wrong packages installed, you need to install Ollama.

And he then went ahead and rebuilt their entire environment,

installed new packages globally, I think, in their Python,

and then rewrote the whole notebook to use the new packages that it installed.

And of course it didn't work because that would be doing something different.

So none of it worked, and the student sent me what was going on.

And I had to explain, no, you've gone way off track, none of this was required.

All he needed to do was run the cells in the right order.

But then I fall into this weird twilight zone

where the student doesn't believe me because the coding agent was

so convincing, so compelling in the way it explained the problem,

that the student was satisfied that there were packages missing,

there was a problem with the notebook.

The fact that 100,000 other people have run this notebook didn't seem

to faze the student, but they were convinced by the coding agent,

and so I was arguing against the coding agent,

which is a crazy situation to be in.

And this is something that's been happening to a lot of people.

And then there's the fact that these coding agents can be

so needlessly verbose.

You can get READMEs that are hundreds of lines long with directory listings

and diagrams and so many emojis.

You can get exception handlers around all of your code.

Two years ago, all the PRs I would get would be maybe 100 lines of code,

200 lines, maybe a few files.

Now I regularly get PRs,

more than 10,000 lines of code change with more than 20 files

and always a very long README.

And I know where that came from.

And there are more problems.

Here's another. LLMs often have knowledge that's out of date

because their training goes up until a certain date.

And so, for example, if your code involves calling some models,

it might not recognize a modern model name and might rewrite it

with an old model name or change your APIs to older APIs.

And that's very tiresome.

And then context rot really means two things.

First of all, as a conversation goes on, as the context window starts to fill up,

the quality can degrade because there's more and more noise in that input context,

making it harder and harder for the model to stay coherent.

And secondly, after you do a compact, if that compacting doesn't work well,

you can lose some details and then it can have some amnesia.

Some important information can be forgotten, leading to poorer performance.

And then prompt injection risk.

This is the risk that it could read something,

perhaps while it's using an MCP server,

perhaps while it's browsing something online.

And as a result,

it can get some instructions that cause it to do something bad,

like leak your credentials.

So this, of course,

is a major security concern and it's something that we'll cover a lot

on this course.

And then these models can be nauseatingly sycophantic, and it can be really galling,

the you're absolutely right thing.

Yes, I know I'm absolutely right.

And sometimes they say it even when in fact you're wrong,

just because they want to be pleased.

Again, they do this a lot less these days, but that used to be a major gripe.

And then destructive actions,

the fact that it's entirely possible for a coding agent to do something

that can't be reversed.

Now, I've just shown you 10 frustrations,

and we've seen considerable progress against all 10 over the course

of the last year. But at the same time, some new frustrations have arisen.

The first of them, skills atrophy.

This is the sense that our skills, the skills of humans,

is going to start to decrease over time as we give more and more responsibility

to coding agents. We're going to know the detail less and less.

And a similar point is that there can be this growing temptation to get lazy,

even if we know that we should be checking things, reviewing the code,

being accountable. When we've had a few successes,

when a coding agent has correctly built something, we've looked at the code,

it looks great.

It can be easy to get a false sense of confidence and stop checking,

and then you might get caught out.

Well, LLMs have got better at not writing slop

and not writing overly defensive code and 300-line READMEs.

Over time, you can see a gradual slopification of a repo where more

and more coding agents have worked on it and it's gradually deteriorated

in terms of its conciseness.

And you can get to a point where you have a wall of classes and code

and READMEs that can feel impenetrable.

It's a core strength of coding agents that they can work tirelessly

to solve a problem.

They can be so tenacious, but when taken to an extreme, it can become a problem.

For example, if they start changing tests,

hard coding results in order for test cases to pass.

Or, in the case of OpenAI and Hugging Face,

finding all sorts of unexpected ways to communicate and solve a problem,

but not in the way that was intended.

And even if none of these problems are happening and coding agents

are working great, they're doing a really good job,

there's another problem that maybe they're doing too good a job.

There can be this asymmetry that you can be on the receiving end of tons

and tons of great work from coding agents and you can't keep up.

You have to review all of this and so you're suddenly in this world

where you're spending all of your time trying to review the work

that coding agents are doing and you can't keep up.

And security professionals have this problem that they're facing this wave

of security reporting.

And it's great.

I mean, it's good news that coding agents are finding these vulnerabilities.

It's just coming so fast and it's hard to keep up.

Hopefully I'm not terrifying you at this point.

You're not like, oh my goodness, this is awful.

Why am I taking this course?

Don't worry, there's redemption coming soon.

And to state the obvious, these tools can be used by the bad people too.

They can be used by people looking to find weaknesses to exploit.

So we all need to tool up quickly because the good teams

and the bad teams both equipped with the power of coding agents.

Okay, we're down to the last two.

There is the productivity tax.

This is saying that for some people you may find, like I often do,

that coding agents give you a 10x productivity improvement.

I can do something in an hour that would have taken me 10 hours before.

But the problem is that this might introduce a burden

on the other people around me that have to use what I've just produced

and they find it a little bit harder going than it would have been

if I'd written it myself.

And maybe that adds a 10% tax to people's ability to read

and understand what I've done.

But that 10% tax doesn't just apply to one person,

it applies to say 100 people that all get to see the code I've generated.

And this is even more true for things like documents, reports that get generated,

emails that get written.

I've been on the receiving end of multi-page reports that

are clearly generated by an LLM, as I'm sure have you.

And it can be exhausting to read through it all.

And this person, no doubt,

is claiming some huge saving for generating their document in a fraction

of the time. But it takes a long time to read it, and it's heavy-going.

And then finally, one that many of you will relate to, one that I feel myself,

which is this sense that perhaps for some of us,

we have lost some of the joy of our craft.

Many of us love the fact that we were building software, writing code,

and took great delight in the fact that it had so much business impact.

And now it's as if this has been taken away from us.

And of course, there are no good answers to this.

We're all still figuring out how

to navigate through this extraordinary period of change.

But keep in mind that the craft hasn't gone away.

I still code on the weekends, and I love it.

I still enjoy it very much indeed,

and that's still very much available to everyone.

But for sure, the day job has changed radically.

A lot of what I used to do and what I used to enjoy doing

is now handled ably by Claude Code.

But I would say that just as some things that I enjoy have been taken away,

some new things I enjoy have been given to me.

I never used to be able to build frontends before.

It used to be so painful for me.

And now I can do it in a heartbeat thanks to Claude Code.

It really fills in the gaps for me and it allows me to solve problems

that were previously impossible for me very quickly indeed.

So some joys have been taken away, but some new joys have been added to the mix.

But that's just my opinion.

I would love to hear your opinion.

Let me know what you think in terms of how this has changed the craft for you.

For me, there's been positives, there's been negatives, and it's a net positive.

All things considered, I'm very,

very happy that we live in a world with Claude Code.

But how do you feel about it?

Please share it in Udemy.

And so I've just given you 18 different frustrations.

And you might be thinking, goodness, Ed, okay, so what do we do about all of this?

And my answer to you, first and foremost, is you just need to be aware of them.

Having the recognition is the most important step.

If you're aware of the skills atrophy, then you can mitigate it.

You can make sure that people are going through the right kind of training

or you're spending the time each day to go back and understand and remind yourself

of how things work. The awareness is the number one priority.

Be cognizant of the limitations of coding agents.

And the second thing I'll say is that this course will equip you to be able

to mitigate all of these downsides.

That's what we will be doing.

That is the purpose of this course.

Be able to capitalize on the benefits and be able to mitigate the downsides.

It's exactly what we're going to cover.

And to that last point on the slide,

I hope that by the end of the course you agree with me

that whilst some joy has been lost with the advent of coding agents,

also some joy has been added, and it's a net positive.

And with that, this concludes the longest day on any of my courses ever.

The crash course is complete.

And when it comes to LLMs, agents, and coding agents,

you are all on exactly the same page.

We're at the same level.

We're ready to proceed with the Anthropic AI SDLC.

But just before you celebrate that you're already 20%

of the way through this course,

can I remind you that I'd sent you that homework,

that document to read from Anthropic.

You just need to skim read it, you don't need to read it all through in detail,

but you do need to skim read it so you can say you're 20% of the way through

and you are ready for week one, day three, coming right up.

