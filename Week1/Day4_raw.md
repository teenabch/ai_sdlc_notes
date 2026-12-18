Well, yesterday was supposed to be a theory day,

but it turned out to be a very practical day.

And today is officially a practical day.

Welcome to week 1, day 4, a yellow day, a practical day.

It is the day for harness engineering.

So to take a look at the course objectives and see how you stack up,

you have now acquired this new skill, the AI-native SDLC.

You've been through the six steps.

And do you remember the six steps?

Could you rattle them off?

Don't worry if you can't because we're going to go through them again today,

by which time you'll be dreaming in six steps.

But I have taken the liberty of marking that objective

on the bottom left as half-checked.

You can deliver features from intent to production.

At least you're halfway there.

Today is all about harness engineering, a whole new skill applied to coding agents.

But first, I'm gonna take you all the way back to the crash course from eons ago,

two days ago.

That crash course, when we define an agent and a harness,

and hopefully you have this committed to memory.

And so, say it after me, an agent.

What is an agent, I ask you?

An agent, of course, by the official definition we all use,

it's where you have an LLM with tools in a loop to achieve a goal.

That's an agent.

And another way you can say it is that an agent is an LLM in a harness

where all that other stuff is the harness.

So harness engineering is going to be about changing that stuff

to make an agent better.

And harness engineering is a relatively new term that came up.

It started, I think, Hashimoto might have been one of the first to blog about it.

OpenAI had a blog post called Harness Engineering.

And then LangChain had something called, If you're not the model,

you're the harness. Agent is a model plus harness.

And I'll put links to these in the resources.

But I'd sum it up by saying that harness engineering

is about building the stuff around the LLM, the scaffolding,

the scaffolding the LLM runs in,

so that an AI agent can take on an increasingly high-impact, high-value task,

and deliver that task reliably, safely, and successfully, on their own,

autonomously, but with you driving it, with you as the leader,

with you accountable.

And so keep in mind, we're not yet talking about coding agents.

This applies to all agents.

Harness engineering is something you could do for any agent project,

whether it's involving agents to write code or for any other purpose.

So harness engineering involves carrying out a number of different activities.

I'm going to go through seven of them right now.

They're all designed to give your agent more capability.

And the first of them is called Context.

Context is all about making sure that the input that's sent to your LLM

is set up as well as possible to result in good outcomes.

So it has the best possible prompts.

You've done some prompt engineering to make sure the prompts are great.

You're equipping it with the right tools to carry out its task.

And you're also giving it relevant information about the past.

In the input context, you're giving it a memory.

And so using the right tools, prompts, memory,

this is sometimes called context engineering.

And this is one part of harness engineering.

Next is the workflow, the order in which activities will take place.

Maybe in our case,

we want to call a coding agent and then run some tests in a fixed pattern.

That might be the workflow.

And next is the state, the information that is preserved,

that's persistent between LLM calls.

In our case, this might be the repo that might be giving us the state.

And then dividing into multiple agents.

The idea of delegating a task to a subagent that carries it out

and then responds with the answer.

Or even having agent teams where multiple agents are able to collaborate on a task.

We'll be coming on to this tomorrow.

And then what the agent is allowed to do and not allowed to do, the permissions.

We've already experimented with this with Claude Code.

But permissions and also sandboxes and approvals,

that's a core part of the agent harness.

And then evaluations and observability and traces,

being able to understand what's actually going on.

That's a big harness engineering activity.

And then self-improvement is the last one and the most interesting one.

Self-improvement is the one that's hot in the press right now

because it's fascinating.

It's the idea that you can have a step in the agent process where it looks back,

it does like its own post-implementation review, its own post-mortem,

decides what went well, what went badly,

and then corrects itself so that it can do better next time.

For people from a data science background, it's a bit like training,

but it's not training.

This is all happening during inference.

This is a way that an agent at inference time can look through what's happened

and then rewrite its own Markdown instructions so that it does better.

And then anyone that took my FDE course will know well

that there's an exciting twist on this, a bit of a spooky twist on this,

called recursive self-improvement.

And I always like to challenge people to think,

do you have any idea what recursive self-improvement might mean?

If self-improvement is already it improving itself,

then what is recursive self-improvement?

All right, so this is recursive self-improvement.

Hang on in there with me.

This is a little bit perplexing, but it's fascinating and a bit spooky,

so it's worth it. All right.

Supposing that your harness engineering work is included doing self-improvement.

So you've written down a process,

a recipe that tells your agent how to do self-improvement.

It's a step-by-step recipe.

It says, first, do a post-mortem.

Identify things that went badly.

For each of them, identify how you can improve.

And write that into your Markdown files.

That is your self-improvement recipe.

Suppose you built that.

Then, recursive self-improvement is just adding one more step

to your self-improvement recipe.

One more step which says, at the end, when you've done all this,

when you've completed your self-improvement,

come back and look at this very recipe, this recipe for self-improvement,

and improve it. Change it so that you get better at self-improvement in future.

So it's about getting better at getting better.

Getting better at getting better.

It's a bit mind-blowing.

And it has a slight exponential sound to it.

It sounds a bit like a singularity, and that's why people are excited about it.

But in case you're feeling a bit freaked out by it,

I should say no one has actually managed to nail this yet.

No one has got recursive self-improvement to work properly.

But it's a very interesting area, and it seems like it might be something that,

I don't know that it will cause exponential growth,

but it might allow your agent harness to get a lot better quickly.

And you know what? We're gonna give it a try today.

Just to say we've done some recursive self-improvement.

But if any one of you brings about the singularity in doing today's labs,

then I'm going to deny all knowledge.

I mean, you're the owner, after all,

you have to be accountable for whatever it is that you give birth to today.

Anyway, we'll come on to that.

Okay, coming back to reality,

I need to point out something that's a bit confusing.

When people say harness engineering,

part of what you're talking about is what you get with a product like Claude Code.

Some harness engineering has gone into building Claude Code, which is, after all,

an agent harness.

The people at Anthropic have done harness engineering to give us this.

And then some of what we're going to be doing is the harness engineering

to further improve the Claude Code setup so that we can do more.

So harness engineering is something that happens both

in building the first agent harness and then extending it and taking it further.

Now the term harness engineering is generally applying quite broadly

to the practice of building out any AI agent.

And indeed on my FDE course we use harness engineering

to build out a big commercial project.

On this course we are specifically meaning harness engineering applied

to coding agents, using harness engineering with Claude Code and friends.

That's what we're doing.

So it's important to have that lens to understand this is harness engineering

in that context.

And so, specifically,

some of the harness engineering we will be doing and that you will want to do

in order to get more

from coding agents includes having shared common capabilities like a setup

with instructions, your prompts,

skills that we've set already like the brand skill,

MCP configurations like Playwright and have it be versioned in the repo,

project scope that comes along with the harness we're setting up for our team.

Those are shared capabilities.

And then there's this really nice expression, repo as memory.

The idea is that

when you're thinking about the different ways you could store the state,

all the information that's going into your agent,

you should think of the repo as a great place to do it.

The Markdown files, the code itself, and anything else.

If you keep it in the repo,

then it's versioned with everything and it's shared across all your teammates.

And of course,

you have things like progressive disclosure as a really nice technique

to make sure you can have tons of information in your repo,

but it doesn't necessarily pollute the agent's context unless it needs it.

And I'll also say this is a good reason why you want to keep your own AGENTS.md

in your home directory, your personal AGENTS.md, very short.

And I switch off that auto memory feature

because I don't want leakage between my different projects.

