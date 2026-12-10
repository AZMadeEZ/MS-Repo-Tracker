# Microsoft Ecosystem Daily Brief - 2026-12-10

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-10 04:18 UTC - Window: 30.1h from 2026-12-08 22:10 UTC to 2026-12-10 04:18 UTC.
> 110 repo(s) moved - 715 commit(s) - 28 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 28 release item(s) were detected during the window.
- Security-related changes appeared in Azure/azure-sdk-for-java, MicrosoftDocs/learn, MicrosoftDocs/windowsserverdocs.
- Start with human-authored changes in Azure/azure-sdk-for-java, MicrosoftDocs/learn, MicrosoftDocs/windowsserverdocs, dotnet/docs.
- 113 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16807 |
| Repositories after filters | 2489 |
| `pushed_at` candidates | 180 |
| Enrichment candidates | 180 |
| Repositories with movement | 110 |
| Default-branch commits | 715 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | security_fix | human | low | [[Identity] Remove GitHubActionsCredential](https://github.com/Azure/azure-sdk-for-java/pull/51468) | `2026-12-10T00:51:08Z` |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 100 | security_fix | human | low | [Publish Sovereignty Module 10: Operational resilience, security, and …](https://github.com/MicrosoftDocs/learn/commit/b547a016a187d4edbbca7b154fc648e0c867d2a6) | `2026-12-09T23:16:37Z` |
| [MicrosoftDocs/windowsserverdocs](https://github.com/MicrosoftDocs/windowsserverdocs) | 100 | security_fix | human | low | [Remove secret-like values from security samples](https://github.com/MicrosoftDocs/windowsserverdocs/commit/e7fec8db01bfac5ce847a22039b539f605a774ac) | `2026-12-09T22:16:33Z` |
| [dotnet/docs](https://github.com/dotnet/docs) | 100 | security_fix | human | low | [Add CA3005 to the Security rules table](https://github.com/dotnet/docs/pull/57171) | `2026-12-09T21:14:32Z` |
| [Azure/AppConfiguration](https://github.com/Azure/AppConfiguration) | 100 | release | human | low | [Add release notes for K8s Provider v2.6.9](https://github.com/Azure/AppConfiguration/pull/1190) | `2026-12-10T04:06:00Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1) | `2026-12-10T03:20:43Z` |
| [MicrosoftDocs/sysinternals](https://github.com/MicrosoftDocs/sysinternals) | 100 | release | human | low | [December 2026 Sysinternals release](https://github.com/MicrosoftDocs/sysinternals/pull/1032) | `2026-12-09T23:58:21Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | unknown | low | [horizondb 1.0.0b14](https://github.com/Azure/azure-cli-extensions/releases/tag/horizondb-1.0.0b14) | `2026-12-09T23:25:28Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | human | low | [[Release] Update index.json for extension [ horizondb-1.0.0b14 ]](https://github.com/Azure/azure-cli-extensions/commit/c2dba96884407b6beaecd0c31cbe727239c93ac7) | `2026-12-09T23:24:26Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 100 | release | human | low | [Update for azd release 1.40.2](https://github.com/Azure/homebrew-azd/commit/af49f1bd3261a49f28c7f732d3ea78c5f757edf0) | `2026-12-09T23:10:09Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 100 | release | unknown | low | [azure-dev-cli_1.40.2](https://github.com/Azure/azure-dev/releases/tag/azure-dev-cli_1.40.2) | `2026-12-09T23:04:09Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 100 | release | human | low | [Increment Cosmos release versions only](https://github.com/Azure/azure-sdk-for-rust/pull/5772) | `2026-12-09T22:27:04Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-appconfiguration-provider_2.6.0b2](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-appconfiguration-provider_2.6.0b2) | `2026-12-09T21:36:11Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 100 | release | human | low | [Update for azd release 1.40.2-daily.7163037](https://github.com/Azure/homebrew-azd/commit/9316fb1bc6e250a42d101eaaf1e086807d38ce15) | `2026-12-09T21:19:21Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure.resourcemanager+azure-resourcemanager-resourcehealth_1.1.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-resourcehealth_1.1.0) | `2026-12-09T20:58:20Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 134 | 52 | 179 | 22 | 1 | [[Identity] Remove GitHubActionsCredential](https://github.com/Azure/azure-sdk-for-java/pull/51468); [Add release notes for K8s Provider v2.6.9](https://github.com/Azure/AppConfiguration/pull/1190); [Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1) |
| Unmapped Activity | 49 | 28 | 78 | 4 | 1 | [Publish Sovereignty Module 10: Operational resilience, security, and …](https://github.com/MicrosoftDocs/learn/commit/b547a016a187d4edbbca7b154fc648e0c867d2a6); [December 2026 Sysinternals release](https://github.com/MicrosoftDocs/sysinternals/pull/1032); [v0.1.4](https://github.com/microsoft/fabric-analytics-roadshow-lab/releases/tag/v0.1.4) |
| .NET | 22 | 13 | 38 | 2 | 1 | [Add CA3005 to the Security rules table](https://github.com/dotnet/docs/pull/57171); [.NET 10.0.16](https://github.com/dotnet/runtime/releases/tag/v10.0.16); [.NET 10.0.16](https://github.com/dotnet/efcore/releases/tag/v10.0.16) |
| Identity | 14 | 4 | 14 | 0 | 0 | [fix(daily-summary): prevent duplicate sends from stale claims](https://github.com/microsoft/entrabot/pull/191); [Learn Editor: Update reference-sla-performance.md](https://github.com/MicrosoftDocs/entra-docs/commit/e6a7665b896f16d56fe98186038e58163759c30a); [Learn Editor: Update reference-sla-performance.md](https://github.com/MicrosoftDocs/entra-docs/commit/7e624cad8cd7a43385249cd623d7abd5c5efcca8) |
| PowerShell | 12 | 4 | 12 | 0 | 0 | [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/b04b67d94a6e7582c8f395ca7abda6328d5419c0); [Human review required for draft content: Manage FedRAMP compliance se…](https://github.com/MicrosoftDocs/power-platform/commit/df994913ec797a352533b816f660dffe1f04210c); [Assign storage access to managed identities of Cost Management exports](https://github.com/microsoft/finops-toolkit/pull/2440) |
| Microsoft Graph | 8 | 4 | 14 | 0 | 0 | [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10132); [feat: confirm resolved OpenAPI download URLs](https://github.com/microsoft/kiota/pull/8716); [test: add deserialization boundary assurance](https://github.com/microsoft/kiota/pull/8699) |
| Windows | 6 | 3 | 7 | 0 | 1 | [Remove secret-like values from security samples](https://github.com/MicrosoftDocs/windowsserverdocs/commit/e7fec8db01bfac5ce847a22039b539f605a774ac); [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/5f46f30b9a07ccdf588a7ccd6897fff9dc1bb556); [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/dfe41ec0fce18ec8c39041c43fa473c4121ce58a) |
| Developer Tools | 4 | 1 | 5 | 0 | 0 | [Add cross-references to debugging user guide](https://github.com/microsoft/vscode-docs/pull/10863); [docs(enterprise): document AllowedExtensions GPO and Windows Registry formats](https://github.com/microsoft/vscode-docs/pull/10811); [Update Vue tutorial Peek Definition steps to match screenshot](https://github.com/microsoft/vscode-docs/pull/10837) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [Security-related change: [Identity] Remove GitHubActionsCredential](https://github.com/Azure/azure-sdk-for-java/pull/51468) |
| 2 | [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | [Security-related change: Publish Sovereignty Module 10: Operational resilience, security, and …](https://github.com/MicrosoftDocs/learn/commit/b547a016a187d4edbbca7b154fc648e0c867d2a6) |
| 3 | [MicrosoftDocs/windowsserverdocs](https://github.com/MicrosoftDocs/windowsserverdocs) | [Security-related change: Remove secret-like values from security samples](https://github.com/MicrosoftDocs/windowsserverdocs/commit/e7fec8db01bfac5ce847a22039b539f605a774ac) |
| 4 | [dotnet/docs](https://github.com/dotnet/docs) | [Security-related change: Add CA3005 to the Security rules table](https://github.com/dotnet/docs/pull/57171) |
| 5 | [Azure/AppConfiguration](https://github.com/Azure/AppConfiguration) | [Release activity: Add release notes for K8s Provider v2.6.9](https://github.com/Azure/AppConfiguration/pull/1190) |
| 6 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Release activity: Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1) |
| 7 | [MicrosoftDocs/sysinternals](https://github.com/MicrosoftDocs/sysinternals) | [Release activity: December 2026 Sysinternals release](https://github.com/MicrosoftDocs/sysinternals/pull/1032) |
| 8 | [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [Release activity: horizondb 1.0.0b14](https://github.com/Azure/azure-cli-extensions/releases/tag/horizondb-1.0.0b14) |

## Noise and Automation

- 113 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure/azure-sdk-for-go, Azure/azure-sdk-for-js, Azure/azure-sdk, microsoftgraph/msgraph-snippets-typescript, microsoft/aspire-samples.
- Noise mix: Docs: 60, Dependency: 38, SDK: 5, CI/Infra: 4, Sample: 3, Automation: 1, Fix: 1, Training: 1.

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
| Count batches | 6 |
| Detail batches | 4 |
| Repos counted | 180 |
| Repos enriched | 110 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 175 | docs, human-authored, product:Azure SDK, release, release-language, security, watchlist |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 150 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 136 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 134 | docs, human-authored, release, release-language, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 133 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 133 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 129 | human-authored, product:Azure AI, release, release-language, samples, watchlist |
| [dotnet/docs](https://github.com/dotnet/docs) | 126 | docs, human-authored, product:Azure SDK, release-language, security, watchlist |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 124 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 120 | docs, human-authored, release, watchlist |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 119 | docs, human-authored, security, watchlist |
| [Azure/certlc](https://github.com/Azure/certlc) | 118 | human-authored, release, training, watchlist |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 110 | docs, human-authored, product:Azure SDK, release-language, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | docs, human-authored, release-language, watchlist |
| [MicrosoftDocs/windowsserverdocs](https://github.com/MicrosoftDocs/windowsserverdocs) | 108 | docs, human-authored, security, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 175 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 150 | products: Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 136 | products: Azure SDK; orgs: Azure; keywords: release, sdk |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 134 | orgs: Azure; keywords: release |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 133 | products: Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 133 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: sdk |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 129 | products: Azure AI; orgs: Azure; keywords: agent, copilot, foundry, release |
| [dotnet/docs](https://github.com/dotnet/docs) | 126 | products: Azure SDK; keywords: sdk, security |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 124 | products: Azure SDK; orgs: Azure; keywords: sdk |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 120 | orgs: Azure |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 119 | orgs: MicrosoftDocs; keywords: security |
| [Azure/certlc](https://github.com/Azure/certlc) | 118 | orgs: Azure |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 110 | products: Azure SDK; keywords: sdk |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | orgs: MicrosoftDocs |
| [MicrosoftDocs/windowsserverdocs](https://github.com/MicrosoftDocs/windowsserverdocs) | 108 | orgs: MicrosoftDocs; keywords: security |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1) | `2026-12-10T03:20:43Z` |
| [microsoft/jaz](https://github.com/microsoft/jaz) | [v1.0.8](https://github.com/microsoft/jaz/releases/tag/v1.0.8) | `2026-12-10T00:43:57Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [horizondb 1.0.0b14](https://github.com/Azure/azure-cli-extensions/releases/tag/horizondb-1.0.0b14) | `2026-12-09T23:25:28Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azure-dev-cli_1.40.2](https://github.com/Azure/azure-dev/releases/tag/azure-dev-cli_1.40.2) | `2026-12-09T23:04:09Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-appconfiguration-provider_2.6.0b2](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-appconfiguration-provider_2.6.0b2) | `2026-12-09T21:36:11Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-resourcehealth_1.1.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-resourcehealth_1.1.0) | `2026-12-09T20:58:20Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-netapp_2.7.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-netapp_2.7.0) | `2026-12-09T20:36:24Z` |
| [microsoft/fabric-analytics-roadshow-lab](https://github.com/microsoft/fabric-analytics-roadshow-lab) | [v0.1.4](https://github.com/microsoft/fabric-analytics-roadshow-lab/releases/tag/v0.1.4) | `2026-12-09T15:59:06Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-resourcehealth_5.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-resourcehealth_5.1.0) | `2026-12-09T14:17:30Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release v5.1028.1](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1028.1) | `2026-12-09T14:07:06Z` |
| [Azure/certlc](https://github.com/Azure/certlc) | [v2.0.0 – LAB modernization](https://github.com/Azure/certlc/releases/tag/v2.0.0) | `2026-12-09T13:47:22Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-dataprotection_1.7.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-dataprotection_1.7.0) | `2026-12-09T09:16:32Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.DataProtectionBackup_1.10.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.DataProtectionBackup_1.10.0) | `2026-12-09T08:31:30Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [cdn 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/cdn-1.0.0) | `2026-12-09T05:45:53Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [eng/tools/generator/v0.4.19](https://github.com/Azure/azure-sdk-for-go/releases/tag/eng/tools/generator/v0.4.19) | `2026-12-09T05:39:03Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.ContainerRegistry_1.5.0-beta.5](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ContainerRegistry_1.5.0-beta.5) | `2026-12-09T05:13:27Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.3) | `2026-12-09T04:46:59Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-compute_39.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-compute_39.1.0) | `2026-12-09T03:09:30Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-dataprotection_2.3.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-dataprotection_2.3.0) | `2026-12-09T02:36:24Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-compute-bulkaction_1.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-compute-bulkaction_1.0.0) | `2026-12-09T02:25:21Z` |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | [SimpleChat 1.0.116](https://github.com/microsoft/simplechat/releases/tag/v1.0.116) | `2026-12-09T00:27:37Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_data_cosmos@1.1.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos%401.1.1) | `2026-12-09T00:23:16Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_data_cosmos_driver@1.1.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_driver%401.1.1) | `2026-12-09T00:23:05Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_data_cosmos_macros@1.2.0-beta.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_macros%401.2.0-beta.1) | `2026-12-09T00:22:54Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | [.NET 10.0.16](https://github.com/dotnet/runtime/releases/tag/v10.0.16) | `2026-12-08T23:45:18Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 5 |
| category_changed | 0 |
| default_branch_changed | 1 |
| fork_changed | 0 |
| new_repos | 6 |
| removed_repos | 0 |

## Recently Created Repositories

| Repository | Category | Created |
| --- | --- | --- |
| [MicrosoftLearning/FBC_AI_Workforce_Accelerator](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator) | training | `2026-12-10T02:45:53Z` |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 69 |
| samples | 34 |
| training | 7 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 27 |
| Azure | 25 |
| microsoft | 25 |
| Azure-Samples | 12 |
| dotnet | 12 |
| MicrosoftLearning | 4 |
| OfficeDev | 3 |
| microsoftgraph | 2 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 175 | docs | 27 | 3 | `2026-12-10T03:20:20Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 150 | docs | 30 | 4 | `2026-12-10T02:28:12Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 136 | docs | 11 | 3 | `2026-12-10T02:28:22Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 134 | docs | 9 | 3 | `2026-12-09T23:24:26Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 133 | docs | 18 | 4 | `2026-12-10T02:28:17Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 133 | docs | 18 | 1 | `2026-12-10T02:28:07Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 129 | samples | 4 | 1 | `2026-12-10T02:19:58Z` |
| [dotnet/docs](https://github.com/dotnet/docs) | 126 | docs | 16 | 0 | `2026-12-09T21:14:32Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 124 | docs | 9 | 1 | `2026-12-10T04:02:00Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 120 | docs | 5 | 1 | `2026-12-10T03:35:45Z` |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 119 | docs | 19 | 0 | `2026-12-09T23:35:46Z` |
| [Azure/certlc](https://github.com/Azure/certlc) | 118 | training | 3 | 1 | `2026-12-09T15:45:26Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | docs | 32 | 0 | `2026-12-09T23:08:52Z` |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 110 | docs | 25 | 0 | `2026-12-10T03:03:09Z` |
| [MicrosoftDocs/windowsserverdocs](https://github.com/MicrosoftDocs/windowsserverdocs) | 108 | docs | 8 | 0 | `2026-12-09T23:33:54Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 105 | docs | 67 | 1 | `2026-12-10T04:05:51Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs | 38 | 0 | `2026-12-09T23:05:01Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 100 | docs | 28 | 0 | `2026-12-09T23:37:38Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 96 | docs | 21 | 0 | `2026-12-09T23:37:03Z` |
| [dotnet/efcore](https://github.com/dotnet/efcore) | 94 | docs | 14 | 1 | `2026-12-10T01:47:09Z` |

## Repository Details

### dotnet/runtime (67 commit(s), signal 105)

Tags: `docs, human-authored, release`

- Release: [.NET 10.0.16](https://github.com/dotnet/runtime/releases/tag/v10.0.16) - `2026-12-08T23:45:18Z`
- [Update interop tests that use C++ exceptions (#139008)](https://github.com/dotnet/runtime/commit/863e6193796065dcd05605358e64d5eed29bc36c) - `2026-12-10T04:05:51Z` - Michal Strehovský (@MichalStrehovsky) - PR: [Update interop tests that use C++ exceptions](https://github.com/dotnet/runtime/pull/139008)
- [[cDAC] Set IsInMemory to 0 when module path read fails in PopulateMod…](https://github.com/dotnet/runtime/commit/868d86da84412700eb600194870d725b59bc474d) - `2026-12-10T03:37:43Z` - Rachel Jarvi (@rcj1) - PR: [[cDAC] Set IsInMemory to 0 when module path read fails in PopulateModuleData](https://github.com/dotnet/runtime/pull/138987)
- [Enable analyzers for crossgen2 and related tools (#138706)](https://github.com/dotnet/runtime/commit/7d6967e98b9b1218748f82c6f2f91ec6e503e69b) - `2026-12-10T03:09:48Z` - David Wrighton (@davidwrighton) - PR: [Enable analyzers for crossgen2 and related tools](https://github.com/dotnet/runtime/pull/138706)
- [Use managed ilasm in linker tests (#138997)](https://github.com/dotnet/runtime/commit/1f9008725c8e0625627b72966f86fb8c30d9a828) - `2026-12-10T02:35:39Z` - Jeremy Koritzinsky (@jkoritzinsky) - PR: [Use managed ilasm in linker tests](https://github.com/dotnet/runtime/pull/138997)
- [JIT: avoid redundant Wasm null checks for lowering-created indirs (#1…](https://github.com/dotnet/runtime/commit/ab105e40e4d54d8331c946b9ad1ebdb318b3ea38) - `2026-12-10T01:22:40Z` - Andy Ayers (@AndyAyersMS) - PR: [JIT: avoid redundant Wasm null checks for lowering-created indirs](https://github.com/dotnet/runtime/pull/138990)

### MicrosoftDocs/azure-docs (38 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/509cee1afd77f04b0bf90186edc739ab38e57fbf) - `2026-12-09T23:05:01Z` - Learn Build Service GitHub App
- [Merge pull request #323580 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/99da714254c93fe926f49e4c231bdae6e86ccede) - `2026-12-09T23:01:17Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [[Bicep docs audit] Document feature availability, decorators, and tem…](https://github.com/MicrosoftDocs/azure-docs/commit/c518d360342a7c82e2d99b426e6a855827cb792e) - `2026-12-09T22:32:39Z` - Anthony Martin (@anthony-c-martin)
- [Update deployment stack titles and pilot a Bicep title suffix (#323114)](https://github.com/MicrosoftDocs/azure-docs/commit/1a6f53f7b7d42d8db3fb6dfbc4fd9aa14e46c702) - `2026-12-09T22:29:04Z` - Torrey Trahanovsky (@torreymicrosoft)
- [Add article on Integrated Network Virtual Appliances (#323578)](https://github.com/MicrosoftDocs/azure-docs/commit/acf3d488d2595c50e0b71e2af7236eaf8cde61dd) - `2026-12-09T22:03:51Z` - Christoher Fields (@cfields475)

### MicrosoftDocs/fabric-docs (32 commit(s), signal 110)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #3591 from MicrosoftDocs/main639324545130547147syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/4552de26470eea98d8c721eceecdca2b5d6bfe1e) - `2026-12-09T23:08:52Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3591)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/972376e1b552ba48850e63cea320271eefb6aa54) - `2026-12-09T23:08:27Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3591)
- [Merge pull request #17773 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/8f3b19b7fdf2b23768799895c403ca9155bd9f15) - `2026-12-09T23:05:34Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3591)
- [docs: Add Fabric managed identity preview documentation (#17739)](https://github.com/MicrosoftDocs/fabric-docs/commit/b7cd7ed2bfa25f17d9b5e3f21aa7f3a5811d40bd) - `2026-12-09T23:02:06Z` - yulia.turchin@microsoft.com (@yuturchi) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3591)
- [Merge pull request #17772 from scoriani/main](https://github.com/MicrosoftDocs/fabric-docs/commit/2187dce10bdb58d8c9a2fffe60d7c2cda0642dc9) - `2026-12-09T22:20:40Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3591)

### Azure/azure-sdk-for-net (30 commit(s), signal 150)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ApplicationInsights_1.2.0-beta.1) - `2026-12-10T03:20:43Z`
- Release: [Azure.ResourceManager.DataProtectionBackup_1.10.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.DataProtectionBackup_1.10.0) - `2026-12-09T08:31:30Z`
- Release: [Azure.ResourceManager.ContainerRegistry_1.5.0-beta.5](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.ContainerRegistry_1.5.0-beta.5) - `2026-12-09T05:13:27Z`
- Release: [Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.3) - `2026-12-09T04:46:59Z`
- [Sync eng/common for Tools PR 17829 (#65434)](https://github.com/Azure/azure-sdk-for-net/commit/315b1cdaa2aed930d07d4c6430cc202ac081e59f) - `2026-12-10T02:28:12Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-net/pull/65434)
- [[mgmt generator] Normalize PascalCase body parameter names to camelCa…](https://github.com/Azure/azure-sdk-for-net/commit/f659bc920e0720e37d17da3153a6910a3cb357b0) - `2026-12-10T02:14:21Z` - Wei Hu (@live1206) - PR: [[Mgmt generator] Emit camelCase body parameter names for PascalCase TypeSpec names](https://github.com/Azure/azure-sdk-for-net/pull/65511)
- [[AutoPR Azure.ResourceManager.ApplicationInsights]-generated-from-SDK…](https://github.com/Azure/azure-sdk-for-net/commit/9c0b9f26421d0447ca3aca82eb4c0a323f0de945) - `2026-12-10T02:12:34Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR Azure.ResourceManager.ApplicationInsights]-generated-from-SDK Generation - .NET-6935089](https://github.com/Azure/azure-sdk-for-net/pull/63667)
- [Refresh Azure.Provisioning.ApplicationInsights API versions (#65451)](https://github.com/Azure/azure-sdk-for-net/commit/c6ab08c2155f0403ccd862c6c7cacda90178692c) - `2026-12-10T02:07:44Z` - Dapeng Zhang (@ArcturusZhang) - PR: [Refresh Azure.Provisioning.ApplicationInsights API versions](https://github.com/Azure/azure-sdk-for-net/pull/65451)
- [Remove MongoCluster ServiceManagedFailoverProperties context workarou…](https://github.com/Azure/azure-sdk-for-net/commit/6f8d799692397f8c72e0dea5e1bda2ee349ad2e3) - `2026-12-10T02:00:14Z` - Wei Hu (@live1206) - PR: [[MongoCluster] Remove ServiceManagedFailoverProperties context workaround](https://github.com/Azure/azure-sdk-for-net/pull/65515)

### MicrosoftDocs/entra-docs (28 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15255 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/f1998dd2a3b051fff3a60c0925b22fa1eea9cf27) - `2026-12-09T23:37:38Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15254 from YalingQing/docs-editor/reference-sla-p…](https://github.com/MicrosoftDocs/entra-docs/commit/9fd3e65c6a6aaad63bfb38508dc8c6adb595a0c9) - `2026-12-09T23:34:23Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Learn Editor: Update reference-sla-performance.md](https://github.com/MicrosoftDocs/entra-docs/commit/e6a7665b896f16d56fe98186038e58163759c30a) - `2026-12-09T23:26:01Z` - YalingQing (@YalingQing)
- [Learn Editor: Update reference-sla-performance.md](https://github.com/MicrosoftDocs/entra-docs/commit/7e624cad8cd7a43385249cd623d7abd5c5efcca8) - `2026-12-09T23:25:48Z` - YalingQing (@YalingQing)
- [Merge pull request #15253 from YalingQing/docs-editor/reference-sla-p…](https://github.com/MicrosoftDocs/entra-docs/commit/650e85e9f756d46dce09547487c4ef7efd75be59) - `2026-12-09T23:25:04Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### Azure/azure-sdk-for-java (27 commit(s), signal 175)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, security, watchlist`

- Release: [com.azure.resourcemanager+azure-resourcemanager-resourcehealth_1.1.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-resourcehealth_1.1.0) - `2026-12-09T20:58:20Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-netapp_2.7.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-netapp_2.7.0) - `2026-12-09T20:36:24Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-dataprotection_1.7.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-dataprotection_1.7.0) - `2026-12-09T09:16:32Z`
- [Update Spring Boot and Spring Cloud versions for the Spring compatibi…](https://github.com/Azure/azure-sdk-for-java/commit/b51b6e3d947a3e107d285469070f9411ea56815f) - `2026-12-10T03:20:20Z` - Moary Chen (@moarychan) - PR: [Update Spring Boot and Spring Cloud versions for the Spring compatibility tests](https://github.com/Azure/azure-sdk-for-java/pull/51607)
- [Support qualified Maven packages in Java API review generation (#51571)](https://github.com/Azure/azure-sdk-for-java/commit/b72cdc9ff88cb6f5f5691a7d8e3f6e5799d93aa6) - `2026-12-10T02:32:53Z` - Weidong Xu (@weidongxu-microsoft) - PR: [Support qualified Maven packages in Java API review generation](https://github.com/Azure/azure-sdk-for-java/pull/51571)
- [Sync eng/common for Tools PR 17829 (#51547)](https://github.com/Azure/azure-sdk-for-java/commit/804e39c848121b15e3d8c6dfb06bd190587dc4b8) - `2026-12-10T02:28:03Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-java/pull/51547)
- [[Identity] Remove GitHubActionsCredential (#51468)](https://github.com/Azure/azure-sdk-for-java/commit/b6ac9c9014bfc6144a5bc1e086728cb437b83b94) - `2026-12-10T00:51:08Z` - vcolin7 (@vcolin7) - PR: [[Identity] Remove GitHubActionsCredential](https://github.com/Azure/azure-sdk-for-java/pull/51468)
- [[Spring] Harden Service Bus JMS deserialization defaults (#51550)](https://github.com/Azure/azure-sdk-for-java/commit/df61d7a85b0b60e5467fa2cab455e99dda1e57ff) - `2026-12-10T00:12:15Z` - Moary Chen (@moarychan) - PR: [[Spring] Harden Service Bus JMS deserialization defaults](https://github.com/Azure/azure-sdk-for-java/pull/51550)

### dotnet/roslyn (25 commit(s), signal 110)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Workaround Indent Style options loading for Razor (#86673)](https://github.com/dotnet/roslyn/commit/f5da9c127f1b3e932f6c4315f14a4b2d2ff74088) - `2026-12-10T03:03:09Z` - David Wengier (@davidwengier) - PR: [Workaround Indent Style options loading for Razor](https://github.com/dotnet/roslyn/pull/86673)
- [Escape more file paths in Razor line directives (#86786)](https://github.com/dotnet/roslyn/commit/56b53ae7ba77566827ebecdb4d68846ca424d4e3) - `2026-12-10T02:20:47Z` - David Wengier (@davidwengier) - PR: [Escape more file paths in Razor line directives](https://github.com/dotnet/roslyn/pull/86786)
- [Fix project system bugs (#86785)](https://github.com/dotnet/roslyn/commit/ca6a73ab616136a5e53802b9d58b1db84853876b) - `2026-12-10T01:31:03Z` - Jason Malinowski (@jasonmalinowski) - PR: [Fix project system bugs](https://github.com/dotnet/roslyn/pull/86785)
- [Report LSP client version in Roslyn telemetry (#86783)](https://github.com/dotnet/roslyn/commit/14e97d6350049a90e38de08f1f93e24da0e6e0ee) - `2026-12-10T01:13:46Z` - David Barbet (@dibarbet) - PR: [Report LSP client version in Roslyn telemetry](https://github.com/dotnet/roslyn/pull/86783)
- [find references: don't skip a doc comment after a comment that mentio…](https://github.com/dotnet/roslyn/commit/63136a4195aab9072b154c0df6d0e33d0525c07d) - `2026-12-10T00:32:57Z` - David Barbet (@dibarbet) - PR: [find references: don't skip a doc comment after a comment that mentions the name](https://github.com/dotnet/roslyn/pull/86771)

### MicrosoftDocs/sql-docs (21 commit(s), signal 96)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/0468fe8b48c4cda6b395e96391c6e5b5b2de910e) - `2026-12-09T23:37:03Z` - Learn Build Service GitHub App
- [Merge pull request #38968 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/6bea2eeb7fb0afa0d7648f7391167473f6fa6480) - `2026-12-09T23:34:58Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #38643 from Petebro-MSFT/dev/petebro/ssrs-november…](https://github.com/MicrosoftDocs/sql-docs/commit/7a4fbb28c0b6564686ce5736f40a7c8002584e35) - `2026-12-09T20:46:55Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #38965 from zoran-rilak-msft/sqlmi-1p-app-note](https://github.com/MicrosoftDocs/sql-docs/commit/88a5b0f18849463acf15d81c11df4c8a253a36cf) - `2026-12-09T19:25:57Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/1cd6581908d1d85512a5d6f06ff30f5cbdf625f4) - `2026-12-09T18:38:20Z` - Learn Build Service GitHub App

### MicrosoftDocs/learn (19 commit(s), signal 119)

Tags: `docs, human-authored, security, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/e9ed2cdcb95a06bab19fc8b250090eed684aa5b4) - `2026-12-09T23:35:46Z` - Learn Build Service GitHub App
- [Merge pull request #57101 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/021ccd9a0e45c6f296e569902ffbfcb673be2a33) - `2026-12-09T23:26:22Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Publish Sovereignty Module 10: Operational resilience, security, and …](https://github.com/MicrosoftDocs/learn/commit/b547a016a187d4edbbca7b154fc648e0c867d2a6) - `2026-12-09T23:16:37Z` - madiepev (@madiepev)
- [December bug fixes (#57100)](https://github.com/MicrosoftDocs/learn/commit/f1336f17ee6319c353a25e14d0a5c0998bf780e6) - `2026-12-09T22:34:18Z` - Rob-Barefoot (@Rob-Barefoot)
- [Retire training module - Go beyond Keras: Customize with TensorFlow  …](https://github.com/MicrosoftDocs/learn/commit/b1e9d6b692f9228c6483a5c6e9d209543701e3fa) - `2026-12-09T22:08:49Z` - Mick Alberts (@v-albemi)

### Azure/azure-sdk-for-python (18 commit(s), signal 133)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [azure-appconfiguration-provider_2.6.0b2](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-appconfiguration-provider_2.6.0b2) - `2026-12-09T21:36:11Z`
- Release: [azure-mgmt-compute_39.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-compute_39.1.0) - `2026-12-09T03:09:30Z`
- Release: [azure-mgmt-dataprotection_2.3.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-dataprotection_2.3.0) - `2026-12-09T02:36:24Z`
- Release: [azure-mgmt-compute-bulkaction_1.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-compute-bulkaction_1.0.0) - `2026-12-09T02:25:21Z`
- [Sync eng/common for Tools PR 17829 (#50315)](https://github.com/Azure/azure-sdk-for-python/commit/4c7a9b3986940c21b50c875be2de4e15f475670f) - `2026-12-10T02:28:17Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-python/pull/50315)
- [Sync eng/common for Tools PR 17851 (#50357)](https://github.com/Azure/azure-sdk-for-python/commit/52ebf1099a85d5a9a5d3223f984fa210368920e1) - `2026-12-09T23:57:42Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17851](https://github.com/Azure/azure-sdk-for-python/pull/50357)
- [Sync eng/common for Tools PR 17852 (#50356)](https://github.com/Azure/azure-sdk-for-python/commit/e6e01cb4677a50d3fce6fb346fe0d44e3516922c) - `2026-12-09T23:50:59Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17852](https://github.com/Azure/azure-sdk-for-python/pull/50356)
- [[Storage] Update default concurrency in Blob perf tests (#50353)](https://github.com/Azure/azure-sdk-for-python/commit/b975214fc528ba79a6633ae815b209c08bc31bf4) - `2026-12-09T21:40:55Z` - Jacob Lauzon (@jalauzon-msft) - PR: [[Storage] Update default concurrency in Blob perf tests](https://github.com/Azure/azure-sdk-for-python/pull/50353)
- [Sync eng/common for Tools PR 17873 (#50348)](https://github.com/Azure/azure-sdk-for-python/commit/f45709914e5caa74b9ba685b0d267f5bd6ac6d99) - `2026-12-09T21:31:13Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17873](https://github.com/Azure/azure-sdk-for-python/pull/50348)

### Azure/azure-sdk-for-js (18 commit(s), signal 133)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [@azure/arm-resourcehealth_5.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-resourcehealth_5.1.0) - `2026-12-09T14:17:30Z`
- [Sync eng/common directory with azure-sdk-tools for PR 17829 (#41064)](https://github.com/Azure/azure-sdk-for-js/commit/60539d4e27414c7412623377d7a8b42035d101f0) - `2026-12-10T02:28:07Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-js/pull/41064)
- [Sync eng/common directory with azure-sdk-tools for PR 17851 (#41098)](https://github.com/Azure/azure-sdk-for-js/commit/82ca6524a27f54b5615797107eb1ecaed5d84943) - `2026-12-09T23:57:29Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17851](https://github.com/Azure/azure-sdk-for-js/pull/41098)
- [Sync eng/common directory with azure-sdk-tools for PR 17852 (#41097)](https://github.com/Azure/azure-sdk-for-js/commit/982189c45d7734660e23e972df5422de60da41df) - `2026-12-09T23:50:51Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17852](https://github.com/Azure/azure-sdk-for-js/pull/41097)
- [[AutoPR @azure-batch]-generated-from-SDK Generation - JS-7043803 (#40…](https://github.com/Azure/azure-sdk-for-js/commit/d9b92c653c8909342ab8a40e043d936ca2045ccf) - `2026-12-09T22:21:41Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-batch]-generated-from-SDK Generation - JS-7043803](https://github.com/Azure/azure-sdk-for-js/pull/40667)
- [[monitor-opentelemetry-exporter] Remove direct core-client dependency…](https://github.com/Azure/azure-sdk-for-js/commit/f3d94aa015e1f980c18638122b01a2472a292c08) - `2026-12-09T22:05:33Z` - Jeremy Meng (@jeremymeng) - PR: [[monitor-opentelemetry-exporter] Remove direct core-client dependency](https://github.com/Azure/azure-sdk-for-js/pull/40664)

### OfficeDev/Microsoft-Teams-Samples (18 commit(s), signal 93)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #2551 from OfficeDev/copilot/fix-teamsjs-cross-spa…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/ffeba6af6a1a51af61ec172e4d042687f0e9ffb5) - `2026-12-09T11:44:00Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix: resolve 25 critical cross-spawn alerts in TeamsJS samples](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2551)
- [Merge remote-tracking branch 'origin/main' into copilot/fix-teamsjs-c…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/81ce36ebf45d1d9f964e2f127adb5afa778cba72) - `2026-12-09T11:43:11Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix: resolve 25 critical cross-spawn alerts in TeamsJS samples](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2551)
- [Merge pull request #2552 from OfficeDev/fix/teamsjs-websocket-driver-…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/ec2bc6b946d8eae39981793cfe6eb027663b7191) - `2026-12-09T11:38:15Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix(deps): remediate critical websocket-driver alerts in TeamsJS](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2552)
- [Merge pull request #2546 from OfficeDev/dependabot/npm_and_yarn/sampl…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/3b51efe9bd9c2035aeb62a2189f4ad757a916e95) - `2026-12-09T11:37:55Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [build(deps): bump tar, @storybook/addon-essentials and @storybook/react in /samples/TeamsJS/bot-tab-conversations/csharp/Source/ConversationalTabs.Web/ClientApp](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2546)
- [Merge pull request #2549 from OfficeDev/dependabot/npm_and_yarn/sampl…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/38a92eaa62ba298af2d736434b3153e832268b6c) - `2026-12-09T11:37:36Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [build(deps-dev): bump mongodb from 3.4.1 to 7.8.0 in /samples/TeamsJS/app-task-module/nodejs](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2549)

### dotnet/docs (16 commit(s), signal 126)

Tags: `docs, human-authored, product:Azure SDK, release-language, security, watchlist`

- [Add CA3005 to the Security rules table (#57171)](https://github.com/dotnet/docs/commit/2336f4b9d3e8d6d9b8c7a653fbeaa7cb3e09c93f) - `2026-12-09T21:14:32Z` - Patrick Sadowski (@patricksadowski) - PR: [Add CA3005 to the Security rules table](https://github.com/dotnet/docs/pull/57171)
- [Add evergreen conceptual article for Runtime Async in .NET 11 (#56518)](https://github.com/dotnet/docs/commit/5a5afe4eef519e8cc18e77f3c62770b94bb876ab) - `2026-12-09T20:59:00Z` - surya pratap singh (@SkyDevLab) - PR: [Add evergreen conceptual article for Runtime Async in .NET 11](https://github.com/dotnet/docs/pull/56518)
- [Fix Host.CreateBuilder in hosting exception handling snippet (#57136)](https://github.com/dotnet/docs/commit/1c801a3e840ceb8d3919a8e1442c9ef219bf4837) - `2026-12-09T20:52:31Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Fix Host.CreateBuilder in hosting exception handling snippet](https://github.com/dotnet/docs/pull/57136)
- [Document unit-test theory data impact of .NET 11 double-to-decimal co…](https://github.com/dotnet/docs/commit/be28a72531fa899de25df2ed448412e312ad7ea0) - `2026-12-09T20:49:50Z` - surya pratap singh (@SkyDevLab) - PR: [Document unit-test theory data impact of .NET 11 double-to-decimal conversion](https://github.com/dotnet/docs/pull/56516)
- [Update package index with latest published versions (#57172)](https://github.com/dotnet/docs/commit/38ca5cd23e119ff98cb8470ea32b65bcb042c3db) - `2026-12-09T20:35:54Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/dotnet/docs/pull/57172)

### MicrosoftLearning/dp-420-cosmos-db-dev (16 commit(s), signal 91)

Tags: `human-authored, training, watchlist`

- [Enhance lab metadata in throughput CLI script](https://github.com/MicrosoftLearning/dp-420-cosmos-db-dev/commit/bbe11cffa0f405b7bb2ba159aece2d0b999b57c7) - `2026-12-09T17:18:34Z` - MScalopez (@MScalopez)
- [Enhance lab metadata in ARM template instructions](https://github.com/MicrosoftLearning/dp-420-cosmos-db-dev/commit/af654dfa54fd90173bcecfcabc18f4dbd86d12b3) - `2026-12-09T17:17:13Z` - MScalopez (@MScalopez)
- [Update lab metadata in resource providers instructions](https://github.com/MicrosoftLearning/dp-420-cosmos-db-dev/commit/0509a9983a752e1bc4fc8ed6465a99043083e2a2) - `2026-12-09T17:13:03Z` - MScalopez (@MScalopez)
- [Enhance lab environment setup documentation](https://github.com/MicrosoftLearning/dp-420-cosmos-db-dev/commit/597a2de1f325f1910441e1b0ea2cc58ede6807c8) - `2026-12-09T17:11:48Z` - MScalopez (@MScalopez)
- [Enhance lab metadata in denormalization instructions](https://github.com/MicrosoftLearning/dp-420-cosmos-db-dev/commit/871bcc269e1ff2838a07f17b1967837658c1b119) - `2026-12-09T17:10:37Z` - MScalopez (@MScalopez)

### dotnet/efcore (14 commit(s), signal 94)

Tags: `docs, human-authored, release`

- Release: [.NET 10.0.16](https://github.com/dotnet/efcore/releases/tag/v10.0.16) - `2026-12-08T23:45:15Z`
- [Add configurable SQL Server throttling retry delay (#39669)](https://github.com/dotnet/efcore/commit/76151f6351fe070921418a17a89b9add53476b14) - `2026-12-10T01:47:09Z` - eythalia (@eythalia) - PR: [Add configurable SQL Server throttling retry delay](https://github.com/dotnet/efcore/pull/39669)
- [Add Find tests for a no-tracking default query tracking behavior (#39…](https://github.com/dotnet/efcore/commit/1acda542fd024d298178eb5954bfec72e90ea2d7) - `2026-12-10T01:20:38Z` - Dhananjay Aggarwal (@dhananjay6561) - PR: [Add Find tests for a no-tracking default query tracking behavior](https://github.com/dotnet/efcore/pull/39950)
- [Make GetHashCode consistent with Equals in relational query expressio…](https://github.com/dotnet/efcore/commit/13b9418d85a8c969987a412fe204746c486584e6) - `2026-12-10T01:17:24Z` - İlker amca (@ilkertskn) - PR: [Make GetHashCode consistent with Equals in relational query expressions](https://github.com/dotnet/efcore/pull/39852)
- [Expand \|DataDirectory\| followed by a directory separator in Microsoft…](https://github.com/dotnet/efcore/commit/f887c4123e172f244838dfcd483e4764ed0642b4) - `2026-12-10T01:16:11Z` - İlker amca (@ilkertskn) - PR: [Expand \|DataDirectory\| followed by a directory separator in MicrosoftData.Sqlite](https://github.com/dotnet/efcore/pull/39851)
- [Scaffold unconstrained foreign key relationships (#39881)](https://github.com/dotnet/efcore/commit/d5f21eb5ce72c6f8d07e731d35ad24fc3da02558) - `2026-12-10T00:33:14Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Scaffold unconstrained foreign key relationships](https://github.com/dotnet/efcore/pull/39881)

### MicrosoftDocs/powerapps-docs (12 commit(s), signal 87)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/0e434c44dfcce61212db9ea89f25835d62070171) - `2026-12-10T01:07:52Z` - Learn Build Service GitHub App
- [Merge pull request #12977 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/ceed23eeac9b9f01a1c7d6e8da3e5f35fd6816c7) - `2026-12-10T01:05:52Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Correct modern Date picker ContentLanguage documentation (#12974)](https://github.com/MicrosoftDocs/powerapps-docs/commit/e3e1a29d2387cbec96e94a307f455084ed6d84c3) - `2026-12-09T19:29:14Z` - Yogesh Gupta (@yogeshgupta698)
- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/c0231f069aa4f98e8948e7248b811fbb7a3532bc) - `2026-12-09T19:04:56Z` - Learn Build Service GitHub App
- [Merge pull request #12975 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/c2564f47782faf03462b0ca9514eedb42033b32d) - `2026-12-09T19:03:06Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure/azure-sdk-for-rust (11 commit(s), signal 136)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure_data_cosmos@1.1.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos%401.1.1) - `2026-12-09T00:23:16Z`
- Release: [azure_data_cosmos_driver@1.1.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_driver%401.1.1) - `2026-12-09T00:23:05Z`
- Release: [azure_data_cosmos_macros@1.2.0-beta.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_macros%401.2.0-beta.1) - `2026-12-09T00:22:54Z`
- [Sync eng/common directory with azure-sdk-tools for PR 17829 (#5743)](https://github.com/Azure/azure-sdk-for-rust/commit/3ac9e19c7b39f4551a4ea882cb82b6df8ae6b198) - `2026-12-10T02:28:22Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-rust/pull/5743)
- [Sync eng/common directory with azure-sdk-tools for PR 17851 (#5774)](https://github.com/Azure/azure-sdk-for-rust/commit/454468eb15709ee07f22ce9e2b90036a9b62f2c9) - `2026-12-09T23:57:50Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17851](https://github.com/Azure/azure-sdk-for-rust/pull/5774)
- [Sync eng/common directory with azure-sdk-tools for PR 17852 (#5773)](https://github.com/Azure/azure-sdk-for-rust/commit/62a646520e908cb6c8ced56f5889ea61b1d4ef69) - `2026-12-09T23:51:02Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17852](https://github.com/Azure/azure-sdk-for-rust/pull/5773)
- [Increment Cosmos release versions only (#5772)](https://github.com/Azure/azure-sdk-for-rust/commit/3ed22058c54ed18791dd8aebe4e3b70a6971729f) - `2026-12-09T22:27:04Z` - Simon Moreno (@simorenoh) - PR: [Increment Cosmos release versions only](https://github.com/Azure/azure-sdk-for-rust/pull/5772)
- [Sync eng/common directory with azure-sdk-tools for PR 17873 (#5769)](https://github.com/Azure/azure-sdk-for-rust/commit/0c0debda52a28e12fc3dbd710d37969d5b75de42) - `2026-12-09T21:31:18Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17873](https://github.com/Azure/azure-sdk-for-rust/pull/5769)

### microsoft/vscode-docs (11 commit(s), signal 86)

Tags: `docs, human-authored, watchlist`

- [Harden npm and Dependabot configuration (#10864)](https://github.com/microsoft/vscode-docs/commit/e4de8d5c58cc08157ff11ede178872fe092490ea) - `2026-12-09T23:40:49Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [Harden npm and Dependabot configuration](https://github.com/microsoft/vscode-docs/pull/10864)
- [docs(enterprise): document AllowedExtensions GPO and Windows Registry…](https://github.com/microsoft/vscode-docs/commit/bd61f1bc08d07b93d34b376438012e9fb918473a) - `2026-12-09T17:00:29Z` - Abdul karim mia (@abdul-karim-mia) - PR: [docs(enterprise): document AllowedExtensions GPO and Windows Registry formats](https://github.com/microsoft/vscode-docs/pull/10811)
- [Update Vue tutorial Peek Definition steps to match screenshot (#10837)](https://github.com/microsoft/vscode-docs/commit/4d7ad13a788ca765cd8a3ff7ce86c0012da48ed6) - `2026-12-09T16:10:40Z` - 浅沼 琉音 (@Ryuto-dev) - PR: [Update Vue tutorial Peek Definition steps to match screenshot](https://github.com/microsoft/vscode-docs/pull/10837)
- [Merge pull request #10863 from microsoft/docs-bug-fix-guide-cross-ref…](https://github.com/microsoft/vscode-docs/commit/01c686dd9cd3dc469c8315a6d2f9a9a43941245b) - `2026-12-09T10:49:57Z` - Nick Trogh (@ntrogh) - PR: [Add cross-references to debugging user guide](https://github.com/microsoft/vscode-docs/pull/10863)
- [Add cross-references to debugging user guide](https://github.com/microsoft/vscode-docs/commit/f7c1aeaaca1f7e585950adc53822a2aa3cb5725b) - `2026-12-09T10:47:13Z` - Nick Trogh (@ntrogh) - PR: [Add cross-references to debugging user guide](https://github.com/microsoft/vscode-docs/pull/10863)

### microsoft/BuildXL (10 commit(s), signal 50)

Tags: `human-authored, samples`

- [Merged PR 983767: Build AppHostPatcher from source on all supported h…](https://github.com/microsoft/BuildXL/commit/4d912499434813bc6c0a5f1949dd86a42a826f34) - `2026-12-10T00:40:06Z` - Michael Pysson (@mpysson)
- [Merged PR 983762: Fix token extraction issue on bxl.sh](https://github.com/microsoft/BuildXL/commit/b4d1060003d39d72d5810dc203e524e110213785) - `2026-12-10T00:34:49Z` - Serge Mera (@smera)
- [Merged PR 983739: Disable component governance in 1ESPT integration p…](https://github.com/microsoft/BuildXL/commit/c80c2728d92e9804086b04e1f53d5d7f63d8ad9e) - `2026-12-10T00:24:00Z` - Michael Pysson (@mpysson)
- [Fix concurrent BuildXL startup sentinel creation (#983695)](https://github.com/microsoft/BuildXL/commit/ee82f4785298cf2ebdc9a60c5a48e87211b960af) - `2026-12-09T23:31:58Z` - Michael Pysson (@mpysson)
- [Merged PR 983554: Fix Linux /proc status parsing for memory values of…](https://github.com/microsoft/BuildXL/commit/2f7a42762ad9f054a775327bc40b62e6db93c1e5) - `2026-12-09T19:19:50Z` - Michael Pysson (@mpysson)

### Azure/azure-sdk-for-go (9 commit(s), signal 124)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [eng/tools/generator/v0.4.19](https://github.com/Azure/azure-sdk-for-go/releases/tag/eng/tools/generator/v0.4.19) - `2026-12-09T05:39:03Z`
- [Upgrade Go emitter and TypeSpec dependencies (#28224)](https://github.com/Azure/azure-sdk-for-go/commit/9d0c796b6c58f204bf847ba21a321189285c3b8b) - `2026-12-10T04:02:00Z` - Chenjie Shi (@tadelesh) - PR: [Upgrade Go emitter and TypeSpec dependencies](https://github.com/Azure/azure-sdk-for-go/pull/28224)
- [Sync eng/common for Tools PR 17829 (#28200)](https://github.com/Azure/azure-sdk-for-go/commit/c750d3e7176d857eafec77d38717edd2cc6e0913) - `2026-12-10T02:27:58Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-go/pull/28200)
- [Sync eng/common for Tools PR 17851 (#28222)](https://github.com/Azure/azure-sdk-for-go/commit/cf51c1f07ccc2170d4d3646d94d7ca453ae8f23e) - `2026-12-09T23:57:18Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17851](https://github.com/Azure/azure-sdk-for-go/pull/28222)
- [Sync eng/common for Tools PR 17852 (#28221)](https://github.com/Azure/azure-sdk-for-go/commit/d15c9a6cfb1a48a4296dbdd8f5c4527b4f3e3e72) - `2026-12-09T23:50:41Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17852](https://github.com/Azure/azure-sdk-for-go/pull/28221)
- [Sync eng/common for Tools PR 17873 (#28219)](https://github.com/Azure/azure-sdk-for-go/commit/cbcc1123e2feaa6566f0bae68d06858d2aafac6f) - `2026-12-09T21:25:38Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17873](https://github.com/Azure/azure-sdk-for-go/pull/28219)

### Azure/azure-sdk-for-cpp (9 commit(s), signal 84)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17829 (#7600)](https://github.com/Azure/azure-sdk-for-cpp/commit/002705031be07b624fa94e8a9f2f931ee5ee3126) - `2026-12-10T02:27:53Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-cpp/pull/7600)
- [Sync eng/common for Tools PR 17851 (#7615)](https://github.com/Azure/azure-sdk-for-cpp/commit/64ef4bba9aece510cc036a05ffe866d3c31edbdf) - `2026-12-09T23:58:24Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17851](https://github.com/Azure/azure-sdk-for-cpp/pull/7615)
- [Sync eng/common for Tools PR 17852 (#7614)](https://github.com/Azure/azure-sdk-for-cpp/commit/d03e61c00ea73dc36b283dbf3142e0f815d639f8) - `2026-12-09T23:50:35Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17852](https://github.com/Azure/azure-sdk-for-cpp/pull/7614)
- [Use SessionContext and move eligibility check into session policy (#7…](https://github.com/Azure/azure-sdk-for-cpp/commit/a744a046cea344a95b4a0dbfac60c9bc293966ef) - `2026-12-09T21:26:10Z` - JinmingHu (@Jinming-Hu) - PR: [[Storage Blobs] Use SessionContext and move eligibility check into SessionAuthenticationPolicy](https://github.com/Azure/azure-sdk-for-cpp/pull/7605)
- [Sync eng/common for Tools PR 17873 (#7613)](https://github.com/Azure/azure-sdk-for-cpp/commit/82b0d3cf8fe63d7c8ce55548762286f50c8b949d) - `2026-12-09T20:06:31Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17873](https://github.com/Azure/azure-sdk-for-cpp/pull/7613)

### Azure/azure-sdk (9 commit(s), signal 34)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17829 (#10480)](https://github.com/Azure/azure-sdk/commit/bf96ad5bc32180604f57680c3e9ac3b78dda0168) - `2026-12-10T02:27:49Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk/pull/10480)
- [Sync eng/common for Tools PR 17851 (#10493)](https://github.com/Azure/azure-sdk/commit/9e3aa213ba38dbf528a06396297c85dc92cabe77) - `2026-12-09T23:56:45Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17851](https://github.com/Azure/azure-sdk/pull/10493)
- [Sync eng/common for Tools PR 17852 (#10492)](https://github.com/Azure/azure-sdk/commit/d16b0022a325ddbaaa9db87258348db22b2368a0) - `2026-12-09T23:50:25Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17852](https://github.com/Azure/azure-sdk/pull/10492)
- [Sync eng/common for Tools PR 17873 (#10491)](https://github.com/Azure/azure-sdk/commit/2774756cd7c839bc674d18a1bd05ded7adb34510) - `2026-12-09T21:30:54Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17873](https://github.com/Azure/azure-sdk/pull/10491)
- [Select package-properties collision winners before writing (#10489)](https://github.com/Azure/azure-sdk/commit/f4b26940a8f5e0df7e89d311702aabd32ee124f4) - `2026-12-09T19:36:39Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17579](https://github.com/Azure/azure-sdk/pull/10489)

### MicrosoftDocs/azure-docs-sdk-java (9 commit(s), signal 84)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/5ca290db52354e78f593855ef5820e076c29e0e6) - `2026-12-10T01:50:19Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/f92dd6e81168884eb72657012a5f1a7d9d391dda) - `2026-12-09T23:42:27Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/ce8ce7db90a702fc2ce05f6a1d541632852b0bc3) - `2026-12-09T21:27:07Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/554b92c277060f281735a9953a83199168f47f7b) - `2026-12-09T21:06:18Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/2cfb28f8d78fb24ab55bec5922f4b2f98f9f21c2) - `2026-12-09T09:38:17Z` - azure-sdk (@azure-sdk)

### microsoftgraph/microsoft-graph-docs-contrib (9 commit(s), signal 84)

Tags: `docs, human-authored, product:Microsoft Graph, watchlist`

- [Merge pull request #10132 from microsoftgraph/main639324604182960528s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/08dec50b89ed08f82226f4341b6c863a7c35dacd) - `2026-12-10T00:47:15Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10132)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/69aec54afdeedacd5ac9440f4bb3a509b3c633fe) - `2026-12-10T00:46:53Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10132)
- [Merge pull request #30080 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/2ffdc2b3a52698b738bf34ee33e762081f2b32f3) - `2026-12-10T00:39:27Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10132)
- [Add list jobs and get job documentation for pullPrintPrinter (#29963)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/ad463f4257b9d55845484144fd8e756a0420ac55) - `2026-12-09T22:19:20Z` - nilakhan (@nilakhan) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10132)
- [docs: correct Cloud PC recommendation report column names (#29983)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/59a01b22541e16b8759644a95eea2c8e1fe091ca) - `2026-12-09T17:39:45Z` - Ward1994 (@Ward1994) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10132)

### Azure/azure-cli-extensions (9 commit(s), signal 134)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [horizondb 1.0.0b14](https://github.com/Azure/azure-cli-extensions/releases/tag/horizondb-1.0.0b14) - `2026-12-09T23:25:28Z`
- Release: [cdn 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/cdn-1.0.0) - `2026-12-09T05:45:53Z`
- Release: [managednetworkfabric 10.0.0b5](https://github.com/Azure/azure-cli-extensions/releases/tag/managednetworkfabric-10.0.0b5) - `2026-12-08T22:28:44Z`
- [[Release] Update index.json for extension [ horizondb-1.0.0b14 ]](https://github.com/Azure/azure-cli-extensions/commit/c2dba96884407b6beaecd0c31cbe727239c93ac7) - `2026-12-09T23:24:26Z` - Azure CLI Team (@azclibot)
- [[HorizonDB] Add failover & nodes command (#10607)](https://github.com/Azure/azure-cli-extensions/commit/2823a162333a48f054059673f19752675740bc9b) - `2026-12-09T23:13:52Z` - Gabriel Lobo (@thegabrielobo) - PR: [[HorizonDB] Add failover & nodes command](https://github.com/Azure/azure-cli-extensions/pull/10607)
- [Managed Network Fabric CLI - restoring all 8.x.x CLI versions to inde…](https://github.com/Azure/azure-cli-extensions/commit/554619b25e0a10b723ee1f25ba4555267107b0c7) - `2026-12-09T21:41:14Z` - idanielsteven (@idanielsteven) - PR: [Managed Network Fabric CLI - restoring all 8.x.x CLI versions to index.json](https://github.com/Azure/azure-cli-extensions/pull/10655)
- [Network Cloud CLI - restoring all 5.x.x CLI versions to index.json (#…](https://github.com/Azure/azure-cli-extensions/commit/2dbb6fd1e3bcd2a32728d25ba6e60d3d91124aec) - `2026-12-09T19:11:35Z` - idanielsteven (@idanielsteven) - PR: [Network Cloud CLI - restoring all 5.x.x CLI versions to index.json](https://github.com/Azure/azure-cli-extensions/pull/10654)
- [[Containerapp] `az containerapp env create`: --environment-mode updat…](https://github.com/Azure/azure-cli-extensions/commit/822e669eb21fad1ed0a55a0b278d56f8aa1f325b) - `2026-12-09T10:08:04Z` - Greedygre (@Greedygre) - PR: [[Containerapp] `az containerapp env create`: --environment-mode update help text](https://github.com/Azure/azure-cli-extensions/pull/10621)

### MicrosoftDocs/azure-docs-sdk-python (9 commit(s), signal 84)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/6a9d8488b5bb32e8cd87001e0543d9aa48f03ea3) - `2026-12-09T23:09:07Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/2c4c4ef6d2bdbc29715fa7461650c533d872aa8f) - `2026-12-09T21:53:51Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/f5077164c5e1e05be8f79206098d61e5ba53fde8) - `2026-12-09T17:42:40Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/179ec3df49afcbfb60a7d893ec6ba83fc3ec2f48) - `2026-12-09T03:43:14Z` - docsreference@microsoft.com
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/e1e8247e8a99da6dfe8be5663cb41fce13b92bd5) - `2026-12-09T03:25:12Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-dotnet (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/22057913b68d601baf623e8d6d0382f1beeca158) - `2026-12-10T03:37:13Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/928bd113b87aa738574be033a536c97279edfd5e) - `2026-12-10T02:11:19Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/26080c0c2b3c38983dc976ac53b6cef5cde8d435) - `2026-12-09T23:47:55Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/7ef45dade5ec6ac4167755ec8f29ef65270f2f15) - `2026-12-09T08:42:58Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/b790c1a0bacbaa1e81e1866c5fec79e4b7d2769c) - `2026-12-09T05:25:30Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/windowsserverdocs (8 commit(s), signal 108)

Tags: `docs, human-authored, security, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/5f46f30b9a07ccdf588a7ccd6897fff9dc1bb556) - `2026-12-09T23:33:54Z` - Learn Build Service GitHub App
- [Merge pull request #10779 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/windowsserverdocs/commit/63da6ee9686ea7964363ed2898318b98bc9d8689) - `2026-12-09T23:32:47Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #10778 from robinharwood/robinharwood-fix-top-secu…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/4c601d012906894a11729e15fd0ac2af5e51419a) - `2026-12-09T22:26:58Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Remove secret-like values from security samples](https://github.com/MicrosoftDocs/windowsserverdocs/commit/e7fec8db01bfac5ce847a22039b539f605a774ac) - `2026-12-09T22:16:33Z` - robinharwood (@robinharwood)
- [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/dfe41ec0fce18ec8c39041c43fa473c4121ce58a) - `2026-12-09T18:34:47Z` - Learn Build Service GitHub App

### Azure/corim (8 commit(s), signal 83)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #105 from mingweishih/fix/x509-header-cardinality](https://github.com/Azure/corim/commit/03d54149d29b45fa0a0696df649c65cb184f1faa) - `2026-12-09T17:07:27Z` - Ming-Wei Shih (@mingweishih) - PR: [Fix X509 header cardinality and empty-chain leaf panic](https://github.com/Azure/corim/pull/105)
- [fix: collect each malformed unprotected certificate diagnostic](https://github.com/Azure/corim/commit/ea1db12d81c1381ba954ce21235c9b8e169e2784) - `2026-12-09T00:26:01Z` - test - PR: [Fix X509 header cardinality and empty-chain leaf panic](https://github.com/Azure/corim/pull/105)
- [test: reproduce incomplete unprotected certificate diagnostics](https://github.com/Azure/corim/commit/dbbf50a0100a3ec40a5717e6d216435fa7c8ce93) - `2026-12-09T00:24:39Z` - test - PR: [Fix X509 header cardinality and empty-chain leaf panic](https://github.com/Azure/corim/pull/105)
- [fix: validate raw protected certificate extras before encoding](https://github.com/Azure/corim/commit/594d8bcf9f743f27642c6e90b7269b154fab5712) - `2026-12-09T00:19:51Z` - test - PR: [Fix X509 header cardinality and empty-chain leaf panic](https://github.com/Azure/corim/pull/105)
- [test: reproduce raw protected X509 extras bypass](https://github.com/Azure/corim/commit/77ed8fcfd04aa489166d1b678d3ebb73eaf9235a) - `2026-12-09T00:18:29Z` - test - PR: [Fix X509 header cardinality and empty-chain leaf panic](https://github.com/Azure/corim/pull/105)

### microsoft/AZD-for-beginners (7 commit(s), signal 47)

Tags: `human-authored, samples`

- [Merge pull request #175 from hyoshioka0128/patch-64](https://github.com/microsoft/AZD-for-beginners/commit/7204a4b32bda099855341ab56e6b93d7fd1cba7b) - `2026-12-09T23:39:16Z` - Lee Stott (@leestott) - PR: [Translate README.md content to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/175)
- [Merge pull request #174 from hyoshioka0128/patch-62](https://github.com/microsoft/AZD-for-beginners/commit/66c78b69615d9209b9bcf655a36e14c3e19e462f) - `2026-12-09T23:39:05Z` - Lee Stott (@leestott) - PR: [Update course home link to beginner-friendly AZD](https://github.com/microsoft/AZD-for-beginners/pull/174)
- [Merge pull request #173 from hyoshioka0128/patch-61](https://github.com/microsoft/AZD-for-beginners/commit/63f7f6f68041100796599394763f8fbec78cf091) - `2026-12-09T23:38:53Z` - Lee Stott (@leestott) - PR: [Update Japanese translations in first-project.md](https://github.com/microsoft/AZD-for-beginners/pull/173)
- [Merge pull request #172 from hyoshioka0128/patch-59](https://github.com/microsoft/AZD-for-beginners/commit/8f2b4bd6043dbd9d84cb56990368556773235a43) - `2026-12-09T23:38:39Z` - Lee Stott (@leestott) - PR: [Translate course home link to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/172)
- [Merge pull request #171 from hyoshioka0128/patch-58](https://github.com/microsoft/AZD-for-beginners/commit/07c27900c085d4ca46db37f3ab349585af3503ff) - `2026-12-09T23:38:30Z` - Lee Stott (@leestott) - PR: [Update Japanese translations in azd-basics.md](https://github.com/microsoft/AZD-for-beginners/pull/171)

### microsoft/aspire-samples (7 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump Scalar.AspNetCore from 3.4.0 to 3.4.1 (#2315)](https://github.com/microsoft/aspire-samples/commit/8d0c47aacdadd645677f44b1abf7eaafc827f8b5) - `2026-12-09T12:18:27Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Scalar.AspNetCore from 3.4.0 to 3.4.1](https://github.com/microsoft/aspire-samples/pull/2315)
- [Bump GitHubActionsTestLogger from 3.0.5 to 3.0.6 (#2313)](https://github.com/microsoft/aspire-samples/commit/3bb2b79a36ac61b108c42c029c1a8af840c222d0) - `2026-12-09T12:18:22Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump GitHubActionsTestLogger from 3.0.5 to 3.0.6](https://github.com/microsoft/aspire-samples/pull/2313)
- [build(deps): bump the angular-core group (#2312)](https://github.com/microsoft/aspire-samples/commit/6495671757943b1d6f3f7e9b34ae41fddb38dd99) - `2026-12-09T12:18:13Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the angular-core group in /samples/aspire-with-javascript/AspireJavaScript.Angular with 9 updates](https://github.com/microsoft/aspire-samples/pull/2312)
- [build(deps-dev): bump the vue-tooling group (#2311)](https://github.com/microsoft/aspire-samples/commit/17a6bb47e3d618489efbc03ce051675f6d410e5e) - `2026-12-09T12:18:06Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps-dev): bump the vue-tooling group in /samples/aspire-with-javascript/AspireJavaScript.Vue with 2 updates](https://github.com/microsoft/aspire-samples/pull/2311)
- [build(deps-dev): bump vite (#2310)](https://github.com/microsoft/aspire-samples/commit/c226725b930c75d1ce5bc8ca8e49c407a027e547) - `2026-12-09T12:18:02Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps-dev): bump vite from 8.4.0 to 8.4.1 in /samples/aspire-with-javascript/AspireJavaScript.Vite in the vite-tooling group](https://github.com/microsoft/aspire-samples/pull/2310)

### dotnet/msbuild (6 commit(s), signal 46)

Tags: `docs, human-authored`

- [Add CompressionLevel to the tar tasks (#15818)](https://github.com/dotnet/msbuild/commit/a3e5b8f3817b2e729026fb96d223e2af862e0a60) - `2026-12-10T03:47:34Z` - Viktor Hofer (@ViktorHofer) - PR: [Add CompressionLevel to the tar tasks](https://github.com/dotnet/msbuild/pull/15818)
- [Record the symbolic link mode in constructed tar entries (#15817)](https://github.com/dotnet/msbuild/commit/204c37f0709da653c5a6c6f8596544033f493aef) - `2026-12-10T03:43:23Z` - Viktor Hofer (@ViktorHofer) - PR: [Record the symbolic link mode in constructed tar entries](https://github.com/dotnet/msbuild/pull/15817)
- [Build MSBuildTaskHost without .NET Framework 3.5 installed (#15798)](https://github.com/dotnet/msbuild/commit/5533949cab5ba81b716f365ce1ef37376c7e32ff) - `2026-12-09T16:04:03Z` - Dustin Campbell (@DustinCampbell) - PR: [Build MSBuildTaskHost without .NET Framework 3.5 installed](https://github.com/dotnet/msbuild/pull/15798)
- [Use the evaluation context file system for the ->Exists() item functi…](https://github.com/dotnet/msbuild/commit/fdcae3e7d1c8c379edb47fe17698589407466ac9) - `2026-12-09T14:36:11Z` - Andy Gerlicher (@AndyGerlicher) - PR: [Use the evaluation context file system for the ->Exists() item function](https://github.com/dotnet/msbuild/pull/15759)
- [Log MSB4218 with the reason when MSBuild cannot connect to its worker…](https://github.com/dotnet/msbuild/commit/a0a69c872f71bf40bfc2018f140d59de2edb672d) - `2026-12-09T10:04:39Z` - Volodymyr Plita (@VolPlita) - PR: [Log MSB4218 with the reason when MSBuild cannot connect to its worker nodes](https://github.com/dotnet/msbuild/pull/15650)

### MicrosoftDocs/SupportArticles-docs (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/6c55c536350f38df0e1be7bf747cd533cb5a373d) - `2026-12-10T02:05:07Z` - Learn Build Service GitHub App
- [Merge pull request #13041 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/91a558ee20b1c8f5a286e5e6d241e18c9b3af91b) - `2026-12-10T02:03:12Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [AB#13659: AI Optimization and Freshness review: Performance degradati…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/afcfebdf58f6587dad73583e6515d5a15527aafa) - `2026-12-09T22:42:05Z` - Aarti Goyle (@aartig13)
- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/91f79a8fd3633e33ca2441159a027c2bf3efc946) - `2026-12-09T02:06:43Z` - Learn Build Service GitHub App
- [Merge pull request #13040 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/462b486ad2116ea072ce131cc00c6009171a83de) - `2026-12-09T02:05:10Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### MicrosoftDocs/power-platform (6 commit(s), signal 81)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/b04b67d94a6e7582c8f395ca7abda6328d5419c0) - `2026-12-10T01:04:12Z` - Learn Build Service GitHub App
- [Merge pull request #12317 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-platform/commit/0eb2c95244bfff735ed722627ff9011a7a4d6f64) - `2026-12-10T01:02:50Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Human review required for draft content: Manage FedRAMP compliance se…](https://github.com/MicrosoftDocs/power-platform/commit/df994913ec797a352533b816f660dffe1f04210c) - `2026-12-09T23:00:58Z` - Tapan Maniar (@tapanm-MSFT)
- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/e132fa339db22de48f256e08e7956c753e7e6660) - `2026-12-09T01:04:56Z` - Learn Build Service GitHub App
- [Merge pull request #12314 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-platform/commit/1e951fa11fe105370eabc1dfdd8b09bc922df03a) - `2026-12-09T01:03:35Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### microsoftgraph/msgraph-snippets-typescript (6 commit(s), signal 21)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #457 from microsoftgraph/dependabot/npm_and_yarn/m…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/40c51ab74e4dc90c554fb26b9e6c822bac45ba05) - `2026-12-09T21:25:49Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump minimatch and eslint](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/457)
- [Bump minimatch and eslint](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/9c72b616e362545a68c6e98c0e78e42a1ba44bf1) - `2026-12-09T21:25:12Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump minimatch and eslint](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/457)
- [Merge pull request #460 from microsoftgraph/dependabot/npm_and_yarn/e…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/813311f43989498756daace867160b4ddaacd3c0) - `2026-12-09T21:22:38Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump eslint-config-prettier from 10.1.8 to 10.1.9](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/460)
- [Merge pull request #459 from microsoftgraph/dependabot/github_actions…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/1d90801a6d9146f6582dc2101c5349c4560cea48) - `2026-12-09T21:22:21Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/459)
- [Bump eslint-config-prettier from 10.1.8 to 10.1.9](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/7be4dc50437b76f2eabf4a38f07667fb0bbcb1ed) - `2026-12-09T21:22:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump eslint-config-prettier from 10.1.8 to 10.1.9](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/460)

### MicrosoftDocs/dynamics365smb-devitpro-pb (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/95ba26b7bc241eaba2aac41b5ce7f992d7865030) - `2026-12-09T19:03:58Z` - Learn Build Service GitHub App
- [Merge pull request #8205 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/03747641c82b15c35cc8e321b98f82d8550b03bc) - `2026-12-09T19:03:10Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [implementation update 1 (#8202)](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/a05f9a8b02b6c73b85f62886bd730b5ba7e1404b) - `2026-12-09T13:42:16Z` - Brent Holtorf (@brentholtorf)
- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/a49c7bf79d60ceb0c90749efabd8f88e71eda6d6) - `2026-12-09T13:04:01Z` - Learn Build Service GitHub App
- [Merge pull request #8204 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/f7d370c354c0c6200bd958e4a834cb37b54cf841) - `2026-12-09T13:03:14Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### microsoft/finops-toolkit (6 commit(s), signal 81)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Assign storage access to managed identities of Cost Management export…](https://github.com/microsoft/finops-toolkit/commit/bed90d89f34ce2cc09bd7da067a74298c1c9619d) - `2026-12-09T16:45:56Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [Assign storage access to managed identities of Cost Management exports](https://github.com/microsoft/finops-toolkit/pull/2440)
- [feat(explorer): Rename FinOps multitool to FinOps Explorer (#2368)](https://github.com/microsoft/finops-toolkit/commit/28dfe65e20ddd3d3392d2c9b6b2181b815b07476) - `2026-12-09T16:41:49Z` - Zac Larsen (@z-larsen) - PR: [feat(explorer): Rename FinOps multitool to FinOps Explorer](https://github.com/microsoft/finops-toolkit/pull/2368)
- [🌐 Update commitment discount eligibility (December 2026) (#2471)](https://github.com/microsoft/finops-toolkit/commit/d31a65cbaf3b14006cce23974d09b4bb39b989ef) - `2026-12-09T16:39:58Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [🌐 Update commitment discount eligibility (December 2026)](https://github.com/microsoft/finops-toolkit/pull/2471)
- [🌐 Update instance size flexibility ratios (December 2026) (#2469)](https://github.com/microsoft/finops-toolkit/commit/e8fe7aceaf5891bd7ff10877091f9e5603f6ed74) - `2026-12-09T16:39:42Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [🌐 Update instance size flexibility ratios (December 2026)](https://github.com/microsoft/finops-toolkit/pull/2469)
- [feat(finops-hub): Support Microsoft Fabric F0 capacities (#2458)](https://github.com/microsoft/finops-toolkit/commit/89c057d868b73fb32aaa370dfa4cf3a862f33dd4) - `2026-12-09T16:38:36Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [feat(finops-hub): Support Microsoft Fabric F0 capacities](https://github.com/microsoft/finops-toolkit/pull/2458)

### Azure/ALZ-Bicep (6 commit(s), signal 31)

Tags: `bot-only, dependency-noise, docs, release-language, watchlist`

- [build: bump softprops/action-gh-release from 3.0.2 to 3.0.4 (#1189)](https://github.com/Azure/ALZ-Bicep/commit/7c1fcd48ac01d2e8f9708a7818b7311b9ce247cd) - `2026-12-09T08:06:52Z` - dependabot[bot] (@dependabot[bot]) - PR: [build: bump softprops/action-gh-release from 3.0.2 to 3.0.4](https://github.com/Azure/ALZ-Bicep/pull/1189)
- [build: bump github/codeql-action/upload-sarif from 4.37.9 to 4.39.5 (…](https://github.com/Azure/ALZ-Bicep/commit/bbc98029a7ef6daa0d17cd359c9f19fdfdaa16e9) - `2026-12-09T08:05:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [build: bump github/codeql-action/upload-sarif from 4.37.9 to 4.39.5](https://github.com/Azure/ALZ-Bicep/pull/1190)
- [build: bump actions/dependency-review-action from 5.0.0 to 5.0.1 (#1191)](https://github.com/Azure/ALZ-Bicep/commit/444cfe962aeba240cfe8dd06e4906de955ff0988) - `2026-12-09T08:05:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [build: bump actions/dependency-review-action from 5.0.0 to 5.0.1](https://github.com/Azure/ALZ-Bicep/pull/1191)
- [build: bump amannn/action-semantic-pull-request from 6.1.1 to 6.1.4 (…](https://github.com/Azure/ALZ-Bicep/commit/1991212b8eab5fe8abaa207fa892b8798b4e0a5c) - `2026-12-09T08:04:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [build: bump amannn/action-semantic-pull-request from 6.1.1 to 6.1.4](https://github.com/Azure/ALZ-Bicep/pull/1192)
- [build: bump ossf/scorecard-action from 2.4.4 to 2.6.0 (#1193)](https://github.com/Azure/ALZ-Bicep/commit/5eb346fa349bd931fc007f547ab89ae3ee470837) - `2026-12-09T08:04:34Z` - dependabot[bot] (@dependabot[bot]) - PR: [build: bump ossf/scorecard-action from 2.4.4 to 2.6.0](https://github.com/Azure/ALZ-Bicep/pull/1193)

### Azure/LogicAppsUX (5 commit(s), signal 120)

Tags: `docs, human-authored, release, watchlist`

- Release: [Release v5.1028.1](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1028.1) - `2026-12-09T14:07:06Z`
- [fix(data-mapper-v2): stabilize edge anchors and expose toolbar action…](https://github.com/Azure/LogicAppsUX/commit/21dfd19210645e0fad1fa55023cbe589f909ab14) - `2026-12-10T03:35:45Z` - preetriti1 (@preetriti1) - PR: [fix(data-mapper-v2): stabilize edge anchors and expose toolbar actions](https://github.com/Azure/LogicAppsUX/pull/9809)
- [feat(vscode): multi-project workspace wizard and activation reliabili…](https://github.com/Azure/LogicAppsUX/commit/f665b91053d56b6b4f4afa3937e8ca3658a62f11) - `2026-12-10T01:58:46Z` - preetriti1 (@preetriti1) - PR: [feat(vscode): multi-project workspace wizard and activation reliability](https://github.com/Azure/LogicAppsUX/pull/9811)
- [fix(vscode-react): synchronize Designer V2 Code view saves (#9763)](https://github.com/Azure/LogicAppsUX/commit/09e6aa7c441a3b89e1dab615cbb9be0b1e828593) - `2026-12-09T23:33:20Z` - Brian Lam (@lambrianmsft) - PR: [fix(vscode-react): synchronize Designer V2 Code view saves](https://github.com/Azure/LogicAppsUX/pull/9763)
- [fix(vscode): Add codeful projects context, disable switchToDotnetProj…](https://github.com/Azure/LogicAppsUX/commit/194d499ecd3b131a99309cfe3ecba3b6508e1947) - `2026-12-09T18:39:47Z` - Andrew Eldridge (@andrew-eldridge) - PR: [fix(vscode): Add codeful projects context, disable switchToDotnetProject for codeful](https://github.com/Azure/LogicAppsUX/pull/9822)
- [fix(designer): Show child run link while child workflow is running (#…](https://github.com/Azure/LogicAppsUX/commit/cc5562a436e2d017cfa99d293c162af68a847ef8) - `2026-12-08T23:11:06Z` - Carlos Castro Trejo (@ccastrotrejo) - PR: [fix(designer): Show child run link while child workflow is running](https://github.com/Azure/LogicAppsUX/pull/9817)

### MicrosoftDocs/azure-docs-sdk-node (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/dd56da226aff91846d0cc1624d53d3ca6071221a) - `2026-12-10T01:42:06Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/55de8a8f7d03c63dd1e0845f87a8045e4bc9b821) - `2026-12-09T23:05:22Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/057d5b1ab1b9f45cb10799aff4fdf41f1ad126f4) - `2026-12-09T14:32:06Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/8f23eac89d8666e5a99d2381bd10c496078bd3cf) - `2026-12-09T01:36:17Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/f5870c830afb9c3906e08587fbbd57f2404d17fb) - `2026-12-08T23:03:37Z` - azure-sdk (@azure-sdk)

### microsoft/fabric-analytics-roadshow-lab (5 commit(s), signal 85)

Tags: `human-authored, release, training`

- Release: [v0.1.4](https://github.com/microsoft/fabric-analytics-roadshow-lab/releases/tag/v0.1.4) - `2026-12-09T15:59:06Z`
- [Merge pull request #18 from jdocampo/jdocampo-fix-warehouse-item-refe…](https://github.com/microsoft/fabric-analytics-roadshow-lab/commit/d73e718cb32500221d4fea5739614df43945a325) - `2026-12-09T16:51:10Z` - Jorge Docampo (@jdocampo) - PR: [Fix Warehouse deployment reference and notebook markdown rendering](https://github.com/microsoft/fabric-analytics-roadshow-lab/pull/18)
- [Fix blank markdown lines so NEE results table renders](https://github.com/microsoft/fabric-analytics-roadshow-lab/commit/30f6b506db40eb955f3de64e9c55a1d02506350b) - `2026-12-09T16:44:56Z` - Jorge Docampo Carro - PR: [Fix Warehouse deployment reference and notebook markdown rendering](https://github.com/microsoft/fabric-analytics-roadshow-lab/pull/18)
- [Fix Warehouse item reference in notebook deployment parameters](https://github.com/microsoft/fabric-analytics-roadshow-lab/commit/20975887ea5e4676c5a6f2e19a627dc8580ed539) - `2026-12-09T16:05:02Z` - Jorge Docampo Carro - PR: [Fix Warehouse deployment reference and notebook markdown rendering](https://github.com/microsoft/fabric-analytics-roadshow-lab/pull/18)
- [Merge pull request #17 from jdocampo/jdocampo-spark-job-runtime-limit](https://github.com/microsoft/fabric-analytics-roadshow-lab/commit/4b51560320364a778ecaa6f1185f313f202c8653) - `2026-12-09T11:03:57Z` - Jorge Docampo (@jdocampo) - PR: [Stop the stream_bronze_and_silver SJD gracefully after a runtime limit](https://github.com/microsoft/fabric-analytics-roadshow-lab/pull/17)
- [Stop the stream_bronze_and_silver SJD gracefully after a runtime limit](https://github.com/microsoft/fabric-analytics-roadshow-lab/commit/36e0420fe114d7aa7eae9bca781bbf81f4dfeca9) - `2026-12-09T09:58:35Z` - Jorge Docampo Carro - PR: [Stop the stream_bronze_and_silver SJD gracefully after a runtime limit](https://github.com/microsoft/fabric-analytics-roadshow-lab/pull/17)

### Azure/azure-dev (4 commit(s), signal 129)

Tags: `human-authored, product:Azure AI, release, release-language, samples, watchlist`

- Release: [azure-dev-cli_1.40.2](https://github.com/Azure/azure-dev/releases/tag/azure-dev-cli_1.40.2) - `2026-12-09T23:04:09Z`
- [feat(agents): add uaenorth to Copilot harness regions (#11130)](https://github.com/Azure/azure-dev/commit/a6fa3903fe71ae70a9461f9be9c71a3a6c5ce1d0) - `2026-12-10T02:19:58Z` - Zhijie Huang (@hund030) - PR: [feat(agents): add uaenorth to Copilot harness regions](https://github.com/Azure/azure-dev/pull/11130)
- [`azd pipeline config`: keep a configured pipeline's auth method on re…](https://github.com/Azure/azure-dev/commit/21d79f62619039ec7b067948107332f07295feee) - `2026-12-10T02:05:53Z` - JeffreyCA (@JeffreyCA) - PR: [`azd pipeline config`: keep a configured pipeline's auth method on reruns](https://github.com/Azure/azure-dev/pull/11039)
- [Prepare azd v1.40.2 release changelog (#11137)](https://github.com/Azure/azure-dev/commit/6ba5f20eb1f6ea74b0afe0c4e675b6a3ea522d4a) - `2026-12-09T19:38:56Z` - Victor Vazquez (@vhvb1989) - PR: [Prepare azd v1.40.2 release changelog](https://github.com/Azure/azure-dev/pull/11137)
- [feat(telemetry): scan shared Foundry events (#11100)](https://github.com/Azure/azure-dev/commit/ee24a5fd8d5b68845d4553cddef271065a6e4016) - `2026-12-09T03:56:57Z` - JerryYang (@JerryYangKai) - PR: [feat(telemetry): scan shared Foundry events](https://github.com/Azure/azure-dev/pull/11100)

### microsoft/onnxruntime (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Fix WebGPU plugin EP to create and destroy OrtStatus instances using …](https://github.com/microsoft/onnxruntime/commit/ebfd25926a975d470d9ca41dd5e6dbd87c5b309e) - `2026-12-10T00:04:38Z` - Edward Chen (@edgchen1) - PR: [Fix WebGPU plugin EP to create and destroy OrtStatus instances using the ORT public API.](https://github.com/microsoft/onnxruntime/pull/34368)
- [Make test data staging a shared test target dependency (#34461)](https://github.com/microsoft/onnxruntime/commit/493af5a9d1d23f10a76ee7dac863b95925eec17d) - `2026-12-09T23:09:04Z` - Edward Chen (@edgchen1) - PR: [Make test data staging a shared test target dependency](https://github.com/microsoft/onnxruntime/pull/34461)
- [Fix causal convolution fusion rejecting Android tagged in-memory poi…](https://github.com/microsoft/onnxruntime/commit/07d73dfdcb2df53715deaa59577e350c63fd080f) - `2026-12-09T20:29:27Z` - Colm Donelan (@Colm-in-Arm) - PR: [Fix causal convolution fusion rejecting Android tagged in-memory pointers](https://github.com/microsoft/onnxruntime/pull/34455)
- [Build macOS NuGet binary without built-in WebGPU EP (#34173)](https://github.com/microsoft/onnxruntime/commit/f149721e558285aa2d37f3f1309bb4c7b589e29a) - `2026-12-09T02:01:38Z` - Edward Chen (@edgchen1) - PR: [Build macOS NuGet binary without built-in WebGPU EP](https://github.com/microsoft/onnxruntime/pull/34173)

### Azure/awesome-azd (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Use AND semantics for catalog filters (#1156)](https://github.com/Azure/awesome-azd/commit/f41bd5e68763bb8908eaf41b0f3ab4f496f25d9f) - `2026-12-09T23:36:11Z` - hemarina (@hemarina) - PR: [Use AND semantics for catalog filters](https://github.com/Azure/awesome-azd/pull/1156)
- [fix(deps): upgrade websocket-driver to 0.8.3 (#1157)](https://github.com/Azure/awesome-azd/commit/1cef2c930b83033449763ef8b21b8f636d595cf0) - `2026-12-09T22:58:26Z` - hemarina (@hemarina) - PR: [fix(deps): upgrade websocket-driver to 0.8.3](https://github.com/Azure/awesome-azd/pull/1157)
- [chore(deps): bump actions/setup-node from 7.1.0 to 7.2.0 (#1155)](https://github.com/Azure/awesome-azd/commit/e7d9ea857ce95e89b3ec7567bfc6c3b1ac6002b5) - `2026-12-09T05:42:34Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/Azure/awesome-azd/pull/1155)
- [Add Adobe Click analytics (#1148)](https://github.com/Azure/awesome-azd/commit/d16eb47f0d7c4d280aa02603ba44fe4a1fbf0cae) - `2026-12-09T03:52:52Z` - hemarina (@hemarina) - PR: [Add Adobe Click analytics](https://github.com/Azure/awesome-azd/pull/1148)

### MicrosoftDocs/azure-compute-docs (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/470613111272175942b9c9eafaf76278a30f9293) - `2026-12-09T23:02:08Z` - Learn Build Service GitHub App
- [Merge pull request #4483 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-compute-docs/commit/0b195693c0eeece8f66e786e428a0031300f6214) - `2026-12-09T23:01:01Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #4482 from drishtipeshwani09/dpeshwani/enclave-sha…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/f71ea3fb36bc56c2f1065a548f73f2f475e86057) - `2026-12-09T18:09:37Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #4410 from eehindero/eehindero-patch-463847](https://github.com/MicrosoftDocs/azure-compute-docs/commit/795fdffd742ad928bf0b7abfedee5a730abcf6b4) - `2026-12-09T17:18:41Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### OfficeDev/office-js-docs-pr (4 commit(s), signal 44)

Tags: `docs, human-authored`

- [[All Hosts] (publish) Update to match new Admin Center UI (#5947)](https://github.com/OfficeDev/office-js-docs-pr/commit/416f588193bf02167b0bae229761043d16d013bb) - `2026-12-09T21:55:59Z` - Rick Kirkham (@Rick-Kirkham) - PR: [[All Hosts] (publish) Update to match new Admin Center UI](https://github.com/OfficeDev/office-js-docs-pr/pull/5947)
- [[Word] Update samples article (#5949)](https://github.com/OfficeDev/office-js-docs-pr/commit/75e9a7ef97da2c50ee54575fa4c8777f6f1c3d10) - `2026-12-09T02:29:01Z` - Sam Ramon (@samantharamon) - PR: [[Word] Update samples article](https://github.com/OfficeDev/office-js-docs-pr/pull/5949)
- [[PowerPoint] Add link to sample (#5948)](https://github.com/OfficeDev/office-js-docs-pr/commit/70a1a5781fb63d4762e21f28c179b56819a4782d) - `2026-12-09T01:25:58Z` - Sam Ramon (@samantharamon) - PR: [[PowerPoint] Add link to sample](https://github.com/OfficeDev/office-js-docs-pr/pull/5948)
- [[Excel] (UI) Add link to Excel React sample (#5945)](https://github.com/OfficeDev/office-js-docs-pr/commit/a7f8777695f23a91358541df489e25576a9db4ef) - `2026-12-09T00:15:33Z` - Sam Ramon (@samantharamon) - PR: [[Excel] (UI) Add link to Excel React sample](https://github.com/OfficeDev/office-js-docs-pr/pull/5945)

### microsoft/WPF-Samples (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Extend build script: -Project, -Publish, -Clean and root build.cmd (#…](https://github.com/microsoft/WPF-Samples/commit/0cf356469b29e246ba5d16589ed5ec3e59c88b45) - `2026-12-09T11:01:43Z` - Dipesh Kumar (@dipeshmsft) - PR: [Extend build script: -Project, -Publish, -Clean and root build.cmd](https://github.com/microsoft/WPF-Samples/pull/830)
- [Retarget the WPF samples from .NET 10 to .NET 11 (#826)](https://github.com/microsoft/WPF-Samples/commit/af229e20e7accbb1bb3de1ab1454a05eab3731bf) - `2026-12-09T10:20:12Z` - Subhajit Mandal (@subhajitm) - PR: [Retarget the WPF samples from .NET 10 to .NET 11](https://github.com/microsoft/WPF-Samples/pull/826)
- [Fix eng build scripts and share helpers via common.ps1 (#829)](https://github.com/microsoft/WPF-Samples/commit/7ec22ddf72f13dcb281358cb0f8519777956f55b) - `2026-12-09T08:59:54Z` - Dipesh Kumar (@dipeshmsft) - PR: [Fix eng build scripts and share helpers via common.ps1](https://github.com/microsoft/WPF-Samples/pull/829)
- [Add WPFSamples.Accessibility.sln for the accessibility samples (#828)](https://github.com/microsoft/WPF-Samples/commit/7a16edced409c174751390251e28fa419a02d35b) - `2026-12-09T08:32:08Z` - Dipesh Kumar (@dipeshmsft) - PR: [Add WPFSamples.Accessibility.sln](https://github.com/microsoft/WPF-Samples/pull/828)

### OfficeDev/microsoft-teams-library-js (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [Raise next, react-router, sharp, qs and source-map-js for open Compon…](https://github.com/OfficeDev/microsoft-teams-library-js/commit/1d11d2c3510776268489348e79e4ddf87fb00351) - `2026-12-10T02:18:34Z` - Patrick Latter (@palatter) - PR: [Raise next, react-router, sharp, qs and source-map-js for open Component Governance alerts](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3231)
- [Start the Playwright and Android E2E stages with the build, and keep …](https://github.com/OfficeDev/microsoft-teams-library-js/commit/6b7c5a2ee4771feccac2f2bdef279084de041180) - `2026-12-09T21:41:29Z` - Patrick Latter (@palatter) - PR: [Start the Playwright and Android E2E stages with the build, and keep the restored pnpm store](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3241)
- [Update launch source (#3237)](https://github.com/OfficeDev/microsoft-teams-library-js/commit/c99a32c2548548e2fda62947b4db4adf45cb0589) - `2026-12-08T23:21:45Z` - Felicity Liu (@FelicityRooting) - PR: [Update launch source](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3237)

### MicrosoftDocs/azure-monitor-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #5904 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/e5cba5c099beff6c19164c3dddfa01bf7fbbc293) - `2026-12-09T23:10:44Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update PostgreSQL failover tutorial for current Chaos Studio experien…](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/a39f78b4351eb9aa7f463d7dc0093492f439c374) - `2026-12-09T21:06:25Z` - Karla Escobar (@karla-escobar)
- [Merge pull request #5902 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/87af949f441b6394c5ae53c5c868be1390dca2b2) - `2026-12-08T23:13:02Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure/homebrew-azd (3 commit(s), signal 88)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.40.2](https://github.com/Azure/homebrew-azd/commit/af49f1bd3261a49f28c7f732d3ea78c5f757edf0) - `2026-12-09T23:10:09Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.40.2-daily.7163037](https://github.com/Azure/homebrew-azd/commit/9316fb1bc6e250a42d101eaaf1e086807d38ce15) - `2026-12-09T21:19:21Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.41.0-beta.1-daily.7159794](https://github.com/Azure/homebrew-azd/commit/8c235dd15e3e9b41219c0d7ca5c0169b1d383b61) - `2026-12-09T06:19:16Z` - azure-sdk (@azure-sdk)

### microsoft/kiota (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, watchlist`

- [feat: confirm resolved OpenAPI download URLs (#8716)](https://github.com/microsoft/kiota/commit/feff3d7566cd128877b42736b61e941841597cb6) - `2026-12-09T19:40:02Z` - Gavin Barron (@gavinbarron) - PR: [feat: confirm resolved OpenAPI download URLs](https://github.com/microsoft/kiota/pull/8716)
- [test: add deserialization boundary assurance (#8699)](https://github.com/microsoft/kiota/commit/e2e48e0e2a077dc45d0e4666f16fa09bef40bc21) - `2026-12-09T19:11:13Z` - Gavin Barron (@gavinbarron) - PR: [test: add deserialization boundary assurance](https://github.com/microsoft/kiota/pull/8699)
- [fix: register model lifecycle before publishing class (#8712)](https://github.com/microsoft/kiota/commit/25d5bdafa5941cc4d769649fd4ec9749e40b7939) - `2026-12-09T19:08:42Z` - Gavin Barron (@gavinbarron) - PR: [fix: register model lifecycle before publishing class](https://github.com/microsoft/kiota/pull/8712)

### MicrosoftDocs/cloud-adoption-framework (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/cloud-ad…](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/58cbdabfa11cda2f4b5b580eb7f8ff36c3fe86c5) - `2026-12-09T19:05:45Z` - Learn Build Service GitHub App
- [Merge pull request #7476 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/7dc65ff6787996270f590841c66a1b470928117b) - `2026-12-09T19:04:44Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Pqc updates v2 (#7475)](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/a9688c2aa1830d469ed54012386c384cf6f8b9ab) - `2026-12-09T18:29:38Z` - Stephen Sumner (@stephen-sumner)

### MicrosoftDocs/dynamics365smb-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/9482480f93fe5f937438dc0e52a9e95bb8b79a0b) - `2026-12-09T19:03:54Z` - Learn Build Service GitHub App
- [Merge pull request #5328 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/304a3b30dc268299b943fcc3550970f05a290418) - `2026-12-09T19:03:07Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [bank rec examples (#5326)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/72e90175dec0b8eda0782b3a4108aea823b3d7ff) - `2026-12-09T13:54:43Z` - Brent Holtorf (@brentholtorf)

### MicrosoftLearning/mslearn-azure-ai (3 commit(s), signal 78)

Tags: `human-authored, training, watchlist`

- [Auto-generated zip files [skip ci]](https://github.com/MicrosoftLearning/mslearn-azure-ai/commit/863fa727a990956d7504c996c551f70c32c108f2) - `2026-12-09T18:31:01Z` - GitHub Action (@actions-user)
- [Merge pull request #291 from MicrosoftLearning/resolve-issues](https://github.com/MicrosoftLearning/mslearn-azure-ai/commit/02aee0e2dd498d95797a137cbd4c0974f28d983c) - `2026-12-09T18:30:47Z` - JeffKoMS (@JeffKoMS) - PR: [Fixes 288, 289, and 290](https://github.com/MicrosoftLearning/mslearn-azure-ai/pull/291)
- [Fixes 288, 289, and 290](https://github.com/MicrosoftLearning/mslearn-azure-ai/commit/05e8f5e38486e8d77cf48a146a19c979745c2d2a) - `2026-12-09T18:28:48Z` - jeffkoms (@JeffKoMS) - PR: [Fixes 288, 289, and 290](https://github.com/MicrosoftLearning/mslearn-azure-ai/pull/291)

### dotnet/android-api-docs (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [Fix documentation claims in Android.Views methods (#2117)](https://github.com/dotnet/android-api-docs/commit/e9979ba53882888b44e8d00218e4a93239235d72) - `2026-12-09T16:12:31Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Views methods](https://github.com/dotnet/android-api-docs/pull/2117)
- [Fix documentation claims in Android.Media methods (#2116)](https://github.com/dotnet/android-api-docs/commit/5151b93738212da1d48d1103aac5915dc34bd6c9) - `2026-12-09T08:09:33Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Media methods](https://github.com/dotnet/android-api-docs/pull/2116)
- [Add link and .NET-adaptation repair patterns and apply them repo-wide…](https://github.com/dotnet/android-api-docs/commit/313b7e300a01cf2559ac0ca7d24e546668fd58fb) - `2026-12-09T00:11:59Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Add link and .NET-adaptation repair patterns and apply them repo-wide](https://github.com/dotnet/android-api-docs/pull/2115)

### Azure/certlc (3 commit(s), signal 118)

Tags: `human-authored, release, training, watchlist`

- Release: [v2.0.0 – LAB modernization](https://github.com/Azure/certlc/releases/tag/v2.0.0) - `2026-12-09T13:47:22Z`
- [Merge pull request #2 from Azure/dependabot/github_actions/actions/ch…](https://github.com/Azure/certlc/commit/17bf65237dadfe521be2f3fb96e4df350e4e3b30) - `2026-12-09T15:45:26Z` - Fabio Masciotra (@fabmas) - PR: [Bump actions/checkout from 4 to 7](https://github.com/Azure/certlc/pull/2)
- [Bump actions/checkout from 4 to 7](https://github.com/Azure/certlc/commit/43d76cb1e154a7fd0cbd9e06497b4c9d533f0487) - `2026-12-09T13:39:06Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/checkout from 4 to 7](https://github.com/Azure/certlc/pull/2)
- [Merge pull request #1 from fabmas/fabmas-fix-lab-public-ip-standard](https://github.com/Azure/certlc/commit/a538cd5ef76c93b81f4bca238212f80dca3a2ae1) - `2026-12-09T13:38:24Z` - Fabio Masciotra (@fabmas) - PR: [Modernize LAB for current Azure (Standard IP, NAT, v7 VMs, WS2025 DC, latest APIs)](https://github.com/Azure/certlc/pull/1)

### Azure-Samples/azure-monitor-lab (3 commit(s), signal 88)

Tags: `human-authored, product:PowerShell, release-language, samples, watchlist`

- [Merge pull request #102 from Azure-Samples/integration](https://github.com/Azure-Samples/azure-monitor-lab/commit/fba088b0af35f4e57f1f75c072de2845fa52dbc1) - `2026-12-09T13:43:40Z` - claestom (@claestom) - PR: [release: promote PowerShell confirmation switch fix](https://github.com/Azure-Samples/azure-monitor-lab/pull/102)
- [Merge pull request #101 from Azure-Samples/fix/powershell-force-switch](https://github.com/Azure-Samples/azure-monitor-lab/commit/c36622c54b084a908de058af705e7d508cdc5ba5) - `2026-12-09T13:36:13Z` - claestom (@claestom) - PR: [fix: use PowerShell -Force switches with -Yes compatibility](https://github.com/Azure-Samples/azure-monitor-lab/pull/101)
- [fix: use conventional Force confirmation switches](https://github.com/Azure-Samples/azure-monitor-lab/commit/8c8791d87d227b73e442ee7ddd30a547dafec4b9) - `2026-12-09T13:06:22Z` - Tom Claes (@claestom) - PR: [fix: use PowerShell -Force switches with -Yes compatibility](https://github.com/Azure-Samples/azure-monitor-lab/pull/101)

### MicrosoftDocs/power-automate-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-au…](https://github.com/MicrosoftDocs/power-automate-docs/commit/ffebcf13dd74c0da92cfd9f5fef76a1f704b4d98) - `2026-12-09T13:04:16Z` - Learn Build Service GitHub App
- [Merge pull request #3982 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-automate-docs/commit/23da7ade6ce06459f5920585cafd47156d9b3bf1) - `2026-12-09T13:03:14Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update run owner restrictions](https://github.com/MicrosoftDocs/power-automate-docs/commit/397d98c17585c0cd33ae3a2e7849532b108ca4d8) - `2026-12-09T10:54:38Z` - Shweta (@shwetamurkute)

### microsoft/power-pages-samples (3 commit(s), signal 78)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Add a Power Pages SDK sample: 311 site and mobile app (#241)](https://github.com/microsoft/power-pages-samples/commit/960799cb1a68bbb7ef1d5c4d431c58353ffc58c7) - `2026-12-09T05:38:02Z` - bipuldeora (@bipuldeora) - PR: [Add a Power Pages SDK sample: 311 site and mobile app](https://github.com/microsoft/power-pages-samples/pull/241)
- [Fix Dependabot alerts across SPA samples and templates (#247)](https://github.com/microsoft/power-pages-samples/commit/c26d38e1a5414d2674d91c3edf7bdc3f1024808e) - `2026-12-09T05:35:31Z` - Priyanshu Agrawal (@priyanshu92) - PR: [Fix Dependabot alerts across SPA samples and templates](https://github.com/microsoft/power-pages-samples/pull/247)
- [Bump the github-actions group across 1 directory with 4 updates (#243)](https://github.com/microsoft/power-pages-samples/commit/8fc4a385d0b15f92f04df6ef83f10da2493fa704) - `2026-12-09T04:40:42Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group across 1 directory with 4 updates](https://github.com/microsoft/power-pages-samples/pull/243)

### Azure/AI-Landing-Zones (2 commit(s), signal 27)

Tags: `bot-only, docs, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/3e4b6e125f5d3fd452479568f79b218eedf923a1) - `2026-12-10T00:25:37Z` - github-actions[bot] (@github-actions[bot])
- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/9e4e574b26afeac99194f19092ceb9a30ee63b62) - `2026-12-09T00:34:35Z` - github-actions[bot] (@github-actions[bot])

### MicrosoftDocs/MicrosoftCollaboratePortal (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Update support.md with new links and formatting (#259)](https://github.com/MicrosoftDocs/MicrosoftCollaboratePortal/commit/9ff3022d36b0202da7648431bee13267abb0fc0e) - `2026-12-09T23:28:30Z` - Mike Stokke (@mikestokke) - PR: [Update support.md with new links and formatting](https://github.com/MicrosoftDocs/MicrosoftCollaboratePortal/pull/259)
- [Updating documentation on how to submit an incident for support cases…](https://github.com/MicrosoftDocs/MicrosoftCollaboratePortal/commit/8caa91652e31464a68bb5b81eaa89382826617dc) - `2026-12-08T23:09:22Z` - Mike Stokke (@mikestokke) - PR: [Updating documentation on how to submit an incident for support cases both in partner center and microsoft engage center.](https://github.com/MicrosoftDocs/MicrosoftCollaboratePortal/pull/258)

### MicrosoftDocs/azure-docs-sdk-cpp (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/9922c84530b3fad73dee8cd6f2d0e8d42e7f505f) - `2026-12-09T23:19:40Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/e53e2569e539f11cd97560bc16c29f3c180e82ca) - `2026-12-08T23:22:27Z` - azure-sdk (@azure-sdk)

### microsoft/zerotrustassessment (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Click-Thru Demo Updates (#1654)](https://github.com/microsoft/zerotrustassessment/commit/4726463cf903ee42f1bd6f6bdbafe11d09ef5bbd) - `2026-12-09T22:26:20Z` - Tyler Chan (@tylchan) - PR: [Click-Thru Demo Updates](https://github.com/microsoft/zerotrustassessment/pull/1654)
- [Click-Thru Demo Updates](https://github.com/microsoft/zerotrustassessment/commit/1dbf7fb850012101f9286dc32f9b6e4b71a50da0) - `2026-12-09T21:18:51Z` - Tyler Chan (@tylchan) - PR: [Click-Thru Demo Updates](https://github.com/microsoft/zerotrustassessment/pull/1654)

### Azure-Samples/explore-iot-operations (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Modify README.md and add SUPPORT.md file (#235)](https://github.com/Azure-Samples/explore-iot-operations/commit/32cf3a15a7eadefd4a523e2795bac7cd6f544456) - `2026-12-09T19:51:49Z` - Jimaco Brannian (@Jimaco-MS2026) - PR: [Modify README.md and add SUPPORT.md file](https://github.com/Azure-Samples/explore-iot-operations/pull/235)
- [Add issue template files (#236)](https://github.com/Azure-Samples/explore-iot-operations/commit/1707db946fceb58eef53a8e95146119d24fcf6c5) - `2026-12-09T19:10:33Z` - Jimaco Brannian (@Jimaco-MS2026) - PR: [Add issue template files](https://github.com/Azure-Samples/explore-iot-operations/pull/236)

### MicrosoftDocs/minecraft-creator (2 commit(s), signal 87)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/minecraf…](https://github.com/MicrosoftDocs/minecraft-creator/commit/d0dc7ed879c74d25f76a05eeb5e50da46df65b2f) - `2026-12-09T17:15:26Z` - Learn Build Service GitHub App
- [Updating reference documentation for 1.27.0-preview.22](https://github.com/MicrosoftDocs/minecraft-creator/commit/d4e5e2ad18e9cc353ce980056e5700acdb63c4cb) - `2026-12-09T17:14:13Z` - mcautoma (@mcbuildmsft)

### dotnet/docs-actions (2 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump prettier in /ops-build-reporter in the npm group (#58)](https://github.com/dotnet/docs-actions/commit/5161e1860efef075f243803ce79a11b30dbe1a34) - `2026-12-09T16:44:01Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump prettier from 3.10.1 to 3.10.2 in /ops-build-reporter in the npm group](https://github.com/dotnet/docs-actions/pull/58)
- [Bump the npm group in /status-checker with 2 updates (#57)](https://github.com/dotnet/docs-actions/commit/75553b6eee8e99b6800cfb4696e4197b382cd071) - `2026-12-09T16:43:57Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the npm group in /status-checker with 2 updates](https://github.com/dotnet/docs-actions/pull/57)

### MicrosoftLearning/mslearn-postgresql (2 commit(s), signal 87)

Tags: `human-authored, release-language, training, watchlist`

- [Modify lab details for Azure HorizonDB cluster](https://github.com/MicrosoftLearning/mslearn-postgresql/commit/e5a566eed49ccf97b8d008d8ed03fb3dfa8976ba) - `2026-12-09T16:39:44Z` - MScalopez (@MScalopez)
- [released](https://github.com/MicrosoftLearning/mslearn-postgresql/commit/75073b9b019b8b375e783858e0fce42cac798b78) - `2026-12-09T16:31:30Z` - MScalopez (@MScalopez)

### Azure-Samples/azure-app-platform-templates (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Parallelize Dealership web startup and add phase telemetry (#19)](https://github.com/Azure-Samples/azure-app-platform-templates/commit/d228322cba58c58f0bb476305365bb0771f3652a) - `2026-12-09T15:54:44Z` - Paul Yuknewicz (@paulyuk) - PR: [Parallelize Dealership web startup and add phase telemetry](https://github.com/Azure-Samples/azure-app-platform-templates/pull/19)
- [Fix keyless AI Gateway and federated MCP skill authentication (#18)](https://github.com/Azure-Samples/azure-app-platform-templates/commit/d62fda8f9f98062eff87d3dbec8ddb236f2c4825) - `2026-12-09T15:54:24Z` - Paul Yuknewicz (@paulyuk) - PR: [Fix keyless AI Gateway and federated MCP skill authentication](https://github.com/Azure-Samples/azure-app-platform-templates/pull/18)

### Azure/dacs (2 commit(s), signal 77)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #216 from Azure/fix/bump-golang-x-net](https://github.com/Azure/dacs/commit/edd4301b0050a6cf420677ce7f42382e19d5ff4c) - `2026-12-09T14:39:45Z` - Hrishikesh Kashyap (@Hrishikeshkashyap) - PR: [build(deps): bump golang.org/x/net from 0.61.0 to 0.63.0](https://github.com/Azure/dacs/pull/216)
- [build(deps): bump golang.org/x/net from 0.61.0 to 0.63.0](https://github.com/Azure/dacs/commit/5d80793ec25143d09eae1f1f8086d82269661376) - `2026-12-09T13:29:47Z` - Hrishikesh Kashyap (@Hrishikeshkashyap) - PR: [build(deps): bump golang.org/x/net from 0.61.0 to 0.63.0](https://github.com/Azure/dacs/pull/216)

### Azure-Samples/foundry-local-model-catalog (2 commit(s), signal 77)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Merge pull request #144 from Azure-Samples/update-catalog-195440606](https://github.com/Azure-Samples/foundry-local-model-catalog/commit/20ddf2df95bb4b078b05019fa71859e3e7f5d22b) - `2026-12-09T09:56:25Z` - Gal Mitrani (@galmitrani) - PR: [Update MODEL_CATALOG.md (195440606)](https://github.com/Azure-Samples/foundry-local-model-catalog/pull/144)
- [Update MODEL_CATALOG.md (build 195440606)](https://github.com/Azure-Samples/foundry-local-model-catalog/commit/87fb51b3926b4e5c41520bfbc3419972cf91a228) - `2026-12-09T03:05:35Z` - ado-pr-bot - PR: [Update MODEL_CATALOG.md (195440606)](https://github.com/Azure-Samples/foundry-local-model-catalog/pull/144)

### Azure-Samples/Spec2Cloud (2 commit(s), signal 0)

Tags: `bot-only, samples`

- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/900e96778aa5e3ea9205b38edaebf198f1041af5) - `2026-12-09T04:07:15Z` - github-actions[bot] (@github-actions[bot])
- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/204d3b08a62f1c3b35ce71a30173b6948f1130a1) - `2026-12-09T03:07:45Z` - github-actions[bot] (@github-actions[bot])

### microsoft/simplechat (2 commit(s), signal 82)

Tags: `docs, human-authored, release`

- Release: [SimpleChat 1.0.116](https://github.com/microsoft/simplechat/releases/tag/v1.0.116) - `2026-12-09T00:27:37Z`
- [Merge pull request #2146 from microsoft/Staging](https://github.com/microsoft/simplechat/commit/9cc601d48fad6fa02240b25048e6114b7972640f) - `2026-12-09T00:27:00Z` - Paul Lizer (@paullizer) - PR: [Staging to main for SimpleChat 1.0.116](https://github.com/microsoft/simplechat/pull/2146)
- [Merge pull request #2135 from microsoft/Development](https://github.com/microsoft/simplechat/commit/52fe0ba29fbcdd09cca7642682e102591085a017) - `2026-12-08T22:17:06Z` - Paul Lizer (@paullizer) - PR: [Development to Staging for SimpleChat 1.0.106](https://github.com/microsoft/simplechat/pull/2135)

### microsoft/viva-insights-sample-code (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #51 from microsoft/dependabot/github_actions/githu…](https://github.com/microsoft/viva-insights-sample-code/commit/cb132100b4d4f9e19b663fc7eb70aa5ee458c392) - `2026-12-09T00:17:31Z` - Martin Chan (@martinctc) - PR: [build(deps): bump ruby/setup-ruby from 1.344.0 to 1.346.0 in the github-actions group](https://github.com/microsoft/viva-insights-sample-code/pull/51)
- [build(deps): bump ruby/setup-ruby](https://github.com/microsoft/viva-insights-sample-code/commit/1e484e8d26435e86bcd551254a2fa5ea53d17ea4) - `2026-12-08T23:13:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump ruby/setup-ruby from 1.344.0 to 1.346.0 in the github-actions group](https://github.com/microsoft/viva-insights-sample-code/pull/51)

### Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2 (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #841 from hossnrabbit/ci/scheduled-idweb-updater](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/0d47a38a8db3526729202cd86af9c83defae3718) - `2026-12-08T23:14:35Z` - hossnrabbit (@hossnrabbit) - PR: [Add manual IdWeb maintenance updater](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/841)
- [Apply hosted fork findings to updater permissions and evidence placement](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/582a3bcfd5e493576233f881eb5a236af4d39f52) - `2026-12-08T23:01:36Z` - Jalil Abdullayev - PR: [Add manual IdWeb maintenance updater](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/841)

### Azure/AppConfiguration (1 commit(s), signal 86)

Tags: `human-authored, release-language, samples, watchlist`

- [add release notes for v2.6.9 (#1190)](https://github.com/Azure/AppConfiguration/commit/10dcaedfaebd792b193b37449dab20e6bf8e39d0) - `2026-12-10T04:06:00Z` - linglingye001 (@linglingye001) - PR: [Add release notes for K8s Provider v2.6.9](https://github.com/Azure/AppConfiguration/pull/1190)

### microsoft/mcp-dotnet-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update metadata.json](https://github.com/microsoft/mcp-dotnet-samples/commit/33079d7a4af44204327acd1b999500a6dd5dcd9e) - `2026-12-10T03:13:45Z` - GitHub Actions (@actions-user)

### Azure/azure-quickstart-templates (1 commit(s), signal 86)

Tags: `human-authored, release-language, samples, watchlist`

- [[Bicep Migration] Support simple bulk quickstart Bicep conversion pro…](https://github.com/Azure/azure-quickstart-templates/commit/324d66d521c39c3daf9324141b1b8a09a537be31) - `2026-12-10T00:20:53Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Support simple bulk quickstart Bicep conversion process](https://github.com/Azure/azure-quickstart-templates/pull/14934)

### MicrosoftDocs/sysinternals (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [December 2026 Sysinternals release (#1032)](https://github.com/MicrosoftDocs/sysinternals/commit/15019e5c0ae258dd2010c7e266dede3a50e6814e) - `2026-12-09T23:58:21Z` - Alex Mihaiuc (@foxmsft) - PR: [December 2026 Sysinternals release](https://github.com/MicrosoftDocs/sysinternals/pull/1032)

### Azure/terraform-azurerm-avm-res-devtestlab-lab (1 commit(s), signal 26)

Tags: `bot-only, training, watchlist`

- [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-res-devtestlab-lab/commit/54aca2d1ab97f5b384115734a9d1d36114499ed8) - `2026-12-09T22:20:24Z` - azure-verified-modules[bot] (@azure-verified-modules[bot]) - PR: [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-res-devtestlab-lab/pull/97)

### Azure-Samples/azure-container-storage-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #8 from ramasai1/fix-cassandra-example](https://github.com/Azure-Samples/azure-container-storage-samples/commit/d5d20089f6e6e68df213722c71b16725190d4cc2) - `2026-12-09T21:33:06Z` - Saurabh Sharma (@saurabh0501) - PR: [Add the `--ephemeral-disk-volume-type` volume to accept PVCs with container storage](https://github.com/Azure-Samples/azure-container-storage-samples/pull/8)

### Azure/terraform-azurerm-avm-ptn-commercial-marketplace (1 commit(s), signal 26)

Tags: `bot-only, samples, watchlist`

- [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/commit/abe65e766817da50159b2beb5e986ae5145c321b) - `2026-12-09T21:16:59Z` - azure-verified-modules[bot] (@azure-verified-modules[bot]) - PR: [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/pull/83)

### MicrosoftLearning/mslearn-fabric (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Enhance lab instructions and improve clarity and assets (#482)](https://github.com/MicrosoftLearning/mslearn-fabric/commit/2f862da67e103eff0b8ca57b6432f1f9b26195d7) - `2026-12-09T19:33:24Z` - v-vfarias (@v-vfarias) - PR: [Enhance lab instructions and improve clarity and assets](https://github.com/MicrosoftLearning/mslearn-fabric/pull/482)

### Azure/iot-operations-sdks (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [[.NET] Report an out-of-range HLC timestamp as an invalid header (#1564)](https://github.com/Azure/iot-operations-sdks/commit/4233b71f325f77e98dd2354861e8f69d61141a5d) - `2026-12-09T19:15:41Z` - Maxim Semenov (@maximsemenov80) - PR: [[.NET] Report an out-of-range HLC timestamp as an invalid header](https://github.com/Azure/iot-operations-sdks/pull/1564)

### dotnet/roslynator (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Add Roslynator.Testing.CSharp.XunitV3 package for xunit.v3 (#1873)](https://github.com/dotnet/roslynator/commit/23e30d9dcf18578c903c707180ff963fac176602) - `2026-12-09T18:36:45Z` - Josef Pihrt (@josefpihrt) - PR: [Add Roslynator.Testing.CSharp.XunitV3 package for xunit.v3](https://github.com/dotnet/roslynator/pull/1873)

### MicrosoftDocs/windows-driver-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Driver Shiproom Calendar 2027 (#3337)](https://github.com/MicrosoftDocs/windows-driver-docs/commit/d2658c167deb54e21a64861bfb1cd4f47e5a9f1b) - `2026-12-09T18:17:29Z` - LinlinCao (@LinlinCao)

### Azure/setup-azd (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [Bump the "all-dependencies" group with 2 updates across multiple ecos…](https://github.com/Azure/setup-azd/commit/b1ac64e08924e1956f720f5ec204e9e30b002a1e) - `2026-12-09T18:08:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the "all-dependencies" group with 2 updates across multiple ecosystems](https://github.com/Azure/setup-azd/pull/663)

### Azure-Samples/iot-middleware-freertos-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update azure-iot-middleware-freertos submodule to latest main (cc58e0…](https://github.com/Azure-Samples/iot-middleware-freertos-samples/commit/252810a7e62603729fb7aa3972b4b9f1207c90e3) - `2026-12-09T17:59:16Z` - Ewerton Scaboro da Silva (@ewertons) - PR: [Update azure-iot-middleware-freertos submodule to latest main (cc58e00)](https://github.com/Azure-Samples/iot-middleware-freertos-samples/pull/407)

### microsoft/playwright.dev (1 commit(s), signal 0)

Tags: `bot-only, docs`

- [feat(roll): roll to ToT Playwright (09-12-26) (#2207)](https://github.com/microsoft/playwright.dev/commit/3cd6070cc2e3a2473e5900f30a433bbc6974f8f6) - `2026-12-09T17:20:32Z` - microsoft-playwright-automation[bot] (@microsoft-playwright-automation[bot]) - PR: [feat(roll): roll to ToT Playwright (roll/next-09-12-26)](https://github.com/microsoft/playwright.dev/pull/2207)

### microsoft/TypeAgent (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Update Node 26 minimum, CI, and production image to 26.14.0 (#3310)](https://github.com/microsoft/TypeAgent/commit/804c2f59d7d30a5684cce1e6abf70b09149db570) - `2026-12-09T17:07:32Z` - Hillary Mutisya (@hillary-mutisya) - PR: [Update Node 26 minimum, CI, and production image to 26.14.0](https://github.com/microsoft/TypeAgent/pull/3310)

### dotnet/ef6 (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Fix inheritance roundtrip test database collision (#2419)](https://github.com/dotnet/ef6/commit/2d2d35368229a2b8926b8c7ef073c43cd1654a34) - `2026-12-09T17:07:20Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Fix inheritance roundtrip test database collision](https://github.com/dotnet/ef6/pull/2419)

### microsoft/entrabot (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [fix(daily-summary): prevent duplicate sends from stale claims (#191)](https://github.com/microsoft/entrabot/commit/126eced995c6d372da2fa2967bf06a07a1f2ef3c) - `2026-12-09T16:36:26Z` - Brandon Werner (@brandwe) - PR: [fix(daily-summary): prevent duplicate sends from stale claims](https://github.com/microsoft/entrabot/pull/191)

### dotnet/blazor-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Lower MaxPasskeyCount to 10 (#700)](https://github.com/dotnet/blazor-samples/commit/467b86bbd1e51ef1d17c22ff2d91d9a4ff28b505) - `2026-12-09T15:52:40Z` - Youssef Fahmy (@Youssef1313) - PR: [Lower MaxPasskeyCount to 10](https://github.com/dotnet/blazor-samples/pull/700)

### MicrosoftDocs/PowerShell-Docs (1 commit(s), signal 86)

Tags: `docs, human-authored, product:PowerShell, release-language, watchlist`

- [Update What's New in PowerShell 7.6 for the 7.6.7 to 7.6.10 releases …](https://github.com/MicrosoftDocs/PowerShell-Docs/commit/7807d45376c932941f7b10b2ca7199785458463d) - `2026-12-09T15:30:52Z` - Jason Helmick (@theJasonHelmick) - PR: [Update What's New in PowerShell 7.6 for the 7.6.7 to 7.6.10 releases](https://github.com/MicrosoftDocs/PowerShell-Docs/pull/13434)

### microsoft/kiota-typescript (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [auto dependabot: bump actions/setup-node from 7.1.0 to 7.2.0 (#2271)](https://github.com/microsoft/kiota-typescript/commit/e36480e3432660329c564fbb57ec3f65b66ebe42) - `2026-12-09T15:27:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoft/kiota-typescript/pull/2271)

### Azure-Samples/iot-edge-opc-plc (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump KubernetesClient from 21.0.8 to 21.0.41 (#609)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/e051147371199c1ef248eaaced18745c707ad037) - `2026-12-09T14:12:20Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump KubernetesClient from 21.0.8 to 21.0.41](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/609)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/2d098e06fdbc2c528affd65d793234b80502ef8b) - `2026-12-09T12:54:48Z` - docsreference@microsoft.com - PR: [Auto Publish – main to live - 2026-12-09 23:00 UTC](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6425)

### microsoft/Agent365-Samples (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Migrate samples to Agent 365 SDK v3 and fix the LangChain quickstart …](https://github.com/microsoft/Agent365-Samples/commit/fb81324347ed703b270211df3487a5be39689d04) - `2026-12-09T10:20:53Z` - Rick Brighenti (@rbrighenti) - PR: [Migrate samples to Agent 365 SDK v3 and fix the LangChain quickstart](https://github.com/microsoft/Agent365-Samples/pull/364)

### dotnet/EntityFramework.Docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Document AsNoTracking requirement when querying owned entities withou…](https://github.com/dotnet/EntityFramework.Docs/commit/5ca5a0df1a5b12c6507ead5056cb44c655cc9b3d) - `2026-12-09T09:51:50Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Document AsNoTracking requirement when querying owned entities without the owner](https://github.com/dotnet/EntityFramework.Docs/pull/5554)

### microsoft/foundry-local-on-windowsserver-samples (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [Bump cross-spawn from 7.0.6 to 7.1.2 in /MCP-ToolCalling/mcp-servers/…](https://github.com/microsoft/foundry-local-on-windowsserver-samples/commit/88e0ebc39f96f6b7441e7aab7bf54a2774c37231) - `2026-12-09T08:03:22Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump cross-spawn from 7.0.6 to 7.1.2 in /MCP-ToolCalling/mcp-servers/weather](https://github.com/microsoft/foundry-local-on-windowsserver-samples/pull/53)

### Azure-Samples/azure-spring-boot-samples (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump the github-actions group with 3 updates (#880)](https://github.com/Azure-Samples/azure-spring-boot-samples/commit/9c03892c4f55762d2ce9cb1f4aaab9d0cc4f5e7f) - `2026-12-09T07:45:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 3 updates](https://github.com/Azure-Samples/azure-spring-boot-samples/pull/880)

### Azure/ResiliencyInAzure (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Revise roles for drill management in rbac.md](https://github.com/Azure/ResiliencyInAzure/commit/49d09ac49213fd028d8208e9bc0b6771edcef4f7) - `2026-12-09T06:58:55Z` - kalyaninamuduri (@kalyaninamuduri)

### MicrosoftDocs/webview2-winrt-reference (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [WebView2: Update documentation for 160.0.4438.0 (#152)](https://github.com/MicrosoftDocs/webview2-winrt-reference/commit/920207bb014ff8661de189cad8acdc5682f0b168) - `2026-12-09T06:44:34Z` - vootlasaichandu (@vootlasaichandu) - PR: [WebView2: Update documentation for 160.0.4438.0](https://github.com/MicrosoftDocs/webview2-winrt-reference/pull/152)

### Azure-Samples/azure-sql-db-vector-search (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [MSSQL vector benchmark (#25)](https://github.com/Azure-Samples/azure-sql-db-vector-search/commit/81f5147da26ef16dae8c9e70f21d0fb7ff8ed23d) - `2026-12-09T06:00:57Z` - Aniket Ashok Khedekar (@chilledMINT) - PR: [MSSQL vector benchmark](https://github.com/Azure-Samples/azure-sql-db-vector-search/pull/25)

### microsoft/fabric-event-streams (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Add USGS earthquake custom stream connector example and sample prompt…](https://github.com/microsoft/fabric-event-streams/commit/0cab24093b298a4a5c621f861a39cbb67238834a) - `2026-12-09T05:54:39Z` - Guangnan Shi (@seanshi007) - PR: [Add USGS earthquake custom stream connector example and sample prompts](https://github.com/microsoft/fabric-event-streams/pull/21)

### Azure-Samples/portability-patterns-library (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Resource guides: Azure Monitor action groups and Azure Network Watche…](https://github.com/Azure-Samples/portability-patterns-library/commit/999c1cde2d00637cdb2b8da8446bafcd34032ec3) - `2026-12-09T04:53:29Z` - Shriyansh Singh Sengar (@sshriyansh) - PR: [Resource guides: Azure Monitor action groups and Azure Network Watcher](https://github.com/Azure-Samples/portability-patterns-library/pull/54)

### microsoft/winget-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Move all PS CLI use to packaged path (#6727)](https://github.com/microsoft/winget-cli/commit/8605cb3b715965f0634659cf73a1ed6da89794e4) - `2026-12-09T00:38:38Z` - JohnMcPMS (@JohnMcPMS) - PR: [Move all PS CLI use to packaged path](https://github.com/microsoft/winget-cli/pull/6727)

### microsoft/CopilotStudioSamples (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [Bump next in /ui/custom-ui/assistant-ui/assistant-ui-mcs (#553)](https://github.com/microsoft/CopilotStudioSamples/commit/92254aa1cfa7c885732cbe4e1b424cad05a77e81) - `2026-12-08T22:54:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump next from 15.3.2 to 15.5.29 in /ui/custom-ui/assistant-ui/assistant-ui-mcs](https://github.com/microsoft/CopilotStudioSamples/pull/553)

### dotnet/AspNetDocs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Remove invalid ms.author values (#1015)](https://github.com/dotnet/AspNetDocs/commit/cb9441a5ef5ac5cf006cee3ef602082a4fe47576) - `2026-12-08T22:23:45Z` - Genevieve Warren (@gewarren) - PR: [Remove invalid ms.author values](https://github.com/dotnet/AspNetDocs/pull/1015)

### microsoft/azure-quantum-python (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [Fix release pipeline: upgrade ESRP Release task off Node16 (#779)](https://github.com/microsoft/azure-quantum-python/commit/ae150927acb16fba7efa6357a025c70133345cda) - `2026-12-08T22:16:36Z` - Zulfat Nutfullin (@rigidit) - PR: [Fix release pipeline: upgrade ESRP Release task off Node16](https://github.com/microsoft/azure-quantum-python/pull/779)

### microsoft/azureimds (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #33 from microsoft/kumarisupriya-host-gateway-fix](https://github.com/microsoft/azureimds/commit/a752c53edef71f2bba2ddbfad9e6e1ab88d2a718) - `2026-12-08T22:16:26Z` - KumariSupriya (@KumariSupriya) - PR: [Harden IMDS attestation validation across language samples](https://github.com/microsoft/azureimds/pull/33)

</details>
