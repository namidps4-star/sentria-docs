# SentrIA Landing Page — Master Design & Implementation Brief

> **Purpose:** This document is the source-of-truth prompt for an AI coding/design agent implementing or redesigning the SentrIA landing page.
>
> **Primary goal:** Build a distinctive, premium, editorial-quality landing page that feels like a serious operational intelligence product — not a generic SaaS template — while preserving the existing product content, functionality, routes, branding, and technical architecture.

---

## 0. NON-NEGOTIABLE INSTRUCTIONS

Before changing anything:

1. **Inspect the existing project first.**
   - Identify the framework, routing, styling system, component library, animation library, build system, and asset structure.
   - Find the current landing-page route.
   - Find the existing copy/content.
   - Find the `landing page pictures` / landing-page asset folder.
   - Identify existing SentrIA logo/brand assets.
   - Identify existing dashboard screenshots/components.
   - Identify language handling for French and English.
   - Identify what must remain functional.

2. **Do not rebuild the application from scratch.**
   Reuse the existing architecture and components where appropriate.

3. **Do not remove existing content.**
   The redesign must reorganize, present, animate, or improve existing content — not silently delete it.

4. **Do not break existing functionality.**
   Existing links, CTAs, language switching, navigation, authentication entry points, analytics, forms, and routes must continue working unless explicitly instructed otherwise.

5. **Do not copy any reference website literally.**
   References are design research only. Extract principles, then create an original SentrIA visual language.

6. **Do not invent visual details because they are convenient.**
   When something is unclear, inspect the current project, existing assets, and references before deciding.

7. **Do not produce a generic AI/SaaS landing page.**
   Avoid the predictable combination of:
   - purple/blue gradients
   - excessive glassmorphism
   - giant generic rounded cards
   - stock photography
   - meaningless blobs
   - repetitive 3-column cards
   - generic "AI-powered platform" messaging
   - excessive badges
   - animation everywhere

8. **Motion must have a purpose.**
   Every animation should communicate hierarchy, continuity, transformation, product intelligence, or interaction.

9. **The final result must feel premium at desktop and mobile sizes.**
   Do not optimize only for a screenshot.

10. **Do not claim the implementation is complete until it has been tested.**
    Test:
    - desktop
    - tablet
    - mobile
    - French
    - English
    - reduced-motion preference
    - keyboard navigation
    - image loading
    - links/CTAs
    - production build

---

# 1. PRODUCT CONTEXT

SentrIA is an operational intelligence product.

The landing page should communicate that SentrIA does not merely display alerts.

Core product idea:

> **SentrIA shows the evidence, the confidence, the impact and the recommended action behind every operational risk. So your team decides faster, and the outcome feeds back into the system.**

The visual language should therefore communicate:

- evidence
- intelligence
- operational clarity
- confidence
- risk visibility
- action
- speed
- feedback
- enterprise credibility
- human decision-making

The site should feel like a product that helps people **see what matters, understand why it matters, and decide what to do next.**

---

# 2. PROVIDED VISUAL REFERENCES

The supplied dashboard references are included with this brief.

### French dashboard reference

![SentrIA dashboard — French reference](./sentria-dashboard-reference-fr.png)

### English dashboard reference

![SentrIA dashboard — English reference](./sentria-dashboard-reference-en.png)

These images are **visual references**, not assets to blindly place everywhere.

Study:

- composition
- whitespace
- dashboard proportions
- typography hierarchy
- navigation
- dark/light contrast
- lime accent
- data visualization
- alert hierarchy
- card density
- visual rhythm
- product credibility

Use the real SentrIA product interface where possible.

---

# 3. EXTERNAL DESIGN REFERENCES

Use these references as research material.

## Overall interaction direction

### Inspirux

https://inspirux.com/?ref=landdding.com

What to extract:

- large-scale typography
- generous whitespace
- oversized editorial composition
- words/text moving with a flowing/wavy motion
- motion occupying a meaningful portion of the viewport
- scroll-driven storytelling
- cursor/hover blur or magnifier-like interaction
- directional arrow encouraging the user to continue
- strong transitions between sections
- typography treated as a visual object rather than ordinary paragraph text

Do NOT copy its visual identity.

Translate the underlying idea into SentrIA.

---

## Page structure references

### Reference 1

https://21st-aura-svelte-preview-jdpo1k26v-larsen3.vercel.app/

Extract:

- rounded top navigation treatment
- logo positioning
- spacing
- relationship between navigation and hero

Keep SentrIA's own branding and navigation elements.

### Reference 2

https://inspirux.com/?ref=landdding.com

Extract:

