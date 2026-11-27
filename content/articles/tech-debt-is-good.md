---
title: "Technical debt is a good thing, it always was"
date: 2026-11-22
draft: false
tags: ["product", "engineering"]
image: "images/bills-to-pay.jpg"
---

![Bills to pay on a desk](/images/bills-to-pay.jpg)

# Technical debt is a good thing, it always was

OK, hear me out. Technical debt today, has mattered more than it ever has. With AI accelerating code production, the opportunites to dig a hole you can't get out of have increased enormously. The role of tech debt in AI coding is an important one, i'll cover this in a [follow-up article](/articles/tech-debt-and-ai/). First it's important to be clear about what technical debt is, and what it isn't.

The idea of technical debt gets misused. People talk about it like credit card debt: spending money you don’t have on things you shouldn’t buy.

In reality, it’s much closer to government debt - borrowing to invest in the future, via infrastructure investments or the like. But this, like tech-debt can go wrong. If too much goes into servicing the debt, it starts consuming the capacity the borrowing was meant to create. Instead of giving you more room to invest in the future, you end up with less. There’s a cost, and a risk, but when done well, the expectation is that the money will buy more than the cost of borrowing it over the long term.

This idea is nothing new, it's there in the original idea. In 1992, [Ward Cunningham wrote](https://c2.com/doc/oopsla92.html):

> A little debt speeds development so long as it is paid back promptly with a rewrite.

Later, [Martin Fowler made the distinction explicit](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html):

> So the useful distinction isn't between debt or non-debt, but between prudent and reckless debt.

So my problem is with how we’ve come to use the term. Somewhere along the way, technical debt has become something we’re supposed to feel bad about, always. Something to avoid, or apologise for later.

But often, it’s exactly what we should be doing. Especially in the first years of a product.

At [PonchoPay](https://www.ponchopay.com/), we’ve always tried to build the lightest version of a feature, making decisions we know won’t scale. We want to find out whether people will buy it, not solve for a future we don't understand yet.

Once we know, we can remove it or build on it. Until then, a more complete implementation is just more work on something yu have no idea if anybody wants.

In my time at [Kamet Ventures](https://www.kametventures.com/), we took a similar approach while building various startups. The process was alwasy: get to market, find the first customer, test whether an idea was even viable. You shouldn't build anything even close to long-term architecture just to test a light concept.

The risk though, is that the throwaway version doesn’t get thrown away.

In the first iteration of Poncho, what was intended as an MVP for a test ended up becoming the platform. After our first year, we had to spend some time repaying that debt, unpicking unscalable choices. The software hadn’t been built with that future in mind.

But the debt allowed us to do that. We had customers, real, paying customers. It bought us time and a reason to keep building. Spending longer on the architecture at the beginning would have meant waiting longer to find out whether any of it was worth doing. More than that, it's almost impossible to build the architecutre that supports the domain for the long term when you don't know what the domain, the company or the product will look like in a few years.

We bought ourselves time to exist in the future. In the earliest stages, that’s a fairly substantial return.

This still matters when a company gets bigger, too. You still don’t know exactly what customers will want. Particularly now, with so much changing, waiting a year to ship a feature because you want every part worked out feels like a fairly expensive decision.

The flip side is that you can still borrow too much. If every change involves working around or refactoring past decisions, if servicing the debt is consuming more and more of the team’s time, you’ve got a serious problem.

Calling something an investment doesn’t make it one. If you knowingly take on debt to get to value sooner, you must be able to explain what it bought. If you're just telling yourself stories to make you feel better about bad code, it's time to have a rethink.
