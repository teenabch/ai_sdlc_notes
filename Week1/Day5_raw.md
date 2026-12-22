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

The advantages and disadvantages of subagents are probably quite clear to you.

The advantages, of course,

it saves context because only a summary comes back

so it doesn't pollute the context of the main agent, which is convenient.

It allows for more focused, precise tasks that can result in more accuracy.

It can be a way to save money if you use a cheaper model and time

if you use a faster model.

And you can select the tools which allows you to have greater security.

Also, just the fact that you're using potentially a different model

with a different prompt gives this ability of a different opinion,

like diversity of model response that can lead to better outcomes.

And finally, the reuse idea that it allows you to be able

to reuse good subagents across your projects like the reviewer subagent.

And the main negative, the one that upsets everyone, is that they can have amnesia.

That because they just have this focused context,

they don't know the rest

of the conversation you've already been having with the main Claude.

And also they don't know the conversation you're having with other subagents.

And so they have this limited memory,

which means they can apparently forget a problem you've already fixed

or something that happened before.

And that can be galling when it happens.

And then I just told you that these subagents are faster and cheaper,

potentially. They can also be slower and more expensive if they don't work well.

So when you start them up, they might have to do some more research.

They might have to read REVIEW.md, for example.

And they have to do that every time because they're starting fresh.

And so that could result in it being a bit slower, potentially,

and also costing a bit more.

And so there is that unpredictable element.

It should be faster and cheaper,

but it's possible for it to be slower and more expensive.

But if you think subagents sound a bit hairy,

then they're a walk in the park compared to agent teams.

Agent teams can be wild, to say the least, as anyone that's done my AI Coder

course will remember from the end of it.

But agent teams is when you have this team,

this lead and teammates that work on it,

like that diagram I just showed you from the Claude Code website.

And they can be faster, they can solve bigger problems, they can do more,

as I keep saying.

But obviously, the problem is they can be much more expensive,

and they can be much less reliable.

The outcome can be worse.

And look, they should be faster.

It should allow multiple threads to be happening in parallel.

It should work well, but sometimes it can be slower.

One of my practices for this took ages.

So you just don't know.

I recommend for today that you build in a single session.

You don't use agent teams.

You just use a single session with the subagents that we set up.

But I'm going to do an agent team so you can watch and see what you think.

And if you want to, you can do it with me.

And just as we saw in Anthropic's documentation, it looks like this.

The lead works a shared task list.

The individual agents can all do things like work on the sign-in screens,

the search screens, build a menu.

Each one can work independently on its own task.

Maybe it's organized this way by task.

Maybe it's organized by front-end, back-end, and DevOps.

It's up to the lead to decide how to carve up the tasks most efficiently

or carve up the responsibilities.

And this feature of Agent Teams is considered experimental

and it's off by default.

You need to turn it on by setting an environment variable,

CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS to 1.

And then you can use it.

And that's what I will do.

Now another topic for today is something I promised you would come up,

which is that it felt a little bit icky that we were putting all of the spec

for our whole project in one file, spec.md,

because that didn't sound totally scalable if that were to be our living,

breathing document.

And so in a larger project, it would be typical to split up your spec.md.

You would have one overall document spec.md that has a short summary

and an index. It would always be read and it would be referred to in AGENTS.md.

And then you would use progressive disclosure.

And then you have detailed documents, for example, in a subdirectory specs.

So you have docs/specs/

and then each document like pipeline.md with details about the pipeline.

And that will be referenced in spec.md so that the right agent can discover it.

And so that really goes hand in hand with the other structure we've got.

We've got already a subdirectory called changes that has a record of each

of the distinct changes that we made with the intent and the plan document.

So now we have changes with the sort of history of all the changes we made

and specs is as of now kept up to date but divided up by different components.

And for the ultimate in detail, of course,

you'd expect your agent to look at the code and the tests.

That's the code is the ultimate documentation.

The repo as memory means that not only looking at Markdown files,

but also the code itself.

And there's a quote here from Anthropic

