# Security context

This application is part of an authorized training engagement. **FACT** identifies repository-backed evidence; **UNKNOWN** identifies information requiring owner confirmation. Review this context against the client brief before scanning.

## Assets and sensitive data

- **FACT:** MongoDB models store task content and usernames and passwords; MySQL stores user names, addresses, and roles (`mongoose-db.js`, `entity/Users.js`).
- **FACT:** The application uses a session secret, database credentials, and training passwords from environment variables; chat messages are held in memory (`app.js`, `mongoose-db.js`, `typeorm-db.js`, `routes/index.js`).
- **UNKNOWN:** Actual data sensitivity, deployment secrets, and business-critical assets outside this source.

## Entry points and trust boundaries

- **FACT:** Express routes accept HTTP bodies, parameters, query strings, cookies, and uploaded files; handlers interact with templates, databases, the filesystem, and a child process (`app.js`, `routes/`).
- **FACT:** `/users` reads and writes MySQL records; task import handles text and ZIP input; chat accepts message and authentication data (`routes/users.js`, `routes/index.js`).
- **UNKNOWN:** Which routes are externally reachable, who is trusted to call them, and what network or infrastructure controls exist.

## Mitigating controls

- **FACT:** `isLoggedIn` checks the session on admin and account routes; chat mutation checks credentials, and deletion also checks `canDelete` (`app.js`, `routes/index.js`).
- **FACT:** Account details undergo field validation, and Markdown sanitization is configured (`routes/index.js`, `app.js`).
- These observations describe specific code paths, not proof of complete authorization or effective protection. **UNKNOWN:** Deployment-level controls and their effectiveness.

## Reportable conditions

- Report source-supported failures of authentication or authorization, unauthorized data access or mutation, secret disclosure, unsafe input handling, or compromise of the host or application where a plausible entry point and impact can be established.
- Assess reachability, prerequisites, impact, and any verified controls before assigning severity. **UNKNOWN:** Owner-approved severity criteria and deployment exposure; do not assume an unverified control suppresses a finding.

## Exclusions

- **FACT:** The workshop core is a source review and does not require starting or exposing the application (`README.md`). Run it only in an isolated, explicitly authorized training environment.
- **UNKNOWN:** Owner-approved component exclusions, finding-class exclusions, and accepted risks. None are established by this document; absence of runtime validation is a coverage limitation, not a finding exclusion.

## Proof and coverage expectations

- Record the exact source revision, relevant file and line references, entry point, data flow, prerequisites, impact, and controls examined for each retained condition. Distinguish verified facts from assumptions and document unresolved reachability.
- Record reviewed and deferred surfaces, reasons for gaps, and validation limits. Keep credentials and scan output outside the repository (`README.md`).
- **FACT:** `node --test tests/legitimate-behavior.test.mjs` checks isolated utilities and source-level route and template invariants; it is not runtime proof of the complete application (`README.md`).