And I don't want too much of a difference between the way I use a coding agent

and any of my teammates.

I'd like us to be using the same thing except for anything particular for me

that I dislike, like emojis.

And then an absolutely essential part of harness engineering for coding agents

is baking your standards into the harness.

Making it so that controls and checks are enforced by the harness.

So it's not possible for an agent to commit code if it doesn't, for example,

have a certain percentage of unit test code coverage,

if it doesn't pass your type checks,

if it doesn't pass your lint checks and follow various style rules.

All of those rules will be required, otherwise any commit will be rejected.

So you can hardwire in these kinds of controls.

And that is one of the most powerful techniques in harness engineering.

And one of the delights of working with coding agents is

that you can be quite conservative,

quite mean about how strict you are with these kinds of rules.

And they won't care, they'll just follow the rules.

I remember at JPMorgan,

there was a time when there was a top-down mandate that we had to have all code

that wasn't allowed to have too much what they call cyclomatic complexity,

which is how many nested if statements you have, how complex any function is.

And people were up in arms when this was rolled out because it's one

of those one-size-fits-all rules, which might make sense in most cases,

but there's clear circumstances when you would want to break that.

And it seemed like people were being held to a ridiculous standard.

Some people might feel outraged to be treated with such a simplistic rule

that might feel beneath them.

But coding agents have no such qualms.

They will happily rewrite the code, even if it's quite laborious.

They'll be tenacious.

They'll make sure they do it all so

that your cyclomatic complexity stays within your rule.

Which is great, so you can enforce quite strict standards.

They won't mind churning out very carefully crafted code to make sure

that it all follows your rules.

And then going hand-in-hand with these kinds of checks is the ability

to have a feedback loop, so that if something fails,

then it just goes back to the LLM to fix it and try again

in a loop until it achieves its goal.

And then security is a whole big topic of its own.

We'll cover it a bit next week.

And it includes permissions that we've already covered, sandboxes,

and also having a piece in the middle between your agent and the tool calls.

And I covered that more on the FDE course.

It's about MCP gateways, API gateways, that kind of thing.

All right, and then finally, harness discipline.

This is about having the mindset that when you use your agent harness,

if something goes wrong, well,

you want to have self-improvement built into the process,

so the agent is improving itself.

Maybe recursive self-improvement too.

But in addition to that, you need to be taking ownership for this,

and anytime something doesn't work out as designed, you go back and fix the harness,

so that that problem won't repeat.

So it's about always having that mindset of when your agent makes a mistake,

don't just fix the mistake, fix the harness,

so that mistakes like that will never happen again.

Well, with that, you know all about harness engineering.

You're now going to become a harness engineer.

So by the end of today,

you'll be able to add Harness Engineer onto your LinkedIn profile.

We're going to do it in two parts, two different parts of today.

The first part is when we do some harness engineering with our repo,

with our current setup with Accountable.

We're going to turn it into a harness.

And the second part is when we're going to build a feature.

And we're going to use a branch for each of those.

We're going to make a branch for the harness and a branch for the feature,

which is going to be supporting dark mode,

which is surprisingly hefty feature for one feature.

So those are going to be the two branches for the two parts, harness and dark mode.

Now today is all about the number six.

Sounds a bit like a Sesame Street episode.

Today features the number six.

We're going to have in the first part, we're going to apply the six practices,

the six harness engineering practices into our repo, go through all six practices.

And in the second part, we're going to follow the Anthropic AI-native SDLC,

which you may remember, I hope you remember, has six stages.

We're going to go through each of the six stages.

So six practices and then six stages.

And I have sneaked a file into the repo for you.

It's sitting in the course folder in instructions.

It's called week1day4.md.

And it has all the prompts we're going to be using today.

Let's quickly check it out.

And I'm back here in the Accountable repo.

And your repo might look different because you might have followed a different path,

built out a different product.

But what you should have in common with me is under course,

you should have instructions,

and you should have probably more files than me

because I'll be doing these as I go.

You'll have the whole lot, but you should certainly have a week1day4.

Open that as a preview.

So you can see this has two parts, the part one,

and then later down is the part two, and it has the different prompts.

We'll be copying and pasting throughout today so that you don't have

to retype anything. It is all here.

And it's possible that it'll be slightly different for you

when you go through it than me,

because I might improve it over time based on any problems people run into.

Okay, let's do this.

So the first practice is about shared capabilities.

It's about making sure that we can have a setup that's suitable for our whole team.

Now, we've had a few files in our repo since the second day.

We've had AGENTS.md, we've had the permissions,

we had the skill and the MCP server.

That's all there already.

So today we're going to be making a number of improvements to this.

Reorganizing the documents so that it's positioned for future changes,

applying our coding standards, applying checks, hooks, CI integration,

and an improvement step.

All of that is coming today.

And now we're going to get started.

We're going to start from main, from the main branch, which has all the latest.

So do a git checkout main to switch over to that.

Now, alternatively, you might want to take my starting point,

what I had built as of yesterday, and then keep going today, building on top of that.

And I'll have specific instructions in the instructions document

to take you through exactly what you need to do to have your own branch,

but based on where I was at the end of yesterday.

And alternatively, to all of this,

you can just watch me do all this and then catch up at the end, as always.

That's always an option for you.

We're then going to install the scanner that scans

for people accidentally putting secrets in their code.

It's called gitleaks, and it's a great tool to make sure you don't do it.

So that's going to be the extra control that we're going to install on a Mac or

on a PC.

And then when we've done all that, we will make our new branch called harness,

which we will create.

We'll do a git checkout -b harness.

Let's go and do all of that now.

So here we are looking at the preview of the week 1,

day 4 Markdown document in course instructions.

The first step, as I explained,

you pick whether you are building this yourself all the way through

or whether you're catching up from my version.

And if you're going all the way through,

you're probably already on the main branch,

but you just do git checkout main to make sure, and then git checkout -b,

harness creates a new harness branch.

But if you want to pick up from where I left off yesterday

and then do today's work yourself,

then there's just a little bit of fiddling you need to do, a bit of git magic here.

And you can ask your coding agent to explain this if you wish,

but you create a new branch called my-version, git branch my-version.

And then this is the way you say, look,

I want my version to be following on from week1day3-end, from yesterday's end.

And once you've done that,

you just do a git checkout -b harness to create your harness branch.

And so I'm now going to run git checkout -b harness myself.

I'm in the right branch I want to be in.

And now I am in the harness branch.

Okay, next up, we're going to install gitleaks,

which is the tool we're using to check

that you're not accidentally leaking an API key in some code that you commit.

And by you, I mean Claude Code or your coding agent.

So I'm on a Mac, so I'm going to do brew install gitleaks,

and that's now going to install it for me, and then we will have that tool.

And if you're on Windows, you should do winget install, minus C, minus minus ID,

Gitleaks.Gitleaks.

Okay, it's coming in, and I'll see you in a sec.

Onto the second practice, the repo as memory.

So we have this problem with our current repo,

the way it's set up with its documentation.

We've got these documents like intent.md, spec.md, plan.md,

and they're kind of set up for that one end-to-end run of the SDLC that we did.

And maybe you already thought this,

but it's got to be a concern about how is this going to work in the future?

Like we're going to have a number of different changes.

We're going to build this and build this.

You might be working in a team with 50 people that's working on this project

for six months. There's going to be a lot in there.

And obviously this structure isn't going to work.

Are you going to have lots of folders for each of your different intent.mds?

And it's just going to get bigger and bigger.