from a blog post they have called How Claude Code Works in Large Codebases.

The root files should be pointers and critical gotchas only.

Everything else drifts into noise.

If you put the same stuff in a very long AGENTS.md,

then it just becomes polluting the context and you start to see degraded performance.

This is a nice structured way to do it.

And now I have something deliciously simple which is going

to take our product to the next level.

It's been working against a local database.

A SQLite database which means it's cheap and cheerful running on your computer.

And that's no good for a proper project.

We don't want this to be a toy.

So we're going to use Supabase.

Managed Postgres database in the cloud as our database that your product will use.

And also Supabase comes with authentication.

So you can have proper users that can log in to Supabase and be able

to use the product.

We're going to use user authentication and database in the cloud with Supabase.

And it's completely free.

So we're now going to go and do a few things.

We're going to create a new project on the free plan of Supabase

and get the database password for our project.

We're going to get something called the session pooler connection string

from a screen in Supabase so that we can log into it.

And we're going to get something called the project URL and the publishable key.

We're going to get that as well.

And we're going to create the user that will be able to sign into Accountable.

The user that we will set up and make sure that that's ready to be logged in as.

And we're going to turn off the function

that allows new users to sign up because later we're going

to deploy this out there on the internet.

And we don't want anyone coming along and signing up

for your service unless you want to.

You can turn it on if you want to.

And then we're going to put three lines into a .env file,

which you'll remember is a file we made sure our agents can't write to.

And it's going to look something like that.

These three are going to be in there.

So, now let's go and get this done.

So I'm back in the repo and I've gone

to the course directory instructions week1day5.

I'm looking at it right here.

Part 2. First of all,

we're just going to do this git checkout to make sure that we're

in a new branch and it's called multi-user,

which is going to be what we're doing now.

And now we're going to set up the Supabase account.

So first of all you go to supabase.com.

Super with an A. supabase.com.

Here we go. This is supabase.com.

You will want to do a start your project like a sign up flow.

I'm going to do a sign in flow because I've already got an account.

And the first time you come in,

no doubt they'll ask you a few questions to identify yourself

and then there'll be a new organization screen.

Create a new organization and call it whatever you want.

I call mine Ed Donner Research that I just made up and come on into it.

And this is where you can create a new project.

You can see I already have a few.

And then press New Project.

I think you get two free projects if you're using the free plan.

So if you've already got two and you're on the free plan,

you might need to delete one of them or you might need to pay, but hopefully not.

And then come on in and first thing to do is come up with a project name.

I'm just going to call it Accountable.

There we go.

And now here's something important for you.

You need to make sure when you type in the database password here,

it should be something long and random, but consist of letters and numbers only.

No fancy characters.

No stars, dashes, and things like that.

Just keep it simple.

For a reason that might become clear later, keep it easy.

We're going to have it.

It's going to be in some URLs, and you don't want that to have fancy symbols,

or it's just harder.

So keep it simple in there, long and simple,

and then pick the region that's closest to you.

And then leave the rest of this as the defaults.

Don't touch this. That's all fine.

You can actually turn that last one on or off as you wish.

It won't affect this project.

But just make sure you keep track of this password.

When you've typed it in, copy it to your clipboard.

Keep it to hand. We're going to need it in just a second.

Do that and then press create your project, which will be free for you.

It's going to cost me $10 a month and I'll see you in a sec.

And this is what you should see.

This is a created database, a Postgres database running in the cloud.

It's called Accountable.

And now press this Connect button at the top here.

Go over to Direct Connection String and choose Session Pooler.

And then scroll down.

Scroll down here to Connection String.

You see that there.

Now make sure if you just copied your database password into the clipboard.

Paste that somewhere.

Keep track of it. Have it somewhere.

And now copy this to the clipboard.

And paste that wherever you're keeping your password.

If you look at this string here.

This is a URL. You'll see in the middle of it is your password in square brackets.

And in a minute we're going to have to replace

that including the square brackets with your actual password,

which hopefully has only got letters or letters and numbers.

Because it's going to go in a URL.

That's what we're about to do.

