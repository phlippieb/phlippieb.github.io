---
title: 'New app: Today I Had'
date: 2026-12-18
tags: [today-i-had]
excerpt: 'a simple calorie-and-macro tracker app with frictionless meal entry'
---
I am creating a new iOS app called *Today, I had*. It is a simple calorie-and-macro tracker app. The main principle is to enable frictionless meal entry and present clear status indicators, so that users always know where they stand with their daily intake.

The app is a fairly straightforward CRUD app, but has a few interesting implementation details:

1. **Apple HealthKit as primary data store.** The app reads and manages several kinds of health data, primarily nutrition entries, but also biological data such as age, height, and body mass. Rather than owning new copies of this data, I decided to connect the app directly to Apple HealthKit as its backing data store.

2. **AI data entry via Apple Shortcuts.** AI-assisted meal entry has been on the roadmap since this project's inception; my primary use case has been my own nutrition tracking, and I always wanted a frictionless process where I just describe my meal, and it gets analysed and entered automatically. I still think that a fully in-app flow would be ideal, but in the interim, I have stumbled on a quick-and-dirty solution. Some AI apps (Claude, ChatGPT, etc) expose "Ask..." actions in the Shortcuts platform. I could thus create shortcuts that ask for a meal description, convert it into a prompt, and feed an AI app's response back into my own app via an App Intent. This shortcut can live outside my app, in the iOS ecosystem, but I also found that I can invoke it from inside the app.

