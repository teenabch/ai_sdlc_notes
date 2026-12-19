A common criticism people have with projects you build on courses is

that they feel like toy projects.

Like, I don't know, a sales CRM that you build in a few days.

Well, today we move from toy to a real project.

Welcome to week one, day five.

Today is a projects day.

It's also the day that we get to look at subagents and agent teams.

Very hot topics. Let's get started.

A reminder of all of the skills you're building during the two weeks

and the left-hand column is almost complete.

Just some half ticks in there.

Today is about solidifying the skills you've already built.

By the end of the day,

you should be confident at Harness Engineering and working with the AI SDLC.

And again today we will be making two upgrades to the Accountable project.

And we will be doing it in two parts.

Each with its own branch.

We will be making a subagents branch.

We will be doing our harness work to add subagents.

And then the multi-user branch is where we will be adding functionality

and following the six-step AI SDLC process.

Specifically, in part one, we'll be adding two subagents.

A reviewer subagent and a UI checker subagent.

And in part two, we'll be making a change end to end to add in sign-in, search,

a user menu, making everything be more robust, more production ready.

But the big surprise is that today we're going to be adding a real database

to the picture and we're going to be deploying to Render.

We're going to be deploying to production.

So Deploy is no longer going to be on our own computers and it's for free.

All the instructions of course are going to be

in the week1day5.md

and that's what you should open up right now and take a look.

But before I go to that file with you, I want to introduce you to today's topic,

which is about agents and subagents.

And in particular, in Claude Code, there are several ways of doing it.

Most of the other products only have one way and Pi doesn't have any ways.

You have to add extensions.

We're going to be using Claude Code, at least I am,

and I'm going to give you a tour of some of the different ways

that you can have subagents and agent teams with Claude Code.

So it is perplexing, but in Claude Code in particular,

there are many different types of agent functionality.

The most common one, and the one that almost all the coding agents have,

is subagents. And it's the simplest to explain and the easiest to use.

A subagent is a pretty simple idea.

Claude Code is already just a program that makes repeated calls

to the LLM Claude with a context with all of the conversations so far.

But it could also make a separate call to the LLM with a fresh context

with just one task, one thing to do, and some different set of tools.

And you could think of that as a subagent.

It's a separate LLM call with its own context, which could be clearer, simpler,

without all of the history, and with one more specific task.

And when you do it that way, you can call it a subagent.

And you can think of it as a task that the main agent delegates to

with this separate LLM call with a more clean context.

And of course that has pros and cons and we will get to them in a moment.

So what's the other kind of agent?

That one seems like the obvious one.

What else could there be?

Well, there's dynamic workflows.

This is the Claude feature that I teased you with yesterday.

I showed it running.

Dynamic workflows is where you ask Claude to write its own script

that describes how it can carve up the problem into multiple tasks

that can run in parallel, perhaps, using subagents.

And it will write that script and then run the subagents.

And this is more flexible because Claude can decide how the subagents

are created and what they do.

So it's able to solve bigger problems.

But still they need to be well defined in advance.

It can't kind of feel its way through it as time goes by.

And if you've got that kind of problem where you know

in advance how it could be divided up and Claude can figure that out

and write a script,

then dynamic workflows is a really nice approach for the right kind of problem.

And then there's Claude Agent Teams.

Claude Agent Teams is an experimental feature that's been around

for a long time now.

It's been experimental for a long time because it is a bit chaotic.

It's a bit crazy.

With Claude Agent Teams,

one Claude is the leader and is able to create other agents on the fly.

Creates agents to take care of tasks, organizes them,

and they can communicate amongst each other and collaborate to try

and solve a bigger problem.

It's a really interesting idea.

Agent teams is very exciting and has a lot of potential

to solve harder problems than any of the other techniques.

Because with agent teams, there is the most autonomy.

The leader agent can decide how to carve up tasks, how to delegate them out,

how to change things around, depending on what happens early on.

And the different agents can collaborate together to try and solve a problem.

So it's really interesting.

But I'm sure you get the idea.

It's also unpredictable.

It's unpredictable in terms of the accuracy of the result,

in terms of the cost to get there,

and how long it takes.

And there's also another agent feature in Claude called Claude Agent View.

Although, for me, that's a bit more of a gimmick.

It's more of a UI feature.

It allows you to have multiple conversations with Claude happening

and be able to flip between them on the terminal.

But it's not that different to just running separate terminals

and running Claude in each one and clicking between them that way.

It's just a feature built within Claude Code.

Pretty similar. So I put that as separate to the other three.

And finally, there's one other approach called Claude Projects,

which is where you're using Claude on the web.

You're using Claude in the cloud.

And you can have different Claude sessions collaborate over much longer running

projects. And I see that as a bit different,

so I'm not including that in this list.

But they do have it in their documentation as another approach.

And on that note, I will just show you Claude's documentation.

I'll put a link to this in the resources there.

Agents page. Run Agents in Parallel.

Goes through these different techniques in more detail.

Subagents that we'll use in a second.

Agent view is the one that I think is more of a UI feature myself.

I don't really see it belonging on this list.

