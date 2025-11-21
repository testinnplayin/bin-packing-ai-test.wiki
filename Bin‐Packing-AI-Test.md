Welcome to the Bin-Packing AI Test!

## Introduction

This is a small project to test out an AI coding tool in writing a small web application project from scratch.

A [bin-packing algorithm](https://en.wikipedia.org/wiki/Bin_packing_problem) is a mathematical problem that is found across many areas. The basic idea is if you have a finite number of items with numerical values attached to them, what is the minimum number of containers required to pack them all in given that the containers have a finite capacity? This is more complicated than it sounds.

An example, you have a project with tasks of different duration. How many workers must you hire knowing that you only have 15 days to complete the project in? In this example, each worker has a capacity of 15 days so you have to organize the tasks in such a way that the workers have the lowest amount of idle time.

There is no algorithm that produces an optimal packing solution, but there are heuristic algorithms that give a good solution. In this case, we will examine three very simple ones: [NextFit](https://en.wikipedia.org/wiki/Next-fit_bin_packing), [First-fit](https://en.wikipedia.org/wiki/First-fit_bin_packing), [First-Fit Decreasing](https://en.wikipedia.org/wiki/First-fit-decreasing_bin_packing).

Please see the linked Wikipedia pages for more information on each.

## Reasoning for choices

I shopped around for AI coding tools, including asking two different AIs for information on which AI agents are the best. The exact same question was asked to [ChatGPT](https://chatgpt.com/) v5 and Brave Browser's [Leo AI](https://brave.com/leo/). ChatGPT obviously answered that ChatGPT is the best AI coding tool, but also answered Claude AI. Leo AI, which had a few different ones including Cursor. ChatGPT provided me with an entire 4 week plan for adopting AI in my coding practice.

I looked at some of what Brave's AI suggested, since it seemed more balanced: [GitHub copilot](https://github.com/copilot), [Cursor](https://cursor.com/) and CodeGPT, but I chose Cursor for this test since it has two strengths that I liked. The first is that it has a VSCode-like UI with VSCode extensions. The second is because it includes several AI coding agents directly.

Since this was for a test, I went with the free tier, but I planned to rev it to the maximum to test what the agents can really do. To a lesser extent, I wanted to test the VSCode aspect and lighter agent abilities like using `tab` for auto-completion.

I chose the bin-packing algorithms as a fun way to test the agents' abilities to create simple algorithms. I wanted to see how:

* The agents handle open questions, where not too much information is given and there is a room for interpretation.
* The agents handle specific questions, like on a specific line of code. 
* The agents handle open commands, again with some ambiguity.
* The agents handle specific commands, again with sometimes very specific files and stated needs.

I also tested some features of Cursor, like the history, the bookmarks, and the context.

## Methodology

Other than the agent actions I described in the previous section, here are some more specifics on how I tackled this project.

First, there was a time constraint beyond the week-long period that was afforded me to create this project. I only had one hour to give to this project and I had to stop on Thursday due to other personal constraints. This was another reason why I pushed the agents pretty hard in this test rather than using 'lighter' methods like just `tab` completions.

My first question to the agents which was around which we based the entire project was an open question: How can I make a small and simple Node.js Express.js project to show three different bin-packing algorithms?`

Since I usually do make the back-end first in most projects, we started with the back-end. I had not decided by that point if we would put in a dedicated front, so the original file architecture was very easy and some basic JS static files were provided by the AI that I ended up discarding.

After first doing the algorithms themselves, Jest tests were added. Some bugs were fixed (without Bug Bot), the tests were improved. Finally we got a Vite/Vue.js front-end set up with simple CSS. We then moved all of the back-end files to the dedicated back-end.

By this time, I ran out of content available in the free tier. Running out of time, I could not deploy the project on a dedicated GitHub page or to add tests to the Vue front-end, nor to polish up some of the front-end UX.

Total time spent on the coding with Cursor: 6 hours spread out 1 hour per day. Additional time was spent on writing notes and curating them (no AI).

## Obstacles encountered

I lost the first day of history from the Cursor client. I suspect it is because I renamed the project after my first session. It was possible to find the history again in some database table files so I could piece together the questions I asked.

Some of the agent shortcut commands are well-known, often-used VSCode commands, so this is something that I disliked a bit. It would take some time to reconfigure and get used to new short cuts.

Some of the View extensions were out-of-order due to the Cloudflare outage. I also felt like the agents were a little pokey on that day. Maybe one of them was k.o. for the same reason?

## Things I really liked

Almost everything! This is a very useful tool. It does not replace a developer, but it boosts us and improves drastically on developer UX, something that often falls to the way side. It also helps us sift through lots of documentation and can find pertinent information more quickly.

I was impressed with how the agent could actually figure out usually as well as a human very open questions or commands. The agent did best when I was more precise and/or when I gave context. This is almost just like a human.

I also appreciated the sense that the AI does NOT think like a human. This is clear from how it expresses itself in tests and in comments. I also reread quite a bit of its 'thought bubble' text and it's clear that it does not think like a human. It makes an excellent rubber ducky, almost like a pair programming partner and an internet search tool all in one!

The agent is very good for configuration aspects of the project and I feel it could be of big help with dealing with laborious tasks like updating dependencies and dealing with breaking changes resulting from that in existing projects.

I also appreciated that the agent can be trained. I did some minor training, for example, I explained to it that you cannot have an item with too-large of a capacity placed in a bin and it was able to 'keep that in mind' for the rest of the application's evolution.

Finally, since the agent can make things go faster, I see a tool like Cursor as a creativity unblocker. I have put off a lot of projects from lack of time, for example.

## Things I liked less

I noticed that if I went into too much detail, or specified too few lines in a file, for example, the agent got a bit lost in the details and did not consider the context of the file or the project. This could also be due to it not being used to me or because I have not configured very much in Cursor itself.

It bugged out a few times when I asked it specific questions about good coding practices or if I could use a variable name in the Vite configuration. It answered yes in the latter, but it turns out that you cannot.

I had high hopes for the testing part, since writing tests has a lot of boilerplate, but the first test file was a bit of a mess and I did have to go over it quite a bit.

I also think it's good to not fully rely on the agent all of the time and we should critically think while working with the agent.

## Overall conclusions

A tool like Cursor is a huge productivity boost. It assists in the development process and can unblock creativity. However, just like with any person or tool, it has some limitations that must be taken into consideration.

I for one would like to adopt it in my coding practices, perhaps a bit less heavily than I did for this project so that I can create my own cerebral links to complex micro-service based projects. I could also test out some of the other AI coding agent solutions, but I really like the fact that Cursor has access to multiple agents and handles a lot like VSCode! 

## Future actions

Unfortunately, I ran out of time to investigate the rules part of Cursor before I ran out of usage in the free tier. This was a shame, because it would have been useful to test different back-end and front-end rules once the front-end was created, as well as some rules that are specific to the project (for example, to render the test style homogeneous).

I also did not investigate the Bug Bot feature and of course no integration like with Slack. I would really like to investigate Bug Bot more closely since bugs can take a long time to find sometimes.

I would also like to fully configure Cursor to have the same setup as my VSCode. I went with the default VSCode setup and added the barest minimum of extensions.

Finally, I had other ideas while I was doing this project. I should pursue them!