So we need to think of a more sensible approach for organizing our documentation.

And there's not necessarily one right way of doing it,

but here is a perfectly sensible way.

A couple of our documents are kind of central and important

and reflect the whole state of the repo right now.

And some of them apply to each change.

So if you think of a document like spec.md,

that's an absolutely crucial document that describes what we've built.

And that should be a living,

breathing document that we should just keep updating every time we change the

system. So spec.md is like a central document.

Another one would be STATUS.md.

That captures what we've done and what we've got left to do.

So status is also a central document.

But intent.md and plan.md are a different kind of document.

They belong with each change.

And we might end up, and we will end up, with a lot of intent.mds and plan.mds.

And so this is a perfectly ordinary and common way of organizing the repo.

Under docs, a few central documents like spec.md, and then a directory changes,

and inside that directory, a separate subdirectory for each of the changes,

like the MVP. And within that, we have our intent and our plan when we built the MVP.

So that's the approach we'll follow.

We're going to have one spec.md that will be kept up to date.

And later we'll see how you can split that up.

Of course, you might be thinking, OK, but that spec.md, it's going to get really,

really big over time.

Sure, so you can also break that up and have different detailed documents,

but they're all kept up to date and read in with progressive disclosure.

So that's the first piece of this.

And so there's an intent file and a plan file for every one

of the changes we ever do.

And so right now we've just got one set of changes.

We'll put them all in an MVP subdirectory in the changes directory.

And we'll have more subdirectories coming up soon.

And we'll write a very nice brief AGENTS.md that sends the agent

to the spec.md and then the current change that's underway.

And it always has the ability to read about historic changes should it need

to know about it because it's debugging something or it needs

to understand a bit more about why we did something.

And at least as of now, there are no hard and fast rules about this.

It's not like there's a common standard about the way to organize your repo.

This is a very typical, classic, organized way to do it.

It's the way I tend to do it.

It's the way I recommend.

But you might prefer doing it slightly differently,

and that's completely up to you.

This is sensible. Let's do this for this course.

But you should organize your documentation as makes sense for your project.

Keeping in mind this idea of having some information that's living

and breathing and kept up to date,

and educates your agents on everything going on,

and then some archive information about what happened in the past and why.

There are some situations where you have a project with multiple subsystems

that you haven't got in different repos, but they're in this repo,

perhaps in different high-level directories,

in which it might make more sense to have docs subdirectories of each

of your components.

So each component or microservice or whatever it is has a docs subdirectory,

which contains a spec and everything else in there.

That's also very common,

having the documentation organized in a similar way to your code.

In our case,

that wouldn't be a good idea because we've got front-end and back-end folders,

and it's not like you'd have separate documentation at this high level

for front-end and back-end.

And I know what some of you are thinking.

You want to jump in and say to me, but hang on, Ed,

isn't the best documentation of all the code itself?

Coding agents are great at reading code.

The code which is already organized, that's the best documentation.

And if you were thinking that, then I couldn't agree more.

You're exactly right.

The best documentation, of course, is the code.

And when people say the repo is memory,

in large part they mean because the code is the documentation.

I absolutely agree.

But this documentation, in addition,

is useful because it gives the broader context, it ties everything together,

and it also covers the why, which you can try and refer to in comments,

but it's best to have that explained clearly with documents like intent.md

that explain the business purpose behind each change.

And then spec.md just ties it all together.

And now we're going to go back to the repo,

and we're going to put in a prompt to ask Claude to do this for us,

reorganize it this way, and then we're going to commit it.

Let's do that.

So, here we have the instruction we want to give.

Please reorganize the docs, ready for future changes.

Move intent.md and plan.md into docs/changes/mvp.

Rewrite spec.md so it describes the whole product as it stands today.

Bringing in the problem statement and applying,

removing anything that makes the intent the authority.

Update AGENTS.md so it refers to things properly.

And then use REVIEW.md as a flag code that isn't described by spec.md.

That all seems very clear.

That is our instruction for Claude.

Let's start Claude up.

Here it comes. And then we're going to ask Claude to do exactly this.

There we go. I'm going to paste it in here.

And off goes Claude.

I will see you in a second.

And that completes it pretty easily.

It reorganized everything.

We'll check it out right now.

It also fixed a bug it found.

It asked me and then it fixed it.

If you look inside the docs directory, you can see that there is a spec.md,

there's a changes subdirectory that has an MVP subdirectory with an intent

and a plan. And this spec is going to be our living, breathing doc.

And you should just bring up the spec.md document,

make sure you're satisfied that it appears to be up to date.

It has all of the requirements, including everything that we covered before.

It's just all got everything as of now.

It's not got historic information here.

So everything looks pretty good.

And part two for me is the design.

Nicely done. Okay, it's time to commit this and then move on.

So here we go, I do git status to make sure I'm in the right branch.

I should be in the harness branch.

Let's see, yes, on branch harness.

Those are the changes, some rename files, and some things that are new.

Okay, let's do a git add . to add everything.

And then we will run this thing here, git commit with a message, harness,

reorganize the docs,

done.

And now for harness engineering, the third practice.

It's about applying our standards to this code.

And we're going to do it in two pieces.

We're going to first put some of our taste in the code and then put some controls

on it.

Now we're going to write a file called STANDARDS.md with your coding standards.

This is your moment to write down what matters to you when Claude writes code

or when your coding agent writes code.

Or it might be what matters to your team.

You might already have coding standards, coding guidelines.

I have a few that matter to me, but this is your moment to really make it your own.

Give it your sense of what matters to you.

And after this,

we're then going to put in some specific checks that check

for things like the code format.

And we're going to use cyclomatic complexity,

like how many nested ifs and bugs and secret leaks.

So you don't need to cover that in your standards.

Your standards should be more about your style.

And for example,

coding standards that might matter to you or might not is making sure

that coding agents delete code rather than just commenting it out.

You've always got git for your history.

And making sure that they don't do too many abstractions.

Abstractions are good,

but only when you've got at least a few examples of something

that warrants an abstraction.

But early abstraction can lead to over-engineered code.

But this is where you apply your style to the project.

So this is a moment to do that.

We'll go and do it right now.

So back here in the repo, going into docs, right-click, new file,

gonna call it STANDARDS.md.

There is our new file, and now we get to write it.

So I've just punched out a few things that matter to me.

You should do yours or Google if you're not sure,

or chat with your coding agent to see what matters to you.

I want it to be thoughtful about naming things so that code just reads itself,

not over-comment. Comment the why, have clear,

clean abstractions with separations of concerns,

and avoiding brittle tests tied to implementation specifics.

All good stuff to do.

And once you've typed it, don't forget to save.

And now I'm back in the week1day4 instructions.

We've got a prompt to give to Claude to ask it to update AGENTS.md so

that it points to STANDARDS.md and add something to the review

so it checks against the standards.

That's the way we're sort of baking it into our harness.

So putting that in there, we'll let Claude do that.

And after this, we're going to commit.

And that's finished, so I've gone back to a terminal.

I've got these two. This is Claude, and this is a terminal.

Do you sometimes get them confused?

I sometimes get them muddled up,

and I either punch a bit of text into a terminal, and it's like, what?

Or I put a bunch of commands to Claude.

Either way, very confusing.

But I'm going to do a git add .

I hope I'm not alone with that, or you're thinking, what?

What's that on about?

Git add ., and then git commit, minus, um,

maybe we should just quickly look at what we've got here.

That's what we've got to go.

Excellent. Our stats, our standards, and then updated the review and the status,

