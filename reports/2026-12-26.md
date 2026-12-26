# Microsoft Ecosystem Daily Brief - 2026-12-26

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-26 18:13 UTC - Window: 24.8h from 2026-12-25 17:22 UTC to 2026-12-26 18:13 UTC.
> 27 repo(s) moved - 126 commit(s) - 0 release item(s) - 14 high-signal repo(s).

## Plain-English Summary

- Developer Tools, Azure, .NET led the visible product-area activity in this window.
- Security-related changes appeared in microsoft/vscode-remote-try-python, microsoft/vscode-remote-try-go, microsoft/vscode-remote-try-php.
- Start with human-authored changes in microsoft/vscode-remote-try-python, microsoft/vscode-remote-try-go, microsoft/vscode-remote-try-php, microsoft/vscode-remote-try-rust.
- 27 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16791 |
| Repositories after filters | 2442 |
| `pushed_at` candidates | 64 |
| Enrichment candidates | 64 |
| Repositories with movement | 27 |
| Default-branch commits | 126 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [microsoft/vscode-remote-try-python](https://github.com/microsoft/vscode-remote-try-python) | 100 | security_fix | human | low | [devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191) | `2026-12-26T10:05:48Z` |
| [microsoft/vscode-remote-try-go](https://github.com/microsoft/vscode-remote-try-go) | 100 | security_fix | human | low | [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66) | `2026-12-26T10:05:33Z` |
| [microsoft/vscode-remote-try-php](https://github.com/microsoft/vscode-remote-try-php) | 100 | security_fix | human | low | [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55) | `2026-12-26T10:05:20Z` |
| [microsoft/vscode-remote-try-rust](https://github.com/microsoft/vscode-remote-try-rust) | 100 | security_fix | human | low | [build: validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-rust/pull/41) | `2026-12-26T10:05:07Z` |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 100 | release | human | low | [Stop the release gate from failing at random](https://github.com/Azure-Samples/azure-finops-agent/pull/209) | `2026-12-26T13:07:20Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 90 | bug_fix | human | low | [Fix a duplicated word and a misspelling in SQL Server docs](https://github.com/MicrosoftDocs/sql-docs/pull/10546) | `2026-12-26T07:25:20Z` |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 90 | bug_fix | human | low | [Fix the defects the review of #207 found](https://github.com/Azure-Samples/azure-finops-agent/pull/208) | `2026-12-26T02:11:57Z` |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 90 | bug_fix | human | low | [Fix the issues the December session evaluation found](https://github.com/Azure-Samples/azure-finops-agent/pull/207) | `2026-12-25T20:21:47Z` |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 90 | sample_update | human | low | [Stop the AI quality report from failing at random; keep every current model line in best-value answers](https://github.com/Azure-Samples/azure-finops-agent/pull/210) | `2026-12-26T17:03:31Z` |
| [microsoft/vscode-remote-try-dotnet](https://github.com/microsoft/vscode-remote-try-dotnet) | 90 | sample_update | human | low | [devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64) | `2026-12-26T04:21:34Z` |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 90 | docs_update | human | low | [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/3b6a9c86b1ca86f8bbd2c6d465bc84840d14afc9) | `2026-12-26T03:39:05Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 90 | docs_update | human | low | [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/aa2d3cceb3b7a027ae2218537479d839c89da4bf) | `2026-12-26T02:17:13Z` |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 90 | docs_update | human | low | [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/3538b82722aad3ff13959fcd2cc7963399575038) | `2026-12-26T01:35:11Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 90 | docs_update | human | low | [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/d4e45696192ff2b6d95a0ba1198eaa3b1927b2dc) | `2026-12-25T23:47:29Z` |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 90 | docs_update | human | low | [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/a4b29bff0cd9b486cf6a253d231373dc439e1086) | `2026-12-25T23:35:30Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Developer Tools | 18 | 7 | 35 | 0 | 4 | [devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191); [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66); [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55) |
| Azure | 13 | 13 | 20 | 0 | 0 | [Stop the release gate from failing at random](https://github.com/Azure-Samples/azure-finops-agent/pull/209); [Fix a duplicated word and a misspelling in SQL Server docs](https://github.com/MicrosoftDocs/sql-docs/pull/10546); [Fix the defects the review of #207 found](https://github.com/Azure-Samples/azure-finops-agent/pull/208) |
| .NET | 4 | 3 | 12 | 0 | 0 | [devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64) |
| Unmapped Activity | 3 | 2 | 8 | 0 | 0 | [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641) |
| Microsoft Graph | 0 | 2 | 9 | 0 | 0 |  |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [microsoft/vscode-remote-try-python](https://github.com/microsoft/vscode-remote-try-python) | [Security-related change: devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191) |
| 2 | [microsoft/vscode-remote-try-go](https://github.com/microsoft/vscode-remote-try-go) | [Security-related change: build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66) |
| 3 | [microsoft/vscode-remote-try-php](https://github.com/microsoft/vscode-remote-try-php) | [Security-related change: build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55) |
| 4 | [microsoft/vscode-remote-try-rust](https://github.com/microsoft/vscode-remote-try-rust) | [Security-related change: build: validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-rust/pull/41) |
| 5 | [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | [Release activity: Stop the release gate from failing at random](https://github.com/Azure-Samples/azure-finops-agent/pull/209) |
| 6 | [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | [Fix signal: Fix a duplicated word and a misspelling in SQL Server docs](https://github.com/MicrosoftDocs/sql-docs/pull/10546) |
| 7 | [microsoft/vscode-remote-try-dotnet](https://github.com/microsoft/vscode-remote-try-dotnet) | [Sample update: devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64) |
| 8 | [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | [Docs update: CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/3b6a9c86b1ca86f8bbd2c6d465bc84840d14afc9) |

## Noise and Automation

- 27 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: microsoft/kiota-java, microsoft/vscode-remote-try-node, microsoft/kiota-serialization-form-go, Azure-Samples/Spec2Cloud, MicrosoftDocs/fabric-docs.
- Noise mix: Dependency: 22, Docs: 3, Sample: 2.

<details>
<summary>Show collection settings and diagnostics</summary>

## Collection Settings

- Categories: `docs, reference, samples, training`
- Include archived: `False`
- Include forks: `False`
- State window: `True`
- Events prefilter: `off`

## Collection Efficiency

| Metric | Value |
| --- | ---: |
| GraphQL mode | two-stage |
| Batch size | 35 |
| Count batches | 2 |
| Detail batches | 1 |
| Repos counted | 64 |
| Repos enriched | 27 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [microsoft/vscode-remote-try-go](https://github.com/microsoft/vscode-remote-try-go) | 121 | human-authored, release-language, samples, security, watchlist |
| [microsoft/vscode-remote-try-php](https://github.com/microsoft/vscode-remote-try-php) | 120 | human-authored, release-language, samples, security, watchlist |
| [microsoft/vscode-remote-try-python](https://github.com/microsoft/vscode-remote-try-python) | 113 | human-authored, samples, security, watchlist |
| [microsoft/vscode-remote-try-rust](https://github.com/microsoft/vscode-remote-try-rust) | 112 | human-authored, samples, security, watchlist |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 89 | human-authored, product:Azure AI, release-language, samples, watchlist |
| [microsoft/vscode-remote-try-dotnet](https://github.com/microsoft/vscode-remote-try-dotnet) | 82 | human-authored, product:Azure SDK, samples, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 78 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 76 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 76 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-sdk-cpp](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp) | 76 | docs, human-authored, product:Azure SDK, watchlist |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 54 | docs, human-authored |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [microsoft/vscode-remote-try-go](https://github.com/microsoft/vscode-remote-try-go) | 121 | keywords: security |
| [microsoft/vscode-remote-try-php](https://github.com/microsoft/vscode-remote-try-php) | 120 | keywords: security |
| [microsoft/vscode-remote-try-python](https://github.com/microsoft/vscode-remote-try-python) | 113 | keywords: security |
| [microsoft/vscode-remote-try-rust](https://github.com/microsoft/vscode-remote-try-rust) | 112 | keywords: security |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 89 | products: Azure AI; keywords: agent, release |
| [microsoft/vscode-remote-try-dotnet](https://github.com/microsoft/vscode-remote-try-dotnet) | 82 | products: Azure SDK; keywords: sdk |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 78 | orgs: MicrosoftDocs |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 76 | orgs: MicrosoftDocs |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 76 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-sdk-cpp](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp) | 76 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [microsoft/kiota-java](https://github.com/microsoft/kiota-java) | 30 | products: Microsoft Graph, Azure SDK; keywords: graph, kiota, release, sdk |
| [microsoft/kiota-serialization-form-go](https://github.com/microsoft/kiota-serialization-form-go) | 29 | products: Microsoft Graph, Azure SDK; keywords: graph, kiota, release, sdk |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 0 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 0 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 13 |
| samples | 14 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| microsoft | 12 |
| MicrosoftDocs | 7 |
| Azure-Samples | 5 |
| dotnet | 2 |
| Azure | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [microsoft/vscode-remote-try-go](https://github.com/microsoft/vscode-remote-try-go) | 121 | samples | 11 | 0 | `2026-12-26T10:05:33Z` |
| [microsoft/vscode-remote-try-php](https://github.com/microsoft/vscode-remote-try-php) | 120 | samples | 10 | 0 | `2026-12-26T10:05:20Z` |
| [microsoft/vscode-remote-try-python](https://github.com/microsoft/vscode-remote-try-python) | 113 | samples | 13 | 0 | `2026-12-26T10:05:48Z` |
| [microsoft/vscode-remote-try-rust](https://github.com/microsoft/vscode-remote-try-rust) | 112 | samples | 12 | 0 | `2026-12-26T10:05:07Z` |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 89 | samples | 4 | 0 | `2026-12-26T17:03:31Z` |
| [microsoft/vscode-remote-try-dotnet](https://github.com/microsoft/vscode-remote-try-dotnet) | 82 | samples | 7 | 0 | `2026-12-26T10:04:13Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 78 | docs | 3 | 0 | `2026-12-25T18:06:22Z` |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | docs | 2 | 0 | `2026-12-26T03:39:05Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 77 | docs | 2 | 0 | `2026-12-26T02:17:13Z` |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 77 | docs | 2 | 0 | `2026-12-26T01:35:11Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 76 | docs | 1 | 0 | `2026-12-26T07:25:20Z` |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 76 | docs | 1 | 0 | `2026-12-25T23:35:30Z` |
| [MicrosoftDocs/azure-docs-sdk-cpp](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp) | 76 | docs | 1 | 0 | `2026-12-25T23:17:06Z` |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 54 | docs | 14 | 0 | `2026-12-26T17:05:36Z` |
| [microsoft/vscode-remote-try-node](https://github.com/microsoft/vscode-remote-try-node) | 48 | samples | 8 | 0 | `2026-12-26T10:04:30Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 46 | samples | 6 | 0 | `2026-12-26T16:19:50Z` |
| [microsoft/vscode-remote-try-java](https://github.com/microsoft/vscode-remote-try-java) | 46 | samples | 6 | 0 | `2026-12-26T10:03:59Z` |
| [microsoft/vscode-remote-try-cpp](https://github.com/microsoft/vscode-remote-try-cpp) | 45 | samples | 5 | 0 | `2026-12-26T10:04:51Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 42 | docs | 2 | 0 | `2026-12-25T20:48:24Z` |
| [microsoft/kiota-java](https://github.com/microsoft/kiota-java) | 30 | docs | 5 | 0 | `2026-12-26T14:44:44Z` |

## Repository Details

### dotnet/roslynator (14 commit(s), signal 54)

Tags: `docs, human-authored`

- [[CLI] Fix exit code of `fix` command when it stops because of compile…](https://github.com/dotnet/roslynator/commit/d988300df790b710a1853687b9f4d247a117e207) - `2026-12-26T17:05:36Z` - Josef Pihrt (@josefpihrt) - PR: [[CLI] Fix exit code of `fix` command when it stops because of compiler errors](https://github.com/dotnet/roslynator/pull/1899)
- [Fix performance of RCS1046 and RCS1047 when they are disabled (#1898)](https://github.com/dotnet/roslynator/commit/19c9f71ab730730fbdf5950179c943eaa1f70526) - `2026-12-26T16:52:58Z` - Josef Pihrt (@josefpihrt) - PR: [Fix performance of RCS1046 and RCS1047 when they are disabled](https://github.com/dotnet/roslynator/pull/1898)
- [[CLI] Fix `fix` continuing when a project has compiler errors (#1897)](https://github.com/dotnet/roslynator/commit/e5ce37dd7290a4d98e2593d4e81765657847d63e) - `2026-12-26T16:38:53Z` - Josef Pihrt (@josefpihrt) - PR: [[CLI] Fix `fix` continuing when a project has compiler errors](https://github.com/dotnet/roslynator/pull/1897)
- [[CLI] Fix rename-symbol ignoring --ask and --on-error (#1896)](https://github.com/dotnet/roslynator/commit/684c0026064a4d972e39fa07558405890ba3f59e) - `2026-12-26T16:30:30Z` - Josef Pihrt (@josefpihrt) - PR: [[CLI] Fix rename-symbol ignoring --ask and --on-error](https://github.com/dotnet/roslynator/pull/1896)
- [Fix RR0189 removing jump statements that are not redundant (#1894)](https://github.com/dotnet/roslynator/commit/45e1a6956c451eb1cc4956085adde3d8c0106ab1) - `2026-12-26T14:33:28Z` - Nikhilgvd (@gvdnikhil) - PR: [Fix RR0189 removing jump statements that are not redundant](https://github.com/dotnet/roslynator/pull/1894)

### microsoft/vscode-remote-try-python (13 commit(s), signal 113)

Tags: `human-authored, samples, security, watchlist`

- [Merge pull request #191 from microsoft/security/update-devcontainer-d…](https://github.com/microsoft/vscode-remote-try-python/commit/2cd763f6b5bd7a501d8d221b545cd19a73a8a7ff) - `2026-12-26T10:05:48Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191)
- [Use dedicated container pip index](https://github.com/microsoft/vscode-remote-try-python/commit/2508d39d90c99607895e60962e2e228297057107) - `2026-12-26T07:25:19Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191)
- [Use managed MCR Python image](https://github.com/microsoft/vscode-remote-try-python/commit/f0d7d0b55144cd0d82251daaa2009bc3e484c477) - `2026-12-26T06:58:31Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191)
- [Restore native ARM64 container support](https://github.com/microsoft/vscode-remote-try-python/commit/38b6750da100f69c30fbd89cb193560c7e2becf3) - `2026-12-26T06:44:21Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191)
- [Remove CI sentence from README](https://github.com/microsoft/vscode-remote-try-python/commit/29ed29042b942ec9c8db2a181a4c6f71c68cc828) - `2026-12-26T06:37:46Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: use managed Python image](https://github.com/microsoft/vscode-remote-try-python/pull/191)

### microsoft/vscode-remote-try-rust (12 commit(s), signal 112)

Tags: `human-authored, samples, security, watchlist`

- [Merge pull request #41 from microsoft/devcontainer-security-updates](https://github.com/microsoft/vscode-remote-try-rust/commit/54d4a1071e7c00a5489b74ac6c440d13a3481804) - `2026-12-26T10:05:07Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-rust/pull/41)
- [Rely on official Rust container image](https://github.com/microsoft/vscode-remote-try-rust/commit/12f40b79538893665bbb625b408e66b0588cee9e) - `2026-12-26T06:56:04Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-rust/pull/41)
- [Trim README dependency wording](https://github.com/microsoft/vscode-remote-try-rust/commit/20e5cfed92bac18a745d6c75f20d3f859e94ccae) - `2026-12-26T06:38:18Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-rust/pull/41)
- [Trim README CI wording](https://github.com/microsoft/vscode-remote-try-rust/commit/46c10c824a956d003cf44c04108a25a158372aa8) - `2026-12-26T06:06:58Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-rust/pull/41)
- [Refine Dev Container update guidance](https://github.com/microsoft/vscode-remote-try-rust/commit/377c06f04742491373d7001c92467cd173e36f71) - `2026-12-26T05:52:36Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-rust/pull/41)

### microsoft/vscode-remote-try-go (11 commit(s), signal 121)

Tags: `human-authored, release-language, samples, security, watchlist`

- [Merge pull request #66 from microsoft/security/go-1.27.5-cve](https://github.com/microsoft/vscode-remote-try-go/commit/54e2491620883153af0de824f57788e797b659c5) - `2026-12-26T10:05:33Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66)
- [build: Bound container smoke test requests](https://github.com/microsoft/vscode-remote-try-go/commit/9507b3f118b019ae068b6a6cb4227c65ce9e0a3f) - `2026-12-26T07:26:51Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66)
- [docs: Remove CI implementation detail](https://github.com/microsoft/vscode-remote-try-go/commit/63f6630780785db67d797749fe28e38c5d022b4e) - `2026-12-26T07:21:04Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66)
- [devcontainer: Use MCR image directly](https://github.com/microsoft/vscode-remote-try-go/commit/6fc270b251ab9bc72b029b8659accfb21c58f3a4) - `2026-12-26T07:00:54Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66)
- [devcontainer: Verify pinned Go image version](https://github.com/microsoft/vscode-remote-try-go/commit/5d7af28da778a2745dbb926b1f5486543518b5ef) - `2026-12-26T05:37:45Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-go/pull/66)

### microsoft/vscode-remote-try-php (10 commit(s), signal 120)

Tags: `human-authored, release-language, samples, security, watchlist`

- [Merge pull request #55 from microsoft/repo-hygiene-security](https://github.com/microsoft/vscode-remote-try-php/commit/ee8d46c26c4babc607e129e79919f9858e3f8289) - `2026-12-26T10:05:20Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55)
- [build: Derive PHP minor version in CI](https://github.com/microsoft/vscode-remote-try-php/commit/317aa45785238496e8ea7714ed4b8e7a227b08e9) - `2026-12-26T07:28:06Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55)
- [docs: Remove dependency automation details](https://github.com/microsoft/vscode-remote-try-php/commit/bb34897968ecb235166e9f9a4e1d6a985bd9ba69) - `2026-12-26T07:23:13Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55)
- [devcontainer: Restore MCR PHP image](https://github.com/microsoft/vscode-remote-try-php/commit/df1773d0fa3af8ecbc3e409ae746f5bcc95634b0) - `2026-12-26T06:59:13Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55)
- [devcontainer: Disable mutable Oh My Zsh install](https://github.com/microsoft/vscode-remote-try-php/commit/3c01c945476cf5d1161784637a914df1831219c1) - `2026-12-26T05:41:02Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-php/pull/55)

### microsoft/vscode-remote-try-node (8 commit(s), signal 48)

Tags: `human-authored, samples`

- [Merge pull request #168 from microsoft/repo-hygiene](https://github.com/microsoft/vscode-remote-try-node/commit/870a26e3a1d7020743b0745703eb285aa08ce275) - `2026-12-26T10:04:30Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Node environment and dependencies](https://github.com/microsoft/vscode-remote-try-node/pull/168)
- [Keep Dev Container npm user-writable](https://github.com/microsoft/vscode-remote-try-node/commit/5b616208a916bf7599684bee53349b03262fee34) - `2026-12-26T04:19:54Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Node environment and dependencies](https://github.com/microsoft/vscode-remote-try-node/pull/168)
- [Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-node/commit/06ad96b5fc8dbbf99661597402503405bf00b8a7) - `2026-12-26T04:11:28Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Node environment and dependencies](https://github.com/microsoft/vscode-remote-try-node/pull/168)
- [Fix Dev Container npm prefix](https://github.com/microsoft/vscode-remote-try-node/commit/38018eb7b1cf4cfb0d118b02916b0c99452290bb) - `2026-12-26T04:07:14Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Node environment and dependencies](https://github.com/microsoft/vscode-remote-try-node/pull/168)
- [Clarify optional nvm setup](https://github.com/microsoft/vscode-remote-try-node/commit/b52edaaeb2683cce350c590fb1a6b8e0b1dd9f8b) - `2026-12-26T02:36:46Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Node environment and dependencies](https://github.com/microsoft/vscode-remote-try-node/pull/168)

### microsoft/vscode-remote-try-dotnet (7 commit(s), signal 82)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merge pull request #64 from microsoft/dependabot-hygiene](https://github.com/microsoft/vscode-remote-try-dotnet/commit/7824dc82b5f1e508ed610a06391dbd4d37ff1d87) - `2026-12-26T10:04:13Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64)
- [Filter CI checks to .NET 10](https://github.com/microsoft/vscode-remote-try-dotnet/commit/2579ee07e3312cd151864fb483eb65362d0abc02) - `2026-12-26T04:21:34Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64)
- [Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-dotnet/commit/2c860135c89d783899ff6711d286147ffe0e9c6e) - `2026-12-26T04:05:33Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64)
- [Document Codespaces full rebuilds](https://github.com/microsoft/vscode-remote-try-dotnet/commit/277ddfe2d61f38060d4154591a4245216da50ace) - `2026-12-26T02:57:29Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64)
- [Clarify Dev Container SDK updates](https://github.com/microsoft/vscode-remote-try-dotnet/commit/2816bc626d0c8fb91901e9a69a0881ceaa5d4a36) - `2026-12-26T02:44:10Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: update and validate .NET tooling](https://github.com/microsoft/vscode-remote-try-dotnet/pull/64)

### microsoft/onnxruntime (6 commit(s), signal 46)

Tags: `human-authored, samples`

- [[WebGPU] Validate post-crop extents and fix wrap/reflect/edge indexin…](https://github.com/microsoft/onnxruntime/commit/5a90d7fbcb34ff9e7429925d316dbd75916e185f) - `2026-12-26T16:19:50Z` - Yang Gu (@gyagp) - PR: [[WebGPU] Validate post-crop extents and fix wrap/reflect/edge indexing in Pad](https://github.com/microsoft/onnxruntime/pull/34838)
- [[WebGPU] Widen the spatial Conv2d pixel block on small-subgroup and T…](https://github.com/microsoft/onnxruntime/commit/36e5148399224639fca8682810341a1cc1a661d4) - `2026-12-26T13:52:37Z` - Julien (@JulienMaille) - PR: [[WebGPU] Widen the spatial Conv2d pixel block on small-subgroup and Turing adapters](https://github.com/microsoft/onnxruntime/pull/34899)
- [[web] Use dedicated worker bundles for embedded ESM builds (#34872)](https://github.com/microsoft/onnxruntime/commit/cae39daf24ad356856b92864f31d976a0b16ac98) - `2026-12-26T13:27:15Z` - Yang Gu (@gyagp) - PR: [[web] Use dedicated worker bundles for embedded ESM builds](https://github.com/microsoft/onnxruntime/pull/34872)
- [[WebGPU] Enable SimplifiedLayerNormFusion for the WebGPU EP (#34892)](https://github.com/microsoft/onnxruntime/commit/6146826e32403a3179837bb7e595304c1b5c7783) - `2026-12-26T12:17:20Z` - Danny (@dannyota) - PR: [[WebGPU] Enable SimplifiedLayerNormFusion for the WebGPU EP](https://github.com/microsoft/onnxruntime/pull/34892)
- [[CUDA] Fix shared-memory race on scalar decay in LinearAttention recu…](https://github.com/microsoft/onnxruntime/commit/b929ac1082f01b35af16412a7d9a4b89fa241468) - `2026-12-26T10:50:10Z` - Tao Jiang (@Geats-JT) - PR: [[CUDA] Fix shared-memory race on scalar decay in LinearAttention recurrent kernels](https://github.com/microsoft/onnxruntime/pull/34808)

### microsoft/vscode-remote-try-java (6 commit(s), signal 46)

Tags: `human-authored, samples`

- [Merge pull request #135 from microsoft/repo-hygiene](https://github.com/microsoft/vscode-remote-try-java/commit/0abf0cc1159cf14ede00e1c0668603e2777ee6c3) - `2026-12-26T10:03:59Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Java environments](https://github.com/microsoft/vscode-remote-try-java/pull/135)
- [Harden Dev Container trust-store check](https://github.com/microsoft/vscode-remote-try-java/commit/14d28f8ce58702ba593f1828be38dc9cb62cc25a) - `2026-12-26T04:06:13Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Java environments](https://github.com/microsoft/vscode-remote-try-java/pull/135)
- [Validate Dev Container in CI](https://github.com/microsoft/vscode-remote-try-java/commit/1392ce17dc0f7c064b871a766be621594bebf91f) - `2026-12-26T03:09:52Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Java environments](https://github.com/microsoft/vscode-remote-try-java/pull/135)
- [Bump actions/setup-java to 6.2.0](https://github.com/microsoft/vscode-remote-try-java/commit/7797f05faf2be1a78bfad83afd6325c6e86feb88) - `2026-12-26T02:39:38Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Java environments](https://github.com/microsoft/vscode-remote-try-java/pull/135)
- [Patch Java build environments](https://github.com/microsoft/vscode-remote-try-java/commit/7a63aec9438bb6bfbf6d49b11a997a264ad079bd) - `2026-12-26T02:32:40Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [build: Harden Java environments](https://github.com/microsoft/vscode-remote-try-java/pull/135)

### microsoft/kiota-java (5 commit(s), signal 30)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #2292 from microsoft/dependabot/gradle/open-teleme…](https://github.com/microsoft/kiota-java/commit/f6d45823ebe97de5adc282ba03f64311cffdb167) - `2026-12-26T14:44:44Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump the open-telemetry group across 1 directory with 2 updates](https://github.com/microsoft/kiota-java/pull/2292)
- [Merge pull request #2295 from microsoft/dependabot/github_actions/goo…](https://github.com/microsoft/kiota-java/commit/51664835f9111058c1213f21af7eb694e971f272) - `2026-12-26T14:39:46Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-java/pull/2295)
- [Merge pull request #2294 from microsoft/dependabot/github_actions/act…](https://github.com/microsoft/kiota-java/commit/9cd8d728caf8e600465529cc9448d372f11df698) - `2026-12-26T14:39:29Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-java/pull/2294)
- [chore(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-java/commit/8daf2b2ed10edb9328c424ab7962876274bb6156) - `2026-12-25T22:32:02Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-java/pull/2295)
- [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-java/commit/a29d71c3111863133165c368e305f436da563bed) - `2026-12-25T22:31:58Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-java/pull/2294)

### microsoft/vscode-remote-try-cpp (5 commit(s), signal 45)

Tags: `human-authored, samples`

- [Merge pull request #43 from microsoft/chore/update-devcontainer-image](https://github.com/microsoft/vscode-remote-try-cpp/commit/c913f2f6946427dd4f53f702c4f028456a3c731c) - `2026-12-26T10:04:51Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: Update image and add CI](https://github.com/microsoft/vscode-remote-try-cpp/pull/43)
- [Revert "Pin Dev Container CLI in CI"](https://github.com/microsoft/vscode-remote-try-cpp/commit/974dbb112925ed8b1f4cfe1bb92ffa89ae115b35) - `2026-12-26T04:22:15Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: Update image and add CI](https://github.com/microsoft/vscode-remote-try-cpp/pull/43)
- [Pin Dev Container CLI in CI](https://github.com/microsoft/vscode-remote-try-cpp/commit/7c85750129bf28058e3dbdaa7c7bdaf19c1af37c) - `2026-12-26T04:20:56Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: Update image and add CI](https://github.com/microsoft/vscode-remote-try-cpp/pull/43)
- [Validate C++ dev container in CI](https://github.com/microsoft/vscode-remote-try-cpp/commit/cc21145f2684b2e0332de82975ffbd6668f7f902) - `2026-12-26T04:05:54Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: Update image and add CI](https://github.com/microsoft/vscode-remote-try-cpp/pull/43)
- [Update C++ dev container image](https://github.com/microsoft/vscode-remote-try-cpp/commit/4ffb067350e8f48b9bc03c44293b1bd3f1ff6de1) - `2026-12-26T02:23:01Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [devcontainer: Update image and add CI](https://github.com/microsoft/vscode-remote-try-cpp/pull/43)

### Azure-Samples/azure-finops-agent (4 commit(s), signal 89)

Tags: `human-authored, product:Azure AI, release-language, samples, watchlist`

- [Stop the AI quality report from failing at random; keep every current…](https://github.com/Azure-Samples/azure-finops-agent/commit/9fdb6724f24d69612b61f9aa709223c7905feeb4) - `2026-12-26T17:03:31Z` - Ali Reza Farahnak (@alfarahn) - PR: [Stop the AI quality report from failing at random; keep every current model line in best-value answers](https://github.com/Azure-Samples/azure-finops-agent/pull/210)
- [Stop the release gate from failing at random (#209)](https://github.com/Azure-Samples/azure-finops-agent/commit/1783775311773a658733dc2e0d6af6968aa34d30) - `2026-12-26T13:07:20Z` - Ali Reza Farahnak (@alfarahn) - PR: [Stop the release gate from failing at random](https://github.com/Azure-Samples/azure-finops-agent/pull/209)
- [Fix the defects the review of #207 found (#208)](https://github.com/Azure-Samples/azure-finops-agent/commit/e601e833c82eadcf49b677ade80a9ed941d775a9) - `2026-12-26T02:11:57Z` - Ali Reza Farahnak (@alfarahn) - PR: [Fix the defects the review of #207 found](https://github.com/Azure-Samples/azure-finops-agent/pull/208)
- [Fix the issues the December session evaluation found (#207)](https://github.com/Azure-Samples/azure-finops-agent/commit/f14e2fc92865b7301fdfff63c92440079a780408) - `2026-12-25T20:21:47Z` - Ali Reza Farahnak (@alfarahn) - PR: [Fix the issues the December session evaluation found](https://github.com/Azure-Samples/azure-finops-agent/pull/207)

### microsoft/kiota-serialization-form-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #191 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-serialization-form-go/commit/ae8c27b5bb70bf0623a90caf33dfe8023b8412e4) - `2026-12-26T14:40:34Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-serialization-form-go/pull/191)
- [Merge pull request #192 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-form-go/commit/5d75b5e40ca3075a015a7eb0b47196b7601b693a) - `2026-12-26T14:40:22Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-serialization-form-go/pull/192)
- [build(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-serialization-form-go/commit/e158f1dcebfe531bdd12c752e0d1b44b0c893bb4) - `2026-12-25T19:51:58Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-serialization-form-go/pull/192)
- [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-serialization-form-go/commit/890854df2cbd255a5c717724c6b7119c9d68bbed) - `2026-12-25T19:51:53Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-serialization-form-go/pull/191)

### MicrosoftDocs/fabric-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3641 from MicrosoftDocs/main639338187656153739syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/28eb163cf915a2fad77c5eb833911efec67f9c3b) - `2026-12-25T18:06:22Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/147ef4859f3a865f00f1b782a0164c6111b1e037) - `2026-12-25T18:06:02Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641)
- [Merge pull request #17981 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/e68a722cdbf581bcaa6654871bf68763a76ebf79) - `2026-12-25T18:02:36Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641)

### Azure-Samples/Spec2Cloud (2 commit(s), signal 0)

Tags: `bot-only, samples`

- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/1814ab42f3754232f2a94e564c6bf4e70c5ce714) - `2026-12-26T09:04:20Z` - github-actions[bot] (@github-actions[bot])
- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/3349a5857b10d344dd34d6ead193df0af1a791ed) - `2026-12-26T08:05:45Z` - github-actions[bot] (@github-actions[bot])

### MicrosoftDocs/azure-docs-sdk-python (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/3b6a9c86b1ca86f8bbd2c6d465bc84840d14afc9) - `2026-12-26T03:39:05Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/9366de52903e37c3c7c9ba2f8286efedd58a79fd) - `2026-12-25T23:04:54Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-dotnet (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/aa2d3cceb3b7a027ae2218537479d839c89da4bf) - `2026-12-26T02:17:13Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/d4e45696192ff2b6d95a0ba1198eaa3b1927b2dc) - `2026-12-25T23:47:29Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-node (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/3538b82722aad3ff13959fcd2cc7963399575038) - `2026-12-26T01:35:11Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/ee889e7dc3f12e765a950fc944169a03c27de103) - `2026-12-25T23:03:47Z` - azure-sdk (@azure-sdk)

### dotnet/runtime (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [Remove Armv6 remnants (#139878)](https://github.com/dotnet/runtime/commit/923a5eb6078868b2f311649d36b88fc83b73862d) - `2026-12-25T20:48:24Z` - Adeel Mujahid (@am11) - PR: [Remove Armv6 remnants](https://github.com/dotnet/runtime/pull/139878)
- [Probable errors in the pthread_* functions have been taken into accou…](https://github.com/dotnet/runtime/commit/da883dadc761378a65bb3deb28ec299082d2ccb6) - `2026-12-25T20:34:59Z` - Андрей Янов (@ajanov) - PR: [Probable errors in the pthread_* functions have been taken into account.](https://github.com/dotnet/runtime/pull/139338)

### Azure-Samples/sherpa (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [chore(deps): bump actions/upload-pages-artifact (#169)](https://github.com/Azure-Samples/sherpa/commit/1eb8920e0e60222c48f3ed7f7583b959d1d424c0) - `2026-12-26T16:52:15Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/upload-pages-artifact from 5.0.0 to 5.0.1 in the github-actions group](https://github.com/Azure-Samples/sherpa/pull/169)

### microsoft/kiota-authentication-azure-go (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #271 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-authentication-azure-go/commit/bec1b8da3250443b02eddbbd291a84cc25e03f3c) - `2026-12-26T14:40:48Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-authentication-azure-go/pull/271)

### Azure-Samples/pizza-mcp-agents (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump dottie from 2.0.6 to 2.0.7 in /src/registration-api…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/23fbfcd03feaf4e6b3cf244cccfd18d119460720) - `2026-12-26T08:05:26Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump dottie from 2.0.6 to 2.0.7 in /src/registration-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/211)

### Azure-Samples/openai-secure-ui-js (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [build(deps): bump github/codeql-action/upload-sarif (#29)](https://github.com/Azure-Samples/openai-secure-ui-js/commit/75ee86dfed66b14e55e88ce9f15180e8039655a8) - `2026-12-26T08:05:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump github/codeql-action/upload-sarif from 4.39.6 to 4.39.7 in the github-actions group](https://github.com/Azure-Samples/openai-secure-ui-js/pull/29)

### MicrosoftDocs/sql-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Fix a duplicated word and a misspelling in SQL Server docs (#10546)](https://github.com/MicrosoftDocs/sql-docs/commit/d681d0ee486bd4ea6ec581e39266a10ae1036da4) - `2026-12-26T07:25:20Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Fix a duplicated word and a misspelling in SQL Server docs](https://github.com/MicrosoftDocs/sql-docs/pull/10546)

### Azure/AI-Landing-Zones (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/7f7b3f49bb07e0280ae5c2e033ee81c9013e7b62) - `2026-12-26T00:22:55Z` - github-actions[bot] (@github-actions[bot])

### MicrosoftDocs/azure-docs-sdk-java (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/a4b29bff0cd9b486cf6a253d231373dc439e1086) - `2026-12-25T23:35:30Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/8e1aecba43072cc6b04162c7fe994000382562b1) - `2026-12-25T23:17:06Z` - azure-sdk (@azure-sdk)

</details>
