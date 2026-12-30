# Microsoft Ecosystem Daily Brief - 2026-12-30

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-30 23:49 UTC - Window: 29h from 2026-12-29 18:52 UTC to 2026-12-30 23:49 UTC.
> 64 repo(s) moved - 309 commit(s) - 11 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, PowerShell led the visible product-area activity in this window.
- 11 release item(s) were detected during the window.
- Security-related changes appeared in microsoft/BuildXL.
- Start with human-authored changes in microsoft/BuildXL, Azure/homebrew-azd, Azure/azure-sdk-for-go, microsoft/finops-toolkit.
- 69 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16795 |
| Repositories after filters | 2440 |
| `pushed_at` candidates | 119 |
| Enrichment candidates | 119 |
| Repositories with movement | 64 |
| Default-branch commits | 309 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [microsoft/BuildXL](https://github.com/microsoft/BuildXL) | 100 | security_fix | human | low | [Merged PR 989150: Clean up credential scanner finalization and env lo…](https://github.com/microsoft/BuildXL/commit/65b06eb09df0c96bc75c4a53e2d9daf12aad385e) | `2026-12-30T18:33:18Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-sdk-template-three_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-three_1.0.0-beta.7232618) | `2026-12-30T22:51:27Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-sdk-template-two_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-two_1.0.0-beta.7232618) | `2026-12-30T22:51:12Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-template-two_1.0.0b7230128](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template-two_1.0.0b7230128) | `2026-12-30T06:06:02Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.PureStorageBlock_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.PureStorageBlock_1.1.0) | `2026-12-30T06:04:54Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-template_1.0.0b7230128](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template_1.0.0b7230128) | `2026-12-30T05:46:29Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | unknown | low | [@azure/arm-containerservice_25.10.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-containerservice_25.10.0-beta.1) | `2026-12-30T00:01:25Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1) | `2026-12-29T23:52:32Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 100 | release | human | low | [Update for azd release 1.42.0-beta.1-daily.7229049](https://github.com/Azure/homebrew-azd/commit/cce33a965d77c74f121e7fa0595b333bec99e69a) | `2026-12-29T23:37:25Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 90 | release | bot | medium | [Increment version for network releases](https://github.com/Azure/azure-sdk-for-net/pull/65914) | `2026-12-29T19:27:21Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 90 | feature | human | low | [[App Configuration] Add nil check for response SyncToken](https://github.com/Azure/azure-sdk-for-go/pull/28267) | `2026-12-30T22:21:56Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 90 | feature | human | low | [docs: Add CostOptima to the FinOps toolkit ecosystem page](https://github.com/microsoft/finops-toolkit/pull/2519) | `2026-12-30T19:08:55Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 90 | feature | human | low | [[storage] Add bhattmanish98 as a code owner](https://github.com/Azure/azure-sdk-for-js/pull/41255) | `2026-12-30T17:54:49Z` |
| [Azure/awesome-azd](https://github.com/Azure/awesome-azd) | 90 | feature | human | low | [Add Demo Concierge template to the gallery](https://github.com/Azure/awesome-azd/pull/1167) | `2026-12-30T14:30:41Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 90 | feature | human | low | [chore: Add Roland as a repo-wide code owner](https://github.com/microsoft/finops-toolkit/pull/2518) | `2026-12-30T08:39:41Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 69 | 28 | 82 | 10 | 0 | [com.azure+azure-sdk-template-three_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-three_1.0.0-beta.7232618); [com.azure+azure-sdk-template-two_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-two_1.0.0-beta.7232618); [com.azure+azure-sdk-template_1.2.1-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template_1.2.1-beta.7232618) |
| Unmapped Activity | 33 | 19 | 49 | 1 | 1 | [Merged PR 989150: Clean up credential scanner finalization and env lo…](https://github.com/microsoft/BuildXL/commit/65b06eb09df0c96bc75c4a53e2d9daf12aad385e); [Merged PR 988235: [DynamicGraph] Add a DirectGraph option for pips to…](https://github.com/microsoft/BuildXL/commit/835bfcd4b03da34f973fa0abe94ae3144f6fcba7); [Align Lab 3 refund threshold and simplify Lab 5 evaluation wording](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/pull/26) |
| PowerShell | 10 | 3 | 11 | 0 | 0 | [docs: Add CostOptima to the FinOps toolkit ecosystem page](https://github.com/microsoft/finops-toolkit/pull/2519); [chore: Add Roland as a repo-wide code owner](https://github.com/microsoft/finops-toolkit/pull/2518); [fix(lab28): update Identity Protection policy selection label](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/pull/278) |
| Identity | 4 | 1 | 4 | 0 | 0 | [Initialize Docs repository: https://github.com/MicrosoftDocs/entra-do…](https://github.com/MicrosoftDocs/entra-docs/commit/bbad98d6d0a8bc6e8e05cf891a1240bbea5eadfd); [Initialize Docs repository: https://github.com/MicrosoftDocs/entra-do…](https://github.com/MicrosoftDocs/entra-docs/commit/d8142a88178ba35b2a38f90017ae70229fac4ed3); [Retire obsolete PIM onboarding documentation (#15392)](https://github.com/MicrosoftDocs/entra-docs/commit/0c62abb1cca2b81cac1ec3128bd9ee4a31bf90bc) |
| Microsoft Graph | 3 | 8 | 23 | 0 | 0 | [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10149) |
| Windows | 1 | 1 | 1 | 0 | 0 | [Update template AGENTS.md for WinApp CLI 0.9.0](https://github.com/microsoft/WindowsAppSDK/pull/7080) |
| .NET | 0 | 5 | 10 | 0 | 0 |  |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [microsoft/BuildXL](https://github.com/microsoft/BuildXL) | [Security-related change: Merged PR 989150: Clean up credential scanner finalization and env lo…](https://github.com/microsoft/BuildXL/commit/65b06eb09df0c96bc75c4a53e2d9daf12aad385e) |
| 2 | [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [Release activity: com.azure+azure-sdk-template-three_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-three_1.0.0-beta.7232618) |
| 3 | [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [Release activity: azure-template-two_1.0.0b7230128](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template-two_1.0.0b7230128) |
| 4 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Release activity: Azure.ResourceManager.PureStorageBlock_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.PureStorageBlock_1.1.0) |
| 5 | [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [Release activity: @azure/arm-containerservice_25.10.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-containerservice_25.10.0-beta.1) |
| 6 | [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [Release activity: sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1) |
| 7 | [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | [Release activity: Update for azd release 1.42.0-beta.1-daily.7229049](https://github.com/Azure/homebrew-azd/commit/cce33a965d77c74f121e7fa0595b333bec99e69a) |
| 8 | [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | [Feature or capability signal: docs: Add CostOptima to the FinOps toolkit ecosystem page](https://github.com/microsoft/finops-toolkit/pull/2519) |

## Noise and Automation

- 69 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: microsoftgraph/msgraph-snippets-typescript, microsoft/kiota-python, microsoft/powerplatform-msg-samples, MicrosoftDocs/fabric-docs, Azure/azure-sdk-for-java.
- Noise mix: Dependency: 41, Docs: 19, Fix: 3, CI/Infra: 3, SDK: 2, Release: 1.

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
| Count batches | 4 |
| Detail batches | 2 |
| Repos counted | 119 |
| Repos enriched | 64 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 131 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 130 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 119 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 117 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 117 | docs, human-authored, product:Azure SDK, release, watchlist |
| [microsoft/BuildXL](https://github.com/microsoft/BuildXL) | 103 | human-authored, product:Microsoft Graph, samples, security, watchlist |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 100 | docs, human-authored, product:Azure AI, watchlist |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs, human-authored, watchlist |
| [microsoft/kiota-python](https://github.com/microsoft/kiota-python) | 95 | docs, human-authored, product:Azure SDK, product:Microsoft Graph, release-language, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 95 | docs, human-authored, watchlist |
| [MicrosoftLearning/SC-300-Identity-and-Access-Administrator](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator) | 91 | human-authored, product:PowerShell, training, watchlist |
| [MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio) | 86 | human-authored, product:Azure AI, training, watchlist |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 86 | human-authored, product:Azure SDK, release-language, samples, watchlist |
| [Azure-Samples/foundry-local-model-catalog](https://github.com/Azure-Samples/foundry-local-model-catalog) | 86 | human-authored, product:Azure AI, release-language, samples, watchlist |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 81 | docs, human-authored, product:PowerShell, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 131 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 130 | products: Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 119 | products: Azure SDK; orgs: Azure; keywords: deprecat, sdk |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 117 | products: Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 117 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: sdk |
| [microsoft/BuildXL](https://github.com/microsoft/BuildXL) | 103 | products: Microsoft Graph; keywords: graph |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 100 | products: Azure AI; orgs: MicrosoftDocs; keywords: agent |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs |
| [microsoft/kiota-python](https://github.com/microsoft/kiota-python) | 95 | products: Microsoft Graph, Azure SDK; keywords: graph, kiota, release, sdk |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 95 | orgs: MicrosoftDocs |
| [MicrosoftLearning/SC-300-Identity-and-Access-Administrator](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator) | 91 | products: PowerShell; orgs: MicrosoftLearning; keywords: powershell |
| [MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio) | 86 | products: Azure AI; orgs: MicrosoftLearning; keywords: agent, copilot |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 86 | products: Azure SDK; orgs: Azure; keywords: release, sdk |
| [Azure-Samples/foundry-local-model-catalog](https://github.com/Azure-Samples/foundry-local-model-catalog) | 86 | products: Azure AI; keywords: foundry |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 81 | products: PowerShell; keywords: powershell |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-sdk-template-three_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-three_1.0.0-beta.7232618) | `2026-12-30T22:51:27Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-sdk-template-two_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-two_1.0.0-beta.7232618) | `2026-12-30T22:51:12Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-sdk-template_1.2.1-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template_1.2.1-beta.7232618) | `2026-12-30T22:50:58Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-template-two_1.0.0b7230128](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template-two_1.0.0b7230128) | `2026-12-30T06:06:02Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.PureStorageBlock_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.PureStorageBlock_1.1.0) | `2026-12-30T06:04:54Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-template_1.0.0b7230128](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template_1.0.0b7230128) | `2026-12-30T05:46:29Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-sql_2.56.0-beta.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-sql_2.56.0-beta.1) | `2026-12-30T04:30:08Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-applicationinsights_1.2.0-beta.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-applicationinsights_1.2.0-beta.2) | `2026-12-30T04:09:21Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-containerservice_25.10.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-containerservice_25.10.0-beta.1) | `2026-12-30T00:01:25Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1) | `2026-12-29T23:52:32Z` |
| [microsoft/jaz](https://github.com/microsoft/jaz) | [v1.0.9](https://github.com/microsoft/jaz/releases/tag/v1.0.9) | `2026-12-29T23:22:22Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 5 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 3 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 46 |
| samples | 13 |
| training | 5 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| microsoft | 21 |
| Azure | 16 |
| MicrosoftDocs | 12 |
| MicrosoftLearning | 5 |
| dotnet | 5 |
| Azure-Samples | 3 |
| microsoftgraph | 2 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 131 | docs | 6 | 5 | `2026-12-30T07:01:32Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 130 | docs | 5 | 1 | `2026-12-30T02:50:52Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 119 | docs | 4 | 1 | `2026-12-30T22:21:56Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 117 | docs | 2 | 1 | `2026-12-30T17:54:49Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 117 | docs | 2 | 2 | `2026-12-30T16:39:30Z` |
| [microsoft/BuildXL](https://github.com/microsoft/BuildXL) | 103 | samples | 3 | 0 | `2026-12-30T21:05:16Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs | 33 | 0 | `2026-12-30T23:13:34Z` |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 100 | docs | 31 | 0 | `2026-12-30T23:24:56Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 95 | docs | 20 | 0 | `2026-12-30T23:07:37Z` |
| [microsoft/kiota-python](https://github.com/microsoft/kiota-python) | 95 | docs | 10 | 0 | `2026-12-30T19:54:43Z` |
| [MicrosoftLearning/SC-300-Identity-and-Access-Administrator](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator) | 91 | training | 16 | 0 | `2026-12-30T14:28:57Z` |
| [MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio) | 86 | training | 11 | 0 | `2026-12-30T22:16:36Z` |
| [Azure-Samples/foundry-local-model-catalog](https://github.com/Azure-Samples/foundry-local-model-catalog) | 86 | samples | 1 | 0 | `2026-12-30T06:45:10Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 86 | samples | 1 | 0 | `2026-12-29T23:37:25Z` |
| [MicrosoftDocs/Advertising](https://github.com/MicrosoftDocs/Advertising) | 81 | docs | 6 | 0 | `2026-12-30T21:55:39Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 81 | docs | 6 | 0 | `2026-12-30T19:09:23Z` |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 80 | docs | 5 | 0 | `2026-12-30T23:39:13Z` |
| [MicrosoftLearning/trainer-demo-deploy](https://github.com/MicrosoftLearning/trainer-demo-deploy) | 80 | training | 5 | 0 | `2026-12-29T19:50:05Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 79 | docs | 4 | 0 | `2026-12-30T23:48:12Z` |
| [MicrosoftDocs/azure-docs-sdk-node](https://github.com/MicrosoftDocs/azure-docs-sdk-node) | 79 | docs | 4 | 0 | `2026-12-30T23:05:35Z` |

## Repository Details

### MicrosoftDocs/azure-docs (33 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/3431821ec2f12d86622c3b81c4bfc4fd14cf8e56) - `2026-12-30T23:13:34Z` - Learn Build Service GitHub App
- [Merge pull request #323985 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/2e83024cbf229d1ef7464da9a8f644ba121215df) - `2026-12-30T23:10:02Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323981 from EldertGrootenboer/docs/partitioned-dn…](https://github.com/MicrosoftDocs/azure-docs/commit/64bb3eaf31a309f220b9a43b5570720c8722818f) - `2026-12-30T21:34:17Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Apply suggestion from @learn-build-service-prod-10[bot]](https://github.com/MicrosoftDocs/azure-docs/commit/0eb5328b83d3e223659bbe1f3c289763375ad8cd) - `2026-12-30T20:57:25Z` - Eldert Grootenboer (@EldertGrootenboer)
- [Apply suggestion from @learn-build-service-prod-10[bot]](https://github.com/MicrosoftDocs/azure-docs/commit/ec88a313d67b1501a751fadd2255e89c1750c1d3) - `2026-12-30T20:56:37Z` - Eldert Grootenboer (@EldertGrootenboer)

### MicrosoftDocs/learn (31 commit(s), signal 100)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/774f0b4b050b632eded7d0fb9054b83c3720836a) - `2026-12-30T23:24:56Z` - Learn Build Service GitHub App
- [Merge pull request #57239 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/bfe8bc9ca8704bbe2026a84054eb5d5bc4f5bd85) - `2026-12-30T23:09:55Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [SE Bug 201567: [20261215] Design multi-agent memory architectures wit…](https://github.com/MicrosoftDocs/learn/commit/b11e77bc548daa11bd0df1a0a2135644ecadcee3) - `2026-12-30T20:44:50Z` - Peter De Tender (@petender)
- [Fix SE Bug 201604: refresh Learn guidance (#57234)](https://github.com/MicrosoftDocs/learn/commit/88fbb7c8ad9e7e17791b188e312ec8680f314d30) - `2026-12-30T20:13:09Z` - Peter De Tender (@petender)
- [Merge pull request #57236 from petender/se-bug/201638](https://github.com/MicrosoftDocs/learn/commit/214d8812019249b70d40b24c5f775bf58241dfc0) - `2026-12-30T20:09:51Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### microsoft/onnxruntime (31 commit(s), signal 65)

Tags: `human-authored, samples`

- [[WebGPU] Fix MatMulNBitsSmallM shader cache collision and validate ni…](https://github.com/microsoft/onnxruntime/commit/5a26e105e112f54dfaaa0be76336d997f6cf9dd4) - `2026-12-30T23:21:26Z` - Edward Chen (@edgchen1) - PR: [[WebGPU] Fix MatMulNBitsSmallM shader key collision and enable shader cache validation in nightly check](https://github.com/microsoft/onnxruntime/pull/35103)
- [[CUDA] Deferred state updates for GatedDeltaNetMixer (#34854)](https://github.com/microsoft/onnxruntime/commit/f81d9312726c5249ef1d09c34304a285381eb356) - `2026-12-30T23:10:14Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA] Deferred state updates for GatedDeltaNetMixer](https://github.com/microsoft/onnxruntime/pull/34854)
- [[CUDA] Quantize each token once for NVFP4 MoE prompts (#34846)](https://github.com/microsoft/onnxruntime/commit/f91b6482e3dc0e493d77fdd0f1ad95a3ce99bbb4) - `2026-12-30T21:57:25Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA] Quantize each token once for NVFP4 MoE prompts](https://github.com/microsoft/onnxruntime/pull/34846)
- [[CUDA] MatMulNBits: one kernel for the W8A8 prompt route on SM 12.x (…](https://github.com/microsoft/onnxruntime/commit/996bfb1355d6f17349a2b93b621fc7ad6a62aa20) - `2026-12-30T21:55:49Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA] MatMulNBits: one kernel for the W8A8 prompt route on SM 12.x](https://github.com/microsoft/onnxruntime/pull/34851)
- [[CUDA] QMoE: fix the workspace of the NVFP4 tactic profiler and the e…](https://github.com/microsoft/onnxruntime/commit/f5b24021f7c11abbd6c2f23fbf2b97b3fdbbf003) - `2026-12-30T21:54:08Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA] QMoE: fix the workspace of the NVFP4 tactic profiler and the expert counter of the fused FP8 route](https://github.com/microsoft/onnxruntime/pull/34844)

### MicrosoftDocs/fabric-docs (20 commit(s), signal 95)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3651 from MicrosoftDocs/main639342688406848333syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/0dc75588df0ae53357e128042b5795efeae8a11f) - `2026-12-30T23:07:37Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3651)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/fe7be5d4ef177428aee134f30927f8eb3ef01d9f) - `2026-12-30T23:07:17Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3651)
- [Merge pull request #18012 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/957663efde186b5a7ac18244314efa71f92e9fcf) - `2026-12-30T23:03:54Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3651)
- [Merge pull request #17909 from shivammcst/docs/paginated-oap-custom-c…](https://github.com/MicrosoftDocs/fabric-docs/commit/e06aa4e0cff62011bf05b64f153ea2038b593794) - `2026-12-30T21:21:02Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3651)
- [Merge pull request #3650 from MicrosoftDocs/main639342509254022532syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/da086dff1de8a09dcee95ada8be4e6ffb84f2b35) - `2026-12-30T18:09:01Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3650)

### dotnet/runtime (18 commit(s), signal 58)

Tags: `docs, human-authored`

- [Fail at startup when crossgen2 or ILC loads a mismatched JIT (#140087)](https://github.com/dotnet/runtime/commit/a9be5af1236bc6a38625da6b874a910c638d9da4) - `2026-12-30T23:50:33Z` - Larry Ewing (@lewing) - PR: [Fail at startup when crossgen2 or ILC loads a mismatched JIT](https://github.com/dotnet/runtime/pull/140087)
- [[browser] Match JS interop types by name, not prefix (#139962)](https://github.com/dotnet/runtime/commit/9835d335c987e335f31e3c6f12a4be79781b64c7) - `2026-12-30T18:25:44Z` - Marc Zwart (@ArcadeMode) - PR: [[browser] Match JS interop types by name, not prefix](https://github.com/dotnet/runtime/pull/139962)
- [Enroll System.Runtime.InteropServices.JavaScript in unsafe-v2 (#140053)](https://github.com/dotnet/runtime/commit/bee7b295c37101c65aaf0e839a1faa0b15277730) - `2026-12-30T18:21:45Z` - Egor Bogatov (@EgorBo) - PR: [Enroll System.Runtime.InteropServices.JavaScript in unsafe-v2](https://github.com/dotnet/runtime/pull/140053)
- [Skip UnknownHeaders_Success(1000) on HTTP.sys due to MaxHeadersCount …](https://github.com/dotnet/runtime/commit/26d010cf97be9b39400a705c45cb8359da1c3989) - `2026-12-30T17:09:44Z` - Larry Ewing (@lewing) - PR: [Skip UnknownHeaders_Success(1000) on HTTP.sys due to MaxHeadersCount limit](https://github.com/dotnet/runtime/pull/140041)
- [[browser] Run Browser trimming tests on CoreCLR in runtime-linker-tes…](https://github.com/dotnet/runtime/commit/ae010938842a91ed4496ccbf6a690a93393a8034) - `2026-12-30T15:49:19Z` - Pavel Savara (@pavelsavara) - PR: [[browser] Run Browser trimming tests on CoreCLR in runtime-linker-tests](https://github.com/dotnet/runtime/pull/139734)

### MicrosoftLearning/SC-300-Identity-and-Access-Administrator (16 commit(s), signal 91)

Tags: `human-authored, product:PowerShell, training, watchlist`

- [Merge pull request #278 from v-absamim/fix/lab28-updates-20261106](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/commit/3470effe37c31c3b3e66faacb62de91a11c282e6) - `2026-12-30T14:28:57Z` - Hassan Rasheed (@hrasheed-msft) - PR: [fix(lab28): update Identity Protection policy selection label](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/pull/278)
- [Merge pull request #277 from v-absamim/fix/lab26-updates-20261106](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/commit/e831b5657e03acfc20a30083201a1378f30959c0) - `2026-12-30T14:28:43Z` - Hassan Rasheed (@hrasheed-msft) - PR: [fix(lab26): refresh PIM activation guidance and screenshot](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/pull/277)
- [Merge pull request #276 from v-absamim/fix/lab23-updates-20261106](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/commit/e6b03d94ae8926e894990d4daabb7d62c425532f) - `2026-12-30T14:28:29Z` - Hassan Rasheed (@hrasheed-msft) - PR: [fix(lab23): update terms-of-use policy labels and formatting](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/pull/276)
- [Merge pull request #275 from v-absamim/fix/lab22-updates-20261106](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/commit/4e8e5bf3ae2a1116bf615c5c543968fc7a6c6f93) - `2026-12-30T14:28:11Z` - Hassan Rasheed (@hrasheed-msft) - PR: [docs(lab22): clarify catalog name and description input values](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/pull/275)
- [Merge pull request #274 from v-absamim/fix/lab19-updates-20261106](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/commit/a81c2776bcce3a8c425e609cb470e6019d0c963e) - `2026-12-30T14:27:05Z` - Hassan Rasheed (@hrasheed-msft) - PR: [fix(lab19): clarify app registration values and refresh screenshot](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/pull/274)

### MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio (11 commit(s), signal 86)

Tags: `human-authored, product:Azure AI, training, watchlist`

- [Merge pull request #26 from MicrosoftLearning/fix/lab-3-threshold-lab…](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/commit/6609070da8e6b322b4b618bafc2b104244891a01) - `2026-12-30T22:16:36Z` - Bre'Ana at MSFT (@b-deen) - PR: [Align Lab 3 refund threshold and simplify Lab 5 evaluation wording](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/pull/26)
- [Refine evaluation description in exercise-1-evaluate.md](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/commit/11f9891082b08039a8f24b75d9ff97da0843dec0) - `2026-12-30T22:15:56Z` - Bre'Ana at MSFT (@b-deen) - PR: [Align Lab 3 refund threshold and simplify Lab 5 evaluation wording](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/pull/26)
- [Simplify Lab 5 evaluation intro and credits note](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/commit/d7302a56ea9f5b58fc7267c390b86a5252ab4069) - `2026-12-30T22:07:03Z` - Bre'Ana at MSFT (@b-deen) - PR: [Align Lab 3 refund threshold and simplify Lab 5 evaluation wording](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/pull/26)
- [Align Lab 3 refund approval threshold with Lab 2 ($100)](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/commit/b373cd5647e591629295edd1470d019f347c8fd6) - `2026-12-30T22:05:45Z` - Bre'Ana at MSFT (@b-deen) - PR: [Align Lab 3 refund threshold and simplify Lab 5 evaluation wording](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/pull/26)
- [Merge pull request #24 from Desiderio25/ab-620t00-clarify-prerequisit…](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/commit/185272cbc4886ec5e7b46953936425960602eb5b) - `2026-12-30T18:30:23Z` - Bre'Ana at MSFT (@b-deen) - PR: [Clarify prerequisite knowledge and lab setup guidance](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio/pull/24)

### microsoft/kiota-python (10 commit(s), signal 95)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #989 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-python/commit/e72ceac7cbcdbf0c2be467bb053d52e2a33ab3f9) - `2026-12-30T19:54:43Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-python/pull/989)
- [Merge pull request #988 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-python/commit/5a89574da00fadf07a115ad291ed4eafa14441db) - `2026-12-30T19:54:27Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-python/pull/988)
- [Merge pull request #967 from microsoft/dependabot/pip/packages/abstra…](https://github.com/microsoft/kiota-python/commit/8f9bee0133f9bea4cad8271193ccffb484ab440f) - `2026-12-30T19:54:04Z` - Vincent Biret (@baywet) - PR: [chore(deps-dev): update mypy requirement from <3.0.0,>=2.4.1 to >=2.5.0,<3.0.0 in /packages/abstractions](https://github.com/microsoft/kiota-python/pull/967)
- [Merge pull request #972 from microsoft/dependabot/pip/packages/serial…](https://github.com/microsoft/kiota-python/commit/ae26f08a7bba22bdddb718ee8d82e318dddb7db9) - `2026-12-30T19:53:48Z` - Vincent Biret (@baywet) - PR: [chore(deps-dev): update mypy requirement from <3.0.0,>=2.4.1 to >=2.5.0,<3.0.0 in /packages/serialization/json](https://github.com/microsoft/kiota-python/pull/972)
- [Merge pull request #968 from microsoft/dependabot/pip/packages/authen…](https://github.com/microsoft/kiota-python/commit/ef3bcf7aaccb1999e4e346e7203f965423c52278) - `2026-12-30T19:53:22Z` - Vincent Biret (@baywet) - PR: [chore(deps-dev): update mypy requirement from <3.0.0,>=2.4.1 to >=2.5.0,<3.0.0 in /packages/authentication/azure](https://github.com/microsoft/kiota-python/pull/968)

### microsoft/powerplatform-msg-samples (9 commit(s), signal 24)

Tags: `bot-only, dependency-noise, product:Azure SDK, samples, watchlist`

- [Bump github/codeql-action/analyze from 3.39.6 to 4.39.6 (#21)](https://github.com/microsoft/powerplatform-msg-samples/commit/f4320f2d622a64026c0276b54088324f8b4b0c02) - `2026-12-30T16:04:45Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/codeql-action/analyze from 3.39.6 to 4.39.6](https://github.com/microsoft/powerplatform-msg-samples/pull/21)
- [Update azure-identity requirement from >=1.15 to >=1.27.1 in /getting…](https://github.com/microsoft/powerplatform-msg-samples/commit/3e69a8a377afd2fcdb706b8fe787151ac3420515) - `2026-12-30T15:57:25Z` - dependabot[bot] (@dependabot[bot]) - PR: [Update azure-identity requirement from >=1.15 to >=1.27.1 in /getting-started/power-platform-api/python-sdk](https://github.com/microsoft/powerplatform-msg-samples/pull/18)
- [Bump DavidAnson/markdownlint-cli2-action from 19.1.0 to 25.1.0 (#24)](https://github.com/microsoft/powerplatform-msg-samples/commit/1246057a668dd71bfa9df95f9010298a129e83bf) - `2026-12-30T15:56:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump DavidAnson/markdownlint-cli2-action from 19.1.0 to 25.1.0](https://github.com/microsoft/powerplatform-msg-samples/pull/24)
- [Bump actions/setup-python from 5.6.0 to 7.1.0 (#22)](https://github.com/microsoft/powerplatform-msg-samples/commit/3a28534747b3a7cab352d9b9d975c4e34b5cc79c) - `2026-12-30T15:55:49Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-python from 5.6.0 to 7.1.0](https://github.com/microsoft/powerplatform-msg-samples/pull/22)
- [Bump actions/setup-dotnet from 4.3.1 to 6.1.0 (#23)](https://github.com/microsoft/powerplatform-msg-samples/commit/11a4c39a09dfb2e045d0dabe1a26bf26859e2b2d) - `2026-12-30T15:55:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-dotnet from 4.3.1 to 6.1.0](https://github.com/microsoft/powerplatform-msg-samples/pull/23)

### microsoftgraph/msgraph-snippets-typescript (8 commit(s), signal 23)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #472 from microsoftgraph/dependabot/npm_and_yarn/e…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/91b65dd846f87b270c1507d986436a720c21af8f) - `2026-12-30T21:23:25Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump eslint from 10.16.0 to 10.17.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/472)
- [Merge pull request #471 from microsoftgraph/dependabot/npm_and_yarn/t…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/e7bc7792e8bccbf8c492acb5e8cad738691cfc89) - `2026-12-30T21:23:15Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump @types/node from 26.6.11 to 26.6.12](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/471)
- [Merge pull request #469 from microsoftgraph/dependabot/npm_and_yarn/t…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/376154151475fec8ea0aacaa62c9d678c4342a4a) - `2026-12-30T21:22:51Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump typescript-eslint from 8.76.0 to 8.77.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/469)
- [Bump eslint from 10.16.0 to 10.17.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/549eec59c8f096cd4a13f0f7b0f814fa3907ec18) - `2026-12-30T21:22:49Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump eslint from 10.16.0 to 10.17.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/472)
- [Bump @types/node from 26.6.11 to 26.6.12](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/904123aa6e77c8f9defec60626d24a4ac3ceeb6d) - `2026-12-30T21:22:41Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump @types/node from 26.6.11 to 26.6.12](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/471)

### MicrosoftDocs/Advertising (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/806f1669b056a994215c2c4e303d6d59962adaff) - `2026-12-30T21:55:39Z` - Learn Build Service GitHub App
- [Fix hlp_BAE_CONC_Countries (#854)](https://github.com/MicrosoftDocs/Advertising/commit/ad05ec5112de40903c92d239b8347b9774e58c69) - `2026-12-30T21:54:46Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/0b830c394a9e611a0822f0abf6756c80f8560d90) - `2026-12-30T21:36:54Z` - Learn Build Service GitHub App
- [FIrst publish of MAE files to public repo (#853)](https://github.com/MicrosoftDocs/Advertising/commit/fa5c605ef2ec335becc2418a68d869969211eefc) - `2026-12-30T21:36:00Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/98a4cdf10c49d636b186f46f2578aff0594d17a9) - `2026-12-29T20:27:22Z` - Learn Build Service GitHub App

### microsoft/finops-toolkit (6 commit(s), signal 81)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [chore(open-data): 🌐 Update commitment discount eligibility (28 Decemb…](https://github.com/microsoft/finops-toolkit/commit/860ace7d2a32d32a8164e8a19bd4626d1ff2592b) - `2026-12-30T19:09:23Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [chore(open-data): 🌐 Update commitment discount eligibility (28 December 2026)](https://github.com/microsoft/finops-toolkit/pull/2520)
- [docs: Add CostOptima to the FinOps toolkit ecosystem page (#2519)](https://github.com/microsoft/finops-toolkit/commit/dcca66dd233736307244065e55e7ac03e59b04a0) - `2026-12-30T19:08:55Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [docs: Add CostOptima to the FinOps toolkit ecosystem page](https://github.com/microsoft/finops-toolkit/pull/2519)
- [fix(hubs): Remove x_SkuOrderName from existing Prices schemas (#2508)](https://github.com/microsoft/finops-toolkit/commit/60ed313a598a5383e7d66318ce27bdabd9ec58b1) - `2026-12-30T08:59:46Z` - Michael Flanakin (@flanakin) - PR: [fix(hubs): Remove x_SkuOrderName from existing Prices schemas](https://github.com/microsoft/finops-toolkit/pull/2508)
- [chore: Add Roland as a repo-wide code owner (#2518)](https://github.com/microsoft/finops-toolkit/commit/45dafc4659f14df83a48870f8b8aa129a312c3eb) - `2026-12-30T08:39:41Z` - Michael Flanakin (@flanakin) - PR: [chore: Add Roland as a repo-wide code owner](https://github.com/microsoft/finops-toolkit/pull/2518)
- [chore(deps): Bump actions/create-github-app-token from 3.4.0 to 3.5.0…](https://github.com/microsoft/finops-toolkit/commit/c0eb1781d84c9da4a405236a2a1cdfa430fe0668) - `2026-12-30T00:40:44Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): Bump actions/create-github-app-token from 3.4.0 to 3.5.0 in the github-actions group](https://github.com/microsoft/finops-toolkit/pull/2514)

### Azure/azure-sdk-for-java (6 commit(s), signal 131)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [com.azure+azure-sdk-template-three_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-three_1.0.0-beta.7232618) - `2026-12-30T22:51:27Z`
- Release: [com.azure+azure-sdk-template-two_1.0.0-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template-two_1.0.0-beta.7232618) - `2026-12-30T22:51:12Z`
- Release: [com.azure+azure-sdk-template_1.2.1-beta.7232618](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template_1.2.1-beta.7232618) - `2026-12-30T22:50:58Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-sql_2.56.0-beta.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-sql_2.56.0-beta.1) - `2026-12-30T04:30:08Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-applicationinsights_1.2.0-beta.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-applicationinsights_1.2.0-beta.2) - `2026-12-30T04:09:21Z`
- [Upgrade external dependencies to align with Spring Boot 4.2.1 (#51841)](https://github.com/Azure/azure-sdk-for-java/commit/e0989fbe440e2a76e90c4f88d144fd2099ae282f) - `2026-12-30T07:01:32Z` - Moary Chen (@moarychan) - PR: [External dependencies upgrade - Spring Boot 4.2.1 and Spring Cloud 2026.0.1](https://github.com/Azure/azure-sdk-for-java/pull/51841)
- [Increment package versions for sql releases (#51858)](https://github.com/Azure/azure-sdk-for-java/commit/86e231d63c429acffc92b75bd13995b1c64ba7f0) - `2026-12-30T05:22:11Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for sql releases](https://github.com/Azure/azure-sdk-for-java/pull/51858)
- [Increment package versions for applicationinsights releases (#51857)](https://github.com/Azure/azure-sdk-for-java/commit/3037d05fdf54d99395f2ff353591e70760b2ef1f) - `2026-12-30T05:02:37Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for applicationinsights releases](https://github.com/Azure/azure-sdk-for-java/pull/51857)
- [[skip ci] [Automation] Generate SDK based on TypeSpec 0.50.0 (#51851)](https://github.com/Azure/azure-sdk-for-java/commit/bfe609ab86c7cffa2c6bebdc83db26845b9561dc) - `2026-12-30T02:51:14Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] [Automation] Generate SDK based on TypeSpec 0.50.0](https://github.com/Azure/azure-sdk-for-java/pull/51851)
- [Fix SQL SDK release date (#51847)](https://github.com/Azure/azure-sdk-for-java/commit/b3ec3dff5f59bc5461cc6338fb3bc26a08907177) - `2026-12-30T02:48:46Z` - Weidong Xu (@weidongxu-microsoft) - PR: [Fix SQL SDK release date](https://github.com/Azure/azure-sdk-for-java/pull/51847)

### MicrosoftDocs/azure-docs-sdk-java (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/43328264df4db9ee4b837502df3881fb673652ed) - `2026-12-30T23:39:13Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/a482e9a7191290193561279e5339a9cc0dd0fc50) - `2026-12-30T04:58:46Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/a2b3aa2c28eb9572e4159aa5469ea5cc610df058) - `2026-12-30T04:38:38Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/eafbf5fdac3b4a567488fc6f92c23b568d945601) - `2026-12-30T01:52:40Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/c16ffcd4eaf8efa510564ec340e0d6ce1f414878) - `2026-12-29T23:41:40Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-net (5 commit(s), signal 130)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [Azure.ResourceManager.PureStorageBlock_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.PureStorageBlock_1.1.0) - `2026-12-30T06:04:54Z`
- [[SignalR] Validate connection id format in upstream request validatio…](https://github.com/Azure/azure-sdk-for-net/commit/e074691ebe0e77af5694f19af49ae626dd7d5358) - `2026-12-30T02:50:52Z` - yzt (@Y-Sindo) - PR: [[SignalR] Validate connection id format in upstream request validation](https://github.com/Azure/azure-sdk-for-net/pull/65910)
- [Regenerate repository SDK with TypeSpec build 20261217.1 [skip ci] (#…](https://github.com/Azure/azure-sdk-for-net/commit/d64bd0a12e849de1af5dd272d5dfeee944f499de) - `2026-12-30T02:17:22Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update azure-typespec/http-client-csharp-provisioning version to prerelease 1.0.0-alpha.20261217.1](https://github.com/Azure/azure-sdk-for-net/pull/65753)
- [Bump semver in /eng/packages/http-client-csharp-provisioning (#65703)](https://github.com/Azure/azure-sdk-for-net/commit/bef7d2be8104d95c59a342b22b5af4e1f0e68c6f) - `2026-12-30T02:16:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump semver from 7.8.5 to 7.8.6 in /eng/packages/http-client-csharp-provisioning](https://github.com/Azure/azure-sdk-for-net/pull/65703)
- [Bump semver in /eng/packages/http-server-csharp-aspnet (#65702)](https://github.com/Azure/azure-sdk-for-net/commit/2e2dba016b476f2e21c3f78cdf6073eca186eaa3) - `2026-12-30T02:15:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump semver from 7.7.4 to 7.8.6 in /eng/packages/http-server-csharp-aspnet](https://github.com/Azure/azure-sdk-for-net/pull/65702)
- [Increment package version after release of Azure.ResourceManager.Netw…](https://github.com/Azure/azure-sdk-for-net/commit/0411db66953e1e92acc7990b173e30374609ab89) - `2026-12-29T19:27:21Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for network releases](https://github.com/Azure/azure-sdk-for-net/pull/65914)

### MicrosoftLearning/trainer-demo-deploy (5 commit(s), signal 80)

Tags: `human-authored, training, watchlist`

- [Merge pull request #183 from MicrosoftLearning/pdt-dependabot-fixes](https://github.com/MicrosoftLearning/trainer-demo-deploy/commit/792f4c65d91c9b6cdf58f32d11b4346368a59274) - `2026-12-29T19:50:05Z` - Peter De Tender (@petender) - PR: [fix: resolve remaining Dependabot parser and cache alerts](https://github.com/MicrosoftLearning/trainer-demo-deploy/pull/183)
- [chore: ignore DOM workspace installation artifacts](https://github.com/MicrosoftLearning/trainer-demo-deploy/commit/7e0e57a590bf830eeecb607501a6fdad846f1d5b) - `2026-12-29T19:49:11Z` - Peter De Tender (@petender) - PR: [fix: resolve remaining Dependabot parser and cache alerts](https://github.com/MicrosoftLearning/trainer-demo-deploy/pull/183)
- [fix: resolve remaining Dependabot parser and cache alerts](https://github.com/MicrosoftLearning/trainer-demo-deploy/commit/682262d708a981078cf32f336259745c61b98ce1) - `2026-12-29T19:48:32Z` - Peter De Tender (@petender) - PR: [fix: resolve remaining Dependabot parser and cache alerts](https://github.com/MicrosoftLearning/trainer-demo-deploy/pull/183)
- [feat: refresh gallery GitHub stars weekly](https://github.com/MicrosoftLearning/trainer-demo-deploy/commit/8d898df2eadda63c74f4dfa938c2684b97d3bbbf) - `2026-12-29T19:07:56Z` - Peter De Tender (@petender)
- [Merge PR114 GitHub stars feature for current-main integration](https://github.com/MicrosoftLearning/trainer-demo-deploy/commit/1bb24e9f9658b24fc7546882419f906f42e0dc57) - `2026-12-29T18:58:47Z` - Peter De Tender (@petender) - PR: [Add GitHub stars to catalog cards](https://github.com/MicrosoftLearning/trainer-demo-deploy/pull/114)

### MicrosoftDocs/azure-docs-sdk-dotnet (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/cb9f98b8339d68db9edf332bfcbd3ee31e8fdd4b) - `2026-12-30T23:48:12Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/d6aad03cae780b9d804438e99f0df1e9a3a4304e) - `2026-12-30T06:15:59Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/acf0eef7064f61e86ea40be20a641ca0afb79140) - `2026-12-30T02:21:57Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/37548486adad3bf6498efb79e9f5c18cc129ae19) - `2026-12-29T23:50:27Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-node (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/bcce2f0b564dd9fa3c724ef93277a16acead348a) - `2026-12-30T23:05:35Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/924e1d6ab7cde0aa5634f1c88243e19e25060dbb) - `2026-12-30T01:43:24Z` - docsreference@microsoft.com
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/e891d7e5c6dafcb03f3673164c79806a5096ed14) - `2026-12-30T00:16:09Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/abfd83e8ba6c9e46daf32bb988c11995e345c779) - `2026-12-29T23:06:49Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-python (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/18a98a6cac42ac646acf079f92ef067924238197) - `2026-12-30T23:05:10Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/f17e09e7a3860b3bffdf6af71a152e6cc02c47d1) - `2026-12-30T06:03:41Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/28dd7711351b58fbbd683920188708d3350f14f5) - `2026-12-30T03:52:52Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/738f923434d7d7866c9b20fda1eca1d9603b9a66) - `2026-12-29T23:08:05Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-go (4 commit(s), signal 119)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/containerservice/armcontainerservice/v10.1.0-beta.1) - `2026-12-29T23:52:32Z`
- [[App Configuration] Add nil check for response SyncToken (#28267)](https://github.com/Azure/azure-sdk-for-go/commit/110ecd311563634c928b3791895a6f39291d2de5) - `2026-12-30T22:21:56Z` - linglingye001 (@linglingye001) - PR: [[App Configuration] Add nil check for response SyncToken](https://github.com/Azure/azure-sdk-for-go/pull/28267)
- [[App Configuration] Fix nil keyfilter/labelfilter returned by BeginCr…](https://github.com/Azure/azure-sdk-for-go/commit/b714dc152ccaa80860ae4d933a263ec9d74788ca) - `2026-12-30T22:00:37Z` - linglingye001 (@linglingye001) - PR: [[App Configuration] Fix nil keyfilter/labelfilter returned by BeginCreateSnapshot](https://github.com/Azure/azure-sdk-for-go/pull/28242)
- [remove deprecated package `armsaas` (#28322)](https://github.com/Azure/azure-sdk-for-go/commit/b75f01d013bb045a8e19cc24b5d709a1c4a9ee74) - `2026-12-30T02:48:33Z` - ZiWei Chen (@kazrael2119) - PR: [remove deprecated package `armsaas`](https://github.com/Azure/azure-sdk-for-go/pull/28322)
- [[AutoPR sdk-resourcemanager/containerservice/armcontainerservice]-gen…](https://github.com/Azure/azure-sdk-for-go/commit/6113d1f80c291db0639cd25a473e89164236a8b4) - `2026-12-29T23:19:49Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/containerservice/armcontainerservice]-generated-from-SDK Generation - Go-7226336](https://github.com/Azure/azure-sdk-for-go/pull/28314)

### MicrosoftDocs/entra-docs (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Initialize Docs repository: https://github.com/MicrosoftDocs/entra-do…](https://github.com/MicrosoftDocs/entra-docs/commit/bbad98d6d0a8bc6e8e05cf891a1240bbea5eadfd) - `2026-12-30T22:02:47Z` - huypub (@huypub)
- [Initialize Docs repository: https://github.com/MicrosoftDocs/entra-do…](https://github.com/MicrosoftDocs/entra-docs/commit/d8142a88178ba35b2a38f90017ae70229fac4ed3) - `2026-12-30T22:02:15Z` - huypub (@huypub)
- [Merge pull request #15407 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/f2abd6066048433ad1957290cb166bc71216f34c) - `2026-12-30T08:39:47Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Retire obsolete PIM onboarding documentation (#15392)](https://github.com/MicrosoftDocs/entra-docs/commit/0c62abb1cca2b81cac1ec3128bd9ee4a31bf90bc) - `2026-12-29T23:37:18Z` - Ilya Lushnikov (@ilyalushnikov)

### MicrosoftDocs/azure-stack-docs (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #4625 from MicrosoftDocs/main639341822215107230syn…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/c421e48a38d7c25889b7ca8b27d8e3afaace118e) - `2026-12-29T23:03:57Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4625)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-st…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/ec22e525eccca2f4023f94285f8bf018a7c6d70a) - `2026-12-29T23:03:38Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4625)
- [Merge pull request #22225 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-stack-docs/commit/d84fa27b18c82f51b718829fb12945df0cd7d573) - `2026-12-29T23:02:11Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4625)
- [Merge pull request #22213 from ManikaDhiman/md-aldo-hotfixes](https://github.com/MicrosoftDocs/azure-stack-docs/commit/1f8b24517e411b1be7afbc1409160214a21be178) - `2026-12-29T19:16:25Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4625)

### MicrosoftLearning/ai-apps (3 commit(s), signal 78)

Tags: `human-authored, product:Azure AI, training, watchlist`

- [Update system prompt](https://github.com/MicrosoftLearning/ai-apps/commit/fb302a819e5b8292c687f25ac1bca295a13d9d79) - `2026-12-30T22:01:36Z` - GraemeMalcolm (@GraemeMalcolm)
- [Added Code-Aid-JS](https://github.com/MicrosoftLearning/ai-apps/commit/455ca5ace6a36451e72bf7b923a37ced34527e6a) - `2026-12-30T20:29:46Z` - GraemeMalcolm (@GraemeMalcolm)
- [Updated Ask Anton for broader device support](https://github.com/MicrosoftLearning/ai-apps/commit/5a4cda89b65ebdb8d015daf2a5f24020ef00b6a2) - `2026-12-30T18:20:33Z` - GraemeMalcolm (@GraemeMalcolm)

### microsoft/BuildXL (3 commit(s), signal 103)

Tags: `human-authored, product:Microsoft Graph, samples, security, watchlist`

- [Merged PR 988920: [EBPF] Reapply sleepable exec arg capture and relax…](https://github.com/microsoft/BuildXL/commit/d995af4d04de43e941149ca18444a81a07747b03) - `2026-12-30T21:05:16Z` - Serge Mera (@smera)
- [Merged PR 989150: Clean up credential scanner finalization and env lo…](https://github.com/microsoft/BuildXL/commit/65b06eb09df0c96bc75c4a53e2d9daf12aad385e) - `2026-12-30T18:33:18Z` - Serge Mera (@smera)
- [Merged PR 988235: [DynamicGraph] Add a DirectGraph option for pips to…](https://github.com/microsoft/BuildXL/commit/835bfcd4b03da34f973fa0abe94ae3144f6fcba7) - `2026-12-30T01:08:29Z` - Serge Mera (@smera)

### Azure/terraform-ai-gateway-landing-zone (3 commit(s), signal 78)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #23 from Azure/feat-aifinops](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/2654477453c96b2db40095ce48e628ca4926ab2c) - `2026-12-30T15:58:29Z` - nadeemis (@nadeemis) - PR: [AI FinOps usage detail, and streams pass through by default](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/23)
- [feat(access-contract)!: let streams through by default, usage_events_…](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/3213d7fa3d6db1610299ff67ef76d4921a534895) - `2026-12-30T08:23:23Z` - Nadeem Ishqair (@nadeemis) - PR: [AI FinOps usage detail, and streams pass through by default](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/23)
- [fix(llm-backend-onboarding): let streamed Responses API answers pass …](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/e75488364f933183843655e69c54a89b91dbb350) - `2026-12-30T08:23:23Z` - Nadeem Ishqair (@nadeemis) - PR: [AI FinOps usage detail, and streams pass through by default](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/23)

### microsoftgraph/microsoft-graph-docs-contrib (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Microsoft Graph, watchlist`

- [Merge pull request #10149 from microsoftgraph/main639341881086964162s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/79d86eb17cf882c136cee0c7c3152b58f222aa93) - `2026-12-30T00:42:16Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10149)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/f4c87147e225393a4d7feeaed828be18009e3084) - `2026-12-30T00:41:44Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10149)
- [Merge pull request #30167 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/0522988b5cb5e7cdc9178baeb2f3690b47b34c57) - `2026-12-30T00:35:18Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10149)

### MicrosoftDocs/azure-docs-sdk-cpp (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/cd81a5aa004cf7f3fbcda887d1bed1c330f0225c) - `2026-12-30T23:19:34Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/b7e95830c5542ba319710f5f1bc17b1a09872b30) - `2026-12-29T23:17:50Z` - azure-sdk (@azure-sdk)

### Azure/data-api-builder (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Bump dotnet-sdk from 10.0.403 to 10.0.404 (#3929)](https://github.com/Azure/data-api-builder/commit/103798d063b07e8f1896611e167d0dc367927025) - `2026-12-30T22:47:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump dotnet-sdk from 10.0.403 to 10.0.404](https://github.com/Azure/data-api-builder/pull/3929)
- [Honor field-level authorization in REST replacement writes (#3963)](https://github.com/Azure/data-api-builder/commit/8c22b0dd487423a53b4a2976991713c376e7b01e) - `2026-12-29T23:58:03Z` - Aniruddh Munde (@Aniruddh25) - PR: [Honor field-level authorization in REST replacement writes](https://github.com/Azure/data-api-builder/pull/3963)

### microsoft/kiota-serialization-multipart-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #171 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-serialization-multipart-go/commit/07baa251056ad72648317b4e72f16af719f1c399) - `2026-12-30T19:47:36Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-serialization-multipart-go/pull/171)
- [Merge pull request #170 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-multipart-go/commit/7e71718556f220b242db7f725f3556a5bef08c83) - `2026-12-30T19:47:23Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-serialization-multipart-go/pull/170)

### microsoft/kiota-ruby (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #258 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-ruby/commit/3e196c9d6aa3e80199bbff356a245c8d2e78160c) - `2026-12-30T19:47:10Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-ruby/pull/258)
- [Merge pull request #259 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-ruby/commit/202157fe5b1757c98cd76b5fd5503506c4761706) - `2026-12-30T19:46:57Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-ruby/pull/259)

### microsoft/kiota-serialization-text-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #211 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-serialization-text-go/commit/dadf33d771051dca45bc49becc4debe1e5b422e4) - `2026-12-30T19:45:37Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-serialization-text-go/pull/211)
- [Merge pull request #212 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-text-go/commit/d2c496a61cc98388c14d602ce0d7d073b0ea2e0f) - `2026-12-30T19:45:21Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-serialization-text-go/pull/212)

### microsoft/kiota-serialization-json-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #264 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-json-go/commit/0e765a8de41b5fcc85839dd8f4fde23574e144da) - `2026-12-30T19:45:08Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-serialization-json-go/pull/264)
- [Merge pull request #265 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-serialization-json-go/commit/b9080eac3892f2431b8c7e8b25e68a6b91360a6d) - `2026-12-30T19:44:54Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-serialization-json-go/pull/265)

### microsoft/kiota-abstractions-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #354 from microsoft/dependabot/github_actions/acti…](https://github.com/microsoft/kiota-abstractions-go/commit/5690178615b8d90e33679fc39d7b5bb05b6c65e4) - `2026-12-30T19:43:22Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0](https://github.com/microsoft/kiota-abstractions-go/pull/354)
- [Merge pull request #355 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-abstractions-go/commit/1265cb480a498dc519a2b86c77cb33cf02ff094d) - `2026-12-30T19:43:04Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.3 to 5.0.4](https://github.com/microsoft/kiota-abstractions-go/pull/355)

### Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob (2 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump fast-xml-parser from 5.12.0 to 5.12.1 in /src (#31)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/commit/f6bb6220a6b3f2a97304f45ed4879f07a8f68cd8) - `2026-12-30T18:52:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump fast-xml-parser from 5.12.0 to 5.12.1 in /src](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/pull/31)
- [Bump minimatch from 11.0.8 to 11.0.31 in /src (#33)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/commit/37c457d24e205804fecc0431855c8252b87f759b) - `2026-12-30T18:51:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump minimatch from 11.0.8 to 11.0.31 in /src](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/pull/33)

### Azure/azure-sdk-for-js (2 commit(s), signal 117)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [@azure/arm-containerservice_25.10.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-containerservice_25.10.0-beta.1) - `2026-12-30T00:01:25Z`
- [[storage] Add bhattmanish98 as a code owner (#41255)](https://github.com/Azure/azure-sdk-for-js/commit/2ed542973df04b0c9eeb56cb5ec0ddf96fafa0f1) - `2026-12-30T17:54:49Z` - Anubhav (@aanubhav-msft) - PR: [[storage] Add bhattmanish98 as a code owner](https://github.com/Azure/azure-sdk-for-js/pull/41255)
- [[AutoPR @azure-arm-containerservice]-generated-from-SDK Generation - …](https://github.com/Azure/azure-sdk-for-js/commit/26c45e636214a1885b0ed1df2524ff704c309421) - `2026-12-29T23:19:54Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-containerservice]-generated-from-SDK Generation - JS-7226334](https://github.com/Azure/azure-sdk-for-js/pull/41236)

### microsoft/viva-insights-sample-code (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #56 from microsoft/dependabot/github_actions/githu…](https://github.com/microsoft/viva-insights-sample-code/commit/becdebbe3c7e1227447988d69530183a2f05b22f) - `2026-12-30T17:30:13Z` - Martin Chan (@martinctc) - PR: [build(deps): bump actions/upload-pages-artifact from 5.0.0 to 5.0.1 in the github-actions group](https://github.com/microsoft/viva-insights-sample-code/pull/56)
- [build(deps): bump actions/upload-pages-artifact](https://github.com/microsoft/viva-insights-sample-code/commit/d5539f702d1ee8a27ff0541f121a4adfcfb6a3de) - `2026-12-29T23:13:18Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump actions/upload-pages-artifact from 5.0.0 to 5.0.1 in the github-actions group](https://github.com/microsoft/viva-insights-sample-code/pull/56)

### dotnet/msbuild (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [Bump main to MSBuild 18.16 (#15961)](https://github.com/dotnet/msbuild/commit/93348f11d69c787485fed2e55d8bb54bd97ca869) - `2026-12-30T17:06:22Z` - Veronika Ovsyannikova (@OvesN) - PR: [Bump main to MSBuild 18.16](https://github.com/dotnet/msbuild/pull/15961)
- [[main] Source code updates from dotnet/dotnet (#15958)](https://github.com/dotnet/msbuild/commit/53c30138d7abe94eb0f7254f9dfc55149ad5088b) - `2026-12-30T09:25:10Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Source code updates from dotnet/dotnet](https://github.com/dotnet/msbuild/pull/15958)

### Azure/azure-sdk-for-python (2 commit(s), signal 117)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [azure-template-two_1.0.0b7230128](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template-two_1.0.0b7230128) - `2026-12-30T06:06:02Z`
- Release: [azure-template_1.0.0b7230128](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template_1.0.0b7230128) - `2026-12-30T05:46:29Z`
- [Default Python pipelines to DefaultDeny network isolation (#50575)](https://github.com/Azure/azure-sdk-for-python/commit/dfcba1747155d463527da941ddb7c8e0781c8d29) - `2026-12-30T16:39:30Z` - Daniel Jurek (@danieljurek) - PR: [Default Python pipelines to DefaultDeny network isolation](https://github.com/Azure/azure-sdk-for-python/pull/50575)
- [Install Rust in CI and live test jobs via build-test.yml (#50561)](https://github.com/Azure/azure-sdk-for-python/commit/ae8168c66effee5778a928e0bbb118013707739b) - `2026-12-30T00:29:35Z` - Daniel Jurek (@danieljurek) - PR: [Install Rust in CI and live test jobs via build-test.yml](https://github.com/Azure/azure-sdk-for-python/pull/50561)

### Azure/AI-Landing-Zones (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [docs: clarify policy-managed Private DNS isolation (#203)](https://github.com/Azure/AI-Landing-Zones/commit/04f67fbb18ec96be867423653a2d379278340c09) - `2026-12-30T15:00:14Z` - Copilot (@Copilot) - PR: [docs: clarify policy-managed DNS ownership and isolation](https://github.com/Azure/AI-Landing-Zones/pull/203)
- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/362547db1f93b5d6b6e1385614badbf39506a04b) - `2026-12-30T00:24:37Z` - github-actions[bot] (@github-actions[bot])

### Azure/awesome-azd (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Add Demo Concierge template to the gallery (#1167)](https://github.com/Azure/awesome-azd/commit/9db80fa0b2be2e6408b20faac29c075c8e6ab773) - `2026-12-30T14:30:41Z` - hemarina (@hemarina) - PR: [Add Demo Concierge template to the gallery](https://github.com/Azure/awesome-azd/pull/1167)
- [feat: add AKS + KAITO + NVIDIA GPU FinOps starter template (#1170)](https://github.com/Azure/awesome-azd/commit/1c08273bb85485e89206dae771a51e20b60fe657) - `2026-12-29T21:43:34Z` - Reinaldo Inacio (@ReiJr) - PR: [feat: add AKS + KAITO + NVIDIA GPU FinOps starter template](https://github.com/Azure/awesome-azd/pull/1170)

### microsoft/dbt-fabricspark (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [fix: reload existing seed tables in place (#352)](https://github.com/microsoft/dbt-fabricspark/commit/b64d0bb839af1f2c98068278e5247c863ea3aefd) - `2026-12-30T13:53:46Z` - Raki (@mdrakiburrahman) - PR: [fix: reload existing seed tables in place](https://github.com/microsoft/dbt-fabricspark/pull/352)
- [fix: create materialized views dropped after the relation cache was b…](https://github.com/microsoft/dbt-fabricspark/commit/d6237bbf7d746fa3fa9c8a3084794a9782e4cdbe) - `2026-12-30T11:10:00Z` - Raki (@mdrakiburrahman) - PR: [fix: create materialized views dropped after the relation cache was built](https://github.com/microsoft/dbt-fabricspark/pull/351)

### MicrosoftLearning/mslearn-devops (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Microsoft Graph, product:PowerShell, training, watchlist`

- [updating agentic instructions for CRLF, unwrapped paragraphs and inte…](https://github.com/MicrosoftLearning/mslearn-devops/commit/a2ad734a55a59a9b57252f31fa899d218e45c067) - `2026-12-30T23:48:35Z` - Peter De Tender (@petender)

### microsoft/TypeAgent (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Migrate the browser views server to Express 5 (#3324)](https://github.com/microsoft/TypeAgent/commit/ddb053b9ec4da8291124dd73faad5388a7bcf28e) - `2026-12-30T21:55:09Z` - jebrans (@jebrans) - PR: [Migrate the browser views server to Express 5](https://github.com/microsoft/TypeAgent/pull/3324)

### dotnet/roslynator (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Fix RR0034 to preserve the right operand grouping (#1990)](https://github.com/dotnet/roslynator/commit/4f97820f2f36540390d2e106adeaa0d7e042c253) - `2026-12-30T20:58:53Z` - Zain Qureshi (@ZainnQureshii) - PR: [Fix RR0034 to preserve the right operand grouping](https://github.com/dotnet/roslynator/pull/1990)

### microsoft/WindowsAppSDK (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, watchlist`

- [Update template AGENTS.md for WinApp CLI 0.9.0 (#7080)](https://github.com/microsoft/WindowsAppSDK/commit/686e3e4ba246709b939c568ca877d72ef1f0b58e) - `2026-12-30T20:45:53Z` - Nikola Metulev (@nmetulev) - PR: [Update template AGENTS.md for WinApp CLI 0.9.0](https://github.com/microsoft/WindowsAppSDK/pull/7080)

### Azure/LogicAppsUX (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [chore(data-mapper-v3): retarget compiler worker to .NET 10 (#9861)](https://github.com/Azure/LogicAppsUX/commit/0499ed779c268dad934435e69f04d5d91191fbbd) - `2026-12-30T20:30:48Z` - Brian Lam (@lambrianmsft) - PR: [chore(data-mapper-v3): retarget compiler worker to .NET 10](https://github.com/Azure/LogicAppsUX/pull/9861)

### microsoft/amplifier-module-provider-anthropic (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [feat(budget): report exact context_window_tokens in request_budget de…](https://github.com/microsoft/amplifier-module-provider-anthropic/commit/9b65754b241cdb30c4f55025ab7436fccbaa56dd) - `2026-12-30T18:32:06Z` - Brian Krabach (@bkrabach) - PR: [feat(budget): report exact context_window_tokens in request_budget decision](https://github.com/microsoft/amplifier-module-provider-anthropic/pull/162)

### microsoft/amplifier-module-provider-gemini (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [feat(budget): report exact context_window_tokens in request_budget de…](https://github.com/microsoft/amplifier-module-provider-gemini/commit/57b16df377801cf484992ff4420067b081fffdc6) - `2026-12-30T18:24:37Z` - Brian Krabach (@bkrabach) - PR: [feat(budget): report exact context_window_tokens in request_budget decision](https://github.com/microsoft/amplifier-module-provider-gemini/pull/88)

### dotnet/docs-actions (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump ts-jest in /ops-build-reporter in the npm group (#67)](https://github.com/dotnet/docs-actions/commit/259d814a06630ccb5b43f12bc7e3746e2e85e60a) - `2026-12-30T16:43:45Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump ts-jest from 29.4.15 to 29.4.16 in /ops-build-reporter in the npm group](https://github.com/dotnet/docs-actions/pull/67)

### microsoft/playwright-pytest (1 commit(s), signal 0)

Tags: `bot-only, docs`

- [feat: add cdp_options fixture (#360)](https://github.com/microsoft/playwright-pytest/commit/7cfd4eb69a20d12ea60f361d417e4268fd2da829) - `2026-12-30T16:15:35Z` - microsoft-playwright-automation[bot] (@microsoft-playwright-automation[bot]) - PR: [feat: add cdp_options fixture](https://github.com/microsoft/playwright-pytest/pull/360)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/944b45e80c12f9db88d25b5af69518fa94564efe) - `2026-12-30T12:49:17Z` - docsreference@microsoft.com - PR: [Auto Publish – main to live - 2026-12-30 23:01 UTC](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6484)

### microsoft/playwright.dev (1 commit(s), signal 0)

Tags: `bot-only, docs`

- [feat(roll): roll to ToT Playwright (30-12-26) (#2223)](https://github.com/microsoft/playwright.dev/commit/e55c39777dedffcfd117f3d6610e0630dcadf81e) - `2026-12-30T11:42:21Z` - microsoft-playwright-automation[bot] (@microsoft-playwright-automation[bot]) - PR: [feat(roll): roll to ToT Playwright (roll/next-30-12-26)](https://github.com/microsoft/playwright.dev/pull/2223)

### microsoft/amplifier-module-loop-streaming (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix(media): detect no-op tool:post equal copies structurally instead …](https://github.com/microsoft/amplifier-module-loop-streaming/commit/13ae660653badd12a5c635aaf8e1a730a041693e) - `2026-12-30T10:45:49Z` - Brian Krabach (@bkrabach) - PR: [fix(media): detect no-op tool:post equal copies structurally instead of by object identity (unified#2102)](https://github.com/microsoft/amplifier-module-loop-streaming/pull/89)

### Azure/accelerator-bootstrap-modules (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [feat: keep the architecture file format when marking the root as exis…](https://github.com/Azure/accelerator-bootstrap-modules/commit/77bead4d54f266c6625f4910e4223ebd42c33122) - `2026-12-30T09:11:20Z` - Git-PrinceNagar (@Git-PrinceNagar) - PR: [feat: keep the architecture file format when marking the root as existing](https://github.com/Azure/accelerator-bootstrap-modules/pull/154)

### Azure-Samples/pizza-mcp-agents (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump @grpc/grpc-js from 1.14.5 to 1.14.7 in /src/pizza-d…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/c663a2cb0b4dfdb778cc4a6e3efa318c1ceda8c0) - `2026-12-30T08:04:23Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump @grpc/grpc-js from 1.14.5 to 1.14.7 in /src/pizza-data](https://github.com/Azure-Samples/pizza-mcp-agents/pull/215)

### Azure-Samples/foundry-local-model-catalog (1 commit(s), signal 86)

Tags: `human-authored, product:Azure AI, release-language, samples, watchlist`

- [Merge pull request #161 from Azure-Samples/feature/nhaimovich/upgrade…](https://github.com/Azure-Samples/foundry-local-model-catalog/commit/5eb431d7df502fe7502178f68745abb4f154bc8e) - `2026-12-30T06:45:10Z` - nitzko24 (@nitzko24) - PR: [Feature/nhaimovich/upgrade aldo version](https://github.com/Azure-Samples/foundry-local-model-catalog/pull/161)

### Azure/Azure-Landing-Zones (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [docs(bicep): document the enforcementMode override for policy assignm…](https://github.com/Azure/Azure-Landing-Zones/commit/3c1a85daaac86404862f321e5694650a8a0063d6) - `2026-12-30T05:37:44Z` - Yingjie Chen (@Y1ngJ1eChen) - PR: [docs(bicep): document the enforcementMode override for policy assignments](https://github.com/Azure/Azure-Landing-Zones/pull/4344)

### Azure/azure-sdk-for-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Move C++ pipelines to DefaultDeny network isolation (#7639)](https://github.com/Azure/azure-sdk-for-cpp/commit/f2f736f5ed7c3446339ec10bfe2be9323e81b145) - `2026-12-29T23:49:54Z` - Daniel Jurek (@danieljurek) - PR: [Move C++ pipelines to DefaultDeny network isolation](https://github.com/Azure/azure-sdk-for-cpp/pull/7639)

### Azure/homebrew-azd (1 commit(s), signal 86)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.42.0-beta.1-daily.7229049](https://github.com/Azure/homebrew-azd/commit/cce33a965d77c74f121e7fa0595b333bec99e69a) - `2026-12-29T23:37:25Z` - azure-sdk (@azure-sdk)

### microsoft/amplifier-module-tool-bash (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix(safety): clarify denial hints point to tool-bash module config (n…](https://github.com/microsoft/amplifier-module-tool-bash/commit/ad62fc1b338a6928af2b42c1c1c20fe80e240326) - `2026-12-29T22:10:20Z` - Brian Krabach (@bkrabach) - PR: [fix(safety): clarify denial hints point to tool-bash module config (not tool arguments) (#3317)](https://github.com/microsoft/amplifier-module-tool-bash/pull/32)

### Azure/azure-dev (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Improve pipeline config telemetry for provider, auth, and failing ste…](https://github.com/Azure/azure-dev/commit/0e66e278e3ac1b309464b2f6487de17ff9eb8fad) - `2026-12-29T21:51:07Z` - hemarina (@hemarina) - PR: [Improve pipeline config telemetry for provider, auth, and failing step](https://github.com/Azure/azure-dev/pull/11246)

### dotnet/AspNetDocs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Update Microsoft Ajax CDN overview warnings (#1017)](https://github.com/dotnet/AspNetDocs/commit/0304d47c73ad876a33893748b9efba6a79877bf5) - `2026-12-29T20:01:10Z` - ChrisSfanos (@ChrisSfanos) - PR: [Update Microsoft Ajax CDN overview warnings](https://github.com/dotnet/AspNetDocs/pull/1017)

### Azure/setup-azd (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [Bump the "all-dependencies" group with 1 update across multiple ecosy…](https://github.com/Azure/setup-azd/commit/dc4bd24c728d3a4a28403b275d04b96048b52a1d) - `2026-12-29T19:24:33Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the "all-dependencies" group with 1 update across multiple ecosystems](https://github.com/Azure/setup-azd/pull/671)

### microsoft/amplifier-module-provider-openai (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [fix(media): scope apply_patch gate to patch results instead of entire…](https://github.com/microsoft/amplifier-module-provider-openai/commit/45a1a2ea5ea8a1ce8fdc2faadcb8d707a0a53403) - `2026-12-29T18:56:34Z` - Brian Krabach (@bkrabach) - PR: [fix(media): scope apply_patch gate to patch results instead of entire request](https://github.com/microsoft/amplifier-module-provider-openai/pull/175)

</details>
