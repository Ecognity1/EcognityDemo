# Weather Application Information Architecture (UX Architecture)

## 1) IA Principles
1. **Clarity first:** Users should reach “current weather now” in one step.
2. **Shallow navigation:** Keep top-level structure minimal and predictable.
3. **Task-based grouping:** Organize content by user intent (check now, plan ahead, change location).
4. **Progressive disclosure:** Show essentials first; details on demand.

---

## 2) Main Pages

## Page A: Home (Default)
**Purpose:** Quick weather overview for selected location.

**Primary content blocks:**
- Location header (current location name + change location action)
- Current weather card (temp, feels-like, condition, high/low, last updated)
- 5-day forecast preview (daily cards)
- Quick details strip (humidity, wind, precipitation chance, UV)
- System status/error banner area (contextual)

## Page B: Search
**Purpose:** Find weather by city or ZIP/postal code.

**Primary content blocks:**
- Unified search input
- Search mode hint (city or ZIP/postal accepted)
- Suggested results / disambiguation list
- Recent searches
- Saved locations
- Validation/error feedback region

## Page C: Forecast Details
**Purpose:** Deeper planning view for near-term forecast.

**Primary content blocks:**
- Selected day summary (condition, high/low)
- Day-level details (precipitation, wind, humidity, sunrise/sunset)
- Navigation to previous/next day
- Back-to-home control

## Page D: Location Management
**Purpose:** Manage saved and recent locations.

**Primary content blocks:**
- Saved locations list (reorder/remove/select)
- Recent locations list
- Add location action (routes to Search)

## Page E: Error/Recovery State (Overlay/Inline, not full standalone page)
**Purpose:** Handle API/network failures and provide recovery actions.

**Primary content blocks:**
- Non-technical error message
- Retry action
- Last-known weather timestamp (if available)
- Continue via Search action

---

## 3) Navigation Structure

## Primary Navigation (Bottom bar on mobile / top nav on desktop)
1. **Home**
2. **Search**
3. **Locations**

## Secondary Navigation
- From Home → tap day card → Forecast Details
- From Home → tap location name/change icon → Search
- From Search results → select location → Home (updated context)
- From Locations → select location → Home (updated context)

## Contextual Navigation Rules
- Keep one active location context globally.
- Preserve back behavior to previous screen/state.
- Error states should not trap users; always offer Retry and Search.

---

## 4) Key Components (Reusable)

1. **Global Header Component**
   - App title/icon
   - Active location label
   - Last updated timestamp (where relevant)

2. **Search Component**
   - Input with submit action
   - Inline validation states
   - Suggestion/disambiguation list

3. **Current Weather Card**
   - Temperature, feels-like, condition
   - High/low
   - Weather icon

4. **Forecast List/Card Component**
   - 5-day summaries
   - Tap-to-expand or tap-to-details behavior

5. **Weather Metric Chip/Tile**
   - Humidity, wind, UV, precipitation chance, visibility

6. **Location List Component**
   - Saved/recent location rows
   - Select/remove actions

7. **System Message Component**
   - Error/warning/info styles
   - Retry CTA

8. **Loading/Skeleton Component**
   - Consistent perceived performance while data loads

---

## 5) User Flow Between Screens

## Flow 1: Default Check (Fast Path)
1. App opens → **Home**
2. User reviews current weather + 5-day preview
3. User exits or checks details

## Flow 2: City Search Path
1. User taps **Search**
2. Enters city name
3. Selects disambiguated result
4. App routes to **Home** with updated location weather

## Flow 3: ZIP/Postal Search Path
1. User taps **Search**
2. Enters ZIP/postal code
3. Resolves location
4. App routes to **Home** with updated context

## Flow 4: Forecast Planning Path
1. From **Home**, user taps a forecast day
2. Navigate to **Forecast Details**
3. User reviews day-level metrics
4. User returns to **Home**

## Flow 5: Invalid Input Recovery Path
1. User submits invalid search in **Search**
2. Inline validation message shown
3. User edits input
4. Successful result routes to **Home**

## Flow 6: API Failure Recovery Path
1. User on **Home** or after Search; API fails
2. Inline/overlay error message appears
3. User taps Retry OR navigates to Search
4. On success, return to normal **Home** state

---

## 6) Content Grouping (Simple, User-Friendly)

## Group 1: “Now” (Immediate Decisions)
- Current temperature
- Feels-like
- Condition
- High/low
- Last updated

## Group 2: “Next 5 Days” (Planning)
- Forecast day cards
- Precipitation probability
- Day-level details on demand

## Group 3: “Location” (Context Control)
- Active location
- Search input
- Saved/recent locations

## Group 4: “System Feedback” (Trust & Recovery)
- Loading state
- Validation errors
- API error + retry
- Stale data indicator

---

## 7) Simplified IA Map
- **Home**
  - Current Weather
  - 5-Day Forecast
  - Quick Metrics
  - Error/Status Banner
- **Search**
  - Search Input (City / ZIP / Postal)
  - Suggestions/Disambiguation
  - Recent/Saved Locations
  - Validation Feedback
- **Forecast Details** (from Home)
  - Day Summary
  - Detailed Metrics
- **Locations**
  - Saved Locations
  - Recent Locations
  - Add Location (to Search)

This IA keeps the experience lightweight: users can check weather quickly, change location easily, and recover from errors without leaving core flows.
