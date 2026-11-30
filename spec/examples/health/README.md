<!--
SPDX-FileCopyrightText: 2026 Damián Búho <damian.buho@proton.me>

SPDX-License-Identifier: CC-BY-4.0
SPDX-License-Identifier: MIT
-->

# Health extension subtree fixtures

Each file is the bare *value* of the `org.projectfile.health` extension subtree, validated against its standalone
schema, never against `spec/schema/v1.json`, which treats extension subtrees as opaque (§3.7).

| Fixture                                | Schema                                        | Expectation |
| -------------------------------------- | --------------------------------------------- | ----------- |
| `org.projectfile.health.yaml`          | `../../schema/org.projectfile.health.v1.json` | MUST pass   |
| `negative/bad-shell-string.yaml`       | `../../schema/org.projectfile.health.v1.json` | MUST fail   |
| `negative/bad-empty-override.yaml`     | `../../schema/org.projectfile.health.v1.json` | MUST fail   |
| `negative/bad-answers-shell-string.yaml` | `../../schema/org.projectfile.health.v1.json` | MUST fail   |
| `negative/bad-stop-timeout-days.yaml`    | `../../schema/org.projectfile.health.v1.json` | MUST fail   |
