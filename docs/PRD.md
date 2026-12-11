[Drape PRD.md](https://github.com/user-attachments/files/36198193/Drape.PRD.md)
# Drape PRD

Dec 10, 2026 · Amie

## Overview

Drape is a mobile-first web app where Amie keeps a digital copy of her wardrobe, builds outfits from it, and plans what to wear. The first release ships closet digitization only; outfits, planning and the extras follow in later phases.

### Problem

- Nobody remembers everything they own, so the same few pieces get worn and the rest sit unused.
- Putting outfits together means pulling clothes out, and packing for a trip means guessing.
- Inspiration saved on Pinterest never connects back to what is actually in the closet.

### Goals

- Adding an item takes under 30 seconds from a photo or a product link.
- Every item is a clean cutout image with type, brand, size and color, so the closet can be browsed and filtered on a phone.
- Outfits are built from real items, by hand or by an AI stylist that knows the user's style.
- Outfits for a day, a week or a trip account for location, weather and calendar events.

### Non-goals

- A public launch, multiple users, closet sharing, or monetization. Drape starts as a personal tool for one person; the long-term direction is under Users and accounts.
- A native iOS or Android app.
- Realistic on-body try-on. Outfit previews are flat-lay collages of item cutouts.
- Shopping features, affiliate links, or a social feed.
- Auto-posting to resale platforms. The app prepares listing details; posting stays manual.

## Users and accounts

The first version has one user, Amie, with a single login and closet. Every record is tied to an owner from the start, so more users can be added later without a rebuild.

- **Sign-in:** email magic link or Google sign-in, limited to one allowlisted email address. No public sign-up.
- **Ownership:** every item, outfit, inspiration image and wear log carries its owner's id.

### Long-term direction

If Drape becomes an app for anyone, it grows in three steps. None of them is in scope for phases 1 to 4.

1. **A closet for every user:** open sign-up, with each person's items, outfits and style profile private by default.
2. **Shared closets:** a user invites specific people to view their closet and saved outfits.
3. **Styling help from others:** invited people build outfit suggestions from the owner's closet and help plan days and trips; the owner accepts or declines each suggestion.

## Release phases and priorities

Phase 1 is the only P0 work: a usable digital closet. Each later phase depends on the one before it, because outfits need items and planning needs outfits.

| Feature | Priority | Phase |
| --- | --- | --- |
| Sign-in for one user | P0 | 1. Closet |
| Add item by photo | P0 | 1. Closet |
| Add item by product link | P0 | 1. Closet |
| Background removal | P0 | 1. Closet |
| AI auto-tagging with user confirmation | P0 | 1. Closet |
| Closet grid with filter by item type | P0 | 1. Closet |
| Edit, archive and delete items | P0 | 1. Closet |
| Outfit board | P1 | 2. Outfits |
| Flat-lay outfit preview | P1 | 2. Outfits |
| AI stylist | P1 | 2. Outfits |
| Wishlist items | P1 | 2. Outfits |
| Filter by brand, color and size | P2 | 2. Outfits |
| Style learning from inspiration images | P2 | 2. Outfits |
| Day and week outfit planning with weather | P2 | 3. Planning |
| Trip planning and packing list | P2 | 3. Planning |
| Calendar integration | P2 | 3. Planning |
| Wear tracking | P3 | 4. Extras |
| Resale handoff | P3 | 4. Extras |
| Multiple users, shared closets, styling help from others | Not scheduled | Long term |

## Phase 1: Digitize the closet

A user adds an item from a photo or a product link, the app cuts out the background and pre-fills the tags, and the user confirms before it is saved.

### Add an item

- **By photo:** take a photo or pick from the library. Several photos can be selected at once; each becomes one item in a review queue. One item per photo.
- **By link:** paste a product URL. The app fetches the product image, name, brand, color and price from the page.
- **Link fallback:** if the page cannot be read, the app says so and asks for a photo or screenshot instead. The link is still stored on the item.

### Background removal

- Every image is converted to a cutout with a transparent background. The original image is kept.
- If the cutout is poor, the user can retry or keep the original image.
- Cutouts are stored at a size suitable for a phone grid and for outfit boards.

### Tagging

AI reads the image or product page and pre-fills the fields. The user sees a confirm screen, corrects anything wrong, and saves. Fields the AI is unsure of are highlighted.

| Field | Values | Required | Filled by |
| --- | --- | --- | --- |
| Type | Jacket, shirt, pants, skirt, shoes, accessories | Yes | AI from image |
| Brand | Free text with autocomplete from brands already used | No | AI from link or visible logo; otherwise user |
| Size | Free text (S, 32x30, EU 42) | No | Link if listed; otherwise user |
| Color | One primary color from a fixed palette, optional secondary | Yes | AI from image |
| Price | Amount | No | Link; otherwise user |
| Source link | URL | No | Link import |
| Status | Owned, wishlist, to sell, archived | Yes | Defaults to owned |
| Notes | Free text | No | User |

### Browse

- The closet is a grid of cutouts, newest first.
- Filter chips for item type sit above the grid (P0). Brand, color and size filters come in phase 2 (P2).
- Tapping an item opens its detail view with all fields, both images, and edit, archive and delete actions.

### Acceptance criteria

- An item can be added from a photo and confirmed in under 30 seconds on a phone.
- A batch of 10 photos can be queued in one action and reviewed one by one.
- A failed link import never loses the user's input and always offers the photo fallback.
- Every item is stored with its owner's id, ready for more users later.

## Phase 2: Outfits and AI stylist

Outfits are built on a board from closet items, either by hand or by asking the AI stylist, and each saved outfit has a flat-lay preview.

### Outfit board

- Add items from the closet to a board through the same grid and filters.
- Move, resize and layer items on the board.
- Save an outfit with a name and optional occasion and season tags.
- Saved outfits appear in an outfits tab and can be duplicated and edited.

### Flat-lay preview

- Each outfit renders as a collage of item cutouts in a standard layout: outerwear and top above, bottoms below, shoes and accessories to the side.
- The layout is automatic and can be adjusted by hand.
- The preview can be saved as an image.

### AI stylist

- The user describes what they need in plain language, for example "dinner out, 45°F and raining".
- The stylist returns three outfits built only from owned items, each with a one-line reason.
- A toggle lets the stylist include wishlist items, which are badged in the result.
- The user can swap a single item, regenerate, or save an outfit to the board.
- A thumbs up or down on each suggestion is stored and used in later suggestions.

### Style learning

- The user uploads inspiration images or screenshots, for example from Pinterest.
- The AI turns them into a written style profile: palette, silhouettes, typical combinations, things to avoid.
- The user can read and edit the profile. The stylist uses it on every request.
- Connecting a Pinterest board directly is a later option; image upload comes first.

### Wishlist

- An item added with status "wishlist" appears in a separate wishlist view with a badge.
- Wishlist items can be placed on boards to see how they work with owned pieces.
- "Mark as purchased" moves the item into the closet.

## Phase 3: Planning

The app proposes outfits for a day, a week or a trip from the location, the weather forecast and calendar events, and the user accepts or changes them.

### Day and week

- The user picks a date and a location; home is the default.
- The app pulls the forecast and suggests an outfit suited to temperature, rain and wind.
- A week view shows seven days with weather and assigned outfits, and avoids repeating the same outfit.
- Outfits can be assigned by hand from saved outfits or generated by the stylist.

### Trips

Before planning a trip the app asks:

1. Where, and on which dates or for how many days?
2. What activities are planned (dinners, hiking, work, beach)?
3. Is there laundry access?
4. Carry-on only or checked bag?

It then produces:

- An outfit for each day, matched to that day's forecast and activities.
- A consolidated packing list that reuses pieces across days to keep the bag small.
- Suggested additions the outfits do not cover, such as a rain layer, an extra warm layer, or sleepwear.
- Gaps where the closet has nothing suitable, with an option to add the missing piece to the wishlist.

Forecasts cover roughly the next two weeks. For trips further out, the app plans from typical weather for that place and month and refreshes when a forecast becomes available.

### Calendar integration

- The user connects Google Calendar with read-only access.
- Events appear on the day and week views.
- The stylist takes the event into account, for example a work presentation or a dinner reservation.
- The app does not write to the calendar.

## Phase 4: Wear tracking and resale handoff

Wear tracking shows which items earn their place, and resale handoff turns the ones that do not into ready-to-post listings.

### Wear tracking

- A planned outfit can be marked as worn with one tap; an outfit or single items can also be logged for any date.
- Each item shows its wear count and last-worn date.
- Items with a price show cost per wear.
- An insights view lists items not worn in the last six months and the most-worn items.

### Resale handoff

- Any item can be flagged "to sell".
- The app drafts a listing: title, description, brand, size, color, condition and suggested category.
- The draft and the item's photos can be copied or downloaded for posting on Depop and Poshmark.
- Posting happens on those platforms by hand. Marking an item as sold archives it.

## Technical approach

The recommended build is a React web app installable to the phone's home screen, backed by Supabase for the database, sign-in and image storage. These are proposals for a build done with AI coding tools, not fixed decisions.

| Need | Proposed approach |
| --- | --- |
| Front end | React web app (Next.js), installable as a PWA, designed for phone widths first |
| Database, auth, image storage | Supabase: Postgres, magic-link and Google sign-in, storage buckets |
| Access control | Row-level security: each user reads and writes only their own rows |
| Background removal | An in-browser model or a hosted API; choose after testing both on 20 real closet photos |
| Tagging and stylist | A vision-capable LLM called from server functions, returning structured JSON |
| Link import | Server-side fetch of the product page's Open Graph and schema.org product data |
| Weather | A forecast API queried by location and date |
| Calendar | Google Calendar API, read-only scope |

### Data model

| Table | Holds | Key fields |
| --- | --- | --- |
| users | User accounts (one at launch) | id, email, name, home location |
| items | One row per clothing item | owner, type, brand, size, color, price, source link, status, notes |
| item\_images | Original and cutout files | item, kind (original or cutout), storage path |
| outfits | Saved outfits | owner, name, occasion, season, preview image |
| outfit\_items | Items on a board | outfit, item, position, scale, layer |
| inspirations | Uploaded style images | owner, storage path |
| style\_profiles | Written style summary | owner, profile text, last updated |
| plans | A day, week or trip | owner, kind, location, start and end dates, trip answers |
| plan\_days | One day of a plan | plan, date, outfit, forecast snapshot |
| wear\_logs | What was worn when | item, outfit, date |
| stylist\_feedback | Thumbs up or down | owner, outfit suggestion, rating |

### Build order

The milestone-by-milestone order is in the Build plan for Claude Code section below.

## Build plan for Claude Code

The build is split into 16 milestones, each sized for one Claude Code session and each ending in something that can be checked on a phone. A milestone starts only when the one before it passes its check.

### Phase 1: Closet

| # | Milestone | What gets built | Done when |
| --- | --- | --- | --- |
| 0 | Foundations | Repo, Next.js PWA shell, Supabase project, tables for users, items and item\_images with row-level security, sign-in with the allowlist, first deploy | Amie signs in on her phone and sees an empty closet |
| 1 | Add by photo | Photo upload to storage, item created with a manually chosen type, closet grid | A photo taken on the phone appears in the grid |
| 2 | Background removal | Cutout pipeline, original kept, retry and keep-original actions | 20 real closet photos processed; cutouts show in the grid |
| 3 | AI tagging | Vision call returning type, brand and color as JSON; confirm screen with unsure fields highlighted | A new photo arrives at the confirm screen pre-filled |
| 4 | Browse and edit | Type filter chips, item detail, edit, archive, delete | Filtering by type works; an item can be corrected and removed |
| 5 | Link import | Server-side product page fetch, pre-filled confirm screen, photo fallback | Five product links from different retailers import or fall back cleanly |
| 6 | Batch and install | Multi-photo review queue, home-screen install, loading and error states | 10 photos queued in one action; app opens from the home screen |

**Gate before phase 2:** 30 real items are in the closet and the phase 1 success targets have been measured.

### Phase 2: Outfits

| # | Milestone | What gets built | Done when |
| --- | --- | --- | --- |
| 7 | Outfit board | Outfits and outfit\_items tables, board with move, resize and layer, save, flat-lay auto-layout and image export | An outfit is built, saved, reopened and exported as an image |
| 8 | AI stylist | Request box, three suggested outfits with reasons, swap, regenerate, save, thumbs feedback | A plain-language request returns three outfits using only owned items |
| 9 | Wishlist and filters | Wishlist status and view, mark as purchased, brand, color and size filters | A wishlist item is styled on a board, then moved into the closet |
| 10 | Style learning | Inspiration upload, generated style profile, profile editor, profile used by the stylist | Stylist output changes after the profile is edited |

**Gate before phase 3:** at least 10 saved outfits, and stylist suggestions are being kept more often than discarded.

### Phase 3: Planning

| # | Milestone | What gets built | Done when |
| --- | --- | --- | --- |
| 11 | Day and week | Plans and plan\_days tables, forecast lookup, day suggestion, week view without repeats | A week is planned with weather shown on each day |
| 12 | Trips | Trip questions, per-day outfits, packing list, suggested additions, closet gaps to wishlist | A real upcoming trip produces a packing list |
| 13 | Calendar | Google Calendar read-only connection, events on day and week views, events passed to the stylist | A calendar event changes the suggested outfit for that day |

### Phase 4: Extras

| # | Milestone | What gets built | Done when |
| --- | --- | --- | --- |
| 14 | Wear tracking | Wear\_logs table, mark as worn, wear count, last worn, cost per wear, insights view | A week of wears is logged and the unworn list is correct |
| 15 | Resale handoff | To-sell flag, generated listing draft, copy and download, mark as sold | A draft is copied into a Depop and a Poshmark listing form |

### Working with Claude Code

1. Export this PRD as Markdown and commit it to the repo as `docs/PRD.md`.
2. Add a `CLAUDE.md` at the repo root with the stack, folder layout, the commands to run, test and deploy, and the rule "build only the milestone named in the prompt".
3. Keep a `docs/PROGRESS.md` listing each milestone, its status, and any decisions made along the way.
4. Put the 20 test closet photos and five test product links in the repo so every session checks against the same inputs.
5. Run one milestone per session: ask for a plan first, review it, then let it build, test and commit.
6. Check the "done when" condition by hand on a phone before starting the next milestone.

Kickoff prompt for each session:

```
Read docs/PRD.md and docs/PROGRESS.md.
We are building milestone <number>: <name>.
Scope: only what the Build plan table lists for this milestone.
First, give me a plan: files to add or change, schema migrations, and how you will test it.
Wait for my approval before writing code.
When done: run the tests, tell me how to verify the "done when" condition on my phone, and update docs/PROGRESS.md.
```

## Success criteria

Phase 1 succeeds if most of Amie's regularly worn wardrobe is in the app within four weeks and adding an item stays quick. The targets below are proposed and open to change.

| Measure | Proposed target |
| --- | --- |
| Regularly worn items digitized four weeks after launch | 80% |
| Time to add and confirm one item from a photo | Under 30 seconds |
| Items where AI type and color need no correction | 80% |
| Cutouts accepted without retry | 90% |
| Link imports that return an image and at least brand or name | 70% |

Later phases are judged by use: outfits saved per week in phase 2, and whether the next real trip is packed from the app in phase 3.

## Risks and open questions

The largest risk is the effort of digitizing a whole wardrobe; if adding items is slow, nothing after phase 1 matters.

| Risk | Effect | Mitigation |
| --- | --- | --- |
| Digitizing 100+ items is tedious | Closet stays half-empty | Batch upload, fast confirm screen, start with most-worn items |
| Retailer pages block automated fetching | Link import fails often | Photo or screenshot fallback; treat link import as best-effort |
| Cutouts fail on white, black or sheer items and on hanging photos | Messy grid and boards | Retry, keep-original option, photo tips on the add screen |
| Size cannot be read from a photo | Size left blank | Optional field; remember the user's usual size per type as a default |
| Pinterest board access may not be available through its API | No direct board import | Image and screenshot upload first |
| Stylist suggests combinations that do not work | Loss of trust in the stylist | Editable style profile, thumbs feedback, easy item swap |
| AI and image-processing costs | Running cost | Low volume with one user; set a monthly spend cap |

### Open questions

- [ ] Should the type list grow beyond the six? Dresses, sweaters, shorts and bags do not fit cleanly.
- [ ] When closet sharing is added, can invited people only suggest outfits, or also edit the closet?
- [ ] Should one photo containing several items be supported, or always one item per photo?
- [ ] Is price captured for every item, given cost per wear depends on it?
- [ ] Which color palette is used for the color field, and how many colors?
- [ ] Is the forecast shown in Fahrenheit only?
- [ ] Is the final name Drape or Hangr? Drape is the working name for now.
