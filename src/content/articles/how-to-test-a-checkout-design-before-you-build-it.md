---
title: 'How to test a checkout design before you build it'
description: 'A practical way to test a new checkout with a clickable prototype and five people, including what to ask them to do, what to watch for and what a prototype cannot tell you.'
pubDate: 2026-12-04
author: editor-two
type: insight
topics: [checkout, user-research]
keyFinding: 'A clickable prototype and five people given real tasks will show most of the navigation and wording problems in a new checkout before anyone writes code, though it can say little about trust or speed.'
draft: false
---

Changing a checkout is expensive once it's built, and a surprising number of the problems you'd find are visible in a mock-up. If your team wants something it can click through to see whether a new checkout makes sense before development starts, this is the version we'd run. It takes a day to prepare and an afternoon to test.

## Build the smallest thing that can be clicked

You don't need working code, a real payment connection or even polished screens. A clickable prototype in Figma or Penpot will do, and so will a set of slides with linked buttons or sketches on paper that you swap by hand.

Include only the screens a customer would meet on the way to paying: the basket, the account or guest choice, the address, delivery, payment and the confirmation. Make the main path work and leave the rest out, but do add one or two of the awkward moments, such as an address error or a sold-out item, because that's where checkouts tend to show their flaws.

Use real content. Real product names, real delivery prices and real error wording make it much easier for people to react naturally than "Lorem ipsum" and "£XX.XX" do.

## Write tasks, not instructions

Give each person a goal and let them find their own way. "You've decided to buy this jumper and have it delivered to your office by Friday" tells you far more than "click the delivery button". A good set is three or four short tasks:

- Buy one item as a guest
- Change the quantity and check the total
- Pick the cheapest delivery option that arrives by a given day
- Fix a mistyped postcode

Keep to wording a customer would use, and avoid your own labels. If your team calls it "fulfilment options" and a shopper calls it "delivery", the test should say delivery.

## Test with five people

Five people from your actual customer group is enough to see the same problems come up more than once. Ask them to think aloud, say little yourself, and when they ask you something, ask what they'd expect to happen instead. Resist the urge to rescue them, since the point where you want to step in is usually the finding.

Run it on a phone if most of your buyers use one. A prototype that works nicely on a laptop can fall apart once the keyboard fills half the screen, and it's much cheaper to learn that now. If you'd like a script to follow, [our no-tools method](/articles/how-to-test-your-checkout-without-any-tools/) uses the same approach on a live site.

## What to write down

Note every hesitation, wrong tap, question and misread label, along with what the person said. Then sort them into three groups:

1. **Couldn't do it:** the task failed or needed help, which makes these your first fixes
2. **Did it, but slowly or with doubt:** the wording or layout needs work
3. **Said they'd prefer something else:** worth noting, but weigh it lightly, since what people say they'd like and what they do often differ

Count how many people hit each problem. Something three of five stumble on matters more than a clever suggestion from one.

## What a prototype can't tell you

It's honest to be clear about the limits. A prototype tells you little about whether people will trust the site with their card details, because nobody is really paying. It won't show how slow a real checkout feels on a poor connection, how well autofill behaves, or how a payment provider's own screens will look. And people are more patient with a prototype than with a real shop, since they know they're helping with a test.

So treat the result as a check on structure and wording, not a forecast of conversion. Once the real checkout exists, run [the checklist](/articles/a-checkout-testing-checklist-you-can-run-in-an-afternoon/) on it, and [watch the numbers](/articles/checkout-analytics-the-numbers-worth-watching/) after launch to see whether the change helped.

## When to skip it

If you're making a small change, such as moving a button or rewording an error, it's usually quicker to build it and test it live. A prototype earns its place when the change is large, such as a new order of steps, a new payment option or a redesigned address form, and when building the wrong thing would cost real development time.
