# Microsoft Ecosystem Daily Brief - 2027-01-01

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2027-01-01 20:56 UTC - Window: 26.3h from 2026-12-31 18:36 UTC to 2027-01-01 20:56 UTC.
> 30 repo(s) moved - 97 commit(s) - 3 release item(s) - 21 high-signal repo(s).

## Plain-English Summary

- Azure, PowerShell led the visible product-area activity in this window.
- 3 release item(s) were detected during the window.
- Start with human-authored changes in Azure/data-api-builder, microsoft/finops-toolkit, microsoft/onnxruntime, Azure/azure-sdk-for-net.
- 22 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16797 |
| Repositories after filters | 2423 |
| `pushed_at` candidates | 86 |
| Enrichment candidates | 86 |
| Repositories with movement | 30 |
| Default-branch commits | 97 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [Azure/data-api-builder](https://github.com/Azure/data-api-builder) | 100 | release | human | low | [Turn on product telemetry in Microsoft release builds](https://github.com/Azure/data-api-builder/pull/3953) | `2026-12-31T23:23:12Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-ai-voicelive_1.3.3](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-voicelive_1.3.3) | `2026-12-31T22:43:54Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/template/aztemplate/v0.6.7-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/template/aztemplate/v0.6.7-beta.1) | `2026-12-31T20:40:00Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 90 | bug_fix | human | low | [fix(ci): Detect template changes on large PRs](https://github.com/microsoft/finops-toolkit/pull/2525) | `2027-01-01T15:41:29Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | bug_fix | human | low | [Fix pooling with auto_pad=SAME_* when stride is larger than kernel](https://github.com/microsoft/onnxruntime/pull/34864) | `2027-01-01T12:22:21Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 90 | bug_fix | human | low | [[Batch] Fix Shared Key signing for bodyless POST and DELETE](https://github.com/Azure/azure-sdk-for-net/pull/65930) | `2027-01-01T01:32:14Z` |
| [MicrosoftDocs/Xandr-docs](https://github.com/MicrosoftDocs/Xandr-docs) | 90 | bug_fix | human | low | [Fix broken Service Policies links in Invest and Monetize docs (#1590)](https://github.com/MicrosoftDocs/Xandr-docs/commit/5d2f5e1d121efdccbdab2ca2eef21cb81dacc613) | `2026-12-31T21:45:10Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 90 | bug_fix | human | low | [[VoiceLive] Fix unintended content capture in telemetry](https://github.com/Azure/azure-sdk-for-python/pull/50584) | `2026-12-31T21:31:09Z` |
| [MicrosoftDocs/Advertising](https://github.com/MicrosoftDocs/Advertising) | 90 | bug_fix | human | low | [Fixes (complete and partial) for Issues in public Advertising repo (#…](https://github.com/MicrosoftDocs/Advertising/commit/f20f0bc47f2239f0443d9c88316b5ef0980ecda9) | `2026-12-31T20:56:34Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [[WebGPU] Allow batched subsequent-prompt prefill in GroupQueryAttention](https://github.com/microsoft/onnxruntime/pull/35057) | `2027-01-01T15:45:30Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 90 | docs_update | human | low | [Remove a duplicated word in the connection policy article](https://github.com/MicrosoftDocs/sql-docs/pull/10558) | `2027-01-01T15:21:47Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [[WebGPU] Support integer array parameters in WGSL templates and migrate Transpose](https://github.com/microsoft/onnxruntime/pull/35115) | `2027-01-01T14:39:39Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [Reduce runtime graph optimization overhead during session initialization](https://github.com/microsoft/onnxruntime/pull/34827) | `2027-01-01T14:30:15Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs_update | human | low | [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/4ced94ace7adc73f88d09e8d092fbb8a3bdab421) | `2027-01-01T12:44:26Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs_update | human | low | [Restore Event Hubs guidance on keeping the primary available](https://github.com/MicrosoftDocs/azure-docs/commit/ab073ca776bec10010693a931c32c996ecc90148) | `2027-01-01T08:45:44Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 22 | 18 | 31 | 2 | 0 | [Turn on product telemetry in Microsoft release builds](https://github.com/Azure/data-api-builder/pull/3953); [azure-ai-voicelive_1.3.3](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-voicelive_1.3.3); [sdk/template/aztemplate/v0.6.7-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/template/aztemplate/v0.6.7-beta.1) |
| Unmapped Activity | 17 | 8 | 22 | 1 | 0 | [Fix pooling with auto_pad=SAME_* when stride is larger than kernel](https://github.com/microsoft/onnxruntime/pull/34864); [Fix broken Service Policies links in Invest and Monetize docs (#1590)](https://github.com/MicrosoftDocs/Xandr-docs/commit/5d2f5e1d121efdccbdab2ca2eef21cb81dacc613); [Fixes (complete and partial) for Issues in public Advertising repo (#…](https://github.com/MicrosoftDocs/Advertising/commit/f20f0bc47f2239f0443d9c88316b5ef0980ecda9) |
| PowerShell | 3 | 2 | 3 | 0 | 0 | [fix(ci): Detect template changes on large PRs](https://github.com/microsoft/finops-toolkit/pull/2525); [lab updated for web and chat - removed container CI](https://github.com/MicrosoftLearning/mslearn-devops/commit/dfd200500a509bdc781ddbfc964749c40748048c); [Update Azure Pipelines Web and Chat build lab](https://github.com/MicrosoftLearning/mslearn-devops/commit/53baa3a331af58e460f71b1fd04db391d2fd5e91) |
| .NET | 0 | 2 | 10 | 0 | 0 |  |
| Windows | 0 | 1 | 1 | 0 | 0 |  |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [Azure/data-api-builder](https://github.com/Azure/data-api-builder) | [Release activity: Turn on product telemetry in Microsoft release builds](https://github.com/Azure/data-api-builder/pull/3953) |
| 2 | [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [Release activity: azure-ai-voicelive_1.3.3](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-voicelive_1.3.3) |
| 3 | [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [Release activity: sdk/template/aztemplate/v0.6.7-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/template/aztemplate/v0.6.7-beta.1) |
| 4 | [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | [Fix signal: fix(ci): Detect template changes on large PRs](https://github.com/microsoft/finops-toolkit/pull/2525) |
| 5 | [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | [Fix signal: Fix pooling with auto_pad=SAME_* when stride is larger than kernel](https://github.com/microsoft/onnxruntime/pull/34864) |
| 6 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Fix signal: [Batch] Fix Shared Key signing for bodyless POST and DELETE](https://github.com/Azure/azure-sdk-for-net/pull/65930) |
| 7 | [MicrosoftDocs/Xandr-docs](https://github.com/MicrosoftDocs/Xandr-docs) | [Fix signal: Fix broken Service Policies links in Invest and Monetize docs (#1590)](https://github.com/MicrosoftDocs/Xandr-docs/commit/5d2f5e1d121efdccbdab2ca2eef21cb81dacc613) |
| 8 | [MicrosoftDocs/Advertising](https://github.com/MicrosoftDocs/Advertising) | [Fix signal: Fixes (complete and partial) for Issues in public Advertising repo (#…](https://github.com/MicrosoftDocs/Advertising/commit/f20f0bc47f2239f0443d9c88316b5ef0980ecda9) |

## Noise and Automation

- 22 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure-Samples/pizza-mcp-agents, MicrosoftDocs/fabric-docs, Azure-Samples/Cosmic-Food-RAG-app, MicrosoftDocs/azure-docs, Azure/setup-azd.
- Noise mix: Dependency: 12, Docs: 7, CI/Infra: 3.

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
| Count batches | 3 |
| Detail batches | 1 |
| Repos counted | 86 |
| Repos enriched | 30 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 116 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 116 | docs, human-authored, product:Azure SDK, release, watchlist |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 97 | human-authored, product:Microsoft Graph, samples, watchlist |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 86 | docs, human-authored, watchlist |
| [Azure/data-api-builder](https://github.com/Azure/data-api-builder) | 86 | docs, human-authored, release-language, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 82 | docs, human-authored, watchlist |
| [MicrosoftDocs/Xandr-docs](https://github.com/MicrosoftDocs/Xandr-docs) | 81 | docs, human-authored, watchlist |
| [MicrosoftLearning/mslearn-devops](https://github.com/MicrosoftLearning/mslearn-devops) | 77 | human-authored, product:PowerShell, training, watchlist |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/Advertising](https://github.com/MicrosoftDocs/Advertising) | 77 | docs, human-authored, watchlist |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 76 | docs, human-authored, product:PowerShell, watchlist |
| [MicrosoftLearning/EshopOnWebDN11](https://github.com/MicrosoftLearning/EshopOnWebDN11) | 76 | human-authored, training, watchlist |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 76 | docs, human-authored, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 116 | products: Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 116 | products: Azure SDK; orgs: Azure; keywords: sdk |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 97 | products: Microsoft Graph; keywords: graph |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 86 | repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs |
| [Azure/data-api-builder](https://github.com/Azure/data-api-builder) | 86 | orgs: Azure; keywords: release |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 82 | orgs: MicrosoftDocs |
| [MicrosoftDocs/Xandr-docs](https://github.com/MicrosoftDocs/Xandr-docs) | 81 | orgs: MicrosoftDocs |
| [MicrosoftLearning/mslearn-devops](https://github.com/MicrosoftLearning/mslearn-devops) | 77 | products: PowerShell; orgs: MicrosoftLearning; keywords: powershell |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/Advertising](https://github.com/MicrosoftDocs/Advertising) | 77 | orgs: MicrosoftDocs |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 76 | products: PowerShell; keywords: powershell |
| [MicrosoftLearning/EshopOnWebDN11](https://github.com/MicrosoftLearning/EshopOnWebDN11) | 76 | orgs: MicrosoftLearning |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 76 | orgs: MicrosoftDocs |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | [v1.13.18](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.18) | `2027-01-01T06:38:16Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-ai-voicelive_1.3.3](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-voicelive_1.3.3) | `2026-12-31T22:43:54Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/template/aztemplate/v0.6.7-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/template/aztemplate/v0.6.7-beta.1) | `2026-12-31T20:40:00Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 18 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 0 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 23 |
| samples | 5 |
| training | 2 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 11 |
| Azure | 8 |
| microsoft | 4 |
| Azure-Samples | 3 |
| MicrosoftLearning | 2 |
| dotnet | 2 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 116 | docs | 1 | 1 | `2027-01-01T00:03:13Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 116 | docs | 1 | 1 | `2026-12-31T21:31:09Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 97 | samples | 22 | 0 | `2027-01-01T15:45:30Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 86 | docs | 11 | 0 | `2027-01-01T12:44:26Z` |
| [Azure/data-api-builder](https://github.com/Azure/data-api-builder) | 86 | docs | 1 | 0 | `2026-12-31T23:23:12Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 82 | docs | 7 | 0 | `2026-12-31T23:07:15Z` |
| [MicrosoftDocs/Xandr-docs](https://github.com/MicrosoftDocs/Xandr-docs) | 81 | docs | 6 | 0 | `2026-12-31T21:48:17Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 77 | docs | 2 | 0 | `2027-01-01T02:11:06Z` |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 77 | docs | 2 | 0 | `2027-01-01T01:48:43Z` |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | docs | 2 | 0 | `2026-12-31T23:05:21Z` |
| [MicrosoftLearning/mslearn-devops](https://github.com/MicrosoftLearning/mslearn-devops) | 77 | training | 2 | 0 | `2026-12-31T21:42:13Z` |
| [MicrosoftDocs/Advertising](https://github.com/MicrosoftDocs/Advertising) | 77 | docs | 2 | 0 | `2026-12-31T20:57:19Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 76 | docs | 1 | 0 | `2027-01-01T15:41:29Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 76 | docs | 1 | 0 | `2027-01-01T15:21:47Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 76 | docs | 1 | 0 | `2027-01-01T04:53:49Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 76 | docs | 1 | 0 | `2027-01-01T01:32:14Z` |
| [MicrosoftDocs/azure-docs-sdk-cpp](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp) | 76 | docs | 1 | 0 | `2026-12-31T23:17:10Z` |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 76 | docs | 1 | 0 | `2026-12-31T23:03:33Z` |
| [MicrosoftLearning/EshopOnWebDN11](https://github.com/MicrosoftLearning/EshopOnWebDN11) | 76 | training | 1 | 0 | `2026-12-31T19:28:07Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 76 | docs | 1 | 0 | `2026-12-31T19:21:06Z` |

## Repository Details

### microsoft/onnxruntime (22 commit(s), signal 97)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [[WebGPU] Allow batched subsequent-prompt prefill in GroupQueryAttenti…](https://github.com/microsoft/onnxruntime/commit/675876be8e66f3972bdec2d9cee078697e7085ef) - `2027-01-01T15:45:30Z` - TheWindOfPartingIsAlwaysCold (@tinymonster123) - PR: [[WebGPU] Allow batched subsequent-prompt prefill in GroupQueryAttention](https://github.com/microsoft/onnxruntime/pull/35057)
- [[WebGPU] Support integer array parameters in WGSL templates and migra…](https://github.com/microsoft/onnxruntime/commit/ac8634e34816fc72b108a13d730dd8ff850e2038) - `2027-01-01T14:39:39Z` - Yang Gu (@gyagp) - PR: [[WebGPU] Support integer array parameters in WGSL templates and migrate Transpose](https://github.com/microsoft/onnxruntime/pull/35115)
- [Reduce runtime graph optimization overhead during session initializat…](https://github.com/microsoft/onnxruntime/commit/6d4ecf71a705d4b415798e6e33bb6eae1f3a4480) - `2027-01-01T14:30:15Z` - Yang Gu (@gyagp) - PR: [Reduce runtime graph optimization overhead during session initialization](https://github.com/microsoft/onnxruntime/pull/34827)
- [Fix pooling with auto_pad=SAME_* when stride is larger than kernel (#…](https://github.com/microsoft/onnxruntime/commit/f257301a5c1381fcd714194db34b9b75c1948660) - `2027-01-01T12:22:21Z` - Abdul Aziz Mohammed (@axm0) - PR: [Fix pooling with auto_pad=SAME_* when stride is larger than kernel](https://github.com/microsoft/onnxruntime/pull/34864)
- [Destroy WebGPU EP logger wrapper if CreateEpFactories fails (#35210)](https://github.com/microsoft/onnxruntime/commit/302ef4e87746cb62d068bb8fd6ba0e0418751ccd) - `2027-01-01T02:49:20Z` - Edward Chen (@edgchen1) - PR: [Destroy WebGPU EP logger wrapper if CreateEpFactories fails](https://github.com/microsoft/onnxruntime/pull/35210)

### MicrosoftDocs/azure-docs (11 commit(s), signal 86)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/4ced94ace7adc73f88d09e8d092fbb8a3bdab421) - `2027-01-01T12:44:26Z` - Learn Build Service GitHub App
- [Merge pull request #324000 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/e49b637881a494e5415521f33db51fb351d9dc8b) - `2027-01-01T12:43:50Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323999 from axisc/event-hubs-max-replication-lag](https://github.com/MicrosoftDocs/azure-docs/commit/5012430cec068a5b6c72b5596d904b02645b66b0) - `2027-01-01T09:59:20Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Restore Event Hubs guidance on keeping the primary available](https://github.com/MicrosoftDocs/azure-docs/commit/ab073ca776bec10010693a931c32c996ecc90148) - `2027-01-01T08:45:44Z` - Ashish Chhabria
- [Clarify how to interpret Event Hubs replication lag metrics](https://github.com/MicrosoftDocs/azure-docs/commit/f3f2e0aec98faf3671d970fd12a403fc23155b8e) - `2027-01-01T05:54:41Z` - Ashish Chhabria

### dotnet/runtime (11 commit(s), signal 51)

Tags: `docs, human-authored`

- [Ignore assemblies from other load contexts in multi-core JIT (#139857)](https://github.com/dotnet/runtime/commit/a3b5de2de192d7016b51e71ec93b408bb49a121e) - `2027-01-01T06:43:49Z` - SuFanchen (@ximicpp) - PR: [Ignore assemblies from other load contexts in multi-core JIT](https://github.com/dotnet/runtime/pull/139857)
- [Enable unsafe code in iOS perf samples (#139398)](https://github.com/dotnet/runtime/commit/527ab1944991249662b7a9daf8d74594cacc0cfb) - `2027-01-01T05:57:59Z` - Parker Bibus (@LoopedBard3) - PR: [Enable unsafe code in iOS perf samples](https://github.com/dotnet/runtime/pull/139398)
- [Fix Android CoreCLR perf APK archive paths (#139397)](https://github.com/dotnet/runtime/commit/5a1983d2caa95595f24c66bab18b19d57491cd43) - `2027-01-01T05:57:16Z` - Parker Bibus (@LoopedBard3) - PR: [Fix Android CoreCLR perf APK archive paths](https://github.com/dotnet/runtime/pull/139397)
- [[wasi] Fix ReceiveAsync_CanceledDuringOperation_Throws on Wasmtime (#…](https://github.com/dotnet/runtime/commit/b258b5e9b5d18f68122bb1770ac464b799f05c12) - `2027-01-01T05:41:05Z` - Larry Ewing (@lewing) - PR: [[wasi] Fix ReceiveAsync_CanceledDuringOperation_Throws on Wasmtime](https://github.com/dotnet/runtime/pull/139584)
- [ILVerify: compare verification types at a constrained callvirt (#139816)](https://github.com/dotnet/runtime/commit/d18609083cc499d9aa12df19bfcd4678d97edd25) - `2027-01-01T02:51:43Z` - Peter Shrosbree (@pcshrosbree) - PR: [ILVerify: compare verification types at a constrained callvirt](https://github.com/dotnet/runtime/pull/139816)

### MicrosoftDocs/fabric-docs (7 commit(s), signal 82)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3655 from MicrosoftDocs/main639343552188892157syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/b9387e5cc787745a46b0d718bacaf0c26f819c46) - `2026-12-31T23:07:15Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3655)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/decd8d6d0c4d67e1698ed48860c879dcca24504f) - `2026-12-31T23:06:56Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3655)
- [Merge pull request #18030 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/1c497313df5dbc8d089539b280a91f4d43b78792) - `2026-12-31T23:03:11Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3655)
- [Merge pull request #18029 from anshulsharmas/docs/eventhouse-onelake-…](https://github.com/MicrosoftDocs/fabric-docs/commit/c8e43578c97d3b8fd1ba039c0e0fa42cadc34d46) - `2026-12-31T19:27:30Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3655)
- [Apply suggestion from @learn-build-service-prod-03[bot]](https://github.com/MicrosoftDocs/fabric-docs/commit/50ea0fda15545893fca1492fb7c46ada8cc46e99) - `2026-12-31T19:23:30Z` - anshulsharmas (@anshulsharmas) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3655)

### dotnet/roslynator (6 commit(s), signal 46)

Tags: `docs, human-authored`

- [Fix RCS1249 to report null-forgiving operator on non-null expressions…](https://github.com/dotnet/roslynator/commit/2b2aa607d10c41076c50b2248347e3e5558ef8ca) - `2027-01-01T20:39:13Z` - Matt Chaulklin (@MattFromRVA) - PR: [Fix RCS1249 to report null-forgiving operator on non-null expressions](https://github.com/dotnet/roslynator/pull/1993)
- [Fix RCS1073, RCS1103 and RCS1173 for overloaded null comparisons (#2001)](https://github.com/dotnet/roslynator/commit/096300ab5ad4e8adeea0553e1911dced8243323b) - `2027-01-01T18:59:46Z` - Josef Pihrt (@josefpihrt) - PR: [Fix RCS1073, RCS1103 and RCS1173 for overloaded null comparisons](https://github.com/dotnet/roslynator/pull/2001)
- [Fix RCS1171 crash for dynamic and pointer fields (#2000)](https://github.com/dotnet/roslynator/commit/70f6c41074ac5a266c0d933496e199e8f3f4fa5d) - `2027-01-01T18:28:25Z` - Josef Pihrt (@josefpihrt) - PR: [Fix RCS1171 crash for dynamic and pointer fields](https://github.com/dotnet/roslynator/pull/2000)
- [Fix RCS1084, RCS1128, RCS1180 and RCS1206 for overloaded null compari…](https://github.com/dotnet/roslynator/commit/e8c341b166386e4254774a1655517f8324fee5a3) - `2027-01-01T18:26:11Z` - Josef Pihrt (@josefpihrt) - PR: [Fix RCS1084, RCS1128, RCS1180 and RCS1206 for overloaded null comparisons](https://github.com/dotnet/roslynator/pull/1998)
- [Fix RCS0054 for call chain after multi-line string literal (#1999)](https://github.com/dotnet/roslynator/commit/4ff7ead89342a661950171743291ac23cccb2d11) - `2027-01-01T18:17:34Z` - Josef Pihrt (@josefpihrt) - PR: [Fix RCS0054 for call chain after multi-line string literal](https://github.com/dotnet/roslynator/pull/1999)

### MicrosoftDocs/Xandr-docs (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/9b4d6a57072cba7fbd88235c7efb4b98e1e9f4f0) - `2026-12-31T21:48:17Z` - Learn Build Service GitHub App
- [Merge pull request #1591 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/08c61824d4f71bd5fe8bdcc71ecc5c84bd5dfc69) - `2026-12-31T21:47:50Z` - Rick Garitta (@rgaritta)
- [Fix broken Service Policies links in Invest and Monetize docs (#1590)](https://github.com/MicrosoftDocs/Xandr-docs/commit/5d2f5e1d121efdccbdab2ca2eef21cb81dacc613) - `2026-12-31T21:45:10Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/a11767e15a99bf45f8726c4565181ad42bf669bd) - `2026-12-31T21:32:45Z` - Learn Build Service GitHub App
- [Merge pull request #1589 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/cd918518c2d62cca3bdad89ebe783cc50d59de05) - `2026-12-31T21:32:15Z` - Rick Garitta (@rgaritta)

### Azure-Samples/pizza-mcp-agents (3 commit(s), signal 18)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump minimatch in /src/registration-api (#216)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/3e492ca8fa9a8f2077ccda1cdeb68c4c658e9342) - `2027-01-01T08:05:13Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump minimatch from 11.0.10 to 11.0.31 in /src/registration-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/216)
- [chore(deps): bump js-yaml from 4.1.0 to 4.3.3 in /src/pizza-api (#218)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/2c08cb5f3fe68bf623b996df30a42c36e3a39827) - `2027-01-01T08:04:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump js-yaml from 4.1.0 to 4.3.3 in /src/pizza-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/218)
- [chore(deps-dev): bump glob from 15.0.5 to 15.0.20 in /src/pizza-mcp (…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/31570c633e9dd3ac68ec2ac993f8534d7101971f) - `2027-01-01T08:04:23Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump glob from 15.0.5 to 15.0.20 in /src/pizza-mcp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/220)

### Azure-Samples/Cosmic-Food-RAG-app (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #360 from Azure-Samples/dependabot/github_actions/…](https://github.com/Azure-Samples/Cosmic-Food-RAG-app/commit/9ac7bc5719145ac893557f8ec4bed29f8834a831) - `2027-01-01T17:02:54Z` - John Aziz (@john0isaac) - PR: [Bump the github-actions group with 4 updates](https://github.com/Azure-Samples/Cosmic-Food-RAG-app/pull/360)
- [Bump the github-actions group with 4 updates](https://github.com/Azure-Samples/Cosmic-Food-RAG-app/commit/977155c2148a5c1faef09e392834ab80f1c11d36) - `2027-01-01T14:22:26Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 4 updates](https://github.com/Azure-Samples/Cosmic-Food-RAG-app/pull/360)

### Azure/setup-azd (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [build(deps-dev): bump js-yaml from 4.3.2 to 4.3.3 (#674)](https://github.com/Azure/setup-azd/commit/15eaa27ffc082cbbd25c3672a866abecf430c8c7) - `2027-01-01T02:16:29Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps-dev): bump js-yaml from 4.3.2 to 4.3.3](https://github.com/Azure/setup-azd/pull/674)
- [build(deps-dev): bump @isaacs/nonrecursive-glob-match (#673)](https://github.com/Azure/setup-azd/commit/549cd48746d4c1e5504f8db376b70e7b0ee7ff39) - `2027-01-01T02:14:11Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps-dev): bump @isaacs/nonrecursive-glob-match from 1.1.0 to 1.1.15](https://github.com/Azure/setup-azd/pull/673)

### MicrosoftDocs/azure-docs-sdk-dotnet (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/ad3b03134670e919582020c7466012daeb92a0a3) - `2027-01-01T02:11:06Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/ec6bfa892c909334d4bc608658c47bd7cee9445a) - `2026-12-31T23:47:22Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-java (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/2d875e888a50b5fe0911d324a2b394b2635c9b1e) - `2027-01-01T01:48:43Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/ab9a137f2cea1089af918f4b0db5647348b05bb2) - `2026-12-31T23:35:56Z` - azure-sdk (@azure-sdk)

### microsoft/playwright.dev (2 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [chore(deps): bump js-yaml from 3.15.2 to 3.15.3 (#2226)](https://github.com/microsoft/playwright.dev/commit/bed2ff00f8761d5f19ed8ef2469eda88d6457210) - `2026-12-31T23:31:17Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump js-yaml from 3.15.2 to 3.15.3](https://github.com/microsoft/playwright.dev/pull/2226)
- [chore(deps): bump ws from 8.23.1 to 8.23.4 (#2225)](https://github.com/microsoft/playwright.dev/commit/90deef6cf4a513097fed9e028f6434109aedd381) - `2026-12-31T23:30:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump ws from 8.23.1 to 8.23.4](https://github.com/microsoft/playwright.dev/pull/2225)

### MicrosoftDocs/azure-docs-sdk-python (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/64342b7069f0f576f3091af92c9372cfef8dca51) - `2026-12-31T23:05:21Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/03877609e804b1b28ad479321e20b813604d9645) - `2026-12-31T22:59:35Z` - azure-sdk (@azure-sdk)

### MicrosoftLearning/mslearn-devops (2 commit(s), signal 77)

Tags: `human-authored, product:PowerShell, training, watchlist`

- [lab updated for web and chat - removed container CI](https://github.com/MicrosoftLearning/mslearn-devops/commit/dfd200500a509bdc781ddbfc964749c40748048c) - `2026-12-31T21:42:13Z` - Peter De Tender (@petender)
- [Update Azure Pipelines Web and Chat build lab](https://github.com/MicrosoftLearning/mslearn-devops/commit/53baa3a331af58e460f71b1fd04db391d2fd5e91) - `2026-12-31T19:30:14Z` - Peter De Tender (@petender)

### MicrosoftDocs/Advertising (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/b754c2cce052fe9fd40e6dcee1d8b4355f64e83a) - `2026-12-31T20:57:19Z` - Learn Build Service GitHub App
- [Fixes (complete and partial) for Issues in public Advertising repo (#…](https://github.com/MicrosoftDocs/Advertising/commit/f20f0bc47f2239f0443d9c88316b5ef0980ecda9) - `2026-12-31T20:56:34Z` - Rick Garitta (@rgaritta)

### microsoft/finops-toolkit (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [fix(ci): Detect template changes on large PRs (#2525)](https://github.com/microsoft/finops-toolkit/commit/ac5cf64b1290e1223db2d1347bfcb8eb95264fbf) - `2027-01-01T15:41:29Z` - Michael Flanakin (@flanakin) - PR: [fix(ci): Detect template changes on large PRs](https://github.com/microsoft/finops-toolkit/pull/2525)

### MicrosoftDocs/sql-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Remove a duplicated word in the connection policy article (#10558)](https://github.com/MicrosoftDocs/sql-docs/commit/2ab338d5882014c193524195677c93087e90c841) - `2027-01-01T15:21:47Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Remove a duplicated word in the connection policy article](https://github.com/MicrosoftDocs/sql-docs/pull/10558)

### Azure/azure-sdk-for-rust (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Default Rust pipelines to DefaultDeny network isolation (#5851)](https://github.com/Azure/azure-sdk-for-rust/commit/d40ba7cf4e0d00cd854c9fdea475400a6329bcc1) - `2027-01-01T04:53:49Z` - Daniel Jurek (@danieljurek) - PR: [Default Rust pipelines to DefaultDeny network isolation](https://github.com/Azure/azure-sdk-for-rust/pull/5851)

### Azure/azure-sdk-for-net (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [[Batch] Fix Shared Key signing for bodyless POST and DELETE (#65930)](https://github.com/Azure/azure-sdk-for-net/commit/b3c4a18706e4821a11955a936182b7eb94cf0cb3) - `2027-01-01T01:32:14Z` - Xing Wu (@xingwu1) - PR: [[Batch] Fix Shared Key signing for bodyless POST and DELETE](https://github.com/Azure/azure-sdk-for-net/pull/65930)

### Azure/AI-Landing-Zones (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/6a3e31dbe0bde645ce33aa50bba4aac654f72c28) - `2027-01-01T00:29:31Z` - github-actions[bot] (@github-actions[bot])

### Azure/azure-sdk-for-go (1 commit(s), signal 116)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [sdk/template/aztemplate/v0.6.7-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/template/aztemplate/v0.6.7-beta.1) - `2026-12-31T20:40:00Z`
- [Default Go pipelines to DefaultDeny (#28331)](https://github.com/Azure/azure-sdk-for-go/commit/c7f02df5afe73a7b13984d013bf861c93c143262) - `2027-01-01T00:03:13Z` - Daniel Jurek (@danieljurek) - PR: [Default Go pipelines to DefaultDeny](https://github.com/Azure/azure-sdk-for-go/pull/28331)

### microsoft/playwright-pytest (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [chore(deps): bump actions/create-github-app-token (#361)](https://github.com/microsoft/playwright-pytest/commit/d770e66f8b421941937d17a9b58c4e4d594b1b0d) - `2026-12-31T23:32:11Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0 in the github-actions group](https://github.com/microsoft/playwright-pytest/pull/361)

### Azure/data-api-builder (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [Turn on product telemetry in Microsoft release builds (#3953)](https://github.com/Azure/data-api-builder/commit/9d0598c99603093fac6c9e65d406ed922e76e048) - `2026-12-31T23:23:12Z` - aaronburtle (@aaronburtle) - PR: [Turn on product telemetry in Microsoft release builds](https://github.com/Azure/data-api-builder/pull/3953)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/6cb6c8a13328a701f1bf7927437fdf527b599105) - `2026-12-31T23:17:10Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-node (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/025677d4fc85fd94b8ce68c2c3c5d3b7c6fea473) - `2026-12-31T23:03:33Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/windows-iot-public (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [Merge pull request #739 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/windows-iot-public/commit/ff6fbf5cf2b35b819853af1417331578ee6c39c5) - `2026-12-31T22:01:54Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure/azure-sdk-for-python (1 commit(s), signal 116)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [azure-ai-voicelive_1.3.3](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-voicelive_1.3.3) - `2026-12-31T22:43:54Z`
- [[VoiceLive] Honor content recording opt-in in telemetry (#50584)](https://github.com/Azure/azure-sdk-for-python/commit/b7a80ab7c87ec82405c715458c85a7da48efa6ca) - `2026-12-31T21:31:09Z` - xitzhang (@xitzhang) - PR: [[VoiceLive] Fix unintended content capture in telemetry](https://github.com/Azure/azure-sdk-for-python/pull/50584)

### MicrosoftLearning/EshopOnWebDN11 (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [removed container dependency and switches to Chat web app resource type](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/2247557419c76cafdec35b9c6b09713733454d68) - `2026-12-31T19:28:07Z` - Peter De Tender (@petender)

### Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump glob and rimraf in /src (#34)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/commit/b72377ad286eb62d8f6fd3d1f645419a8f7b6a96) - `2026-12-31T19:25:43Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump glob and rimraf in /src](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/pull/34)

### Azure/azure-sdk-for-java (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [[Storage] Reject whitespace and control characters in Blob Batch requ…](https://github.com/Azure/azure-sdk-for-java/commit/0c2554b012d67d65c1c34ccc7b314ff37675f176) - `2026-12-31T19:21:06Z` - Sean McCullough (@seanmcc-msft) - PR: [[Storage] Reject whitespace and control characters in Blob Batch request URLs](https://github.com/Azure/azure-sdk-for-java/pull/51808)

</details>
