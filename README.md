# CDMX Area Analyzer (working title)

An open-source web app that shows what is around any point in Mexico City, for people who are moving or simply curious.

**Status:** Stage 0, definition. No code yet.

## What it will do (version A)
1. Pick a point on the map.
2. Set a radius in meters (straight line).
3. Choose filters: safety, public facilities and shops.
4. See a map, charts and a short AI-written report based on the retrieved data.

## Later
- Free-text requests.
- Reach by transit travel time.
- Area recommendations based on criteria (version B).

## Stages
- [ ] 0. Definition: data sources and decisions
- [ ] 1. Core: point + radius, with tests
- [ ] 2. Web: map and filters
- [ ] 3. Data: database and more sources
- [ ] 4. Visualization: charts and thematic maps
- [ ] 5. AI: short report

## AI-assisted development
The author writes the code. Claude (Anthropic) acts as a mentor: it explains, proposes alternatives, reviews and helps with documentation.

## Documentation
- [Decisions](docs/DECISIONS.md)
- [Data sources](docs/DATA_SOURCES.md)
- [Workflow](docs/WORKFLOW.md)
- [Development log](docs/DEVLOG.md)
- [Context for new sessions](docs/CONTEXT.md)
