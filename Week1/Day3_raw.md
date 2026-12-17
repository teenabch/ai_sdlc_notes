And now, the real course begins.

Roll up your sleeves and prepare for week 1, day 3.

Today is a green day, which means it's supposed to be a theory day.

But the way we're going to do our theory is in practice.

We're going to cover the AI SDLC and we're going to cover it by building with it.

But to take stock on where you are, you completed the crash course.

You learned all about LLMs and agents, if you didn't know them already.

And then coding agents, in particular Claude Code.

You might have followed along with your own coding agent,

but we covered it in a whirlwind tour.

Everyone is on the same page.

We are ready to cover the AI SDLC.

So did you complete your homework?

Did you take a look at Anthropic's AI SDLC handbook?

I hope so. I hope you had a skim read.

You don't need to read it in detail because we're going

to put it into practice today and we're going to do it in the Accountable repo.

But hopefully you read all about the way that the Anthropic SDLC covers six stages.

And the six stages sound very similar to the six stages in many SDLCs.

You start by planning, then design, and then build, test, deploy,

and maintain. There's nothing hugely surprising there.

And it's also not surprising that as with many of these kinds of SDLCs,

there's a feedback loop.

That stuff that comes out of maintain, perhaps it's a production bug,

perhaps it's a suggestion for improvement,

that feeds back into a new plan and kicks off the next cycle.

Well, of course, the big point is that the nature of these stages has changed.

It's changed significantly with the advent of coding agents.

In particular, the build stage, that used to be by far the hardest stage,

has become more easy.

And some of the other stages have more focus.

Plan, in particular, where you give your intent and test and deploy.

And overall, it's about the human being accountable and being able

to provide their judgment, their taste, their intent.

And one of the things that you may have seen from the documentation is

that these different stages each have a different deliverable.

And we'll be creating those deliverables today as we go through the Accountable app

and build it out.

And you'll be able to submit what you build as a community contribution.

And you can see what other students do too.

That's going to be your package at the end of today.

We're going to do it all.

Now, I'm aware that a lot of you, perhaps you,

are here for the technical juicy content, for building cool stuff,

and not necessarily for lots of chit chat about practices, processes,

and procedures. And it sometimes feels like an SDLC is a whole lot of that.

But I'm here to tell you that no, this is still interesting.

It's still juicy.

We're going to build something great and we're going to do it

because we follow this process.

And that being aware of this new way of working is part

of now how we deliver technical stuff in this new era.

So obviously the bottleneck is changing.

As I said, it used to be mostly the build.

And now there's more focus on planning, review and test.

Also, today we're going to be following Anthropic's AI handbook.

But I want to mention that Anthropic's process is very similar to all

of the others.

We'll compare them next week,

but you'll see it's basically common practices expressed slightly differently.

So what you learn today is broadly applicable.

You can use this with your own team

and you can even suggest this as something that your team follows.

And even if you're still unconvinced this is interesting and exciting stuff,

then I'll just mention that everything that we cover is based

on what I've actually seen in job postings out there.

This is the material that positions you to be successful

in industry today as an AI-native developer.

So it is essential material.

The role of the software engineer is changing in the wake of coding agents.

We're now getting to wear multiple hats.

We're doing more than just coding.

We're also doing some product management, some release engineering.

Some people describe this as becoming a product engineer.

I think of it as wearing multiple hats, a different hat for each stage.

In the plan stage, you're wearing the product owner hat.

And you bring the intent.

This is where you're doing the intent part of the story.

And the deliverable is the intent.md file.

In the second stage design, you're still the product owner hat.

And this is where you bring your taste.

It's where you create a spec and a mockup.

The build phase is the one that we know the most.

This is where you become the engineer.

And what you bring is your judgment.

Your engineering savvy.

And that is where you create a plan.md and actually get the code generated

with you working hand in hand with your coding agent.

And then, of course, comes testing.

And this is still where you're wearing your engineer's hat and bringing judgment.

And it's where you are running tests, reviewing results,

and doing some testing yourself.

And then in the deploy phase, you are being a reviewer and a release manager.

And this, of course, is all about accountability.

This is where the buck stops with you.

You own this deliverable and you need to make sure that you're satisfied with it.

And of course, a big question is,

does that mean you have to deeply understand all of the technical parts

of it? Do you need to review every single line of code?

And that's a question, of course,

we'll come back to many times during this course.

So the short answer is, it depends.

Sometimes, but not often.

Usually, it's about using your judgment.

It's about checking where you need to read every line.

There might be some parts that do need it.

There might be others that don't.

You can trust the test results.

It's about being the non-technical manager, being the boss.

It's possible to have a non-technical manager that can work with you

and still be accountable for the quality

of what you deliver by asking you really tough

questions. And that is the role that you will be playing.

And then when we get to maintain the final step,

you are back to being the product owner.

It's back to your judgment again.

And you're able to track what's going on in STATUS.md.

That is the full set of the six steps, what hat you're wearing,

and what you bring at each point.

So the amazing thing about today is that we're going to go through

and do this each stage,

looking at how it should work according to the handbook and then doing it.

But there's one thing that we're not doing today.

We're not assuming today that you're working as part of a team

of other software engineers also following a process like this.

We're working as individual software engineers following the Anthropic AI SDLC

handbook to deliver a change.

It's basically stage two of those stages I showed you on week 1, day 1.

This is when you're using a coding agent yourself for your own productivity.

Later, we will get to the model where this opens up

and you're following this process with other teammates around you

to deliver together a bigger project.

And as a reminder,

the product we're going to be building together on this journey

is a product called Accountable and it's a sales CRM, Customer Relationship Manager.

The great thing about this product is it should be applicable to any business.

And you can make it applicable to yours.

Either where you work now, somewhere you've worked in the past,

or perhaps a personal project you're working on,

which is something that could use its own sales CRM.

It's one of these platforms where you track the people you're speaking to,

the leads, the people you might be wanting to sell to,

and then you track them as they move through the pipeline, the sales process,

at each different stage of the process,

all the way through to when they become a deal.

And it contains the kind of dashboards and the Kanban style views

that you'd expect from a great sales CRM.

And over the course of our time together,

we want to grow this into something enormous.

Something which we could really call a business OS.

A platform for running the business side of any company.

But hopefully, your company.

And you have a choice to make.

You can build out this entire product yourself, working alongside me,

making it specialized for you.

Or if you prefer,

you can just catch up with what I do each time using a command like this,

git checkout week1day2-end.

That's the way you can quickly catch up with where I was

when we last left this yesterday.

And just to show you, I've come back into the repo.

And you should too, just to take a quick look around.

I'm looking at Accountable in VS Code.

And I'm going to go and look at the docs in the docs folder right here.

And intent.md is meant to be the original intent

that we have got from a business person, not a technology person.

And if we open it as a preview, you can read about what is the intent.

This is to build an MVP, a minimum viable product, a basic product of Accountable.

The problem, a small business keeps track of its customers and sales

in spreadsheets, inboxes, and people's minds.

Nobody can see the customers we deal with, and we need to have a platform

to do it, a sales CRM that will grow into a full business OS.

So take a look through this just to get a sense of what's involved.

You can just skim it, just get a sense.

It's business level requirements.

I do also have a section at the end that I always recommend putting in here

with success criteria.

Success criteria tell you whether or not something has been built properly

and it's something which an agent can easily check.

Always good to have success criteria.

So this is what we've got in intent.md that we'll be working

with throughout today.

But there are two other files in here.

There is STATUS.md, and that just says the project has not yet started.

And there is TECH_STACK.md, and that has a bunch of technical stuff in it.

Now you might be thinking, hang on Ed,

why do we need to tell it what tech stack choices to make?

Why can't we let the coding agent make these kinds of decisions?

The answer is you absolutely could do.

The reason I put this in here is so that all of us

