# Weather Application Detailed Use Cases (Business Analyst Specification)

## UC-001: Search Weather by City

### Actors
- Primary: End User
- Supporting: Weather Application, Geocoding/Location Service, Weather API

### Preconditions
1. User has opened the weather application in a supported browser.
2. Search input is visible and enabled.
3. Application has network connectivity.

### Trigger
- User enters a city name and submits search.

### Main Flow
1. User places cursor in search field.
2. User enters city name (e.g., “Seattle”).
3. User submits search (Enter key or search button).
4. System validates non-empty input.
5. System requests city resolution from geocoding/location service.
6. System receives one matching location.
7. System requests current weather + forecast for resolved location from weather API.
8. System updates UI with selected city, current weather, and forecast.
9. System stores city in recent searches (if enabled).

### Alternate Flows
- **A1: Multiple city matches found**
  1. At Step 6, system receives multiple matches.
  2. System displays disambiguation list (city + state/country).
  3. User selects intended location.
  4. Flow continues at Step 7.

- **A2: No city match found**
  1. At Step 6, no valid match returned.
  2. System displays “Location not found” with correction guidance.
  3. User edits input and resubmits.

### Postconditions
- Success: Weather data displayed for selected city; city may be saved in recent searches.
- Failure: No weather update; meaningful error guidance displayed; prior valid weather state retained.

---

## UC-002: Search Weather by ZIP/Postal Code

### Actors
- Primary: End User
- Supporting: Weather Application, Geocoding/Location Service, Weather API

### Preconditions
1. User is on home/search screen.
2. ZIP/postal input is accepted by search control.
3. Connectivity to location and weather services is available.

### Trigger
- User enters ZIP/postal code and submits search.

### Main Flow
1. User enters ZIP/postal code in search input.
2. User submits search.
3. System trims leading/trailing spaces.
4. System validates input format according to supported rules.
5. System resolves ZIP/postal to location.
6. System requests current weather + forecast for resolved location.
7. System displays resolved location label and weather data.
8. System stores ZIP/postal result in recent searches (if enabled).

### Alternate Flows
- **A1: Invalid format**
  1. At Step 4, format validation fails.
  2. System displays inline validation message.
  3. System keeps user-entered value for correction.

- **A2: Valid format but unresolved code**
  1. At Step 5, no location mapping found.
  2. System displays actionable message (e.g., “Code not recognized”).
  3. User may retry with corrected input.

### Postconditions
- Success: Weather shown for resolved location; location context updated.
- Failure: No weather update; validation/error guidance shown; current screen remains usable.

---

## UC-003: View Current Weather

### Actors
- Primary: End User
- Supporting: Weather Application, Weather API

### Preconditions
1. A location context exists (detected, city-searched, or ZIP/postal-searched).
2. Application can request weather data (live or cached/stale fallback).

### Trigger
- User opens app home page or switches to a location.

### Main Flow
1. System identifies active location.
2. System requests current weather data.
3. System displays:
   - Current temperature
   - Feels-like temperature
   - Condition text/icon
   - Daily high/low
   - Last updated timestamp
4. User reviews weather for immediate decision-making.

### Alternate Flows
- **A1: Partial data returned**
  1. At Step 3, one or more fields are missing.
  2. System displays available fields and placeholder for missing values.

- **A2: Slow API response**
  1. At Step 2, response is delayed.
  2. System displays loading state until timeout/success.

### Postconditions
- Success: User sees current weather snapshot.
- Partial success: User sees available weather data with transparent gaps.

---

## UC-004: View Forecast

### Actors
- Primary: End User
- Supporting: Weather Application, Weather API

### Preconditions
1. Active location context exists.
2. Forecast endpoint is reachable or cached forecast exists.

### Trigger
- User lands on forecast section after location load.

### Main Flow
1. System requests forecast for active location.
2. System displays 5 forecast days in chronological order.
3. For each day, system shows day/date, condition, high/low, and precipitation chance (if available).
4. User scans forecast to plan upcoming activities.

### Alternate Flows
- **A1: Forecast detail unavailable for one day**
  1. At Step 3, one day contains incomplete data.
  2. System displays available fields and “data unavailable” where needed.

- **A2: User changes location mid-view**
  1. User initiates new search during Step 4.
  2. System cancels/overrides prior forecast context and loads new location forecast.

### Postconditions
- Success: User sees a complete or partially complete 5-day forecast for selected location.
- Failure path: Forecast area remains stable with meaningful fallback messaging.

---

## UC-005: Handle Invalid User Input

### Actors
- Primary: End User
- Supporting: Weather Application

### Preconditions
1. User is interacting with search field.
2. Input validation rules are available client-side and/or server-side.

### Trigger
- User submits malformed or unsupported city/ZIP/postal input.

### Main Flow
1. User submits invalid input.
2. System validates input and detects issue.
3. System displays inline, human-readable error message.
4. System preserves user-entered value for quick correction.
5. User edits input and resubmits.
6. System validates corrected input and proceeds with normal search flow.

### Alternate Flows
- **A1: Repeated invalid attempts**
  1. User submits invalid input multiple times.
  2. System continues showing concise guidance and example valid formats.

- **A2: Empty input submitted**
  1. User submits blank value.
  2. System prompts user to enter city or ZIP/postal code.

### Postconditions
- Success: Corrected input accepted and weather results displayed.
- Failure: Validation message persists; prior valid weather content remains intact.

---

## UC-006: Handle Third-Party Weather API Failure

### Actors
- Primary: End User
- Supporting: Weather Application, Weather API, Monitoring/Logging Services

### Preconditions
1. User has selected or attempted to search a location.
2. System initiates call to third-party weather API.

### Trigger
- Weather API request fails (timeout, connectivity issue, or non-success response).

### Main Flow
1. System sends weather request to API.
2. API call fails.
3. System logs failure details for observability.
4. System displays non-technical error message to user.
5. System presents retry action.
6. If cached/last-known weather exists, system displays it with explicit stale timestamp.
7. User retries request.
8. If retry succeeds, system refreshes weather content and clears error state.

### Alternate Flows
- **A1: Retry fails repeatedly**
  1. At Step 7, retry attempt fails again.
  2. System maintains error state and allows additional retries.
  3. System continues showing last-known data when available.

- **A2: No cached data exists**
  1. At Step 6, no prior data is available.
  2. System shows actionable empty/error state with retry and search controls.

### Postconditions
- Success: Fresh weather data restored and displayed.
- Failure: User remains in a stable, recoverable error state with clear next actions.
