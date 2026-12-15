# Context for resuming the project
Last updated: 2026-12-14

## Instructions for Claude
Read this before answering. Do not ask for the project to be explained again. Resume from "Status and next step". Work in English and correct the author's sentences, suggesting better phrasing.

## Project
Open-source web app (name pending). The user picks a point in Mexico City, a radius and filters, and gets a map, charts and a short AI report about the area. For moving or curiosity, with no fixed user profile. Test case: someone who is going to rent and wants to know what is within 800 m.

## Workflow
- The author writes all the code. Claude is the mentor: explains, advises (including real industry practice), reviews and documents.
- Short explanations: why, what for, what it connects to, what comes next. No skipped steps. Go deeper when asked.
- Short code examples on a different case, and pseudocode.

## Scope
- **A (now):** evaluate one point. Filters: safety, public facilities (schools, health, transit, parks) and shops. Straight-line distance in meters.
- **Later:** free text, transit travel time, area recommendations (B).

## Stages (each publishable on GitHub)
0. Definition · 1. Point + radius core with tests · 2. Web with map and filters · 3. Database and more sources · 4. Charts and thematic maps · 5. AI report

## Current decisions
- Python. Framework, database, maps, AI, hosting and license: open.
- User interface in Spanish; code, commits and documentation in English.
- AI interprets and writes; code queries and calculates.
- Checkboxes before free text.
- The report states which criteria are met, without giving a verdict.
- Official sources first; free options preferred.
- Independent from the travel map app.

Details: DECISIONS.md and DATA_SOURCES.md.

## Status and next step
- Stage 0. No code yet.
- **Next (author):** download the DENUE data for Mexico City and use Python to find which columns give location and business type, and how daycare centers, supermarkets and schools appear.
- **After that:** check the National Housing Inventory and the FGJ files; choose a framework.

## Maintenance
On every change of direction, decision or end of session, Claude updates this file, DECISIONS.md and DEVLOG.md and delivers the new versions. If this document and the conversation disagree, ask.
