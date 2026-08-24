# Menu

## Product Vision

Menu makes restaurant menus current, understandable, and useful before a customer orders. It combines structured, community-created menus with trustworthy, dish-level feedback so people can discover what to order, not merely where to eat.

The initial product is a camera-powered menu companion. A diner can photograph a restaurant menu, use AI-assisted extraction to turn it into a structured digital menu, correct uncertain details, and publish it for future diners. Restaurants can later claim their profiles and maintain official menus.

## Problem

Restaurant-level reviews help people choose a restaurant but rarely help them choose a dish. Existing menu images are often outdated, incomplete, or difficult to read. Restaurants also lack clear, dish-level feedback.

## Product Principles

- The first contributor must receive immediate value, not merely perform data entry for others.
- AI proposes structured data; people confirm it. AI output is never treated as authoritative by default.
- Every menu fact has provenance and a timestamp.
- Menus evolve. Published menu versions are immutable historical snapshots.
- Dish feedback is restaurant-specific and time-aware.
- Critical dietary and allergen information is only presented with a clear source and is never inferred as safe by AI.
- The application is native-mobile first for contribution; the web is public, read-only discovery.
- Prefer a small, reliable product over broad platform features.

## Product Surfaces

### Native Application

The Expo/React Native application is the primary experience for:

- Restaurant selection and creation
- Multi-page menu capture
- AI extraction review and correction
- Publishing menus
- Dish and restaurant feedback
- Menu freshness confirmations
- Saved places and future notifications

Users may begin a capture anonymously. Registration is required only when publishing a contribution, submitting feedback, or otherwise preserving user-owned activity.

### Public Website

The website is added after useful content exists. It is read-only and accessible without an account. Its purposes are search discovery, shared links, and previews.

Public restaurant pages show:

- Current menu and its freshness/provenance
- Dish descriptions, prices, and available photos
- Best-loved and trending dishes
- Public dish feedback summaries

Contribution actions, such as reviewing a dish or adding a menu, prompt the visitor to open or install the mobile application. The web experience must remain genuinely useful and must not block reading behind installation prompts.

### Operations

Django admin supports early manual inspection, moderation, corrections, duplicate handling, and restaurant claims. A restaurant management dashboard is a later product surface.

## Core User Journey

1. A diner finds or creates a restaurant in the native application.
2. They photograph one or more menu pages.
3. The system extracts a candidate structured menu asynchronously.
4. The diner confirms only uncertain sections, dishes, descriptions, and prices.
5. They register if needed and publish the menu.
6. The published menu is browsable in the application.
7. The diner marks dishes they ordered and later gives dish-level feedback.
8. Future diners use the menu and feedback to make better orders.

## MVP Scope

The first meaningful end-to-end milestone is:

> A user can photograph a multi-page menu, receive an editable structured version, publish it, and browse its dishes and feedback from another device.

The MVP includes restaurant identity and location, menu capture, image storage, asynchronous extraction, correction, menu publication/versioning, dish pages, and dish reviews.

The MVP excludes native ordering, payments, POS integrations, restaurant billing, global dish normalization, complex recommendation models, real-time collaborative editing, and guaranteed AI-derived allergen data.

## Trust Model

Each menu displays its source and date, for example: community submitted, recently confirmed, restaurant verified, or possibly outdated. Original photographs are retained privately for audit and reprocessing; safe derivatives may be public.

Restaurants can claim profiles and correct factual menu information. They cannot remove legitimate customer feedback merely by claiming a restaurant.

Reviews should emphasize a simple, useful signal such as "would order again", supplemented by structured feedback such as taste, value, portion size, and visit date. Scores should weight recent feedback more heavily.

## Technical Direction

- Expo/React Native and TypeScript for the native application
- Django and Django REST Framework for the modular-monolith API and operations tooling
- PostgreSQL with PostGIS for relational data and location search
- Object storage with signed uploads for menu photographs
- A separate asynchronous Python worker for OCR and AI extraction
- OpenAPI-generated TypeScript client shared by mobile and future web applications
- Managed container deployment and Terraform-managed infrastructure

The architecture should remain a modular monolith until operational or scaling evidence requires separation.

## Success Criteria

Early validation focuses on contribution quality rather than broad acquisition:

- A contributor can publish a trustworthy menu with minimal manual correction.
- Extraction completes quickly enough to support an in-restaurant workflow.
- A second diner can understand and use the published menu.
- Diners contribute meaningful dish feedback after ordering.
- Menus receive freshness confirmations or updates over time.

Key metrics include capture-to-publication completion rate, time to publish, correction rate, extraction quality, menu freshness, dishes reviewed per visit, and repeat contributor rate.
