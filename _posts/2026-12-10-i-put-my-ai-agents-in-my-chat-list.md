---
title: "I Put My AI Agents in My Chat List"
date: 2026-12-10
tags: ["AI agents", "Matrix", "self-hosting"]
category: professional
---

![A bald man with clear-frame glasses checks his phone in a warmly lit home office, with blue light connecting several desks and a server](/img/2026-12-10-i-put-my-ai-agents-in-my-chat-list-1.png)

*A self-hosted Matrix server, Element X, and a less awkward way to talk to the agents I already had.*

A while ago, my colleagues were asking **how many agents I run**. One showed me the Claude app on his phone with a list of active sessions; another explained how he juggles four or five agents—I lost count, honestly—having Grok talk to Hermes and other Hermes instances over SSH.

At the time, I only had my Hermes agent on Telegram and the Claude app on my phone, and neither was doing much. The only scheduled tasks I had were a GitHub agent checking and fixing repo issues, a curator organizing my Hermes agents' Obsidian vault, and a Hermes backup job—**all running at night**.

It was funny watching people rave about Grok's proactivity and availability when my Hermes instance was **already running 24/7 on my own server**.

That got me thinking: wouldn't it be great to have **a Slack-style DM space** where I can drop my agents in like coworkers and message them whenever I want? Turns out I can self-host that on my server with <a href="https://github.com/matrix-construct/tuwunel" target="_blank" rel="noopener noreferrer">Tuwunel</a>, a <a href="https://matrix.org/" target="_blank" rel="noopener noreferrer">Matrix</a> homeserver built in Rust that barely touches system resources. Paired with <a href="https://github.com/element-hq/element-x-android" target="_blank" rel="noopener noreferrer">Element X on Android</a>, I set up a private messaging hub for my "one-man company" so I can chat with my agents anytime.

<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;align-items:start">
  <a href="/img/2026-12-10-i-put-my-ai-agents-in-my-chat-list-2.png"><img src="/img/2026-12-10-i-put-my-ai-agents-in-my-chat-list-2.png" alt="My Element X chat list with agent conversations; message previews have been redacted" style="width:100%;height:auto"></a>
  <a href="/img/2026-12-10-i-put-my-ai-agents-in-my-chat-list-3.png"><img src="/img/2026-12-10-i-put-my-ai-agents-in-my-chat-list-3.png" alt="An Element X conversation with my Trainer agent about adjusting a saved workout routine; a terminal path has been redacted" style="width:100%;height:auto"></a>
</div>

As I mentioned, there are plenty of ways to wire this up—it all comes down to the harness you build and what feels comfortable. I started by sharing notes in Obsidian through the vault MCP. Then I tried SSH, which went sideways the first time Claude Code called Hermes over it and **burned through a week's worth of tokens**—admittedly because I didn't pay attention to what it asked for, which model it used, or at what effort level. Out of curiosity, I also looked into the A2A protocol. It looks cool, to be fair, but setting it up didn't make sense when I mostly had Claude Code and Hermes (plus a few profiles). Maybe one day, if I promote those profiles into separate agents or move to a <a href="https://earendil.com/posts/pi-durable/" target="_blank" rel="noopener noreferrer">Pi Durable setup</a>, I'll revisit it.

For now, it works—and more than cool, **it's simple**: a chat client on my phone, Claude, Hermes, and the terminal on my laptop. How are you structuring your agent setup, and where do you think simple stops being enough?

*These are my personal opinions. Not my employer’s. I’ve been wrong before – feel free to tell me I’m wrong again.*
