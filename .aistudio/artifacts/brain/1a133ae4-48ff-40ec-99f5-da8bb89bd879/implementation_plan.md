# Footer WhatsApp Contact Link

This update adds a discreet WhatsApp contact link (`Falar no WhatsApp`) pointing to BRASA's custom redirect URL (`https://links.brasadrones.com.br/contato-raga`) directly beneath the contact email in the left column of the footer.

### User Review & Critical Decisions

> [!IMPORTANT] All placement and styling choices were confirmed during clarification. Review the summary below before proceeding to implementation.

- **Confirmed Decision 1 (Placement)**: Positioned directly beneath the `contato@brasadrones.com.br` email link in the left brand column of the footer.
- **Confirmed Decision 2 (Label & Visual Style)**: Text link labeled `Falar no WhatsApp` paired with a discreet inline icon, following the existing footer link color and hover behavior.

---

### 1. Overview & Core Concept

- **What It Does**: Adds an accessible external link (`https://links.brasadrones.com.br/contato-raga`) below the footer email so visitors can reach BRASA on WhatsApp via the company's own redirect link without exposing or hardcoding a `wa.me` link.
- **Target Audience / Persona**: Clients, partners, and visitors looking for fast, direct commercial or institutional contact from the bottom of the site.
- **Key Value**: Consolidates email and WhatsApp contact channels cleanly beneath the brand mark while keeping navigation and social columns untouched.

---

### 2. User Experience & Visual Design

- **Key User Flows**:
  - Visitors scrolling to the footer see the BRASA logo, followed by `contato@brasadrones.com.br`, and immediately underneath it, the `Falar no WhatsApp` link with a small discreet icon.
  - Clicking `Falar no WhatsApp` opens `https://links.brasadrones.com.br/contato-raga` safely in a new tab (`target="_blank"` with `rel="noopener noreferrer"`).
- **Visual Identity & Theme**:
  - *Color Palette & Mood*: Uses existing footer palette tokens — Deep Navy background (`#030C27`), Cream text (`#FFFAF4/80`), and BRASA Orange (`#FB9627`) on hover and keyboard focus.
  - *Typography & Hierarchy*: Matches the email link (`font-brasa-body` `text-xs`) so both contact items form a unified, low-visual-noise group below the logo.
  - *Component Styling & Layout*: Stacks the email and WhatsApp link vertically (`flex flex-col items-start gap-2 pt-1`) inside the 5-column left area, aligning cleanly across mobile, tablet, and desktop layouts.
- **Interactive Feedback & Motion**:
  - Smooth `transition-colors` shift to `#FB9627` on hover and `focus-visible`, with both icon and label inheriting `currentColor`.

---

### 3. Key Product Decisions & Trade-Offs

- **Decision 1: Custom Redirect URL in Centralized Content Config**
  - *Chosen Approach*: Store the WhatsApp label and URL (`https://links.brasadrones.com.br/contato-raga`) inside the centralized footer content configuration rather than embedding a `wa.me` link or hardcoding it inside JSX.
  - *Why*: Matches the user's explicit redirect architecture and keeps all footer copy and URLs easy to update in one place.
  - *Alternatives Considered*: Direct `wa.me` link or hardcoding inside the component (rejected per requirement and maintainability).

- **Decision 2: Discreet Inline Icon Inheriting Text Color**
  - *Chosen Approach*: Render a compact `14px` monochrome outline icon (`aria-hidden="true"`) beside `Falar no WhatsApp` using `currentColor`.
  - *Why*: Avoids introducing bright green third-party brand badges that would clash with BRASA's dark navy and orange palette, preserving editorial restraint.
  - *Alternatives Considered*: Green WhatsApp pill button (rejected as overly prominent for the footer's restrained visual hierarchy).

---

### 4. Technical Architecture & Data Strategy

- **Component & Content Flow**:

```
┌────────────────────────────────────────────────────────────────────┐
│                      Centralized Site Content                      │
│  • footer.contactEmail: "contato@brasadrones.com.br"               │
│  • footer.whatsapp: { label: "Falar no WhatsApp",                  │
│                       url: "https://links.brasadrones.com.br/..." }│
└─────────────────────────────────┬──────────────────────────────────┘
                                  │
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│                          Footer Component                          │
│                                                                    │
│  ┌──────────────────────────────┐  ┌─────────────┐ ┌────────────┐  │
│  │ Left Brand Column            │  │ Navigation  │ │ Socials    │  │
│  │ • BRASA Logo (light)         │  │             │ │            │  │
│  │ • mailto email link          │  │             │ │            │  │
│  │ • [icon] Falar no WhatsApp   │  │             │ │            │  │
│  │   (new tab, safe rel)        │  │             │ │            │  │
│  └──────────────────────────────┘  └─────────────┘ └────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

- **Data Model & State**:
  - Static configuration only (`footer.whatsapp` object with `label` and `url`); no local component state required.
- **Interactive Component & State Mapping**:
  - **WhatsApp Anchor Click**: Opens `https://links.brasadrones.com.br/contato-raga` in a new browser tab with `rel="noopener noreferrer"` and accessible focus styling.