are basically building against the same general tech stack, the same choices,

so that we can all be roughly in sync and follow the same path.

That's all. You don't need to give it all of these details if you don't want to,

but it makes sense for this course.

And that's why I've done it.

But I've still kept it very high level.

The big picture tech decisions, the fact that we're using Node 26, Python 3.12,

the fact that we're going to later be using a database and Supabase,

that's coming up,

and the fact that we're using these commands to run tests and so on,

and these kinds of tests, that's it, high level direction only,

so they're all following the same journey.

And now we have some good news and some bad news for you.

Starting with the bad news.

Don't hate me,

but working on this project is going to require a bit of Git expertise.

We're going to follow a branching strategy that just takes a little bit

of understanding.

This diagram really shows everything for you.

There is a main branch in that greenish color there

that represents the overall success of the project.

And for each of these sections, we're going to take a separate branch,

in this case, the mvp branch for minimum viable product,

and then you'll be making a series of commits against that branch,

and at the end, merging it back in with main.

So this visual really tells you everything you need to know.

We're going to have an mvp branch in yellow, and we're going to make a plan,

design, build, test, and deploy, commit, and then merge back in with main.

And for some of you, this is super familiar.

This is business as usual.

You use Git every day.

For some of you, this might be your worst nightmare.

And that brings me to the good news.

The good news is that the course repo already includes tons of documentation

for your coding agent about this Git strategy.

And you can just chat with it.

You can just chat with GitHub Copilot or with Claude Code or with Codex and say,

hey, explain to me what's going on with Git.

What do I need to do next?

What is this? Can you do it for me?

And it will do all of that in a heartbeat.

For a coding agent, this stuff is easy peasy.

So, as I say, whether you do it yourself or your coding agent does it,

you're going to have a branch for each major change like today's, the mvp branch,

and at the end of it, we will merge into the main branch.

And keep in mind that I'm going to be then keeping branches for each of the days

so you can always just then catch up to what I did

if you'd rather not go through this process yourself.

And by the way, that doesn't mean that you can't still tweak and refine what I do.

You can catch up to what I've got and then ask your coding agent just to modify it

in some way.

Maybe change the brand or maybe change the business focus or something like that.

So that is another option for you too.

And now there's one more technicality for you.

What I would absolutely love and very much encourage is

that you share your work along this course.

You do it by contributing your various markdown deliverables

to a folder called community_contributions.

And that's the way that you can contribute your work and you can see the work

from other students too.

If you're up for that, and I very much hope you are,

and I'd love to see what you do, then there's one more step for you,

which involves forking my repo.

Forking my repo is really great because it means that you get a copy of my repo

in your GitHub account.

And you can then make changes and push your changes to your fork,

to your version in GitHub.

And then when you're ready, you can do something called a PR,

which you probably know well,

is when your changes get added to the main repo so that you can contribute

to community contributions.

And the way you do that has two steps.

First of all, you go to github.com, the platform, and you go to my repo,

ed-donner/accountable, and you press the fork button.

That makes a copy of that repo in your GitHub account.

And the second step involves running a command on your computer in the repo,

git remote add, and that's telling your repo on your computer that, hey,

you've now got either you can push to Ed's repo,

or you can push and pull from your own fork in your GitHub account.

And most of you are like, yeah, yeah, yeah, Ed, I know how to do a PR.

But some of you might be completely perplexed by this, in which case, again,

I have good news.

Your agent is fully equipped to answer any questions you've got.

Just chat with Claude Code or OpenCode or Codex or whatever.

Ask it to explain and it will and it will guide you through exactly what you need

to do so that you too will be able to contribute

to the community contributions and have your entire repo yourself

to share everything you do.

And now a big moment has arrived.

It's time to go back into the Accountable repo, open a new terminal,

and run this command, git checkout -b mvp.

-b means create me a new branch.

That's going to create a new yellow line like you see there.

It's the branch. It's called mvp.

It's what we're going to work in today.

So we're going to do this together.

I'm right here back in VS Code, back in the Accountable repo.

I've got a terminal open and I'm going to type git checkout -b

to create a new branch, mvp, minimum viable product.

There we go. Switch to a new branch, mvp.

And so it's time for us to follow the Anthropic AI-native SDLC stage by stage.

And while we cover the material,

we will then go and do it ourselves for Accountable.

So the goal of stage one is to create an intent.md.

In our case, we already have one, so we'll be refining it, but generally,

that is the goal.

So in traditional methodologies, you'd often have tickets and user stories.

Perhaps in Jira, you would have a bunch of refinement meetings,

and then you would have a handoff at every step.

You might also have something like a PRD document.

But the AI-native approach is very different.

You wear your product owner hat and you have a collaborative chat with an AI,

with Claude or your AI of choice.

It's you and the LLM discussing the requirements, the scope, the users,

constraints and success criteria.

And it is using that to write an intent.md document.

That is the output of the planning conversation.

And in their playbook,

Anthropic suggests starting with an intent.md with these sections in it.

Although I added in success criteria,

because I always think that's so important.

And these are the same sections that I put in the intent.md that you find

in the repo, pre-populated with some stuff,

so they're all basically on the same page.

It could be starting completely empty and just have that interview

with the product owner.

And then at the end of the interview session,

the product owner makes any final changes and then commits it.

That becomes the artifact that is the deliverable for stage one.

And you might want to keep the Anthropic handbook up on one side and refer back

to it from time to time.

You'll notice that they use some highfalutin language.

They use some grandiose words like proto-spec for intent.md.

And they call these stages, they call them the plays, which is all quite fancy.

I've kept it down to earth here using the common terminology that we all use.

Okay, so it's now time for us to use this with Accountable.

So what we're going to do is, we are not going to build intent.md from scratch,

we're going to sharpen it before we start building by having an interview.

So we are going to ask Claude, or I'm going to ask Claude,

and hopefully you will too, or any coding agent,

please read the document and interview me about anything unclear or missing, scope,

users, constraints, and what success is like, and then update intent.md.

And then we'll answer any questions that Claude has

and then review the changes before adding that and committing it.

Committing it to our mvp branch.

With that, let's go and do it.

So here I am in the Accountable repo.

I am going to launch Claude Code.

There it is. And I'm going to paste in the prompt,

read docs/intent.md and interview me.

And we will see what Claude comes back with after it's done some reading.

So you may have a different experience to me,

but Claude thought for a couple of minutes and has now presented me with a series

of questions. You can see in those tabs that it's got a bunch of questions for me,

which I'm looking forward to answering.

I do want to make a quick side comment,

which is that you may have been wondering which model to choose for this.

Whether you want to choose like a Sonnet class model or an Opus class model.

And it depends a bit on your plan and what you want to do,

but I would suggest the norm is to pick a higher-end model like Opus

for these first couple of stages like planning and designing,

and then use a model like Sonnet for most of the build, for the actual coding.

So with that, let's actually dig into the question.

So this first question, it's a good question for sure.

It's saying, look,

the intent is telling me that you should be allowed to delete entire organizations.

If you do that, what happens to the deals that roll up to the organization?

This is the kind of thing that would come up during refinement meetings.

So look, both options one and two and three are all good options.

And if you get asked this question,

you should pick the answer that makes sense for you for the product

that you're building.

I'm going to pick option one.

I'd like to keep these deals and show them as being unlinked.

That's what I'm doing.

So I'm just going to,

you can choose up and down to select the option you want and then press enter.

So the next question is another good one.

It's saying, look, a deal has on it an expected or actual close date.

When a deal moves to Won, should it automatically update that date?

And I think, yes, it should.

I'm going with yes for that.

So again, I'm just going to press enter.

All right, and the next one's a really subtle one.

I'm so pleased it's raising these.

These are the kinds of questions I think you'll agree.

This is the kind of stuff that gets talked about, again, in a refinement meeting.

