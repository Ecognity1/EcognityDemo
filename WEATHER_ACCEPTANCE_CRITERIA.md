# Weather Application Acceptance Criteria (QA Analyst + Product Owner)

## 1. Scope and Format
This document defines testable acceptance criteria for major weather application features. Criteria are written in **Given/When/Then** format to support QA test case creation and Product sign-off.

## 2. Feature: Home Page Load

### AC-HP-001: Home page is reachable
- **Given** a user opens a supported browser
- **When** the user navigates to the weather app URL
- **Then** the home page loads successfully without authentication prompt
- **And** the page displays search input, current weather section, and forecast section containers

### AC-HP-002: Initial loading state is visible
- **Given** the user has opened the home page
- **When** weather data is being fetched
- **Then** a visible loading state (skeleton/spinner/message) is shown
- **And** the UI does not appear blank or broken

### AC-HP-003: Location permission denied fallback
- **Given** location permission is denied or unavailable
- **When** home page data initialization completes
- **Then** the user is prompted to search by city or ZIP/postal code
- **And** search input remains enabled

### AC-HP-004: Data freshness indicator
- **Given** weather data has loaded
- **When** current weather is displayed
- **Then** a “last updated” timestamp is visible and readable

---

## 3. Feature: Weather Search by City

### AC-SC-001: City search submission via Enter
- **Given** city search input is focused
- **When** the user enters a valid city and presses Enter
- **Then** the app executes city search
- **And** weather results for the resolved city are displayed

### AC-SC-002: City search submission via button
- **Given** city search input contains a valid city
- **When** the user clicks the search button/icon
- **Then** the app executes city search
- **And** weather results update to selected city

### AC-SC-003: Ambiguous city disambiguation
- **Given** a city query has multiple valid matches
- **When** the system returns ambiguous results
- **Then** the user is shown a disambiguation list (city + state/country)
- **And** selecting an option loads weather for that exact location

### AC-SC-004: City not found behavior
- **Given** a user submits a city that cannot be resolved
- **When** search completes with no match
- **Then** the user sees a clear “location not found” message
- **And** existing displayed weather data remains unchanged until a valid search is made

---

## 4. Feature: Weather Search by ZIP/Postal Code

### AC-SZ-001: Valid ZIP/postal lookup
- **Given** search input contains a valid resolvable ZIP/postal code
- **When** the user submits the search
- **Then** weather data is displayed for the resolved location
- **And** the resolved location label is shown

### AC-SZ-002: Whitespace handling
- **Given** search input contains leading/trailing spaces around ZIP/postal code
- **When** the user submits the search
- **Then** the system trims spaces and validates the normalized value

### AC-SZ-003: Invalid ZIP/postal format
- **Given** search input contains invalid ZIP/postal format
- **When** the user submits the search
- **Then** an inline validation message is shown
- **And** the invalid value remains editable in the input for correction

### AC-SZ-004: Unresolved but valid format
- **Given** a syntactically valid ZIP/postal code that cannot be mapped to a location
- **When** lookup is completed
- **Then** a meaningful unresolved-location error message is shown
- **And** user can immediately retry with updated input

---

## 5. Feature: Current Weather View

### AC-CW-001: Required weather fields displayed
- **Given** current weather request succeeds
- **When** current weather section renders
- **Then** it displays temperature, feels-like temperature, condition text/icon, and daily high/low

### AC-CW-002: Supplemental fields displayed when available
- **Given** supplemental weather metrics are returned
- **When** current weather section renders
- **Then** humidity, wind, visibility, and precipitation chance are displayed (as available)

### AC-CW-003: Partial data handling
- **Given** one or more current weather fields are missing
- **When** section renders
- **Then** available fields are still shown
- **And** missing fields display a non-blocking placeholder

### AC-CW-004: Location context clarity
- **Given** weather is loaded for a location
- **When** user views the current weather section
- **Then** the selected/resolved location name is visible

---

## 6. Feature: Forecast Display (5-Day)

### AC-FC-001: 5-day forecast count and order
- **Given** forecast request succeeds
- **When** forecast section renders
- **Then** exactly 5 forecast days are displayed
- **And** days are shown in chronological order from current day forward

### AC-FC-002: Daily forecast field completeness
- **Given** forecast data is available
- **When** each day card/row is shown
- **Then** it includes day/date, condition icon/text, and high/low temperatures
- **And** precipitation probability is shown when provided by API

### AC-FC-003: Forecast updates after location change
- **Given** user has forecast displayed for Location A
- **When** user searches and selects Location B
- **Then** forecast section refreshes to Location B data
- **And** no stale Location A labels remain visible

### AC-FC-004: Incomplete forecast data resilience
- **Given** one forecast day has missing attributes
- **When** forecast renders
- **Then** UI shows available day data and non-blocking placeholders for missing fields

---

## 7. Feature: Error Handling

### AC-ER-001: Invalid input errors are actionable
- **Given** user submits malformed city/ZIP/postal input
- **When** validation runs
- **Then** user sees human-readable guidance on how to correct the input

### AC-ER-002: API failure error messaging
- **Given** weather API call fails (timeout/network/non-success)
- **When** failure is detected
- **Then** user sees a non-technical error message
- **And** retry action is presented

### AC-ER-003: Retry restores normal state
- **Given** app is in API failure state
- **When** user taps retry and API call succeeds
- **Then** weather data is refreshed
- **And** error state is cleared

### AC-ER-004: Last-known data fallback
- **Given** API call fails and cached weather exists
- **When** error state is shown
- **Then** app displays last-known weather with explicit stale timestamp

### AC-ER-005: Stable failure state
- **Given** repeated API failures occur
- **When** user remains on page
- **Then** app remains usable for new searches and retries
- **And** page does not crash or become blank

---

## 8. Feature: Responsive Behavior

### AC-RB-001: Mobile layout integrity
- **Given** user opens app on supported mobile viewport
- **When** page renders
- **Then** no horizontal scrolling is required for primary content
- **And** search + current weather summary are visible above fold where feasible

### AC-RB-002: Tablet/desktop layout integrity
- **Given** user opens app on tablet or desktop viewport
- **When** page renders
- **Then** sections are readable and correctly aligned
- **And** primary interactions remain discoverable and operable

### AC-RB-003: Touch interaction support
- **Given** user is on a touch-enabled device
- **When** user interacts with search, forecast items, and retry controls
- **Then** controls are tappable and respond correctly without precision issues

### AC-RB-004: Error and loading states across breakpoints
- **Given** app is in loading or error state
- **When** viewport changes (mobile/tablet/desktop)
- **Then** loading and error content remain visible, readable, and actionable

---

## 9. Exit Criteria for Feature Acceptance
A feature is accepted when:
1. All associated acceptance criteria above pass in QA execution.
2. No open Severity 1 or Severity 2 defects remain for that feature.
3. Product Owner confirms behavior aligns with intended user outcome.
4. Cross-browser validation passes for agreed supported browsers.
