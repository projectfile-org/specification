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
| `org.projectfile.artifacts.yaml`           | `../../schema/org.projectfile.artifacts.v1.json` | MUST pass |
| `negative/bad-scheduled-without-every.yaml` | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-every-without-schedule.yaml` | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-public-name-for-units.yaml`  | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-public-port-for-units.yaml`  | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-public-port-with-name.yaml`  | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-worth-and-backup.yaml`       | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-platform-word.yaml`          | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-dedicated-not-boolean.yaml`  | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-need-at-relative.yaml`       | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-coordinates-without-namespace.yaml` | `../../schema/org.projectfile.deploy.v1.json` | MUST fail |
| `negative/bad-speaks-empty-list.yaml`      | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |
| `negative/bad-protocol-fill-without-setting.yaml` | `../../schema/org.projectfile.deploy.v1.json` | MUST fail |
| `negative/bad-env-not-string.yaml`        | `../../schema/org.projectfile.deploy.v1.json` | MUST fail   |

`org.projectfile.artifacts.yaml` declares every artifact the deploy fixture runs, so the pair also resolves every
cross-reference a schema cannot see: each `runs`, each `offers.<o>.port`, each `needs.<n>.fills` setting and each
`unit:<name>`. A `runs` that names another project’s coordinates resolves in that project’s projectfile, never here.
