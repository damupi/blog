---
title: "The first thing I had to change in my reporting agents was the MCPs. The last was the very idea of having one agent for each task."
date: 2026-11-29
tags: ["AI", "AI agents", "MCP", "skills", "reporting"]
category: professional
---

![A bald maintenance worker in thick clear-framed glasses carries a toolbox from separate workstations towards a shared table](/img/2026-11-29-reporting-agents-mcp-cli-skills-1.png)

I started building agents for reporting tasks. Each had its own skills and MCPs. Giving each agent a responsibility, with the instructions and tools to match, made sense at the time.

What do you have to decide before building an agent like that? First, what task you're giving it and what a valid result looks like. Then the procedure it should follow, the tools it can access, and when it needs to stop or ask for help. That's why I gave those agents different responsibilities, skills and MCPs. The model doesn't know those rules on its own.

Then I ran into the limits of the environment. I had to replace those MCPs with CLIs. The agent still needed to know what to query, how to query it and when to question the result. What changed was how it reached the tool.

The next barrier was less obvious. I could take a CLI to another environment that could run it. I couldn't move the agents I'd built quite so easily. In a harness like Claude Chat, that agent structure wasn't available in the same way. And a CLI on its own doesn't tell an agent how to do the job.

When you design an architecture, you work with the environment you've been given. Sometimes the harness doesn't support independent agents, so the task has to go to subagents, if they're available, or to the main agent. Sometimes you can't host the MCP server you need, so a CLI is an option if you can run commands. Skills help preserve the procedure through those changes. They don't give the environment capabilities it lacks.

That's the job of an AI engineer, as I see it: make the task work properly with the capabilities and limits of the environment you're in. The original architecture won't always fit where it has to run.

That's why [Anthropic's piece on Managed Agents](https://www.anthropic.com/research/managed-agents) resonated with me. They describe separating the session, harness and execution environment behind interfaces so they can change one implementation without pulling the rest apart. They also acknowledge that a task-specific harness can work well in a narrow domain. What I built was on a much smaller scale, but it leaves me with a similar question: which parts of the architecture need to survive when the environment forces the others to change?

[Microsoft Research published a comparison](https://www.microsoft.com/en-us/research/blog/skillopt-agent-skills-as-trainable-parameters/) that adds another angle. Averaged across six benchmarks, GPT-5.4-mini with an optimized skill outperformed GPT-5.4 without one. These were particular tasks and optimized skills under specific conditions. It doesn't mean any smaller model will always win. But it made me wonder how often we reach for a better model before checking whether we've given the current one the right procedure.

Now I have another question. How do you know the agent still does its job after you replace an MCP with a CLI, or move the procedure to the main agent? [Anthropic's guide to agent evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) describes tests built around a task, success criteria and checks on the outcome. You need to look at what the agent actually did, rather than trusting a convincing final answer.

If I were evaluating that design decision now, I'd give the system a reporting request with a verifiable result. I'd check whether it queried the right source, whether the figure matched, and whether it admitted what it couldn't verify. Then I'd repeat the test after changing the skill, tool or model to catch regressions. That's how I would test the design; I'm not claiming I ran those evals at the time.

I started with specialized agents. When the environment changed, I had to separate the pieces: the procedure in a skill, the executable interface in a CLI, and the decision-making in whichever agent had the task. Subagents still have a place when the harness supports them and splitting the work helps. I want an architecture I can change without losing the ability to get the job done.

*These are my personal opinions. Not my employer’s. I’ve been wrong before – feel free to tell me I’m wrong again.*
