# My Dashboard - Project Brief

## What is it?
A single-page analytics dashboard showing monthly business metrics.
Think Shopify admin or a simple Google Analytics view.

## Data
Generate a fake dataset as a JSON file (src/data/metrics.json).
12 motnhs of data (jan-Dec 2025), each month containing:
- revenue (dollar amount, trending upward with some variation)
- visitors (number, seasonal pattern - higher in summer)
- conversations (percentage, fluctuates between 2-5%)
- orders (number, correaltes looselt with visitors)

## Layout (Vuetify)
- v-app-bar at the top with the dashboard title and a month picker
- the month picker should default to showing ALL months
- When a specific month is selected, all cards and charts 
filter to that month. When "ALL" is slected, show the full year. 
- Below the app bar: a row of 4 summary cards (v-card) showing 
the key metrics - revenue, visitors, conversions, orders
- Below the cards:  a row of 2 charts
  - Left: Bar chart showing monthly revenue 
  - Right: Line chart showing visitors over time
- Below that: one full-width area chart showing conversions trend
- use v-container, v-row, v-col, for responsive grid layout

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
 