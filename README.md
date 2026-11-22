# Decision Systems v0.7 — small, testable decision boundaries

[![Core, consumer and browser tests](https://github.com/dokarpov/decision-systems/actions/workflows/test.yml/badge.svg)](https://github.com/dokarpov/decision-systems/actions/workflows/test.yml)

**Who should decide a proposed workflow action: software or a person?** Decision Systems is a deterministic JavaScript contract for deciding whether software or a person owns the next workflow decision. Execution authorization is handled separately.

## Install

Node.js 20+:

```bash
mkdir decision-test && cd decision-test
npm init -y
npm install github:dokarpov/decision-systems
node -e "const d=require('decision-systems'); console.log(d.decide({clear:true,consequential:false,reversible:true}))"
```

This installs from the **public GitHub repository**. Pin to a commit SHA for repeatable builds. The consumer CI also verifies `npm pack` and install in an empty project.

### Minimal integration

```js
const { decide, record, toActionTraits } = require('decision-systems');

const result = record({
  happened: 'A customer asked an established FAQ',
  next: 'Save an internal response draft',
  clear: true,
  consequential: false,
  reversible: true
});

// Only system-owned decisions can reach the separate policy boundary.
// A route alone is not authorization.
const action = toActionTraits(result, {
  id: 'save_draft',
  allowed: true // explicit permission asserted by the integrating policy, not inferred here
});
console.log(result.decider, result.reason, action.allowed);
```

**Fail-closed defaults:** omitted reversibility means human review; omitted `allowed` means `false`; an explicit `allowed:true` cannot override a human-owned decision. Invalid or contradictory bridge results throw a TypeError rather than producing an apparently safe action.

| Decision input | Result |
| --- | --- |
| Clear, low consequence, explicitly reversible | `system` |
| Irreversible or reversibility not verified | `person` |
| Ambiguous, consequential or both | `person` |

### For non-developers

The [interactive page](https://dokarpov.github.io/decision-systems/) offers four scenarios and shows the JSON result as you change assumptions. To preview locally, clone the repository, run `python3 -m http.server 4173`, and open `http://localhost:4173`.

## Contribute

- [**External tester guide**](docs/EXTERNAL_TESTING.md) — 5–15 minute study with concrete tasks and success/failure criteria.
- [**Report a counterexample**](https://github.com/dokarpov/decision-systems/issues/new?template=validation.yml) — use anonymized workflow details, the expected decision and the observed outcome.
- [**Contribute a test or improvement**](CONTRIBUTING.md) — reproduction steps and regression checks are as valuable as new features.
- [**Example integration**](examples/consumer.js) and [**technical integration notes**](docs/INTEGRATION.md).

### What is tested

- 12 exhaustive combinations of clarity, consequence and reversible / irreversible / unknown.
- 16 evaluation cases with expected outcomes and key reasons.
- Clean temporary project can install the npm tarball and run its public API.
- The browser page passes Chromium flow tests at 320 / 390 / 768 / 1440 px.
- CommonJS import does not write to global scope; explicit permission is required for the policy bridge.

The test suite covers decision paths and integration behavior under defined fixtures.

### Integration

- The integrating system supplies `clear`, `consequential` and `reversible` from its own evidence.
- Domain-specific permissions, identity, recovery, authorization and safety checks live in the integrating system.
- [Policy Kit](https://github.com/dokarpov/policy-kit) is the separate execution policy layer; Decision Systems returns ownership of a decision.

### Changes since v0.6

v0.7 intentionally changes `toActionTraits()`: `allowed` is now **false by default** and remains false for any `person` result even if the caller passes `allowed:true`. In v0.6 it could default to true for human-owned decisions. Node imports no longer attach `DecisionSystems` to `globalThis`. See [changelog](CHANGELOG.md).

MIT · Daria Karpova.
