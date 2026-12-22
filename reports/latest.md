# Microsoft Ecosystem Daily Brief - 2026-12-22

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-22 19:57 UTC - Window: 24.2h from 2026-12-21 19:44 UTC to 2026-12-22 19:57 UTC.
> 81 repo(s) moved - 360 commit(s) - 12 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 12 release item(s) were detected during the window.
- Security-related changes appeared in MicrosoftLearning/SC-401T00-Information-Security-Administrator, Azure/certlc, Azure/azure-sdk-for-net.
- Start with human-authored changes in MicrosoftLearning/SC-401T00-Information-Security-Administrator, Azure/certlc, Azure/azure-sdk-for-net, MicrosoftDocs/azure-stack-docs.
- 82 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16790 |
| Repositories after filters | 2441 |
| `pushed_at` candidates | 150 |
| Enrichment candidates | 150 |
| Repositories with movement | 81 |
| Default-branch commits | 360 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 100 | security_fix | human | low | [fix(lab4-ex2): guard unavailable Adaptive Protection integration](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/154) | `2026-12-22T17:33:40Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 100 | security_fix | human | low | [fix(lab2-ex1): replace deprecated minConfidence with ConfidenceLevel](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/162) | `2026-12-22T11:55:48Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 100 | security_fix | human | low | [Update instructions for adaptive policy application](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/163) | `2026-12-22T11:54:00Z` |
| [Azure/certlc](https://github.com/Azure/certlc) | 100 | security_fix | human | low | [Remediate reported security findings](https://github.com/Azure/certlc/pull/3) | `2026-12-22T08:40:34Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | security_fix | human | low | [[VoiceLive] Keep MCP credentials out of OpenTelemetry traces](https://github.com/Azure/azure-sdk-for-net/pull/65825) | `2026-12-22T02:51:40Z` |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 100 | release | human | low | [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618) | `2026-12-22T16:45:20Z` |
| [microsoft/Agent365-Samples](https://github.com/microsoft/Agent365-Samples) | 100 | release | human | low | [nodejs: pin Azure Monitor exporter to last OTel 2.x release across Node samples (fix CI ERESOLVE)](https://github.com/microsoft/Agent365-Samples/pull/368) | `2026-12-22T11:19:36Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 100 | release | human | low | [Update for azd release 1.42.0-beta.1-daily.7209987](https://github.com/Azure/homebrew-azd/commit/fade83aecb86481e48a3bf3be1831377719a8569) | `2026-12-22T10:35:05Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.WorkloadOrchestration_1.1.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.WorkloadOrchestration_1.1.0-beta.1) | `2026-12-22T09:38:50Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | human | low | [[js-sdk-release-tool]format changelog API version strings to use backticks for better readability](https://github.com/Azure/azure-sdk-for-js/pull/41192) | `2026-12-22T09:03:05Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0) | `2026-12-22T07:48:37Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 100 | release | unknown | low | [azd-ext-azure-ai-models_0.0.8-preview](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-models_0.0.8-preview) | `2026-12-22T07:45:09Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | unknown | low | [@azure/arm-datatransfer_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-datatransfer_1.0.0-beta.1) | `2026-12-22T07:41:24Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-mgmt-migratecontainerappsassessments_1.0.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-migratecontainerappsassessments_1.0.0b1) | `2026-12-22T07:07:21Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure.resourcemanager+azure-resourcemanager-datatransfer_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-datatransfer_1.0.0-beta.3) | `2026-12-22T06:42:18Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 75 | 33 | 95 | 12 | 2 | [Remediate reported security findings](https://github.com/Azure/certlc/pull/3); [[VoiceLive] Keep MCP credentials out of OpenTelemetry traces](https://github.com/Azure/azure-sdk-for-net/pull/65825); [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618) |
| Unmapped Activity | 35 | 22 | 50 | 0 | 5 | [fix(lab4-ex2): guard unavailable Adaptive Protection integration](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/154); [fix(lab2-ex1): replace deprecated minConfidence with ConfidenceLevel](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/162); [Update instructions for adaptive policy application](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/163) |
| .NET | 16 | 9 | 25 | 0 | 0 | [Fix scalar ExecuteUpdate setter query precompilation](https://github.com/dotnet/efcore/pull/39307); [Preserve compiler response-file arguments in ProjectData caches](https://github.com/dotnet/roslyn/pull/86947); [Don't translate string.Join/Concat aggregates over non-string elements](https://github.com/dotnet/efcore/pull/40112) |
| Identity | 5 | 2 | 10 | 0 | 0 | [Update release date for Entra private network connector](https://github.com/MicrosoftDocs/entra-docs/commit/4bda51f848a316c288c6715e685c518ac3475fd8); [Update home network support documentation for GA (#15381)](https://github.com/MicrosoftDocs/entra-docs/commit/e56221487dd493f872cfb6acfccc3a0ed5720574); [Merge pull request #15384 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/e8287e624d4b970e42c4cd281183090797db134b) |
| Windows | 2 | 1 | 2 | 0 | 0 | [MSIX Manifest Change Request template](https://github.com/microsoft/WindowsAppSDK/pull/7076); [Reactor templates: float Microsoft.UI.Reactor to the latest prerelease](https://github.com/microsoft/WindowsAppSDK/pull/7079) |
| Microsoft Graph | 1 | 11 | 37 | 0 | 0 | [Update to .NET 11](https://github.com/microsoftgraph/msgraph-snippets-dotnet/pull/251) |
| Microsoft 365 | 1 | 2 | 2 | 0 | 0 | [Announce TeamsJS releases in the channel CONTRIBUTING.md names](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3239) |
| PowerShell | 1 | 1 | 1 | 0 | 0 | [Add SPFx SPA preview documentation baseline](https://github.com/SharePoint/sp-dev-docs/commit/1ca5b6d5b30e9977280affb6ba894f762df80d5b) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | [Security-related change: fix(lab4-ex2): guard unavailable Adaptive Protection integration](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/154) |
| 2 | [Azure/certlc](https://github.com/Azure/certlc) | [Security-related change: Remediate reported security findings](https://github.com/Azure/certlc/pull/3) |
| 3 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Security-related change: [VoiceLive] Keep MCP credentials out of OpenTelemetry traces](https://github.com/Azure/azure-sdk-for-net/pull/65825) |
| 4 | [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | [Release activity: Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618) |
| 5 | [microsoft/Agent365-Samples](https://github.com/microsoft/Agent365-Samples) | [Release activity: nodejs: pin Azure Monitor exporter to last OTel 2.x release across Node samples (fix CI ERESOLVE)](https://github.com/microsoft/Agent365-Samples/pull/368) |
| 6 | [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | [Release activity: Update for azd release 1.42.0-beta.1-daily.7209987](https://github.com/Azure/homebrew-azd/commit/fade83aecb86481e48a3bf3be1831377719a8569) |
| 7 | [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [Release activity: [js-sdk-release-tool]format changelog API version strings to use backticks for better readability](https://github.com/Azure/azure-sdk-for-js/pull/41192) |
| 8 | [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [Release activity: sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0) |

## Noise and Automation

- 82 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: microsoft/GlobalSecureAccess, dotnet/dotnet-api-docs, microsoft/kiota-serialization-text-go, microsoft/kiota-serialization-multipart-go, microsoft/kiota-serialization-json-go.
- Noise mix: Dependency: 55, Docs: 16, SDK: 8, Release: 1, Sample: 1, CI/Infra: 1.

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
| Repos counted | 150 |
| Repos enriched | 81 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 155 | docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, security, watchlist |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 130 | human-authored, product:Azure AI, product:Azure SDK, release, release-language, samples, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 129 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 128 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 127 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 126 | human-authored, release, release-language, samples, watchlist |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 117 | docs, human-authored, product:Azure SDK, release, watchlist |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 110 | docs, human-authored, product:PowerShell, release-language, watchlist |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 107 | human-authored, security, training, watchlist |
| [Azure/certlc](https://github.com/Azure/certlc) | 101 | human-authored, security, training, watchlist |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 98 | docs, human-authored, release-language, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 94 | docs, human-authored, watchlist |
| [dotnet/efcore](https://github.com/dotnet/efcore) | 93 | docs, human-authored, watchlist |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 92 | docs, human-authored, release-language, watchlist |
| [microsoft/WindowsAppSDK](https://github.com/microsoft/WindowsAppSDK) | 87 | docs, human-authored, product:Azure SDK, release-language, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 155 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: agent, release, sdk |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 130 | products: Azure AI, Azure SDK; orgs: Azure; keywords: agent, foundry, release, sdk |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 129 | products: Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 128 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 127 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: sdk |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 126 | keywords: release |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 117 | products: Azure SDK; orgs: Azure; keywords: sdk |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 110 | products: PowerShell; repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs; keywords: powershell |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 107 | orgs: MicrosoftLearning; keywords: deprecat, security |
| [Azure/certlc](https://github.com/Azure/certlc) | 101 | orgs: Azure; keywords: security |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 98 | orgs: MicrosoftDocs; keywords: release |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 94 | orgs: MicrosoftDocs |
| [dotnet/efcore](https://github.com/dotnet/efcore) | 93 | keywords: copilot |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 92 | orgs: MicrosoftDocs; keywords: entra, release |
| [microsoft/WindowsAppSDK](https://github.com/microsoft/WindowsAppSDK) | 87 | products: Azure SDK; keywords: release, sdk |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.WorkloadOrchestration_1.1.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.WorkloadOrchestration_1.1.0-beta.1) | `2026-12-22T09:38:50Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0) | `2026-12-22T07:48:37Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-ai-models_0.0.8-preview](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-models_0.0.8-preview) | `2026-12-22T07:45:09Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-datatransfer_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-datatransfer_1.0.0-beta.1) | `2026-12-22T07:41:24Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-migratecontainerappsassessments_1.0.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-migratecontainerappsassessments_1.0.0b1) | `2026-12-22T07:07:21Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-datatransfer_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-datatransfer_1.0.0-beta.3) | `2026-12-22T06:42:18Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-maps_3.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-maps_3.0.0) | `2026-12-22T06:01:17Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-messaging-webpubsubservice_1.3.1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-messaging-webpubsubservice_1.3.1) | `2026-12-22T05:18:41Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-ai-voicelive_1.3.2](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-voicelive_1.3.2) | `2026-12-22T05:08:15Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-marketplacesaas_1.0.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-marketplacesaas_1.0.0b1) | `2026-12-22T04:07:14Z` |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | [Azure Sandbox v6.5.3](https://github.com/Azure-Samples/azuresandbox/releases/tag/v6.5.3) | `2026-12-22T03:21:31Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-messaging-webpubsub_1.6.3](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-messaging-webpubsub_1.6.3) | `2026-12-22T00:14:28Z` |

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
| docs | 56 |
| samples | 22 |
| training | 3 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| microsoft | 25 |
| MicrosoftDocs | 16 |
| Azure | 15 |
| dotnet | 9 |
| Azure-Samples | 8 |
| microsoftgraph | 3 |
| MicrosoftLearning | 2 |
| OfficeDev | 2 |
| SharePoint | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 155 | docs | 5 | 1 | `2026-12-22T17:10:40Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 130 | samples | 5 | 1 | `2026-12-22T08:54:30Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 129 | docs | 4 | 5 | `2026-12-22T07:15:31Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 128 | docs | 3 | 1 | `2026-12-22T09:03:05Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 127 | docs | 12 | 2 | `2026-12-22T05:36:06Z` |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 126 | samples | 1 | 1 | `2026-12-22T03:20:47Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 117 | docs | 2 | 1 | `2026-12-22T07:15:43Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 110 | docs | 50 | 0 | `2026-12-22T18:10:09Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 107 | training | 7 | 0 | `2026-12-22T17:33:40Z` |
| [Azure/certlc](https://github.com/Azure/certlc) | 101 | training | 1 | 0 | `2026-12-22T08:40:34Z` |
| [MicrosoftDocs/azure-stack-docs](https://github.com/MicrosoftDocs/azure-stack-docs) | 98 | docs | 13 | 0 | `2026-12-22T18:04:49Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 94 | docs | 19 | 0 | `2026-12-22T16:57:09Z` |
| [dotnet/efcore](https://github.com/dotnet/efcore) | 93 | docs | 18 | 0 | `2026-12-22T19:37:41Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 92 | docs | 7 | 0 | `2026-12-22T18:33:33Z` |
| [microsoft/Agent365-Samples](https://github.com/microsoft/Agent365-Samples) | 87 | samples | 2 | 0 | `2026-12-22T11:31:35Z` |
| [microsoft/WindowsAppSDK](https://github.com/microsoft/WindowsAppSDK) | 87 | docs | 2 | 0 | `2026-12-22T10:22:57Z` |
| [OfficeDev/microsoft-teams-library-js](https://github.com/OfficeDev/microsoft-teams-library-js) | 86 | docs | 1 | 0 | `2026-12-22T17:55:18Z` |
| [SharePoint/sp-dev-docs](https://github.com/SharePoint/sp-dev-docs) | 86 | docs | 1 | 0 | `2026-12-22T17:19:41Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 86 | samples | 1 | 0 | `2026-12-22T10:35:05Z` |
| [MicrosoftDocs/azure-docs-sdk-python](https://github.com/MicrosoftDocs/azure-docs-sdk-python) | 83 | docs | 8 | 0 | `2026-12-22T08:50:50Z` |

## Repository Details

### MicrosoftDocs/azure-docs (50 commit(s), signal 110)

Tags: `docs, human-authored, product:PowerShell, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/0995ffe1a38fae2e43b68840bac914e75e8aa129) - `2026-12-22T18:10:09Z` - Learn Build Service GitHub App
- [Merge pull request #323911 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/9258608768553bdd3af850ca7148bc3e61726bfd) - `2026-12-22T18:08:36Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323909 from gurrajatwal/patch-4](https://github.com/MicrosoftDocs/azure-docs/commit/8dbac5935c619c5c0abf58ddb5bf30097c2bc8d7) - `2026-12-22T17:35:50Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update bundled PowerShell and OpenSSL versions](https://github.com/MicrosoftDocs/azure-docs/commit/d8b706834712ddfda8145c06cd01ee38608b4844) - `2026-12-22T17:10:57Z` - Gurraj Atwal (@gurrajatwal)
- [Merge pull request #323797 from torreymicrosoft/torreymicrosoft-terra…](https://github.com/MicrosoftDocs/azure-docs/commit/3b439fcc5ab7f8264b636b2706ed723a77515313) - `2026-12-22T16:36:29Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### dotnet/dotnet-api-docs (25 commit(s), signal 5)

Tags: `bot-only, dependency-noise, docs`

- [Bump System.Management in /snippets/csharp/System.ServiceProcess/Serv…](https://github.com/dotnet/dotnet-api-docs/commit/6522aef11d5b4ff014e08c2c3ec4f99ab54cb75b) - `2026-12-22T18:10:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.Management in /snippets/csharp/System.ServiceProcess/ServiceController/DependentServices](https://github.com/dotnet/dotnet-api-docs/pull/13503)
- [Bump System.Diagnostics.PerformanceCounter across 19 directories (#13…](https://github.com/dotnet/dotnet-api-docs/commit/7b18e9b14aeddbd4c0669b91effaaaf7423fb0d4) - `2026-12-22T17:57:42Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.Diagnostics.PerformanceCounter across 19 directories](https://github.com/dotnet/dotnet-api-docs/pull/13514)
- [Bump System.CodeDom across 61 directories (#13513)](https://github.com/dotnet/dotnet-api-docs/commit/93fec3191f1234d3220bd9609af8f71788278bfa) - `2026-12-22T17:50:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.CodeDom across 61 directories](https://github.com/dotnet/dotnet-api-docs/pull/13513)
- [Bump System.CodeDom in /snippets/csharp/System/Type/Missing (#13512)](https://github.com/dotnet/dotnet-api-docs/commit/c63ee676b2c4e1e5fdc984155a0f1b96d2440626) - `2026-12-22T17:46:04Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.CodeDom in /snippets/csharp/System/Type/Missing](https://github.com/dotnet/dotnet-api-docs/pull/13512)
- [Bump System.Data.OleDb in /snippets/fsharp/VS_Snippets_CLR_System/sys…](https://github.com/dotnet/dotnet-api-docs/commit/e673370c3e83a7c056273eabadbc4ec7147de44f) - `2026-12-22T17:40:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.Data.OleDb in /snippets/fsharp/VS_Snippets_CLR_System/system.DBNull.Class/fs](https://github.com/dotnet/dotnet-api-docs/pull/13510)

### dotnet/runtime (22 commit(s), signal 62)

Tags: `docs, human-authored`

- [JIT: allow arm64 TBX target to alias a table register holding op1 (#1…](https://github.com/dotnet/runtime/commit/74f7a815084cd6ecc00848273f3087eb01407a55) - `2026-12-22T17:15:37Z` - Andy Ayers (@AndyAyersMS) - PR: [JIT: allow arm64 TBX target to alias a table register holding op1](https://github.com/dotnet/runtime/pull/139693)
- [[browser] Trim stack trace attribute lookups and JSExport reflection …](https://github.com/dotnet/runtime/commit/c606ba0a950debc12250cf3e5daf726c2475dc9a) - `2026-12-22T16:02:11Z` - Pavel Savara (@pavelsavara) - PR: [[browser] Trim stack trace attribute lookups and JSExport reflection invoke](https://github.com/dotnet/runtime/pull/139718)
- [[Diagnostics] Make ActivitySource trimmable when disabled (#139552)](https://github.com/dotnet/runtime/commit/880fe759d1834fe32f0ce8e7710c207b6ad0508d) - `2026-12-22T15:54:37Z` - Pavel Savara (@pavelsavara) - PR: [[Diagnostics] Make ActivitySource trimmable when disabled](https://github.com/dotnet/runtime/pull/139552)
- [JIT: Remove multi-register `GT_STORE_LCL_VAR` (#139525)](https://github.com/dotnet/runtime/commit/491c313d61967a86f0cae3a5b9fca1c7b0419ccf) - `2026-12-22T15:10:20Z` - Jakob Botsch Nielsen (@jakobbotsch) - PR: [JIT: Remove multi-register `GT_STORE_LCL_VAR`](https://github.com/dotnet/runtime/pull/139525)
- [Fix debugger transport FIFO races that can hang attach on Unix (#138538)](https://github.com/dotnet/runtime/commit/f5cd3f9ec49397bded471e3e820cf02708fe4df9) - `2026-12-22T14:48:26Z` - Tom McDonald (@tommcdon) - PR: [Fix debugger transport FIFO races that can hang attach on Unix](https://github.com/dotnet/runtime/pull/138538)

### MicrosoftDocs/fabric-docs (19 commit(s), signal 94)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3632 from MicrosoftDocs/main639335554069486480syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/8d92e4cefc615503069365321369daf49e3930fa) - `2026-12-22T16:57:09Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3632)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/8edba3afa5c14cba22c10989065116e5216b74f2) - `2026-12-22T16:56:43Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3632)
- [Merge pull request #17947 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/c1a59b74b4e4333e7219cd27fec0cd05d7eea2db) - `2026-12-22T16:52:52Z` - Bowen Yang (@Albertyang0) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3632)
- [Fabric capacity overview events: align connector docs with the UI (#1…](https://github.com/MicrosoftDocs/fabric-docs/commit/6e2226491859e00144b5d17f5d622e762bc1ad4f) - `2026-12-22T15:29:08Z` - Xu JIANG (@xujxu) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3632)
- [Merge pull request #17197 from Luitwieler/docs-update-dataflows-jelui…](https://github.com/MicrosoftDocs/fabric-docs/commit/1576b9bba7ed173320dc9520ba1ee868a2a57226) - `2026-12-22T14:56:51Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3632)

### dotnet/efcore (18 commit(s), signal 93)

Tags: `docs, human-authored, watchlist`

- [Don't translate string.Join/Concat aggregates over non-string element…](https://github.com/dotnet/efcore/commit/bea39874474371ee82d168acd9aea5d731f7f3f0) - `2026-12-22T19:37:41Z` - Jiri Cincura ↹ (@cincuranet) - PR: [Don't translate string.Join/Concat aggregates over non-string elements](https://github.com/dotnet/efcore/pull/40112)
- [Preserve TPC projection nullability across UNION ALL (#40019)](https://github.com/dotnet/efcore/commit/2abce1990f0dc3972231b7982faa8dcc1a93b857) - `2026-12-22T19:24:27Z` - Jiri Cincura ↹ (@cincuranet) - PR: [Preserve TPC projection nullability across UNION ALL](https://github.com/dotnet/efcore/pull/40019)
- [Simplify Cosmos materialization expressions (#40090)](https://github.com/dotnet/efcore/commit/91cb518a0ba00cc0ca46f72ac72ba91477cecb94) - `2026-12-22T10:46:36Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Simplify Cosmos materialization expressions](https://github.com/dotnet/efcore/pull/40090)
- [Fix scalar ExecuteUpdate setter query precompilation (#39307)](https://github.com/dotnet/efcore/commit/a1a5da43343ba2a3d43384563da6f36d9f2962c0) - `2026-12-22T10:44:30Z` - Copilot (@Copilot) - PR: [Fix scalar ExecuteUpdate setter query precompilation](https://github.com/dotnet/efcore/pull/39307)
- [Avoid repeated nullable scalar subqueries in comparisons (#39788)](https://github.com/dotnet/efcore/commit/ad64775a77100b1f99de994e6ff9a6f00fb5825f) - `2026-12-22T10:40:48Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Avoid repeated nullable scalar subqueries in comparisons](https://github.com/dotnet/efcore/pull/39788)

### microsoft/onnxruntime (17 commit(s), signal 57)

Tags: `human-authored, samples`

- [[WebGPU EP] Support uint8, int8 and bool for Pad (#34784)](https://github.com/microsoft/onnxruntime/commit/2a74148538211feab3ae4e227dc27561082d08f2) - `2026-12-22T17:57:33Z` - Bin Miao (@miaobin) - PR: [[WebGPU EP] Support uint8, int8 and bool for Pad](https://github.com/microsoft/onnxruntime/pull/34784)
- [[WebGPU] Generalize subgroup-matrix Conv2d beyond Intel (#34743)](https://github.com/microsoft/onnxruntime/commit/8c0cf34e2054e4163d2058c3cdeffe7a5c353da3) - `2026-12-22T15:55:02Z` - Julien (@JulienMaille) - PR: [[WebGPU] Generalize subgroup-matrix Conv2d beyond Intel](https://github.com/microsoft/onnxruntime/pull/34743)
- [webgpu: Share DP4A input preparation across decode projections (#34481)](https://github.com/microsoft/onnxruntime/commit/047e5b8a56915ca1a5f3bce3ba0962f16b2117ff) - `2026-12-22T15:25:23Z` - Jiajia Qin (@qjia7) - PR: [webgpu: Share DP4A input preparation across decode projections](https://github.com/microsoft/onnxruntime/pull/34481)
- [webgpu: Accelerate gated-delta LinearAttention prefill (#34740)](https://github.com/microsoft/onnxruntime/commit/5cd076d1b7aca02fc26441c0b5d8e39e7fc4934f) - `2026-12-22T14:17:57Z` - Jiajia Qin (@qjia7) - PR: [webgpu: Accelerate gated-delta LinearAttention prefill](https://github.com/microsoft/onnxruntime/pull/34740)
- [[WebGPU EP] Support bool, int8, uint8, int4 and uint4 for Identity (#…](https://github.com/microsoft/onnxruntime/commit/b7a42a56d4876a3c3f875fe34adcc3b880f92463) - `2026-12-22T11:56:38Z` - Bin Miao (@miaobin) - PR: [[WebGPU EP] Support bool, int8, uint8, int4 and uint4 for Identity](https://github.com/microsoft/onnxruntime/pull/34783)

### MicrosoftDocs/azure-stack-docs (13 commit(s), signal 98)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #4618 from MicrosoftDocs/main639335594718082477syn…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/76d9560a5de8fbdc40caaded8b07a6b353c776fd) - `2026-12-22T18:04:49Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-st…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/0f65b5145e547cb217a7015b21a9d0d0bef1c5a6) - `2026-12-22T18:04:26Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618)
- [Merge pull request #22212 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-stack-docs/commit/43a13e5a08096cc357ec8c496d54ff43b01ab8ab) - `2026-12-22T18:03:05Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618)
- [ALDO 2611 release updates (#22201)](https://github.com/MicrosoftDocs/azure-stack-docs/commit/f395cb8da0f7720a7d1a2361e6ca405431e02823) - `2026-12-22T16:45:20Z` - Manika Dhiman (@ManikaDhiman) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618)
- [Update azure-stack-docs-pr (#22205)](https://github.com/MicrosoftDocs/azure-stack-docs/commit/7499c6b627b40566d04e4037a2bff8cef451af25) - `2026-12-22T15:35:08Z` - bandhand (@bandhand) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4618)

### Azure/azure-sdk-for-java (12 commit(s), signal 127)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [com.azure.resourcemanager+azure-resourcemanager-datatransfer_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-datatransfer_1.0.0-beta.3) - `2026-12-22T06:42:18Z`
- Release: [com.azure+azure-messaging-webpubsub_1.6.3](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-messaging-webpubsub_1.6.3) - `2026-12-22T00:14:28Z`
- [Configurations:  'specification/azuredatatransfer/resource-manager/Mi…](https://github.com/Azure/azure-sdk-for-java/commit/42eb155efac0f9c8d36eedc7357862382b5fb71d) - `2026-12-22T05:36:06Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-resourcemanager-datatransfer]-generated-from-SDK Generation - Java-7209015](https://github.com/Azure/azure-sdk-for-java/pull/51778)
- [[Storage] Session Provider API Update (#51624)](https://github.com/Azure/azure-sdk-for-java/commit/a4e40f2085410aa7c3d0c7dd3b75d39d46c2a1cb) - `2026-12-22T03:37:02Z` - browndav-msft (@browndav-msft) - PR: [[Storage] Session Provider API Update](https://github.com/Azure/azure-sdk-for-java/pull/51624)
- [[AutoPR azure-resourcemanager-marketplace-professionalservice]-genera…](https://github.com/Azure/azure-sdk-for-java/commit/c111e375389847b005a7e6b28465fcfbd84855e6) - `2026-12-22T03:17:40Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-resourcemanager-marketplace-professionalservice]-generated-from-SDK Generation - Java-7139207](https://github.com/Azure/azure-sdk-for-java/pull/51415)
- [[AutoPR azure-resourcemanager-migrate-containerappsassessments]-gener…](https://github.com/Azure/azure-sdk-for-java/commit/5b02e2fd5ace8e423a84decc810c1f7d746698c1) - `2026-12-22T03:16:24Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-resourcemanager-migrate-containerappsassessments]-generated-from-SDK Generation - Java-7087451](https://github.com/Azure/azure-sdk-for-java/pull/51294)
- [Improve Arrow blob listing decoding performance (#51654)](https://github.com/Azure/azure-sdk-for-java/commit/3c59fddc33a6eccdf992b838e0f610f9555c8fad) - `2026-12-21T21:34:37Z` - Alan Zimmer (@alzimmermsft) - PR: [Improve Arrow blob listing decoding performance](https://github.com/Azure/azure-sdk-for-java/pull/51654)

### microsoft/GlobalSecureAccess (10 commit(s), signal 50)

Tags: `docs, human-authored`

- [Merge pull request #55 from microsoft/dependabot/npm_and_yarn/website…](https://github.com/microsoft/GlobalSecureAccess/commit/28a58df5274f2f29095b5e45716b0f1a2081867b) - `2026-12-22T18:44:34Z` - FranckH (@FranckhDev) - PR: [Bump brace-expansion from 1.1.15 to 1.1.21 in /website](https://github.com/microsoft/GlobalSecureAccess/pull/55)
- [Merge pull request #53 from microsoft/dependabot/npm_and_yarn/website…](https://github.com/microsoft/GlobalSecureAccess/commit/63fe3e33f7129cfc1cc28ffafbd2fcadf4696c38) - `2026-12-22T18:44:01Z` - FranckH (@FranckhDev) - PR: [Bump shell-quote from 1.10.0 to 1.12.0 in /website](https://github.com/microsoft/GlobalSecureAccess/pull/53)
- [Merge pull request #50 from microsoft/dependabot/npm_and_yarn/website…](https://github.com/microsoft/GlobalSecureAccess/commit/bc96a25dfec3e90fed898f61f777d7d300f1ac08) - `2026-12-22T18:42:53Z` - FranckH (@FranckhDev) - PR: [Bump js-yaml from 3.14.2 to 3.15.2 in /website](https://github.com/microsoft/GlobalSecureAccess/pull/50)
- [Merge pull request #48 from microsoft/dependabot/npm_and_yarn/website…](https://github.com/microsoft/GlobalSecureAccess/commit/2769fddcd6f3b0172629bafde5c038e9c48b87e4) - `2026-12-22T18:41:35Z` - FranckH (@FranckhDev) - PR: [Bump colord from 2.9.3 to 2.10.0 in /website](https://github.com/microsoft/GlobalSecureAccess/pull/48)
- [Merge pull request #51 from microsoft/dependabot/npm_and_yarn/website…](https://github.com/microsoft/GlobalSecureAccess/commit/4a68bbbec450d54b0bfaa023655cadfdd1fcd5ca) - `2026-12-22T18:35:27Z` - FranckH (@FranckhDev) - PR: [Bump image-size from 2.0.2 to 2.0.4 in /website](https://github.com/microsoft/GlobalSecureAccess/pull/51)

### MicrosoftDocs/azure-docs-sdk-python (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/f9422081a50c412b3c0e6ac4ca562d0b01441ef5) - `2026-12-22T08:50:50Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/7ae11f9906fd243e5099586ac9485d6e5c8ddf3a) - `2026-12-22T07:27:00Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/97a26fef824153a9ea324ccb3a86324c2b8e97d0) - `2026-12-22T06:17:19Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/1a52a196c4cd358ab15d77f9a7dba53d8f3d18ad) - `2026-12-22T05:41:28Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/65c5da96eeb5d2aff99585343c771405fe32d7f2) - `2026-12-22T05:26:26Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/entra-docs (7 commit(s), signal 92)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #15384 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/e8287e624d4b970e42c4cd281183090797db134b) - `2026-12-22T18:33:33Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update home network support documentation for GA (#15381)](https://github.com/MicrosoftDocs/entra-docs/commit/e56221487dd493f872cfb6acfccc3a0ed5720574) - `2026-12-22T15:47:14Z` - Kamran Tabish (@KaTabish)
- [Merge pull request #15373 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/c9fc179039a8e91e66499039dd34b5a6e33f3add) - `2026-12-21T23:32:58Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15372 from Eitan-Shteinberg/docs-editor/reference…](https://github.com/MicrosoftDocs/entra-docs/commit/08f24cf5da1b7f3ffd842977769676b0231ca421) - `2026-12-21T22:43:44Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update release date for Entra private network connector](https://github.com/MicrosoftDocs/entra-docs/commit/4bda51f848a316c288c6715e685c518ac3475fd8) - `2026-12-21T22:38:27Z` - Eitan Shteinberg (@Eitan-Shteinberg)

### MicrosoftLearning/SC-401T00-Information-Security-Administrator (7 commit(s), signal 107)

Tags: `human-authored, security, training, watchlist`

- [Merge pull request #154 from v-absamim/fix/lab4-ex2-adaptive-protecti…](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/f06a16b22c680ce9badc33240c26524d0d245da4) - `2026-12-22T17:33:40Z` - v-absamim (@v-absamim) - PR: [fix(lab4-ex2): guard unavailable Adaptive Protection integration](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/154)
- [Revise steps for Adaptive Protection setup](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/c094ae69f2e2a80d8305b3d4862bc80dd8e06b5c) - `2026-12-22T17:32:04Z` - v-absamim (@v-absamim) - PR: [fix(lab4-ex2): guard unavailable Adaptive Protection integration](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/154)
- [Clarify instructions for Adaptive Protection exercise](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/c9977fd884e9a7d82e26466fecb889fc037804a1) - `2026-12-22T17:27:10Z` - v-absamim (@v-absamim) - PR: [fix(lab4-ex2): guard unavailable Adaptive Protection integration](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/154)
- [Merge pull request #162 from MicrosoftLearning/v-absamim-patch-3](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/f6aea435331eb57dad42a56477883a68709dc5b0) - `2026-12-22T11:55:48Z` - v-absamim (@v-absamim) - PR: [fix(lab2-ex1): replace deprecated minConfidence with ConfidenceLevel](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/162)
- [Merge pull request #163 from MicrosoftLearning/v-absamim-patch-4](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/8b41d26d7dc0a61862042989653e4f7454cddc50) - `2026-12-22T11:54:00Z` - v-absamim (@v-absamim) - PR: [Update instructions for adaptive policy application](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/163)

### dotnet/roslyn (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Preserve compiler response-file arguments in ProjectData caches (#86947)](https://github.com/dotnet/roslyn/commit/22ad92751374016a4b3759cf3491cd4d8353165d) - `2026-12-22T19:40:06Z` - Drew Noakes (@drewnoakes) - PR: [Preserve compiler response-file arguments in ProjectData caches](https://github.com/dotnet/roslyn/pull/86947)
- [Extract method name from a method group rather that require callers t…](https://github.com/dotnet/roslyn/commit/389e43c38891594eee41fbc1df0cd9410d628b06) - `2026-12-22T17:32:56Z` - AlekseyTs (@AlekseyTs) - PR: [Extract method name from a method group rather that require callers to pass it separately](https://github.com/dotnet/roslyn/pull/86922)
- [Stop mutating AnalyzedArguments during binding process (#86899)](https://github.com/dotnet/roslyn/commit/aa7673dbdd2914cfbb50ea1798b6c7c20f563e23) - `2026-12-22T14:42:21Z` - AlekseyTs (@AlekseyTs) - PR: [Stop mutating AnalyzedArguments during binding process](https://github.com/dotnet/roslyn/pull/86899)
- [Split local and Helix test runners (#85859)](https://github.com/dotnet/roslyn/commit/643def479a8ddc4eba93dcff1edecaaca5edc90f) - `2026-12-21T22:22:05Z` - Jared Parsons (@jaredpar) - PR: [Split local and Helix test runners](https://github.com/dotnet/roslyn/pull/85859)
- [Round-trip Unsafe v2 memory safety rules through PDBs (#86890)](https://github.com/dotnet/roslyn/commit/5733ac5362602b4220eceb550ce9fc3d84aa932d) - `2026-12-21T22:13:57Z` - Fred Silberberg (@333fred) - PR: [Round-trip Unsafe v2 memory safety rules through PDBs](https://github.com/dotnet/roslyn/pull/86890)

### MicrosoftDocs/learn (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/6fe1c0bce334b5832e71ac980c7e32af58d03ed7) - `2026-12-22T00:29:03Z` - Learn Build Service GitHub App
- [Merge pull request #57192 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/a140b0ede052dfca23f66f99f4cdb02cfb3b23ed) - `2026-12-22T00:19:55Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [New module scaffolding "Understand visual content with AI-powered Nar…](https://github.com/MicrosoftDocs/learn/commit/a12b007655e8a08785d42740dab8d91479a4feae) - `2026-12-21T23:57:49Z` - Bowen Yang (@Albertyang0)
- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/2613c2580e912ba57d4cebbfd524a0d4fcd592a0) - `2026-12-21T23:28:39Z` - Learn Build Service GitHub App
- [Merge pull request #57190 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/da92e65737c40bc7d93e1056d12efdcc92fbea82) - `2026-12-21T23:18:23Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure/azure-sdk-for-net (5 commit(s), signal 155)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, security, watchlist`

- Release: [Azure.ResourceManager.WorkloadOrchestration_1.1.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.WorkloadOrchestration_1.1.0-beta.1) - `2026-12-22T09:38:50Z`
- [Increment package version after release of Azure.ResourceManager.Work…](https://github.com/Azure/azure-sdk-for-net/commit/f1569bad948829170eeee6f72546f6453e6264e5) - `2026-12-22T17:10:40Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for workloadorchestration releases](https://github.com/Azure/azure-sdk-for-net/pull/65831)
- [[AutoPR Azure.ResourceManager.WorkloadOrchestration]-generated-from-S…](https://github.com/Azure/azure-sdk-for-net/commit/49790d3ee99e4327abe31819607cb6e2b62c3093) - `2026-12-22T08:46:32Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR Azure.ResourceManager.WorkloadOrchestration]-generated-from-SDK Generation - .NET-6839250](https://github.com/Azure/azure-sdk-for-net/pull/63025)
- [[AgentServer] Responses 1.0.0: address GA API review (#65779)](https://github.com/Azure/azure-sdk-for-net/commit/87639eada40125eb0d154a6258e1b00bcad4d400) - `2026-12-22T06:41:13Z` - Shiva S (@Shivakishore14) - PR: [[AgentServer] Responses 1.0.0: address GA API review](https://github.com/Azure/azure-sdk-for-net/pull/65779)
- [[VoiceLive] Keep MCP credentials out of OpenTelemetry traces (#65825)](https://github.com/Azure/azure-sdk-for-net/commit/680b821e030ec9943249b28bd4a36d4687aec551) - `2026-12-22T02:51:40Z` - xitzhang (@xitzhang) - PR: [[VoiceLive] Keep MCP credentials out of OpenTelemetry traces](https://github.com/Azure/azure-sdk-for-net/pull/65825)
- [[Search] Set Azure.Search.Documents 12.2.0-beta.2 release date (#65822)](https://github.com/Azure/azure-sdk-for-net/commit/c050f85c352a64c64b2f7652fe9332dc5dad3844) - `2026-12-21T22:30:34Z` - efrainretana (@efrainretana) - PR: [[Search] Set Azure.Search.Documents 12.2.0-beta.2 release date](https://github.com/Azure/azure-sdk-for-net/pull/65822)

### Azure/dacs (5 commit(s), signal 80)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #255 from Azure/croomes/port-upload-transfer-time](https://github.com/Azure/dacs/commit/d7dc61de4c0965886a84c3127a85be46096551e6) - `2026-12-22T11:57:27Z` - Sung Jun Park (@sunpa93) - PR: [feat(cache-server): measure response transfer time for uploads too](https://github.com/Azure/dacs/pull/255)
- [Merge pull request #254 from Azure/croomes/port-server-latency-metrics](https://github.com/Azure/dacs/commit/4ef7b2a65b14b7926eb8a358edd77d75f24bc815) - `2026-12-21T23:01:41Z` - Simon Croome (@croomes) - PR: [feat(cache-server): server latency metrics](https://github.com/Azure/dacs/pull/254)
- [Merge pull request #253 from Azure/croomes/port-graceful-shutdown](https://github.com/Azure/dacs/commit/c67d4180091750b6364fe80070a9c9335281a88c) - `2026-12-21T23:00:39Z` - Simon Croome (@croomes) - PR: [feat(cache-server): add graceful shutdown for Ethernet CacheServer](https://github.com/Azure/dacs/pull/253)
- [feat(cache-server): measure response transfer time for uploads too](https://github.com/Azure/dacs/commit/1525574a3f698215fc7838d5235713cc1f76f69b) - `2026-12-21T19:50:13Z` - Aditya Bansal (@adityabansal) - PR: [feat(cache-server): measure response transfer time for uploads too](https://github.com/Azure/dacs/pull/255)
- [feat(cache-server): server latency metrics](https://github.com/Azure/dacs/commit/ff0b922d3a2de53c6ec152d39def20b4a8905443) - `2026-12-21T19:50:12Z` - Rituraj Kumar (@rrjkr32) - PR: [feat(cache-server): server latency metrics](https://github.com/Azure/dacs/pull/254)

### Azure/azure-dev (5 commit(s), signal 130)

Tags: `human-authored, product:Azure AI, product:Azure SDK, release, release-language, samples, watchlist`

- Release: [azd-ext-azure-ai-models_0.0.8-preview](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-models_0.0.8-preview) - `2026-12-22T07:45:09Z`
- [feat(foundry): add shared agent cleanup client (#11199)](https://github.com/Azure/azure-dev/commit/835b548462354f7bbb39219ca298db9847671da6) - `2026-12-22T08:54:30Z` - Hui Miao (@huimiu) - PR: [feat(foundry): add shared agent cleanup client](https://github.com/Azure/azure-dev/pull/11199)
- [[azure.ai.models] Registry update for 0.0.8-preview (#11225)](https://github.com/Azure/azure-dev/commit/4d8aab12fe38d26c0b06bb5172a75d64c723ebde) - `2026-12-22T08:33:17Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.models] Registry update for 0.0.8-preview](https://github.com/Azure/azure-dev/pull/11225)
- [chore: add code owner for fine tune and training (#11220)](https://github.com/Azure/azure-dev/commit/dc7490099e5938937ea9505e6f3e069a95d3d08c) - `2026-12-22T06:50:30Z` - FanH (@Siglud) - PR: [chore: add code owner for fine tune and training](https://github.com/Azure/azure-dev/pull/11220)
- [Prepare azure.ai.models 0.0.8-preview release (#11224)](https://github.com/Azure/azure-dev/commit/1b4f347daf47bcd750aa654242dfc695f44593f5) - `2026-12-22T06:09:35Z` - FanH (@Siglud) - PR: [Prepare azure.ai.models 0.0.8-preview release](https://github.com/Azure/azure-dev/pull/11224)
- [[azure.ai.models] Add local managed-compute BYOW validation (#11168)](https://github.com/Azure/azure-dev/commit/0212828daa0bcbdd4c46d27fe620d5f8679568fe) - `2026-12-22T05:27:06Z` - Aabid Hoda (@hodaabid) - PR: [[azure.ai.models] Add local managed-compute BYOW validation](https://github.com/Azure/azure-dev/pull/11168)

### MicrosoftDocs/Advertising (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/67e03510847e32f28c4283ea11beffbc39c729a7) - `2026-12-22T18:31:11Z` - Learn Build Service GitHub App
- [Host location map (#846)](https://github.com/MicrosoftDocs/Advertising/commit/b480f22d54b5e6d9b7960dcafe1226d04aed45b4) - `2026-12-22T18:30:26Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/0b626ef7404fbf20810ac322d5898d3051ed3d96) - `2026-12-22T00:08:14Z` - Learn Build Service GitHub App
- [Updated help docs after new migration workflow 12-21 (#845)](https://github.com/MicrosoftDocs/Advertising/commit/c4744c290fcab7d3fea8443b7cd3d9ade1e4618c) - `2026-12-22T00:07:01Z` - Rick Garitta (@rgaritta)

### Azure/LogicAppsUX (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [fix(iframe-app): validate derived agent URLs and support Standard ori…](https://github.com/Azure/LogicAppsUX/commit/d12957518062935f8a39e64cca7915b4eb228437) - `2026-12-22T16:44:01Z` - Krrish Mittal (@takyyon) - PR: [fix(iframe-app): validate derived agent URLs and support Standard origins](https://github.com/Azure/LogicAppsUX/pull/9872)
- [fix(vscode): Reject codeful package import (#9866)](https://github.com/Azure/LogicAppsUX/commit/d81986b90ed88db0be772d525a7a97dda171c554) - `2026-12-22T15:51:49Z` - Andrew Eldridge (@andrew-eldridge) - PR: [fix(vscode): Reject codeful package import](https://github.com/Azure/LogicAppsUX/pull/9866)
- [fix(vscode): Fix LSP server for multi-codeful project workspace (#9851)](https://github.com/Azure/LogicAppsUX/commit/a15dd6983f08ed1ea0fb8df9def82d404c4d15f3) - `2026-12-22T15:51:06Z` - Andrew Eldridge (@andrew-eldridge) - PR: [fix(vscode): Fix LSP server for multi-codeful project workspace](https://github.com/Azure/LogicAppsUX/pull/9851)
- [fix(ci): bind PR AI validation to approved snapshots (#9868)](https://github.com/Azure/LogicAppsUX/commit/d7179df3cb92a715a0f88c81b5eecfaf8265b958) - `2026-12-22T15:39:06Z` - Krrish Mittal (@takyyon) - PR: [fix(ci): bind PR AI validation to approved snapshots](https://github.com/Azure/LogicAppsUX/pull/9868)

### microsoft/kiota-serialization-text-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #210 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-text-go/commit/0c738fd698a687a3c55238340146587cd121daa2) - `2026-12-22T14:07:58Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-text-go/pull/210)
- [Merge pull request #209 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-serialization-text-go/commit/b790b9c43a0a52c06489f2fc4fb78494817ceb4d) - `2026-12-22T14:07:56Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-text-go/pull/209)
- [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-text-go/commit/220443976561e6a6391f90d654f8cb6615ad6e76) - `2026-12-22T02:42:00Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-text-go/pull/210)
- [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-text-go/commit/3182f19b486d16f23d83d95b9febe053e79bba5e) - `2026-12-22T02:41:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-text-go/pull/209)

### microsoft/kiota-serialization-multipart-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #168 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-multipart-go/commit/f2d55b8a58c59eea5b62cdeda28832e8ffd1af1a) - `2026-12-22T14:07:55Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-multipart-go/pull/168)
- [Merge pull request #167 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-serialization-multipart-go/commit/5d95bbd88fad7e216980251d2affc817514d1945) - `2026-12-22T14:07:53Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-serialization-multipart-go/pull/167)
- [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-multipart-go/commit/52f23a8743dbcbfd6fc7cbc828bc05eaff181cf2) - `2026-12-22T00:42:05Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-multipart-go/pull/168)
- [build(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-serialization-multipart-go/commit/8724fc0a6436ff8453701ed12ba31fdbff4d8991) - `2026-12-22T00:42:00Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-serialization-multipart-go/pull/167)

### microsoft/kiota-serialization-json-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #261 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-json-go/commit/41f1eb6458d5b9f0008ecdba3c947dc70020db6b) - `2026-12-22T14:07:50Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-json-go/pull/261)
- [Merge pull request #260 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-serialization-json-go/commit/6a9c0d32f1ebead9730071142b6b19c3464bb154) - `2026-12-22T14:07:49Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-json-go/pull/260)
- [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-json-go/commit/ab983c7e61d67e8b146a42e3b9d89121cd92dc65) - `2026-12-22T06:41:59Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-json-go/pull/261)
- [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-json-go/commit/4a6581d38d3ef520336e2a4b40684a8002324c88) - `2026-12-22T06:41:51Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-json-go/pull/260)

### microsoft/kiota-serialization-form-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #190 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-serialization-form-go/commit/98e025568a5811bf1d53044e5a1f42967fa8d0b6) - `2026-12-22T14:07:46Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-form-go/pull/190)
- [Merge pull request #189 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-serialization-form-go/commit/fc42f6707ab966de64edaf164e0c04beb0e7f028) - `2026-12-22T14:07:43Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-serialization-form-go/pull/189)
- [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-form-go/commit/8851936d0ea5b14dd9890fcea8b130be1f4ee901) - `2026-12-21T19:52:01Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-serialization-form-go/pull/190)
- [build(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-serialization-form-go/commit/994655916aa8d7da10f15c94aed5c8d492e6aac1) - `2026-12-21T19:51:57Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-serialization-form-go/pull/189)

### microsoft/kiota-ruby (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #257 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-ruby/commit/3aebc11affc043f4e6d47fe1a9bacb50b152173c) - `2026-12-22T14:07:41Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-ruby/pull/257)
- [Merge pull request #256 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-ruby/commit/3155144bba412aa4800846a6d56db1fb59244282) - `2026-12-22T14:07:39Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-ruby/pull/256)
- [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-ruby/commit/b734c6cda8a9eb3e82f55b559b14e1e04f3da6bd) - `2026-12-22T00:02:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-ruby/pull/257)
- [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-ruby/commit/780674532a9fa064eab7f2cc18ac2cf0ba990166) - `2026-12-22T00:02:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-ruby/pull/256)

### microsoft/kiota-java (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #2289 from microsoft/dependabot/github_actions/goo…](https://github.com/microsoft/kiota-java/commit/bc3cb16e8c7e8e013ee37f9ec1dfda39e5f49f0d) - `2026-12-22T14:07:34Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-java/pull/2289)
- [Merge pull request #2288 from microsoft/dependabot/github_actions/cod…](https://github.com/microsoft/kiota-java/commit/feb3dd489ff8c1a16e352e969dca4b793674e64e) - `2026-12-22T14:07:33Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-java/pull/2288)
- [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-java/commit/e7ba03547ae637522870a7a16f39910439a03e5b) - `2026-12-21T22:32:10Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-java/pull/2289)
- [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-java/commit/a3c09b286a1f3b230681c7475f3269fa1d8839da) - `2026-12-21T22:32:05Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-java/pull/2288)

### microsoft/kiota-http-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #340 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-http-go/commit/561dc5628ee5d7af26c42ddd32ea04f48892b3c9) - `2026-12-22T14:07:30Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-http-go/pull/340)
- [Merge pull request #339 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-http-go/commit/cbc10242020b1a0fd9e1f097aa75ca980f02861f) - `2026-12-22T14:07:29Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-http-go/pull/339)
- [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-http-go/commit/2c77ab9ba24e4b3436fc214e2ba3635ba02412ae) - `2026-12-22T09:11:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-http-go/pull/340)
- [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-http-go/commit/fceb8c3aaed30d8abd574a5544afcc9307befb2b) - `2026-12-22T09:11:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-http-go/pull/339)

### microsoft/kiota-abstractions-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #351 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-abstractions-go/commit/e0b93f91305bee461e2d8ae7a62f23c99b154889) - `2026-12-22T14:07:13Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-abstractions-go/pull/351)
- [Merge pull request #350 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-abstractions-go/commit/eefd55e08698e6dae0591810a412b226c07eaa45) - `2026-12-22T14:07:12Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-abstractions-go/pull/350)
- [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-abstractions-go/commit/932d85dd87a6ec2e837d469e60eef31776a0c957) - `2026-12-22T07:31:57Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.3](https://github.com/microsoft/kiota-abstractions-go/pull/351)
- [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-abstractions-go/commit/66c993f467349b8d9dba0034c00b96e6a953b527) - `2026-12-22T07:31:51Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-abstractions-go/pull/350)

### Azure/azure-sdk-for-python (4 commit(s), signal 129)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure-mgmt-migratecontainerappsassessments_1.0.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-migratecontainerappsassessments_1.0.0b1) - `2026-12-22T07:07:21Z`
- Release: [azure-mgmt-maps_3.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-maps_3.0.0) - `2026-12-22T06:01:17Z`
- Release: [azure-messaging-webpubsubservice_1.3.1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-messaging-webpubsubservice_1.3.1) - `2026-12-22T05:18:41Z`
- Release: [azure-ai-voicelive_1.3.2](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-voicelive_1.3.2) - `2026-12-22T05:08:15Z`
- Release: [azure-mgmt-marketplacesaas_1.0.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-marketplacesaas_1.0.0b1) - `2026-12-22T04:07:14Z`
- [[AutoPR azure-mgmt-datatransfer]-generated-from-SDK Generation - Pyth…](https://github.com/Azure/azure-sdk-for-python/commit/e8924c9a16d17c7e2691e0d4546b6815a212ad4a) - `2026-12-22T07:15:31Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-mgmt-datatransfer]-generated-from-SDK Generation - Python-7209408](https://github.com/Azure/azure-sdk-for-python/pull/49867)
- [Add opt-in helper to ignore API versions during playback (#50291)](https://github.com/Azure/azure-sdk-for-python/commit/b5c5f95b47d14d21b393c7d51dd82eb35026671d) - `2026-12-22T06:51:06Z` - Yuchao Yan (@msyyc) - PR: [Add opt-in helper to ignore API versions during playback](https://github.com/Azure/azure-sdk-for-python/pull/50291)
- [[AutoPR azure-mgmt-marketplacesaas]-generated-from-SDK Generation - P…](https://github.com/Azure/azure-sdk-for-python/commit/b662b866a14fdee4bc0637017e74186c977af452) - `2026-12-22T02:52:43Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-mgmt-marketplacesaas]-generated-from-SDK Generation - Python-7139233](https://github.com/Azure/azure-sdk-for-python/pull/50152)
- [[VoiceLive] Filter MCP tool metadata in telemetry (#50502)](https://github.com/Azure/azure-sdk-for-python/commit/8f7cf27e9498fe9d378c3b22796e3b9c72d8f776) - `2026-12-22T02:51:33Z` - xitzhang (@xitzhang) - PR: [[VoiceLive] Filter MCP tool metadata in telemetry](https://github.com/Azure/azure-sdk-for-python/pull/50502)

### MicrosoftDocs/azure-docs-sdk-java (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/cd0ab6ee0da6d0f14ea020d2e8278e1a72a35670) - `2026-12-22T07:07:01Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/d8609e77cb0ee5d2475917826b721d82e73b6dde) - `2026-12-22T01:49:50Z` - docsreference@microsoft.com
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/28bdfdf6adb68ee529531a5b6dee94e0d355889f) - `2026-12-22T00:33:43Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/4e2194ec40072198dac8b38ef6a7e355716e7f76) - `2026-12-21T23:38:43Z` - azure-sdk (@azure-sdk)

### Azure/azure-quickstart-templates (4 commit(s), signal 79)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [remove foundry classic samples in favor of foundry new (#14847)](https://github.com/Azure/azure-quickstart-templates/commit/b2250a243542fa7b61c5510348eb2239ebae849d) - `2026-12-21T22:13:15Z` - Dennis Eikelenboom (@deeikele) - PR: [Remove Foundry classic samples in favor of Foundry new](https://github.com/Azure/azure-quickstart-templates/pull/14847)
- [Add StorageV2 account template with advanced platform metrics support…](https://github.com/Azure/azure-quickstart-templates/commit/443728bf848f4b03c0b11feec96ecf3ae32b839d) - `2026-12-21T21:14:25Z` - Daniel Falkner (@derdanu) - PR: [Add StorageV2 account template with advanced platform metrics support](https://github.com/Azure/azure-quickstart-templates/pull/14925)
- [Remove network profiles from Cloud Shell vnet template (#14926)](https://github.com/Azure/azure-quickstart-templates/commit/6ec2600d82f8e276fcae5a38e985c5df1cbb3979) - `2026-12-21T21:14:18Z` - Eli E. (@codekrafter) - PR: [Remove network profiles from Cloud Shell vnet template](https://github.com/Azure/azure-quickstart-templates/pull/14926)
- [[SharePoint-ADFS] update template (#14929)](https://github.com/Azure/azure-quickstart-templates/commit/e19f8c268016c9b220d20cada5f5cfa99c3b84d3) - `2026-12-21T21:14:10Z` - Yvan Duhamel (@Yvand) - PR: [[SharePoint-ADFS] update template](https://github.com/Azure/azure-quickstart-templates/pull/14929)

### microsoft/copilot-extensibility (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Updated videos](https://github.com/microsoft/copilot-extensibility/commit/97e9305d017264a61da05587a8d6fc99a04cc07e) - `2026-12-22T13:55:27Z` - Paolo Pialorsi (@PaoloPia)
- [Updated events](https://github.com/microsoft/copilot-extensibility/commit/b202b291c5648b6e2ab430105425ef46af9a0107) - `2026-12-22T13:49:48Z` - Paolo Pialorsi (@PaoloPia)
- [Updated content for Holidays Season](https://github.com/microsoft/copilot-extensibility/commit/a0b83ff0063441389fa8542e70faab045430b340) - `2026-12-22T11:38:19Z` - Paolo Pialorsi (@PaoloPia)

### MicrosoftDocs/azure-docs-sdk-dotnet (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/9bcb2e318f8ad91e8a975752bf30f9c2bc3b853f) - `2026-12-22T09:49:03Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/497d0299d02f784b97a5b0f4fbb72eb7a66a1ae2) - `2026-12-22T02:18:46Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/7b46829e5a6615b8be7a223b1edfba2f0751a8ca) - `2026-12-21T23:47:35Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-js (3 commit(s), signal 128)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [@azure/arm-datatransfer_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-datatransfer_1.0.0-beta.1) - `2026-12-22T07:41:24Z`
- [[js-sdk-release-tool]format changelog API version strings to use back…](https://github.com/Azure/azure-sdk-for-js/commit/e280a953df3c08ff06a810cb9d1320421d6604ee) - `2026-12-22T09:03:05Z` - Kyle Zhang (@skywing918) - PR: [[js-sdk-release-tool]format changelog API version strings to use backticks for better readability](https://github.com/Azure/azure-sdk-for-js/pull/41192)
- [[Mgmt Review] Suppress non-critical CCR comments on generated ARM SDK…](https://github.com/Azure/azure-sdk-for-js/commit/9e6bac2e2f7398a9bd1fe2656909e3b8594cd533) - `2026-12-22T08:32:16Z` - Mary Gao (@MaryGao) - PR: [[Mgmt Review] Suppress non-critical CCR comments on generated ARM SDK code](https://github.com/Azure/azure-sdk-for-js/pull/41198)
- [[AutoPR @azure-arm-datatransfer]-generated-from-SDK Generation - JS-7…](https://github.com/Azure/azure-sdk-for-js/commit/aecd0c22f904c571567eb39ca318afa5623d666d) - `2026-12-22T07:11:53Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-datatransfer]-generated-from-SDK Generation - JS-7209023](https://github.com/Azure/azure-sdk-for-js/pull/40683)

### Azure-Samples/pizza-mcp-agents (3 commit(s), signal 18)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump ws from 8.18.3 to 8.23.4 in /src/pizza-data (#197)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/ef33fd1cf3fd0a765bfa2ca27fdcb7be79548723) - `2026-12-22T08:03:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump ws from 8.18.3 to 8.23.4 in /src/pizza-data](https://github.com/Azure-Samples/pizza-mcp-agents/pull/197)
- [chore(deps-dev): bump vite in /src/registration-webapp (#198)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/b1a3148da4661b2a7d9b4404144e5f2bd88e5809) - `2026-12-22T08:03:19Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump vite from 6.4.4 to 6.4.6 in /src/registration-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/198)
- [chore(deps-dev): bump mysql2 from 3.14.3 to 3.27.0 in /src/pizza-api …](https://github.com/Azure-Samples/pizza-mcp-agents/commit/5c8d4e2971752dee2a081d25dd8d010544927e94) - `2026-12-22T08:03:02Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump mysql2 from 3.14.3 to 3.27.0 in /src/pizza-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/199)

### MicrosoftDocs/azure-docs-sdk-node (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/a403bf5e1072e351b4ba33214d80dc694d02c33e) - `2026-12-22T07:47:56Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/76e4148a16327e6b7a5d54a0e1d9633ace1ee9fe) - `2026-12-22T01:41:30Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/be618b71540fd5817ed91303c16da3e37cdd960a) - `2026-12-21T23:04:16Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/SupportArticles-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/e5dcbd10183cab837fcc2cbdf4045ec9b5458f56) - `2026-12-21T22:06:55Z` - Learn Build Service GitHub App
- [Merge pull request #13151 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/b0bbb3bae5a11043bd28b4a0480c68b392a7f9ef) - `2026-12-21T22:04:39Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [PR 13059 TOC fix (#13150)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/be87e9285013df7d5fa34f5a0e369129b6cd58ec) - `2026-12-21T20:30:00Z` - Teresa Appelgate (@v-tappelgate)

### microsoftgraph/msgraph-sample-android (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Azure SDK, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #145 from microsoftgraph/dependabot/gradle/src/app…](https://github.com/microsoftgraph/msgraph-sample-android/commit/afe024971d0c8b70dedea877345616b3563fab98) - `2026-12-22T18:56:39Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump com.microsoft.graph:microsoft-graph from 6.75.0 to 6.76.0 in /src/app](https://github.com/microsoftgraph/msgraph-sample-android/pull/145)
- [Bump com.microsoft.graph:microsoft-graph in /src/app](https://github.com/microsoftgraph/msgraph-sample-android/commit/087600d93eeb9e3822c6fb58866c735e57180e5b) - `2026-12-22T18:52:00Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump com.microsoft.graph:microsoft-graph from 6.75.0 to 6.76.0 in /src/app](https://github.com/microsoftgraph/msgraph-sample-android/pull/145)

### MicrosoftDocs/data-tools (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #991 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/data-tools/commit/a04897bddf86f31aca13ec88fa913ac196d8e71c) - `2026-12-22T18:02:34Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Add Hyperscale migration export guidance (#990)](https://github.com/MicrosoftDocs/data-tools/commit/ed27b057139d90750c0d05cba26e3558f1c7bfe2) - `2026-12-22T17:35:36Z` - Nilabja Ball (@nilabjaball)

### Azure-Samples/azure-video-indexer-samples (2 commit(s), signal 52)

Tags: `human-authored, release-language, samples`

- [Merge pull request #204 from yuvalShmaryahumc/vi-arc-gateway](https://github.com/Azure-Samples/azure-video-indexer-samples/commit/9c064fd8bd47bf1a9dcc7939d5014213795bcb74) - `2026-12-22T15:50:49Z` - chen shoval (@chenshoval) - PR: [Replace NGINX Ingress with a Gateway in the VI on Arc samples](https://github.com/Azure-Samples/azure-video-indexer-samples/pull/204)
- [Set the Gateway mode version to 1.14.7](https://github.com/Azure-Samples/azure-video-indexer-samples/commit/eef321792c9ef0c91997bb1adc46c2f3e283d11b) - `2026-12-22T15:32:31Z` - yuvalShmaryahumc (@yuvalShmaryahumc) - PR: [Replace NGINX Ingress with a Gateway in the VI on Arc samples](https://github.com/Azure-Samples/azure-video-indexer-samples/pull/204)

### microsoft/Agent365-Samples (2 commit(s), signal 87)

Tags: `human-authored, product:Azure AI, release-language, samples, watchlist`

- [Add .NET Copilot Studio sample agent (#289)](https://github.com/microsoft/Agent365-Samples/commit/a975c49035f0335dbd161195148f00de3e5d0b63) - `2026-12-22T11:31:35Z` - Yogeshp-MSFT (@Yogeshp-MSFT) - PR: [Add .NET Copilot Studio sample agent](https://github.com/microsoft/Agent365-Samples/pull/289)
- [nodejs: pin Azure Monitor exporter to last OTel 2.x release across No…](https://github.com/microsoft/Agent365-Samples/commit/dc0ccf3be27203c5c9f6e08282dbcf49fd5e1b8e) - `2026-12-22T11:19:36Z` - Rick Brighenti (@rbrighenti) - PR: [nodejs: pin Azure Monitor exporter to last OTel 2.x release across Node samples (fix CI ERESOLVE)](https://github.com/microsoft/Agent365-Samples/pull/368)

### microsoft/WindowsAppSDK (2 commit(s), signal 87)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [MSIX Manifest Change Request template (#7076)](https://github.com/microsoft/WindowsAppSDK/commit/188f36c9a145c5941c652a67dbca120c42a7a780) - `2026-12-22T10:22:57Z` - Howard Kapustein (@DrusTheAxe) - PR: [MSIX Manifest Change Request template](https://github.com/microsoft/WindowsAppSDK/pull/7076)
- [Reactor templates: float Microsoft.UI.Reactor to the latest prereleas…](https://github.com/microsoft/WindowsAppSDK/commit/ba780fa76ecd00569806a731d7031795cd2a7758) - `2026-12-22T01:21:36Z` - Alexandre Zollinger Chohfi (@azchohfi) - PR: [Reactor templates: float Microsoft.UI.Reactor to the latest prerelease](https://github.com/microsoft/WindowsAppSDK/pull/7079)

### Azure/azure-sdk-for-go (2 commit(s), signal 117)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/datatransfer/armdatatransfer/v0.2.0) - `2026-12-22T07:48:37Z`
- [[AutoPR sdk-resourcemanager/datatransfer/armdatatransfer]-generated-f…](https://github.com/Azure/azure-sdk-for-go/commit/534275c0903d028c52e654a4208bd4b8eadc3b21) - `2026-12-22T07:15:43Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/datatransfer/armdatatransfer]-generated-from-SDK Generation - Go-7209038](https://github.com/Azure/azure-sdk-for-go/pull/27953)
- [Suppress acronym-casing review nits on generated Go example names (#2…](https://github.com/Azure/azure-sdk-for-go/commit/e565b28566172fefd46a45b5d27045a21bbeff4b) - `2026-12-22T05:08:39Z` - Chenjie Shi (@tadelesh) - PR: [Suppress acronym-casing review nits on generated Go example names](https://github.com/Azure/azure-sdk-for-go/pull/28284)

### microsoftgraph/msgraph-snippets-php (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #142 from microsoftgraph/dependabot/composer/monol…](https://github.com/microsoftgraph/msgraph-snippets-php/commit/3aa2788a08f60fdd838b02c198a217c50f4789c0) - `2026-12-22T02:42:43Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump monolog/monolog from 3.13.0 to 3.14.0](https://github.com/microsoftgraph/msgraph-snippets-php/pull/142)
- [Bump monolog/monolog from 3.13.0 to 3.14.0](https://github.com/microsoftgraph/msgraph-snippets-php/commit/6b9d99b94286b7ea710a54172312cdd5e1946227) - `2026-12-22T02:41:59Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump monolog/monolog from 3.13.0 to 3.14.0](https://github.com/microsoftgraph/msgraph-snippets-php/pull/142)

### microsoft/BuildXL (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merged PR 987680: Add an option to opt out of retries](https://github.com/microsoft/BuildXL/commit/11b3906856bd5959c96cb1afa139899d77caf6d5) - `2026-12-22T00:23:56Z` - Serge Mera (@smera)
- [Merged PR 987598: Enable machine CPU throttling in BuildXL PR validat…](https://github.com/microsoft/BuildXL/commit/ec7318a13730fc39bcf611ad4649e39f200f8b4a) - `2026-12-21T23:41:04Z` - Viv Siless (@vsiless)

### microsoft/amplifier-module-provider-anthropic (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [feat: support family glob patterns and track-latest-family metadata (…](https://github.com/microsoft/amplifier-module-provider-anthropic/commit/7de0ae1af121803d30603478c1f141a64b751dfc) - `2026-12-21T23:38:20Z` - Brian Krabach (@bkrabach) - PR: [feat: support family glob patterns and track-latest-family metadata](https://github.com/microsoft/amplifier-module-provider-anthropic/pull/160)
- [feat: add Claude Opus 5.6 and Sonnet 5.6 support with forward-compati…](https://github.com/microsoft/amplifier-module-provider-anthropic/commit/e01d51e98474491cea0455eb8d37ceb57c2d708d) - `2026-12-21T22:52:49Z` - Brian Krabach (@bkrabach) - PR: [feat: add Claude Opus 5.6 and Sonnet 5.6 support with forward-compatible capability discovery](https://github.com/microsoft/amplifier-module-provider-anthropic/pull/159)

### MicrosoftDocs/copilot-connectors (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/copilot-…](https://github.com/MicrosoftDocs/copilot-connectors/commit/c83fc2941b16e4f3a93647ff6c2edde357237f4f) - `2026-12-21T20:17:40Z` - Learn Build Service GitHub App
- [Merge pull request #496 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/copilot-connectors/commit/20f7a48426a0543abe48089598dc06e6bc1d949a) - `2026-12-21T20:17:14Z` - Jason Johnston (@jasonjoh)

### MicrosoftDocs/edge-developer (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Update pngs in "Move users to Edge from IE" (#4045)](https://github.com/MicrosoftDocs/edge-developer/commit/e5ec98f0659decf7ad6a14a53f47b303204ef074) - `2026-12-22T19:00:25Z` - Michael Hoffman (@mikehoffms) - PR: [Update pngs in "Move users to Edge from IE"](https://github.com/MicrosoftDocs/edge-developer/pull/4045)

### OfficeDev/microsoft-teams-library-js (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [Announce TeamsJS releases in the channel CONTRIBUTING.md names (#3239)](https://github.com/OfficeDev/microsoft-teams-library-js/commit/05e646cf32d384a5533631db8ffb004e91ee57fe) - `2026-12-22T17:55:18Z` - Patrick Latter (@palatter) - PR: [Announce TeamsJS releases in the channel CONTRIBUTING.md names](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3239)

### Azure/SAP-automation-samples (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Update HANA 2.0 SPS07 and SPS08 YAML configurations with new HANA Cli…](https://github.com/Azure/SAP-automation-samples/commit/5d05f5f3faf2ac16697f5dfa9520f45014987cba) - `2026-12-22T17:21:26Z` - Kimmo Forss

### SharePoint/sp-dev-docs (1 commit(s), signal 86)

Tags: `docs, human-authored, product:PowerShell, release-language, watchlist`

- [Add SPFx SPA preview documentation baseline](https://github.com/SharePoint/sp-dev-docs/commit/1ca5b6d5b30e9977280affb6ba894f762df80d5b) - `2026-12-22T17:19:41Z` - vesaj

### dotnet/blazor-samples (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Register the BlazorWebAppMovies migrations endpoint only in Developme…](https://github.com/dotnet/blazor-samples/commit/f87aba2acfdc0a19ae08fd453dcc92529f03c898) - `2026-12-22T15:50:52Z` - Milos Kotlar (@kotlarmilos) - PR: [Register the BlazorWebAppMovies migrations endpoint only in Development](https://github.com/dotnet/blazor-samples/pull/704)

### microsoft/kiota-authentication-azure-go (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #269 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-authentication-azure-go/commit/4502a9bdf8d31772c6cb8532c3a97b46e7be2a17) - `2026-12-22T14:07:16Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql-github-actions group with 2 updates](https://github.com/microsoft/kiota-authentication-azure-go/pull/269)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/2ecfe907229ae8c7afa125e85cb4889b19b28ff9) - `2026-12-22T12:52:28Z` - docsreference@microsoft.com

### microsoft/mdatp-devicecontrol (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Merge pull request #64 from dkouzmanovMSFT/gp-updates](https://github.com/microsoft/mdatp-devicecontrol/commit/4a7bc9249e1f80d0d36cb1f125dacda13718d5e0) - `2026-12-22T12:08:40Z` - Josh Bregman (@j0shbregman) - PR: [Change the root node to <PolicyGroups> from <Groups>](https://github.com/microsoft/mdatp-devicecontrol/pull/64)

### microsoft/amplifier-module-provider-openai (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [feat(image): allow gpt-6.3-astra as Responses image generation contro…](https://github.com/microsoft/amplifier-module-provider-openai/commit/6c7ed4efaf132c61ec821faca04826e5efb99196) - `2026-12-22T11:21:54Z` - Brian Krabach (@bkrabach) - PR: [feat(image): allow gpt-6.3-astra as Responses image generation controller](https://github.com/microsoft/amplifier-module-provider-openai/pull/172)

### Azure/homebrew-azd (1 commit(s), signal 86)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.42.0-beta.1-daily.7209987](https://github.com/Azure/homebrew-azd/commit/fade83aecb86481e48a3bf3be1831377719a8569) - `2026-12-22T10:35:05Z` - azure-sdk (@azure-sdk)

### dotnet/msbuild (1 commit(s), signal 0)

Tags: `bot-only, docs`

- [[main] Source code updates from dotnet/dotnet (#15922)](https://github.com/dotnet/msbuild/commit/6fa67873a7975f48c6fc636d8a76f9f810bec5d9) - `2026-12-22T10:20:58Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Source code updates from dotnet/dotnet](https://github.com/dotnet/msbuild/pull/15922)

### dotnet/docs-maui (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump github/gh-aw/actions/setup (#3704)](https://github.com/dotnet/docs-maui/commit/d4ca794d068daad45bdd58d6146505700e6a6348) - `2026-12-22T10:06:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/gh-aw/actions/setup from 1.4.8 to 1.4.10 in the github-actions group](https://github.com/dotnet/docs-maui/pull/3704)

### Azure/certlc (1 commit(s), signal 101)

Tags: `human-authored, security, training, watchlist`

- [Merge pull request #3 from Azure/fabmas-security-remediation](https://github.com/Azure/certlc/commit/528754dd6be978f340984f7e36bc05b1b2f4d9a2) - `2026-12-22T08:40:34Z` - Fabio Masciotra (@fabmas) - PR: [Remediate reported security findings](https://github.com/Azure/certlc/pull/3)

### Azure/alz-bicep-accelerator (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [fix: add the Managed Redis private DNS zone and update ALZ Library (#…](https://github.com/Azure/alz-bicep-accelerator/commit/797959bc94e26ca1b04de28498e33b3a9ade8ee3) - `2026-12-22T08:18:40Z` - Yingjie Chen (@Y1ngJ1eChen) - PR: [fix: provision the Azure Managed Redis private DNS zone and bump ALZ Library to 2026.12.1](https://github.com/Azure/alz-bicep-accelerator/pull/211)

### microsoft/voice-agent (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #187 from uchihaqyf-bot/users/yufangqin/template-a…](https://github.com/microsoft/voice-agent/commit/c239c35c952a4d84b3f0f9ce57154b6efa028166) - `2026-12-22T07:39:29Z` - Yulin Li (@yulin-li) - PR: [Clarify confirmation and handoff behavior in seven voice samples](https://github.com/microsoft/voice-agent/pull/187)

### Azure-Samples/iot-middleware-freertos-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update azure-iot-middleware-freertos to 4a6fe67 (#408)](https://github.com/Azure-Samples/iot-middleware-freertos-samples/commit/4e19eeec351046cc1efe196eb369f120d88e7ac1) - `2026-12-22T07:14:46Z` - Ewerton Scaboro da Silva (@ewertons) - PR: [Update azure-iot-middleware-freertos to 4a6fe67](https://github.com/Azure-Samples/iot-middleware-freertos-samples/pull/408)

### microsoft/dynamics365-customerservice-wem-samples (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Add time-off balance import and incremental request export samples (#10)](https://github.com/microsoft/dynamics365-customerservice-wem-samples/commit/9c3e19072ea1143db044c4954632463eac0682b3) - `2026-12-22T06:19:52Z` - Parth Parikh (@parthparikh-msdocs) - PR: [Add time-off balance import and incremental request export samples](https://github.com/microsoft/dynamics365-customerservice-wem-samples/pull/10)

### microsoft/microsoft-iq-solution-accelerator (1 commit(s), signal 66)

Tags: `human-authored, samples, security`

- [Merge pull request #103 from microsoft/dev](https://github.com/microsoft/microsoft-iq-solution-accelerator/commit/af52db0d24e15b7148700a5fb67a7e46c03fdc86) - `2026-12-22T05:49:59Z` - Prajwal-Microsoft (@Prajwal-Microsoft) - PR: [fix: dependabot vulnerabilities](https://github.com/microsoft/microsoft-iq-solution-accelerator/pull/103)

### Azure/azure-sdk-for-rust (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Cosmos: Hedge cross-partition query pages across regions (#5633)](https://github.com/Azure/azure-sdk-for-rust/commit/da945e06fc9716314091db83eb0c7d1695339b32) - `2026-12-22T04:56:52Z` - Debdatta Kunda (@kundadebdatta) - PR: [Cosmos: Hedge cross-partition query pages across regions](https://github.com/Azure/azure-sdk-for-rust/pull/5633)

### MicrosoftLearning/AZ-1012-Govern-AI-Ready-Infrastructure (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Merge pull request #3 from Rob-Barefoot/december-ai-gateway-lab-fix](https://github.com/MicrosoftLearning/AZ-1012-Govern-AI-Ready-Infrastructure/commit/8e2ef4e5fe1e5b98dd7dd978c20c0468668b0f4c) - `2026-12-22T03:27:11Z` - Rob-Barefoot (@Rob-Barefoot) - PR: [Lab update](https://github.com/MicrosoftLearning/AZ-1012-Govern-AI-Ready-Infrastructure/pull/3)

### Azure-Samples/azuresandbox (1 commit(s), signal 126)

Tags: `human-authored, release, release-language, samples, watchlist`

- Release: [Azure Sandbox v6.5.3](https://github.com/Azure-Samples/azuresandbox/releases/tag/v6.5.3) - `2026-12-22T03:21:31Z`
- [Merge pull request #1169 from Azure-Samples/vnext](https://github.com/Azure-Samples/azuresandbox/commit/7ba0c235354dde283c5c7bd5107aa0a95c54c22d) - `2026-12-22T03:20:47Z` - Roger Doherty (MSFT) (@doherty100) - PR: [Release vnext to main](https://github.com/Azure-Samples/azuresandbox/pull/1169)

### Azure-Samples/azure-search-openai-demo (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Read /content files from the storage of the matching indexed document…](https://github.com/Azure-Samples/azure-search-openai-demo/commit/9e8fe4299478c9d9512028e8483581bc79ab577d) - `2026-12-22T02:36:54Z` - Matt (@mattgotteiner) - PR: [Improve content file resolution for user uploads](https://github.com/Azure-Samples/azure-search-openai-demo/pull/3291)

### dotnet/EntityFramework.Docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Document the outputDir setting in the dotnet ef configuration file (#…](https://github.com/dotnet/EntityFramework.Docs/commit/ad432fe7d0959af1681b593b7a59eb56a9573941) - `2026-12-22T00:53:36Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Document the outputDir setting in the dotnet ef configuration file](https://github.com/dotnet/EntityFramework.Docs/pull/5592)

### Azure/AI-Landing-Zones (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/05ff26de06d6ea23bf2abc87e8bf733f639b6e15) - `2026-12-22T00:29:39Z` - github-actions[bot] (@github-actions[bot])

### dotnet/docs-tools (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump YamlDotNet from 18.1.0 to 18.1.2 (#829)](https://github.com/dotnet/docs-tools/commit/886ef528a884110de9c29e5097afc999b84d4736) - `2026-12-21T23:50:07Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump YamlDotNet from 18.1.0 to 18.1.2](https://github.com/dotnet/docs-tools/pull/829)

### microsoft/playwright.dev (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [chore(deps): bump http-cache-semantics from 4.1.1 to 4.3.0 (#2216)](https://github.com/microsoft/playwright.dev/commit/231957a972576f1bfe0deb527d820f091aa2c0f0) - `2026-12-21T23:23:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump http-cache-semantics from 4.1.1 to 4.3.0](https://github.com/microsoft/playwright.dev/pull/2216)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/e6fb4b17a9b6f9feef5ababda5a9598a830ab4a0) - `2026-12-21T23:17:32Z` - azure-sdk (@azure-sdk)

### OfficeDev/Office-Add-in-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update README to clarify custom functions usage (#1669)](https://github.com/OfficeDev/Office-Add-in-samples/commit/37c85205ce2bf89816ae7278ea789dfd611641dd) - `2026-12-21T23:05:33Z` - Rick Kirkham (@Rick-Kirkham) - PR: [Update README to clarify custom functions usage](https://github.com/OfficeDev/Office-Add-in-samples/pull/1669)

### Azure-Samples/functions-quickstart-java-azd-service-bus (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the Java Service Bus QuickStart (#3)](https://github.com/Azure-Samples/functions-quickstart-java-azd-service-bus/commit/72e00f5452fa1500dc3544981af4978a762e9c3a) - `2026-12-21T22:56:30Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the Java Service Bus QuickStart](https://github.com/Azure-Samples/functions-quickstart-java-azd-service-bus/pull/3)

### Azure-Samples/functions-quickstart-typescript-azd-service-bus (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the TypeScript Service Bus QuickStart (#6)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-service-bus/commit/62419e09debee7ad5eea2ef53420091f121834d5) - `2026-12-21T22:56:17Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the TypeScript Service Bus QuickStart](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-service-bus/pull/6)

### Azure-Samples/functions-quickstart-java-azd-cosmosdb (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the Java Cosmos DB QuickStart (#4)](https://github.com/Azure-Samples/functions-quickstart-java-azd-cosmosdb/commit/8a608aeeeb275ea43c5470646f6022c1b42a0da5) - `2026-12-21T22:56:06Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the Java Cosmos DB QuickStart](https://github.com/Azure-Samples/functions-quickstart-java-azd-cosmosdb/pull/4)

### microsoft/amplifier-app-cli (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix: skip empty thinking blocks and update model help example for Cla…](https://github.com/microsoft/amplifier-app-cli/commit/439b0f9f3c7c83dac459da1e3e5ad43ac2abf492) - `2026-12-21T22:24:47Z` - Brian Krabach (@bkrabach) - PR: [fix: skip empty thinking blocks in renderer and update model help example for Claude 5.6](https://github.com/microsoft/amplifier-app-cli/pull/403)

### microsoft/amplifier-module-hooks-streaming-ui (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix: defer thinking Live overlay until first non-empty delta (#39)](https://github.com/microsoft/amplifier-module-hooks-streaming-ui/commit/9524f2db48b3df4b1e71e403f3e011552996fed5) - `2026-12-21T22:24:37Z` - Brian Krabach (@bkrabach) - PR: [fix: defer thinking Live overlay until first non-empty delta](https://github.com/microsoft/amplifier-module-hooks-streaming-ui/pull/39)

### microsoft/TypeAgent (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [ci: configure Windows signing agents with Azure DevOps variables (#3333)](https://github.com/microsoft/TypeAgent/commit/e9a1f5f0a2254e43d7f4da31ee3b3fef7f5bd9e6) - `2026-12-21T21:47:59Z` - robgruen (@robgruen) - PR: [ci: configure Windows signing agents with Azure DevOps variables](https://github.com/microsoft/TypeAgent/pull/3333)

### microsoftgraph/msgraph-snippets-dotnet (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #251 from microsoftgraph/refresh](https://github.com/microsoftgraph/msgraph-snippets-dotnet/commit/ac32a3b59e7611a87657b1d482725f960891c4dc) - `2026-12-21T19:46:15Z` - Jason Johnston (@jasonjoh) - PR: [Update to .NET 11](https://github.com/microsoftgraph/msgraph-snippets-dotnet/pull/251)

</details>
