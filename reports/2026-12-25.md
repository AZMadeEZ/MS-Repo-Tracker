# Microsoft Ecosystem Daily Brief - 2026-12-25

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-25 19:22 UTC - Window: 25.8h from 2026-12-24 17:35 UTC to 2026-12-25 19:22 UTC.
> 27 repo(s) moved - 90 commit(s) - 6 release item(s) - 13 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 6 release item(s) were detected during the window.
- Security-related changes appeared in microsoft/TypeAgent.
- Start with human-authored changes in microsoft/TypeAgent, Azure/terraform-ai-gateway-landing-zone, MicrosoftDocs/fabric-docs, MicrosoftDocs/azure-docs-cli.
- 30 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16791 |
| Repositories after filters | 2442 |
| `pushed_at` candidates | 75 |
| Enrichment candidates | 75 |
| Repositories with movement | 27 |
| Default-branch commits | 90 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [microsoft/TypeAgent](https://github.com/microsoft/TypeAgent) | 100 | security_fix | human | low | [Patch Node 26 and Electron for CVE-2026-143945](https://github.com/microsoft/TypeAgent/pull/3339) | `2026-12-25T05:45:37Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1) | `2026-12-25T06:31:59Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.Commerce_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Commerce_1.0.0-beta.1) | `2026-12-25T03:32:10Z` |
| [Azure/terraform-ai-gateway-landing-zone](https://github.com/Azure/terraform-ai-gateway-landing-zone) | 90 | feature | human | low | [Claude Code support: streaming, request body, cache tokens, log privacy](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/21) | `2026-12-25T16:21:09Z` |
| [Azure/terraform-ai-gateway-landing-zone](https://github.com/Azure/terraform-ai-gateway-landing-zone) | 90 | bug_fix | human | low | [fix(llm-backend-onboarding)!: always serve the Universal LLM API on /models](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/20) | `2026-12-25T16:40:30Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 90 | docs_update | human | low | [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641) | `2026-12-25T18:06:02Z` |
| [MicrosoftDocs/azure-docs-cli](https://github.com/MicrosoftDocs/azure-docs-cli) | 90 | docs_update | human | low | [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/d65f05370a686899be08d30dfcd4f69469cd7399) | `2026-12-25T12:50:28Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [webgpu: Cache LoRA adapter inputs on the device per session](https://github.com/microsoft/onnxruntime/pull/34480) | `2026-12-25T08:55:52Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 90 | docs_update | human | low | [Remove deprecated Azure.ResourceManager.Resources.Policy package](https://github.com/Azure/azure-sdk-for-net/pull/65899) | `2026-12-25T07:52:41Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [[WebGPU] Optimize Concat across all axes with coalesced output-order writes](https://github.com/microsoft/onnxruntime/pull/34868) | `2026-12-25T07:47:05Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 90 | docs_update | human | low | [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/62f1a6b91e9266ea9524031cc5aede2f20efda36) | `2026-12-25T06:44:40Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [Attach selected OrtEpDevices to EPs created by internal factories](https://github.com/microsoft/onnxruntime/pull/34447) | `2026-12-25T04:21:33Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [Defer Graph::Resolve and skip irrelevant graph transformers via op-type pre-filtering](https://github.com/microsoft/onnxruntime/pull/34652) | `2026-12-25T04:05:37Z` |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 90 | docs_update | human | low | [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/67717041548635d720b71415b09af1f7280bb37c) | `2026-12-25T03:45:06Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 90 | docs_update | human | low | [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/9076b0b958665764ca4bb11bac3c45fbf2b37ad6) | `2026-12-25T03:42:55Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 34 | 19 | 54 | 5 | 0 | [Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1); [Azure.ResourceManager.Commerce_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Commerce_1.0.0-beta.1); [Azure.ResourceManager.Resources.Deployments_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Resources.Deployments_1.1.0) |
| Unmapped Activity | 11 | 4 | 12 | 1 | 1 | [Patch Node 26 and Electron for CVE-2026-143945](https://github.com/microsoft/TypeAgent/pull/3339); [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641); [webgpu: Cache LoRA adapter inputs on the device per session](https://github.com/microsoft/onnxruntime/pull/34480) |
| .NET | 0 | 4 | 7 | 0 | 0 |  |
| Microsoft Graph | 0 | 1 | 2 | 0 | 0 |  |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [microsoft/TypeAgent](https://github.com/microsoft/TypeAgent) | [Security-related change: Patch Node 26 and Electron for CVE-2026-143945](https://github.com/microsoft/TypeAgent/pull/3339) |
| 2 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Release activity: Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1) |
| 3 | [Azure/terraform-ai-gateway-landing-zone](https://github.com/Azure/terraform-ai-gateway-landing-zone) | [Feature or capability signal: Claude Code support: streaming, request body, cache tokens, log privacy](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/21) |
| 4 | [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | [Docs update: Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641) |
| 5 | [MicrosoftDocs/azure-docs-cli](https://github.com/MicrosoftDocs/azure-docs-cli) | [Docs update: CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/d65f05370a686899be08d30dfcd4f69469cd7399) |
| 6 | [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | [Sample update: webgpu: Cache LoRA adapter inputs on the device per session](https://github.com/microsoft/onnxruntime/pull/34480) |
| 7 | [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | [Docs update: Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/62f1a6b91e9266ea9524031cc5aede2f20efda36) |
| 8 | [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | [Docs update: CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/67717041548635d720b71415b09af1f7280bb37c) |

## Noise and Automation

- 30 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure-Samples/Spec2Cloud, microsoft/sql-server-samples, Azure/azure-sdk-for-net, MicrosoftDocs/fabric-docs, microsoftgraph/msgraph-snippets-go.
- Noise mix: Dependency: 13, Docs: 8, Sample: 5, Release: 4.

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
| Repos counted | 75 |
| Repos enriched | 27 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 132 | docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist |
| [microsoft/TypeAgent](https://github.com/microsoft/TypeAgent) | 101 | human-authored, product:Azure AI, samples, security, watchlist |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 87 | human-authored, product:Microsoft Graph, samples, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 87 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 83 | docs, human-authored, product:Azure SDK, watchlist |
| [Azure/terraform-ai-gateway-landing-zone](https://github.com/Azure/terraform-ai-gateway-landing-zone) | 81 | human-authored, samples, watchlist |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 78 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 78 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 77 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 77 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-sdk-cpp](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp) | 76 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/azure-docs-cli](https://github.com/MicrosoftDocs/azure-docs-cli) | 76 | docs, human-authored, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 132 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: agent, deprecat, release, sdk |
| [microsoft/TypeAgent](https://github.com/microsoft/TypeAgent) | 101 | products: Azure AI; keywords: agent |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 87 | products: Microsoft Graph; keywords: graph |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 87 | orgs: MicrosoftDocs |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 83 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [Azure/terraform-ai-gateway-landing-zone](https://github.com/Azure/terraform-ai-gateway-landing-zone) | 81 | orgs: Azure |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 78 | orgs: MicrosoftDocs; keywords: migration |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 78 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 77 | orgs: MicrosoftDocs |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 77 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-sdk-cpp](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp) | 76 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [MicrosoftDocs/azure-docs-cli](https://github.com/MicrosoftDocs/azure-docs-cli) | 76 | orgs: MicrosoftDocs |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 37 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: release, sdk |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 26 | orgs: Azure |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1) | `2026-12-25T06:31:59Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Commerce_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Commerce_1.0.0-beta.1) | `2026-12-25T03:32:10Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Resources.Deployments_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Resources.Deployments_1.1.0) | `2026-12-25T03:32:07Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.ServiceFabricManagedClusters_1.4.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ServiceFabricManagedClusters_1.4.0-beta.2) | `2026-12-25T03:31:56Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.ManagedOps_1.0.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ManagedOps_1.0.0-beta.2) | `2026-12-25T03:31:52Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-purestorageblock_2.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-purestorageblock_2.0.0) | `2026-12-25T03:25:44Z` |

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
| docs | 16 |
| samples | 11 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 9 |
| Azure | 5 |
| Azure-Samples | 5 |
| dotnet | 4 |
| microsoft | 3 |
| microsoftgraph | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 132 | docs | 7 | 5 | `2026-12-25T07:52:41Z` |
| [microsoft/TypeAgent](https://github.com/microsoft/TypeAgent) | 101 | samples | 1 | 0 | `2026-12-25T05:45:37Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 87 | docs | 12 | 0 | `2026-12-25T18:06:22Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 87 | samples | 12 | 0 | `2026-12-25T08:55:52Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 83 | docs | 8 | 0 | `2026-12-25T06:44:40Z` |
| [Azure/terraform-ai-gateway-landing-zone](https://github.com/Azure/terraform-ai-gateway-landing-zone) | 81 | samples | 6 | 0 | `2026-12-25T16:40:30Z` |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 78 | docs | 3 | 0 | `2026-12-25T03:32:47Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 78 | docs | 3 | 0 | `2026-12-24T23:38:31Z` |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 77 | docs | 2 | 0 | `2026-12-25T03:45:06Z` |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 77 | docs | 2 | 0 | `2026-12-25T01:44:09Z` |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 77 | docs | 2 | 0 | `2026-12-24T18:05:21Z` |
| [MicrosoftDocs/azure-docs-cli](https://github.com/MicrosoftDocs/azure-docs-cli) | 76 | docs | 1 | 0 | `2026-12-25T12:50:28Z` |
| [MicrosoftDocs/azure-docs-sdk-cpp](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp) | 76 | docs | 1 | 0 | `2026-12-24T23:17:31Z` |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 44 | docs | 4 | 0 | `2026-12-24T21:14:00Z` |
| [Azure-Samples/azure-spring-boot-samples](https://github.com/Azure-Samples/azure-spring-boot-samples) | 42 | samples | 2 | 0 | `2026-12-25T09:10:51Z` |
| [dotnet/efcore](https://github.com/dotnet/efcore) | 41 | docs | 1 | 0 | `2026-12-25T02:59:35Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 41 | docs | 1 | 0 | `2026-12-25T02:55:22Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 37 | docs | 2 | 0 | `2026-12-25T02:16:13Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 26 | docs | 1 | 0 | `2026-12-25T00:23:52Z` |
| [microsoftgraph/msgraph-snippets-go](https://github.com/microsoftgraph/msgraph-snippets-go) | 17 | docs | 2 | 0 | `2026-12-25T16:24:12Z` |

## Repository Details

### MicrosoftDocs/fabric-docs (12 commit(s), signal 87)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3641 from MicrosoftDocs/main639338187656153739syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/28eb163cf915a2fad77c5eb833911efec67f9c3b) - `2026-12-25T18:06:22Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/147ef4859f3a865f00f1b782a0164c6111b1e037) - `2026-12-25T18:06:02Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641)
- [Merge pull request #17981 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/e68a722cdbf581bcaa6654871bf68763a76ebf79) - `2026-12-25T18:02:36Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641)
- [Update Set an alert on an eventstream (#17973)](https://github.com/MicrosoftDocs/fabric-docs/commit/cb54cb484baa6ccd78578fb7a066f70b27cbcaab) - `2026-12-25T15:05:21Z` - AliciaLiMicrosoft (@AliciaLiMicrosoft) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3641)
- [Merge pull request #3640 from MicrosoftDocs/main639337971326844876syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/ca620eb740a4b325417c3fbd1eb858154b7a57e3) - `2026-12-25T12:05:48Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3640)

### microsoft/onnxruntime (12 commit(s), signal 87)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [webgpu: Cache LoRA adapter inputs on the device per session (#34480)](https://github.com/microsoft/onnxruntime/commit/60d226186719338eb9eb88e2a003e60c56ee239c) - `2026-12-25T08:55:52Z` - Jiajia Qin (@qjia7) - PR: [webgpu: Cache LoRA adapter inputs on the device per session](https://github.com/microsoft/onnxruntime/pull/34480)
- [[WebGPU] Optimize Concat across all axes with coalesced output-order …](https://github.com/microsoft/onnxruntime/commit/1d6054cf89e523d0a40801a2a2c3882ffa939ad3) - `2026-12-25T07:47:05Z` - Julien (@JulienMaille) - PR: [[WebGPU] Optimize Concat across all axes with coalesced output-order writes](https://github.com/microsoft/onnxruntime/pull/34868)
- [Attach selected OrtEpDevices to EPs created by internal factories (#3…](https://github.com/microsoft/onnxruntime/commit/560914851a7e0731adf2566e92f53e9ad983664a) - `2026-12-25T04:21:33Z` - maxim-davgalev (@maxim-davgalev) - PR: [Attach selected OrtEpDevices to EPs created by internal factories](https://github.com/microsoft/onnxruntime/pull/34447)
- [Defer Graph::Resolve and skip irrelevant graph transformers via op-ty…](https://github.com/microsoft/onnxruntime/commit/4652c45c3d55b62a9bfe6d913d780c235d5a9d0c) - `2026-12-25T04:05:37Z` - Sushanth Rajasankar (@sushraja-msft) - PR: [Defer Graph::Resolve and skip irrelevant graph transformers via op-type pre-filtering](https://github.com/microsoft/onnxruntime/pull/34652)
- [[WebGPU] Prefetch weights for low-parallelism spatial Conv2d dispatch…](https://github.com/microsoft/onnxruntime/commit/b90d28d3bc34ebef787a122b703b8f5dc3b05749) - `2026-12-25T03:50:17Z` - Julien (@JulienMaille) - PR: [[WebGPU] Prefetch weights for low-parallelism spatial Conv2d dispatches](https://github.com/microsoft/onnxruntime/pull/34839)

### MicrosoftDocs/azure-docs-sdk-dotnet (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/62f1a6b91e9266ea9524031cc5aede2f20efda36) - `2026-12-25T06:44:40Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/9076b0b958665764ca4bb11bac3c45fbf2b37ad6) - `2026-12-25T03:42:55Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/6403c8bf6a99e319a4b847090325d24c52f1f9ff) - `2026-12-25T03:42:30Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/36f69780cf23aae38ce452a640aaa403bdb3f70c) - `2026-12-25T03:42:22Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/af311a262e719414e0265b4afba0b391a9115830) - `2026-12-25T03:41:18Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-net (7 commit(s), signal 132)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist`

- Release: [Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.AppService.SreAgent_1.0.0-beta.1) - `2026-12-25T06:31:59Z`
- Release: [Azure.ResourceManager.Commerce_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Commerce_1.0.0-beta.1) - `2026-12-25T03:32:10Z`
- Release: [Azure.ResourceManager.Resources.Deployments_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Resources.Deployments_1.1.0) - `2026-12-25T03:32:07Z`
- Release: [Azure.ResourceManager.ServiceFabricManagedClusters_1.4.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ServiceFabricManagedClusters_1.4.0-beta.2) - `2026-12-25T03:31:56Z`
- Release: [Azure.ResourceManager.ManagedOps_1.0.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ManagedOps_1.0.0-beta.2) - `2026-12-25T03:31:52Z`
- [Remove deprecated Azure.ResourceManager.Resources.Policy package (#65…](https://github.com/Azure/azure-sdk-for-net/commit/588fca9ffb8bda39cc5a595a60c325ef06caaddd) - `2026-12-25T07:52:41Z` - Arthur Ma (@ArthurMa1978) - PR: [Remove deprecated Azure.ResourceManager.Resources.Policy package](https://github.com/Azure/azure-sdk-for-net/pull/65899)
- [Increment package version after release of Azure.ResourceManager.AppS…](https://github.com/Azure/azure-sdk-for-net/commit/b77a88aa97e93a3a125a1b66e492c993272ddd95) - `2026-12-25T06:56:37Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for sreagent releases](https://github.com/Azure/azure-sdk-for-net/pull/65898)
- [Increment package version after release of Azure.ResourceManager.Serv…](https://github.com/Azure/azure-sdk-for-net/commit/36059951b46e47c4c9528aa1bbc5b45011dce4b6) - `2026-12-25T06:56:01Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for servicefabricmanagedclusters releases](https://github.com/Azure/azure-sdk-for-net/pull/65895)
- [Increment package version after release of Azure.ResourceManager.Comm…](https://github.com/Azure/azure-sdk-for-net/commit/ba451cd60d4a25677dae916f09e2dae23c99e832) - `2026-12-25T06:55:58Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for commerce releases](https://github.com/Azure/azure-sdk-for-net/pull/65894)
- [Increment package version after release of Azure.ResourceManager.Agri…](https://github.com/Azure/azure-sdk-for-net/commit/6426c54c427f2727c161d0c7389bd2dcabbcfc35) - `2026-12-25T06:55:32Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for agricultureplatform releases](https://github.com/Azure/azure-sdk-for-net/pull/65893)

### Azure/terraform-ai-gateway-landing-zone (6 commit(s), signal 81)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #20 from tiwalter/fix/universal-llm-api-path](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/3a626101930fbc53b5d98f7abfdc6c76dd44e796) - `2026-12-25T16:40:30Z` - nadeemis (@nadeemis) - PR: [fix(llm-backend-onboarding)!: always serve the Universal LLM API on /models](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/20)
- [Merge branch 'main' into fix/universal-llm-api-path](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/333f3cd03c4969420c5b363994784c9d798da2b5) - `2026-12-25T16:35:44Z` - nadeemis (@nadeemis) - PR: [fix(llm-backend-onboarding)!: always serve the Universal LLM API on /models](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/20)
- [Merge pull request #21 from Azure/feature/claude-code-bedrock](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/d6010169271afafdb1f95855f46d4b5bd79fcecb) - `2026-12-25T16:21:09Z` - nadeemis (@nadeemis) - PR: [Claude Code support: streaming, request body, cache tokens, log privacy](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/21)
- [fix(usage-event): let streamed answers pass through](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/ca8702366cff0d9d37e24312fcb1f0532d212e5c) - `2026-12-25T09:34:23Z` - Nadeem Ishqair (@nadeemis) - PR: [Claude Code support: streaming, request body, cache tokens, log privacy](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/21)
- [feat(llm-backend-onboarding): make prompt and answer logging configur…](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/ca541b7b8a6072c3acf0a1910b4b0738786359c8) - `2026-12-25T09:34:23Z` - Nadeem Ishqair (@nadeemis) - PR: [Claude Code support: streaming, request body, cache tokens, log privacy](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/21)

### Azure-Samples/Spec2Cloud (6 commit(s), signal 0)

Tags: `bot-only, samples`

- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/8207879fd8842bf70a5f7425c400a125c58dddd8) - `2026-12-25T16:05:08Z` - github-actions[bot] (@github-actions[bot])
- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/661e0ba149e85d945205d8aef2b20ea11fdd852e) - `2026-12-25T15:04:01Z` - github-actions[bot] (@github-actions[bot])
- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/2a771136df021a182321e10bd264e7d7904c5420) - `2026-12-25T13:04:15Z` - github-actions[bot] (@github-actions[bot])
- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/5fa1a71e807bbd3757cc0509f6b584f2a6740526) - `2026-12-25T12:06:40Z` - github-actions[bot] (@github-actions[bot])
- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/d212128505838abb1685cf5a8114909b281bc280) - `2026-12-25T08:05:59Z` - github-actions[bot] (@github-actions[bot])

### microsoft/sql-server-samples (5 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump semver (#1567)](https://github.com/microsoft/sql-server-samples/commit/7f0630c531f83af7b78e371e55401c71b2c0de9c) - `2026-12-24T19:41:01Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump semver from 7.7.4 to 7.8.6 in /samples/features/vector-search/vector-search-query-typescript](https://github.com/microsoft/sql-server-samples/pull/1567)
- [Bump http-cache-semantics (#1568)](https://github.com/microsoft/sql-server-samples/commit/864984a9d0297be59cde4006f701dfdab2eee173) - `2026-12-24T19:40:57Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump http-cache-semantics from 4.1.1 to 4.3.0 in /samples/databases/wide-world-importers/wwi-app/wwwroot/lib/webcomponentsjs](https://github.com/microsoft/sql-server-samples/pull/1568)
- [Bump tedious (#1565)](https://github.com/microsoft/sql-server-samples/commit/9687238aafe11ad46706f41da282ac56526b2461) - `2026-12-24T19:40:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump tedious from 19.2.1 to 20.4.1 in /samples/features/vector-search/vector-search-query-typescript](https://github.com/microsoft/sql-server-samples/pull/1565)
- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions gro…](https://github.com/microsoft/sql-server-samples/commit/f07d2ed152c67a5d956722fe55bade7116888935) - `2026-12-24T19:40:20Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoft/sql-server-samples/pull/1564)
- [Bump bl and vinyl-buffer (#1563)](https://github.com/microsoft/sql-server-samples/commit/d6c496ae8eaf4a1e9d94f90b0508c5f6bbd5376b) - `2026-12-24T19:40:14Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump bl and vinyl-buffer in /samples/databases/wide-world-importers/wwi-app/wwwroot/lib/webcomponentsjs](https://github.com/microsoft/sql-server-samples/pull/1563)

### dotnet/AspNetCore.Docs (4 commit(s), signal 44)

Tags: `docs, human-authored`

- [Fix inverted comment in fundamentals overview snippets (#38367)](https://github.com/dotnet/AspNetCore.Docs/commit/be068c888c12f585a7b81f6ad3d84093f84f4876) - `2026-12-24T21:14:00Z` - Lucas (@lucas-r2s) - PR: [Fix inverted comment in fundamentals overview snippets](https://github.com/dotnet/AspNetCore.Docs/pull/38367)
- [Replace outdated rest.elkstein.org link in MVC tutorial (#38356)](https://github.com/dotnet/AspNetCore.Docs/commit/da67c3f3495effa3e11f1dbbc3fed12626b30eaa) - `2026-12-24T20:56:30Z` - Manish Kumar (@Manish-1kumar) - PR: [Replace outdated rest.elkstein.org link in MVC tutorial](https://github.com/dotnet/AspNetCore.Docs/pull/38356)
- [Clarify the YARP response buffering description (#38361)](https://github.com/dotnet/AspNetCore.Docs/commit/7e68fba47f91b0333b211f3b665445bd847ed82e) - `2026-12-24T20:47:21Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Clarify the YARP response buffering description](https://github.com/dotnet/AspNetCore.Docs/pull/38361)
- [Fix typos in Blazor WebAssembly Event Pipe docs (#38360)](https://github.com/dotnet/AspNetCore.Docs/commit/7d68dd220709fd4ab955720162aa65f7b486e1a1) - `2026-12-24T20:30:03Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Fix typos in Blazor WebAssembly Event Pipe docs](https://github.com/dotnet/AspNetCore.Docs/pull/38360)

### MicrosoftDocs/azure-docs-sdk-node (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/bbb576bab1af534aa302d934773e6fd03aa48d74) - `2026-12-25T03:32:47Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/ec5d1922411abf5bba6459bd1cc48d37a060b75a) - `2026-12-25T01:35:11Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/b760409a51da4f72d2df955d40398a78c9607bce) - `2026-12-24T23:03:55Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/sql-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/76dcb464c2bf0f6470664f3ab81e672129c085ba) - `2026-12-24T23:38:31Z` - Learn Build Service GitHub App
- [Merge pull request #39060 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/c34d0c9268089bb70e1cfefad26b0063acf118da) - `2026-12-24T23:36:04Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Migration using Azure Catalyst (#39054)](https://github.com/MicrosoftDocs/sql-docs/commit/9af6a3918063bf234963629c6e2e68a9f088befe) - `2026-12-24T20:34:29Z` - Ajith Krishnan (@ajithkr-ms)

### microsoftgraph/msgraph-snippets-go (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #264 from microsoftgraph/dependabot/go_modules/src…](https://github.com/microsoftgraph/msgraph-snippets-go/commit/6720ac5a580c863f0613b9d4105191e417f6dcc4) - `2026-12-25T16:24:12Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump github.com/microsoftgraph/msgraph-sdk-go from 1.108.0 to 1.109.0 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/264)
- [Bump github.com/microsoftgraph/msgraph-sdk-go in /src](https://github.com/microsoftgraph/msgraph-snippets-go/commit/1cae604916524b968af606f74ea8bbe0573a2cef) - `2026-12-25T16:22:10Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github.com/microsoftgraph/msgraph-sdk-go from 1.108.0 to 1.109.0 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/264)

### Azure-Samples/azure-spring-boot-samples (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [When used as an AAD resource server, the uncommented property configu…](https://github.com/Azure-Samples/azure-spring-boot-samples/commit/22f7806260405d3edfff9d7725053805422c58bb) - `2026-12-25T09:10:51Z` - Moary Chen (@moarychan) - PR: [AAD resource server requires the tenant id configured](https://github.com/Azure-Samples/azure-spring-boot-samples/pull/888)
- [Update JDK prerequisite in Service Bus sample READMEs (#889)](https://github.com/Azure-Samples/azure-spring-boot-samples/commit/9e43a8f16d4ae2fc4c7376e3d2e022e811611d5a) - `2026-12-25T09:09:54Z` - Garima Agarwal (@agarwal24garima) - PR: [Update JDK prerequisite in Service Bus sample READMEs](https://github.com/Azure-Samples/azure-spring-boot-samples/pull/889)

### Azure/PSRule.Rules.Azure-quickstart (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Azure SDK, samples, watchlist`

- [Bump github/codeql-action/upload-sarif (#159)](https://github.com/Azure/PSRule.Rules.Azure-quickstart/commit/97cbf5a1b41dba8f05337117ffcc2850e87540fc) - `2026-12-25T06:59:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/codeql-action/upload-sarif from 4.39.3 to 4.39.7 in the github group across 1 directory](https://github.com/Azure/PSRule.Rules.Azure-quickstart/pull/159)
- [Bump dotnet-sdk from 8.0.425 to 8.0.428 (#158)](https://github.com/Azure/PSRule.Rules.Azure-quickstart/commit/474e01296017e4b3f3466f4077ae326cd45b106b) - `2026-12-25T06:34:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump dotnet-sdk from 8.0.425 to 8.0.428](https://github.com/Azure/PSRule.Rules.Azure-quickstart/pull/158)

### MicrosoftDocs/azure-docs-sdk-python (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/67717041548635d720b71415b09af1f7280bb37c) - `2026-12-25T03:45:06Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/ceb9a23c8f1d07597d4ca01a5d215d9e1738f856) - `2026-12-24T23:05:03Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-java (2 commit(s), signal 37)

Tags: `bot-only, docs, product:Azure SDK, release-language, watchlist`

- [Increment package versions for network auto-releases (#51825)](https://github.com/Azure/azure-sdk-for-java/commit/b214adc1e7b75c82b590a06fef3cffdcca099700) - `2026-12-25T02:16:13Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for network auto-releases](https://github.com/Azure/azure-sdk-for-java/pull/51825)
- [Increment package versions for containerservice auto-releases (#51821)](https://github.com/Azure/azure-sdk-for-java/commit/8860d12c7eaeb00dd955bc082cb89b64c2a467e0) - `2026-12-25T02:15:58Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for containerservice auto-releases](https://github.com/Azure/azure-sdk-for-java/pull/51821)

### MicrosoftDocs/azure-docs-sdk-java (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/a5913f24c1016ee7b74b47424e29e55407dfe3b6) - `2026-12-25T01:44:09Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/a9901910e5bcf24cb1f74190622b4bed340637a8) - `2026-12-24T23:35:56Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-stack-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-st…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/ac914cd1de452efabbefd1bbd01324a9de4aa656) - `2026-12-24T18:05:21Z` - Learn Build Service GitHub App - PR: [Confirm merge from repo_sync_working_branch to main to sync with https://github.com/MicrosoftDocs/azure-stack-docs-pr (branch main)](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4619)
- [Merge pull request #22215 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-stack-docs/commit/6695cf38e083a6aa2e673f369bdda0369a2d58e8) - `2026-12-24T18:04:02Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Confirm merge from repo_sync_working_branch to main to sync with https://github.com/MicrosoftDocs/azure-stack-docs-pr (branch main)](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4619)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/d65f05370a686899be08d30dfcd4f69469cd7399) - `2026-12-25T12:50:28Z` - docsreference@microsoft.com

### Azure-Samples/pizza-mcp-agents (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps-dev): bump rollup from 4.46.2 to 4.71.1 in /src/pizza-weba…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/9017cb91ae4b6cd2abd8142125106aab1224ab86) - `2026-12-25T08:07:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump rollup from 4.46.2 to 4.71.1 in /src/pizza-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/210)

### Azure-Samples/ollama-javascript-playground (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [chore(deps): bump axios from 1.20.0 to 1.23.0 (#24)](https://github.com/Azure-Samples/ollama-javascript-playground/commit/11cef457425d21969ca66a2a8720798c038dddbe) - `2026-12-25T08:07:29Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump axios from 1.20.0 to 1.23.0](https://github.com/Azure-Samples/ollama-javascript-playground/pull/24)

### Azure-Samples/azure-openai-keyless-js (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump github/codeql-action/upload-sarif (#20)](https://github.com/Azure-Samples/azure-openai-keyless-js/commit/360f7ece56ef209d572367af16283b315ee62a6f) - `2026-12-25T08:06:15Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump github/codeql-action/upload-sarif from 4.39.6 to 4.39.7 in the github-actions group](https://github.com/Azure-Samples/azure-openai-keyless-js/pull/20)

### microsoft/TypeAgent (1 commit(s), signal 101)

Tags: `human-authored, product:Azure AI, samples, security, watchlist`

- [Patch Node 26 and Electron for CVE-2026-143945 (#3339)](https://github.com/microsoft/TypeAgent/commit/b7074ea0328ef7728f031275a9605970f693ff77) - `2026-12-25T05:45:37Z` - robgruen (@robgruen) - PR: [Patch Node 26 and Electron for CVE-2026-143945](https://github.com/microsoft/TypeAgent/pull/3339)

### dotnet/efcore (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Port binlog redaction and Helix token guard from Arcade (#40138)](https://github.com/dotnet/efcore/commit/35e8842891a4c3dbbd5328457031a4e046b4463f) - `2026-12-25T02:59:35Z` - Matt Mitchell (@mmitche) - PR: [Port binlog redaction and Helix token guard from Arcade](https://github.com/dotnet/efcore/pull/40138)

### dotnet/runtime (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Cache Persian year starts in PersianCalendar (#139799)](https://github.com/dotnet/runtime/commit/ba7e71b3cf9c1489c4fe0d96563e12be3312be7e) - `2026-12-25T02:55:22Z` - Tarek Mahmoud Sayed (@tarekgh) - PR: [Cache Persian year starts in PersianCalendar](https://github.com/dotnet/runtime/pull/139799)

### Azure/AI-Landing-Zones (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/c00f7d35d11743913dbe1c6cb208a9af0e3a0459) - `2026-12-25T00:23:52Z` - github-actions[bot] (@github-actions[bot])

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/bc8dba258b9b2ac4b5fb65ebb554ff679b87d24e) - `2026-12-24T23:17:31Z` - azure-sdk (@azure-sdk)

### dotnet/blazor-samples (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump the github-actions group with 2 updates (#705)](https://github.com/dotnet/blazor-samples/commit/8040f39ce264cfee883cda00dcab623857f4b3b3) - `2026-12-24T17:44:09Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 2 updates](https://github.com/dotnet/blazor-samples/pull/705)

</details>
