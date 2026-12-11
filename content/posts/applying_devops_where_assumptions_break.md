---
title: "Applying DevOps Where Assumptions Break"
date: 2026-11-23
draft: false
description: "My DevOpsDays Austin 2026 talk. HPC breaks the usual DevOps assumptions about separate environments and fast feedback, but the principles still hold once you find the real constraint."
images: ["https://img.youtube.com/vi/t7KSLDpAb6M/maxresdefault.jpg"]
---

In May I spoke at DevOpsDays Austin 2026 about applying DevOps in an HPC environment, where a lot of the usual assumptions don't hold. The recording went up recently; you can watch it below. I gave a longer, related version of this talk at Texas Linux Fest in November and wrote about it here: [From Log Files to Live Signals](/posts/log_files_to_live_signals/). It covers the mechanics of moving to proactive HPC operations, whereas this post sticks to the DevOps theme and the parts I covered in May: graphing the system and chat based triage. 

{{< youtube t7KSLDpAb6M >}}

Timestamps:

- [1:58](https://www.youtube.com/watch?v=t7KSLDpAb6M&t=118s) What HPC is and how it's used
- [6:56](https://www.youtube.com/watch?v=t7KSLDpAb6M&t=416s) The problem
- [8:15](https://www.youtube.com/watch?v=t7KSLDpAb6M&t=495s) Flipping the model
- [11:00](https://www.youtube.com/watch?v=t7KSLDpAb6M&t=660s) Graphing the system
- [12:36](https://www.youtube.com/watch?v=t7KSLDpAb6M&t=756s) Lessons learned

## Where the assumptions break

A lot of DevOps practice assumes environments are physically separate and feedback arrives in minutes. HPC tends to break both assumptions.

In many shops, everything is production due to cost, so separation has to be logical as opposed to physical. On the same node, you `cd` into one mount and need a change request, then `cd` into another and it's an evaluation area instead. The test clusters are production machines on the production network with production storage. Non-HPC teams integrating into such an environment for the first time usually assume there's something wrong because the difference can be jarring. But setting aside a few hundred out of 10,000 servers as non-prod is not the blocker. It's everything those nodes need to be useful: integrations with the solvers and the services around them, and licensing restrictions that don't cover a separate environment. There's usually a proving ground; it just lives in production because duplicating the hardware is easy and duplicating everything around it isn't.

Feedback is also slower - jobs run for hours or days, so the engineer submits and walks away. Some failures exit with a code from the scheduler, the solver, the node or storage. Others never produce an explicit error at all. A job that isn't converging doesn't fail outright; instead it keeps running and using up compute resources. A simulation can finish "cleanly" with geometry clipping through the wall (i.e., boundary condition violation).

A major constraint in such an environment is the feedback loop. Engineers find out about failures hours or days late, after the compute and their attention are already spent. The knowledge of why jobs fail lives in spreadsheets, support tickets, chats, and people's heads. That's where we can concentrate our efforts and apply a DevOps mindset.

In "The Phoenix Project" by Gene Kim et al., this is the _Second Way_: feedback has to flow back to the people doing the work quickly so they may fix problems close to where they start. CI pipelines and monitoring are the usual ways teams shorten that loop. In HPC the loop is measured in days. I wrote more about finding the constraint and attacking it first in [Optimize at the Constraint or Don't Bother](/posts/optimize_at_the_constraint/).

## Flipping the model

Rather than focusing purely on failure signals during a post-mortem analysis, I started pushing state to the user as it changes. When a job changes state they're notified, and if it fails the engineer gets a message with the exit code and log and can resubmit with one click. An AI diagnostic module reads the log and checks it against vendor documentation and past runs. Logs get shipped off the compute nodes and ingested into centralized storage, so nobody has to dig for them manually. The same logs feed the diagnosis and the graph below.

| Feature | Advantage | Impact |
| --- | --- | --- |
| Job feedback loop | Real-time state pushed to the user | Catch failures early, kill bad runs |
| Log ingestion | Structured, queryable signal | Root cause in seconds instead of hours |
| Graph relations | Jobs, users, models and hardware as a connected graph | Lineage, "who does this affect?" |
| Chat triage | The interface users already live in | Quick adoption without a portal |

## Graphing the system

We can, for example, map users to the jobs they submit and each job to the hardware it lands on.  Graph databases such as Neo4j and Memgraph both use Cypher, a declarative language that simplifies reasoning about relationships. Azure Cosmos DB has a Gremlin API if you're already in that ecosystem.

This way if jobs of a specific type fail on one hardware type, that relationship will emerge and we'll know to re-route them off that hardware, reducing the failure rate. 

The graph also connects work across teams. Two engineers in different departments can be evaluating the same part or assembly without knowing it. If one of those jobs failed, the other engineer can now know about it before submitting:

> Your job ABC is 85% similar to XYZ, which failed with exit code 116. You may want to check your mesh and solver settings.

Walking the graph also tells us when users keep resubmitting the same failing job, so we know if we need to step in with deeper support.

## Triage without leaving chat

If the AI diagnosis doesn't identify the root cause of the failure and the engineer needs the platform team, they should be able to pen a support request right from chat, which automatically routes it to the ITSM system of record on the back end. The engineer never leaves the conversation where the job and its history already live. I wrote more about this in [Chat Is Where the Work Is](/posts/chat_is_where_the_work_is/), where I covered why more teams are favoring chat-based workflows instead of traditional websites and dashboards. In short, all users are already on the app and you get an out-of-the-box UI with built-in mobile support. 

## Lessons learned

1. Meet your users where they already are. Nobody wants another portal (I hope). Most chat apps have a mobile version, so you get that for free. An engineer on the plant floor or at home cooking barbecue sees the failure on their phone and can resubmit from there straight away.

2. Push fresh status to users (and let them do something about it). Searching for data wastes the engineer's time and shows them potentially stale state. Pushing real-time or near real-time updates removes the wait and manual digging. Enabling chat-based workflows further empowers the user to do something with that data: "don't just tell me my job failed, let me do something to resubmit it or engage IT support." 

3. Treat logs as data and a first class citizen. Once logs are ingested and queryable, the same data can power triage and AI diagnosis, so we should treat logs as fuel instead of exhaust. Manually grepping for data on a node at 2 AM doesn't scale (well). 

4. The relationships in our platform are more important than we realize. Graph the system along with the metrics. "What else does this affect?" should be one query.

## Conclusion

Most DevOps practices came about in environments where we had clean delineation between dev, test, and prod - all sitting on separate hardware and networking. A bad change can show up almost immediately there. HPC has some idiosyncrasies due to cost, licensing, and other factors. We may be operating in a purely production environment even for evaluation, but the principles still apply once we stop looking for the usual patterns and tools. The main constraint here is the slow feedback loop: engineers found out about failures days after the fact, and the root cause was buried in logs and people's heads. Pushing state changes to the engineer and treating logs as first order data brings that feedback to them when it happens instead of after the compute is wasted. If your environment breaks the usual assumptions, DevOps best practices are still the ace up your proverbial sleeve. Identify the constraint (often the slowest feedback loop) and exploit it - that's our starting place.