The intent says a contact's timeline,

the timeline you have with a particular contact, shows everything that happened.

But you could have activity logged against a deal that's associated with a contact.

Should it show on their timeline?

I think it should. Yes, I think number one.

But I can see you can make either argument, but I'm going to say yes.

And this last question is a bit of a softball, a bit of an obvious one.

I don't think it's a real question.

When a deal moves to Won,

should the main contact go to become a customer by default?

Yes, for sure it should.

It'd be really weird if it didn't.

So that's got to be an easy yes.

Now, the astute amongst you may observe

that I just picked its recommended answer in all cases,

which may likely mean that even if it hadn't asked the question,

that is what it saw as the recommended answer.

It doesn't necessarily mean that that's what it would have built

if we hadn't clarified.

So I'm pleased we went through that dialogue and

that we made those decisions and you may have made different decisions

and they will affect the product.

So I'm happy to have done that.

I'm going to submit those answers.

There we go.

But it's not finished yet.

It did some more thinking.

It said those data rules are clear, but it's got more questions about users,

setup, and more. Four more questions for us, starting with this one.

This first question is recommending a slight change to the way intent.md

is written. It's saying, look,

in your original problem statement in this document,

you're saying no one can see what happened last with a customer.

But the way that you've organized data in this document, it's as if,

if you're looking at an organization, you don't get to see that anyway.

So shouldn't you have a timeline on an organization page?

Seems like a very sensible suggestion to me.

So that's changing the document.

So let's say yes to that.

And it will then change intent.md.

So this next question is a follow-on question to the last set

of questions we answered.

It's saying, okay, you've said it's alright to delete an organization,

leaving a contact with no organization.

Does that mean when you're setting up this data,

it's okay to create one and leave the organization blank?

And it's recommending that we do that, that we have that be an optional field.

Well, I'll have you know, I disagree with that.

I think it should be a mandatory field.

I think you shouldn't be able to set up a deal or a contact without an organization.

So the human has some input.

We're not just going to go with the defaults all the way through.

I'm going to pick number two.

I'm going to override its recommendation and say it should be required.

And that is a good example of judgment right there.

Okay, next question.

The intent has one salesperson using Accountable every day,

but it always starts with sample data and importing is out of scope.

How do they get from the sample data to their own data?

This seems like another softball question to me.

Sure, number one is great.

We'd like it to be able to start empty if they wish.

That seems nice to me.

And then the last one is, I guess, a minor inconsistency.

It's trying to clear up.

It's saying that we want to make sure

that someone non-technical can start Accountable with one command,

but it needs to have some things installed.

But number one is fine.

Node and uv must already be installed.

npm run dev does it all.

That is good for me.

So I'm submitting my answers now,

including the one place where my judgment was different to its recommendation.

Alright, we're on to the final set of questions.

And if you're thinking, this is boring, this isn't technical enough.

Well, I've got disappointing news for you.

This is the new technical.

This is the new technical.

This is a product engineer.

It's gonna get a little bit more technical later, but this is part of the new game.

Alright, this though is a super interesting question.

The intent says each stage has a probability of close,

but doesn't give the actual numbers.

It drives everything.

What should we use? And it recommends that 10%, 25%, 50%, 75%.

That's how likely it is to close a deal at each stage of the pipeline.

And now this is where I get to use some taste.

I actually disagree with that.

I tend to find that these kinds of pipelines are always overly optimistic

for me. If you're a salesperson, you might disagree with me,

but I'm going with number three.

I'm going with a more pessimistic approach.

5% chance of closing new leads through to 70% where in the final stage.

That's what I like. That's what I want for my pipeline.

And now it's asking about the volumes of data.

How massive does it need to be?

And for now, we're going to stick with number one, one person's book.

We don't need to be super scalable yet because we've got plenty of time for that.

And now it's asking an interesting clarification about the process.

It's saying that success criteria says someone should use Accountable end-to-end

in a real browser before it's done.

Who should that be? And the right answer is number one, its recommendation.

It should do it first,

then you and I should do it before we decide if it's good to go.

So that's what we'll select.

And this last question isn't a softball at all.

It's a nice catch.

It says, look, the success criteria that you've listed down there,

they all check that the features are built.

But actually, none of them goes back to the problem statement at the top

and makes sure that that problem statement is sorted.

Shouldn't we have one to cover that?

And I think absolutely.

Good catch, Claude. We should add that for sure.

And so once more we will submit our answers and put it in there

and it includes that one case where I made a different decision

where I applied some taste.

And that concludes the interview that we had with Claude to flesh out the intent.

And it's made a few decisions it mentions here, some things to carry through,

and they all sound perfectly sensible to me.

You can see it's also prompting me that I can just press tab to immediately fill

in commit this as plan intent.md.

But first, I'm going to come over here in VS Code to this left sidebar and click

on this icon right here, which is going to show me what has changed.

And you can see that intent.md has changed.

And if you click on that, we get to see what changed.

Let's remove the terminal so we can see it nice and clear.

And if you go to the top,

you can see that it hasn't changed the problem or outcome as we would like.

The first change comes here under organizations.

It's added in a combined timeline of everything from those contacts and deals.

Newest first. It's put that in to make sure that we

are properly solving the problem statement as discussed during our interview.

And the exercise for you is to go through this,

see what got added in as a result of your interview,

and make sure that you are comfortable with it.

You need to have complete ownership of this intent document.

That's part of being responsible for the intent.

So you need to make sure you are happy with everything here,

and you should add in anything that you want to.

This is your document.

Claude has helped you flesh it out, but you own this document.

It's got to be right, and it's got to reflect your intent.

And it's also worth mentioning that you'll see this wasn't the only file

that got changed. Another file got changed too.

What's that? The other file that got changed is STATUS.md.

It's changed its own status to reflect that the MVP is in planning and docs

intent.md has been updated from the Plan stage interview.

It's follow the instructions in AGENTS.md to make sure that the status is kept up

to date.

But when you're satisfied, you can close down this window.

You can go back to the normal file explorer right here

and then bring back up the terminal like so.

And then we can open up.

You can just tell it that you want to commit this and it will just go ahead

and do it for you. Or you can do it the old fashioned way in a terminal.

So in the terminal, I'm going to do git status just to understand where I am.

There's a couple of files that have changed.

STATUS.md and intent.md, as we expect.

git add . adds it all in.

And then git commit -m "Plan: intent.md agreed".

That is committing my intent.

Stage 1 is complete.

Our intent.md artifact is committed.

And we've moved on to stage 2, design.

Still wearing the product owner hat.

Stage 2 takes us from the intent.md to a spec.md and a mockup.

So we have more detailed documentation on what we're actually building.

And now the Anthropic handbook uses Anthropic's product Claude Design

in particular. I'm not going to use that.

I do like Claude Design.

I have a video on it on YouTube.

But I think that I'd rather keep us not locked into any one vendor

and I'd like you to be able to use whatever coding agent you want.

And so we're just going to use Claude Code normally for me

and it should work the same way on whichever agent you're using.

And this is the first time that if you have project level skills in the repo,

then they might influence what gets built.

And indeed we do have a skill.

We have the brand skill we set up yesterday.

And so that will hopefully play a part.

And the product owner is here to check that the spec solves the problem

that we laid out in intent, that questions are answered, that concerns are resolved,

and then check that the mockup follows the brand and just apply some taste,

apply taste to that mockup.

And again, when I say taste,

I'm not just referring to whether the colors go nicely together.

It's more about that gut feel, that instinct.

Is this UI UX on brand?

Does it feel like that's going to be a good user experience?

It's that kind of product owner perspective,

their viewpoint that we're looking for.

And then the product owner signs off on the spec.md and the mockup and

that would complete stage two.

Those are the artifacts.

And so now it's time for us to do this for Accountable.