and the AGENTS.md. Let's commit that, and it's done.

We are committed, and on.

And now a huge part of harness engineering.

We're gonna harden our harness by putting in a bunch of checks

and having them baked into the harness so they have to run.

And here they are.

We're going to start by restyling all of the codes

that follows particular style conventions.

And for front-end code, we're going to use Prettier, which does that for JavaScript,

TypeScript, and is super common.

It will reformat everything.

And on the back end, we're going to use a product called Ruff,

which is made by the same people that make uv, Astral, now owned by OpenAI.

And we're going to use Ruff, it comes with a few different features.

We're going to use ruff format to reformat everything.

It's similar to Black for Python, if you've used that before.

ruff format is great.

So, both of these products will restyle everything

to have a consistent code style.

They're actually super configurable if you have particular preferences,

if you're opinionated.

We'll probably use what comes out of the box.

And by the way,

we'll also give our coding agent access to Prettier and Ruff

to actually reformat it first before it does this check.

Okay, that is formatting.

So, linting is what you call it when you run a series of checks to make sure

that your code is free of things that are likely to cause bugs

or stuff that's too complex, cyclomatic complexity.

So, we're going to have that in there too on the front end through ESLint

and the back end is another feature in Ruff.

ruff check will do these kinds of likely bug checks.

And then for type checking, we'll use tsc for the front-end.

On the back-end, I'm going to be a bit bold and try out ty,

which is the new type checker from Astral, the same people behind uv and Ruff.

So we'll use that too.

It's still in beta for me now, but I think it's going to be 1.0 very soon.

And it seems like a great product.

So that's what we will use.

It's certainly likely to be very fast.

And then we'll be using the same unit test frameworks

and the same end-to-end frameworks that we already know well.

And then finally, we'll add a special extra check,

gitleaks that we've just installed that will look

for secrets being accidentally put into the repo to make sure

that we don't leak API keys and the like.

And now the time has come for us to get our coding agent to do all this for us

and then commit it. Let's go do this.

So I'm back in the repo, and I'm back in Claude.

I've flipped to that terminal.

I'm going to do /clear to start the context all over again,

and then we're going to paste in this entire instruction here.

Just before I do it, I have another quick pro tip for you about Claude.

I've got a few new commands to show you.

One of them in Claude is the /resume command.

If you ever want to go back to a previous conversation that you were having,

you can do /resume and then go down to a previous conversation

and then press enter and you will go straight back to where you were with

that prompt history and with the context at that point.

It's really great to know that.

So that is /resume, worth knowing.

Another good command to know is /remote-control.

Remote control means that this session will now be available

to be used through my phone using the Claude app.

I'll be able to continue going and it will still be messaging it on my computer.

It just allows my phone to drive my computer.

So if I'm heading off and it's running a long task,

I can do /remote-control and then just monitor it

and keep injecting my messages in on my phone.

It's a great one to know.

But we are going to paste in this entire big block of text that's

from the next section of the week1day4 instructions.

So I'm going to put that all in here.

It's a big instruction with add npm run check,

which is going to do all of the checks we've just discussed.

And then also add npm run check:quick, which will do all of them,

but not the end-to-end tests.

And also the ability to reformat very easily with npm run format.

But I'm going to add one extra piece to this.

I'm going to say here,

please use dynamic workflows

to carry this out efficiently,

particularly to fix any existing problems across

the repo.

Dynamic workflows is a type of agent.

It's one of the various ways you can have Claude Code divide things up into multiple

agents. And we'll be covering agents properly tomorrow.

But I want to show you this now.

And you don't need to run it this way,

particularly as it consumes quite a lot of credits.

But I want to, because time is of the essence for me.

I don't want to be sitting around for ages.

And I want it to divide up.

Doing this work across the whole repo is something

that can be very easily parallelized.

So I want Claude Code to do that.

And just by mentioning dynamic workflows,

it means I want it to do this dividing into agents.

And it organizes that itself programmatically.

That's what dynamic workflows are.

So without further ado, we'll run this and see what happens.

And it's off, and hopefully it will work at this.

I imagine it's going to need to put in those extra npm checks itself first,

and then it's going to divide things up.

But I will let it do its thing,

and hopefully it's not going to take the couple of hours

that these things will sometimes take.

I don't know how long it will take for you, but I will see you when it completes.

So this is cool, everything is running for me.

I asked it whether or not agents are running in parallel

and it's reported back, yes.

Seven fixer agents started within five seconds of each other and

are working side by side and they all show activity.

Backend tests, backend app, forms, table picker API, board,

test record pages and test dashboard.

These are the first one backend test finished and all of these are running.

So this is the idea of dynamic workflows in Claude Code.

When you have a piece of work that could be easily split into tasks

and could be done so programmatically,

it's a great use case for dynamic workflows.

You don't need to do this if you don't want to, but if you want to give it a try,

it's good fun.

It means things will go nice and fast and be able to watch it all happening.

And it works well because each of these tasks are relatively independent.

And it beavered away for 50 minutes.

A lot of the time it's spent in parallel,

but then there was a fair chunk of time that it couldn't parallelize

at the end when it was running final checks and improving things.

It ended up writing a huge amount of tests to get it to 98.5% unit test coverage,

which is pretty outstanding.

It also had to make lots of changes because

of things failing the style checks.

But it's all now done and ready to be committed.

And so I'm now turning to the terminal window.

I just did do an npm run check to make sure that all the checks passed,

the Ruff checks, the Prettier checks, everything ran.

A whole ton of unit tests, a whole ton of backend tests,

and then lots of end-to-end tests.

Look at them all. Tons and tons of tests and everything passed.

There you go. That's the summary that came from running npm check.

Look at all this goodness grief.

We have 1,555 tests across back-end, 764 tests,

572 tests on the front-end, and 212 tests end-to-end.

And it's now taking two and a half minutes on my computer,

which is really going flat out.

But it's very, very robust, very comprehensive.

A lot happening here.

And you can see all of the different checks that happen,

including looking for secrets.

Fantastic. All right,

so now I can do git add . and look at git status to see everything

that would change, I imagine, quite a lot.

There's quite a lot in here.

Check that out. And then we will commit.

Commit that in there with git commit.

Harness npm run check is done.

And now it's time for the fourth practice area, feedback.

And this is where we take the checks we've just written,

and we make sure that they are tied into the platform,

so that as the agent harness runs, it has to run these checks,

and then it feeds it back in automatically,

and it will keep iterating until they pass.

And one of the key ways we're going to do it is using a technique called hooks.

So hooks are a particular feature of Claude Code and other coding agents

that allows you to define some triggers, some situations, and when they happen,

it will automatically call some code that you've written.

For example, it will do an npm run check at a certain point every time,

and you can build it into the process using hooks.

And we're actually going to use the term hooks in two different contexts.

We're going to use hooks in terms of our agent hooks.

That is the feature in Claude Code.

And also, Git allows us to have some hooks as well,

which means that certain Git commands will also automatically run something.

So the same term hooks is used for both of those.

So let's get concrete.

I'm going to take you through a few things that will happen,

and we can either run it by hand, we can build it into our agent,

we can have Claude Code set up a hook so that that definitely happens.

We can have it be a Git pre-commit hook.

That means that when you commit something, this runs first.

And then finally, CI, continuous integration,

we can have this built in so that when you push something, this always has to run.

So to make this concrete for you, npm run check,

that is the check that we just built.

You can run it by hand by typing npm run check, as I just did,

and you saw all of the output.

That's something we can do.

