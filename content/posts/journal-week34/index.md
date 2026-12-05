---
id: "1234"
status: published
createdAt: 2026-12-05T00:00:00+00:00
firstPublishedAt: 2026-12-05T00:00:00+00:00
publishedAt: 2026-12-05T00:00:00+00:00
updatedAt: 2026-12-05
author_id: "1"
cover_image: images/journal-week34.png
date: 2026-12-05
excerpt: "This week: extracting credentials from our monolith into a new credentials-broker service at waad, improving developer experience for a microservice setup, reflecting on why I didn't get the product focus across to my team, and pushing an ERP implementation toward the finish line. The devil is in the details."
slug: extracting-complexity-lone-wolves-communication
title: Credentials, lone wolves and a communication gap
---
## Intro

Hi! This week I have a bunch of different topics. It was a busy week, with lots of meetings, issues, changes of approach and code committed (48 PRs on my end alone). I don't want to spoil anything, so let's start.

## ## Extracting complexity

This was the main topic of the week and where I worked most intensively on implementation. Remember that I work as fCTO for this company, a job I actually love.

As you know, waad is an AI-based digital ad automation tool. We need to connect to ad platforms (Google Ads, Meta Ads...) to activate campaigns. Now we are working on the optimization layer, the third leg of our value proposition: we give you a campaign recommendation, activate it automatically and optimize it over time.

To optimize, we rely once again on AI and an agentic system, and this agentic system first of all needs data ingested. Not just tons of data, but immutable data, normalized across platforms.

Therefore, we need a marketing data pipeline (MDP) that regularly extracts data from the platforms and ingests it into the system.

When I started working on this project, the first thing that came up was technical debt. Why? Because we have a monolith (MACM) that handles customers, campaigns and invoicing all together and, even more importantly, it is the source of truth for the third-party API connections.

If we don't change anything, the MDP would have to ask the MACM for the credentials. This is not scalable. Also, credentials could theoretically be stolen if we keep them in the MACM database, even encrypted.

So the first need is to extract the credentials into a new service named "credentials-broker" (CB). That's the long explanation of what I have been doing the last few days.

It's still not ready. We have a working service that is currently fed directly from the MACM, but everything still works the same way. The switch will happen in the following weeks, once we are sure everything works as expected.

In the meantime, I was also working on another topic: "developer experience".

### Work like you'd like to work

I have to be clear here: some of the developers I work with are old lone wolves. Very good developers, but used to working alone on projects that are not cloud-based, and I feel that's how they work.

First, they download all the related projects they work with and build and set them up on their own machines. This works relatively well if you are working on a classic monolithic web app with a frontend and a backend, but not when you start having a microservice architecture with AWS service dependencies.

So I was in charge of improving the way they work, and doing it in a way that doesn't make them feel I am adding more problems to the ones they already have.

Of course I will add more complexity: local emulators and a more complex local build. But then, with a few commands, they will be able to develop locally in a setup much closer to production.

Let's see how we move forward with this new setup. I am optimistic, but changes in an organization always hurt.

## Do I communicate well?

This is the main question going around my head. I'll tell you why. This week we had a shift in the SaaS priorities. The shift came from one of the first real tests we have done of our product.

The test did not go as expected. Besides some missing functionality and some weird agent behavior, the UX did not meet the stakeholders' expectations. This is some of the feedback we gathered: the flow got lost after a few steps, validation was overcomplicated, and messages, emails and user communication were missing. A lot to improve, actually.

In a way it was good. I had been waiting a long time for some in-depth feedback on the application from the board stakeholders. Now we have it.

What surprised me is that I had been telling the team for a long time that the focus was the product: make it great for investors and don't try to improve the internal tooling with endless functionalities.

Whenever I said that, the answer I got was that they needed to work on these functionalities first, make sure they worked, and in a second phase focus on the real customer needs. I believed them and I let it go. Actually, they were a bit pissed off with me every time I gave this kind of reminder.

But after the stakeholders gave us this feedback, the team changed priorities 180 degrees. Now everybody agrees that the product, customers and investors are the most important things, and the "functionalities" have moved to the background.

And that's fine, but the question that keeps bugging me is: "Why didn't I get this across?"

I don't really have a proper answer. I have some theories, but I want to talk to the team honestly, explain how I feel and ask them what they think went wrong.

## Solving bottlenecks

Not everything is the SaaS project. I am also consulting for an eCommerce company, implementing an ERP to solve a lot of bottlenecks they have with catalog management and accounting.

The project is going relatively well. We are just finishing the year and I think 90% of the project is done. Nevertheless, there is still work to do, and management is a bit pissed off about some things they don't understand (and honestly, neither do I).

We have a product with 2 SKUs in the same shop. After discussing it with the person in charge of this task, I still didn't properly understand why, and it's something to solve in the next few days.

Also, the third-party consulting company helping us with the implementation is too reactive and didn't warn us about several issues that have compromised the timeline. We have up to 2 weeks to close the project and I am not 100% sure everything will be finished, although we are close. You know the saying: "the devil is in the details".

I hope to bring you good news in the next weekly journal.