We'll start with the spec.

We'll ask Claude to write us a spec.

We'll resolve any concerns it's got.

We'll review it. And then we will commit it.

And as soon as we've done that, we'll then go for the look and feel.

We will ask for three different mockups.

We will pick one of them, record our choice, and then commit it.

So here we are back in Claude Code, back in VS Code.

And now there's a decision point.

Do you start a completely new Claude Code session?

Do you just keep going with this with the 7% of the context filled?

Probably with useful stuff.

I'm going to pick a middle ground and I'm going to compact the context.

So we're still going to continue with the same Claude Code session,

but I'm going to make it as free as possible so that we're starting

from almost a clean slate.

And that's done. It feels nice and clean.

So I'm pasting in my instruction to read docs/intent.md

and write docs/spec.md with the requirements and the design.

Use the brand skill.

Well, the review took about 15 minutes for me and it's just completed

and it's given me a few things to think about.

Let's take a look.

It's saying first of all that there's a problem

that the brand has got five colors but the pipeline has six stages.

But it kept the order,

it did a little swap around with the lost being the reddish color

and Won being the greenish color and that seems fine to me.

And then it's got a question about whether some of the chips are going

to be too small but I expect that's probably fine.

And a few things that will need to be decided before we build.

It's pointing out that if you accidentally drop a card on it to close it as success,

it will cause a bunch of repercussions, which are then hard to undo,

and it recommends we have an undo button.

But I'm probably not going to do that for now, because this is still an MVP,

and we don't want to go too wild on the first version.

And these other limitations seem fine to me for an MVP.

You can't export data, that's fine.

It can only test on a Mac because I'm on a Mac,

but you'll be on Windows or Linux or whatever computer you've got,

so it's going to work great for you.

Browsers, we're currently only saying we support Chrome.

If you want to support Safari or Firefox or whatever, then just tell it.

And then it's mentioning that it is going to need a human to check this at the end,

which is fine.

And then it's saying that it needs a small change to the tech stack document,

which it's saying is wrong, which is that it needs missing npm run empty,

which was one of our questions from the previous round.

And it also thinks it should add something so that it can migrate tables

if they change. That sounds fine.

So I'm going to punch back to it the response.

I'm saying it sounds fine to all of its suggestions that this is fine for an MVP.

And I'm saying please go ahead and make those changes to TECH_STACK.md.

It's impressive that it didn't want to touch that document because we told it

to only change spec.md.

I think I mentioned to you before that in the Anthropic guide,

they suggest having it on plan mode.

But in practice,

people don't tend to use plan mode anymore because these coding agents

are very reliable when it comes to only changing files that they're instructed

to change.

Okay, but I'm sending it back to it.

And you can see I'm very conversational.

I say, yep. It's not as if you have to be too formal with this.

It's a conversation.

It's ongoing interview.

It's less structured than the previous interview,

but this one is still an ongoing dialogue to firm up the spec.md.

And a minute and a half later,

Claude confirms those changes sound good and it's updated its docs.

Let's go and check them out.

So we come into the docs folder and we open up spec.md as a preview

so we can see it. And the first thing to notice is that this is a big document.

Check out the scroll bars down there.

Look at all of this.

A long document.

And you might have on your mind the question,

do I need to read the entire document?

And the answer is that is a decision point that requires your judgment.

It depends on the project.

It depends on the size and scale of the project,

the level of risk and the level of impact if something were to go wrong in the spec.

Ultimately, I am going to be accountable for the quality of this deliverable,

and so I need to take accountability.

Does that mean that I need to read every single line of this document?

Well, in this case, it's an MVP.

I'll have plenty of time to test it.

It seems like it would be over the top to read every single line

of a spec document for an MVP.

But certainly, I should look through the Concerns section,

I should look through the Worth Knowing section,

I should look through the Silent Calls section, all of them,

and then I should scan through the different parts

to make sure I'm comfortable with it.

And that's exactly what I'm going to do right now,

and you should do that for yours.

So the decided section covers the decisions that we just made together

in that chat. That all seems good to me.

The worth knowing is saying that some fonts won't come from Google Fonts

when it runs locally.

That's fine. That we're using a stable drag and drop package

that hasn't been changed for a year, but it's still heavily downloaded.

That sounds good. And the fact that there's no pagination.

So the columns are going to get longer and longer.

That sounds good for an MVP.

And I've just read through the calls that were made

and they all seem perfectly sensible to me.

Now onto the main body of the document.

There is the requirements section.

It's got some definitions.

It's got the functionality in the app, the tables,

adding and editing and deleting and what happens when things change stage

and activities. And then the pipeline and the dashboard and sample data coming here.

And now part two is the design.

Actually, I'm just looking up here.

I just see it under the quality section.

It's really nice. It's got no errors in the browser's console.

This is a great thing to put in there.

All controls can be reached by keyboard with a visible focus ring.

That's just great. It's a nice attention to detail I'm seeing here.

It's got some very sensible things.

All right, part two is the design.

As I say, we've got the architecture,

which is basically what we're expecting from the tech stack.

It's got some information about what it expects to see in the repo

when it's done and the libraries that it's selected.

And I wouldn't be qualified to tell you if these are exactly the right kinds

of front-end libraries it's picked.

I mean, I'm familiar with some of these, but not all of them.

If you wanted to, you'd go off and check, do a Google, get another LLM to validate.

But in our case,

I think we can be reasonably confident that Opus will have made good choices.

The data model is here.

It all looks good from scanning through it.

The back-end rules, the API, so it's laying out the API right here.

And now we're onto the screens, and it's showing us some wireframes.

For how screens can look, just these rough back-of-envelope kind of wireframes.

More information about the visual design with the color choices.

And then it's got a bit of stuff on the language it's going to use.

Plain business English with short,

without exclamation marks and hopefully without emojis, we can but hope.

And then some testing at the end with the fact

that there'll be some human testing at the end of it.

So that's the level of detail that I recommend in the case of an MVP

for a product like this.

But the amount of detail you go into and whether

or not you read it line by line depends on the project, the risk and the impact.

And I can see under tech stack that it has made the change to add in

that line it said it would.

And the status has been updated to say that spec.md has been written.

It's time for us to commit.

So I brought back up the terminal.

I'm going to add a new terminal.

Here it is.

And then inside this terminal, I'm going to say, when it comes up,

git status to see how we are.

Check that there are those three files, the new spec.md and the two changes,

git add .,

and then commit with git commit -m "Design: spec.md".

There we go. We have it.

git status. Let's check.

We are done.

And now I've gone back to Claude.

I'm not going to compact the context.

Just keep going as we are and say,

make three different mockups of the MVP's dashboard and follow the spec.md

and follow the brand skill.

Take a screenshot of each and save it beside the HTML.

We'll let it do its thing.

I'll let it go off and do that.

And I will see you in a second when it's complete.

Well, it completed after 13 minutes,

and hopefully you had the same experience as me, which is very cool,

which is a Playwright browser popped up, Chrome appeared, driven by Claude Code,

while it did its research.

And that was happening, of course,

because we equipped it with that MCP server yesterday, the magic of MCP.

And it has produced three different mockups,

and it wants me to go and take a look at them, and I'll do that right now.

And you'll see that over here in docs, there's a new folder, mockups.

And what I can do is find one of these HTML files.

You can see there's three of them.

I can right click and say show in Finder, reveal in Finder.

It's the easiest way for me to do it.

And then double click right here to bring it up.

And here is the first one.

And this is what comes up and it looks gorgeous.

We've got overall stats at the top with the October stats.

We've got the pipeline stats here.

We've got some charts.

We've got the funnel charts, follow ups and activity.

There's a lot here and it looks great.

Now it's just a mockup, so these tabs don't do anything.

But look, this tab does do something.

It brings up a pipeline, our Kanban board.

And it looks pretty nice.