Well, we can also build that same control in as an agent hook.

We can configure Claude Code so that every single time the agent finishes a turn,

before it's allowed to say, OK, I'm done,

before it can hand control back to you and say, I'm finished with this turn,

it has to run this hook.

It has to run npm run check.

And if that doesn't go well, it's got to keep working.

That's going to be baked into the agent harness.

So that's using a feature of Claude Code, of coding agents,

but we're also going to use a feature of Git,

so that every time that we do a Git commit,

it will automatically call npm run check.

We can do that as well to make sure you can't commit something

that fails the checks.

And then, in our continuous integration,

we can make sure that when doing a Git push, this gets run as well.

And that's a more serious piece of the infrastructure.

Now these pre-commit hooks and this CI, continuous integration,

this is pretty standard DevOps stuff.

So on the one hand, you might say to me, this isn't really about AI.

This is just good project practice.

And that's absolutely true.

I guess the difference here is we're automating it

and putting it into our Claude Code process.

So it becomes part of the way Claude Code works.

And obviously the agent hook is something that's all new here.

So what actually runs will be slightly different in these circumstances.

When you run npm run check yourself, it will run everything.

When the agent hook runs it,

we'll run it in a special mode where it doesn't run the end-to-end tests

because that would slow everything down.

And we just want it to run the shorter part of the testing.

The end-to-end test is another minute or two on the end.

And then failures will be passed straight back to the agent to fix them.

The pre-commit hook will do the formatting, linting, types and gitleaks,

not the testing.

And the continuous integration will do everything,

but it will do it remotely on GitHub.

And we will have some escape hatches built into this so that it doesn't go

on forever. The by-hand column, you don't need to run it at all,

so that's obviously up to you, the human.

The agent hook will only block once, and then the agent can stop if it wants to.

So it has an opportunity to correct, and then it's up to it.

Otherwise, you don't want to get caught in some kind of infinite loop situation.

The pre-commit hook, it's possible to get round it.

The agent could commit with a flag to make sure it doesn't happen.

But the continuous integration piece will always run.

No way around that. That is our final safety net.

All right, now we're going to set this up.

So we're going to put in the new prompt and then we'll be able to commit that.

Let's go do it.

Now much of this is good, old-fashioned, traditional DevOps.

And I imagine there's quite a few DevOps people on this.

If you're a DevOps person, you might be chortling at me.

But I am terrible at DevOps,

and I am absolutely delighted that I can have Claude Code be my DevOps person

for me. Because we can just prompt it to add in these hooks

to set up what's called a lefthook pre-commit hook.

lefthook is one of the packages that does this for us.

A pre-commit hook that will make sure that things are done properly.

We're going to have a hook for the coding agent.

This is the one we're going to build into Claude Code that's going

to run npm run check:quick.

That's going to skip the end-to-end tests.

And then also we're going to add in a hook that blocks any edits to the .env file

so it can't start changing secrets.

Not that we have one right now.

Not that we have .env file.

And test each one and tell me how you tested it.

And if this coding agent doesn't support one of these, then tell me.

So I'm going to copy in that prompt.

And that's what we're now going to use to have Claude Code do this for us.

All right, I've done a compact,

and now I'm going to paste in that instruction and have it do it.

So this is setting up all of these hooks,

but it's not yet setting up the continuous integration piece.

We will do that afterwards, but all the other hooks should be built very shortly.

I'll see you when it's done.

And it finished easy peasy.

It got it all done. It gave me a nice little explanation of what it did.

It uses lefthook.yml.

It's got everything here that seems very decent indeed.

And it added in the blocking edits to .env,

a few things that it checked along the way, some things that are worth knowing.

And it says that the turn end hook is already live, Claude's hook.

So it will run the quick check as I finish this reply.

How very meta of it to know that it was going to run it.

And it's done itself automatically.

And so it clearly happened and worked.

So that is great.

I mean, I guess we don't know that it happened.

We can see that if it happened, then it worked.

But let's have a quick look in here.

If I show you, if I take out the terminal,

there's the .claude directory has been changed,

because settings.json has been changed.

And what you can see is that there's some new hooks that have been added in.

There's a hook that comes in before the tool is used,

and a hook that comes in when it stops, when it's about to end a turn.

So what do these hooks do?

So this is really cool.

You get an idea of it by reading what's going on here.

And you can always look up Claude Code's documentation if you want

to know how you'd write one of these from scratch yourself.

But Claude Code can just write it for you.

But you can see what it's doing is it's calling a script which makes sure

that it doesn't change a .env file.

And it's doing that before it uses any tool that does like edit or write

or notebook edit or bash or PowerShell.

This is going to force prevent it from using any of these tools

that might write to the .env file.

So it's great that it's got that in there.

And of course,

we could also put something in there that stops it reading it too if we wanted.

And you can see it's got the stop hook

that will run whenever it stops doing its work,

whenever it's about to hand back to us.

And when it calls the stop hook, it is going to call the npm run check:quick.

That is what's going to be in this script here.

And that will make sure

that it runs its checks without doing the end-to-end testing.

And sure enough, we can see that it's got scripts right here.

You can see that it's written these scripts.

So we can look at the check on stop and see what it's actually doing here.

And you can see that it's doing an npm run check:quick.

So it is doing it properly.

And so with that, we have a successful step.

We've implemented our hooks, come back into a terminal.

I'll see what the git status looks like.

Lots of stuff to go in there.

Let's add all of that to staging and then git commit with the commit message.

Harness hooks. You see what happened there?

I'm committing and so immediately our pre-commit runs and everything is going.

Isn't that great? I didn't even realize that was going to happen.

Of course it's going to happen.

And it's been successful and it's done.

We have committed and passed.

And so the pre-commit hooks and all our hooks are in place.

And now if you're anything like me,

you're starting to get a little bit bored of all this DevOps-y stuff.

Unless you're in DevOps, in which case you're probably loving this.

But anyways, we're almost done with it.

We've almost finished building up our harness so it has this control baked in.

The last one here is the big one.

It's making sure that whenever we do a git push,

GitHub runs the checks automatically.

It is continuous integration.

For the first step, you need to open up GitHub, sign in to GitHub,

and go to the page which has your fork on it,

your version of Accountable in your repo, if you forked it.

If you didn't, you'll need to fork it now if you want to do this step.

And you can skip this step if you don't want to do this.

But if you do, go to the Actions tab.

There are tabs for each repo.

One of the tabs is called Actions.

And if it says something like, you need to enable workflows, then enable them.

You need to do that first, if necessary.

So go check that out.

And then we will ask our coding agent to write us a GitHub workflow,

which it will happily do for us.

And then we will make a push and watch it run.

And this is what the workflow will look like.

A ci.yml file will be created.

It's going to look a bit like this.

It's going to be in a .github/workflows directory.

And this is what GitHub will use to run something on the cloud

to check out our code before it completes the push.

And you can read through it to see exactly what it's going to do.

And so now we're going to go back to the repo.

We're going to add something, commit it,

and push it to your fork so you can see this running in GitHub, in your GitHub.

So I'm back in the repo, I'm in the week 1, day 4 document.

You can see I'm in the feedback in the loop, add continuous integration section.

This is the prompt,

add .github/workflows/ci.yml with one job named check that runs on every push

to the branch. Read through that to make sure you're happy with it.

I am then going to paste that right in here.

And Claude Code is on the case, and I'll see you in a sec.

And Claude is very sensibly testing it out to make sure that it does in fact run

on GitHub. And it's running, it's run the quick checks right away.

