# Menu

Menu helps diners answer two questions:

- **I'm here. What should I order?** See what people tried at this venue and whether they'd order it again.
- **I know what I want. Where can I find it nearby?** Search for a dish, drink or other product and see where people have reviewed it.

A five-star rating for a café tells you little about its espresso. A review of the espresso at that particular café helps with both decisions.

## The first useful review

> In Fano, a diner orders a *moretta fanese*. They find the café, check the address, enter the drink's name and say they'd order it again. When they return, they have a reminder of what they liked. Someone else can discover the drink on the café's page or by searching nearby for “moretta”.

This is the **v0.1 milestone**: one diner can publish that first review at a venue with no prior contributions, and a second diner on another device can find it both ways.

## How it works

1. **Find the venue.** Pick from a short nearby list or search by name and town. Check the address, especially for chains. If the venue is missing, add it while writing the review. Location permission is optional.
2. **Choose what you ordered.** Pick an item already reviewed there or type its name.
3. **Leave a review.** Start with a simple question like “Would you order it again?” Allow a short note. Anyone can browse and start a review in the mobile app. Sign in to publish.
4. **Discover what others tried.** Browse the venue's reviewed items, feedback, review counts and dates. Search nearby for a product to see matching items and their venues.

## What a review means

- A **venue** is one branch of a business, such as a trattoria, café, gelateria or brewery. Each branch has its own reviews.
- An **offering** is a dish, drink or other product at that venue. Two cafés can both serve a *moretta* and receive different feedback for it.
- The catalogue grows one reviewed offering at a time. An empty result means “no matching reviews yet”. Even a recent review cannot guarantee today's availability, price or allergen safety.
- Imported listings help diners find a venue. Only diners' contributions tell us what they ordered. Staff can correct listings and resolve duplicates. A business taking over the same address does not inherit the previous business's reviews.

## Where to start

Start in Italy, where we expect our first contributors. Focus on a small enough area for diners to encounter each other's reviews. [Research in Milan, Bologna and Fano](docs/adr/0002-build-venue-catalogues-from-reviews.md#evidence-from-italy) tested venue lookup across different city sizes. The pilot location is still open.

Test the experience in ordinary venues, including cafés and bars. Measure:

- How often diners find the correct branch in the first three suggestions, after typing, or only by adding it.
- How long a first review takes, how often diners finish it and whether they contribute again.
- How often a second diner finds a useful reviewed item at a venue or through nearby search. Ask whether it helped them decide.

## Outside v0.1

Defer menu scanning, AI extraction, photo uploads, complete or official menus, venue claims, venue-wide ratings, a global product catalogue, personalized recommendations, embedded maps, public web pages, ordering and payments.

The [architecture](ARCHITECTURE.md) describes how to deliver this with a native mobile app and a hard-zero cloud and runtime budget.