Agent teams. The experimental feature that's a bit crazy, a bit chaotic.

Projects. The one in the cloud in beta that we won't see.

But you can look at if you want to find out more about it.

And dynamic workflows.

The thing that we tried yesterday.

And on the agent teams page,

they have this great diagram that compares subagents with agent teams.

Just to make it crystal clear for you.

Subagents, so clearly you've got the main agent,

the thing you're talking to in Claude Code,

and it is able to spawn a separate subagent,

which really just means a different LLM call with a fresh context.

That's how it's actually implemented.

But you can think of that as spawning a separate subagent.

It works on a task.

The result comes back to the main agent, and that's it for the subagent.

Agent teams is a much crazier situation.

The main agent is called the team lead.

It works on a shared to-do list and it creates multiple subagents that

are separate processes that all iterate collecting things from the task list,

working on them, and they can send and receive messages to the other teammates.

So it is definitely more chaotic, more goes on.

It can have much bigger consequences in terms of solving harder problems.

It can also go far astray.

Maybe it will take much less time and do much better,

but it can also take more time, cost more, and give a poorer answer.

And so today we are going to use subagents, these helper agents.

There are actually three that are built into Claude Code that's already been used.

There's an Explore one that digs around the codebase,

a Plan one that does research, and a General-purpose one for anything.

And Claude picks subagents dynamically when it thinks it makes sense.

You can also name them explicitly.

And the way you create a subagent is super simple.

There is a folder called agents that you can create in the .claude directory.

And inside that you can put a Markdown file for each of your subagents.

Like this one right here.

The Markdown file has one of these frontmatters, just like a skills file,

if you remember that.

The section at the top called the YAML frontmatter that describes the name,

the description. It can say what tools it's allowed to use,

what model it should use, and more.

And then the details is the prompt that's sent to that subagent.

And when Claude is looking to do a task,

it knows about all these YAML frontmatters,

and it can use that to decide whether or not to delegate to a subagent.

And we're going to create two.

We're going to create a reviewer one, and a ui-check one.

But we're actually not going to write the reviewer Markdown file ourselves.

We're going to ask Claude Code to do it for us.

And we're going to do that right now.

So here I am back in the Accountable repo.

I'm going into the course directory, into instructions.

There's a week1day5.

I'm going to open a preview.

And here we are with our instructions.

And to create our subagents, first things first, we're going to have a branch.

So you can choose.

Either you keep going with main if you're building yourself,

or you can catch up to where I am.

And remember, at the end of today,

you'll be able to catch up with me at the end too.

If you're just going to continue, you do a git checkout main,

and then you're going to do this git checkout -b subagents

to create a subagents branch.

Or if you want to carry on from where I was before, you can do this.

Create a new branch called my-day4, run this command, and then the same.

git checkout -b subagents.

We're now on the subagents branch.

And now it's time to create our two subagents

which we could do by making these Markdown files to describe them.

Or we could just have Claude do it for us.

So I've got a prompt here.

I'm going to copy this into the clipboard.

I'm going to suggest that I use Sonnet as my model for my subagents.

If you're already using Sonnet, you could try Haiku instead to save even more.

Or ask your coding agent if you're not sure.

So I'm going to start up Claude and then we will give it this prompt.

There we go. And see what it does.

And Claude is nothing if it's not diligent.

It worked at this for 20 minutes.

It only took a few minutes to make the agent files,

spend the rest of the time checking them and testing them,

and then gave me a lot of information about what it had done, which is great.

But most important for me,

it has created some files in .claude in the agents directory that it created,

and here they are.

So let's hide the terminal.

Off it goes. So reviewer.md and ui-check.md.

These are two different Markdown files and they have this YAML frontmatter.

The YAML frontmatter, just as with skills,

describes what this subagent is supposed to do.

It gives it a name and this description is what Claude Code will use

to decide whether or not to spawn this subagent.

It reviews changes on a branch or a commit or range of commits using

docs/REVIEW.md and reports its findings.

Now in the frontmatter,

you give it the tools that this subagent will have access to.

But actually you can't restrict these tools further.

You can't say it can't look in this file system or it can't do this.

It can't read the .env or something like that.

And what you can do though, is you can set up a hook to make sure you enforce that.

And cleverly, that is exactly what Claude Code has done.

It's created a hook for us.

It's also set the model to be Sonnet as we asked.

So this hook is going to make sure that before using any tool,

it will call a Bash shell script.

And it's written one in the scripts directory called agent-guard-read-only.

So if you come down to scripts, you will find in here, agent-guard-read-only,

there is a script it's written to enforce this,

to be triggered in a hook every time this subagent tries to use a tool.

And we could have written this ourselves, of course,

and this was the original way to do it.

You create a file like this.

But nowadays, it's so easy just to get Claude Code to do it for you.

And it's written here below this frontmatter.

This is the prompt that's sent to Claude as a subagent when it's doing its thing.

And it's telling it how to review, what to review.

You can see if you read through this that it discovered a problem using hooks.

And so it's already,

it's catered for that in the prompt to make sure

that the subagent doesn't stumble into a tricky problem.