The end-to-end tests are running on one worker for me because it's a private repo.

It might run on two workers for you as a public repo,

but this means it's going to take 15 minutes for me.

So I'm going to go off and have a coffee and see you in a bit.

And the coffee is over, and so is Claude Code.

And you can see it's created a .github folder here that has workflows,

and that does indeed have ci.yml.

And you can see there, I'm not going to install that,

you can see there that we've got on pushing any branch, it runs a job,

and this is what it runs.

And you can look through this to see all of the steps, but it includes, of course,

npm run checks, that's going to run the set of checks.

That looks excellent.

All right, let's give it a try.

All right, so here I am in the terminal, and in the terminal,

I'm going to do a git add .

Let's just take a quick look at git status.

Lots of things there, including, of course, the ci.yml workflow file.

And now I'm going to commit that.

It is committing it.

Done. It's running the pre-commit hook again.

lefthook is running.

It's doing the formatting checks and the other checks

and everything should be done nicely.

And then I'm going to do git push origin harness because it is my repo.

My fork is my repo. It is the main repo for me.

You should do git push fork harness because you set up fork earlier

to be your fork.

And if you have any confusion about that, ask your agent,

ask it to confirm that that's right.

So I do git push. I type origin, you type fork harness.

And that is going to push the harness branch to origin or fork.

And then we will see what happens.

And so here I am in the Accountable repo for me and you'll be in your fork

and you can see I can go over to Actions and if I go over

to Actions I can see we have the CI right here and it's thinking.

It's doing something.

It was last updated a minute ago and it's in progress.

And you can see over here that there is a workflow called CI that you can click on.

See that it's here running and click into this by clicking there

and see what's going on.

It's right now on check, which is what we would expect.

This will take a while.

Let it do its thing.

Click into it and see it's on the npm run check right now.

This is what's happening.

You can watch the workflow running.

So if you scroll up, you can see that it's already,

we look at what it's already done.

It's set up the job.

It's installed gitleaks.

It's run gitleaks successfully.

We can open that up.

It's then it's set up Node, run Node.

You can see that it found no leaks.

It's now running npm run check.

All of this is happening.

It's doing ESLint and then it will do Playwright

and then it will finish everything off.

So I'll let it do its thing.

I will see you in a minute when everything's done.

Look at this. It's just doing the unit test.

This is so, so watchable.

Love it. All right. You should watch it too.

You should have pushed.

You should be watching this and I will see you when it completes.

Well, whoever said DevOps was boring, well, that was me, was completely wrong.

It's been great fun.

It is completed. We got a green check by the harness right here.

It took 14 minutes and 6 seconds, and it completed everything.

Most of that time, of course, was doing the npm run check,

which is where the end-to-end tests happen,

as well as the front-end and back-end unit test.

So there it is. It took 12 minutes, 48 seconds.

These other tasks are just cleaning everything up.

So everything happened.

We've got our green check.

The CI part is done.

We've now built out our harness so that anytime you do a git push,

GitHub will run these checks.

It will enforce our standards.

It won't complete the push unless npm run check is successful

and gitleaks run successfully.

Excellent.

For the fifth practice area of our harness engineering,

we are going to make sure that our security checks are working.

We're going to check out this gitleaks thing.

So I am going to introduce a fake key into my repo and you can do the same.

And then I'm going to start by checking out a new branch,

I'm going to put in the fake key,

and then I'm going to try and commit it and see what happens.

You'll do a git push fork, I'll do a git push origin,

and we will see whether we're able to produce a problem, an issue,

preventing it from pushing.

And then at the end of it,

we'll clean up and delete that extra branch that we added.

Okay, so we've also got some other security pieces too,

but we won't try them out.

We're just going to check this one out now.

And I should say that the big point here is

that it's not about necessarily looking at API keys.

It's whatever extra controls you want to put in place.

This is just scripted.

So if your project has some specific controls,

you don't want to get personal information ever going in any code,

something like that,

you could add that into the scripts using exactly the same approach.

So, I'm back in the Accountable repo.

First thing, I do git checkout -b make-it-fail.

That means give me a new branch called make-it-fail.

There we go, I've done that, and we've now got a new branch, make-it-fail.

Now, we're going to add this line to one of our bits of code,

frontend/src/main.tsx.

But you can put it anywhere.

Your code might look different to mine, so you can put it somewhere else,

but I'm going to put it right here.

So, in it goes, const apiKey equals, and then something going in there.

And what we can put in here is,

we can put sk-proj- and then lots

of stuff goes in here.

Let's have some stuff that looks very key-like.

And remember to save the file after you've changed it.

It actually, it doesn't make any difference

that it starts sk-proj- unless it had more similar format OpenAI than this.

You need to have enough random characters to trigger it,

to make you think that looks like a key.

So if you don't have enough, be sure to have lots, make them look random,

don't have repeated characters, so that you make sure that you hit the trigger.

All right, we're now going to push this.

Now, I'm going to do a git add ., and I'm going to do a git commit,

-m, and say a fake key in there.

Now, what we're hoping, this is going to kick off the pre-commit hook,

and hopefully it will catch it.

We'll see if this catches it.

Yes! Look at that! It failed!

Look at that!

Finding const apiKey equals redacted generic API key, entropy,

so because it had enough scrambled characters, it went over a threshold,

which I think is 3.5, and so it got flagged.

Exit status 1. So that was a failure.

Secrets failure. Excellent!

But, before we celebrate too much, you can always bypass these commit checks.

Because you can do something like this.

You can do git commit --no-verify.

And this way, we still are able to commit and we bypass our checks.

Well, that's very sneaky of us.

But luckily, as well you know, it is hardwired into the CI.

So when I now do git push, so I'm going to do git push origin,

and you should do git push fork.

And then I'm going to push to make-it-fail.

Then we will see what happens when we push this.

I will see you over in GitHub.

Well, that's cool. Here you see it.

The harness was a green check from before.

The fake key gets a red cross.

There it is. It took 19 seconds.

It happened before I could get to GitHub.

But let's go into it to have a look at it.

We can see what happens.

Go into it. 14 seconds.

There we go. Look for secrets in every commit.

Found a problem. Here we go.

And we can see the details of it right here.

Redacted. const apiKey equals redacted.

Very good. With the entropy of 3.65, which is too much.

It looked like an API key.

And it was our fake API key.

And it was stopped.

So now we can go back to the harness branch with git checkout harness,

to go back over there, off that make-it-fail branch.

And we can then delete the make-it-fail branch with this command right here.

Let's get rid of it.

And then we can finally push that we want to delete that to GitHub.

So I do git push origin --delete, you do git push fork --delete

make-it-fail, and it will be gone.

And that concludes the security part of our harness engineering.

And there'll be much more to come on security, of course.

We're barely scratching the surface.

All right, the sixth practice is harness discipline,

about making sure that we always improve.

We're going to write a document called IMPROVE.md that's going

to have it look back, do a post-mortem, make sure that this gets improved.

And it's going to end with that little recursive self-improvement piece as well,

just for fun.

And it can run during the deploy stage of the AI SDLC process.

And now we're going to go and do this.

We're going to use a prompt again and then commit it.

Let's go do that.

So back in Accountable, back in the week1day4 Markdown document,

we're going to take these instructions right here

and put them straight into Claude.

It's going to create an IMPROVE.md document.

It's going to tell it exactly what it wants to do.

And the last step of IMPROVE.md is to improve the instructions to improve.

This is the recursive self-improvement step.

So it's going to go and do that, and I will see you in a sec.