- oversized final/footer brand treatment
- large contact CTA
- editorial footer composition
- large email treatment
- visual ending that feels intentional rather than like a normal SaaS footer

SentrIA footer direction:

**SentrIA**

Full-width or near-full-width brand treatment.

Contact email:

**hello.sentria@gmail.com**

Use a large email CTA with a directional arrow.

---

# 4. ART-DIRECTION REFERENCES

Study these three references:

### San Diego

https://sandiego-template.modulify.website/

### Manila

https://manila-template.modulify.website/

### Vancouver Plus

https://vancouverplus-template.modulify.website/

Extract the underlying interaction principles:

- opening/entrance typography
- typography transformation
- dramatic first viewport
- image reveal
- product/dashboard reveal
- scroll-linked movement
- scale transitions
- layering
- controlled depth
- section transitions
- editorial composition

Do not copy their exact layout, text, colors, or components.

---

# 5. HERO DIRECTION

The hero is the most important section.

It must immediately communicate:

**SentrIA sees operational risk, explains the evidence behind it, gives confidence/context, and recommends action.**

The hero should NOT look like:

> "Welcome to SentrIA — the next generation AI platform."

Avoid generic SaaS language and generic hero layouts.

---

## Hero concept

Use the visual energy of the Inspirux-style flowing/waving typography.

Create a large typographic statement whose motion feels like a fabric/banner/wave moving through space.

The animation should occupy a significant portion of the first viewport.

The movement should be:

- smooth
- slow enough to read
- physically coherent
- premium
- responsive to scroll or interaction
- never chaotic
- never seizure-inducing
- never distracting from the message

Possible conceptual relationship:

### Primary visual idea

**See the risk.  
See the evidence.  
See what to do next.**

Then support it with the existing SentrIA product statement:

> SentrIA shows the evidence, the confidence, the impact and the recommended action behind every operational risk. So your team decides faster, and the outcome feeds back into the system.

Do not replace existing approved copy without checking the current project first.

---

# 6. HERO TYPOGRAPHY

The word:

**SentrIA**

should have a distinctive entrance treatment inspired by the opening typography behavior in the visual references.

Important:

- It must still feel like SentrIA.
- Do not use a generic AI-tech font.
- Do not distort the logo itself if the existing logo is a protected brand asset.
- If using display typography, keep the actual logo and display wordmark conceptually separate.

The opening should feel like the page is **revealing a world**, not simply fading in a heading.

Potential motion language:

1. page begins quiet
2. typography appears/reveals
3. letters or wordmark expand/reorganize
4. supporting message enters
5. directional cue appears
6. product/dashboard begins to enter the visual field
7. scrolling transitions into the next section

---

# 7. DASHBOARD REVEAL

The SentrIA dashboard should be a major visual proof point.

Do not treat it as an ordinary screenshot sitting inside a card.

It should feel like the product is being **revealed**.

Take inspiration from the image/dashboard movement in the visual references.

Possible effects:

- perspective entrance
- scale-up
- masked reveal
- vertical translation
- subtle parallax
- layered depth
- controlled rotation
- viewport-based transformation

The movement must remain professional.

Avoid:

- spinning dashboards
- exaggerated 3D
- floating UI everywhere
- constant bouncing
- gimmicky zooms

---

# 8. LANGUAGE-SPECIFIC DASHBOARD REFERENCES

The landing page has French and English versions.

Use the supplied references appropriately.

### French

Use:

`./sentria-dashboard-reference-fr.png`

### English

Use:

`./sentria-dashboard-reference-en.png`

Do not show French dashboard content on the English experience or English dashboard content on the French experience if language-specific assets/components exist.

If the project already contains real dashboard components, prefer rendering the real interface over a static image when that produces a better result and does not create unnecessary complexity.

---

# 9. LANDING PAGE SECTOR VISUAL STORY

The project contains a landing-page pictures/assets folder.

Inspect the filenames carefully.

The filenames indicate which sector a picture belongs to.

Example conceptual grouping:

```text
logistics-01
logistics-02
logistics-03

retail-01
retail-02

finance-01
finance-02
```

Do not assume the actual sector names.

**Read the real filenames.**

Group assets by sector.

If multiple images belong to the same sector, treat them as one visual story.

---

# 10. SECTOR VIDEO / MOTION SEQUENCE

Create a polished visual sequence showing how SentrIA applies to different sectors.

The sequence should feel like a premium product film, not a slideshow.

Requirements:

- smooth transitions
- no choppy cuts
- no pixelation
- no blurry scaling
- no unnecessary zooming
- preserve image quality
- use appropriate image dimensions
- preload or optimize assets where necessary
- avoid layout shifts
- maintain consistent timing
- respect reduced-motion preferences