And then it's got more information about what to read.

It's got stuff about AGENTS.md, docs/REVIEW.md.

It's really great. And then how to report the results.

An excellent definition of a subagent.

Better than I could have done.

And then turning to the ui-check subagent.

In the frontmatter it says that this checks the running app

in the browser using the Playwright MCP server.

In the tools that it can use, it had to list out all of the MCP tools.

They get this funny name.

This is the automatic name it gets.

mcp__playwright

And then all of the tools it's able to use to use Playwright effectively.

It's also added in a hook.

It wants to make sure that it only saves screenshots in the right folder.

That was one of our requirements.

And the way to do that is to add in a pre-tool hook to make sure that happens.

And that's what it's done.

But I am going to make one change.

A change it suggested actually in the final report to me.

I'm going to add in here this.

I'm going to also say hey I want you to use Sonnet as your model.

So that it's nice and quick.

We don't want it to take an age.

We don't need to use the top-end Opus for this task.

Sonnet will be just fine.

Alright, I'm now with this going to exit out of Claude Code.

I want to start it again so that it takes all of this changes.

It should now have these subagents and we'll give them a try.

Alright, I'm going to say to Claude Code, start the app, have ui-check

look at the dashboard,

and ask the reviewer to check a particular commit I'm going to give you.

You can just say the last commit, or anything like that, and then stop the app.

So that's what I'm asking it to do.

And I'm hoping it's going to create subagents to do this for me.

It's not just going to do it itself.

So I'll be watching here, so should you, to see what happens.

And you can see that the ui-check has appeared.

And just a moment ago, the other subagent appeared for me too,

but it disappeared too quickly.

I can also see Playwright has brought up a Chrome browser,

and it's testing it right now.

So I've seen both subagents at work.

I can see the ui-check running right now, doing its UI checking.

And I'll report back in a sec.

Well, that was great.

That was successful.

We got a UI check. It ran fine.

It didn't find anything serious.

Found a couple of nits that don't seem like they're anything much to me.

And then also the review did discover a few minor things about problems

with the way that IMPROVE have been written.

So everything worked nicely.

We have subagents. They use a different model.

Sonnet. They seem pretty fast, actually.

And they gave back interesting results.

So we have subagents running.

And with that we can do a git add .; git status.

See where we are.

We've got the two agent files right there and the extra scripts that it added in.

And with that we can do a git commit.

Paste it in there from above.

git commit, subagents reviewer and ui-check.

It'll run the pre-commit hook.

And then we have our subagents committed.

Now, I also have a cheeky little extra change to slip in there,

which is you've seen how good this CI step is.

How we have a workflow that when we push to GitHub, it then runs all of the tests,

including the end-to-end tests, 15 minutes worth of work,

which is a really great control to have in place.

Well, look, just for the purposes of the rest of this course,

just between you and me,

I think we should relax that and have it just run the standard unit tests

and not the end-to-end tests to save us that 15 minutes.

We can always run it ourselves with npm run check locally,

but let's not have GitHub do it every time.

So if you agree with me that you'll let me get away with this,

at least for the time being, and run it manually instead,

then let's ask Claude Code.

Change the ci.yml file so that it just runs check:quick instead

of the full run.

And I'm just going to run that now,

and then we'll have a slightly easier time for the next few days.

Okay, it made that change easily.

The .github/workflows/ci.yml has now, of course,

been updated so that if we look through it,

we should find that it does indeed run npm run check:quick instead.

That is what we like to see.

And so it's also updated its own documentation.

Of course, it's updated spec.md, STATUS and TECH_STACK to make it clear

that that's how it works.

And so with that, we can now go and push this and see how it runs.

So back over in the terminal,

we do a git add . and do a git status just to always check what we've got there.

Excellent. We've got the YAML file and then we've got a bunch

of documentation files.

Great. Then we commit it with the right commit message

and we have our pre-commit hook run.

Make sure everything looks good, which it does.

And so now, what you do is a git checkout main.

It's what you would do. For me,

I do git checkout week1day5-end to go there.

And then I'm going to merge in subagents.

git merge subagents.

And that's going to merge in these changes.

In they come.

This includes both our subagents,

but also the stuff that we've just done to improve our workflows to make it simpler.

And then we can delete that branch with git branch -d

subagents since we've already merged it.

And then all we have to do is a push.

So you do git push origin main.

I do git push origin week1day5-end so that I'm keeping that branch up to date.

Off it goes. That's going to put in the new CI workflow.

It's gone. Now I have to bring up GitHub and see what's happening.

I have GitHub up over here to one side.

Here it is. Go over to Actions.

Refresh this page. See what's happening.

It's running right now.

Leave out the end-to-end tests.

It knows the game. It's on week1day5-end.

It's running right now.

It's in progress. Let's go into it.

It's running. It's been 16 seconds doing it.

It's going to run pretty quickly, I expect.

I'll see you in a sec.

And that completed successfully.

It took three minutes.

Which is rather better than the 14 or 15 minutes from before.

So you can feel free to do that too or not as you wish.

But definitely do be sure to merge in your subagents.