And now, just one more thing to do, and I know this probably feels a bit hokey.

Come up to the top of this sidebar.

Go over to Framework.

And in Framework, pick Vue.js.

That will be fine.

And then scroll down, and you should see these environment variables here.

There's two of them.

And you want to copy both of these environment variables into your clipboard.

And now, paste them wherever you've kept the other two.

The password and the URL, the connection string.

So you'll now have a total of four things in there.

The password, the connection string,

the VITE_SUPABASE_URL and the VITE_SUPABASE_PUBLISHABLE_KEY.

All four of them, you should have to one side.

Alright, now you can come out of this and now it's time to go to authentication,

which is over here on the left.

You have to hover over here to open this up over to authentication.

And this is the users of your product.

This is where you're using the other part of Supabase, the authentication part.

And this is where we can add a new user,

someone who's going to be able to create new user,

someone who's going to be able to use your product.

And now you put in your own email address.

I'll use mine at edwarddonner.com.

You can always feel free to email me and say hi, should you wish.

Put in a password.

Something in there that will be quite simple.

And you should also keep track of this password too.

This is the only other piece of information.

You need this.

Whatever email address you've used and the password you've got right there.

And then have auto-confirm user ticked so that it doesn't send you an email

that you have to confirm and all that.

And that is then going to create your user.

And here we are. We have the user.

That's me. One more thing to do is go over here in authentication.

Click authentication.

Go to Sign In / Providers and turn off user signups.

Otherwise, new people might discover your website after we deploy it and sign up

for your product, which you probably don't want just yet.

But you can have it on if you do want that.

But that's what I suggest you do next.

And oh, I nearly goofed there, which shows you how easy it is to mess this stuff up.

Did you see there was like a pop-up window here a second ago?

And it meant that I nearly missed that you also have

to press Save Changes right here.

That is easy to miss.

You have to turn off this switch and then press Save Changes or it's not saved

and you'll still be able to have users sign up.

And then it should say successfully updated and you're done.

And now I'm back in the Accountable repo.

Come over here to the File Explorer.

Go all the way down to the bottom of your files.

Right click and say New File.

It's time for us to create a .env file.

And it needs to be called exactly .env.

Just those four letters and no other letters.

That's what it's got to be.

Alright. Now start from the preview.

You can see there's this conveniently set up for you.

Copy and paste this into your .env.

Just like that. And now we're going to rewrite each of these three rows.

We're going to rewrite the DATABASE_URL equals, the SUPABASE_URL

and the SUPABASE_PUBLISHABLE_KEY.

And these are three things which you took from Supabase.

That's just what we got.

With one little fiddle that I think you're already on to.

The database URL that we captured.

That has the square brackets in it.

Let me show you.

This is the database URL that we copied into our clipboard

and it has this part here in square brackets and you need to paste over that,

replace that, including replacing the square brackets

with your actual password that you made,

the thing with hopefully just letters and numbers.

Put that in there.

And once you've done that, paste in the URL and the publishable key.

It has VITE_ was what we copied from Supabase.

Don't include that.

Just put it under SUPABASE_URL equals and SUPABASE_PUBLISHABLE_KEY equals.

Paste in there the values that should go there.

And once you've done that, you'll need to save your .env so that goes away.

And then you can close this file once it's been saved.

And then just to make sure you've done everything right, not that I doubt you,

but just to make sure, if you could run this script, details in the instructions,

uv run course/check_supabase.py,

it's going to make sure you've got the right DATABASE_URL, SUPABASE_URL,

publishable key, it connects to the database, and the signups are off,

and then congratulations, all good, your .env is ready.

I feel I should admit to you

that despite my preachy lecture about getting .env right

and putting SUPABASE_URL equals,

I managed to paste in there VITE_SUPABASE_URL equals

even after telling you not to.

And so this script failed the first time.

And I'm like, oh!

So it just goes to show even if you've done 10,000 of these API keys,

you still can mess one up.

It happens to everyone.

And now onto the main order of business.

We are going to improve our platform so