Each sector should communicate something concrete about SentrIA's ability to understand operational risk in that environment.

Do not invent fake claims.

Use the existing product messaging/content.

---

## Sector transition concept

Example conceptual sequence:

```text
SECTOR
   ↓
Operational context
   ↓
Visual evidence
   ↓
Detected risk
   ↓
Confidence / impact
   ↓
Recommended action
```

The viewer should understand:

> "SentrIA is not just showing an industry picture. It understands operational situations inside that industry."

---

# 11. DO NOT MAKE THE VIDEO CHOPPY

This is a hard requirement.

Avoid:

- abrupt image swaps
- random Ken Burns effects
- excessive zoom
- excessive crossfades
- inconsistent durations
- animations triggered too late
- low-resolution images being stretched
- multiple animations competing simultaneously

Use:

- carefully timed transitions
- subtle movement
- depth
- masking
- opacity
- scale
- directional motion
- scroll-linked choreography where appropriate

The result should feel closer to a **premium product launch film** than a carousel.

---

# 12. CURSOR / HOVER INTERACTION

Use the reference concept of a blurry circle / magnifier.

Possible behavior:

- subtle cursor-following light
- soft magnification
- localized blur/reveal
- image detail reveal
- text interaction

Important:

The effect must be subtle.

It should feel like:

> "The interface is responding to my attention."

Not:

> "There is a giant glowing cursor following me."

Requirements:

- desktop only where appropriate
- no dependency on hover for core information
- mobile must have a complete non-hover alternative
- respect reduced motion
- do not reduce readability

---

# 13. SCROLL EXPERIENCE

Scrolling should feel choreographed.

Think of the page as a sequence of scenes rather than a collection of sections.

Suggested rhythm:

```text
HERO
  ↓
PRODUCT PROMISE
  ↓
DASHBOARD REVEAL
  ↓
HOW SENTRIA THINKS
  ↓
EVIDENCE / CONFIDENCE / IMPACT / ACTION
  ↓
SECTOR STORIES
  ↓
PRODUCT PROOF
  ↓
CTA
  ↓
OVERSIZED SENTRIA FOOTER
```

This is a conceptual structure.

**Inspect the existing page before implementing it.**

If the current page already has important sections, preserve them and improve their hierarchy rather than deleting them.

---

# 14. MOTION SYSTEM

Define a coherent motion language before implementing individual animations.

Motion should have categories.

## A. Entrance motion

Used when a section first appears.

Examples:

- opacity
- translate
- mask reveal
- clip-path reveal
- scale

## B. Scroll motion

Used to create continuity.

Examples:

- parallax
- image movement
- typography drift
- dashboard scale
- section overlap

## C. Interaction motion

Used for user actions.

Examples:

- hover
- button movement
- cursor effects
- focus
- navigation transitions

## D. Transformation motion

Used when one visual state becomes another.

Examples:

- image → dashboard
- sector → operational insight
- headline → supporting message

Do not use the same animation everywhere.

---

# 15. MOTION PERFORMANCE

Use the project's existing animation stack if one exists.

Prefer GPU-friendly properties such as:

- transform
- opacity

Avoid expensive continuous layout calculations.

Use:

- IntersectionObserver where appropriate
- requestAnimationFrame only where justified
- CSS transforms
- motion libraries already installed in the project
- lazy loading for below-the-fold media

Do not add a large animation dependency if the project already has a suitable one.

---

# 16. REDUCED MOTION

Support:

```css
@media (prefers-reduced-motion: reduce)
```

When reduced motion is enabled:

- disable large parallax
- disable cursor-following effects
- reduce transitions
- avoid continuous movement
- keep content fully visible
- preserve usability

The site must still look intentional without motion.

---

# 17. NAVIGATION

Use the rounded topbar inspiration from the reference.

But preserve SentrIA's existing navigation elements.

The navigation should feel:

- compact
- premium
- calm
- readable
- intentional

Do not add unnecessary navigation items.

If the project already has:

- language switcher
- login
- dashboard CTA
- contact CTA

preserve them.

---

# 18. FOOTER

The footer should be a major visual ending.

Use an oversized:

# SentrIA

treatment spanning most or all of the available width.

The footer should feel like the final scene of the landing page.

Include:

**hello.sentria@gmail.com**

with a large directional arrow.

The footer should not look like a standard SaaS footer grid.

Keep necessary legal/navigation links, but visually subordinate them to the main editorial ending.

---

# 19. DESIGN LANGUAGE

Create one coherent SentrIA system.

## Typography

Prioritize:

- strong display typography
- high contrast between headline and body
- controlled line lengths
- large editorial scale
- precise spacing

Do not randomly use many fonts.

If the project already has a brand font, preserve it.

If typography needs improvement, inspect the existing brand assets before selecting replacements.

---

## Color

Use the existing SentrIA visual identity.

The supplied dashboard references strongly establish:

- dark/near-black
- white/off-white
- SentrIA lime accent
- restrained secondary colors

Do not introduce random gradients.

Use color primarily for:

- emphasis
- status
- action
- navigation
- product signals

---

## Shape

Use rounded geometry selectively.

Do NOT turn every element into a rounded card.

Create hierarchy through:

- scale
- whitespace
- contrast
- typography
- composition

rather than endless containers.

---

# 20. IMAGE TREATMENT

Images should feel curated.

Avoid:

- generic stock treatment
- random rounded corners everywhere
- low-resolution assets
- excessive overlays
- fake 3D frames

Use images as editorial/product storytelling elements.

Where appropriate:

- crop intentionally
- reveal through masks
- use scale
- use layered composition
- combine with typography
- connect imagery to product intelligence

---

# 21. RESPONSIVE DESIGN

The desktop composition must not simply shrink on mobile.

Create intentional responsive behavior.

## Desktop

Can use:

- oversized typography
- wide dashboard composition
- layered imagery
- horizontal movement
- large footer typography

## Tablet

Reduce:

- typography scale
- overlap
- simultaneous motion

## Mobile

Prioritize:

- readable hierarchy
- fast loading
- simple navigation
- vertical storytelling
- touch interactions
- accessible CTAs

Replace hover-only effects with touch-safe alternatives.

Do not make mobile a broken desktop layout.

---

# 22. ACCESSIBILITY

Maintain:

- semantic HTML
- correct heading hierarchy
- keyboard navigation
- visible focus states
- sufficient contrast
- accessible buttons/links
- meaningful alt text
- reduced-motion support

Decorative images should not create unnecessary screen-reader noise.

---

# 23. PERFORMANCE

The page must remain fast despite the visual ambition.

Audit:

- image sizes
- image formats
- lazy loading
- responsive images
- font loading
- animation cost
- JavaScript bundle impact
- layout shifts
- unnecessary dependencies

Do not sacrifice performance for decorative effects.

If creating a video from images:

- use an efficient format
- avoid huge files
- provide a fallback
- respect mobile bandwidth
- avoid loading all sector media at once if unnecessary

---

# 24. CONTENT PRESERVATION RULE

This is critical.

**Do not remove existing content simply because the new design is cleaner.**

Before modifying the page, create a content inventory:

```text
Existing section:
Existing headline:
Existing body:
Existing CTA:
Existing link:
Existing image:
Existing functionality:
Language:
```

After implementation, verify that every required content item still exists.

If you believe content should be removed, stop and explain why rather than silently deleting it.

---

# 25. ORIGINALITY RULE

The references are inspiration.

Do not reproduce:

- exact layouts
- exact typography
- exact animations
- exact section order
- exact copy
- exact visual effects
- exact composition

Instead:

```text
REFERENCE
    ↓
Extract principle
    ↓
Translate into SentrIA
    ↓
Combine with existing product identity
    ↓
Create original implementation
```

The final page should be recognizable as **SentrIA**, not as a clone of Inspirux, Aura, San Diego, Manila, or Vancouver Plus.

---

# 26. IMPLEMENTATION WORKFLOW

Follow this workflow in order.

## Phase 1 — Audit

Inspect:

- repository
- landing route
- components
- styles
- assets
- fonts
- animations
- existing content
- language system
- dashboard assets
- sector assets

Do not code yet.

---

## Phase 2 — Content map

Create a map of the current landing page.

Identify:

- what stays
- what moves
- what becomes visual
- what becomes animated
- what becomes a CTA
- what must remain untouched

---

## Phase 3 — Design system

Before implementing the full page, define:

- typography scale
- spacing rhythm
- color roles
- border/radius rules
- button treatment
- nav treatment
- motion principles
- image treatment

---

## Phase 4 — Hero

Implement the hero first.

Verify:

- typography
- hierarchy
- entrance motion
- responsive behavior
- performance

---

## Phase 5 — Dashboard reveal

Implement the product/dashboard visual.

Verify:

- correct language asset
- image quality
- motion
- responsive behavior

---

## Phase 6 — Product storytelling

Implement:

- evidence
- confidence
- impact
- recommended action
- operational feedback loop

Make this feel like a product narrative, not a feature checklist.

---

## Phase 7 — Sector stories

Inspect the asset folder.

Group assets by actual filename.

