# Studio palette — 12 December 2026

Ethan requested consistent colours between Shadepeak and ReplicaLab, then explicitly authorised publishing the verified update. The playground now uses charcoal, paper and lilac for its shell, surfaces and controls, with a direct link back to the studio. Named replica identities and error/warning states remain distinguishable. The engine, simulator, persistence format and runtime dependencies are unchanged.

`pnpm check` passed: formatting, lint, types, 122 unit/property/UI tests, one tooling test, production build and static-demo verification. The four browser journeys passed. Additional Chromium checks at 390, 768 and 1440px found no overflow, page errors or axe WCAG A/AA violations; a delete-action contrast issue found during review was corrected. The documentation captures show the actual default playground in isolated browser profiles.

These are Windows/Chromium results, not a claim of real-device or manual assistive-technology coverage.

The first publication attempt passed hosted release checks but stopped at the existing dependency audit. The correction pins the lint toolchain's transitive `cross-spawn` to 7.1.1 and `minimatch` to 11.0.10. These resolve the [Windows command advisory](https://github.com/advisories/GHSA-w3gc-668g-rf8f), [pattern escaping advisory](https://github.com/advisories/GHSA-c859-jr93-m5j4) and [matcher-cache advisory](https://github.com/advisories/GHSA-3924-r96c-gp9w), including the earlier vulnerabilities in those packages. Installation used `--ignore-scripts`; the audit gate is unchanged.

## Publication

Revision `e50a6f9209c0752f7cbbda795ee0522347a6fddf` was published by the successful [Pages run](https://github.com/ShadePeak/ReplicaLab/actions/runs/49036841605) on 12 December 2026. The complete local checks passed after the dependency correction and the audit reported no known vulnerabilities. All four existing browser journeys then passed against the live playground, covering offline edits, restoration, reconnection and conflict inspection. Live 390/768/1440px checks confirmed the new palette and studio return link, with no axe violations, page errors or overflow. Source and generated browser asset hashes are recorded in the ignored release diagnostics.
