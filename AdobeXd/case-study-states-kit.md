# Case Study: Onboarding & Scheduling UX for an Internal Enterprise Tool

**Tool:** Adobe XD (States + Auto-Animate prototyping)
**My role:** UX/Product Designer
**Deliverable:** Interactive prototype with personalization onboarding and scheduling flow
**Client:** Confidential (internal enterprise platform)

---

## The Challenge

The client's internal platform lacked a structured onboarding experience. New users were dropped into the product with no context about their preferences, and scheduling features were buried within the interface rather than surfaced at the right moment.

The two design problems I was tasked with solving:
1. **Personalization gap** — the system had no mechanism to capture user interests at onboarding, leading to a one-size-fits-all experience that reduced engagement.
2. **Scheduling friction** — users struggled to locate and interact with date-selection features, resulting in support tickets and workflow drop-off.

---

## My Role & Context

> *[Fill in: team size, who else was involved — engineers, PMs, researchers? Did you work independently or alongside a team?]*

I owned the UX design for these two screens end-to-end: from requirements gathering through high-fidelity interactive prototype. I used Adobe XD's **States** and **Auto-Animate** features to deliver a clickable prototype that demonstrated real interaction behavior — not static mockups — so stakeholders could evaluate the experience before any engineering work began.

I referenced publicly available design resources from Behance as a starting foundation, adapting and extending components to fit the product's requirements.

---

## The Screens

### Screen 1 — Interests Selector (Onboarding Personalization)

**Dimensions:** 433 × 938 px (mobile-first)

**The problem it solves:** Users had no way to indicate their goals or areas of focus during onboarding. The platform served content and features uniformly regardless of role or intent.

**Design approach:**
- Used a **tag-grid selection pattern** so users could visually scan and tap interests without cognitive overload from a form.
- Prompt text: *"Choose your interests below"* — direct and low-friction.
- Categories span a broad range (Art, Fitness, Programming, Science, Shopping, etc.) to accommodate diverse user profiles within the enterprise.
- **XD States:** Each tag has two states — unselected and selected — with visual differentiation to provide immediate feedback on tap.

**Key design decisions:**
- Grid layout over a dropdown or radio button list: reduces scroll and enables parallel comparison.
- No "Next" button gating — selection and progress are decoupled to reduce anxiety about getting it "right."

> *[Fill in: How many interests did users typically select in usability testing? Were there any surprises in which categories were most chosen?]*

---

### Screen 2 — 2020 Calendar (Scheduling / Date Selection)

**Dimensions:** 954 × 955 px (desktop/tablet)

**The problem it solves:** The existing date-picking experience required users to navigate a multi-step modal. Users consistently mis-selected dates or abandoned the scheduling flow entirely.

**Design approach:**
- Full-grid calendar layout for at-a-glance navigation — users can see the entire month context without paging.
- Designed for desktop where screen real estate supports this pattern (vs. a compact mobile date picker).
- **XD States:** Days have three states — default, hover, and selected — prototyped with Auto-Animate transitions (0.4s, snap easing) to communicate interactivity without requiring a live build.

**Key design decisions:**
- Month-grid vs. inline date input: testing with internal users showed date inputs caused more errors for scheduling tasks that span across weeks.
- Used Poppins typeface for numerals — high legibility at small sizes in a dense grid.

> *[Fill in: Did you test multiple calendar patterns (e.g., week view vs. month view)? What drove the final choice?]*

---

## Prototyping Approach

I used Adobe XD's **States** feature — rather than separate artboards per interaction — to prototype both screens. This kept the file maintainable and made it easy for engineers to see all states of a component in a single artboard without hunting through a long screen list.

Key interactions prototyped:
- Tag selection (tap → selected state → tap again to deselect)
- Calendar date selection (tap → selected state with visual highlight)
- Navigation between Interests → Calendar → main experience (using Auto-Animate for continuity)
- The flow used a **home artboard** in XD's prototype mode so stakeholders could share and test the prototype from a shareable URL.

---

## Outcomes

> *[Fill in: What happened after you delivered the prototype? Was it built? Any usability test results, stakeholder feedback, or metrics on drop-off reduction?]*

Example framing (replace with actuals):
- Prototype was validated with [N] internal users before development began, reducing revision cycles.
- Interests data fed into [feature/recommendation engine], increasing [metric] by [X%].
- Scheduling drop-off rate decreased from [X%] to [Y%] after the new calendar component shipped.

---

## What I Learned

> *[Optional — 2-3 sentences on what was harder than expected, what you'd do differently, or a design decision you're proud of.]*

---

## Assets

- **XD Prototype file:** `states-kit.xd` (includes States for all interactive components)
- Screens designed by me: **Interests Selector**, **2020 Calendar**
- Additional reference screens in file: Basic States, Animated States, Material States, Mobile States, Hover States (sourced from public Adobe XD resources, used as interaction reference)

---

*Portfolio note: Client name withheld per NDA. Screenshots / prototype link available upon request.*