Build the sector storytelling sequence.

---

## Phase 8 — Footer

Implement the oversized SentrIA ending and email CTA.

---

## Phase 9 — Responsive pass

Test:

- 1440px+
- 1280px
- 1024px
- 768px
- 480px
- 375px

---

## Phase 10 — Accessibility + performance

Run:

- accessibility checks
- production build
- responsive tests
- reduced-motion tests
- image loading tests

---

# 27. QUALITY BAR

Before calling the work complete, ask:

### Brand

Does this unmistakably feel like SentrIA?

### Product

Can a visitor understand what SentrIA actually does?

### Hierarchy

Does the eye know where to look first, second, and third?

### Motion

Does animation improve the story?

### Premium quality

Does anything feel cheap, generic, noisy, or template-generated?

### Product proof

Does the dashboard feel like evidence of a real product?

### Performance

Does the page remain fast?

### Mobile

Does mobile feel intentionally designed?

### Accessibility

Can the page be used without relying on animation or hover?

### Originality

Would someone mistake this for a clone of one of the reference sites?

If yes, redesign the affected area.

---

# 28. ACCEPTANCE CRITERIA

The implementation is only complete when all of these are true:

- [ ] Existing landing-page content has been inventoried.
- [ ] Existing required content has not been removed.
- [ ] Existing routes still work.
- [ ] Existing CTAs still work.
- [ ] French version works.
- [ ] English version works.
- [ ] French dashboard visual is used appropriately.
- [ ] English dashboard visual is used appropriately.
- [ ] Dashboard reveal feels premium.
- [ ] Hero has a distinctive SentrIA-specific motion language.
- [ ] Large flowing/wavy typography concept is implemented tastefully.
- [ ] Scroll transitions feel intentional.
- [ ] Cursor/hover effect is subtle and useful.
- [ ] Sector assets are grouped using their actual filenames.
- [ ] Sector storytelling is smooth and high quality.
- [ ] No blurry/pixelated assets are introduced.
- [ ] Footer uses oversized SentrIA treatment.
- [ ] `hello.sentria@gmail.com` is included.
- [ ] Responsive behavior is intentional.
- [ ] Reduced-motion behavior works.
- [ ] Keyboard navigation works.
- [ ] Accessibility basics are preserved.
- [ ] Production build succeeds.
- [ ] No unnecessary dependency bloat was introduced.
- [ ] No reference site was copied literally.
- [ ] No generic SaaS visual language was introduced.

---

# 29. FINAL AI REPORT

When finished, report exactly:

## What I inspected

List the existing architecture, relevant routes, components, and assets.

## What I changed

List each major change.

## What I preserved

List existing content/functionality intentionally preserved.

## Motion system

Explain the major animations and why each exists.

## Responsive behavior

Explain desktop/tablet/mobile differences.

## Performance

Explain image/video optimization and animation performance.

## Accessibility

Explain keyboard, contrast, semantic structure, and reduced motion.

## Testing

Report:

- build result
- lint result if available
- tests
- responsive checks
- language checks
- reduced-motion check

## Remaining issues

Be honest.

Do not say "perfect" or "production-ready" unless the implementation has actually been tested.

---

# 30. CORE CREATIVE DIRECTIVE

Build the page as if SentrIA were launching a premium operational-intelligence product to serious businesses.

The experience should communicate:

> **See the risk. See the evidence. Understand the confidence. Understand the impact. Know what action to take. Learn from the outcome.**

Use:

- editorial scale
- generous whitespace
- controlled motion
- strong typography
- product evidence
- cinematic dashboard reveals
- sector storytelling
- subtle interaction
- deliberate transitions

Avoid:

- generic SaaS templates
- decorative AI effects
- random gradients
- excessive cards
- animation for animation's sake
- stock-looking design
- visual noise
- reference-site cloning

The final result should feel **calm, intelligent, precise, premium, operational, and unmistakably SentrIA.**

---

# 31. IMPORTANT: THINK BEFORE YOU CODE

Do not immediately start editing files.

First provide a short implementation plan containing:

1. Current landing-page architecture
2. Existing design system
3. Existing content inventory
4. Existing animation setup
5. Relevant image/assets discovered
6. French/English implementation
7. Proposed section structure
8. Proposed motion system
9. Files you expect to modify
10. Risks to existing functionality

Then implement.

After implementation, compare the result against this document and the supplied references.

If a requested visual effect conflicts with performance, accessibility, existing functionality, or the real product architecture, preserve the functional requirement and implement the visual idea in the safest technically sound way.

**Do not optimize for looking impressive in a static screenshot. Optimize for the complete user experience.**
