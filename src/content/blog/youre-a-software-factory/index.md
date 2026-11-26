---
title: "You're a Software Factory, Harry"
description: "Your biggest ROI will come from core engineering improvements, not software factories."
pubDate: 'Nov 26, 2026'                                    
---

The "software factory" is usually defined as a fully automated pipeline from backlog to production. You spec a feature, drop it into the backlog, and the pipeline builds and deploys it.

I've built three software factories now.  It feels magic when you ask for a change and it magically appears in production. However, in my experience most work still needs an engineer. A task might be too large or ill-defined to delegate safely to automation. Getting the implementation right might take several iterations and require input from multiple people. We learned long ago that waterfall doesn't work. We build better software when we iterate and learn as we go.

The "software factory", as it's commonly defined, covers the last mile of delivery.  It works when you know exactly what you want and you have strong guardrails to deliver it safely to production.  Once the design is settled and the task is clear, it makes little difference whether a machine picks it up automatically or an engineer clicks "Deliver". 

The highest ROI comes from streamlining the core engineering workflow:

- It should be easy to run an agent in the background in the cluod. This allows an engineer to run any number of work streams in parallel.
- When a background agent gets stuck, it should be able to flag the issue.
- Engineers should be able to trust agents to do their work with minimal babysitting.  That requires strong quality checks in the build and deployment process.

In my opinion these three things form the ideal engineering environment.

I've been able to implement a version of this using OpenAI Dots and a custom MCP server. My workflow is like so:

- I talk to Dot about implementing a feature. We plan it out, then it delegates seamlessly to a subagent that runs in the background.
- The subagent spins up a VM through my MCP server and begins the work.
- If there is an issue, Dot reports it to me so that I can resolve it.

My custom MCP server gives an agent access to APIs, but it also allows the agent to bind API access to VMs.  This gives it API access in all environments.

The only thing I'm missing is being able to use any model for the subagent.  Perhaps in the future we'll have an open source Dot (or maybe it already exists!).  I'd love for the entire engineering stack to be modular and open source.

What feels especially magic is that I can simply have a conversation with Dot, and it manages the subagents and the infrastructure.  Occasionally I need to view something to make a decision, or open a separate chat for research, but otherwise it's just like having a conversation.

I highly encourage everyone to continue to experiment with tools. Factories are fun, but they aren't your biggest point of leverage.
