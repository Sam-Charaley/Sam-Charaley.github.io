---
title: ScoreForge
category: software
date: 2026-08-01   # TODO: real start date
status: Live
featured: true
role: sole developer
summary: AP exam study planner. Pick your exams, get a daily plan, flashcards, and FRQ prompts.
result: 30 AP subjects, 10 weeks of daily tasks each
tags: [React, Vite, Supabase, Vercel]
links:
  - label: app
    url: https://scoreforgeapp.vercel.app
  - label: code
    url: https://github.com/Sam-Charaley/score-forge
---

## Stack

- React + Vite frontend, deployed on Vercel from `main`
- Supabase for auth and Postgres, with row-level security on user tables
- Custom service worker for install/offline that skips Supabase and localhost requests
- Subject content lives in `data/subjects.js`, plan generation in `utils/planEngine.js`

## History

Started as a single HTML file, then ported to React/Vite. Progress storage is moving from `localStorage` to Supabase so it syncs across devices.

## Known issues

- `App.jsx` is about 1,200 lines. An earlier component split was abandoned and left unused files in `src/components/`. Splitting it into modules is the next milestone.
- A stale service worker cache caused a blank screen on some phones. <span class="todo">TODO: fixed how, or still open?</span>

## Next

Per-subject question banks with attempt logging (CS A, Psychology, Physics 1), then an Elo-style mastery score that runs client-side and feeds back into the daily plan.

<span class="todo">TODO: a screenshot (set `image:` in the front matter) and one real usage number if you have it.</span>