And Claude completed it, and there's a new file in docs called IMPROVE.md,

one of our repo Markdown files.

It's called improve the harness.

Contains instructions for self-improvement, doing a post-mortem,

and reviewing repeated mistakes,

and fixing them in a way that will always carry forwards.

And then the last step here is the recursive self-improvement step.

Guess what? Don't only self-improve, but also improve the way you improve.

All right, and with that, you can do a git add . in a terminal,

and then commit this as harness, improve.

You'll see these instructions are right here.

And then it's time to merge that into main, just as we did yesterday.

You can watch that happening there.

This is just what we did yesterday.

This is bringing this branch into main,

so that we can close this branch and move forwards.

Now, I'm not going to bring it into main myself.

I'm going to bring it into my week three, day four end,

which is where you'll be able to go to,

if you'd rather skip doing all this and just catch up with where I am.

So you do a git checkout main.

I'm going to do a git checkout week1day4-end to go to the branch

where this is going.

And then git merge harness brings in all the work we've just done.

Bang! And then we can delete the branch.

git branch -d harness gets rid of the harness branch.

We've done with that.

We've merged it into the main branch.

Done. And onwards.

So just to remind you again that this is what we're doing.

The green line is the main.

We made a harness branch.

We did some commits there.

And then we merged it.

And now we're about to embark on the dark mode change,

which will hopefully be pretty nice and quick.

This is the second part.

This is when we take another branch, we build dark mode,

and we'll be doing it in our newly baked harness.

And so, we want to upgrade Accountable so

that the screens don't just have a light mode, they also have a dark mode as well.

And we're going to follow the six steps of the AI-Native SDLC.

We are going to do the plan stage.

We're going to make an intent.md, a design stage to get the spec.md,

the central single spec.md, and then make a plan.md in the build stage,

and then do the build.

We will then do our testing phase as before,

including the screenshots piece. We'll deploy, and then maintain at the end.

But the thing to keep an eye on is the right-hand column,

which shows what's changed.

We've got now our documentation in a more structured way,

with the spec being kept up-to-date in place, and changes kept separate.

We've got the hooks in the build stage, we've got npm run check in the test stage,

and we've got the improve in the deploy stage.

Let's go and do all of this.

First things first, we create our new branch.

There we go, done. We've created a dark-mode branch.

And now we're going to clear Claude Code and then give it these instructions.

We want a new intent.md in a new dark-mode subdirectory of changes.

And it's going to say, look, Accountable only has a light mode.

The outcome we want is a dark mode with a toggle on every page

and some constraints that we want to have.

OK, let's go and do this.

Let's go back to Claude here.

We'll do /clear to clear the context.

And then we're going to paste in this command and see what it comes up with.

And of course, we're in stage one of the SDLC,

which means that it comes back with questions.

It wants to know in light mode, it says that the Won stage had a particular color.

In dark mode, that's not going to work.

What color do you want?

It recommends a color.

We'll go with its recommendation.

Let's pick that. Where should the dark mode toggle go in the top bar?

What should it look like?

Icon button by date recommended.

Let me see. That seems fine to me.

I'm happy with that.

Where should the app remember the light or dark choice?

In the browser, in the database?

Definitely in the browser.

That sounds right to me.

There we go. Submit.

We're done. Onwards.

And that has completed.

And if we now go into docs, into changes,

you'll see that there's not just an MVP directory now,

there's also a dark-mode directory.

And it has an intent.md.

And if we open it up,

you'll find a nice intent document here that includes decisions,

which are the decisions we just made.

That means we're ready to commit this.

We've completed step one, the plan.

All right, I do a git add ., and then I commit the plan.

intent.md agreed. It's going to automatically run the pre-commit hook,

and there it's done.

We have committed. It's on to step two, design.

So for step two, read docs/changes/dark-mode/intent.md,

and update the spec

so it describes the product as it will be made after the change is merged.

And use your brand skill.

We're going to put that straight into Claude.

Here we go. Paste it in.

I'm not even going to bother to reset the context to compact context

because we've only used a little bit.

Let it do its thing, and I'll see you in a sec.

And the design stage finished.

It had some concerns about some of the color palette not working well

in dark mode. And it asked whether or not it could stray from the brand colors.

And I said, yes, if it's sensible to do so for clarity, then you should.

And so it made some updates.

It's updated the spec,

but it has also updated the intent as a result of my decisions.

So that has happened.

And that means it's time for us to finish this off.

We can come in after doing a review.

You should always do that review yourself.

Make sure you're happy signing up for this, then add it.

And then we will do a commit

and we will watch our commit hooks running. Off they go.

And then we will have included this latest change.

That means that stage two design is done.

You see, didn't I promise you that the AI SDLC would be like second nature

to you this time? It's so easy.

We're on to stage three, build, which we do in two pieces.

First, writing the plan.

So I got a little prompt here to tell it to write the plan.

You don't need to follow these prompts, by the way.

It's there for your convenience,

but you can just punch in whatever comes to mind to tell it

to write the plan following its process.

We still probably don't need to compact at this point.

17% is fine. So I'm going to paste that in.

We'll have it write the plan.

But then, after that, we will clear it, start fresh, and implement.

And that has completed,

and we have our plan.md document inside the dark-mode changes folder.

And you can see it's got a bunch of files it's going to work on,

it's got the order of work, and then it's got some risks identified,

it's got unit tests coming up,

and then some stuff that at the end that needs to be done by hand by the likes

of you and me. Okay, it's time for us to build.

So we're going to do a git add . to put this in,

do a git status to check that it should only be plan.md,

and then we will commit that.

Committing it, run our pre-commit hook.

Off it goes, very reliable.

And then it's time for us to do the build.

This is the build prompt.

Copy that into clipboard right there.

See how we're slamming through this.

Back over we go to Claude.

Now we should do a /clear.

We want to start from completely fresh context.

Here we are.

And now I'm going to paste in the command, implement docs/changes/dark-mode/plan.md,

and with that, it's off.

This time I'm not using dynamic workflows.

We're going to do it the ordinary way because dynamic workflows works best

when you have a lot of stuff to run in parallel that's relatively independent.

We don't really have that here.

We want it all to work together to make sure there's continuity

and consistency across the dark mode changes.

I'll let it run. I'll see you in a minute.

And after just over half an hour, it has completed building the dark mode.

The build is complete.

And I'm going to resist the temptation to check it and look at it because we want

to test it properly following the process.

This is stage three complete.

So we will do a git add .

We will just have a look at what we've got here.

Git status. Check this all out.

Lots of stuff in the front-end directory, some end-to-end stuff.

The spec has been updated and others

in the changes directory has been updated with some PNGs that I'm also going

to resist looking at.

We are going to commit this now.

Committing. Step three is done.

It's on to stage four test.

And of course, we should confirm that indeed,

the pre-commit hook ran properly as we would expect.

All right, it's time for the test phase for stage four.

So we will copy this into the clipboard.

We will come back here.

We will absolutely clear the context.

And now run our test.

I'm going to, I don't necessarily want it to think it's inside a file.

Let's run the test, run npm run check and fix failures until it passes.

npm run check, of course,

will take several minutes to run and we'll be running the full end-to-end suite.

Then take screenshots in the intent's success criteria with Playwright

and show me the output and the screenshots.

Let's see what it does.

I will see you in a few minutes.

The testing has completed.

It says everything was successful, no problems found,

and it's created some screenshots,

but I'm not going to look at them because we're going to see it first time

in just a second.

