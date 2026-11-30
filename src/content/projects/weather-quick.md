---
# written from the app's own docs (docs/PRODUCT.md, NOTES.md, the ADRs in pikionis/Weather-Quick): rewrite freely
title: "Weather Quick"
summary: "A live weather dashboard for Kos with a second opinion: our corrected forecast beside the source, checked by a backtest, and the best days to run."
# no services: it shows on /projects, under More work. Add apps to show it on the AI SaaS & apps sheet too
services: []
tags: ["Web app", "Weather data", "Forecasting"]
stack: ["React", "TypeScript", "Vite", "WebGL", "Open-Meteo"]
url: "https://weather-quick-rho.vercel.app"
# no live_url: the app refuses frames (X-Frame-Options: DENY), so its picture stands for it
cover: "/projects/weather-quick.webp"
order: 3
---

## One page, four answers

Weather Quick shows Kos now, the past 28 days and the next 7, from Open-Meteo. It answers four questions on one page: what the weather is now, how the last weeks went, what is coming, and how far to trust it.

## A second opinion

Next to the source's forecast stands our own: the same forecast with its recent error taken out. A backtest replays the last 90 days as if they were live and scores both against what actually happened. Ours is shown only where it beat the source by at least 0.1 °C over at least 10 days; everywhere else the page shows the source and says so. Each value comes with the gap between the two and an 80% range.

## The best days to run

Each of the coming days gets a score from 0 to 100 for a run, from the rain, wind, heat and humidity of its best two hours, in the morning, at midday, in the evening or at any time. The page names the best days and says why.

## Live over Kos

The main box is the island itself: wind particles move where and as fast as the wind of that hour, rain falls as hard as its millimetres, and the land takes the colour of the temperature. A timeline runs from four weeks back to seven days ahead. The whole page sits on water drawn in WebGL, without a library, that follows the rain and wind of the moment.

## Small on purpose

It is a static site with no backend and no API key: the browser asks Open-Meteo directly. The logic is plain, tested code, the decisions are written down in the repository, and it works from a phone to a laptop, with reduced motion respected.
