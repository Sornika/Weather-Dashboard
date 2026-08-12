# 🌦️ Weather Dashboard

## Overview
An interactive Power BI dashboard that delivers real-time and forecasted weather insights for multiple locations (Pokhara, Lalitpur, Kathmandu). It brings current conditions, a 7-day forecast, air quality index, sunrise/sunset times, and rain probability together in a single dark-themed view, letting users switch between locations to compare weather patterns at a glance.

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Power BI** | Dashboard development and visualization |
| **Power Query (M)** | Called the weather API for each location, merged the multi-location data into a single table, and cleaned/transformed it (removing duplicates, renaming columns, fixing data types[sunset and sunrise time]) |
| **DAX** | Built calculated measures (e.g. wind_speed, visibility), powered dynamic visuals (location-based filtering), and applied conditional logic (e.g. threshold-based coloring for AQI/rain) |
| **Data Modeling** | Structured relationships between location, date, and weather-metric tables for consistent cross-visual filtering |

## 📂 File Formats
- `.pbix` — Power BI development file (data model, Power Query, DAX, report)
- `.png` — Static dashboard preview images

## ✨ Features & Highlights
- **Location switcher** — Toggle between Pokhara, Lalitpur, and Kathmandu; all visuals update dynamically
- **Current conditions card** — Live temperature, weather description, and last-updated timestamp
- **7-day forecast strip** — Icons and temperatures for the week at a glance
- **Forecast trend line chart** — Temperature trend across the week
- **Air Quality Index panel** — Donut chart for PM10 plus a breakdown of NO2, PM2.5, O3, SO2, and CO
- **Environmental metrics** — Humidity, wind speed, visibility, pressure, UV index, and precipitation cards
- **Sunrise & sunset times**
- **Chance of rain** — Day-by-day probability bar chart
- Clean, single-page dark theme designed for quick scanning

## 📊 Data Source
Weather data was pulled via API calls from a weather data provider, with Power Query used to merge and clean the data across all tracked locations before modeling.

## 🖼️ Preview
![Weather Dashboard Preview](https://github.com/Sornika/Weather-Dashboard/blob/main/Dashboard%20screenshot.png)