that it uses our Supabase Postgres database in the cloud

and our Supabase user authentication so users can sign in.

And to do that we need to have a development lifecycle of some sort.

If only we had a development lifecycle.

Preferably one that's AI-native.

Well, how about a six-stage process that you know

so well you can recite it by heart.

The first stage is Plan.

And the second stage?

The second stage is Design, and then Build, and then Test, and then Deploy,

and Maintain. Those are our six stages.

But look at that right-hand column.

What are we doing differently this time?

We're going to do everything in one intent in this cycle.

The spec is going to break things up by area,

which is the breakup that I told you it was time for.

I am going to use an agent team for the build,

but I suggest that you don't unless you feel brave.

And then we're going to use the subagent, the ui-check subagent in the Test phase.

In the Deploy phase, we're going to use the reviewer subagent.

And then there's an extra special surprise for Deploy and Maintain.

Well, I guess it's not really a surprise.

I already gave it away.

But we're going to be deploying to production on the cloud.

We'll use Render because it has a free tier.

But if you wish to use another one like Fly, you can absolutely do so.

And your coding agent will be able to tell you how.

We're back here in the Accountable repo.

Last time we were here looking at the week1day5 instructions,

we'd done the git checkout -b multi-user,

so we're now in a branch called multi-user.

We've set up Supabase, and now we're going to do something fun.

We're going to connect to an MCP server from Supabase,

which is going to allow Claude Code to see our database.

We only want to give it read-only access,

because any writing should come from the app itself.

But let's have Claude be able to look at it.

So this is the instruction.

claude mcp add --transport http.

That's the kind of transport.

We'll call it Supabase.

And this is the connection string.

This is telling it where to go.

We give it the mcp.supabase.com string.

We have to pass in a project_ref.

And this text here will come from the start of your key.

If you look at the Supabase URL,

you'll see that that comes immediately before .supabase.

That's what you're going to put in there.

I'll show you my one in a second.

And not the password.

Just the URL piece.

And then add read_only=true

to make sure we're only giving Claude Code read-only access.

So there we go.

I pasted this in, but I've overwritten the project_ref with my reference string.

Again, that comes just before .supabase.co in the URL.

You'll find it there in your .env file.

It should look a bit like that.

And now I have added that MCP server.

And you can see it's with this URL as a streamable URL.

And this is the name of the project.

And one more time, if it's not crystal clear to you,

you're looking in the .env file for the Supabase URL.

You're looking for the part that comes right before .supabase.co in the value

of that URL. That is your project reference.

That is what I have substituted in for this right here.

That's what I have put in there.

Okay, now it's time for us to start that in Claude and authenticate.

So here I am in Claude Code.

I'm going to press Ctrl+C twice to get out of it.

And I'm going to run Claude again to come back in again.

And then I'm going to do /mcp to look at the situation with MCP.

And if I press the down button,

you can see we installed this as a local MCP

because I didn't do --scope project.

And that's because I wouldn't want this ID to be coded in the repo.

You might have it as a project scope if you're sharing this around your team,

but we'll each have different databases, so it wouldn't make sense.

That's why this is local scope.

It says, look, it needs attention.

It needs authentication.

And so I select it and I press enter to authenticate.

Here we go. Enter.

And now it says authenticate.

Enter. Authenticating. A browser window will open.

Yes, indeed, a browser window did open.

Here we go. And it's thinking.

And it says authorize Claude Code Supabase.

Permissions. The following permission.

Okay. Read, it says.

It knows it's read-only access.

Authorize Claude Code Supabase.

I click there.

Authentication successful.

This is an example of an authenticated MCP server.

And so back in Claude Code it says authentication successful, connected

to Supabase. So this is such a great example of what it's like to connect

to an MCP server which then connects and authenticates you as the end user.

And you might use a similar approach for things like GitHub and Atlassian Jira

to be able to have an MCP server that Claude Code gets equipped with

which then gets authenticated with you.

And now it's time for us to follow the six-stage process starting

with stage one, Plan, and I will see you for that in the next video.

