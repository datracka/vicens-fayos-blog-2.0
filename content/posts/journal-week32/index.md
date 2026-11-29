---
id: "1234"
status: published
createdAt: 2026-11-20T00:00:00+00:00
firstPublishedAt: 2026-11-20T00:00:00+00:00
publishedAt: 2026-11-20T00:00:00+00:00
updatedAt: 2026-11-20
author_id: "1"
cover_image: images/journal-week32.png
date: 2026-11-20
excerpt: AI-generated documents are everywhere, but should humans really have to read them? This week, I reflect on AI-to-AI communication, the importance of human-reviewed content, implementing better subscription management processes, and building Waad's marketing data pipeline.
slug: ai-to-ai-communication-business-processes-data-pipelines
title: AI-to-AI Communication, Business Processes, and Data Pipelines
---
## Intro

Hi all, thanks for being here once again and reading my weekly journal, where I share my learnings and challenges.

This time, I have a mix of learnings that I hope you'll find interesting.

As always, let's start.

## Give to Caesar what is Caesar's

I'm going to start with something I've learned this week.

The Waad organization, especially the IT department, is, like almost everybody else nowadays, very dependent on AI agents for generating code, tickets, and... documents.

Yes, almost everything is AI-generated nowadays. And this becomes a problem when you have to read it.

Reading AI-generated documentation is very time-consuming. Sending somebody a document directly after AI has generated it is, IMHO, very rude.

I don't want to, and I don't have time to, read a meaningless AI-generated document.

Nowadays, people use agents to communicate. Somebody generates a document, ticket, or comment with AI, and somebody else answers it, also using AI. Both without even reading it.

This is not communication. If you look carefully, what we have here is Agent-to-Agent communication.

And that's fine, but don't put humans in the middle.

And if somebody naively decides to read the document themselves, they'll often find that it's full of meaningless sentences.

It's very interesting how AI generates documents. At first glance, and after a shallow reading, everything might sound reasonable. However, when you dive deeper into the document and examine each paragraph and bullet point, things start making less and less sense. AI is great at rhetoric, at saying nothing with a lot of words. I've found myself cutting an AI-generated document by 80% after reading it carefully.

Nevertheless, I want to split what is for the agent (caesar) and for the human and I introduce a new rule to the team:

**Nothing that needs to be read by humans should be purely AI-generated. Either it's written by a human, or AI generates it and a human heavily reviews and filters it.**

If you generate AI content without reviewing it, the recipients should exclusively be AI agents. Of course, it can still be reviewed it, but that's optional.

This is how we currently work with tickets, GitHub issues, and generated code. The whole process is managed by agents. They write the tickets, issues, PRs, and code. We review the actual deliverables deeply, of course, but the generated artifacts are primarily used to pass context between agents, not for human consumption.

## Adding processes

As a consultant, I also help clients implement processes. I have to admit that it's something I really enjoy, and it comes quite naturally to me. I'm very analytical and good at identifying patterns in companies' daily operations.

But I'm also learning by doing. I don't have a formal education or diploma in this field. I've simply learned through experience.

Of course, it's not easy, and processes have to be highly tailored to each business. You need to learn about the business area, talk extensively with stakeholders, understand the problems they face, the tools they use, and how communication flows within the organization.

Currently, I'm working on an interesting process to improve and control how a company manages its payments and subscriptions.

This company had a massive problem: it was paying for services and subscriptions that nobody was even aware of. Just last week, I cancelled a €2,000 Dropbox subscription!

On top of that, the finance department had many charges appearing in bank statements that nobody could identify.

The problem was that there was no process for requesting a new subscription when needed, nor was there a process for cancelling subscriptions when they were no longer necessary or when an employee left the company.

I worked together with the CEO and the finance department to identify all existing charges and reach a point where, at least, we knew what we had on the table.

But that wasn't enough.

Although we managed to reach a clean state, we still needed to make sure the same problems wouldn't happen again. And for that, a process had to be implemented that would ensure:

- Every new subscription is properly registered and has a designated tool owner.
    
- Subscriptions are cancelled when they're no longer needed.
    
- Subscriptions are managed through company accounts rather than personal accounts.
    

We want to avoid situations like these:

- Somebody leaves the company, but their associated tools and subscriptions keep being paid for.
    
- Somebody leaves the company, and we can no longer access a tool because that person was the account owner.
    
- Finance finds charges in bank statements that nobody can explain or was even aware of.
    

Things are going well. I've already introduced the proposed process to the team heads, gathered their feedback, and I'm currently incorporating their suggestions into the workflow before starting its implementation.

I'll keep you updated on the challenges along the way.

## Other stuff

Besides all this, at Waad we've started building our marketing data pipeline service.

It will be responsible for regularly gathering campaign metrics and storing the raw data in an S3 bucket. Later, a cleaning and normalization service will pick up this unprocessed data, transform it, and make it ready to be used for campaign optimization and reporting.

I'm leading the development of this service.

I have to admit that I thought I would have started two or three weeks ago, but too many things keep popping up.

I've been busy supporting the business development team in selling the product and gaining traction, as well as preparing pitches for investors.

No time for AI coding.

I hope I can make some good progress next week.

Let's see.