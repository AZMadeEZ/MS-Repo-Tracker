# Microsoft Ecosystem Daily Brief - 2026-12-24

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-24 19:35 UTC - Window: 25.9h from 2026-12-23 17:39 UTC to 2026-12-24 19:35 UTC.
> 48 repo(s) moved - 207 commit(s) - 12 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 12 release item(s) were detected during the window.
- Security-related changes appeared in microsoft/data-security-team-tech-time, dotnet/runtime.
- Start with human-authored changes in microsoft/data-security-team-tech-time, dotnet/runtime, Azure/azure-sdk-for-js, Azure/AI-Landing-Zones.
- 49 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16791 |
| Repositories after filters | 2442 |
| `pushed_at` candidates | 115 |
| Enrichment candidates | 115 |
| Repositories with movement | 48 |
| Default-branch commits | 207 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [microsoft/data-security-team-tech-time](https://github.com/microsoft/data-security-team-tech-time) | 100 | security_fix | human | low | [Add writing rules and word budgets for Copilot-authored labs](https://github.com/microsoft/data-security-team-tech-time/pull/11) | `2026-12-24T08:58:59Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 100 | security_fix | human | low | [Enroll System.Security.Cryptography in unsafe-v2](https://github.com/dotnet/runtime/pull/139769) | `2026-12-24T01:08:01Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/saas/armsaas/v0.7.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/saas/armsaas/v0.7.1) | `2026-12-24T09:12:20Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.Chaos_1.2.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Chaos_1.2.0) | `2026-12-24T07:38:30Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure.resourcemanager+azure-resourcemanager-network_2.65.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-network_2.65.0) | `2026-12-24T07:15:08Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | human | low | [[js-sdk-release-tool] Fix formatting in changelog to ensure proper spacing for API version entries](https://github.com/Azure/azure-sdk-for-js/pull/41234) | `2026-12-24T07:07:41Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.ContainerService_1.11.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ContainerService_1.11.0) | `2026-12-24T06:47:36Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | human | low | [[js release tool]: Remove the RLC path from the JS release tool](https://github.com/Azure/azure-sdk-for-js/pull/39739) | `2026-12-24T06:44:50Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/network/armnetwork/v13.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/network/armnetwork/v13.0.0) | `2026-12-24T06:24:04Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 100 | release | unknown | low | [azd-ext-azure-ai-agents_1.5.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.5.0) | `2026-12-24T06:14:31Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure.resourcemanager+azure-resourcemanager-containerservice_2.68.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-containerservice_2.68.0) | `2026-12-24T04:43:47Z` |
| [Azure/AzPolicyLens](https://github.com/Azure/AzPolicyLens) | 100 | release | unknown | low | [v3.0.0](https://github.com/Azure/AzPolicyLens/releases/tag/v3.0.0) | `2026-12-24T00:50:47Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 100 | release | human | low | [Add a Release gate for documentation of unreleased behavior](https://github.com/Azure/AI-Landing-Zones/pull/200) | `2026-12-23T21:40:33Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 97 | release | unknown | low | [azure-mgmt-network_34.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-network_34.0.0) | `2026-12-24T07:10:43Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 97 | release | unknown | low | [azure-mgmt-quota_3.1.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-quota_3.1.0b1) | `2026-12-24T06:34:31Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 57 | 27 | 83 | 10 | 0 | [sdk/resourcemanager/saas/armsaas/v0.7.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/saas/armsaas/v0.7.1); [Azure.ResourceManager.Chaos_1.2.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Chaos_1.2.0); [com.azure.resourcemanager+azure-resourcemanager-network_2.65.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-network_2.65.0) |
| Unmapped Activity | 20 | 12 | 31 | 2 | 2 | [Add writing rules and word budgets for Copilot-authored labs](https://github.com/microsoft/data-security-team-tech-time/pull/11); [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3639); [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/83c42c45572c8e15b07dc063100ec48c8851adcc) |
| .NET | 8 | 6 | 12 | 0 | 1 | [Enroll System.Security.Cryptography in unsafe-v2](https://github.com/dotnet/runtime/pull/139769); [JIT: fix wide SVE comparisons](https://github.com/dotnet/runtime/pull/139748); [Fix spelling in the MAUI map zoom docs](https://github.com/dotnet/docs-maui/pull/3711) |
| Identity | 5 | 1 | 5 | 0 | 0 | [Document the SyncFabric exception for restricted administrative units](https://github.com/MicrosoftDocs/entra-docs/commit/a8f0bb7d5ebd7e9ad2384afe33c58983856de4dc); [Migrate SMS and voice users to Authenticator passwordless phone sign-…](https://github.com/MicrosoftDocs/entra-docs/commit/6f89cb2387ad29d9816c2519bbccff4d7d081a34); [Merge pull request #15395 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/5b3ca46fb2802487785c9b34b25b6c37a13bcaba) |
| Microsoft Graph | 3 | 2 | 8 | 0 | 0 | [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10147) |
| Windows | 2 | 2 | 2 | 0 | 0 | [WebView2: Update documentation for 160.0.4443.33](https://github.com/MicrosoftDocs/webview2-win32-reference/pull/177); [Document more APIs and exclusions for the Low<->Medium IL boundary](https://github.com/MicrosoftDocs/Console-Docs/pull/362) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [microsoft/data-security-team-tech-time](https://github.com/microsoft/data-security-team-tech-time) | [Security-related change: Add writing rules and word budgets for Copilot-authored labs](https://github.com/microsoft/data-security-team-tech-time/pull/11) |
| 2 | [dotnet/runtime](https://github.com/dotnet/runtime) | [Security-related change: Enroll System.Security.Cryptography in unsafe-v2](https://github.com/dotnet/runtime/pull/139769) |
| 3 | [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [Release activity: sdk/resourcemanager/saas/armsaas/v0.7.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/saas/armsaas/v0.7.1) |
| 4 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Release activity: Azure.ResourceManager.Chaos_1.2.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Chaos_1.2.0) |
| 5 | [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [Release activity: com.azure.resourcemanager+azure-resourcemanager-network_2.65.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-network_2.65.0) |
| 6 | [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [Release activity: [js-sdk-release-tool] Fix formatting in changelog to ensure proper spacing for API version entries](https://github.com/Azure/azure-sdk-for-js/pull/41234) |
| 7 | [Azure/azure-dev](https://github.com/Azure/azure-dev) | [Release activity: azd-ext-azure-ai-agents_1.5.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.5.0) |
| 8 | [Azure/AzPolicyLens](https://github.com/Azure/AzPolicyLens) | [Release activity: v3.0.0](https://github.com/Azure/AzPolicyLens/releases/tag/v3.0.0) |

## Noise and Automation

- 49 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure/azure-sdk-for-java, microsoftgraph/msgraph-snippets-typescript, MicrosoftDocs/fabric-docs, microsoft/playwright.dev, Azure-Samples/pizza-mcp-agents.
- Noise mix: Docs: 25, Dependency: 17, SDK: 4, Release: 2, Sample: 1.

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
| Repos counted | 115 |
| Repos enriched | 48 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 129 | human-authored, product:Azure AI, product:Azure SDK, release, release-language, samples, watchlist |
| [Azure/AzPolicyLens](https://github.com/Azure/AzPolicyLens) | 126 | docs, human-authored, release, release-language, watchlist |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 117 | docs, human-authored, product:Azure SDK, release, watchlist |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 115 | docs, human-authored, product:Microsoft Graph, security, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | docs, human-authored, release-language, watchlist |
| [microsoft/data-security-team-tech-time](https://github.com/microsoft/data-security-team-tech-time) | 102 | human-authored, security, training, watchlist |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 97 | docs, human-authored, watchlist |
| [Azure/dacs](https://github.com/Azure/dacs) | 94 | human-authored, samples, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 88 | docs, human-authored, product:Azure SDK, release-language, watchlist |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 87 | docs, human-authored, product:Azure AI, release-language, watchlist |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 83 | bot-only, docs, product:Azure SDK, release, release-language, watchlist |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 82 | docs, human-authored, watchlist |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 81 | docs, human-authored, watchlist |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 80 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 79 | docs, human-authored, product:Azure SDK, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 129 | products: Azure AI, Azure SDK; orgs: Azure; keywords: agent, foundry, release, sdk |
| [Azure/AzPolicyLens](https://github.com/Azure/AzPolicyLens) | 126 | orgs: Azure |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 117 | products: Azure SDK; orgs: Azure; keywords: deprecat, sdk |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 115 | products: Microsoft Graph; keywords: graph, security |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | orgs: MicrosoftDocs |
| [microsoft/data-security-team-tech-time](https://github.com/microsoft/data-security-team-tech-time) | 102 | keywords: copilot, security |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 97 | repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs |
| [Azure/dacs](https://github.com/Azure/dacs) | 94 | orgs: Azure |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 88 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: release, sdk |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 87 | products: Azure AI; orgs: Azure; keywords: agent, release |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 83 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: release, sdk |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 82 | orgs: MicrosoftDocs |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 81 | orgs: MicrosoftDocs; keywords: copilot |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 80 | orgs: MicrosoftDocs; keywords: entra |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 79 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release v5.1034.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1034.0) | `2026-12-24T17:05:36Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/saas/armsaas/v0.7.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/saas/armsaas/v0.7.1) | `2026-12-24T09:12:20Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Chaos_1.2.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Chaos_1.2.0) | `2026-12-24T07:38:30Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-network_2.65.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-network_2.65.0) | `2026-12-24T07:15:08Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-network_34.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-network_34.0.0) | `2026-12-24T07:10:43Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.ContainerService_1.11.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ContainerService_1.11.0) | `2026-12-24T06:47:36Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-quota_3.1.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-quota_3.1.0b1) | `2026-12-24T06:34:31Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/network/armnetwork/v13.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/network/armnetwork/v13.0.0) | `2026-12-24T06:24:04Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-ai-agents_1.5.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.5.0) | `2026-12-24T06:14:31Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-containerservice_2.68.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-containerservice_2.68.0) | `2026-12-24T04:43:47Z` |
| [Azure/azure-cosmos-db-emulator-docker](https://github.com/Azure/azure-cosmos-db-emulator-docker) | [azure-cosmos-emulator:vnext-EN20261223pre](https://github.com/Azure/azure-cosmos-db-emulator-docker/releases/tag/EN20261223pre) | `2026-12-24T03:46:50Z` |
| [Azure/AzPolicyLens](https://github.com/Azure/AzPolicyLens) | [v3.0.0](https://github.com/Azure/AzPolicyLens/releases/tag/v3.0.0) | `2026-12-24T00:50:47Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 0 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 1 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 36 |
| samples | 11 |
| training | 1 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 16 |
| Azure | 12 |
| Azure-Samples | 6 |
| dotnet | 6 |
| microsoft | 6 |
| microsoftgraph | 2 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 129 | samples | 4 | 1 | `2026-12-24T06:56:49Z` |
| [Azure/AzPolicyLens](https://github.com/Azure/AzPolicyLens) | 126 | docs | 1 | 1 | `2026-12-24T00:45:00Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 117 | docs | 2 | 2 | `2026-12-24T08:20:08Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 115 | docs | 15 | 0 | `2026-12-24T17:03:45Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | docs | 35 | 0 | `2026-12-24T18:06:17Z` |
| [microsoft/data-security-team-tech-time](https://github.com/microsoft/data-security-team-tech-time) | 102 | training | 2 | 0 | `2026-12-24T08:58:59Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 97 | docs | 22 | 0 | `2026-12-24T07:10:13Z` |
| [Azure/dacs](https://github.com/Azure/dacs) | 94 | samples | 19 | 0 | `2026-12-24T14:35:44Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 88 | docs | 3 | 0 | `2026-12-24T07:07:41Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 87 | docs | 2 | 0 | `2026-12-24T00:20:27Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 83 | docs | 8 | 2 | `2026-12-24T05:42:31Z` |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 82 | docs | 7 | 0 | `2026-12-24T18:05:21Z` |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 81 | docs | 6 | 0 | `2026-12-24T08:18:00Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 80 | docs | 5 | 0 | `2026-12-23T23:38:31Z` |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 79 | docs | 4 | 0 | `2026-12-24T07:54:12Z` |
| [MicrosoftDocs/azure-docs-sdk-dotnet](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet) | 79 | docs | 4 | 0 | `2026-12-24T07:52:19Z` |
| [MicrosoftDocs/Advertising](https://github.com/MicrosoftDocs/Advertising) | 79 | docs | 4 | 0 | `2026-12-23T18:49:44Z` |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 78 | docs | 3 | 0 | `2026-12-24T07:40:20Z` |
| [dotnet/docs-maui](https://github.com/dotnet/docs-maui) | 78 | docs | 3 | 0 | `2026-12-24T07:39:01Z` |
| [microsoftgraph/microsoft-graph-docs-contrib](https://github.com/microsoftgraph/microsoft-graph-docs-contrib) | 78 | docs | 3 | 0 | `2026-12-24T00:41:44Z` |

## Repository Details

### MicrosoftDocs/fabric-docs (35 commit(s), signal 110)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #3639 from MicrosoftDocs/main639337323613005270syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/2a56498f376c4392d87367286c6ebe9f8a16c1a7) - `2026-12-24T18:06:17Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3639)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/02441dd7932db4ea452634e4f453ac19021efa91) - `2026-12-24T18:05:58Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3639)
- [Merge pull request #17974 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/003fd2f77a8527fd6836de3f7e7224f5908fb540) - `2026-12-24T18:02:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3639)
- [Remove preview labels for GA MQTT, Solace PubSub+, MongoDB CDC, Cribl…](https://github.com/MicrosoftDocs/fabric-docs/commit/430a516ba27db9c90b318aaa9753aaebbffd58fd) - `2026-12-24T17:00:32Z` - Xu JIANG (@xujxu) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3639)
- [Merge pull request #3638 from MicrosoftDocs/main639337107844318356syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/cefe225b6a4e8f3701d855b0aacadf2da2cae2b3) - `2026-12-24T12:06:41Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3638)

### MicrosoftDocs/azure-docs (22 commit(s), signal 97)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/2b343c0d3a7f0d91e6e4794313f8c995ea1a18b2) - `2026-12-24T07:10:13Z` - Learn Build Service GitHub App
- [Merge pull request #323943 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/2df644b4da69098d96c3315be2a58b7f02c0f54a) - `2026-12-24T07:09:42Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323934 from Kanik09/docs-event-7034](https://github.com/MicrosoftDocs/azure-docs/commit/efef9dafaf35c01488dc6fb83b4b0417e50431d6) - `2026-12-24T07:00:33Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update articles/update-manager/troubleshoot.md](https://github.com/MicrosoftDocs/azure-docs/commit/ff9fade8f75d0e192979c60521fbb810ddb10b75) - `2026-12-24T06:06:42Z` - Kanik09 (@Kanik09)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/e4490f70c615fdbf3d7496dd99d2b222309936e4) - `2026-12-23T23:09:44Z` - Learn Build Service GitHub App

### Azure/dacs (19 commit(s), signal 94)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #267 from Azure/hsethuraman/client-python-312](https://github.com/Azure/dacs/commit/b574be9226acfa0a32c2020eb01a7167ce520a7f) - `2026-12-24T14:35:44Z` - Simon Croome (@croomes) - PR: [build(client): use python 3.12 in client images](https://github.com/Azure/dacs/pull/267)
- [Merge pull request #223 from Stephen-Pu/fix/file-name-encode-sign-ext…](https://github.com/Azure/dacs/commit/08699194b68941948c05e44b81b53baac43e831a) - `2026-12-24T00:42:31Z` - Simon Croome (@croomes) - PR: [fix(cache-server): encode file name bytes >= 0x80 as two hex digits](https://github.com/Azure/dacs/pull/223)
- [Merge pull request #272 from Stephen-Pu/fix/expired-snapshot-files](https://github.com/Azure/dacs/commit/e91253ae7d55074fdac21bdfa910255a919d4e86) - `2026-12-24T00:40:12Z` - Simon Croome (@croomes) - PR: [fix(cache-server): delete files of expired snapshot entries on startup](https://github.com/Azure/dacs/pull/272)
- [Merge pull request #220 from Stephen-Pu/fix/snapshot-consistency-scan…](https://github.com/Azure/dacs/commit/2186c6af7d83003b35e1e182970880b0ef6d98ae) - `2026-12-23T23:15:33Z` - Simon Croome (@croomes) - PR: [fix(cache-server): remove stale index entries correctly in snapshot consistency scan](https://github.com/Azure/dacs/pull/220)
- [Merge pull request #264 from Azure/croomes/ci-cache-client-server-tests](https://github.com/Azure/dacs/commit/e3efbc188ee6fcaedf7758bef6243905d2da6f9e) - `2026-12-23T23:11:10Z` - Simon Croome (@croomes) - PR: [ci: run server-backed cache client tests against a local CacheServer](https://github.com/Azure/dacs/pull/264)

### dotnet/runtime (15 commit(s), signal 115)

Tags: `docs, human-authored, product:Microsoft Graph, security, watchlist`

- [JIT: fix wide SVE comparisons (#139748)](https://github.com/dotnet/runtime/commit/fbef21b333ace758a94592b5347367da462baf37) - `2026-12-24T17:03:45Z` - Andy Ayers (@AndyAyersMS) - PR: [JIT: fix wide SVE comparisons](https://github.com/dotnet/runtime/pull/139748)
- [JIT: Allow stack allocation of boxed receivers for unboxed calls (#13…](https://github.com/dotnet/runtime/commit/4b7d5b97fb12c876d8d84568265c02cdf4d56048) - `2026-12-24T15:38:14Z` - Steve (@hez2010) - PR: [JIT: Allow stack allocation of boxed receivers for unboxed calls](https://github.com/dotnet/runtime/pull/139707)
- [Port binlog redaction and Helix token guard from Arcade (#139810)](https://github.com/dotnet/runtime/commit/8259517f7e74a75c7d175cabe0e2fb3ef485fb1f) - `2026-12-24T01:44:39Z` - Matt Mitchell (@mmitche) - PR: [Port binlog redaction and Helix token guard from Arcade](https://github.com/dotnet/runtime/pull/139810)
- [Enroll System.Security.Cryptography in unsafe-v2 (#139769)](https://github.com/dotnet/runtime/commit/c1920669a357d4618996894f612b86518f192579) - `2026-12-24T01:08:01Z` - Egor Bogatov (@EgorBo) - PR: [Enroll System.Security.Cryptography in unsafe-v2](https://github.com/dotnet/runtime/pull/139769)
- [Enroll System.Management in unsafe-v2 (#139765)](https://github.com/dotnet/runtime/commit/7184b96c3bfaaa37bdcb9ed9a9192ec690f1ac8b) - `2026-12-24T00:12:37Z` - Egor Bogatov (@EgorBo) - PR: [Enroll System.Management in unsafe-v2](https://github.com/dotnet/runtime/pull/139765)

### Azure/azure-sdk-for-java (8 commit(s), signal 83)

Tags: `bot-only, docs, product:Azure SDK, release, release-language, watchlist`

- Release: [com.azure.resourcemanager+azure-resourcemanager-network_2.65.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-network_2.65.0) - `2026-12-24T07:15:08Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-containerservice_2.68.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-containerservice_2.68.0) - `2026-12-24T04:43:47Z`
- [Configurations:  'specification/network/resource-manager/Microsoft.Ne…](https://github.com/Azure/azure-sdk-for-java/commit/087796afc0478aba399b53bf96f2f1de491dc192) - `2026-12-24T05:42:31Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-resourcemanager-network]-generated-from-SDK Generation - Java-7213540](https://github.com/Azure/azure-sdk-for-java/pull/51789)
- [Configurations:  'specification/containerservice/resource-manager/Mic…](https://github.com/Azure/azure-sdk-for-java/commit/764430268d4b5aa891ce8c5ef26bb80e11339b85) - `2026-12-24T03:29:11Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-resourcemanager-containerservice]-generated-from-SDK Generation - Java-7208512](https://github.com/Azure/azure-sdk-for-java/pull/51777)
- [Increment package versions for voicelive releases (#51786)](https://github.com/Azure/azure-sdk-for-java/commit/13e027ee3c03557c5c76df733862abf444bfc584) - `2026-12-24T02:06:26Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for voicelive releases](https://github.com/Azure/azure-sdk-for-java/pull/51786)
- [Increment package versions for datatransfer auto-releases (#51781)](https://github.com/Azure/azure-sdk-for-java/commit/252783c5655aee60547b9dcd0f821dcb0194a139) - `2026-12-24T02:06:13Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for datatransfer auto-releases](https://github.com/Azure/azure-sdk-for-java/pull/51781)
- [Increment package versions for webpubsub releases (#51776)](https://github.com/Azure/azure-sdk-for-java/commit/a65de5186dc26d3d6e85fd078c1f621625294d65) - `2026-12-24T01:53:57Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for webpubsub releases](https://github.com/Azure/azure-sdk-for-java/pull/51776)

### MicrosoftDocs/azure-stack-docs (7 commit(s), signal 82)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-st…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/ac914cd1de452efabbefd1bbd01324a9de4aa656) - `2026-12-24T18:05:21Z` - Learn Build Service GitHub App - PR: [Confirm merge from repo_sync_working_branch to main to sync with https://github.com/MicrosoftDocs/azure-stack-docs-pr (branch main)](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4619)
- [Merge pull request #22215 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-stack-docs/commit/6695cf38e083a6aa2e673f369bdda0369a2d58e8) - `2026-12-24T18:04:02Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Confirm merge from repo_sync_working_branch to main to sync with https://github.com/MicrosoftDocs/azure-stack-docs-pr (branch main)](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4619)
- [Merge pull request #22211 from v-jasowells/20261222_solution_builder_…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/c323d0abdbe88ab62b5d70db12ba1ee7cecff518) - `2026-12-24T00:20:00Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Confirm merge from repo_sync_working_branch to main to sync with https://github.com/MicrosoftDocs/azure-stack-docs-pr (branch main)](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4619)
- [Update per review feedback.](https://github.com/MicrosoftDocs/azure-stack-docs/commit/a6ce91755b3d5feca7d850b406d689141785714d) - `2026-12-23T23:11:56Z` - v-jasowells (@v-jasowells) - PR: [Confirm merge from repo_sync_working_branch to main to sync with https://github.com/MicrosoftDocs/azure-stack-docs-pr (branch main)](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4619)
- [Merge branch '20261222_solution_builder_extension_updates' of https:/…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/d405419895fda874522fbfc42130e618ea43ce90) - `2026-12-23T22:58:06Z` - v-jasowells (@v-jasowells) - PR: [Confirm merge from repo_sync_working_branch to main to sync with https://github.com/MicrosoftDocs/azure-stack-docs-pr (branch main)](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4619)

### MicrosoftDocs/learn (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/83c42c45572c8e15b07dc063100ec48c8851adcc) - `2026-12-24T08:18:00Z` - Learn Build Service GitHub App
- [Merge pull request #57203 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/5b29fff2bda91fa5dfe7a4194be50660a94ef0b9) - `2026-12-24T08:09:16Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Remove copilot spaces mentions (#57199)](https://github.com/MicrosoftDocs/learn/commit/087707c25516524b9944c678b5ced4f2c3e9b137) - `2026-12-24T02:24:52Z` - Antony William (@v-antonyvieira)
- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/326fa052d754ffcf051a23e3ee6a0f66d5b0626e) - `2026-12-23T23:30:39Z` - Learn Build Service GitHub App
- [Merge pull request #57201 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/467b04129f92b4caffcd894f5f1a49c0d83c664d) - `2026-12-23T23:21:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### microsoftgraph/msgraph-snippets-typescript (6 commit(s), signal 21)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #466 from microsoftgraph/dependabot/npm_and_yarn/p…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/373457dfb1f66f487d284e6c1e25f9d541f990a5) - `2026-12-23T21:25:10Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump prettier from 3.10.2 to 3.10.3](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/466)
- [Bump prettier from 3.10.2 to 3.10.3](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/6c9dd9433b1c07d7b47020a2655fd5c5d7a85444) - `2026-12-23T21:24:37Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump prettier from 3.10.2 to 3.10.3](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/466)
- [Merge pull request #467 from microsoftgraph/dependabot/npm_and_yarn/t…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/848962fb7c5210c2fa123eb3c21576715371b70e) - `2026-12-23T21:22:52Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump typescript-eslint from 8.75.0 to 8.76.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/467)
- [Merge pull request #465 from microsoftgraph/dependabot/npm_and_yarn/t…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/943955798e31b0851fdf91c22321d6dd76c87b20) - `2026-12-23T21:22:29Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump tsx from 4.23.15 to 4.23.16](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/465)
- [Bump typescript-eslint from 8.75.0 to 8.76.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/804ea3853435b3977bb4f6f38b3c4b0d5aa485a9) - `2026-12-23T21:22:13Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump typescript-eslint from 8.75.0 to 8.76.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/467)

### MicrosoftDocs/entra-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15395 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/5b3ca46fb2802487785c9b34b25b6c37a13bcaba) - `2026-12-23T23:38:31Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15394 from ShawnKupfer/WB2211](https://github.com/MicrosoftDocs/entra-docs/commit/b9752f34eafe6af39ca431db5a39f79082537a48) - `2026-12-23T23:31:55Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Document the SyncFabric exception for restricted administrative units](https://github.com/MicrosoftDocs/entra-docs/commit/a8f0bb7d5ebd7e9ad2384afe33c58983856de4dc) - `2026-12-23T23:25:57Z` - ShawnKupfer (@ShawnKupfer)
- [Migrate SMS and voice users to Authenticator passwordless phone sign-…](https://github.com/MicrosoftDocs/entra-docs/commit/6f89cb2387ad29d9816c2519bbccff4d7d081a34) - `2026-12-23T19:35:09Z` - marinasanchezz1 (@marinasanchezz1)
- [Merge pull request #15390 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/c8898e5752d34cbecfb5b2b4ec0dc4df26f947e0) - `2026-12-23T18:33:08Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### microsoft/onnxruntime (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [[WebGPU] Fuse residual Add and activation into Conv (#34813)](https://github.com/microsoft/onnxruntime/commit/69adcbde49949b0283402041aafbd920b7e476d2) - `2026-12-24T15:48:16Z` - Julien (@JulienMaille) - PR: [[WebGPU] Fuse residual Add and activation into Conv](https://github.com/microsoft/onnxruntime/pull/34813)
- [[WebGPU] Remove in_tree_golden snapshots and decouple WGSL template t…](https://github.com/microsoft/onnxruntime/commit/b9b351c16f747eb6d6a9f43f08a1f0f7a65da70a) - `2026-12-24T14:19:31Z` - Yang Gu (@gyagp) - PR: [[WebGPU] Remove in_tree_golden snapshots and decouple WGSL template tests](https://github.com/microsoft/onnxruntime/pull/34840)
- [webgpu: Fuse bias and activation in small GEMV projections (#34811)](https://github.com/microsoft/onnxruntime/commit/a466dbe0012c871e23dc589169510c54f346760d) - `2026-12-24T05:31:07Z` - Jiajia Qin (@qjia7) - PR: [webgpu: Fuse bias and activation in small GEMV projections](https://github.com/microsoft/onnxruntime/pull/34811)
- [[WebGPU] Restore direct external initializer loading for Wasm static …](https://github.com/microsoft/onnxruntime/commit/afa2e41e4a525d4236fb0dd149af341a04f15601) - `2026-12-24T04:49:41Z` - Xiaofei Han (@xiaofeihan1) - PR: [[WebGPU] Restore direct external initializer loading for Wasm static plugin](https://github.com/microsoft/onnxruntime/pull/34741)

### MicrosoftDocs/azure-docs-sdk-java (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/910de1ec0023b48046743a438ae9232eab93ccae) - `2026-12-24T07:54:12Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/c8cd2c51f039eeab4843f6d9feeb02f05fe54a78) - `2026-12-24T05:07:28Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/e62ba65aa8789f305dfeef9ec4b0184688fbe39f) - `2026-12-24T01:46:39Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/7bf7fe6c450c66689eb6771574e7fe4990769bb8) - `2026-12-23T23:35:58Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-dotnet (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/5ff070d8c9b486441e357dea338dcd0b827c84eb) - `2026-12-24T07:52:19Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/d77856cbff6888261215f0db3ce674183a180a46) - `2026-12-24T07:03:38Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/f29766cf4d163d585ed2d464409925de73881706) - `2026-12-24T02:18:03Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/2b65e8804229fb636bc39e524243fe8672ea82fb) - `2026-12-23T23:47:33Z` - azure-sdk (@azure-sdk)

### Azure/azure-dev (4 commit(s), signal 129)

Tags: `human-authored, product:Azure AI, product:Azure SDK, release, release-language, samples, watchlist`

- Release: [azd-ext-azure-ai-agents_1.5.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.5.0) - `2026-12-24T06:14:31Z`
- [Add microsoft.foundry 1.5.0 to extension registry (#11238)](https://github.com/Azure/azure-dev/commit/57df1a3bb7332697aee7ef828921113790d5e36e) - `2026-12-24T06:56:49Z` - Hui Miao (@huimiu) - PR: [Add microsoft.foundry 1.5.0 to extension registry](https://github.com/Azure/azure-dev/pull/11238)
- [[azure.ai.agents] Registry update for 1.5.0 (#11237)](https://github.com/Azure/azure-dev/commit/3667d22e272dd834bcc9f8f1513e18454747e4ae) - `2026-12-24T06:32:16Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.agents] Registry update for 1.5.0](https://github.com/Azure/azure-dev/pull/11237)
- [Prepare Foundry extension releases for 2026-12-24 (#11236)](https://github.com/Azure/azure-dev/commit/2f3fa2a94a12c4b095cc57674fc5b9da27b47a72) - `2026-12-24T05:28:11Z` - Hui Miao (@huimiu) - PR: [Prepare Foundry extension releases for 2026-12-24](https://github.com/Azure/azure-dev/pull/11236)
- [Align `azd ai agent doctor` with Foundry endpoint validation (#11233)](https://github.com/Azure/azure-dev/commit/609219d99e56bf19e3353315cacb2d084fff7447) - `2026-12-24T04:20:55Z` - Wei Meng (@m5i-work) - PR: [Align `azd ai agent doctor` with Foundry endpoint validation](https://github.com/Azure/azure-dev/pull/11233)

### Azure-Samples/azure-monitor-lab (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Merge pull request #104 from Azure-Samples/integration](https://github.com/Azure-Samples/azure-monitor-lab/commit/e1232305d8eb628e68b1619452b3c660fc1a8caa) - `2026-12-23T21:54:00Z` - claestom (@claestom) - PR: [fix: handle optional customer apps and ensure post-deploy infrastructure readiness](https://github.com/Azure-Samples/azure-monitor-lab/pull/104)
- [test: remove hidden startup target fixture on Linux](https://github.com/Azure-Samples/azure-monitor-lab/commit/39f129ec9b1941f6ab20f9a1f23b755b2d7d772d) - `2026-12-23T21:46:46Z` - Tom Claes (@claestom) - PR: [fix: handle optional customer apps and ensure post-deploy infrastructure readiness](https://github.com/Azure-Samples/azure-monitor-lab/pull/104)
- [fix: preserve standalone Start Lab target fallback](https://github.com/Azure-Samples/azure-monitor-lab/commit/b0ae151e71ee935af4b32866cdd3296259085678) - `2026-12-23T21:35:51Z` - Tom Claes (@claestom) - PR: [fix: handle optional customer apps and ensure post-deploy infrastructure readiness](https://github.com/Azure-Samples/azure-monitor-lab/pull/104)
- [fix: start and verify lab infrastructure before post-deploy](https://github.com/Azure-Samples/azure-monitor-lab/commit/10765dfcff4561de76be1f9b5f6017ba1eb9c23a) - `2026-12-23T21:22:41Z` - Tom Claes (@claestom) - PR: [fix: handle optional customer apps and ensure post-deploy infrastructure readiness](https://github.com/Azure-Samples/azure-monitor-lab/pull/104)

### MicrosoftDocs/Advertising (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/ae5e27706fa6f91801627263422b49bb1659fdd9) - `2026-12-23T18:49:44Z` - Learn Build Service GitHub App
- [Remove "Platform" from name in title cards (#850)](https://github.com/MicrosoftDocs/Advertising/commit/529d79e473af9492b05083554fce8a0ae6739673) - `2026-12-23T18:48:42Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/04a36719dfbbbb4f6e43768d05e09fbe770ea9f8) - `2026-12-23T18:05:16Z` - Learn Build Service GitHub App
- [Update nav layout to cards (#849)](https://github.com/MicrosoftDocs/Advertising/commit/6d0d900259c6cea5345bda05b80b35ee1af406d4) - `2026-12-23T18:04:26Z` - Rick Garitta (@rgaritta)

### microsoft/playwright.dev (3 commit(s), signal 0)

Tags: `bot-only, docs`

- [chore(deps): bump es-toolkit from 1.52.0 to 1.54.0 (#2217)](https://github.com/microsoft/playwright.dev/commit/21504cd785a409c2360a6ff9c937e18d799ea6b7) - `2026-12-24T17:29:56Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump es-toolkit from 1.52.0 to 1.54.0](https://github.com/microsoft/playwright.dev/pull/2217)
- [feat(roll): roll to ToT Playwright (23-12-26) (#2218)](https://github.com/microsoft/playwright.dev/commit/e887d813a33c2d032084748e19da398ac395f64a) - `2026-12-24T17:29:34Z` - microsoft-playwright-automation[bot] (@microsoft-playwright-automation[bot]) - PR: [feat(roll): roll to ToT Playwright (roll/next-23-12-26)](https://github.com/microsoft/playwright.dev/pull/2218)
- [chore(deps): bump postcss-selector-parser from 7.1.7 to 7.2.1 (#2219)](https://github.com/microsoft/playwright.dev/commit/1676ecf47b70089ff2c4929f241e1a2e315d9b90) - `2026-12-24T17:29:08Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump postcss-selector-parser from 7.1.7 to 7.2.1](https://github.com/microsoft/playwright.dev/pull/2219)

### Azure-Samples/portability-patterns-library (3 commit(s), signal 43)

Tags: `human-authored, samples`

- [Order Management sample: optional shared workload identity (#57)](https://github.com/Azure-Samples/portability-patterns-library/commit/e9254252c0b202329cfbb63fa1478c098cb312cc) - `2026-12-24T13:08:50Z` - Javeed Ashraf (@javeedashraf) - PR: [Order Management sample: optional shared workload identity](https://github.com/Azure-Samples/portability-patterns-library/pull/57)
- [Merge pull request #68 from Azure-Samples/dependabot/nuget/samples/Or…](https://github.com/Azure-Samples/portability-patterns-library/commit/02a5a12c4c517cb200281b0b37b17a475ba25528) - `2026-12-24T08:43:26Z` - Shriyansh Singh Sengar (@sshriyansh) - PR: [Bump the nuget group with 5 updates](https://github.com/Azure-Samples/portability-patterns-library/pull/68)
- [Bump the nuget group with 5 updates](https://github.com/Azure-Samples/portability-patterns-library/commit/3aaccfa9851e559b0f640f52c1e8df207a17ab32) - `2026-12-24T04:09:23Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the nuget group with 5 updates](https://github.com/Azure-Samples/portability-patterns-library/pull/68)

### Azure-Samples/pizza-mcp-agents (3 commit(s), signal 18)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump lodash from 4.17.21 to 4.18.1 in /src/pizza-api (#206)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/833411c445b46dfc9d9f05a662c0940c67f37b7d) - `2026-12-24T08:04:10Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump lodash from 4.17.21 to 4.18.1 in /src/pizza-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/206)
- [chore(deps): bump minimatch from 3.1.2 to 3.1.5 in /src/pizza-api (#207)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/64521d8286d169bee9b58674ee60844b9c6ec614) - `2026-12-24T08:03:59Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump minimatch from 3.1.2 to 3.1.5 in /src/pizza-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/207)
- [chore(deps): bump github/codeql-action/upload-sarif (#208)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/cce9afed24e8545b3c03960afc860b85119e6cfb) - `2026-12-24T08:03:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump github/codeql-action/upload-sarif from 4.39.6 to 4.39.7 in the github-actions group](https://github.com/Azure-Samples/pizza-mcp-agents/pull/208)

### MicrosoftDocs/azure-docs-sdk-python (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/4cfe5a55984c264a65233d751cf5110ae6def1ac) - `2026-12-24T07:40:20Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/63fe2fb70b58f06bba72598eaa97c4ed782e0d3d) - `2026-12-24T03:45:36Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/58c4db6514729e6c07ccd5f2d9288da9d5b04f3c) - `2026-12-23T23:05:40Z` - azure-sdk (@azure-sdk)

### dotnet/docs-maui (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Remove a repeated word in the MAUI secure storage migration docs (#3713)](https://github.com/dotnet/docs-maui/commit/8b06656ae9cba4dafc4b8fbdb6ad3fbafda34e05) - `2026-12-24T07:39:01Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Remove a repeated word in the MAUI secure storage migration docs](https://github.com/dotnet/docs-maui/pull/3713)
- [Fix spelling in the MAUI map zoom docs (#3711)](https://github.com/dotnet/docs-maui/commit/5329a97152fe50d72172dfadef97014a0ae03e17) - `2026-12-23T19:20:58Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Fix spelling in the MAUI map zoom docs](https://github.com/dotnet/docs-maui/pull/3711)
- [Fix IP address spelling in MAUI Android setup docs (#3710)](https://github.com/dotnet/docs-maui/commit/e9f15511f8b7bf926f83427cc1ed3beb1f03c256) - `2026-12-23T19:20:24Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Fix IP address spelling in MAUI Android setup docs](https://github.com/dotnet/docs-maui/pull/3710)

### Azure/azure-sdk-for-js (3 commit(s), signal 88)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [[js-sdk-release-tool] Fix formatting in changelog to ensure proper sp…](https://github.com/Azure/azure-sdk-for-js/commit/5edd3a31f7ab8fb31da85213b00d3db54599e1fa) - `2026-12-24T07:07:41Z` - Kyle Zhang (@skywing918) - PR: [[js-sdk-release-tool] Fix formatting in changelog to ensure proper spacing for API version entries](https://github.com/Azure/azure-sdk-for-js/pull/41234)
- [[js release tool]: Remove the RLC path from the JS release tool (#39739)](https://github.com/Azure/azure-sdk-for-js/commit/d6ed2469caee89c7dd90c3d9f70eb77351696c7f) - `2026-12-24T06:44:50Z` - Kyle Zhang (@skywing918) - PR: [[js release tool]: Remove the RLC path from the JS release tool](https://github.com/Azure/azure-sdk-for-js/pull/39739)
- [Sync eng/common directory with azure-sdk-tools for PR 17916 (#41226)](https://github.com/Azure/azure-sdk-for-js/commit/55a81fc3fd48c997df395088e0ea15c3369bb7dc) - `2026-12-23T19:09:23Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17916](https://github.com/Azure/azure-sdk-for-js/pull/41226)

### microsoftgraph/microsoft-graph-docs-contrib (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Microsoft Graph, watchlist`

- [Merge pull request #10147 from microsoftgraph/main639336696753941911s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/a1634c2bcf8f9b9637479d061f12f70094d67c2b) - `2026-12-24T00:41:44Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10147)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/044e825d3a900fefe3c20c5f84ccb8bf25eb7869) - `2026-12-24T00:41:11Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10147)
- [Merge pull request #30151 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/a93c0c1c36ee926bbe3928bd13d3e9030727b74a) - `2026-12-24T00:34:53Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10147)

### Azure-Samples/communication-services-web-chat-hero (3 commit(s), signal 43)

Tags: `human-authored, samples`

- [Merge pull request #219 from Azure-Samples/fix/icm-928204571-node24-s…](https://github.com/Azure-Samples/communication-services-web-chat-hero/commit/b784083f5ae1b19cf2c56f41b20b8357fa0fad0f) - `2026-12-23T22:52:54Z` - mgamis-msft (@mgamis-msft) - PR: [fix(ci): restrict Node.js selectors to ^24.22.1](https://github.com/Azure-Samples/communication-services-web-chat-hero/pull/219)
- [fix(ci): pin actions to full commit SHAs](https://github.com/Azure-Samples/communication-services-web-chat-hero/commit/69c28fd9f56d27a502a46a50f94622a615ecda70) - `2026-12-23T19:40:27Z` - mgamis-msft (@mgamis-msft) - PR: [fix(ci): restrict Node.js selectors to ^24.22.1](https://github.com/Azure-Samples/communication-services-web-chat-hero/pull/219)
- [fix(ci): restrict Node.js selectors to ^24.22.1](https://github.com/Azure-Samples/communication-services-web-chat-hero/commit/49ef5ba4f07e01366047eb8e14c52462245ff25c) - `2026-12-23T19:26:40Z` - mgamis-msft (@mgamis-msft) - PR: [fix(ci): restrict Node.js selectors to ^24.22.1](https://github.com/Azure-Samples/communication-services-web-chat-hero/pull/219)

### MicrosoftDocs/SupportArticles-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/a9d6ca237771d3c7c609cfebc5c153e8b0b60bd4) - `2026-12-23T22:06:33Z` - Learn Build Service GitHub App
- [Merge pull request #13155 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/ecf577a1abfa0a20ff552b49d1e1125b320d808d) - `2026-12-23T22:04:39Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [AB#13704: Azure content clean-up - AKS - Batch 12 (#13056)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/c451582de77dffd5e892fd553c8c2d305fe4724d) - `2026-12-23T19:56:00Z` - Ryan Berg (@ryanberg-aquent)

### Azure-Samples/Azure-PostgreSQL-Resiliency-Architecture (3 commit(s), signal 43)

Tags: `human-authored, samples`

- [Fix image syntax in README for regional outage test](https://github.com/Azure-Samples/Azure-PostgreSQL-Resiliency-Architecture/commit/85bbcead5d32b19de82a1bb37d08142b7076ff23) - `2026-12-23T19:51:48Z` - Gauri Kasar (@gaurikasar)
- [Add testing scenarios for resiliency setup](https://github.com/Azure-Samples/Azure-PostgreSQL-Resiliency-Architecture/commit/130116dbd12274831de4063ededd1fc377729645) - `2026-12-23T19:50:52Z` - Gauri Kasar (@gaurikasar)
- [Regional testing image](https://github.com/Azure-Samples/Azure-PostgreSQL-Resiliency-Architecture/commit/3e333f4c08cf3f995053dd9a70aaccca7dcdb282) - `2026-12-23T19:34:19Z` - Gauri Kasar (@gaurikasar)

### Azure-Samples/Sentinel-For-SAP-Community (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #14 from Azure-Samples/dependabot/github_actions/g…](https://github.com/Azure-Samples/Sentinel-For-SAP-Community/commit/9827d35f714dc3c1cde8322267cae6cdfa26a770) - `2026-12-24T10:45:22Z` - Martin Pankraz (@MartinPankraz) - PR: [Bump the github-actions group across 1 directory with 4 updates](https://github.com/Azure-Samples/Sentinel-For-SAP-Community/pull/14)
- [fieldglass connector added](https://github.com/Azure-Samples/Sentinel-For-SAP-Community/commit/f759ed6f71671ce88c64174d033952d2bb8be7ce) - `2026-12-24T10:44:58Z` - MartinPankraz (@MartinPankraz)

### microsoft/data-security-team-tech-time (2 commit(s), signal 102)

Tags: `human-authored, security, training, watchlist`

- [Merge pull request #11 from microsoft/rodneymhungu-copilot-writing-bu…](https://github.com/microsoft/data-security-team-tech-time/commit/7132c7fd6eb48b9744a449d681d1ba72a68c54d3) - `2026-12-24T08:58:59Z` - Rodney Mhungu (@rodneymhungu) - PR: [Add writing rules and word budgets for Copilot-authored labs](https://github.com/microsoft/data-security-team-tech-time/pull/11)
- [Add writing rules and word budgets for Copilot-authored labs](https://github.com/microsoft/data-security-team-tech-time/commit/196c067e3b6ddfbd83a138eae31be1bc88e342bb) - `2026-12-24T08:39:31Z` - Rodney Mhungu (@rodneymhungu) - PR: [Add writing rules and word budgets for Copilot-authored labs](https://github.com/microsoft/data-security-team-tech-time/pull/11)

### Azure/azure-sdk-for-go (2 commit(s), signal 117)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [sdk/resourcemanager/saas/armsaas/v0.7.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/saas/armsaas/v0.7.1) - `2026-12-24T09:12:20Z`
- Release: [sdk/resourcemanager/network/armnetwork/v13.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/network/armnetwork/v13.0.0) - `2026-12-24T06:24:04Z`
- [Deprecate armsaas in favor of armmarketplacesaas (#28288)](https://github.com/Azure/azure-sdk-for-go/commit/6381219e8bcd0a1f32e9daad06b60fdcd24e3fc1) - `2026-12-24T08:20:08Z` - ZiWei Chen (@kazrael2119) - PR: [Deprecate armsaas in favor of armmarketplacesaas](https://github.com/Azure/azure-sdk-for-go/pull/28288)
- [Configurations:  'specification/network/resource-manager/Microsoft.Ne…](https://github.com/Azure/azure-sdk-for-go/commit/5ef64e1fb52916d9ffbc52f147969e056406a771) - `2026-12-24T05:42:10Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/network/armnetwork]-generated-from-SDK Generation - Go-7213549](https://github.com/Azure/azure-sdk-for-go/pull/28289)

### Azure/azure-sdk-for-net (2 commit(s), signal 77)

Tags: `bot-only, docs, product:Azure SDK, release, release-language, watchlist`

- Release: [Azure.ResourceManager.Chaos_1.2.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Chaos_1.2.0) - `2026-12-24T07:38:30Z`
- Release: [Azure.ResourceManager.ContainerService_1.11.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ContainerService_1.11.0) - `2026-12-24T06:47:36Z`
- [Increment package version after release of Azure.ResourceManager.Cont…](https://github.com/Azure/azure-sdk-for-net/commit/f5431f6eb6bf5301a90f420c4e06295db9496903) - `2026-12-24T08:08:10Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for containerservice releases](https://github.com/Azure/azure-sdk-for-net/pull/65883)
- [Increment package version after release of Azure.ResourceManager.Chao…](https://github.com/Azure/azure-sdk-for-net/commit/8784eecd04a57adec1056a079babf6dd1a6b06d6) - `2026-12-24T08:08:00Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for chaos releases](https://github.com/Azure/azure-sdk-for-net/pull/65885)

### Azure/azure-sdk-for-python (2 commit(s), signal 67)

Tags: `bot-only, docs, product:Azure SDK, release, watchlist`

- Release: [azure-mgmt-network_34.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-network_34.0.0) - `2026-12-24T07:10:43Z`
- Release: [azure-mgmt-quota_3.1.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-quota_3.1.0b1) - `2026-12-24T06:34:31Z`
- [Configurations:  'specification/network/resource-manager/Microsoft.Ne…](https://github.com/Azure/azure-sdk-for-python/commit/57e33c3651516da481ac3f1f9a7297384deab0bc) - `2026-12-24T05:41:56Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-mgmt-network]-generated-from-SDK Generation - Python-7213547](https://github.com/Azure/azure-sdk-for-python/pull/50513)
- [Sync eng/common for Tools PR 17916 (#50534)](https://github.com/Azure/azure-sdk-for-python/commit/d02c6ebe4c1fd084fcd2cfa23f0d9bb629076513) - `2026-12-23T19:11:33Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17916](https://github.com/Azure/azure-sdk-for-python/pull/50534)

### MicrosoftDocs/azure-docs-sdk-node (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/f5ffa3a29098f36463d3ad08ddc2da13c409d3aa) - `2026-12-24T01:41:01Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/47631f95d7c453cc52d254952832c34b7724e3d9) - `2026-12-23T23:03:47Z` - azure-sdk (@azure-sdk)

### Azure/AI-Landing-Zones (2 commit(s), signal 87)

Tags: `docs, human-authored, product:Azure AI, release-language, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/537199830defd528fb92f22d542fd968ffb431db) - `2026-12-24T00:20:27Z` - github-actions[bot] (@github-actions[bot])
- [Merge pull request #200 from Azure/feature/agent-lz-docs-release-gate](https://github.com/Azure/AI-Landing-Zones/commit/b03581770f2244ba512ae27716ccb0be7c875048) - `2026-12-23T21:40:33Z` - Paulo Lacerda (@placerda) - PR: [Add a Release gate for documentation of unreleased behavior](https://github.com/Azure/AI-Landing-Zones/pull/200)

### dotnet/blazor-samples (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump the github-actions group with 2 updates (#705)](https://github.com/dotnet/blazor-samples/commit/8040f39ce264cfee883cda00dcab623857f4b3b3) - `2026-12-24T17:44:09Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 2 updates](https://github.com/dotnet/blazor-samples/pull/705)

### microsoft/amplifier-module-tool-filesystem (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix(read_file): clarify staged image output text to avoid contradicti…](https://github.com/microsoft/amplifier-module-tool-filesystem/commit/df12181a77e002b52897f0c7dee9a6c2ee83e45e) - `2026-12-24T17:03:49Z` - Brian Krabach (@bkrabach) - PR: [fix(read_file): clarify staged image output text to avoid contradicting delivered pixels](https://github.com/microsoft/amplifier-module-tool-filesystem/pull/25)

### dotnet/docs-actions (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump the github-actions group with 3 updates (#66)](https://github.com/dotnet/docs-actions/commit/c9407789f4fc1ba6232e79512d41713a5ce14c0c) - `2026-12-24T16:44:12Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 3 updates](https://github.com/dotnet/docs-actions/pull/66)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/66208e52e0779ed5e22ccf46f8575255d9bd02fc) - `2026-12-24T13:16:41Z` - docsreference@microsoft.com

### MicrosoftDocs/webview2-winrt-reference (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [WebView2: Update documentation for 160.0.4443.33 (#156)](https://github.com/MicrosoftDocs/webview2-winrt-reference/commit/66285dbc715b5c69e2545f0b4538523d5caa2705) - `2026-12-24T07:26:29Z` - vootlasaichandu (@vootlasaichandu) - PR: [WebView2: Update documentation for 160.0.4443.33](https://github.com/MicrosoftDocs/webview2-winrt-reference/pull/156)

### MicrosoftDocs/webview2-win32-reference (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [WebView2: Update documentation for 160.0.4443.33 (#177)](https://github.com/MicrosoftDocs/webview2-win32-reference/commit/760428d57611dbae4e68029082d62d2f2e620298) - `2026-12-24T07:25:57Z` - vootlasaichandu (@vootlasaichandu) - PR: [WebView2: Update documentation for 160.0.4443.33](https://github.com/MicrosoftDocs/webview2-win32-reference/pull/177)

### microsoft/PowerBI-visuals-PowerKPIMatrix (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Fix hyperlink/image/sort order matched to wrong category level after …](https://github.com/microsoft/PowerBI-visuals-PowerKPIMatrix/commit/00ceefaf6e2c5672183a24450f984139aa38c4f3) - `2026-12-24T07:08:07Z` - urielniazov (@urielniazov) - PR: [Fix hyperlink/image/sort order matched to wrong category level after re-adding a field](https://github.com/microsoft/PowerBI-visuals-PowerKPIMatrix/pull/84)

### dotnet/AspNetCore.Docs (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump the github-actions group with 2 updates (#38365)](https://github.com/dotnet/AspNetCore.Docs/commit/6c5f639f8bdb206bb21f9cc2fee96b9eb3affdf3) - `2026-12-24T05:13:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 2 updates](https://github.com/dotnet/AspNetCore.Docs/pull/38365)

### microsoft/terraform-provider-azuredevops (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [`azuredevops_group` - Fix Entra ID groups not found when `project_id`…](https://github.com/microsoft/terraform-provider-azuredevops/commit/3e937fb174725d6c6017d3d7c2d9713c42782b4c) - `2026-12-24T03:39:47Z` - v-kenntan (@v-kenntan) - PR: [`azuredevops_group` - Fix Entra ID groups not found when `project_id is set](https://github.com/microsoft/terraform-provider-azuredevops/pull/1642)

### Azure/AzPolicyLens (1 commit(s), signal 126)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [v3.0.0](https://github.com/Azure/AzPolicyLens/releases/tag/v3.0.0) - `2026-12-24T00:50:47Z`
- [[feature] Add built-in policy version comparison and token renewal fo…](https://github.com/Azure/AzPolicyLens/commit/a10d6ffb3ffb4c84603a6453def6168992dcbe71) - `2026-12-24T00:45:00Z` - Tao Yang (@taoyangcloud) - PR: [[feature] Add built-in policy version comparison and token renewal for v3.0.0](https://github.com/Azure/AzPolicyLens/pull/44)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/569cffea6905ab4f25109c7fde70ddc2f9511186) - `2026-12-23T23:17:25Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/Console-Docs (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Document more APIs and exclusions for the Low<->Medium IL boundary (#…](https://github.com/MicrosoftDocs/Console-Docs/commit/5c46b8d1579738ee9a6a442eb0b120f318470569) - `2026-12-23T23:12:16Z` - Dustin L. Howett (@DHowett) - PR: [Document more APIs and exclusions for the Low<->Medium IL boundary](https://github.com/MicrosoftDocs/Console-Docs/pull/362)

### dotnet/docs-mobile (1 commit(s), signal 41)

Tags: `bot-only, dependency-noise, docs, security, watchlist`

- [Bump step-security/harden-runner from 2.24.0 to 2.24.1 (#169)](https://github.com/dotnet/docs-mobile/commit/14c561216bdc704230394478a9b06f75d43a404a) - `2026-12-23T22:48:18Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump step-security/harden-runner from 2.24.0 to 2.24.1](https://github.com/dotnet/docs-mobile/pull/169)

### Azure/azure-sdk-for-cpp (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17916 (#7632)](https://github.com/Azure/azure-sdk-for-cpp/commit/be0cc8b6e4a729e74ca55c07b1b7d46a4820f3d9) - `2026-12-23T19:13:51Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17916](https://github.com/Azure/azure-sdk-for-cpp/pull/7632)

### Azure/azure-sdk-for-rust (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Sync eng/common directory with azure-sdk-tools for PR 17916 (#5831)](https://github.com/Azure/azure-sdk-for-rust/commit/6bcb3593354d1f5c285929a5c7e3bf31e7fa4d5c) - `2026-12-23T19:09:40Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17916](https://github.com/Azure/azure-sdk-for-rust/pull/5831)

### Azure/azure-sdk (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17916 (#10526)](https://github.com/Azure/azure-sdk/commit/8f29539f914f998d4c7a3514e5a0bb2722d8c01b) - `2026-12-23T19:09:31Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17916](https://github.com/Azure/azure-sdk/pull/10526)

</details>