It looks very fancy.

I like the way it's laid out.

It looks very professional, very slick.

Okay, well this is great as a mockup.

This is just number one.

What are the other two gonna look like?

Well, this is number two.

Wow. Check this out.

It looks more innovative to me right away.

I love the way that this chart with the revenue is really front and center

and then the stats are below it.

A bit less expected than the more obvious stats at the top.

That looks great. This all looks really nice.

But let's see up here.

Do any of these work?

No. But does the pipeline work?

Yes. And it looks kind of similar, but just a little bit neater, actually.

I prefer the more column view that we've got here.

I think this is generally a little bit better in every way that I can see

that it's different.

I prefer that. Let's flip back here.

Yeah, I prefer this.

This looks super slick.

And here is the third one.

Goodness gracious.

Why? I think so.

This is one of those kind of treemap style diagrams where the size

of the deal is shown here.

I mean, I got to say, I think this is really interesting.

The nerd in me loves this, but I think it's probably a bit much.

It's probably a bit too nerdy for most sales teams.

Sorry, I hope I don't insult you if you're a salesperson,

but I don't think you qualify as someone that's going to appreciate the joy

of the treemap. So I think this might be a bit much for my liking.

And this is just a bit too fancy.

This kind of funnel view.

It looks like that's almost a 3D effect,

but I realize it's just trying to show the funnel.

Bit much, really. A bit over-designed, perhaps.

Although this is quite nice.

But yeah, and I see.

This is pretty nice, too.

It's a little bit more over-designed, I would say.

I am quite attracted to this, but I think for me,

the second option is the nice balance between being quite well-designed,

but not over-designed.

But you may get three different options.

You might make a different decision to me.

And that's the joy of this process.

You get to pick whichever one you like.

Alright, but after spending more time on it,

I'm gonna pick the dashboard from Mockup 2,

but I'm actually gonna pick the pipeline from Mockup 3,

because I do think this just looks really superb.

I really do love this.

So I'm gonna go with that,

and I'm just gonna ask it to do a better job with this funnel view,

and make it look a little bit more like the funnel view on Mockup 3,

but in a vertical way.

So I'm gonna give it that feedback now.

And now to make sure we're on the same page, I've asked it to pick mockup 2,

but have the Kanban style from mockup 3 and improve the funnel.

Update its spec.md and make me another mockup and it's working on that right now.

And it's not in the least bit surprising that it nailed it.

This looks absolutely terrific.

Look at that again, the same chart, but it's completely nailed the sales funnel.

That's exactly what I was thinking when I said, as you see in other CRM systems,

it looks great.

And the pipeline, of course, it's taken the one from the mockup 3.

It's done that. It's put that here.

And it's, of course, got the dashboard that is from mockup 2, just as we asked.

Fantastic. I'm very happy with that.

That's the mockup I choose.

And so I'm telling it that mockup 4 is excellent and I select it

and then we will just simply add and commit and then this phase is done.

And I've just checked that the STATUS.md records the fact that we have chosen

that design. And now I'm going to check what's in the repo.

And we can see that the status, the spec, and the mockups files have been added.

We will add all of that to the staging.

And then we will commit with the instruction, "Design: chosen mockup".

That has been committed.

And we're done. On to the next stage.

And welcome finally to the build stage, the stage we know so well.

It's time to take off that product owner hat and firmly put on the engineer hat.

Build stage. Let's do this.

But just when you finally thought we were about to do some coding,

we're going to do more planning.

The first part of the build stage is to write another document, plan.md.

This is the kind of document that you might have started with in the past.

This is one which is actually going to lay out what's going to happen in what order.

And it's going to have these different sections.

What's going to change, the order of work, the risks, and the proof.

How you will know that it's worked properly.

And again, in Anthropic's documentation, they suggest starting this in plan mode,

but that's not so common these days.

I want to write files directly into the repo, not into the .claude directory.

So I'm just going to use normal auto mode, and that is very common.

If you tell Claude not to write code yet, it won't do it.

And this is a big moment for you and me.

This is the moment that we have to show our judgment.

Our judgment as engineers.

We have to use our judgment to figure out how much detail do we want to go into,

how much detail do we want to review,

and what kind of pointed questions do we want to ask the coding agent

to satisfy ourselves that it's approaching this the right way.

And even if you're not technical, you can still ask the right pointed questions.

You can be the boss.

And for me, for example, I don't have great knowledge of the front end.

But I can ask questions.

I can say, I'm not a front-end expert,

but justify to me why you're making this choice.

Explain it in non-technical terms with evidence.

Those are the kinds of hard questions that you have to ask.

So we're now going to go and prompt Claude to read the documents it's done so far

and then write the document in this format.

And then we're going to try and question it

and then revise it as necessary before we commit it.

And once we've done that, it's going to be time to build the MVP.

It's finally time to build it.

And so we will start fresh.

We will make sure we're on the right branch,

clear the session and ask it to build.

And that is when we will actually finally get to writing some code.

And at the end of that, we will commit it.

So here I am. I'm back in the repo.

I'm back in Claude Code.

And I'm telling it now to read the intent document, the spec document,

and write a plan document with the four sections that we mentioned.

Let's go.

And off it goes. Let's see what it makes of this.

It's going to start by reading the documents.

I should hope so. It's then going to write its plan.

I'll see you when it's done.

And it's completed the plan in just under 15 minutes.

And it's gone through and set up eight different phases of delivery.

It's made some corrections to the spec,

but it didn't edit the spec document because we told it

to only change the plan document.

So it's put that in the plan document.

It's mentioned a risk about what happens if you lose Wi-Fi.

That seems very precise of it.

And it only remains for us to check out the plan document.

So here is the plan document.

And again, it's quite a long document.

Let me just scroll through it so you get a sense of it.

There's quite a lot going on with the various phases to be delivered.

Let's take a quick peek through.

Just as we asked, the first section is about files that change.

It mentions existing files that will change,

and then the new files that will come in,

a lot of the scaffolding that will be needed,

the back-end files that will be created, the front-end files that will be created,

and new end-to-end tests that will be created.

And there's some corrections to the spec, as it told us.

It's listed them out here.

Let me have a look at it.

Okay, that seems fine.

Say how halves round up.

See risk 3.

All right, this all seems like the kinds of decisions we would like

to see it making. And then order of work.

Eight phases done in this order.

For each phase, it tells it how to begin work on that phase.

And this is really nice.

You can see that with each phase,

it's put underneath it which requirements are satisfied by that phase.

It's like a traceability that it's got here.

I wonder if it's done it completely.

Now we've got phase one is a shell that runs.

Phase two is the sort of database and sample data.

Then build the API. Then the tables and forms.

Then the record pages and timelines.

The pipeline and the dashboard,

then a finish the build in which it's doing a lot of the testing and the

end-to-end testing. Those make complete sense to me for phases.

Now let's take a look at the risks which is put with the most serious ones first.

The first risk is that a test might wipe real data.

It seems that it's not like that's an issue,

it's just something that could happen.

And so it's put stuff in phase one to make sure that it's careful.

There's a risk about losing Wi-Fi, that's fine for an MVP.

A risk about rounding off by a dollar because of Python and JavaScript

is clever that identified it, but fine for an MVP.

The dragging being slow at 500 deals is fine.

Entering on a card, it's fine.

Could start a drag, okay?

It's good that it's identifying these things.

It's obviously going to try and cater for them.

That's fine.

Interrupted first start leaves an empty app for good.

Okay, these are all starting to get a bit pedantic.

I will read through these and make sure that none of them cause me undue concern.

Okay, they all seem fine.

And then here is the proof section,

which has everything that we'll do to make sure that everything is tested thoroughly.

The end-to-end tests, the unit tests, all of them are covered here.

That seems very good indeed.

And then at the end are the by-hand tests that will be your responsibility and mine.

