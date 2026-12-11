---
title: "Alignment Is Overrated"
date: 2026-12-01
draft: false
description: "Communication and alignment are important, but overemphasis on either is a way to avoid ownership in favor of ceremonies, gatekeeping, and a culture of fear - all of which slow down delivery." 
images:
  - /images/alignment-consensus-by-committee.png
  - /images/alignment-what-to-shoot-for.png
---

It's a provocative title. I can almost feel my future career prospects evaporating from the misunderstandings it may cause. "So you think teams shouldn't communicate?" would be an easy strawman. Communication and alignment in an organization of any size are critical, but they must be done correctly or we risk grinding value delivery and innovation to a halt. You need to be aligned with your leadership team and keep them updated. Stakeholders need a baseline awareness of the general direction. Everyone else needs to either help or get out of the way. They do not need to agree or "be on the same page." Making decisions by committee every time robs doers of ownership and infects the org with analysis paralysis. 

Think of the process of value delivery, the assigned work, as a machine. The owner of the machine (leadership) needs to know what it's doing. The operator (you) needs to know how the machine operates to use it and fix it if needed. The parts that make up the machine don't need to provide approval at every step. They just need to know the work is sanctioned and do their part to help you on your way based on their defined role and responsibility. In some instances, be aware that you are the part - the enabler - for someone else who is in the doer role. Speed them along on their merry way without gatekeeping. 


## What overalignment looks like - No Ownership

<img src="/images/alignment-consensus-by-committee.png" style="background-color: white;" alt="Consensus by committee: you surrounded by stakeholders who all need to agree" width="800px"/>

You have a feature that requires integrating with a few components owned by other teams. They invite you to a focus group or office hours call next week. The time comes, and you find yourself on a call with 30 people from various teams, including dev leads, managers, sysadmins, PMs, and developers. It's your turn on the agenda and you have an ask. You need to integrate with a service, or make a change to an existing platform. After you present your case, you expect some questions and then a decision. What you get is silence, which confuses you. Now what? 

You start speaking again to fill the void and restate your case in a slightly different way, then explicitly ask if there are questions or concerns, or if you can get approval. Someone from the storage team has a question. A sysadmin expresses a security concern. You're out of time and they need to move on to the next topic, yours having fizzled out. Now what? 

You reach out through side channels and DMs, set up a few 1:1s, and message your manager. Keep pushing, they say. So like a good soldier, you press on. A few days later, some of your messages bear fruit. The week is almost over, so you schedule a design review with a few stakeholders for next week. When you meet with them, you expect traction and approval. Instead, they defer to someone else on their team who is on a different continent, making scheduling difficult. Oh, and they're out on vacation. Now what? 

Stalled, you change gears and work on other things. A week later, the "someone else" returns and you get them and the rest of the team on a call. They're surprisingly antagonistic; while your solution adheres to the provided examples and passed review from others, this new person is concerned. You notice that similar integrations look exactly like yours, and it feels like for some odd reason yours is being held to a different standard. After a mildly spicy but stimulating discussion, both sides yield ground and you agree on some revisions and a timetable. 

Finally, you make the changes, go through code review the following week, and you're in. 

> Except something that should've taken a single afternoon took a whole month...

## What overalignment looks like - Too Much Ownership Equates to None

Maybe you're trying to make a tough decision to decommission a legacy app with few users that is dragging your team's velocity down. It's sucking up 2 FTEs' (full time employee) worth of effort every cycle to maintain infrastructure and deal with all of the outages and instability for little upside. But every time you try to kill it, your PM or the consuming team or someone comes out of the woodwork and says we all need to be on the same page, we can't interrupt service, the replacement solution doesn't have full parity. Everyone seems to have a finger in this particular pie and there is always an excuse. 

Which doesn't hold water; when companies start doing reductions in force (RIF), entire teams and applications just like this get cut and the org carries on fine with minimal interruption. That is not an argument in defense of RIFs but against kicking cans down the road until senior leadership feels forced to clean house with brute force methods because people at lower levels refused to do their job. When front line owners and leaders don't properly take the reins and make the tough calls, eventually _someone_ will - and it won't be pretty. 


## What alignment should look like

<img src="/images/alignment-what-to-shoot-for.png" style="background-color: white;" alt="What to shoot for: you, your leadership chain, and a business owner own the decision" width="800px"/>

You have a feature that requires integrating with a few components owned by other teams. You search and find recent docs outlining the process for contributions, and see they have a weekly recurring engineering call. You make your changes and open a pull request, clearly stating design considerations and test results, and include a work item tied to a priority epic. Within the hour automated results from CodeQL, SonarQube, and Copilot are available and you make the necessary corrections. Within a day someone leaves a few comments on your PR, which you also address. You attend the engineering call; it's mostly a formality to dot the i's and cross the t's as you already have tests and addressed both human and automated PR reviews. You get approval and you move on. This is what alignment should look like. There was clear ownership of the product, the code owner made a decision, the process didn't depend on any one person with dubious availability, and you were able to proceed unimpeded fairly quickly. 

## It's a defense strategy (just not a good one)

> The only thing harder than starting something new in a big company is killing something old.

Overalignment is often a defensive reaction, at times even a subconscious one. People don't want to be blamed if something goes wrong: decommissioning an old app breaks something, integrating a new change causes an outage or introduces a vulnerability. Over the years, they learned that even minor risk taking tends to be punished more than rewarded. That if you are too prominent when advocating for an idea, you make yourself an easy target should things go sideways. They heard the cautionary tales of ambitious coworkers who were skipped over for promotions and got the standard 2% raise and how  strong tech leads had all the blame put on them and were walked out. 

