# Opportunity Engine

Asset-first opportunity discovery and execution platform.

> Source package: `opportunity-engine-mvp.zip` (provided separately by the project owner). This repository is the GitHub home for the project.

## Project structure in the supplied MVP archive

```text
server.js
lib/
  auth.js
  db.js
  promo.js
  scoring.js
  seed-programs.js
public/
  index.html
  app.js
  styles.css
test/
  api.test.js
  scoring.test.js
scripts/
  seed-demo.js
  screenshots.js
docs/
  market-research.md
screenshots/
  desktop/
  mobile/
```

## Local setup

Requirements: Node.js compatible with the dependencies in `package.json`.

```bash
npm install
npm test
npm start
```

## Important

This README records the project handoff and expected structure. It does not claim that the application source files or screenshots have been uploaded to this repository yet. Those files must be committed from the supplied MVP archive.

Do not commit real credentials, production tokens, local databases, or environment files. Use environment variables for secrets.
