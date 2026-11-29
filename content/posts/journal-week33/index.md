---
id: "1234"
status: published
createdAt: 2026-11-29T00:00:00+00:00
firstPublishedAt: 2026-11-29T00:00:00+00:00
publishedAt: 2026-11-29T00:00:00+00:00
updatedAt: 2026-11-29
author_id: "1"
cover_image: images/journal-week33.png
date: 2026-11-29
excerpt: Businesses think AI can replace software engineers, but history suggests they'll learn the hard way. This week, I reflect on the importance of human judgment in engineering and share how unexpected priorities at WAAD pushed my Marketing Data Pipeline plans aside, from production readiness to architectural improvements and faster CI.
slug: ai-wont-replace-engineering-lessons-from-the-past
title: "AI Won't Replace Engineering: Lessons from the Past and an Unplanned Week"
---
## Intro

Here we are, just after the Black Friday madness that has become a global event. I won't get into the nonsense of mindlessly buying things we don't actually need. I guess that's the world we live in, and there's little we can do about it.

On my end, I'm in defensive mode. I see a lot of noise in the IT job market. Many engineer friends of mine, some of them really good ones, are struggling to find a job.

The thing is, business people really think they can now build software without engineers. **Enormous mistake.** First, because this is absolutely false. And second, because by the time they realize it, it will probably be much later than it should have been. In many cases, too late.

I have 25 years of experience in IT, and I spent nine years in advertising. I experienced something similar when I first entered that industry.

Advertising companies had been doing direct mail, TV, and radio campaigns, and suddenly everything became "interactive." Instead of sending a letter, you had to send an email. Instead of a welcome pack, a stunning website. Instead of a TV ad, a 360-degree digital campaign.

They thought the same patterns and workflows would work in this new era. They hired engineers and digital studios and sent them the "briefs." Easy job, just like before. The important thing was the creative layer.

But software development followed different rules. Many of the good practices we take for granted today either didn't exist or weren't widely adopted. Code repositories, autoscaling servers, cloud infrastructure, and agile project management approaches were far from mainstream.

The result? A client would come with a brief and a deadline: two weeks to implement it. No functional requirements, just whatever flow the art directors had in their heads.

We worked around the clock and almost never met the deadline. Endless changes. Always unstable. Unhappy clients, burned-out teams.

**The advertising industry had to learn the hard way how to work with technology.**

And now the same thing is happening with AI.

Businesses think they've found the goose that lays the golden eggs. Building software is suddenly easy and cheap. Again, they will learn the hard way.

But as long as accountability and human judgment are needed, fundamental engineering skills are far from disappearing.

Let's be clear: **for serious stuff, you don't want to hand over leadership to AI.**

Another question is where we draw the line. When is it safe to give AI control, and when is it not?

For small or medium-sized projects, with few or no dependencies and constraints, where no significant money is involved, data isn't critical, and occasional downtime is acceptable, AI ownership might make sense.

These projects can be handled directly by business teams or by an engineer managing a team of AI agents.

But enough. I've been digressing and rambling for far too long. Let's get into this week's log.

## A lot of unplanned stuff

Yeah, last Monday I started the week with an agenda that turned out to be completely different from what I actually ended up doing.

Initially, my plan was to start building the first iteration of the Marketing Data Pipeline (MDP), which will feed data into the services responsible for optimization and reporting.

But I soon realized that wasn't going to happen.

Instead of the pleasant task I had in mind, I had to deal with the following priorities:

- Prepare the production environment for real-world testing.
    
- Extract credentials management into a new service.
    
- Work on safer and faster releases.
    
- Fix repositories, improve documentation, and deal with the usual daily business.
    

These tasks ate up my entire week, and by Friday I was a bit frustrated that none of what I had originally planned had been done.

But well, I know how things sometimes go.

Let me walk you through what each of these tasks involved.

## Jumping through hundreds of dashboards

I think I've already mentioned this, but we have several environments (as usual in a serious IT project): staging, production, demo, and, in the future, a release candidate environment.

Staging is our testing environment. Everything merged into `main` is automatically deployed to staging, giving developers an environment where they can reliably test their work.

We reached a point where testing in staging had gone well enough that we decided to move forward with real clients in production.

That means real data, real money, and real invoices.

WAAD has several third-party dependencies that need to be properly configured before the application can work:

- **Meta:** Developer app, Business Portfolio, and Ads accounts.
    
- **Google:** Cloud project for authentication, Google Ads MCC, and Ads accounts.
    
- **Stripe:** Payment processing.
    

All AWS dependencies, including Cognito and domain configurations, were already in place.

Going through all these setups and configurations isn't rocket science, but it takes time.

It's manual work that somebody has to do. Thank goodness LLMs are here to help, but I'm still the one configuring everything, setting up the data, and documenting it all with the future in mind.

Again, LLMs and agents are great at helping with this, but their output needs to be reviewed, environment variables need to be configured, integrations need to be checked, and so on.

So yes, this took a significant chunk of my time.

## New waad-credentials-broker service

Yes, we (plan to) have a new service!

This service is essentially a child of `waad-macm`.

When I started brainstorming the Marketing Data Pipeline, I realized that having credentials management centralized inside `waad-macm` was becoming a form of technical debt.

In the very near future, we'll have several services connecting to advertising platforms for different purposes.

Keeping `waad-macm` as the single source of truth for credentials worked well for the MVP, but sooner or later, it would start holding us back.

First, I had to discuss this with the lead developer responsible for `waad-macm`.

He was reluctant to make the change, mainly because it would make local development more cumbersome for him.

I tried to explain the advantages of the new architecture and offered solutions to the problems and challenges he raised.

I think he'll be happy with the final solution.

But architectural improvements take time to implement, and unfortunately, I couldn't make as much progress on this as I would have liked.

## Safer, faster... stronger.

Yeah, the last major area that required my attention this week was improving our GitHub workflows in several ways.

### Faster continuous integration for the main monolith service

Developers had been complaining about how long it took for a PR to complete its checks before being ready to merge.

Around 10 minutes.

A lot.

And if somebody else merged something into `main` in the meantime, the process could start all over again.

So, after getting some advice from Claude, I decided to make a few improvements:

- Parallelize the jobs responsible for CI.
    
- Improve how Spring handles application context initialization during tests.
    
- Increase the capacity of our GitHub Actions runners.
    

The result?

**CI time dropped from around 10 minutes to less than 4 minutes.**

A success! The developers are happy now.

But it also took me an entire morning to make it happen.

### Daily business

And yeah, the usual daily business.

Meetings, alignment discussions, testing, and some documentation improvements, such as separating documentation intended for humans from documentation intended for AI consumption.

Lots of microtasks that kept interrupting my focus and prevented me from working on what I had initially planned.

## Conclusion

And that's it. That was my week.

I still want to get started on the MDP (Marketing Data Pipeline), and my goal is to have the first version ready within the next two weeks.

Hopefully, I'll make it happen. :)

Staying positive!









