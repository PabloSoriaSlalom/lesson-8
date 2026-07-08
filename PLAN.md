# My Dashboard - Project Brief

## What is it?
This is a single-page operations dashboard for FastForward Logistics, a mid-size freight and supply chain company. The dashboard should give leadership a clear view of how the business is performing across shipping volume, delivery reliability, regional execution, and operational exceptions.

It should feel like a modern logistics control center, showing whether the business is scaling efficiently and where issues need attention.

## Data
Generate a fake dataset as a JSON file (src/data/metrics.json).
12 months of data (Jan-Dec 2025), each month containing:
- shipments (number of freight shipments, trending upward with seasonal variation)
- on-time delivery rate (percentage, fluctuates around a healthy target)
- regional volume (split across regions such as North America, Europe, and Asia)
- open exceptions (number of unresolved shipment issues or delays)
- average transit time (days, should vary slightly by season and demand)
- capacity utilization (percentage, showing how busy the network is)

The data should feel realistic for a logistics business, with strong months during peak periods and occasional operational pressure in slower or disrupted periods.

## Layout (Vuetify)
- v-app-bar at the top with the dashboard title and a month picker
- the month picker should default to showing ALL months
- When a specific month is selected, all cards and charts filter to that month. When "All" is selected, show the full year.
- Below the app bar: a row of 4 summary cards (v-card) showing the key metrics - revenue, visitors, conversions, and orders
- Below the cards: a row of 2 charts
  - Left: Bar chart showing monthly revenue
  - Right: Line chart showing visitors over time
- Below that: one full-width area chart showing the conversions trend
- use v-container, v-row, and v-col for a responsive grid layout

## Interactions
 - Month picker in the app bar filters EVERYTHING - summary cards
 show that month's numbers, charts highlight ir filter to that month
 - When "All" is selected, summary cards show yearly totals/averages
 and charts show all 12 months
 - Cards shold show a small up/down arrow or color indicating 
 change from previous month

## Style
- Dark theme by default (Vuetify dark theme)
- clean, minimal, lots of whitespace
- charts should use a cohesive color palette - not rainbow
- mobile responsive - cards stack on small screens

# Tech
- Vue 3 + Typescript + Vuetify 3
- Chart.js via vue-charts for all charts
- fake data from a local JSON file (no API calls)
- Single page - no routing needed for this app
 