So actually the one challenge I have is not a technical challenge at all.

It's more of a business challenge that I am interested in this traceability point.

I see that in the plan document it identifies which spec IDs are delivered

at each point. But has it gone back and done the reverse?

Has it gone through spec ID by spec ID and said when that gets delivered

to make sure everything is complete and we have full traceability?

So I'm going to ask it now to make that table for me so I can be satisfied

that all the functionality is indeed getting delivered.

And so it turns out just asking that question did

in fact uncover some problems.

It's an example, I guess, of where judgment worked in my favor.

Just having that sense that that was a good question to ask.

Turns out that it had a script to do this traceability for it,

but it was a bit of a hand wavy script and it made some mistakes.

So when it went through,

it discovered that there was a bunch of things that were missing or incomplete.

And the bottom line is that there was no functionality missing from the plan,

I think is the good news.

The bad news is it had put things in the wrong order in some places

that wouldn't have worked.

It would have discovered that when it was building, of course.

And then some of the tests weren't fully covering all of the requirements.

So there was some missing functionality in the testing.

And that has now all been fixed.

And it points out there's still opportunity for mistake because this

is based on its read of the requirements and the plan.

Fair enough. Okay, one more question.

So I was looking at the way that it's done its packaging,

and I noticed that it looks like it's quite a flat structure

where there's an awful lot of Python modules,

maybe with different concerns in the same package.

So I'm going to say to it,

are you satisfied that the packaging structure is well designed

and a good foundation for the future?

In the back end, there seem to be a lot of modules in app.

I haven't checked the front end.

I don't want over-engineered abstractions or helpers,

but I do want a sensible foundation for future expansion.

That's my probing question.

Let's see if it decides to defend the way it's done it,

or whether it wants to make some changes.

Okay, here's the answer.

No, I wasn't satisfied.

So I've changed the layout.

You were right that app looked crowded.

I mean, I sort of knew that.

And the front end had the same problem.

And I suspected that, although I didn't know enough to know.

The trouble wasn't the number of files.

Fair enough. Plumbing and yeah, okay.

Okay. Plumbing and CRM code were mixed together.

The mixture of concerns.

I did see that.

With nowhere obvious for the ERP work that the intent promises in the future.

Fair enough. So let's see.

It's reorganized things.

Accountable with a CRM.

That seems like a decent approach.

Migrations is a separate package.

Those three at the top.

Fine. And then the front end has been organized.

So it explains here what has changed.

So this seems perfectly sensible.

But I'm pleased to say, it also says that it didn't go too far.

It didn't have things like a separate folder per record type.

It's a common FastAPI pattern,

but it would be way over the top for this project.

I do agree. And then it also says one tables.py, one schemas.py.

That seems perfectly reasonable for an MVP at this point.

So I think that's great.

I think this has got to a better place.

And yeah, I mean,

I don't think it would be a disaster if it had done it the way that it wanted

to do it originally.

It's not like that's a big deal.

But I do think this is better.

And so I'm pleased we've done this.

I'd say this is an example, not of me necessarily having a judgment,

but perhaps taste.

But your taste might be different and that's why it's great

that you're doing this as well as me.

And you should feel free to take it in a different direction.

Take a look through it.

Use your judgment.

Decide how deep to go and then use your taste to correct it where needed.

And then when you're ready,

it will be time to commit and then finally get to it writing some code.

All right, so git status as usual.

And then I'm pleased to see that it's the plan that's ready and that's it

and the status of course.

git add . to stage it, git commit.

I can just paste in what I already got.

There we go. And we have committed.

It's time to build.

So perhaps the time when the engineer, you and me,

adds the most value is the last few minutes.

It's that questioning of the plan and digging in.

That's the new engineering.

What we're going to do now is going to be not a lot of my hands moving.

I'm going to do /clear in Claude Code.

To clear the context, I'm going to paste in the command, implement plan.md,

following its order of work, write the tests in the proof section,

and run them as you go.

Leave the commits to me.

That's it. Claude Code

is off. I will see you in a moment.

Just slightly longer than a moment later.

It's three hours later or so.

I left it running. It's done its thing.

It did an awful lot of testing of dragging and dropping.

That was obviously problematic for it, but nonetheless,

it kept working and it's done.

We've got about 3,000 lines of Python code written,

not including comments and empty lines,

and about 7,000 lines of JavaScript TypeScript, all here in this repo.

Now this is now an important moment for you and me to dig in,

be the engineers being accountable for the quality of this code.

But we're going to do a terrible thing and we're going to skip it.

We're going to come back to this tomorrow with the topic of harness engineering

and putting in place the harness that guarantees code quality.

So I'm going to ask you to look the other way just for a moment.

We're going to commit this.

We're going to move on to testing and see how it looks.

So I use the plus button to start a new terminal.

I'm typing git status to see what we've got here.

We've got quite a lot.

I'm going to say git add . to put everything in staging.

git commit, "Build: the MVP".

There we go. Lots of things have been added.

Okay, that wraps up the build phase.

We're going on to the test phase.

So we're on to the test phase.

We built our application, we need to test it.

And a big part of the test phase is having Claude,

having your coding agent be able to be an effective tester under your direction,

but also having the human doing some testing too.

But the first step is to make sure that Claude has the abilities

to test its own work.

So we want to equip Claude with a script it can run

that will execute the barrage of tests, front-end, back-end, and end-to-end tests,

using Playwright to run those tests.

And then it should produce some kind of report that will be evidence

that it can show us to demonstrate that everything is working well.

And you and I should be able to look at those results and be satisfied

with the output.

And there's some judgment there,

particularly if anything appears to be slightly different

to what we were expecting.

There's a bit of taste, a gut feeling about whether this is good.

And there's certainly some accountability and making sure that we get

to look through the evidence and we sign off on the results.

And I'm showing us wearing an engineer's hat here,

but it's not just the usual software engineer hat.

There's also a QA engineer, a quality engineer involved here too.

And now it's time for the test stage in Accountable.

We're gonna ask Claude to make sure there's one command

that runs all the tests.

We're gonna ask Claude to check the look, compare it against the mockup,

and fix anything material that's different.

And then finally, we're gonna check it ourselves.

And when we've done that, we'll commit one more time for stage four.

We'll then be done. All right, let's go and test.

And we're back in the Accountable repo.

We're back in Claude Code.

We've got our big repo over here.

And I'm going to paste in this command,

which is asking Claude Code to build us a single test.

And make sure that npm test does everything.

I'll see you when it's done.

Okay, it's done. It took a few minutes to do that.

But then I noticed that running npm test took four minutes to run.

And so I asked it if it could work to speed it up.

And to my horror,

that took an hour and a half of it chugging away before it figured out how

to speed it up.

And this is worth a pause because it shows you both the good and the bad

of coding agents.

The good is that when you give coding agents a goal and it's a measurable goal,

something it can evaluate, they are relentless.

They will keep doing what they do in a loop with tools

to achieve a goal until they get there.

And it did.

And the bad is that their tenacity can get the better of them.

It can get sidetracked and go down a rabbit hole.

So I had a moment when there was some glitchy Wi-Fi and it misinterpreted it,

decided there was a problem with the application and spent a huge amount

of time going down that sidetrack until I saw and corrected it.

So that's the kind of thing you have to watch out for.

They are relentless and that can be a good thing or sometimes a bad thing.

All right, now I've compacted the context with /compact and I'm going

to say start the app, use Playwright to compare it with the mockup we chose,

mockup 4, and fix anything material or unexpected.

I added that in there.

Just we don't care if it's something minor or something that is an improvement.

And show me the screenshots.

That's what we'll have it do.

I'll see you in a sec.

Okay, it completed and it's telling me that it's got the files right here.

So let's go and have a look at that.

I'm gonna Command-click to bring that up in a new project like this.