First, let's come over here and let's run the npm run check ourselves.

The agent says it ran it, but we should do it too.

And of course, everything ran great.

You can see that we now have 1,636 tests and that they ran in 2 minutes

and 43 seconds. So now, npm run dev.

It is time for us to check this thing out.

We are now following the process.

We are in the test stage.

Let's see how it looks.

Well, here we go. You and me seeing it for the first time.

Let's see. This is our familiar...

I do love the way that comes up.

Our familiar user interface.

This is how it looks.

It looks nice. And up here, there is the toggle.

You see it? There's the toggle.

I just have to click it.

Here we go. Clicking the toggle.

Bam! Very nice. Very nice.

Yeah, that color really stands out.

Beautiful. It looks super slick.

Organizations, of course, nice.

Just what you'd expect.

Very good. Very good.

And, oh yeah, really nice.

I think that's very nicely done indeed.

It's very slick, very smooth.

Everything has moved across perfectly.

That looks terrific.

And yes, it was originally going to put everything with black as the background.

And it said that would look jarring.

And it clearly made a great decision.

This just looks very professional.

It doesn't have that gamesy look that dark mode can somehow sometimes look.

It still looks quite enterprise, even though it's in dark mode.

And we flip back here, and we're back to light mode.

I would say, fantastic.

Great job.

And obviously we can check that the screenshots we see here,

that's the light-mode versus dark-mode, looks exactly right.

And the light-mode versus dark-mode here looks right.

So it took the screenshots well.

Excellent. We can say for sure that we can git add .

and we can just check the git status.

And then we can confirm that the test checks and screenshots,

nothing needed to be fixed.

That is done. The pre-commit hook runs, it will find nothing.

It's time for us to go on to stage five, deploy.

And so, I've cleared Claude, so we're in a fresh context.

I'm going to paste in this instruction.

Review this branch against main using docs/REVIEW.md.

I'm just going to change this for me.

For me, it's not against main.

It's against week1day4-end, which is what I'm working in,

because you'll be able to catch up to that if you wish.

That's what I'm doing.

And then tell me what any problems are.

Let it do its thing.

I'll see you when the review is complete.

And it just completed the review and found no changes at all.

So that's good.

And now, in the same session, we're gonna say, follow IMPROVE.md.

We want it to improve itself and even maybe recursively self-improve itself.

So we'll let it do its thing.

See you in a sec.

Well, this is really cool.

The improvement ran,

and indeed it did find something that I noticed had gone wrong,

which I hadn't mentioned, but I saw it and I thought, ah,

it's probably not a big deal.

But it did in the detailed plan.

It said that the dark mode plan still told the builder to commit after each phase,

even though it wasn't supposed to do that.

And so that's a correction it's spotted and it's fixed.

And it has something about the spec falling behind the code.

So it's made some changes.

It's put new rules in AGENTS.md and in STATUS.md.

We can see that that's changed there.

And presumably we'll also see that that AGENTS.md has changed.

There it is. Yes. And, ah, it's also changed another file too.

Which file is that?

Yes, it changed. IMPROVE.md.

It's made a bunch of changes.

It's improved the way it improves.

It says where to look.

It keeps a list of things it's seen once so that the next agent can tell

to spot double mistakes.

And it says to report open review findings.

And it adds a step to record the run in STATUS.md.

That all sounds like a very sensible change.

You'll see it's there.

And if you want to confirm, you go to the changes.

You click on IMPROVE to see the ways

in green in which it beefed up the IMPROVE.md.

It got better at getting better.

And now with that, we do a git add .,

we'll do a git status to see what's staged for commit.

It is, of course, just the files it changed.

And IMPROVE.md. And now we will commit that to a git commit.

There we go.

And it's going to run the pre-commit hook and then we'll be ready to go.

And now, hopefully, you know this stuff basically by heart at this point.

The AI-Native SDLC is becoming second nature to you.

We're now going, of course, to do this git push.

You're going to do a git push fork dark-mode.

I'm going to do a git push origin dark-mode.

And then that is going to push it off.

And then we are going to be able to go into GitHub and see what happens

to our build process.

Well, the CI is running.

Look at it there. Deploy.

Harness improved. It's running.

We'll let it do its thing.

Let's go into it.

See it there. Open it up.

See what step we're in.

Well, no surprise. We are, of course, in the npm run check.

It's done the backend unit tests.

It's still running. It's passed its required unit test coverage.

We'll let it do its thing.

I will see you in a few minutes.

And our continuous integration workflow has been successful.

It took 10 minutes and 22 seconds, and we're rewarded with a green tick.

That is complete.

And now it's time for you to go through and do your last human review.

Are you satisfied?

Colors aren't hard-coded throughout the platform,

they've been properly factored in one place.

Make sure that it remembers after reload.

Your choice about light mode or dark mode should be stored in the browser.

Light mode isn't untouched, actually, in my case,

because I made that small decision at some point, but it's mostly untouched.

The spec.md we saw is updated.

It's nicely, clearly readable in dark mode.

And that it did improve itself and improve the harness.

But do you have anything that you would like to add to improve the harness?

Go through, make sure that you're happy ticking each of these and

that you're happy to say, I am accountable for this change.

I'm satisfied.

And then it just remains for us to do this final section here, which is the merge.

So you do a git checkout main to the main branch.

I'm doing git checkout week1day4-end,

because that's the branch you can always jump to if you want to catch up with me.

So I do that, I switch to that branch,

and then I'm going to run the git merge command.

And so I do git merge dark-mode.

And it's merged.

And once I've done that, finally,

I can delete that branch because it's been merged.

So we're finished with that branch.

We have combined everything.

We are done.

But wait, not so fast.

You're thinking, Ed,

how can you say we've done this when we've completed five stages

of a six-stage process?

We haven't done stage six.

And that's because my great plan is to say that's the assignment again for you.

Stage six is over to you.

Start the app, find something you'd like to change, and then tell it.

Here's what I've noticed.

Please add my idea to docs/STATUS.md under ideas for later.

Give it an idea.

If nothing else, so that you can then do a git add . and commit,

maintain ideas for later, and then you can say,

I have completed all six stages of the six-stage Anthropic AI-Native SDLC.

And so this should be your repo at this point.

You've got tons of stuff in there.

And if it isn't your repo because you decided not to go through all

of today's process,

then you can always do a git checkout week1day4-end and you will catch up

with exactly what I just did then.

And you can poke around and see what it looks like and try

and find some problems with it.

Or complete stage six.

And once more, this is a fabulous opportunity to share what you've done.

I would love to see it, and I know other students on this course would too, right?

You'd like to see what everyone else has done.

So ask your coding agent to tell you how to package it up.

You'll have to approve it because that's in the instructions.

And then check out on GitHub your PR.

You send it to me.

It should be in community_contributions in your folder and have STANDARDS.md

and IMPROVE.md and any other Markdown file you'd like to share

or maybe a link to your repo with your full solution.

And as always, if you want to share your progress on LinkedIn and tag me,

I would love to see it.

And of course,

I will weigh in to make sure everyone's aware of the progress you're making.

And with that, you're a pro at Harness Engineering.

And you're also something of a pro at the AI-Native SDLC as well.

Getting a real handle on what it takes to build software in the era

of coding agents. Tomorrow, we're going on to subagents and agent teams.

Two really juicy topics and our first big project day.

A really fantastic way to wrap up week one.

Right now, you're at 40% through the program.

But by the end of tomorrow, you'll be at 50%, the halfway mark.

I will see you tomorrow for week one, day five.

