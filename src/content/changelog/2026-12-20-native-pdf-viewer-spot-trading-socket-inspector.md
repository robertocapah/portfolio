---
date: 2026-12-20
title: "A native PDF viewer, Spot trading at iOS parity, and a live WebSocket inspector"
summary: "Replaced the web-based PDF viewer with a native one behind a redesigned statements flow, brought crypto Spot trading to parity with iOS with stricter number handling, and added a devtool that shows the live price socket screen by screen — across the 6.1 internal builds."
tags: ["Android", "Reliability", "Tooling", "Security"]
---

- Built a **native in-app PDF viewer** on Android's own PDF renderer: pinch-zoom with a stable anchor, downloads that survive a screen rotation, files saved where older Android versions' file managers can find them, a refusal to follow links that leave HTTPS, and the old viewer kept as a fallback. A spike extends it to **password-protected PDFs**. It now backs a redesigned statements flow where tax reports and transaction history go from request → progress → downloadable PDF list.
- Brought **crypto Spot trading to parity with iOS**: an order book that draws depth cumulatively and keeps its rows steady, an interval chart matched to the shared spec, and stricter number rules — show every digit the backend sends, and round figures *down*, never up. The deposit countdown now runs on the device's elapsed time, so a phone with a fast clock can't expire a deposit early.
- Added a **Socket Inspector** to the in-app devtools: watch the live price WebSocket as it streams, with an on-screen chip and a per-screen view of what each screen did with every tick. The network mock now always starts from the app's real responses.
- Reliability and platform work: the launcher icon can be **switched remotely through the remote-config system** (with a new default icon), the government-bonds screens moved to newer APIs and no longer crash when those APIs fail, startup data retries are capped with backoff, and statement features now ship with the install instead of downloading on demand.
- A **security follow-up** on the Android app and the attribution platform, with container image scans kept green.