Isn't that nice?

Here are the screenshots that it's taken with a comparison left and right.

So I made it a bit bigger so you can see that.

This is showing the mockup versus the app for the dashboard at one screen size.

This is showing it another screen size.

This is the pipeline and this is the pipeline on the other screen size.

I think we can agree they look pretty similar.

I guess that is a pass.

It did say it had to correct a few things,

had to fix some problems with the widths of different components as the window

is stretched. It fixed them.

This is the result. Excellent.

And so it remains for us to try this out ourselves,

starting with the one command to run the full set of tests, which is npm run test.

That's what it's built.

It's going to hammer my machine because I've had it speeded up.

We're going to kick this off and see what happens.

I will see you in a second.

Well, that was kind of cool.

It was something to see.

My machine went flat out at 100% CPU.

While it slammed through this, it first did a bunch of unit tests.

So it did a bunch of front-end unit tests and then a bunch of back-end unit tests.

And then all of these end-to-end tests with workers running in parallel.

At the end of it, it reported that 337 back-end tests passed, 207 front-end,

106 end-to-end tests, and 7 performance tests passed.

It did give this deprecation notice

that it already told me before I can safely ignore.

So everything is great, done in 1 minute and 17 seconds.

And now, everybody, listen up.

Every so often, there comes a moment of truth in these courses.

And this is a very truthy moment of truth.

We are going to call npm run dev, which is the command, to start the server.

And we will see what happens.

And here we go.

npm run dev, which your coding agent could tell you was the command to start it.

Okay, it seems to have started.

We just have to bring this up in a browser.

It says Accountable is running.

Do we believe it?

Let's go to the website it gave us on running on the local computer.

Let's see what happens.

Here it is.

Well, first impression is pretty incredible.

That animation was everything.

This is nice. Look at that.

So this is the growth in revenue being shown from our test data.

We've got a bunch of follow-ups here.

We've got recent activity.

These are all scrollable.

We've got a sales funnel that looks just like a beautiful CRM sales funnel

and the deals won just here.

This is a great dashboard.

And so over here we have our Organizations tab.

These are all of the organizations with a nice little Edit

and Bin button right here.

Come in and edit it.

Here we go. Very nice.

Cancel. Go over to Contacts.

We see Contacts. We've got a search bar as well.

That's nice. Just give that a try.

Let's type Ortiz. There we go.

There's two Ortizes.

Nice. Andre and Beth.

Both there from two different organizations.

The Ortiz family is well represented.

Excellent. Let's go on to Deals.

And so this is our list of deals and you can see here we've got a value

and a probability of everything.

You might wonder why the expected revenue is blank here

and that's presumably because it's either already a done deal 100% or nothing.

It's lost, no expected revenue.

If we scroll down hopefully we'll see some, yes there we go,

that actually have expected revenue but some of them are running late it seems.

This is just great and it's paginated.

There we go, very nice, very nice.

That is the deals page.

And here we go over to the pipeline.

It looks great. It looks exactly like the mockup.

So impressive. Look at these nice bold headings here.

And now the big test for me is I want to drag and drop.

So you can see the total on Qualified is 420,000.

Let's take this 42,000 deal here and drag it over to the right.

We can choose where we want to insert it.

Let's put it right at the top here.

We drop and this jumps up to 462,000.

That seems like the math is right.

It looks terrific. Terrific.

And there's so much more functionality to experiment with here.

You can come into this one here and click on it and it switches over to deals

and opens up the deal details and you can see the timeline of what happened

which we'd asked for.

And now that we mention it,

remember we said we wanted the organization to be able

to show a timeline too and there it is.

Click on the organization and we see all of the details with a full timeline.

This is just fantastic.

And now it's over to you to go and do some testing yourself.

In particular, go back to the intent document

and reread the problem statement and outcome

and make sure you're satisfied that what's been built meets the intent.

And we'll be digging more into the code quality tomorrow.

But for now, we should Control-C to get out of this.

And now we can do a git status to have a look at everything that's changed.

There's quite a lot.

We will do a git add to stage everything.

And then we will do our git commit.

The test phase is done.

And onwards to deploy.

Well, I hope you like that.

I think that's fantastic.

So we're now on stage five, the deploy,

which sometimes would actually mean to deploy out to production,

which we will do at some point on this course, but not today.

But what we are going to do is make sure

that it survives a robust review process and then merge with main,

which would kick off a CI/CD process typically that would actually deploy this.

And so what we're going to do

is have Claude do a review first against a policy document

that will be our review policy that we'll write.

And then we will review the changes too.

And then someone does the merge.

And it shouldn't be the agent.

It needs to be the human that's accountable.

That's the person that does the merge and raises the PR.

So we will craft this REVIEW.md policy document ourselves.

That's our responsibility because we are accountable for the quality

of what's delivered.

So now we're going to do this for Accountable.

The first step is we're going to write this REVIEW.md,

this policy document about what needs to be reviewed.

And I've got one set aside for you already.

It's hidden away in the course folder under instructions.

We'll find one called week1day3.md.

We'll be able to copy and paste that into REVIEW.md.

Now this isn't the same as coding standards that we're going to get

to tomorrow. This is more about the final review before deploy.

What is our policy?

Then we'll clear the session for the coding agent and ask it to work

on REVIEW.md and carry out its review.

And then we will fix what matters.

And then we will do our git add and finally commit the deploy.

At this point, we will have made a number of commits to our mvp branch in Git.

And it's finally time for us to merge that back into main.

So we will run the checks one more time.

We will switch to main.

We will merge this branch, mvp, and then delete it after it's merged.

And main then has the latest.

And we'll be able to check by doing a git log --oneline.

Make sure that we see the commits that we expect against mvp.

So we're happy that what we're about to merge is what we want.

And just a quote from the playbook, it says,

the agent may act up to the production gate but cannot pass it.

This is our job.

So here we are, back in VS Code, back in the Accountable repo.

I've closed the terminal or hidden it.

Now we're going to go into course, and we're going to go into instructions,

and there's a week1day3.md.

If I do Open Preview to show it to you,

this is the instructions for what we're going to do right now.

We're at Stage 5 Deploy.

We're going to write this policy, and this is the one that I've knocked up,

so I'm just going to take this.

Oh, I can just copy it like that, can't I?

I'm just going to copy it exactly as is.

Into the clipboard, and now I'm going to go into docs, and I'm going to do,

within docs, over here, I'm going to do a new file.

So then within docs, I'm going to write one that's called REVIEW.md.

Here we go, and I'm going to paste in that document right there,

and you see that white blob?

It means I need to save it.

And there, we're done.

And this is your moment to be the human,

to come on in here and make this the review policy that you want.

I'm saying every change needs to be reviewed before it merges.

There's going to be a separate pass for bugs, security,

and then the matching with the spec.md and plan.md.

Anything important needs to be fixed before a merge.

And then it can come up with a few nits,

which is something small that doesn't block the merge

and don't report too many or it can be overwhelming.

So this is an example policy.

You could tweak this or you could write a completely fresh one.

It needs to be your opinion on what you want to see

from a review before we go ahead and merge.

And so I'm back in Claude Code.

I did /clear so that it's completely fresh.

And I'm saying to it, review this branch against main with docs/REVIEW.md,

report only, skip style.

All right, that's what we're doing.

We'll see what it comes back with.

I'll see you in a minute.

So the review is completed and it did have some findings.

It had one security finding,

which is a little bit of a pedantic one about the results of running this

on localhost and something tricky you can do there.

But still, it should be closed.

And then some bugs that, again, a little bit fiddly,

but they are real bugs that it seems

to have found about things like too much data,

what happens if you close something in a certain situation.

So they should probably be addressed.

So, and then a few nits, we will ask it to fix them and then we will test again.

And actually, even the five nits seem like things I'd like to be fixed.

