# Weather Application Low-Fidelity Wireframe Guidance (Senior UI/UX Designer)

## 1) Wireframe Objective
Provide clear, low-fidelity layout guidance so designers can quickly produce wireframes for a browser-based weather app MVP with a mobile-first responsive experience.

## 2) Design Principles for Low-Fidelity Stage
1. **Prioritize utility:** Current weather should be visible immediately.
2. **Simple hierarchy:** Search first, weather summary second, forecast third, errors contextual.
3. **Actionable states:** Every failure state must include a next action (Retry, Edit Search).
4. **Responsive continuity:** Same mental model on desktop and mobile.

---

## 3) Screen Blueprint: Home Page

### 3.1 Overall Layout (Desktop)
Use a vertical page structure with 5 stacked zones:
1. **Top Header / Location Bar**
2. **Search Section**
3. **Current Weather Card**
4. **5-Day Forecast Section**
5. **Error Message Section** (conditionally visible)

### 3.2 Section-by-Section Wireframe Notes

## A) Header / Location Bar
**Placement:** Top of page, full width.

**Elements to draw:**
- App name/logo placeholder (left)
- Active location label (center-left)
- Last updated timestamp (right)
- Optional settings/location-switch icon (far right)

**Wireframe annotation:**
- Keep compact height.
- Should stay visible while scrolling on mobile (sticky optional).

## B) Search Section
**Placement:** Immediately below header.

**Elements to draw:**
- Unified search input field with placeholder: “Search city or ZIP/postal code”
- Search button/icon to the right of input
- Secondary row for:
  - Recent searches chips (optional)
  - Saved locations shortcut

**Wireframe annotation:**
- Input should be prominent and first interactive control.
- Reserve space below input for inline validation message.

## C) Current Weather Card
**Placement:** Below search; visually dominant card.

**Elements to draw inside card:**
- Large current temperature (primary visual)
- Feels-like value
- Weather condition icon placeholder + condition text
- High / Low values
- Quick metric row (humidity, wind, precipitation chance, UV)

**Wireframe annotation:**
- Use clear visual hierarchy: temperature > condition > supporting metrics.
- Keep card concise; avoid charts in low-fidelity MVP.

## D) 5-Day Forecast Section
**Placement:** Below current weather card.

**Elements to draw:**
- Section title: “5-Day Forecast”
- 5 horizontal day rows/cards, each containing:
  - Day label (Mon/Tue...)
  - Condition icon placeholder
  - High / Low temperature
  - Precipitation chance

**Wireframe annotation:**
- Rows should be tappable/clickable for future detail expansion.
- Maintain consistent spacing and repeatable structure.

## E) Error Message Section
**Placement:** Contextual; either below search (input errors) or above weather sections (API errors).

**Elements to draw:**
- Alert container with icon placeholder
- Short error message text
- Primary action button (“Retry” or “Try Again”)
- Optional secondary action (“Edit Search”)

**Wireframe annotation:**
- Do not replace whole page with error unless absolutely necessary.
- Keep weather content visible if stale/last-known data exists.

---

## 4) Screen Blueprint: Search-Focused State

Use this as a variation of the Home page where search is active.

### 4.1 Search Interaction Panel
**Elements to draw under search input:**
- Suggestion list container (for city matches)
- Disambiguation labels (city + state/country)
- ZIP/postal exact match result row
- “No results found” message state

### 4.2 Search Error/Validation State
**Elements to draw:**
- Inline validation text under input (e.g., invalid format)
- Input remains populated for quick correction

**Wireframe annotation:**
- Keep keyboard interaction assumptions in notes (Enter submits).
- Maintain visible path back to weather summary once location selected.

---

## 5) Mobile Responsive Layout Guidance

## 5.1 Mobile Structure (Top to Bottom)
1. Sticky compact header (location + quick status)
2. Full-width search input + icon button
3. Current weather card (single-column)
4. Horizontal-scroll or stacked 5-day forecast cards
5. Error banner/inline error blocks near related components

## 5.2 Mobile Component Behavior
- **Search input:** Full width; thumb-friendly height.
- **Weather card:** Single-column, reduced padding, large temperature remains prominent.
- **Forecast:** Prefer stacked compact rows; optional horizontal cards if readability is maintained.
- **Buttons/CTAs:** Minimum touch target size for Retry/Search actions.

## 5.3 Mobile Wireframe Notes
- Keep key info above fold: location, current temp, condition.
- Avoid side-by-side dense layouts.
- Ensure text wrapping for long location names and error messages.

---

## 6) Suggested Low-Fidelity Deliverables
1. **Desktop Home wireframe** (default loaded state)
2. **Desktop Search-active wireframe** (suggestions + validation)
3. **Desktop API error wireframe** (retry + fallback content)
4. **Mobile Home wireframe**
5. **Mobile Search + Error wireframe**

Each deliverable should include callouts for:
- Component name
- Interaction intent
- State behavior (default/loading/error)

---

## 7) Quick ASCII Layout Reference (Optional)

## Desktop (Lo-Fi)
[Header: Logo | Location | Last Updated | Icon]
[Search Input____________________][Search]
[Recent Chips] [Saved Locations]
[Current Weather Card: Temp | Condition | Feels-like | H/L | Metrics]
[5-Day Forecast]
[Day Row 1]
[Day Row 2]
[Day Row 3]
[Day Row 4]
[Day Row 5]
[Error Banner (conditional): Message | Retry | Edit]

## Mobile (Lo-Fi)
[Header: Location | Status]
[Search Input_____________][Icon]
[Current Weather Card]
[5-Day Forecast Rows/Cards]
[Inline Error / Retry]

This guidance is intended to be directly translatable into grayscale wireframes in Figma, Sketch, or similar tools.
