<!--
SPDX-FileCopyrightText: 2026 Damián Búho <damian.buho@proton.me>

SPDX-License-Identifier: CC-BY-4.0
SPDX-License-Identifier: MIT
-->

# Deploy extension subtree fixtures

Each file is the bare *value* of the `org.projectfile.deploy` extension subtree, validated against its standalone
schema, never against `spec/schema/v1.json`, which treats extension subtrees as opaque (§3.7).

| Fixture                                    | Schema                                        | Expectation |
| ------------------------------------------ | --------------------------------------------- | ----------- |
| `org.projectfile.deploy.yaml`              | `../../schema/org.projectfile.deploy.v1.json` | MUST pass   |
| `negative/bad-scheduled-without-every.yaml` | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-every-without-schedule.yaml` | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-public-name-for-units.yaml`  | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-worth-and-backup.yaml`       | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-platform-word.yaml`          | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