One of them here is that if you do look for the revenue that's been won,

it would surface companies with the name won in their title, which is silly.

So I'm going to say please record these issues in STATUS.md and then fix them all,

including the nits, then test again.

Let's have it do that and I will see you in a minute.

Okay, it's done.

I also asked it to expand its test suite to cover not only these,

but also anything similar applied to other areas.

And it took quite a while over this.

Again, it took about 10 minutes to fix the problems,

and then about 20 minutes to test that it had fixed the problems,

and then something like an hour, maybe a bit less than that, just faffing away.

It got off on a sidetrack about something it thought was broken that proved not

to be broken, but it did find some other problems in theory.

But now you know what we have to do.

We do another /clear to go back here again and we paste in the same.

Please review this branch against main with REVIEW.md.

We go through it again until it's clear.

Well, I did it two more times as it happens

and it has now cleared everything and there's a few nits that it came up

with but they all look very minor now.

So I believe everything is clear and it just tested out fine.

We're in great shape.

Let's do a git status to see what we've got.

We've got lots of files now to commit.

And actually, just before I commit them,

I want to remind you that in the intent.md document,

there is the success criteria section.

And this is the part of intent.md that you should look at for sure,

or we should have done during testing, and you can do a final look now.

There's these ones at the end here, which is where the human needs to review.

That every screen is sharp, modern, and professional.

And yes, I'm happy with that.

Someone new to Accountable with only the sample data can find out

which companies we deal with, our contacts,

what's new or what happened last with a customer and what needs doing next.

Each within a couple of clicks.

Yes, I can.

And then also that the coding agent has used it the way a salesperson would,

and that everything checks out well.

So everything of these three is in good shape.

And also the review has run, and we're ready now to commit.

So I do git add . to put everything in there.

Everything is staged.

And now git status to see that it's all staged.

There it all is. And then git commit.

I can just paste that in.

git commit, "Deploy: review fixes", and it's committed.

And so now it's time to deploy,

which in this case for us is just going to be merging to main.

But in the future we will do more.

Now, I first want you to do git status to understand what's going on here.

You are on and I am on branch mvp.

That was the yellow branch in that diagram.

This is the branch we've been working on.

And now I'm going to run this command, git log --oneline -7.

Show me the last seven commits with one line of information against each one.

Let's look at them. All right, start at the bottom.

So this first commit here is showing stage one, the plan stage,

where we agreed intent.md.

And then next, we have two commits for stage two, the design stage.

We made a spec.md and we selected our mockup, mockup number four.

And then stage three, the build stage.

We made a plan.md and we actually built the MVP.

And then stage four, the test stage is when we had that one command.

And then stage five, the deploy stage is when we review our fixes.

And that is where we are now.

And that's on the mvp branch.

And now is a big moment.

You are going to do git checkout main.

git checkout main. Let me write it here.

You're going to do that without that word at the end of it.

I'm going to do git checkout week1day3-end because I want to leave that for you

in case you want to see my version.

But you're going to do git checkout main.

And now it's switched over to that other branch.

And now, you should be on main, you should see the smaller set of directories here,

not all of your code.

It's as if it's gone.

And now you do the command git merge mvp.

It's saying, I want to take that mvp branch, that yellow branch,

and merge it into main.

For me, I am merging it into week1day3-end so that you can see it too.

But we're going to do that now, git merge mvp.

Let's see what happens.

Here we go. Bam, it's happened.

All of the code that we built in that branch has been merged in.

And now that we've done that, now that we merged,

we can happily run git branch -d, delete the branch, mvp,

because we've merged it in.

You've merged it into main.

Do that, and it's gone.

We have successfully completed the merge.

mvp is history. It's all for you on main.

And so if I go back to this diagram from the beginning,

hopefully now it's crystal clear what's going on.

We followed that yellow line in the mvp branch.

We made those commits and then we merged and we deleted the mvp branch

when we were done.

And so now there is stage six, Maintain, that we won't be covering

in much detail today.

But the idea is that you set up a process where there are events that

are monitored and could trigger some kind of a diagnosis

that Claude would wake up and do.

And if necessary,

that might lead to a new intent.md that might get created as you go back

to a plan cycle and start the whole thing over again.

And believe me,

we're going to be doing that quite a few times over the next few days.

And the handbook describes a typical operations process where there

are scripts that monitor metrics in production.

And depending on how far out of whack a metric goes,

you might either have Claude be called in order to diagnose an issue.

And then if it's far out of whack,

maybe Claude would open a PR or follow a runbook to address the issue.

And there will be a human involved in the loop that will be notified

and will decide whether a fix is needed now or scheduled for the future.

And with that,

the exercise for you is

to wrap up this sixth stage by gathering feedback yourself on the MVP.

Run Accountable and then use it like a salesperson would.

Do it with your salesperson hat on and imagine you're new to it,

trying to figure it out.

See if anything is wrong or missing.

And if so, then tell Claude, here's what I noticed was missing.

Add these to docs/STATUS and then use an ideas section in

which you jot down, add each line.

And then when you've got that added to the status documents,

you have a bunch of ideas that could feed into future plans, then commit that.

Commit it with "Maintain: ideas for later".

And that's your assignment for now.

A bit of testing, a bit of ideation,

working with Claude to get that added in to the status document.

And so with that,

take a moment to marvel at everything that has been built and is sitting

in your repo.

Check out STATUS.md to make sure you understand the current status

and run git status to make sure that everything is clean and look

at things like git log --oneline to show all of the commits.

But maybe you haven't built all of this.

Maybe you've just been along for the ride watching me do it

and living vicariously through me, which is all good.

That is a perfectly valid way to take this course,

in which case you just simply have to run this one command,

git checkout week1day3-end, which is what you just saw me working on right then,

and you will be moved immediately to the version of code that I've got.

So you can take benefit in all of the stuff that I've been doing with Claude

and enjoy looking through the app as it's been built.

And just imagine you did it.

You'd have got basically the same thing.

But maybe you're thinking, hang on, Ed, I did go through everything.

Are you telling me I didn't need to?

Not at all.

If you did go through everything and you built this out yourself

and you followed the six stage process, then this is your moment.

Please package up what you've done and make a PR so

that I can include your documents in the overall repository

and other students can look at what you've built.

And your coding agent is already fully briefed.

You can just ask it to make a pull request

to community_contributions following the agent Git guide.

It will tell you you need to do the push at the right time.

It'll tell you what you need to do.

And then you can check it on GitHub.

Make sure that the PR looks good before you send it to me.

I will accept it. Merge it in.

And your PR will have your complete set of documentations, your intent, spec, plan,

review. You'll have it all in your own folder in community_contributions

and also a README with a pointer to your GitHub repo so that students can come

and check out your version, maybe even use it as a sales CRM.

And so you should now be the proud owner of a beautiful sales CRM,

whether it's the one that I built or one that you made yourself

with your own edge on it.

You've changed it in some way.

You've given it your human feedback along the way.

And you've got a beautiful dashboard, I hope, with a sales funnel.

You've got your organization, contacts, deals, and pipeline just like this.

And I'd encourage you to consider posting about this on LinkedIn.

Post what you've built.

Give your insights, particularly about Anthropic's AI-native SDLC,

and anything you've learned from this process.

And if you tag me, then of course, as usual,

I'll weigh in to make sure you get the most visibility.

And as you gaze with joy at your beautiful dashboard,

this would be another moment for me to mention that if you have a second

to rate the course in Udemy,

it's one of the main ways that Udemy decides whether or not

to show the course to others.

And I would be so very grateful.

And with that, that's a wrap on week 1, day 3.

Congratulations. It was meant to be a theory day, but it was very,

very practical. I hope you agree.

And you are now 30% of the way through the journey.

Tomorrow is the super juicy topic of harness engineering,

and I will see you then.