The company and its leadership say they want to move fast, take risks, have a strong ownership mindset, and "do the right thing." But the reality on the ground at the individual contributor and middle manager layer often becomes, especially in smaller pockets in the org, disconnected from those desires. Why? Because the incentive mechanism in many organizations frequently works against the stated goals - it rewards conservatism and the status quo and punishes everything else. So people learn to protect themselves by avoiding ownership and responsibility, diluting strong individual ownership in favor of committees and operating by consensus, even if it slows things down. It diffuses risk - any one person in the meeting can shoot something down but no one wants to be the one to directly say yes, lest they get blamed for something later. 

## The costs are real (but mostly hidden)

Overalignment carries a true, and substantial, cost to the business. Some of it is easy to measure. Thirty people on a one hour weekly call is 30 person-hours a week, or roughly 1,500 hours a year. That's almost three quarters of an entire year's worth of work of an FTE spent sitting in a single recurring meeting, and most orgs have more than one of these on the calendar. Nobody ever formally approved that headcount, but everyone pays for it. What's surprising is just how willing people are to pay the price with the most precious, non-renewable resource we have - time. 

While this is something we can measure directly, the hidden costs are often worse.

Changes wait for the next meeting. If that's the only place decisions get made, the calendar becomes a bottleneck. Every deferral or "let's take this offline" costs a full week. Add a few of those together and you get what we saw in the first example: a month of time spent for an afternoon of work.

Ownership erodes because nobody owns what everyone silently approved by not explicitly denying - there's no directly responsible individual. When a decision comes out of a 30 person call, there's no single name attached to it. If things go well, the committee, organizers, and leadership get the credit. If it goes badly, we see that "mistakes were made" or "lessons were learned" in passive voice. Ultimately the person who did the work learns that owning the outcome was never in play.

People stop proposing things - valuable new ideas for efficiencies, new features, or modernization - because getting anything through is so painful (and the reward for enduring the pain just isn't there). This one is the worst and most expensive one because it's hardest to see; we can't measure the opportunity cost of an idea that died in someone's mind because they were too afraid to mention it. 

The engineer who could have automated a painful manual process decides it's not worth a month of meetings. The legacy app keeps eating 2 FTEs every cycle because nobody wants to be the one to kill it. Over time, the people with the most initiative either stop trying or leave for somewhere they don't have to fight so hard to get things done, and the org slowly selects for people who are fine with the status quo. Bruce F. Webster called this process [The Dead Sea Effect](https://brucefwebster.com/2008/04/11/the-wetware-crisis-the-dead-sea-effect/); it's where an organization's most capable people "evaporate" out to better opportunities, leaving behind an increasingly concentrated pool of those less motivated and more content to put up with the mess.

## What to do if you see it happening

At the individual contributor level, there's often little to nothing you can do to change how the org or the company behaves. It's a deeply rooted culture built on years of incentives, and it won't change because one engineer wrote a well thought out email (or blog post). It may not change at all.

That doesn't mean you're powerless. The Army defines leadership as "the process of influencing people by providing purpose, direction, and motivation to accomplish the mission and improve the organization." Nothing in that definition requires a title or anyone's sign-off. You provide purpose by tying your work to a priority the business cares about, and direction with a clear design and a specific ask. You provide motivation by making it easy for others to say yes. And you improve the organization by serving as an example of what good technical ownership and a results-driven mindset look like.  

Knowing what you're dealing with changes how you decide to operate and walk into the meetings. If you go into the 30 person call expecting explicit approval, you'll leave confused and frustrated. If you go in knowing that's not the goal, you can plan around it. Loop in the key stakeholders before the meeting so the call is a formality and not a first impression. Schedule design reviews much earlier than you think you need to, in anticipation of  systemic delays, because they will happen. When someone defers to a colleague on another continent who happens to be on vacation, that's no longer a surprise and you're prepared to escalate or pivot as needed. 

Ensure you maintain your composure. A process like this tends to wear people down, intentionally or not, and getting visibly frustrated only pulls focus from the task, giving everyone another reason to slow down. Instead, thoroughly document your design along with what was discussed and agreed on each call, then send a recap so there's a written record. Keep your leadership chain aware of where things stand and where they're stuck, so if an escalation becomes necessary, they aren't hearing about it for the first time.

Above all, don't let the dysfunction of a process stop you from achieving your desired goals. When you design something, look for alternatives that don't route through bottlenecks. Let's say you need to collect the result files generated at the end of a long-running process, like an HPC simulation. _Option A_ is to integrate with another team's app that handles job lifecycle management, which allows you to get the data directly at job termination. On paper, it's the cleanest solution. But it requires integrating with another team, which is already showing signs of deferring decisions and avoiding commitments. _Option B_ is to piggyback off an existing HTTP call and grab the files a different way, via remote command execution. It's technically a bit messier, but your team owns the HTTP endpoint and it requires no integration with external teams.

In this situation, accepting the tradeoffs and going with _Option B_ is likely your best bet to maintain momentum. _Option A_ may be the architecturally "correct" answer, but it's also a surefire way to end up dealing with weeks of back-and-forth and possibly a couple of leadership escalations. Document why you chose B and the tradeoff you accepted. If the other team becomes easier to work with down the road, you can always come back to them. But this way you're able to ship and keep moving.

## Conclusion

I opened by worrying this title might cost me my future career prospects. Hopefully by now it's clear what I'm arguing against is the habit of treating agreement as a prerequisite for action, and of spreading every decision across so many people that nobody owns anything. Let's go back to the machine example. The owner and the operator need to be aligned. The parts need to know the work is sanctioned and do their job. None of that requires thirty people on a call nodding along in silence.

You likely can't fix the culture on your own. But you can stop waiting for an approval that isn't coming and plan around it. Otherwise, a single afternoon of work will keep turning into a month.