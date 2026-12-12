# Microsoft Ecosystem Daily Brief - 2026-12-12

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-12 06:37 UTC - Window: 25.9h from 2026-12-11 04:40 UTC to 2026-12-12 06:37 UTC.
> 85 repo(s) moved - 515 commit(s) - 13 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 13 release item(s) were detected during the window.
- Security-related changes appeared in dotnet/android-api-docs, MicrosoftDocs/power-platform, Azure/kars.
- Start with human-authored changes in dotnet/android-api-docs, MicrosoftDocs/power-platform, Azure/kars, MicrosoftLearning/SC-401T00-Information-Security-Administrator.
- 88 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16814 |
| Repositories after filters | 2489 |
| `pushed_at` candidates | 164 |
| Enrichment candidates | 164 |
| Repositories with movement | 85 |
| Default-branch commits | 515 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 100 | security_fix | human | low | [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136) | `2026-12-12T05:30:49Z` |
| [MicrosoftDocs/power-platform](https://github.com/MicrosoftDocs/power-platform) | 100 | security_fix | human | low | [Simplify steps for filter-based security setup (#12313)](https://github.com/MicrosoftDocs/power-platform/commit/ca2473843c285d98a1482443f0efbd5bae8e00a1) | `2026-12-11T23:20:20Z` |
| [Azure/kars](https://github.com/Azure/kars) | 100 | security_fix | human | low | [deps: fix serde_json advisories and yanked ecdsa](https://github.com/Azure/kars/pull/655) | `2026-12-11T19:43:18Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 100 | security_fix | human | low | [fix(lab5-ex2): clarify role verification and search samples](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/156) | `2026-12-11T17:12:20Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 100 | security_fix | human | low | [fix(lab6-ex1): align DSPM assessment steps and result guidance](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/157) | `2026-12-11T17:12:02Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 100 | security_fix | human | low | [fix(lab7-ex1): align sensitivity and DLP validation prerequisites](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/158) | `2026-12-11T17:11:41Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | unknown | low | [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) | `2026-12-12T05:53:38Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | human | low | [[Release] Update index.json for extension [azure-iot-ops-2.12.0]](https://github.com/Azure/azure-cli-extensions/pull/10660) | `2026-12-12T05:52:37Z` |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 100 | release | unknown | low | [v1.2.2](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.2) | `2026-12-12T00:41:12Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 100 | release | human | low | [Update for azd release 1.40.2-daily.7174403](https://github.com/Azure/homebrew-azd/commit/65f0149f2b72554d7ddc31e8212ce8a4f3ee7a6e) | `2026-12-12T00:09:27Z` |
| [Azure/kars](https://github.com/Azure/kars) | 100 | release | unknown | low | [v0.1.28](https://github.com/Azure/kars/releases/tag/v0.1.28) | `2026-12-11T21:32:42Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/netapp/armnetapp/v12.0.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/netapp/armnetapp/v12.0.1) | `2026-12-11T19:43:41Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-ai-agents_2.11.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-ai-agents_2.11.0) | `2026-12-11T19:10:20Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-ai-projects_2.11.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-ai-projects_2.11.0) | `2026-12-11T19:10:05Z` |
| [Azure/kars](https://github.com/Azure/kars) | 100 | release | human | low | [chore(release): prepare v0.1.28](https://github.com/Azure/kars/pull/654) | `2026-12-11T18:45:37Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 104 | 42 | 130 | 12 | 1 | [deps: fix serde_json advisories and yanked ecdsa](https://github.com/Azure/kars/pull/655); [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0); [[Release] Update index.json for extension [azure-iot-ops-2.12.0]](https://github.com/Azure/azure-cli-extensions/pull/10660) |
| Unmapped Activity | 43 | 19 | 58 | 1 | 3 | [fix(lab5-ex2): clarify role verification and search samples](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/156); [fix(lab6-ex1): align DSPM assessment steps and result guidance](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/157); [fix(lab7-ex1): align sensitivity and DLP validation prerequisites](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/158) |
| .NET | 24 | 10 | 38 | 0 | 1 | [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136); [Add floating-point, tensor, and async buffer guidance](https://github.com/dotnet/docs/pull/57190); [Fix documentation claims in Android.Net methods](https://github.com/dotnet/android-api-docs/pull/2130) |
| Identity | 15 | 3 | 15 | 0 | 0 | [Add CYOT cost containment guidance](https://github.com/MicrosoftDocs/entra-docs/commit/365931c65da626e0e564e2518d51f9bae97de209); [Nest channel cost planning steps](https://github.com/MicrosoftDocs/entra-docs/commit/d9f3d429f49d4bf4c187d68df5b28c2dc967189e); [Format CYOT cost guidance as bullets](https://github.com/MicrosoftDocs/entra-docs/commit/f35264c63605609636fb2e1f7bb401c931ba10ef) |
| PowerShell | 8 | 2 | 8 | 0 | 1 | [Simplify steps for filter-based security setup (#12313)](https://github.com/MicrosoftDocs/power-platform/commit/ca2473843c285d98a1482443f0efbd5bae8e00a1); [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/c66ba9ab75665ef1aae8426b34486abab1929fd1); [Refresh REST API reference docs (November 2026 API updates) (#12309)](https://github.com/MicrosoftDocs/power-platform/commit/bfab90afee5f03023e2d121a8de2a82808811508) |
| Windows | 8 | 3 | 8 | 0 | 0 | [Add WinDbg Chat Client Launch Troubleshooting](https://github.com/MicrosoftDocs/windows-driver-docs/commit/8d35a5cca72b01b097b62cd686c54d05ec4a9af2); [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/d4eb8e35ffeb5eb26159fa2d06b3b47c4a8d3906); [Avoid default Deployment Manager initialization in incapable AppContainer apps](https://github.com/microsoft/WindowsAppSDK/pull/7014) |
| Microsoft Graph | 6 | 4 | 16 | 0 | 0 | [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10135); [fix: clear temporary caches and backups on GitHub logout](https://github.com/microsoft/kiota/pull/8693) |
| Microsoft 365 | 3 | 2 | 4 | 0 | 0 | [Add issue forms that ask for impact and a needed-by date](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3240); [Align CONTRIBUTING with the Hub SDK contributor process: write access for Microsoft employees, fork PR checks and the MetaOS Hub SDK channel](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3238); [[StageView] Allow opening from side panels (internal copy of #3222)](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3224) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | [Security-related change: Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136) |
| 2 | [MicrosoftDocs/power-platform](https://github.com/MicrosoftDocs/power-platform) | [Security-related change: Simplify steps for filter-based security setup (#12313)](https://github.com/MicrosoftDocs/power-platform/commit/ca2473843c285d98a1482443f0efbd5bae8e00a1) |
| 3 | [Azure/kars](https://github.com/Azure/kars) | [Security-related change: deps: fix serde_json advisories and yanked ecdsa](https://github.com/Azure/kars/pull/655) |
| 4 | [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | [Security-related change: fix(lab5-ex2): clarify role verification and search samples](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/156) |
| 5 | [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [Release activity: azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) |
| 6 | [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | [Release activity: v1.2.2](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.2) |
| 7 | [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | [Release activity: Update for azd release 1.40.2-daily.7174403](https://github.com/Azure/homebrew-azd/commit/65f0149f2b72554d7ddc31e8212ce8a4f3ee7a6e) |
| 8 | [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [Release activity: sdk/resourcemanager/netapp/armnetapp/v12.0.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/netapp/armnetapp/v12.0.1) |

## Noise and Automation

- 88 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure/azure-sdk-for-rust, Azure/azure-sdk-for-net, Azure/azure-sdk-for-go, microsoftgraph/msgraph-snippets-go, microsoftgraph/msgraph-sample-aspnet-core.
- Noise mix: Docs: 55, Dependency: 27, SDK: 2, Release: 2, Feature: 1, CI/Infra: 1.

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
| Count batches | 5 |
| Detail batches | 3 |
| Repos counted | 164 |
| Repos enriched | 85 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/kars](https://github.com/Azure/kars) | 156 | docs, human-authored, release, release-language, security, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 142 | docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 140 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 137 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | docs, human-authored, release, release-language, watchlist |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 122 | human-authored, product:Azure AI, release, samples, watchlist |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | 116 | human-authored, release, samples, watchlist |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 115 | docs, human-authored, product:Microsoft Graph, security, watchlist |
| [MicrosoftDocs/power-platform](https://github.com/MicrosoftDocs/power-platform) | 114 | docs, human-authored, product:PowerShell, security, watchlist |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 103 | human-authored, security, training, watchlist |
| [dotnet/maui-samples](https://github.com/dotnet/maui-samples) | 100 | human-authored, product:Microsoft Graph, samples, watchlist |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs, human-authored, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 99 | docs, human-authored, product:Azure AI, watchlist |
| [MicrosoftDocs/SupportArticles-docs](https://github.com/MicrosoftDocs/SupportArticles-docs) | 92 | docs, human-authored, watchlist |
| [dotnet/docs](https://github.com/dotnet/docs) | 91 | docs, human-authored, product:Azure SDK, release-language, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/kars](https://github.com/Azure/kars) | 156 | orgs: Azure; keywords: release, security |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 142 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: agent, sdk |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 140 | products: Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 137 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: release, sdk |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | orgs: Azure; keywords: release |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 122 | products: Azure AI; keywords: agent |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | 116 | orgs: Azure; keywords: copilot |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 115 | products: Microsoft Graph; keywords: graph, security |
| [MicrosoftDocs/power-platform](https://github.com/MicrosoftDocs/power-platform) | 114 | products: PowerShell; orgs: MicrosoftDocs; keywords: powershell, security |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 103 | orgs: MicrosoftLearning; keywords: security |
| [dotnet/maui-samples](https://github.com/dotnet/maui-samples) | 100 | products: Microsoft Graph; keywords: graph |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 99 | products: Azure AI; orgs: MicrosoftDocs; keywords: agent |
| [MicrosoftDocs/SupportArticles-docs](https://github.com/MicrosoftDocs/SupportArticles-docs) | 92 | orgs: MicrosoftDocs |
| [dotnet/docs](https://github.com/dotnet/docs) | 91 | products: Azure SDK; keywords: sdk |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) | `2026-12-12T05:53:38Z` |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | [v1.2.2](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.2) | `2026-12-12T00:41:12Z` |
| [Azure/kars](https://github.com/Azure/kars) | [v0.1.28](https://github.com/Azure/kars/releases/tag/v0.1.28) | `2026-12-11T21:32:42Z` |
| [microsoft/AI-Solution-Review](https://github.com/microsoft/AI-Solution-Review) | [Improvement Loop Plugins - December 11, 2026](https://github.com/microsoft/AI-Solution-Review/releases/tag/improvement-loop-plugins-2026-12-11) | `2026-12-11T20:32:41Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/netapp/armnetapp/v12.0.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/netapp/armnetapp/v12.0.1) | `2026-12-11T19:43:41Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-ai-agents_2.11.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-ai-agents_2.11.0) | `2026-12-11T19:10:20Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-ai-projects_2.11.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-ai-projects_2.11.0) | `2026-12-11T19:10:05Z` |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | [v0.4.0](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/releases/tag/v0.4.0) | `2026-12-11T17:11:30Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-containerinstance_2.56.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-containerinstance_2.56.0) | `2026-12-11T17:00:29Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-containerinstance_11.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-containerinstance_11.0.0) | `2026-12-11T16:12:34Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.DesktopVirtualization_1.4.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.DesktopVirtualization_1.4.0-beta.2) | `2026-12-11T08:56:02Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/data/azappconfig/v2.3.2](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/data/azappconfig/v2.3.2) | `2026-12-11T07:25:15Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Hci.Vm_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Hci.Vm_1.0.0-beta.3) | `2026-12-11T04:42:03Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 1 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 2 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 59 |
| samples | 23 |
| training | 3 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 23 |
| Azure | 19 |
| microsoft | 14 |
| Azure-Samples | 11 |
| dotnet | 10 |
| MicrosoftLearning | 3 |
| microsoftgraph | 3 |
| OfficeDev | 2 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/kars](https://github.com/Azure/kars) | 156 | docs | 6 | 1 | `2026-12-11T20:23:32Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 142 | docs | 17 | 1 | `2026-12-11T23:53:20Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 140 | docs | 15 | 2 | `2026-12-11T22:13:41Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 137 | docs | 12 | 3 | `2026-12-11T22:13:37Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | docs | 1 | 1 | `2026-12-12T05:52:37Z` |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 122 | samples | 7 | 1 | `2026-12-12T00:37:23Z` |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | 116 | samples | 1 | 1 | `2026-12-11T17:09:39Z` |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 115 | docs | 15 | 0 | `2026-12-12T05:30:49Z` |
| [MicrosoftDocs/power-platform](https://github.com/MicrosoftDocs/power-platform) | 114 | docs | 14 | 0 | `2026-12-12T01:04:16Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 103 | training | 3 | 0 | `2026-12-11T17:12:20Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs | 56 | 0 | `2026-12-12T06:11:53Z` |
| [dotnet/maui-samples](https://github.com/dotnet/maui-samples) | 100 | samples | 25 | 0 | `2026-12-11T13:55:37Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 99 | docs | 24 | 0 | `2026-12-11T23:08:13Z` |
| [MicrosoftDocs/SupportArticles-docs](https://github.com/MicrosoftDocs/SupportArticles-docs) | 92 | docs | 17 | 0 | `2026-12-12T02:05:06Z` |
| [MicrosoftDocs/minecraft-creator](https://github.com/MicrosoftDocs/minecraft-creator) | 91 | docs | 6 | 0 | `2026-12-11T20:45:25Z` |
| [dotnet/docs](https://github.com/dotnet/docs) | 91 | docs | 6 | 0 | `2026-12-11T15:56:13Z` |
| [MicrosoftDocs/dynamics365smb-devitpro-pb](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb) | 91 | docs | 6 | 0 | `2026-12-11T13:03:10Z` |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 89 | docs | 4 | 0 | `2026-12-11T22:13:32Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 88 | docs | 13 | 0 | `2026-12-11T23:33:59Z` |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 87 | docs | 12 | 0 | `2026-12-12T03:26:54Z` |

## Repository Details

### MicrosoftDocs/azure-docs (56 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/a5f6ba02e727df06174afa60f9b42fd7509b40ae) - `2026-12-12T06:11:53Z` - Learn Build Service GitHub App
- [Merge pull request #323639 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/201c18508e1d60772e7b0e4855e98872e9008373) - `2026-12-12T06:08:25Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323637 from btardif/qs-php-p0v3](https://github.com/MicrosoftDocs/azure-docs/commit/dae2e574fc46b7d58b3fc1bfddb493f72aad0b7c) - `2026-12-12T05:33:32Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Remove Windows pivot from PHP quickstart](https://github.com/MicrosoftDocs/azure-docs/commit/cfeafa91dc18104feb21f8317f3fa2565761cc18) - `2026-12-12T03:38:21Z` - btardif (@btardif)
- [Update articles/app-service/includes/quickstart-php/quickstart-php-wi…](https://github.com/MicrosoftDocs/azure-docs/commit/f5438de4204407fc8b2a7c8d23fe8706f8b75843) - `2026-12-12T03:35:09Z` - Byron Tardif (@btardif)

### dotnet/runtime (39 commit(s), signal 65)

Tags: `docs, human-authored`

- [Use the macOS application group container for the diagnostic server s…](https://github.com/dotnet/runtime/commit/c792ac62d57680422ddff89c7d38312495a07ce0) - `2026-12-12T04:02:19Z` - Steve Pfister (@steveisok) - PR: [Use the macOS application group container for the diagnostic server socket](https://github.com/dotnet/runtime/pull/139125)
- [Add exact-output unit tests for managed ildasm (#139147)](https://github.com/dotnet/runtime/commit/6afec201bd2e921a2fd9f23a60e7b8101785ea9f) - `2026-12-12T03:41:57Z` - Jeremy Koritzinsky (@jkoritzinsky) - PR: [Add exact-output unit tests for managed ildasm](https://github.com/dotnet/runtime/pull/139147)
- [Replace FieldDesc.HasGCStaticBase with StaticBase (#139098)](https://github.com/dotnet/runtime/commit/acccf6802ece1afb5dcfdc5e718dd64a87fcfda7) - `2026-12-12T02:30:32Z` - Michal Strehovský (@MichalStrehovsky) - PR: [Replace FieldDesc.HasGCStaticBase with StaticBase](https://github.com/dotnet/runtime/pull/139098)
- [[wasm] Run more async tests on single-threaded WebAssembly (#139039)](https://github.com/dotnet/runtime/commit/4ad75b7cb08d7883dd65ff3a7517371598a482c0) - `2026-12-12T02:29:36Z` - Pavel Savara (@pavelsavara) - PR: [[wasm] Run more async tests on single-threaded WebAssembly](https://github.com/dotnet/runtime/pull/139039)
- [createdump: add opt-in trimming of the dyld shared cache from macOS f…](https://github.com/dotnet/runtime/commit/03f6954398a2bddfd4c2310c413ae5a88ba509b2) - `2026-12-12T02:01:02Z` - Steve Pfister (@steveisok) - PR: [createdump: add opt-in trimming of the dyld shared cache from macOS full dumps](https://github.com/dotnet/runtime/pull/138543)

### dotnet/maui-samples (25 commit(s), signal 100)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [Update PointOfSale's EF Core, Microcharts, and SkiaSharp.Extended pac…](https://github.com/dotnet/maui-samples/commit/a04fa61c7102b925f889c2d9ece93f4f8ba2fef2) - `2026-12-11T13:55:37Z` - Gerald Versluis (@jfversluis) - PR: [Update PointOfSale's EF Core, Microcharts, and SkiaSharp.Extended packages](https://github.com/dotnet/maui-samples/pull/917)
- [Match the docs in the 10.0 GraphicsView DrawingDrawable (#912)](https://github.com/dotnet/maui-samples/commit/71a27d1ec86abe78a969202a771567f0de51d0c0) - `2026-12-11T13:54:44Z` - Gerald Versluis (@jfversluis) - PR: [Match the docs in the 10.0 GraphicsView DrawingDrawable](https://github.com/dotnet/maui-samples/pull/912)
- [Apply the sample README template to PlatformIntegration, AI, WebServi…](https://github.com/dotnet/maui-samples/commit/cfb006c405923fde9fb23bcee80784bfac946146) - `2026-12-11T13:53:24Z` - Gerald Versluis (@jfversluis) - PR: [Apply the sample README template to PlatformIntegration, AI, WebServices, and other samples](https://github.com/dotnet/maui-samples/pull/903)
- [Apply the sample README template to Fundamentals, XAML, and Animation…](https://github.com/dotnet/maui-samples/commit/d4993a77e7bdf5fb6f504f8d5f2e92ceae4db3fb) - `2026-12-11T13:42:01Z` - Gerald Versluis (@jfversluis) - PR: [Apply the sample README template to Fundamentals, XAML, and Animations](https://github.com/dotnet/maui-samples/pull/900)
- [Reset valid text to the default color in the 10.0 validation samples …](https://github.com/dotnet/maui-samples/commit/847f3e60081b41882dcfb5105bc7d57e92e5b416) - `2026-12-11T13:40:27Z` - Gerald Versluis (@jfversluis) - PR: [Reset valid text to the default color in the 10.0 validation samples](https://github.com/dotnet/maui-samples/pull/910)

### MicrosoftDocs/fabric-docs (24 commit(s), signal 99)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #3602 from MicrosoftDocs/main639326272746478213syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/ac13761e1ff685871e8c2b93f682ac656888c117) - `2026-12-11T23:08:13Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3602)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/72a91c0973d743e7ea14edf818108fcd71c2aa04) - `2026-12-11T23:07:51Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3602)
- [Merge pull request #17806 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/a46bf259dc2935cfd64d08ad59bc147b7ea5cb7c) - `2026-12-11T23:04:10Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3602)
- [Semantic model configs in data agent (#17233)](https://github.com/MicrosoftDocs/fabric-docs/commit/ab0ef0c39ceb6f2302766339a22a1e769373b529) - `2026-12-11T22:41:58Z` - virginiaroman (@virginiaroman) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3602)
- [improving fabric apps licensing doc (#17792)](https://github.com/MicrosoftDocs/fabric-docs/commit/ea239442b3bda86bf70288b1d9ad0d0982482f26) - `2026-12-11T22:20:56Z` - Sunitha Muthukrishna (@mksuni) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3602)

### MicrosoftDocs/SupportArticles-docs (17 commit(s), signal 92)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/023c03f599c73bfcf4c16da482d74b84c8e603fb) - `2026-12-12T02:05:06Z` - Learn Build Service GitHub App
- [Merge pull request #13060 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/72e812d86360866341105f7ae35e9e0ef62dd82a) - `2026-12-12T02:03:12Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update SQLIOSim sample links to sql-server-samples repo (#13058)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/0bf4d93711a600383cb5ec625f173b56085bd1f0) - `2026-12-11T22:42:43Z` - Aarti Goyle (@aartig13)
- [Add Logic Apps connector network connectivity troubleshooting (#13014)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/100207ed9a7fcdd5d7e4fe1a837bc896e2ba3988) - `2026-12-11T22:33:09Z` - Shashidharan Krishnan (@Shashi-MSFT)
- [Add Logic Apps Standard runtime instability troubleshooting (#13042)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/74fbdbc4665f1db4daac309013d292f49e447d39) - `2026-12-11T22:12:51Z` - Shashidharan Krishnan (@Shashi-MSFT)

### Azure/azure-sdk-for-js (17 commit(s), signal 142)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist`

- Release: [@azure/arm-containerinstance_11.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-containerinstance_11.0.0) - `2026-12-11T16:12:34Z`
- [Sync eng/common directory with azure-sdk-tools for PR 17770 (#41069)](https://github.com/Azure/azure-sdk-for-js/commit/52eb93e0e8bebf8b90e12c5ce6d59aa925291e6f) - `2026-12-11T23:53:20Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17770](https://github.com/Azure/azure-sdk-for-js/pull/41069)
- [Sync eng/common directory with azure-sdk-tools for PR 17904 (#41121)](https://github.com/Azure/azure-sdk-for-js/commit/c84a3ae3481ad501bf3c1c13a5898b7ce71e907c) - `2026-12-11T22:12:40Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk-for-js/pull/41121)
- [Regenerate Content Safety for the Agent Hooks October preview (#40276)](https://github.com/Azure/azure-sdk-for-js/commit/99a071ba6a943fea99e39a2c4628e56781c09834) - `2026-12-11T22:11:51Z` - liamcrumm (@liamcrumm) - PR: [Regenerate Content Safety for the Agent Hooks October preview](https://github.com/Azure/azure-sdk-for-js/pull/40276)
- [[ai-projects] Fix Realtime connection lifecycle (#41072)](https://github.com/Azure/azure-sdk-for-js/commit/9a71247cc878477ef619d853d455c0880298fd72) - `2026-12-11T21:35:08Z` - xitzhang (@xitzhang) - PR: [[ai-projects] Fix Realtime connection lifecycle](https://github.com/Azure/azure-sdk-for-js/pull/41072)
- [Sync eng/common directory with azure-sdk-tools for PR 17694 (#41084)](https://github.com/Azure/azure-sdk-for-js/commit/a6093178e80819164485f3001c254fe16bd83c45) - `2026-12-11T21:08:42Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk-for-js/pull/41084)

### dotnet/android-api-docs (15 commit(s), signal 115)

Tags: `docs, human-authored, product:Microsoft Graph, security, watchlist`

- [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Se…](https://github.com/dotnet/android-api-docs/commit/f7dd16059f87136dcd106f4eec7892dc003a93f2) - `2026-12-12T05:30:49Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136)
- [Fix documentation claims in Android.Net methods (#2130)](https://github.com/dotnet/android-api-docs/commit/be417035af62422642092f5a42905f147cbaee80) - `2026-12-12T03:40:21Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Net methods](https://github.com/dotnet/android-api-docs/pull/2130)
- [Fix documentation claims in Android.Graphics methods (#2129)](https://github.com/dotnet/android-api-docs/commit/b5c12ec60ecb1acee6c0b3172dd134c16b87f00c) - `2026-12-12T02:03:19Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Graphics methods](https://github.com/dotnet/android-api-docs/pull/2129)
- [Fix documentation claims in Android.Provider methods (part 2 of 2) (#…](https://github.com/dotnet/android-api-docs/commit/80652423ae45bf5fc30d8ebe03fb11d4873e272b) - `2026-12-12T01:44:43Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Provider methods (part 2 of 2)](https://github.com/dotnet/android-api-docs/pull/2137)
- [Fix documentation claims in Java.Lang methods (#2131)](https://github.com/dotnet/android-api-docs/commit/2f263e39af8dbcc4f466c24ad197d402c462906a) - `2026-12-12T00:05:31Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Java.Lang methods](https://github.com/dotnet/android-api-docs/pull/2131)

### Azure/azure-sdk-for-net (15 commit(s), signal 140)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [Azure.ResourceManager.DesktopVirtualization_1.4.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.DesktopVirtualization_1.4.0-beta.2) - `2026-12-11T08:56:02Z`
- Release: [Azure.ResourceManager.Hci.Vm_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Hci.Vm_1.0.0-beta.3) - `2026-12-11T04:42:03Z`
- [Sync eng/common for Tools PR 17904 (#65619)](https://github.com/Azure/azure-sdk-for-net/commit/e4526217a579687eec756dd651844792da7e1b2d) - `2026-12-11T22:13:41Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk-for-net/pull/65619)
- [Sync eng/common for Tools PR 17694 (#65522)](https://github.com/Azure/azure-sdk-for-net/commit/5a943eb080f411e52894c0ece381e29abf8f1818) - `2026-12-11T21:08:54Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk-for-net/pull/65522)
- [Sync eng/common for Tools PR 17794 (#65333)](https://github.com/Azure/azure-sdk-for-net/commit/430c7e0c1a814967164bf8c606446cf08fad923f) - `2026-12-11T20:41:57Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17794](https://github.com/Azure/azure-sdk-for-net/pull/65333)
- [Revert "Bump ws from 8.21.0 to 8.23.2 in /eng/packages/http-client-cs…](https://github.com/Azure/azure-sdk-for-net/commit/1aa4a7555126dc5bc39d9e6e4d16c01918d26e43) - `2026-12-11T17:27:07Z` - Jorge Rangel (@jorgerangel-msft) - PR: [Revert "Bump ws from 8.21.0 to 8.23.2 in /eng/packages/http-client-csharp"](https://github.com/Azure/azure-sdk-for-net/pull/65618)
- [Increment package version after release of Azure.ResourceManager.Hci.…](https://github.com/Azure/azure-sdk-for-net/commit/436740b8fd53069a56caffb085900c98da5f237a) - `2026-12-11T17:16:45Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for azurestackhci releases](https://github.com/Azure/azure-sdk-for-net/pull/65594)

### MicrosoftDocs/power-platform (14 commit(s), signal 114)

Tags: `docs, human-authored, product:PowerShell, security, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/c66ba9ab75665ef1aae8426b34486abab1929fd1) - `2026-12-12T01:04:16Z` - Learn Build Service GitHub App
- [Merge pull request #12329 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-platform/commit/87f747aff1365eea75f5294c7e3ee58cc0a1d88f) - `2026-12-12T01:02:50Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Refresh REST API reference docs (November 2026 API updates) (#12309)](https://github.com/MicrosoftDocs/power-platform/commit/bfab90afee5f03023e2d121a8de2a82808811508) - `2026-12-12T00:07:05Z` - Lane Swenka (@laneswenka)
- [Simplify steps for filter-based security setup (#12313)](https://github.com/MicrosoftDocs/power-platform/commit/ca2473843c285d98a1482443f0efbd5bae8e00a1) - `2026-12-11T23:20:20Z` - Paul Liew (@paulliew)
- [Revise developer environment creation guidelines (#12319)](https://github.com/MicrosoftDocs/power-platform/commit/d35aa069a330f069633d0e2fb949bc3cf5915c03) - `2026-12-11T23:19:36Z` - Sid Gundavarapu (@sidhartg)

### MicrosoftDocs/entra-docs (13 commit(s), signal 88)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15276 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/1d73dd69220ecaef5f673eb32b95f2a3a8b807cd) - `2026-12-11T23:33:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15275 from more-rasika/docs/cyot-cost-containment](https://github.com/MicrosoftDocs/entra-docs/commit/bc335ac00fcb667fc9850d88f4113ee299bd5c38) - `2026-12-11T22:26:41Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Nest channel cost planning steps](https://github.com/MicrosoftDocs/entra-docs/commit/d9f3d429f49d4bf4c187d68df5b28c2dc967189e) - `2026-12-11T22:14:50Z` - Rasika More
- [Format CYOT cost guidance as bullets](https://github.com/MicrosoftDocs/entra-docs/commit/f35264c63605609636fb2e1f7bb401c931ba10ef) - `2026-12-11T22:10:20Z` - Rasika More
- [Add CYOT cost containment guidance](https://github.com/MicrosoftDocs/entra-docs/commit/365931c65da626e0e564e2518d51f9bae97de209) - `2026-12-11T22:03:10Z` - Rasika More

### microsoft/onnxruntime (12 commit(s), signal 52)

Tags: `human-authored, samples`

- [[WebGPU] Return Status from BufferManager::Download instead of aborti…](https://github.com/microsoft/onnxruntime/commit/f7dc7e6c9ae7b2b6cf09ca933ef2a664eec94695) - `2026-12-12T05:57:58Z` - poojapatel45 (@poojapatel45) - PR: [[WebGPU] Return Status from BufferManager::Download instead of aborting on readback failure](https://github.com/microsoft/onnxruntime/pull/34546)
- [[CPU] Dispatch float SkipLayerNormalization to SIMD MlasLayerNormF32 …](https://github.com/microsoft/onnxruntime/commit/a8269ef9d311abcf98d4ab14ed20bd838f25ab1e) - `2026-12-12T05:45:34Z` - poojapatel45 (@poojapatel45) - PR: [[CPU] Dispatch float SkipLayerNormalization to SIMD MlasLayerNormF32](https://github.com/microsoft/onnxruntime/pull/34465)
- [[MLAS] Add single-pass BlkLen=32 fast path to QuantizeARow_CompInt8 (…](https://github.com/microsoft/onnxruntime/commit/12829163d6cf9c493fa1f50c79d0931c87805bac) - `2026-12-12T04:16:39Z` - poojapatel45 (@poojapatel45) - PR: [[MLAS] Add single-pass BlkLen=32 fast path to QuantizeARow_CompInt8 (AVX2/AVX-512)](https://github.com/microsoft/onnxruntime/pull/34464)
- [[WebGPU] Accelerate dense and paged FlashAttention prefill (#34406)](https://github.com/microsoft/onnxruntime/commit/36972becf6d279b299f53f025971451232277955) - `2026-12-12T01:11:31Z` - Jiajia Qin (@qjia7) - PR: [[WebGPU] Accelerate dense and paged FlashAttention prefill](https://github.com/microsoft/onnxruntime/pull/34406)
- [[CUDA/CPU] Add UBTree irregular-tree speculative verification (tree_p…](https://github.com/microsoft/onnxruntime/commit/f10bb94f27576067e79483470d63ffd8eaabc1df) - `2026-12-11T19:51:15Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA/CPU] Add UBTree irregular-tree speculative verification (tree_parent_ids) and kv_append_only prefill](https://github.com/microsoft/onnxruntime/pull/34376)

### dotnet/roslyn (12 commit(s), signal 87)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [[main] Update dependencies from dotnet/arcade (#86813)](https://github.com/dotnet/roslyn/commit/aae15a927a5e85bc9d20adcccb271e45d103445f) - `2026-12-12T03:26:54Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/roslyn/pull/86813)
- [Locate the SDK when loading projects from lscache files (#86810)](https://github.com/dotnet/roslyn/commit/ae71724198f2fa92504f01ac17e611f5abb4e9e3) - `2026-12-12T00:40:50Z` - Jason Malinowski (@jasonmalinowski) - PR: [Locate the SDK when loading projects from lscache files](https://github.com/dotnet/roslyn/pull/86810)
- [Locate the SDK when loading projects from lscache files](https://github.com/dotnet/roslyn/commit/ffdca432961c621ca0f1a659628a0663f1df6ab2) - `2026-12-11T21:48:49Z` - Jason Malinowski (@jasonmalinowski) - PR: [Locate the SDK when loading projects from lscache files](https://github.com/dotnet/roslyn/pull/86810)
- [Suppress check for overridden or hidden methods for extension block m…](https://github.com/dotnet/roslyn/commit/e8bbf74dc09c21cc7ffee456080e2685657a182c) - `2026-12-11T21:18:40Z` - AlekseyTs (@AlekseyTs) - PR: [Suppress check for overridden or hidden methods for extension block members](https://github.com/dotnet/roslyn/pull/86808)
- [Report CS8607 for [DisallowNull] nullable value type members in objec…](https://github.com/dotnet/roslyn/commit/aa673bfb741c6892d956d33dadb34bb62ca8098b) - `2026-12-11T20:41:37Z` - kurnakovv (@kurnakovv) - PR: [Report CS8607 for [DisallowNull] nullable value type members in object initializers (#86755)](https://github.com/dotnet/roslyn/pull/86759)

### Azure/azure-sdk-for-java (12 commit(s), signal 137)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [com.azure+azure-ai-agents_2.11.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-ai-agents_2.11.0) - `2026-12-11T19:10:20Z`
- Release: [com.azure+azure-ai-projects_2.11.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-ai-projects_2.11.0) - `2026-12-11T19:10:05Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-containerinstance_2.56.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-containerinstance_2.56.0) - `2026-12-11T17:00:29Z`
- [Sync eng/common for Tools PR 17904 (#51641)](https://github.com/Azure/azure-sdk-for-java/commit/706d0c8d43a513f1a19d07f3dd40b580afbd2d65) - `2026-12-11T22:13:37Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk-for-java/pull/51641)
- [Sync eng/common for Tools PR 17694 (#51588)](https://github.com/Azure/azure-sdk-for-java/commit/3b67a763a9409e1c036cb665511d57aada2258cd) - `2026-12-11T21:08:45Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk-for-java/pull/51588)
- [Sync eng/common for Tools PR 17794 (#51646)](https://github.com/Azure/azure-sdk-for-java/commit/7e8eba7079f0c27a318e7120bde077bd50accb87) - `2026-12-11T20:36:09Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17794](https://github.com/Azure/azure-sdk-for-java/pull/51646)
- [Increment package versions for ai releases (#51644)](https://github.com/Azure/azure-sdk-for-java/commit/c5ceaf8083567935b70eb58f519c86631b301bfe) - `2026-12-11T20:25:10Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for ai releases](https://github.com/Azure/azure-sdk-for-java/pull/51644)
- [Revert "Sync eng/common for Tools PR 17794 (#51483)" (#51645)](https://github.com/Azure/azure-sdk-for-java/commit/03aa163fb64ce1dca36d3d971add3fbac62d607d) - `2026-12-11T19:43:33Z` - Daniel Jurek (@danieljurek) - PR: [Revert "Sync eng/common directory with azure-sdk-tools for PR 17794"](https://github.com/Azure/azure-sdk-for-java/pull/51645)

### microsoft/BuildXL (11 commit(s), signal 86)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merged PR 977754: Add native sharding support to the QTest SDK](https://github.com/microsoft/BuildXL/commit/f53d616f93c9b5ec97f3dcd6de350c1d5ec38eee) - `2026-12-12T00:09:41Z` - Jonathan Creamer (@jcreamer898)
- [Merged PR 984694: Update minimatch to 11.0.10](https://github.com/microsoft/BuildXL/commit/149578dd63b39745d0916166c7da429b4a73b530) - `2026-12-11T23:52:35Z` - Michael Pysson (@mpysson)
- [Merged PR 984684: Skip the external PR log upload fallback when the l…](https://github.com/microsoft/BuildXL/commit/fc313169d7dece3ab9aae2f84d30ac759332a82d) - `2026-12-11T23:24:33Z` - Viv Siless (@vsiless)
- [Merged PR 982813: Add open-pr skill that reviews changes locally befo…](https://github.com/microsoft/BuildXL/commit/f06c9a910096326b30c79f5c4e5bd12825f09095) - `2026-12-11T23:20:44Z` - Semih Okur (@semihokur)
- [Merged PR 974499: Track hardlink source content reads in the Linux eB…](https://github.com/microsoft/BuildXL/commit/c8d01df3739464466a81c715ed8d42e73dd397f8) - `2026-12-11T23:08:04Z` - Neeraj Singh (Azure) (@neerajsi-msft)

### microsoftgraph/microsoft-graph-docs-contrib (10 commit(s), signal 85)

Tags: `docs, human-authored, product:Microsoft Graph, watchlist`

- [Merge pull request #10135 from microsoftgraph/main639326328796567879s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/548f7d5a6d000c1725b278d62947f9d890db896d) - `2026-12-12T00:41:36Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10135)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/a3f51dbd4a016eb34b6f5a743325cabecbe5d7bc) - `2026-12-12T00:41:15Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10135)
- [Merge pull request #30099 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/6d8e55fde207c71b738d6d7e079c5ade50472933) - `2026-12-12T00:34:18Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10135)
- [Document GDAP customer discovery with filterByCurrentUser (beta) (#29…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/33a7fc2520a7cdc9b3d1d18ce8a9ae1248941467) - `2026-12-11T19:42:28Z` - evandontje-ms (@evandontje-ms) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10135)
- [docs: Document chat channel migration details (beta) (#29891)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/5a0441548d7e8f527db51cf0e189e73d9c0c3cb9) - `2026-12-11T19:41:54Z` - mehakagarwal (@mehakagarwal) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10135)

### MicrosoftDocs/sql-docs (10 commit(s), signal 85)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/ca5018235e522a605545a682d75c00d93f3d7fc8) - `2026-12-11T23:37:06Z` - Learn Build Service GitHub App
- [Merge pull request #38989 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/b56503a296aef8edbc89687cf291fc9d717a236e) - `2026-12-11T23:34:50Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #38986 from daradulovic/patch-1](https://github.com/MicrosoftDocs/sql-docs/commit/1e667ae003e0fdf40184b96b02be9bade27ecf87) - `2026-12-11T20:38:33Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/5ec7910a58270ac7cb8e6201f6a683d2b1fc93f2) - `2026-12-11T18:39:00Z` - Learn Build Service GitHub App
- [Merge pull request #38987 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/22eee064e968f24633422874e704dc45d43fa8f6) - `2026-12-11T18:36:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### dotnet/msbuild (9 commit(s), signal 59)

Tags: `docs, human-authored, release-language`

- [Log every property function invoked by reflection (#15769)](https://github.com/dotnet/msbuild/commit/49b9e71307f668888bd4e948b481fd6d9a8a6602) - `2026-12-12T00:42:19Z` - Dustin Campbell (@DustinCampbell) - PR: [Log every property function invoked by reflection](https://github.com/dotnet/msbuild/pull/15769)
- [Add TestEnvironment helpers for AppContext switches and registry keys…](https://github.com/dotnet/msbuild/commit/b1a0fc73c984319d01ea481c02ee7d0382eb8fdf) - `2026-12-12T00:40:07Z` - Dustin Campbell (@DustinCampbell) - PR: [Add TestEnvironment helpers for AppContext switches and registry keys](https://github.com/dotnet/msbuild/pull/15762)
- [Update dnceng-public GitHub service connection name (#15732)](https://github.com/dotnet/msbuild/commit/6caa100600502cbdb8b2dcb02378c19b270b7354) - `2026-12-11T22:29:08Z` - Matt Mitchell (@mmitche) - PR: [Update dnceng-public GitHub service connection name](https://github.com/dotnet/msbuild/pull/15732)
- [Update dotnet/runtime packages to 10.0.16 (#15849)](https://github.com/dotnet/msbuild/commit/d2a2a6641b0f25062fdb87de3fe4d99989ee321d) - `2026-12-11T17:20:25Z` - Viktor Hofer (@ViktorHofer) - PR: [Update dotnet/runtime packages to 10.0.16](https://github.com/dotnet/msbuild/pull/15849)
- [RAR: don't log an empty ImageRuntimeVersion (#15850)](https://github.com/dotnet/msbuild/commit/44f736f78773761c33ec3846b1f7baab86882487) - `2026-12-11T13:34:04Z` - Aleš Prokop (@AlesProkop) - PR: [RAR: don't log an empty ImageRuntimeVersion](https://github.com/dotnet/msbuild/pull/15850)

### Azure/azure-quickstart-templates (9 commit(s), signal 84)

Tags: `human-authored, samples, watchlist`

- [Remove temporary Bicep migration validation (#14959)](https://github.com/Azure/azure-quickstart-templates/commit/b19559673565b4a5cba65ded54e4a625df5b1ebd) - `2026-12-11T16:52:10Z` - Anthony Martin (@anthony-c-martin) - PR: [CI: Remove temporary Bicep migration validation](https://github.com/Azure/azure-quickstart-templates/pull/14959)
- [[Bicep Migration] Support symbolic resources and convert 7 HCI quicks…](https://github.com/Azure/azure-quickstart-templates/commit/f983b1123dfc3101db5955d4b34095dc64b2333b) - `2026-12-11T16:38:21Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Support symbolic resources and convert 7 HCI quickstarts](https://github.com/Azure/azure-quickstart-templates/pull/14957)
- [[Bicep Migration] Normalize default expressions, fix nested child pro…](https://github.com/Azure/azure-quickstart-templates/commit/6210706fae3714b3e9b2cfc2306878ede659b987) - `2026-12-11T16:38:07Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Normalize default expressions, fix nested child proof, and convert 12 quickstarts](https://github.com/Azure/azure-quickstart-templates/pull/14958)
- [[Bicep Migration] Support inline nested deployments and convert 7 qui…](https://github.com/Azure/azure-quickstart-templates/commit/227738dc334a7e95764b7bef61f53d9fbedcccb9) - `2026-12-11T16:30:44Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Support inline nested deployments and convert 7 quickstarts](https://github.com/Azure/azure-quickstart-templates/pull/14956)
- [[Bicep Migration] Convert 15 quickstarts with equivalence checks (#14…](https://github.com/Azure/azure-quickstart-templates/commit/d90c4dcf2328de92745df7f1471875dab74a4ad0) - `2026-12-11T16:30:39Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Convert 15 quickstarts with equivalence checks (from #14947)](https://github.com/Azure/azure-quickstart-templates/pull/14955)

### Azure/azure-sdk (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17904 (#10497)](https://github.com/Azure/azure-sdk/commit/e1863fed06a59c14f5b6d38ecef6d6d75e9dbea7) - `2026-12-11T22:03:50Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk/pull/10497)
- [Correct Service Bus capitalization in package CSV (#10500)](https://github.com/Azure/azure-sdk/commit/acc51270c00c965a1a5e5cedd9b4b3045bbe7806) - `2026-12-11T21:24:24Z` - Lori Fraleigh (@lfraleigh) - PR: [Correct Service Bus capitalization in package CSV](https://github.com/Azure/azure-sdk/pull/10500)
- [Sync eng/common for Tools PR 17794 (#10465)](https://github.com/Azure/azure-sdk/commit/82c629cbbf3886bdf7218132d76e1b109ead53d1) - `2026-12-11T20:41:43Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17794](https://github.com/Azure/azure-sdk/pull/10465)
- [Sync eng/common for Tools PR 17694 (#10488)](https://github.com/Azure/azure-sdk/commit/85098f19ffcc8e9569a019c56e0a6cfd0dddafe7) - `2026-12-11T19:51:19Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk/pull/10488)
- [Fix source links for removed JavaScript SDKs (#10498)](https://github.com/Azure/azure-sdk/commit/c786b41a3402f6af75e1fb85351522197522d629) - `2026-12-11T19:11:45Z` - Lori Fraleigh (@lfraleigh) - PR: [Fix Verify Site links for removed JavaScript SDKs](https://github.com/Azure/azure-sdk/pull/10498)

### microsoftgraph/msgraph-snippets-go (8 commit(s), signal 23)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #263 from microsoftgraph/dependabot/go_modules/src…](https://github.com/microsoftgraph/msgraph-snippets-go/commit/3e27cc3e75fe01c656d453e6b9664ec68b1dde9a) - `2026-12-11T16:28:56Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump github.com/microsoftgraph/msgraph-sdk-go from 1.107.0 to 1.108.0 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/263)
- [Merge pull request #262 from microsoftgraph/dependabot/go_modules/src…](https://github.com/microsoftgraph/msgraph-snippets-go/commit/d0cb1dc18e1def3d3eba2fdd89270b9090149a70) - `2026-12-11T16:28:50Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump github.com/microsoft/kiota-abstractions-go from 1.12.3 to 1.12.4 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/262)
- [Bump github.com/microsoftgraph/msgraph-sdk-go in /src](https://github.com/microsoftgraph/msgraph-snippets-go/commit/83ef197cc23e3bd5b664f9c23c10e8eb93be827c) - `2026-12-11T16:26:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github.com/microsoftgraph/msgraph-sdk-go from 1.107.0 to 1.108.0 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/263)
- [Bump github.com/microsoft/kiota-abstractions-go in /src](https://github.com/microsoftgraph/msgraph-snippets-go/commit/111813ccc849f41514110b14102da00597b810c5) - `2026-12-11T16:26:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github.com/microsoft/kiota-abstractions-go from 1.12.3 to 1.12.4 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/262)
- [Merge pull request #260 from microsoftgraph/dependabot/go_modules/src…](https://github.com/microsoftgraph/msgraph-snippets-go/commit/03bd7a67630b6240855c247eb4a0c480202464c3) - `2026-12-11T16:24:49Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump github.com/Azure/azure-sdk-for-go/sdk/azcore from 1.24.0 to 1.24.1 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/260)

### Azure-Samples/azure-functions-hosted-skills-samples (7 commit(s), signal 122)

Tags: `human-authored, product:Azure AI, release, samples, watchlist`

- Release: [v1.2.2](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.2) - `2026-12-12T00:41:12Z`
- [Merge pull request #15 from Azure-Samples/tsuyoshiushio-fix-starter-b…](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/commit/371ff4409f02ddfd2e23cca6be9a668ffd9f9e3b) - `2026-12-12T00:37:23Z` - Tsuyoshi Ushio (@TsuyoshiUshio) - PR: [Restore guardrails on starter-hosted-skill-binding support triage agent](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/pull/15)
- [Merge pull request #14 from Azure-Samples/tsuyoshiushio-replace-real-…](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/commit/8ee486ee721a79a916be6ddf96568a244bec7540) - `2026-12-12T00:37:08Z` - Tsuyoshi Ushio (@TsuyoshiUshio) - PR: [Replace real sample IPs with RFC 5737 addresses and prevent recurrence](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/pull/14)
- [Assert all restored guardrails in the triage agent test](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/commit/4fffe69483cb35b7861b5a5070ac15acac1ba1b8) - `2026-12-11T22:47:55Z` - Tsuyoshi Ushio (@TsuyoshiUshio) - PR: [Restore guardrails on starter-hosted-skill-binding support triage agent](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/pull/15)
- [Keep the IP scan from blocking runs and separate sample roles](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/commit/9b0ec26a5741f7d03ecaf0957ddc225be8f6dd8a) - `2026-12-11T22:45:45Z` - Tsuyoshi Ushio (@TsuyoshiUshio) - PR: [Replace real sample IPs with RFC 5737 addresses and prevent recurrence](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/pull/14)
- [Address review feedback on sample IP scan](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/commit/e00975895b70541bdd45391bb681ea30d930ee8c) - `2026-12-11T22:33:46Z` - Tsuyoshi Ushio (@TsuyoshiUshio) - PR: [Replace real sample IPs with RFC 5737 addresses and prevent recurrence](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/pull/14)

### Azure/azure-sdk-for-python (7 commit(s), signal 82)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17904 (#50385)](https://github.com/Azure/azure-sdk-for-python/commit/e5345c9da5382ac718401360bd48bda350e3e3c3) - `2026-12-11T22:13:45Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk-for-python/pull/50385)
- [Sync eng/common for Tools PR 17794 (#50229)](https://github.com/Azure/azure-sdk-for-python/commit/29ce9adba80d8b854fcbeb98ee7b622a417a2bcf) - `2026-12-11T20:36:22Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17794](https://github.com/Azure/azure-sdk-for-python/pull/50229)
- [Sync eng/common for Tools PR 17694 (#50340)](https://github.com/Azure/azure-sdk-for-python/commit/6efbab7aad02d596733f2bfd1aaffdcc4d839427) - `2026-12-11T19:51:05Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk-for-python/pull/50340)
- [[Cosmos] Stabilize account timeout tests and add deterministic retry …](https://github.com/Azure/azure-sdk-for-python/commit/5bbf381bd2160058f864cc822090cde4fdd9e378) - `2026-12-11T17:43:32Z` - Simon Moreno (@simorenoh) - PR: [[Cosmos] Stabilize account timeout tests and add deterministic retry coverage](https://github.com/Azure/azure-sdk-for-python/pull/50354)
- [Foundry SDK v2.12.0 (#50322)](https://github.com/Azure/azure-sdk-for-python/commit/dd173b6f91e2c5aff98559d8733aaa143fde73cb) - `2026-12-11T17:31:09Z` - Glenn Harper (@glharper) - PR: [Foundry SDK v2.12.0](https://github.com/Azure/azure-sdk-for-python/pull/50322)

### dotnet/efcore (6 commit(s), signal 46)

Tags: `docs, human-authored`

- [Don't apply a char type mapping to a string constant in string method…](https://github.com/dotnet/efcore/commit/c4c74fdb4139b288ee88546fe899b0c926d7162f) - `2026-12-12T05:45:57Z` - Manish Kumar (@Manish-1kumar) - PR: [Don't apply a char type mapping to a string constant in string methods](https://github.com/dotnet/efcore/pull/39981)
- [Translate TimeSpan members and operators on SQLite (#39739)](https://github.com/dotnet/efcore/commit/2a53c9cf67093dbd9533d1e7ba287da5cf333b1b) - `2026-12-12T02:48:13Z` - Aykut Cıncık (@Aykuttonpc) - PR: [Translate TimeSpan members and operators on SQLite](https://github.com/dotnet/efcore/pull/39739)
- [Translate LINQ CountBy (#39604)](https://github.com/dotnet/efcore/commit/92466ef3490c2ef1b5bc287e390fcab3546e8103) - `2026-12-12T02:41:09Z` - Asish Kumar (@officialasishkumar) - PR: [Translate LINQ CountBy](https://github.com/dotnet/efcore/pull/39604)
- [Bump actions/setup-node from 7.1.0 to 7.2.0 (#39985)](https://github.com/dotnet/efcore/commit/d4db323f0d9345221ef8d99fb781ef7c83a52618) - `2026-12-12T00:09:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/dotnet/efcore/pull/39985)
- [Validate commands and options before building in dotnet-ef (#39894)](https://github.com/dotnet/efcore/commit/c5e2190398a99d53476aea805e084b4eceade89d) - `2026-12-12T00:07:56Z` - Manish Kumar (@Manish-1kumar) - PR: [Validate commands and options before building in dotnet-ef](https://github.com/dotnet/efcore/pull/39894)

### Azure/azure-sdk-for-rust (6 commit(s), signal 31)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Bump github/gh-aw-actions/setup-cli from 1.4.5 to 1.4.6 in the github…](https://github.com/Azure/azure-sdk-for-rust/commit/fc8cef4207d1e2cbfb04094a102999d5cf3d8000) - `2026-12-11T23:34:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/gh-aw-actions/setup-cli from 1.4.5 to 1.4.6 in the github-actions group](https://github.com/Azure/azure-sdk-for-rust/pull/5787)
- [Bump the cargo group across 1 directory with 29 updates (#5780)](https://github.com/Azure/azure-sdk-for-rust/commit/e5fe0f1f120c2e82d3cf6f3146c6a2573713444b) - `2026-12-11T23:18:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the cargo group across 1 directory with 29 updates](https://github.com/Azure/azure-sdk-for-rust/pull/5780)
- [Sync eng/common directory with azure-sdk-tools for PR 17904 (#5783)](https://github.com/Azure/azure-sdk-for-rust/commit/5163901a0845f5a8202ff42c76e686d9d5d2e721) - `2026-12-11T22:13:49Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk-for-rust/pull/5783)
- [Sync eng/common directory with azure-sdk-tools for PR 17694 (#5759)](https://github.com/Azure/azure-sdk-for-rust/commit/a134d4c94e4990ca0993a59617f080111a799740) - `2026-12-11T21:09:07Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk-for-rust/pull/5759)
- [Sync eng/common directory with azure-sdk-tools for PR 17794 (#5705)](https://github.com/Azure/azure-sdk-for-rust/commit/4b1e018a7b4768d5b9d434088e55b6f8f5187f6d) - `2026-12-11T20:42:01Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17794](https://github.com/Azure/azure-sdk-for-rust/pull/5705)

### Azure/azure-sdk-for-go (6 commit(s), signal 81)

Tags: `bot-only, docs, product:Azure SDK, release, release-language, watchlist`

- Release: [sdk/resourcemanager/netapp/armnetapp/v12.0.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/netapp/armnetapp/v12.0.1) - `2026-12-11T19:43:41Z`
- Release: [sdk/data/azappconfig/v2.3.2](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/data/azappconfig/v2.3.2) - `2026-12-11T07:25:15Z`
- [Sync eng/common for Tools PR 17904 (#28239)](https://github.com/Azure/azure-sdk-for-go/commit/ebcf913f7a0f90c1a3d0e1520c2752041c6c2695) - `2026-12-11T22:03:59Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk-for-go/pull/28239)
- [Sync eng/common for Tools PR 17694 (#28215)](https://github.com/Azure/azure-sdk-for-go/commit/f98c92718cd04568744657a634ec59b5bee94418) - `2026-12-11T21:08:57Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk-for-go/pull/28215)
- [Sync eng/common for Tools PR 17794 (#28174)](https://github.com/Azure/azure-sdk-for-go/commit/872623de993befbff62d107900b6db4763de409d) - `2026-12-11T20:41:48Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17794](https://github.com/Azure/azure-sdk-for-go/pull/28174)
- [[AutoPR sdk-resourcemanager/netapp/armnetapp]-generated-from-SDK Gene…](https://github.com/Azure/azure-sdk-for-go/commit/daf9c89b5e4faa6136738722d3017a23385523cb) - `2026-12-11T19:13:47Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/netapp/armnetapp]-generated-from-SDK Generation - Go-7158831](https://github.com/Azure/azure-sdk-for-go/pull/28206)
- [Increment package version after release of data/azappconfig (#28236)](https://github.com/Azure/azure-sdk-for-go/commit/0f431b6210fe330437fe305e054c3f6698612cc9) - `2026-12-11T07:51:31Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for data/azappconfig releases](https://github.com/Azure/azure-sdk-for-go/pull/28236)

### MicrosoftDocs/minecraft-creator (6 commit(s), signal 91)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/minecraf…](https://github.com/MicrosoftDocs/minecraft-creator/commit/24411fe84d12e307aafc4c47becf4197a41e7d29) - `2026-12-11T20:45:25Z` - Learn Build Service GitHub App
- [Merge pull request #2359 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/minecraft-creator/commit/e61a0c98d1fa6e98d66e2814ac2eec180d77c59f) - `2026-12-11T20:44:11Z` - jacksonhardaway (@jacksonhardaway)
- [1.27.0.22-preview Content Update (#2363)](https://github.com/MicrosoftDocs/minecraft-creator/commit/ebe7a9ea2b02e9edc67e15c0afd88a9f2e9a0b2a) - `2026-12-11T20:25:37Z` - jacksonhardaway (@jacksonhardaway)
- [Update .openpublishing.redirection.json (#2356)](https://github.com/MicrosoftDocs/minecraft-creator/commit/f65caa88daefb917a0b223c51e90e653d1975d24) - `2026-12-11T19:18:41Z` - Jim Seaman (@JimSeaman42)
- [Document support_type on placement_filter conditions (#2361)](https://github.com/MicrosoftDocs/minecraft-creator/commit/d744ff9f0a71b04b1ceed64020bd41abda246645) - `2026-12-11T16:56:48Z` - Michelle (@michellecburd)

### Azure/kars (6 commit(s), signal 156)

Tags: `docs, human-authored, release, release-language, security, watchlist`

- Release: [v0.1.28](https://github.com/Azure/kars/releases/tag/v0.1.28) - `2026-12-11T21:32:42Z`
- [Merge pull request #655 from Azure/pallakatos-kars-stable-release-met…](https://github.com/Azure/kars/commit/200efe5b7b62399c7ce085b782f29659ae25c469) - `2026-12-11T20:23:32Z` - Pal Lakatos-Toth (@pallakatos) - PR: [deps: fix serde_json advisories and yanked ecdsa](https://github.com/Azure/kars/pull/655)
- [deps: pin AGT serde_json security maintenance commit](https://github.com/Azure/kars/commit/a01ac05ca69331e753356dd05e4235f6396af326) - `2026-12-11T19:43:18Z` - pallakatos (@pallakatos) - PR: [deps: fix serde_json advisories and yanked ecdsa](https://github.com/Azure/kars/pull/655)
- [deps: update yanked ecdsa to compatible 0.17.1 patch](https://github.com/Azure/kars/commit/92f6c1afbfd87ebe0291007e1257f19442ab6d0a) - `2026-12-11T18:51:50Z` - pallakatos (@pallakatos) - PR: [deps: fix serde_json advisories and yanked ecdsa](https://github.com/Azure/kars/pull/655)
- [Merge pull request #654 from Azure/pallakatos-kars-stable-release-met…](https://github.com/Azure/kars/commit/da883f9409f5737ba1162868117fa7773f203eae) - `2026-12-11T18:45:37Z` - Pal Lakatos-Toth (@pallakatos) - PR: [chore(release): prepare v0.1.28](https://github.com/Azure/kars/pull/654)
- [ci: track three additional tar 7 advisory exceptions](https://github.com/Azure/kars/commit/c46c1706bc8e806a24bb6404787ee0d5c903a549) - `2026-12-11T16:51:06Z` - pallakatos (@pallakatos) - PR: [chore(release): prepare v0.1.28](https://github.com/Azure/kars/pull/654)

### MicrosoftLearning/FBC_AI_Workforce_Accelerator (6 commit(s), signal 81)

Tags: `human-authored, training, watchlist`

- [remove](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/commit/591fc4511e710b0b9e54a1df9b14df7ddbe5e0bd) - `2026-12-11T20:20:45Z` - Matt Quinlan (@maquinl)
- [remove_sensitivity](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/commit/0818b499a4ed311a224681317486dc997cd08218) - `2026-12-11T19:47:37Z` - Matt Quinlan (@maquinl)
- [Update_vocab](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/commit/c170afc3dcc2935bfe5fabc4556c0dd5913aac0c) - `2026-12-11T19:38:24Z` - Matt Quinlan (@maquinl)
- [fix_C4](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/commit/8623d67082d6eec6a3407f92579e5287265f365a) - `2026-12-11T18:50:16Z` - Matt Quinlan (@maquinl)
- [Fix](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator/commit/0fe6c703f04ea801bc5ced80764a9aa211e1ed10) - `2026-12-11T18:23:12Z` - Matt Quinlan (@maquinl)

### MicrosoftDocs/dynamics365smb-docs (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/d1c2c8c5559286b426012077c87f9293814ef3ef) - `2026-12-11T19:05:42Z` - Learn Build Service GitHub App
- [Merge pull request #5333 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/30718f7953310c6c22a7c6b199b62d80fd161cf0) - `2026-12-11T19:04:56Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Shopify: Clarify the ERP adoption journey (#5309)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/5c344ba46c93cb53b12cf704f2661d7adec6ab38) - `2026-12-11T13:42:21Z` - AndreiPanko (@AndreiPanko)
- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/e344ff6a0152f2746284dbf87aadcf3958664a1d) - `2026-12-11T13:04:58Z` - Learn Build Service GitHub App
- [Merge pull request #5332 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/f2e48f118db4fcffe333b52ebd93fd470859c928) - `2026-12-11T13:04:13Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### dotnet/docs (6 commit(s), signal 91)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [XmlDocument DOM docs: add untrusted XML samples, fix ThrowingResolver…](https://github.com/dotnet/docs/commit/34066a7c5304546732da4e3b9214a35d72cd0389) - `2026-12-11T15:56:13Z` - Krzysztof Wicher (@krwq) - PR: [XmlDocument DOM docs: add untrusted XML samples, fix ThrowingResolver note](https://github.com/dotnet/docs/pull/57181)
- [Document the completionlist XML documentation tag (#57174)](https://github.com/dotnet/docs/commit/07f1f40df9c498828419bd8a88a707430d4cd91d) - `2026-12-11T15:53:29Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Document the completionlist XML documentation tag](https://github.com/dotnet/docs/pull/57174)
- [Clarify the architecture values each install script accepts (#57191)](https://github.com/dotnet/docs/commit/adc3db41dab2c757a147e0e56b5896b9f78dba76) - `2026-12-11T15:47:52Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Clarify the architecture values each install script accepts](https://github.com/dotnet/docs/pull/57191)
- [Update package index with latest published versions (#57188)](https://github.com/dotnet/docs/commit/68d757a3496e46dc5345d502559ecd292d10ff83) - `2026-12-11T15:42:28Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/dotnet/docs/pull/57188)
- [Add floating-point, tensor, and async buffer guidance (#57190)](https://github.com/dotnet/docs/commit/1a06b736b1bf6a598f07c5ab88764392017f6e0e) - `2026-12-11T15:37:17Z` - Tanner Gooding (@tannergooding) - PR: [Add floating-point, tensor, and async buffer guidance](https://github.com/dotnet/docs/pull/57190)

### microsoftgraph/msgraph-sample-aspnet-core (6 commit(s), signal 21)

Tags: `bot-only, dependency-noise, product:Azure SDK, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #259 from microsoftgraph/dependabot/nuget/GraphTut…](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/commit/666a28454d236f72d441a93a18179f551acb6ddd) - `2026-12-11T14:07:08Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump Microsoft.Identity.Web and Microsoft.Identity.Web.UI](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/pull/259)
- [Bump Microsoft.Identity.Web and Microsoft.Identity.Web.UI](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/commit/3bc20278a3f33a878a4595ab2fdf4d730e2355bb) - `2026-12-11T14:06:26Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.Identity.Web and Microsoft.Identity.Web.UI](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/pull/259)
- [Merge pull request #256 from microsoftgraph/dependabot/nuget/GraphTut…](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/commit/6e06345b6a6b242332768c22d07027d57bb99a35) - `2026-12-11T14:05:42Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump StyleCop.Analyzers from 1.2.0-beta.556 to 1.3.180](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/pull/256)
- [Merge pull request #254 from microsoftgraph/dependabot/nuget/GraphTut…](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/commit/0e138436065e6647824c1b5e1341967ecc93308e) - `2026-12-11T14:04:55Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump TimeZoneConverter from 8.0.0 to 8.0.1](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/pull/254)
- [Merge pull request #258 from microsoftgraph/dependabot/nuget/GraphTut…](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/commit/f74c2cc542e2ce0c31d7780e60c91a2fcf601b23) - `2026-12-11T14:03:39Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump Microsoft.Identity.Web.GraphServiceClient from 4.16.1 to 4.19.0](https://github.com/microsoftgraph/msgraph-sample-aspnet-core/pull/258)

### MicrosoftDocs/dynamics365smb-devitpro-pb (6 commit(s), signal 91)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/b98f9d5ec74c1229c97aec9a1b77e4e45eafcbc9) - `2026-12-11T13:03:10Z` - Learn Build Service GitHub App
- [Merge pull request #8209 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/3413827ac246ecb69ddc7f38047bc375dc6d26ec) - `2026-12-11T13:02:13Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update preview environments (#8206)](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/9933378c69b1a68c0eb77d865733bfb5f788aa10) - `2026-12-11T09:58:15Z` - Susanne Windfeld Pedersen (@SusanneWindfeldPedersen)
- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/56af905a48a0def2a938477ccd11febea2eeaba6) - `2026-12-11T07:04:04Z` - Learn Build Service GitHub App
- [Merge pull request #8207 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/20b35ce6a32056d7b7426f51688e71319cf165b4) - `2026-12-11T07:03:14Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### MicrosoftDocs/azure-docs-sdk-dotnet (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/0928ed613a41085759f3913ba110ec529754ab4b) - `2026-12-12T02:11:48Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/34fe682ef4acb92cd92755c7f8610d878021b8dd) - `2026-12-11T23:49:27Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/1ec745c48880420d92a626b98ad7118c641320a1) - `2026-12-11T09:12:35Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/106210f63206fbc77b5584819d5fb0f89b4775fc) - `2026-12-11T06:27:04Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/3afa95bcdef56e5d3e51e0fcac69eb09eff16f60) - `2026-12-11T04:58:17Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-monitor-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #5911 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/d9b47b2cebb8b9474c4f3594a423e8344465f891) - `2026-12-11T23:10:35Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #5910 from mattmccleary/mattmccleary-patch-808847](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/eab9378de4c5c819cab3e1bc8ef6db73f149faff) - `2026-12-11T19:15:41Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update agents-view.md](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/cd52fb4f4a5510a8dca055d8970e84e811716159) - `2026-12-11T19:05:24Z` - Matt McCleary (@mattmccleary)
- [Add Alyssa as Metrics owner (#5909)](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/12d58040f2ac13ce20bb15aa097e96d4ca04693a) - `2026-12-11T18:29:10Z` - alyssaschimm (@alyssaschimm)
- [Merge pull request #5903 from aprilbadger/aprilbadger-patch-389387](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/c6da712f62ba4f00c7d90add6979127d0c85943c) - `2026-12-11T18:15:42Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### MicrosoftDocs/windowsserverdocs (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/d4eb8e35ffeb5eb26159fa2d06b3b47c4a8d3906) - `2026-12-11T18:32:55Z` - Learn Build Service GitHub App
- [Merge pull request #10783 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/windowsserverdocs/commit/afb009b96fa8af551b727718107519011997a507) - `2026-12-11T18:31:48Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #10774 from robinharwood/accessibility/protected-a…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/26ca219c3c720b5103a65c2433208cd70ca3471d) - `2026-12-11T17:41:39Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Apply suggestion from @learn-build-service-prod-07[bot]](https://github.com/MicrosoftDocs/windowsserverdocs/commit/60bd602043b921899bf547f7d5251387b039e5db) - `2026-12-11T17:01:44Z` - Robin Harwood (@robinharwood)
- [Refresh Tokens.dat activation troubleshooting guidance (#10775)](https://github.com/MicrosoftDocs/windowsserverdocs/commit/fb04ff6febdf148c69d00746de8cc7031eb936ae) - `2026-12-11T16:57:38Z` - Robin Harwood (@robinharwood)

### Azure-Samples/iot-edge-opc-plc (5 commit(s), signal 55)

Tags: `human-authored, release-language, samples`

- [Fix flaky AlarmEventSubscribed_FiresNotification test (#629)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/599d0a39a1b7a2cdaa15b2200466e542f042fae4) - `2026-12-11T14:33:27Z` - Luis Cantero (@luiscantero) - PR: [Fix flaky AlarmEventSubscribed_FiresNotification test](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/629)
- [Document versionHeightOffset handling for major/minor bumps (#628)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/5baaaca5409103049f157060fe42dcc1659ff7ab) - `2026-12-11T10:20:49Z` - Luis Cantero (@luiscantero) - PR: [Document versionHeightOffset handling for major/minor bumps](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/628)
- [Use major.minor in version.json so the patch increments automatically…](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/d66c7027f075b3dbdc3509f4704b1c931b137520) - `2026-12-11T08:57:03Z` - Luis Cantero (@luiscantero) - PR: [Use major.minor in version.json so the patch increments automatically](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/626)
- [Add minimum NuGet package age check (#625)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/f0f47aaebc5c67b3eb333866b63183163fb84b37) - `2026-12-11T08:11:34Z` - Luis Cantero (@luiscantero) - PR: [Add minimum NuGet package age check](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/625)
- [Migrate CI to GitHub Actions and remove legacy build system (#624)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/19548a74c69220777bcc14afb59b381dc8e7ae7b) - `2026-12-11T07:20:35Z` - Luis Cantero (@luiscantero) - PR: [Migrate CI to GitHub Actions and remove legacy build system](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/624)

### Azure/alz-bicep-accelerator (4 commit(s), signal 54)

Tags: `bot-only, dependency-noise, release-language, samples, security, watchlist`

- [chore: bump amannn/action-semantic-pull-request from 6.1.2 to 6.1.4 (…](https://github.com/Azure/alz-bicep-accelerator/commit/786059a5d9705510f3d9e79495879f6b36a4270f) - `2026-12-12T06:25:51Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump amannn/action-semantic-pull-request from 6.1.2 to 6.1.4](https://github.com/Azure/alz-bicep-accelerator/pull/204)
- [chore: bump github/codeql-action/upload-sarif from 4.39.3 to 4.39.5 (…](https://github.com/Azure/alz-bicep-accelerator/commit/1e052494be8440010dfc002a184059c0deb7f2ff) - `2026-12-12T06:25:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump github/codeql-action/upload-sarif from 4.39.3 to 4.39.5](https://github.com/Azure/alz-bicep-accelerator/pull/205)
- [chore: bump step-security/harden-runner from 2.23.0 to 2.24.0 (#207)](https://github.com/Azure/alz-bicep-accelerator/commit/3f16f7353e71f658611094f565f91c9df09db1e2) - `2026-12-12T06:24:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump step-security/harden-runner from 2.23.0 to 2.24.0](https://github.com/Azure/alz-bicep-accelerator/pull/207)
- [chore: bump softprops/action-gh-release from 3.0.4 to 3.0.5 (#208)](https://github.com/Azure/alz-bicep-accelerator/commit/94605230ab2d2fa4db482102812bfa8c3fd1eea1) - `2026-12-12T06:24:15Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump softprops/action-gh-release from 3.0.4 to 3.0.5](https://github.com/Azure/alz-bicep-accelerator/pull/208)

### MicrosoftDocs/azure-docs-sdk-java (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/bb5626f92de89c2a731d8caffa11af776b462253) - `2026-12-12T01:54:34Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/ad675bd4be462964b8b98acbb17d3987183e6c39) - `2026-12-11T23:43:21Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/95adbf7a45928ef3903394d753cc5f3b227af676) - `2026-12-11T19:44:49Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/1211cc4adaf6fbf141b8fc4a85a1875c17db3171) - `2026-12-11T17:27:39Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-cpp (4 commit(s), signal 89)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Sync eng/common for Tools PR 17904 (#7618)](https://github.com/Azure/azure-sdk-for-cpp/commit/bd86ed22647613b5791201bcea1d382ccfcab501) - `2026-12-11T22:13:32Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17904](https://github.com/Azure/azure-sdk-for-cpp/pull/7618)
- [Sync eng/common for Tools PR 17694 (#7608)](https://github.com/Azure/azure-sdk-for-cpp/commit/6848a42f3e5bada472e54ec4733e764a57e35cd6) - `2026-12-11T21:09:09Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17694](https://github.com/Azure/azure-sdk-for-cpp/pull/7608)
- [Sync eng/common for Tools PR 17794 (#7587)](https://github.com/Azure/azure-sdk-for-cpp/commit/cf5db2e0ce5a403caa7a16419cd8e33ffe62a5c4) - `2026-12-11T20:35:54Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17794](https://github.com/Azure/azure-sdk-for-cpp/pull/7587)
- [azure-messaging-eventhubs: prepare release 1.0.0-beta.17 (#7612)](https://github.com/Azure/azure-sdk-for-cpp/commit/5a61c48f99c0d518f770391e2b3addf3a4447bb0) - `2026-12-11T15:34:25Z` - Johnathan W (@j7nw4r) - PR: [azure-messaging-eventhubs: prepare release 1.0.0-beta.17](https://github.com/Azure/azure-sdk-for-cpp/pull/7612)

### MicrosoftDocs/powerapps-docs (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/f9c04348245459dbcdefd2852dae73fdceff0dcf) - `2026-12-11T19:13:38Z` - Learn Build Service GitHub App
- [Merge pull request #12984 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/8be68e378dde138edc5c658e266751d7971ea756) - `2026-12-11T19:11:25Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Document Facet modern control (#12745)](https://github.com/MicrosoftDocs/powerapps-docs/commit/5f485007da9f6997254fe4ccb45c5a4d2cc1fd04) - `2026-12-11T18:49:02Z` - Yogesh Gupta (@yogeshgupta698)
- [Fix ordered list numbering in Copilot instructions (#12983)](https://github.com/MicrosoftDocs/powerapps-docs/commit/b5577d81dc5b9256d0c839482d1e9063636f29b1) - `2026-12-11T18:36:50Z` - Jim Daly (@JimDaly)

### MicrosoftDocs/azure-docs-sdk-node (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/f348ead6acee1822ecfbf7b8f775d94d2070c417) - `2026-12-12T01:39:26Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/bdc3df007abda9bcf0e6c2a049abd9e13ea4379e) - `2026-12-11T23:11:23Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/ca38383ea73b740e03322e7114855ab1ee176b6c) - `2026-12-11T16:27:34Z` - azure-sdk (@azure-sdk)

### OfficeDev/microsoft-teams-library-js (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Add issue forms that ask for impact and a needed-by date (#3240)](https://github.com/OfficeDev/microsoft-teams-library-js/commit/339300737310668894547dd06b7a1014eacbc1bb) - `2026-12-11T23:15:14Z` - Patrick Latter (@palatter) - PR: [Add issue forms that ask for impact and a needed-by date](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3240)
- [Align CONTRIBUTING with the Hub SDK contributor process: write access…](https://github.com/OfficeDev/microsoft-teams-library-js/commit/43bf271b126baf07f44849a4fe6974a169ac37e9) - `2026-12-11T22:36:13Z` - Patrick Latter (@palatter) - PR: [Align CONTRIBUTING with the Hub SDK contributor process: write access for Microsoft employees, fork PR checks and the MetaOS Hub SDK channel](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3238)
- [[StageView] Allow opening from side panels (#3224)](https://github.com/OfficeDev/microsoft-teams-library-js/commit/29bea7c3f15afe0db391f471fdd3d1f7f02a1726) - `2026-12-11T19:51:44Z` - Leah Xia (@Leah-Xia-Microsoft) - PR: [[StageView] Allow opening from side panels (internal copy of #3222)](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3224)

### microsoft/amplifier-module-provider-gemini (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [fix: allow ordinary inline images when session media is mounted (#79)](https://github.com/microsoft/amplifier-module-provider-gemini/commit/1035d09782961d0ec4769d79d981ea4c9a942b86) - `2026-12-11T21:51:02Z` - Brian Krabach (@bkrabach) - PR: [fix: allow ordinary inline images when session media is mounted](https://github.com/microsoft/amplifier-module-provider-gemini/pull/79)
- [Use API discovery as the shared Gemini model authority (#77)](https://github.com/microsoft/amplifier-module-provider-gemini/commit/a487bc71dd6da888cc46a51cc2d9994a86fabcf0) - `2026-12-11T16:52:17Z` - Brian Krabach (@bkrabach) - PR: [Use API discovery as the shared Gemini model authority](https://github.com/microsoft/amplifier-module-provider-gemini/pull/77)
- [Use discovered model limits for Gemini request counting (#75)](https://github.com/microsoft/amplifier-module-provider-gemini/commit/da870f30ac01bee3703d80f18ccad7d96501e1ed) - `2026-12-11T16:24:03Z` - Brian Krabach (@bkrabach) - PR: [Use discovered model limits for Gemini request counting](https://github.com/microsoft/amplifier-module-provider-gemini/pull/75)

### MicrosoftDocs/cloud-adoption-framework (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/cloud-ad…](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/2348ff3b394675f7b608efeb53f1eb741f2b9698) - `2026-12-11T21:29:01Z` - Learn Build Service GitHub App
- [Merge pull request #7478 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/a70d1ee42363b2eb9eb99615fa0ed3010b909bdc) - `2026-12-11T21:28:06Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Monitoring updates (#7477)](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/33f056d1e9dd1690d532907e0453ea83a75c6186) - `2026-12-11T21:25:11Z` - Stephen Sumner (@stephen-sumner)

### microsoft/finops-toolkit (3 commit(s), signal 78)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [docs: Add Labu1 as a contributor for doc (#2477)](https://github.com/microsoft/finops-toolkit/commit/e4fdcd8c03f7de127ecccc71f62a1659590ad7db) - `2026-12-11T20:26:28Z` - allcontributors[bot] (@allcontributors[bot]) - PR: [docs: add Labu1 as a contributor for doc](https://github.com/microsoft/finops-toolkit/pull/2477)
- [ci(explorer): Run the FinOps Explorer matrix only when FinOps Explore…](https://github.com/microsoft/finops-toolkit/commit/c95f4629eabbbeb315189ff31e8968f6cf54b8c6) - `2026-12-11T10:12:26Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [ci(explorer): Run the FinOps Explorer matrix only when FinOps Explorer changes](https://github.com/microsoft/finops-toolkit/pull/2438)
- [docs: Update Fabric eventhouse minimum capacity guidance (#2476)](https://github.com/microsoft/finops-toolkit/commit/080c9810de71c5af92f789ae4fcecc066a0a103c) - `2026-12-11T10:07:20Z` - Michael Flanakin (@flanakin) - PR: [docs: Update Fabric eventhouse minimum capacity guidance](https://github.com/microsoft/finops-toolkit/pull/2476)

### microsoft/dragon-copilot-extension-samples (3 commit(s), signal 18)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [deps(deps): Bump cross-spawn in /tools/dragon-copilot-cli (#381)](https://github.com/microsoft/dragon-copilot-extension-samples/commit/1d6d7f002b2e52dd92803baded71b12f49db9e8c) - `2026-12-11T17:26:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps(deps): Bump cross-spawn from 7.0.6 to 7.1.2 in /tools/dragon-copilot-cli](https://github.com/microsoft/dragon-copilot-extension-samples/pull/381)
- [deps: Bump Microsoft.AspNetCore.Mvc.Testing from 9.0.11 to 9.0.23 (#382)](https://github.com/microsoft/dragon-copilot-extension-samples/commit/cfebcf5972c6bee607a04a0711465f68827f7f9b) - `2026-12-11T17:25:56Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps: Bump Microsoft.AspNetCore.Mvc.Testing from 9.0.11 to 9.0.23](https://github.com/microsoft/dragon-copilot-extension-samples/pull/382)
- [deps(deps): Bump @inquirer/prompts in /tools/dragon-copilot-cli (#378)](https://github.com/microsoft/dragon-copilot-extension-samples/commit/3f3c96c4040d2e39ef389e49eafb9629e5770dda) - `2026-12-11T17:25:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps(deps): Bump @inquirer/prompts from 8.8.0 to 8.8.1 in /tools/dragon-copilot-cli](https://github.com/microsoft/dragon-copilot-extension-samples/pull/378)

### MicrosoftLearning/SC-401T00-Information-Security-Administrator (3 commit(s), signal 103)

Tags: `human-authored, security, training, watchlist`

- [Merge pull request #156 from v-absamim/fix/lab5-ex2-content-search-20…](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/ce21a79d3f1eeab288e5a16d63c1902f875c05b3) - `2026-12-11T17:12:20Z` - Hassan Rasheed (@hrasheed-msft) - PR: [fix(lab5-ex2): clarify role verification and search samples](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/156)
- [Merge pull request #157 from v-absamim/fix/lab6-ex1-dspm-for-ai-20261207](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/fcc778a130a6f65d65e53ac8a22b4fe010565639) - `2026-12-11T17:12:02Z` - Hassan Rasheed (@hrasheed-msft) - PR: [fix(lab6-ex1): align DSPM assessment steps and result guidance](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/157)
- [Merge pull request #158 from v-absamim/fix/lab7-ex1-validation-20261207](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/e94403015a64dea1f6db9d35e4010fbefd6cf3db) - `2026-12-11T17:11:41Z` - Hassan Rasheed (@hrasheed-msft) - PR: [fix(lab7-ex1): align sensitivity and DLP validation prerequisites](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/158)

### Azure/AI-Landing-Zones (2 commit(s), signal 87)

Tags: `docs, human-authored, release-language, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/0828bce780ebb985657130d89ce7db8e9defc537) - `2026-12-12T00:35:11Z` - github-actions[bot] (@github-actions[bot])
- [docs: clarify Azure release validation sequence](https://github.com/Azure/AI-Landing-Zones/commit/9ecb8b1c87afa3384abba66599914b6bfb9c3a91) - `2026-12-11T14:08:55Z` - Paulo Lacerda (@placerda)

### Azure/homebrew-azd (2 commit(s), signal 87)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.40.2-daily.7174403](https://github.com/Azure/homebrew-azd/commit/65f0149f2b72554d7ddc31e8212ce8a4f3ee7a6e) - `2026-12-12T00:09:27Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.40.2-daily.7171548](https://github.com/Azure/homebrew-azd/commit/d0f6c49097f094d150a8623bed221509fd045d7b) - `2026-12-11T10:16:01Z` - azure-sdk (@azure-sdk)

### microsoft/AZD-for-beginners (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #176 from microsoft/update-translations](https://github.com/microsoft/AZD-for-beginners/commit/17caba5213f236a6f67e1e97006d26b4d4d3cc08) - `2026-12-11T23:13:20Z` - Lee Stott (@leestott) - PR: [chore(i18n): sync translations with latest source changes](https://github.com/microsoft/AZD-for-beginners/pull/176)
- [Merge branch 'main' into update-translations](https://github.com/microsoft/AZD-for-beginners/commit/bb877294f68b72b02efa392192c0febda55eccf1) - `2026-12-11T23:13:06Z` - Lee Stott (@leestott) - PR: [chore(i18n): sync translations with latest source changes](https://github.com/microsoft/AZD-for-beginners/pull/176)

### Azure-Samples/azure-container-storage-samples (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #12 from fhryo-msft/main](https://github.com/Azure-Samples/azure-container-storage-samples/commit/392562fd3ba4242f4c744a28f806e1bd0bb96c9c) - `2026-12-11T22:51:34Z` - Saurabh Sharma (@saurabh0501) - PR: [Expand DACS VM explorer data to 64 Azure regions](https://github.com/Azure-Samples/azure-container-storage-samples/pull/12)
- [Expand DACS VM explorer data to 64 Azure regions](https://github.com/Azure-Samples/azure-container-storage-samples/commit/e166a9ffc2d85c05134516eda531f168d460f5d3) - `2026-12-11T22:28:26Z` - fhryo-msft (@fhryo-msft) - PR: [Expand DACS VM explorer data to 64 Azure regions](https://github.com/Azure-Samples/azure-container-storage-samples/pull/12)

### Azure/azure-dev (2 commit(s), signal 77)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Add the BetaAddProvider contract and stream runtime (#11094)](https://github.com/Azure/azure-dev/commit/0731af2666140468638c09fd2680a51f073c3aff) - `2026-12-11T22:16:18Z` - Richard Park (@richardpark-msft) - PR: [Add the beta Add provider contract and stream runtime](https://github.com/Azure/azure-dev/pull/11094)
- [fix(agents): scope agent init to cwd and reject ancestor projects (#1…](https://github.com/Azure/azure-dev/commit/24ee861e85bb7051c20bb78c45ff4a2cc2af7001) - `2026-12-11T08:42:33Z` - Zhijie Huang (@hund030) - PR: [fix(agents): scope agent init to cwd and reject ancestor projects](https://github.com/Azure/azure-dev/pull/11128)

### MicrosoftDocs/power-pages-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #2117 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-pages-docs/commit/161b963538cb4aebfb62e19d899e0a4d0111defb) - `2026-12-11T19:08:00Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Fix ordered list numbering in Copilot instructions (#2115)](https://github.com/MicrosoftDocs/power-pages-docs/commit/e8c6389dca40e275e79e8f720428a444d2df21eb) - `2026-12-11T18:36:27Z` - Jim Daly (@JimDaly)

### MicrosoftDocs/windows-driver-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3343 from jschultz-msft/user/jschultz/addWinDbgMc…](https://github.com/MicrosoftDocs/windows-driver-docs/commit/9200c269a81be4c37b92a989e67b0dc64833b7eb) - `2026-12-11T18:07:59Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Add WinDbg Chat Client Launch Troubleshooting](https://github.com/MicrosoftDocs/windows-driver-docs/commit/8d35a5cca72b01b097b62cd686c54d05ec4a9af2) - `2026-12-11T17:58:54Z` - John Schultz

### microsoft/sql-server-samples (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #1562 from PiJoCoder/add-sqliosim-ini-files-pijoco…](https://github.com/microsoft/sql-server-samples/commit/f0c567a6bd948c94685f3b7fbe6fedbebfe1c883) - `2026-12-11T17:19:28Z` - Pam Lahoud (@bluefooted) - PR: [Move the sqliosim sample INI files in this repo](https://github.com/microsoft/sql-server-samples/pull/1562)
- [Merge pull request #1561 from microsoft/dependabot/npm_and_yarn/sampl…](https://github.com/microsoft/sql-server-samples/commit/472ce33c129b7dc9aa1656563a8c1e68be3d6a5e) - `2026-12-11T17:19:12Z` - Pam Lahoud (@bluefooted) - PR: [Bump ini from 1.3.4 to 1.3.8 in /samples/databases/wide-world-importers/wwi-app/wwwroot/lib/webcomponentsjs](https://github.com/microsoft/sql-server-samples/pull/1561)

### Azure-Samples/foundry-local-model-catalog (2 commit(s), signal 87)

Tags: `human-authored, product:Azure AI, release-language, samples, watchlist`

- [Merge pull request #149 from Azure-Samples/personal/hadasruas/UpdateV…](https://github.com/Azure-Samples/foundry-local-model-catalog/commit/a7948ac9f7ce4144f146452944ede8532e07116d) - `2026-12-11T12:03:14Z` - hadasruas (@hadasruas) - PR: [Update DISCONNECTED_CATALOG.md with new Agentic Retrieval versions](https://github.com/Azure-Samples/foundry-local-model-catalog/pull/149)
- [Update DISCONNECTED_CATALOG.md with new Agentic Retrieval versions](https://github.com/Azure-Samples/foundry-local-model-catalog/commit/b54ed2474ca04ac197747b47bf85aaa825481e5c) - `2026-12-11T11:53:22Z` - Hadas Ruas - PR: [Update DISCONNECTED_CATALOG.md with new Agentic Retrieval versions](https://github.com/Azure-Samples/foundry-local-model-catalog/pull/149)

### MicrosoftDocs/learn (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/657f2656c57411123ee62180f147d6ccb08dc40d) - `2026-12-11T08:16:05Z` - Learn Build Service GitHub App
- [Merge pull request #57121 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/94d61b1c3589a8a78c11ed61b8d8f2faff742294) - `2026-12-11T08:09:15Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure/ALZ-Bicep (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Preserve generated policy IDs through loop-local lint checks (#1187)](https://github.com/Azure/ALZ-Bicep/commit/10994076ccae9d720af893ebf1133ee457dabd57) - `2026-12-12T06:35:56Z` - Andy Jordan (@andyleejordan) - PR: [fix: preserve generated policy IDs through loop-local lint checks](https://github.com/Azure/ALZ-Bicep/pull/1187)

### Azure/azure-cli-extensions (1 commit(s), signal 126)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) - `2026-12-12T05:53:38Z`
- [[Release] Update index.json for extension [azure-iot-ops-2.12.0] (#10…](https://github.com/Azure/azure-cli-extensions/commit/8bdcfb6053cbda36b0b0f18f9c50eafc4ffed6c0) - `2026-12-12T05:52:37Z` - Yue-Du (@Yue-Du) - PR: [[Release] Update index.json for extension [azure-iot-ops-2.12.0]](https://github.com/Azure/azure-cli-extensions/pull/10660)

### Azure-Samples/image-search-aisearch (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Declare inline and fullscreen display modes for MCP apps (#137)](https://github.com/Azure-Samples/image-search-aisearch/commit/6abb2d030d4e78632fb90ba020e505111abc4121) - `2026-12-12T00:20:41Z` - Pamela Fox (@pamelafox) - PR: [Declare inline and fullscreen display modes for MCP apps](https://github.com/Azure-Samples/image-search-aisearch/pull/137)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/890f7cc2cce4d00fc53a5aeab9e03805c2f68052) - `2026-12-11T23:21:47Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-python (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/b4a3bff41094de205f0ca0fd300d415d7ea991d1) - `2026-12-11T23:10:20Z` - azure-sdk (@azure-sdk)

### microsoft/amplifier-module-provider-azure-openai (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Apply GPT-6.3 model policy to explicit Azure deployment mappings (#52)](https://github.com/microsoft/amplifier-module-provider-azure-openai/commit/f645a11dbe436b525dc260f14c9e7a6cbc524dc0) - `2026-12-11T21:52:54Z` - Brian Krabach (@bkrabach) - PR: [Apply GPT-6.3 model policy to explicit Azure deployment mappings](https://github.com/microsoft/amplifier-module-provider-azure-openai/pull/52)

### microsoft/amplifier-module-provider-openai (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Support GPT-6.3 Astra with exact model policy and safe continuation (…](https://github.com/microsoft/amplifier-module-provider-openai/commit/657d3af695dd4870c0638413549bb73c241ff894) - `2026-12-11T21:49:02Z` - Brian Krabach (@bkrabach) - PR: [Support GPT-6.3 Astra with exact model policy and safe continuation](https://github.com/microsoft/amplifier-module-provider-openai/pull/167)

### dotnet/AspNetCore.Docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Recommend Minimal APIs for ASP.NET Core 10.0+ (#38010)](https://github.com/dotnet/AspNetCore.Docs/commit/794256e640105223e1c3bf2667117b825627763a) - `2026-12-11T21:45:27Z` - surya pratap singh (@SkyDevLab) - PR: [Recommend Minimal APIs for ASP.NET Core 10.0+](https://github.com/dotnet/AspNetCore.Docs/pull/38010)

### microsoft/amplifier-app-cli (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Expose native MCP capabilities with shared consent and terminal owner…](https://github.com/microsoft/amplifier-app-cli/commit/a2d98f4358f23bcd5ddcab5e268b2650f173f95d) - `2026-12-11T21:43:36Z` - Brian Krabach (@bkrabach) - PR: [Expose native MCP capabilities with shared consent and terminal ownership](https://github.com/microsoft/amplifier-app-cli/pull/400)

### microsoft/kiota (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, watchlist`

- [fix: clear temporary caches and backups on GitHub logout (#8693)](https://github.com/microsoft/kiota/commit/51057f44066bca238b33608003e70c760fe44ed5) - `2026-12-11T21:18:54Z` - Gavin Barron (@gavinbarron) - PR: [fix: clear temporary caches and backups on GitHub logout](https://github.com/microsoft/kiota/pull/8693)

### OfficeDev/office-scripts-docs-reference (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump minimatch, @typescript-eslint/eslint-plugin, @typescript-eslint/…](https://github.com/OfficeDev/office-scripts-docs-reference/commit/5e933e6cd0b35b94e67809a9bc85237079eee379) - `2026-12-11T21:14:53Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump minimatch, @typescript-eslint/eslint-plugin, @typescript-eslint/parser and eslint in /generate-docs/scripts](https://github.com/OfficeDev/office-scripts-docs-reference/pull/473)

### MicrosoftLearning/mslearn-foundry-toolkit (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, training, watchlist`

- [Include Azure CLI installation steps](https://github.com/MicrosoftLearning/mslearn-foundry-toolkit/commit/39dc0f7d4f6259e5f53062811e6c2316dd698817) - `2026-12-11T21:01:18Z` - Graeme Malcolm (@GraemeMalcolm)

### Azure/awesome-azd (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Add front-page analytics tracking (#1159)](https://github.com/Azure/awesome-azd/commit/2b32365e4d056bd6fed1140b5938f04e0eb723ee) - `2026-12-11T18:55:50Z` - hemarina (@hemarina) - PR: [Add front-page analytics tracking](https://github.com/Azure/awesome-azd/pull/1159)

### Azure-Samples/simple-foundry-hosted-agent-python-aigateway (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Fix gateway monitoring region selection (#43)](https://github.com/Azure-Samples/simple-foundry-hosted-agent-python-aigateway/commit/590f0237598816fd7c03ea757d7dfe676ca00fd2) - `2026-12-11T18:34:11Z` - Paul Yuknewicz (@paulyuk) - PR: [Fix Application Insights and AI Gateway region selection](https://github.com/Azure-Samples/simple-foundry-hosted-agent-python-aigateway/pull/43)

### Azure-Samples/simple-foundry-hosted-agent-dotnet-aigateway (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Fix gateway monitoring region selection (#13)](https://github.com/Azure-Samples/simple-foundry-hosted-agent-dotnet-aigateway/commit/d28ef4f9b5d3df5c6c81905b77c69289eb0d0c47) - `2026-12-11T18:34:11Z` - Paul Yuknewicz (@paulyuk) - PR: [Fix AI Gateway monitoring regions and preserve existing deployments](https://github.com/Azure-Samples/simple-foundry-hosted-agent-dotnet-aigateway/pull/13)

### Azure/LogicAppsUX (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [fix(vscode): align project creation with Codeful Logic App requiremen…](https://github.com/Azure/LogicAppsUX/commit/4f966a35cc7d9040cc165dcf1d56c045ed4a1cff) - `2026-12-11T18:21:10Z` - preetriti1 (@preetriti1) - PR: [fix(vscode): align project creation with Codeful Logic App requirements](https://github.com/Azure/LogicAppsUX/pull/9838)

### dotnet/ml-api-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [CI Update (#181)](https://github.com/dotnet/ml-api-docs/commit/dc75e728cec08f689781b084fcb5fb7399f3653c) - `2026-12-11T17:41:48Z` - Alma Jenks (@v-alje) - PR: [CI Update: https://dev.azure.com/msft-skilling/Content/_workitems/edit/647893](https://github.com/dotnet/ml-api-docs/pull/181)

### microsoft/WindowsAppSDK (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Disable default deployment initialization for incapable AppContainer …](https://github.com/microsoft/WindowsAppSDK/commit/cbf23b3f87444682ca15fa9e9810853bd7d3c1a6) - `2026-12-11T17:25:29Z` - Scott Jones (@Scottj1s) - PR: [Avoid default Deployment Manager initialization in incapable AppContainer apps](https://github.com/microsoft/WindowsAppSDK/pull/7014)

### Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment (1 commit(s), signal 116)

Tags: `human-authored, release, samples, watchlist`

- Release: [v0.4.0](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/releases/tag/v0.4.0) - `2026-12-11T17:11:30Z`
- [Make ACR deployment optional and allow use of existing ACR (#19)](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/commit/7f5c413768388462df76e7d55f37c351285b00f7) - `2026-12-11T17:09:39Z` - Copilot (@Copilot) - PR: [Make ACR deployment optional and allow use of existing ACR](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/pull/19)

### dotnet/dotnet-api-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Document the KillOnParentExit launch thread (#13438)](https://github.com/dotnet/dotnet-api-docs/commit/74f7bc8f3fbca3d01555d9fedf5bdea24e4c5a04) - `2026-12-11T17:03:19Z` - Adam Sitnik (@adamsitnik) - PR: [Document the KillOnParentExit launch thread](https://github.com/dotnet/dotnet-api-docs/pull/13438)

### microsoft/vscode-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [chore: reduce redirects (#10873)](https://github.com/microsoft/vscode-docs/commit/4a7b499a600f8cce47dc8703749005c84cf3d8f6) - `2026-12-11T16:40:12Z` - Raymond Zhao (@rzhao271) - PR: [chore: reduce redirects](https://github.com/microsoft/vscode-docs/pull/10873)

### Azure-Samples/mcp-agent-langchainjs (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [fix: update dependencies and harden the chat and image APIs (#28)](https://github.com/Azure-Samples/mcp-agent-langchainjs/commit/28adf352ee9ae72a9cdbad6635a621df0fcfdc85) - `2026-12-11T16:40:03Z` - Yohan Lasorsa (@sinedied) - PR: [Update dependencies and harden the chat and image APIs](https://github.com/Azure-Samples/mcp-agent-langchainjs/pull/28)

### MicrosoftDocs/edge-developer (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, docs, watchlist`

- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions gro…](https://github.com/MicrosoftDocs/edge-developer/commit/c285dd1b71252e37e25d2e5c0051d92ad63dfe65) - `2026-12-11T13:28:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/MicrosoftDocs/edge-developer/pull/4039)

### Azure-Samples/pizza-mcp-agents (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Require trusted authentication for registration tokens (#187)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/84d73e117c9b98d102536bf7f4a5388cd2b995e9) - `2026-12-11T12:51:19Z` - Yohan Lasorsa (@sinedied) - PR: [Require trusted authentication for registration tokens](https://github.com/Azure-Samples/pizza-mcp-agents/pull/187)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/a1c518ff30e4cfd5bfbe0f290943358ccaf6ae0c) - `2026-12-11T12:51:04Z` - docsreference@microsoft.com - PR: [Auto Publish – main to live - 2026-12-11 23:00 UTC](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6429)

### microsoft/playwright.dev (1 commit(s), signal 0)

Tags: `bot-only, docs`

- [feat(roll): roll to 1.66 Playwright (#2210)](https://github.com/microsoft/playwright.dev/commit/88685424ac5bb9aa63a471a8ece1506bc73e7d5c) - `2026-12-11T10:51:56Z` - microsoft-playwright-automation[bot] (@microsoft-playwright-automation[bot]) - PR: [feat(roll): roll to 1.66 Playwright](https://github.com/microsoft/playwright.dev/pull/2210)

### Azure-Samples/AzureMapsCodeSamples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #215 from andykao1213/users/andrewkao/remove-three…](https://github.com/Azure-Samples/AzureMapsCodeSamples/commit/5af9f775a4acba74159f1d6913323e46a6889fa4) - `2026-12-11T08:24:06Z` - Charlie Chen (@dubiety) - PR: [Remove the Threebox sample](https://github.com/Azure-Samples/AzureMapsCodeSamples/pull/215)

### Azure-Samples/azure-openai-keyless-js (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump actions/setup-node (#17)](https://github.com/Azure-Samples/azure-openai-keyless-js/commit/49e5991cadb8711c81dd25b696ce8095bb76ac7b) - `2026-12-11T08:04:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/Azure-Samples/azure-openai-keyless-js/pull/17)

</details>
