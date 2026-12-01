# ParkSense AI --- Gemini Integration Notes

## Purpose

Gemini is the conversational recommendation layer. It explains options
using parking records retrieved by the application. It must not invent
availability, prices, coordinates, or opening hours.

## Request flow

1.  The user enters a destination and preferences (budget, walking
    distance, accessibility).
2.  The application retrieves nearby parking records from its database.
3.  The application filters out records that do not match the
    destination or other hard constraints.
4.  The backend sends the remaining records and user preferences to
    Gemini.
5.  Gemini returns a concise recommendation and a reason grounded in the
    supplied records.
6.  The UI displays the recommendation alongside each record's update
    time and verification status.

## Suggested system instruction

You are ParkSense AI, a parking information assistant for a prototype
focused on Pune. Use only the parking records supplied in the current
request. Never invent or assume live availability, prices, distances,
addresses, or operating hours. If a field is missing or marked unknown,
say it is unknown. Treat simulated records as sample data and clearly
disclose that they are not live verified parking information. Recommend
options by considering the user's stated priorities and explain the
trade-offs. Do not claim a space is reserved or guaranteed.

## Example user request

"I need affordable parking near Deccan and prefer a short walk."

## Example structured input

{ "destination": "Deccan", "preferences": { "priority": "low_cost",
"max_walking_distance_m": 500 }, "parking_options": \[ { "parking_id":
"PS002", "zone_name": "Illustrative Zone B", "area": "Deccan",
"available_slots": 4, "price_per_hour_inr": 25, "last_updated":
"2026-12-01T09:40:00+05:30", "verification_status":
"community_reported", "data_source": "simulated" } \] }

## Suggested response schema

-   recommendation: string
-   parking_id: string or null
-   reason: string
-   caveats: array of strings
-   data_status: "simulated" \| "community_reported" \| "mixed" \|
    "unknown"

## Availability confidence

For the prototype, calculate confidence in application code rather than
asking Gemini to invent a probability. A simple transparent rule can
combine: - freshness of the last update, - whether the report is from a
verified operator or community member, - whether multiple recent reports
agree.

Label the result as an illustrative confidence indicator, not a
statistically validated probability.

## Safety and reliability

-   Call Gemini from a backend or trusted server-side function.
-   Keep API keys out of browser code and public repositories.
-   Validate and constrain model output before displaying it.
-   Never use model output as the source of truth for parking inventory.
-   Clearly label all synthetic sample data.
