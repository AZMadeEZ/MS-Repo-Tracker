# Microsoft Ecosystem Daily Brief - 2026-12-18

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-18 18:13 UTC - Window: 25.7h from 2026-12-17 16:31 UTC to 2026-12-18 18:13 UTC.
> 105 repo(s) moved - 625 commit(s) - 38 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 38 release item(s) were detected during the window.
- Security-related changes appeared in dotnet/android-api-docs, Azure/azure-sdk-for-cpp, Azure/azure-sdk-for-rust.
- Start with human-authored changes in dotnet/android-api-docs, Azure/azure-sdk-for-cpp, Azure/azure-sdk-for-rust, MicrosoftLearning/SC-401T00-Information-Security-Administrator.
- 96 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16810 |
| Repositories after filters | 2466 |
| `pushed_at` candidates | 152 |
| Enrichment candidates | 152 |
| Repositories with movement | 105 |
| Default-branch commits | 625 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 100 | security_fix | human | low | [Fix documentation claims in Android.Nfc, Animation, Print, Credentials, Gestures and Accounts methods (part 1 of 1)](https://github.com/dotnet/android-api-docs/pull/2169) | `2026-12-17T23:07:09Z` |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 100 | security_fix | human | low | [Fix documentation claims in Android.Locations, Android.Security and Android.Speech methods](https://github.com/dotnet/android-api-docs/pull/2168) | `2026-12-17T22:31:37Z` |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 100 | security_fix | human | low | [Honor AZURE_CLIENT_ID in DefaultAzureCredential managed identity](https://github.com/Azure/azure-sdk-for-cpp/pull/7520) | `2026-12-17T20:53:11Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 100 | security_fix | human | low | [fix(eventhubs): retry unchanged token refresh for JWT credentials](https://github.com/Azure/azure-sdk-for-rust/pull/5818) | `2026-12-17T20:21:26Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 100 | security_fix | human | low | [Change 'ID' to 'Name' in keyword dictionary instructions](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/160) | `2026-12-17T17:32:58Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 100 | release | unknown | low | [azure_messaging_eventhubs@0.17.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_messaging_eventhubs%400.17.1) | `2026-12-18T18:03:07Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | human | low | [Prepare for projects release](https://github.com/Azure/azure-sdk-for-net/pull/65767) | `2026-12-18T18:02:13Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 100 | release | unknown | low | [Release v5.1033.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1033.0) | `2026-12-18T17:25:46Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 100 | release | human | low | [Document release preparation and publication](https://github.com/Azure/AI-Landing-Zones/pull/193) | `2026-12-18T12:01:11Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.4](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.4) | `2026-12-18T09:58:50Z` |
| [dotnet/dotnet-api-docs](https://github.com/dotnet/dotnet-api-docs) | 100 | release | human | low | [Document DbTransaction savepoint release behavior](https://github.com/dotnet/dotnet-api-docs/pull/13461) | `2026-12-18T07:58:27Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/costmanagement/armcostmanagement/v3.1.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/costmanagement/armcostmanagement/v3.1.0) | `2026-12-18T07:42:20Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-mgmt-deviceregistry_2.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-deviceregistry_2.0.0) | `2026-12-18T07:40:15Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-mgmt-web_11.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-web_11.1.0) | `2026-12-18T07:39:20Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/iotoperations/armiotoperations/v1.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/iotoperations/armiotoperations/v1.3.0) | `2026-12-18T07:35:45Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 119 | 43 | 159 | 36 | 2 | [Honor AZURE_CLIENT_ID in DefaultAzureCredential managed identity](https://github.com/Azure/azure-sdk-for-cpp/pull/7520); [fix(eventhubs): retry unchanged token refresh for JWT credentials](https://github.com/Azure/azure-sdk-for-rust/pull/5818); [azure_messaging_eventhubs@0.17.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_messaging_eventhubs%400.17.1) |
| Unmapped Activity | 68 | 23 | 74 | 1 | 3 | [Change 'ID' to 'Name' in keyword dictionary instructions](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/160); [Merged PR 986755: Publish experimental rolling packages when release …](https://github.com/microsoft/BuildXL/commit/c923099c61b080ea6d551f8d551b52a6eb587b00); [Add azure-waf-content-automation to CLA bot exceptions](https://github.com/MicrosoftDocs/.github/pull/85) |
| .NET | 19 | 14 | 36 | 0 | 2 | [Fix documentation claims in Android.Nfc, Animation, Print, Credentials, Gestures and Accounts methods (part 1 of 1)](https://github.com/dotnet/android-api-docs/pull/2169); [Fix documentation claims in Android.Locations, Android.Security and Android.Speech methods](https://github.com/dotnet/android-api-docs/pull/2168); [Document DbTransaction savepoint release behavior](https://github.com/dotnet/dotnet-api-docs/pull/13461) |
| Windows | 10 | 4 | 11 | 0 | 0 | [Enable matching LKG CRT and fail on fallback for every Foundation architecture](https://github.com/microsoft/WindowsAppSDK/pull/7057); [Improve accessibility in conflict-free scan articles (#3349)](https://github.com/MicrosoftDocs/windows-driver-docs/commit/286f2612b1d0bffb7afd722a7150fe668d9a76fb); [Ensure WinUI Item Templates are displayed in the WinUI category](https://github.com/microsoft/WindowsAppSDK/pull/7071) |
| Microsoft 365 | 8 | 8 | 15 | 0 | 0 | [Allow rerunning the SDF Lockbox job and turn off debug logging in the SDF release](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3244); [feat: add user_access_token validation](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator/pull/550); [Add document understanding capabilities to SharePoint Tools for Work …](https://github.com/MicrosoftDocs/m365copilot-docs/commit/25a340ab1c61c08de336e67f316862e2a8f8830c) |
| Identity | 8 | 4 | 10 | 0 | 0 | [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/c04024e5f233b74fa6c8516a0ab56e24581e1bab); [Updating the Uber to WIF method (#15257)](https://github.com/MicrosoftDocs/entra-docs/commit/0e4349688c40c89862137d3e6a6dfa892eff588a); [Update Denmark local functionality documentation (#5346)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/cc56353518a12ccd983d4c049f7df31c380dd7c7) |
| PowerShell | 8 | 6 | 8 | 0 | 0 | [Add experimental C++/WinRT VideoScaler D3D11 reference sample](https://github.com/microsoft/WindowsAppSDK-Samples/pull/691); [Add experimental C# VideoScaler reference sample](https://github.com/microsoft/WindowsAppSDK-Samples/pull/690); [Archive legacy TOC guidance and restore root API navigation](https://github.com/SharePoint/sp-dev-docs/commit/efe7205b7c9e691bab849d99645edf40528bd989) |
| Microsoft Graph | 4 | 4 | 8 | 1 | 0 | [v1.40.0-preview.202612170001](https://github.com/microsoft/kiota/releases/tag/v1.40.0-preview.202612170001); [Add Graph PowerShell version requirement notice](https://github.com/MicrosoftDocs/microsoftgraph-docs-powershell/pull/2563); [Refine plugin manifest file reference validation](https://github.com/microsoft/kiota/pull/8774) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | [Security-related change: Fix documentation claims in Android.Nfc, Animation, Print, Credentials, Gestures and Accounts methods (part 1 of 1)](https://github.com/dotnet/android-api-docs/pull/2169) |
| 2 | [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | [Security-related change: Honor AZURE_CLIENT_ID in DefaultAzureCredential managed identity](https://github.com/Azure/azure-sdk-for-cpp/pull/7520) |
| 3 | [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [Security-related change: fix(eventhubs): retry unchanged token refresh for JWT credentials](https://github.com/Azure/azure-sdk-for-rust/pull/5818) |
| 4 | [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | [Security-related change: Change 'ID' to 'Name' in keyword dictionary instructions](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/160) |
| 5 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Release activity: Prepare for projects release](https://github.com/Azure/azure-sdk-for-net/pull/65767) |
| 6 | [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release activity: Release v5.1033.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1033.0) |
| 7 | [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | [Release activity: Document release preparation and publication](https://github.com/Azure/AI-Landing-Zones/pull/193) |
| 8 | [dotnet/dotnet-api-docs](https://github.com/dotnet/dotnet-api-docs) | [Release activity: Document DbTransaction savepoint release behavior](https://github.com/dotnet/dotnet-api-docs/pull/13461) |

## Noise and Automation

- 96 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure/azure-sdk-for-js, Azure/azure-sdk-for-go, MicrosoftDocs/azure-docs, Azure/azure-sdk-for-net, Azure/AI-Landing-Zones.
- Noise mix: Dependency: 37, Docs: 31, SDK: 15, CI/Infra: 6, Release: 3, Fix: 2, Sample: 2.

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
| Repos counted | 152 |
| Repos enriched | 105 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 146 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 142 | docs, human-authored, product:Azure SDK, release, security, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 140 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 133 | docs, human-authored, release, release-language, watchlist |
| [Azure/iot-operations-sdks](https://github.com/Azure/iot-operations-sdks) | 127 | docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, release-language, watchlist |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 119 | docs, human-authored, release, watchlist |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 118 | docs, human-authored, security, watchlist |
| [microsoft/kiota](https://github.com/microsoft/kiota) | 117 | docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, watchlist |
| [Azure/azure-relay-node](https://github.com/Azure/azure-relay-node) | 117 | docs, human-authored, release, watchlist |
| [OfficeDev/microsoft-teams-library-js](https://github.com/OfficeDev/microsoft-teams-library-js) | 112 | docs, human-authored, release-language, security, watchlist |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 103 | human-authored, security, training, watchlist |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 102 | docs, human-authored, product:Azure SDK, security, watchlist |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 100 | docs, human-authored, product:Azure SDK, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs, human-authored, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 146 | products: Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 142 | products: Azure SDK; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 140 | products: Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: sdk |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 133 | orgs: Azure; keywords: release |
| [Azure/iot-operations-sdks](https://github.com/Azure/iot-operations-sdks) | 127 | products: Microsoft Graph, Azure SDK; orgs: Azure; keywords: graph, sdk |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 119 | orgs: Azure |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 118 | keywords: security |
| [microsoft/kiota](https://github.com/microsoft/kiota) | 117 | products: Microsoft Graph, Azure SDK; repos: microsoft/kiota; keywords: graph, kiota, sdk |
| [Azure/azure-relay-node](https://github.com/Azure/azure-relay-node) | 117 | orgs: Azure |
| [OfficeDev/microsoft-teams-library-js](https://github.com/OfficeDev/microsoft-teams-library-js) | 112 | keywords: release, security |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 103 | orgs: MicrosoftLearning; keywords: security |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 102 | products: Azure SDK; orgs: Azure; keywords: sdk |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 100 | products: Azure SDK; keywords: sdk |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | orgs: MicrosoftDocs |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_messaging_eventhubs@0.17.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_messaging_eventhubs%400.17.1) | `2026-12-18T18:03:07Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release v5.1033.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1033.0) | `2026-12-18T17:25:46Z` |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | [v1.13.17](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.17) | `2026-12-18T15:51:01Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.4](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.4) | `2026-12-18T09:58:50Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Microsoft.Azure.WebPubSub.AspNetCore_1.6.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebPubSub.AspNetCore_1.6.1) | `2026-12-18T09:58:25Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/costmanagement/armcostmanagement/v3.1.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/costmanagement/armcostmanagement/v3.1.0) | `2026-12-18T07:42:20Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-deviceregistry_2.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-deviceregistry_2.0.0) | `2026-12-18T07:40:15Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.Messaging.WebPubSub_1.7.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Messaging.WebPubSub_1.7.1) | `2026-12-18T07:39:32Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-web_11.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-web_11.1.0) | `2026-12-18T07:39:20Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/iotoperations/armiotoperations/v1.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/iotoperations/armiotoperations/v1.3.0) | `2026-12-18T07:35:45Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/appservice/armappservice/v6.1.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/appservice/armappservice/v6.1.0) | `2026-12-18T06:44:05Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/deviceregistry/armdeviceregistry/v3.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/deviceregistry/armdeviceregistry/v3.0.0) | `2026-12-18T06:43:59Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-costmanagement_1.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-costmanagement_1.1.0) | `2026-12-18T06:41:40Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-appservice_19.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-appservice_19.1.0) | `2026-12-18T06:41:25Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-iotoperations_3.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-iotoperations_3.0.0) | `2026-12-18T06:40:43Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-quota_2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-quota_2.1.0-beta.1) | `2026-12-18T06:14:21Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/quota/armquota/v2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/quota/armquota/v2.1.0-beta.1) | `2026-12-18T06:13:50Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-workloadorchestration_1.0.0b2](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-workloadorchestration_1.0.0b2) | `2026-12-18T06:12:43Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-frontdoor_2.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-frontdoor_2.1.0) | `2026-12-18T04:16:19Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-iotoperations_1.3.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-iotoperations_1.3.0) | `2026-12-18T03:43:37Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.AIGateway_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.AIGateway_1.0.0-beta.1) | `2026-12-18T03:33:14Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.EventGrid_1.2.0-beta.4](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.EventGrid_1.2.0-beta.4) | `2026-12-18T03:30:28Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/web-pubsub_1.2.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/web-pubsub_1.2.1) | `2026-12-18T02:13:41Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [sovereign 1.0.0b1](https://github.com/Azure/azure-cli-extensions/releases/tag/sovereign-1.0.0b1) | `2026-12-18T01:17:23Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [ssh 2.0.10](https://github.com/Azure/azure-cli-extensions/releases/tag/ssh-2.0.10) | `2026-12-18T00:47:32Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 1 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 7 |
| removed_repos | 0 |

## Recently Created Repositories

| Repository | Category | Created |
| --- | --- | --- |
| [MicrosoftLearning/mslearn-quantum](https://github.com/MicrosoftLearning/mslearn-quantum) | training | `2026-12-17T19:10:47Z` |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 70 |
| samples | 27 |
| training | 8 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 31 |
| Azure | 20 |
| microsoft | 17 |
| dotnet | 13 |
| Azure-Samples | 12 |
| MicrosoftLearning | 6 |
| OfficeDev | 4 |
| SharePoint | 1 |
| microsoftgraph | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 146 | docs | 21 | 5 | `2026-12-18T18:02:13Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 142 | docs | 2 | 1 | `2026-12-17T20:55:56Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 140 | docs | 15 | 5 | `2026-12-18T15:18:15Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 133 | docs | 8 | 5 | `2026-12-18T06:14:27Z` |
| [Azure/iot-operations-sdks](https://github.com/Azure/iot-operations-sdks) | 127 | docs | 2 | 2 | `2026-12-18T16:39:26Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 119 | docs | 4 | 2 | `2026-12-18T17:24:04Z` |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 118 | docs | 18 | 0 | `2026-12-18T16:33:22Z` |
| [microsoft/kiota](https://github.com/microsoft/kiota) | 117 | docs | 2 | 1 | `2026-12-17T19:33:21Z` |
| [Azure/azure-relay-node](https://github.com/Azure/azure-relay-node) | 117 | docs | 2 | 1 | `2026-12-17T18:32:38Z` |
| [OfficeDev/microsoft-teams-library-js](https://github.com/OfficeDev/microsoft-teams-library-js) | 112 | docs | 2 | 0 | `2026-12-18T00:09:33Z` |
| [MicrosoftLearning/SC-401T00-Information-Security-Administrator](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator) | 103 | training | 3 | 0 | `2026-12-17T17:32:58Z` |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 102 | docs | 2 | 0 | `2026-12-17T20:53:11Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs | 106 | 0 | `2026-12-18T18:08:58Z` |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 100 | docs | 33 | 0 | `2026-12-18T18:06:24Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | docs | 27 | 0 | `2026-12-18T18:07:32Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 99 | docs | 24 | 0 | `2026-12-18T13:33:41Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 97 | docs | 12 | 0 | `2026-12-18T15:22:38Z` |
| [dotnet/docs](https://github.com/dotnet/docs) | 95 | docs | 10 | 0 | `2026-12-18T15:42:19Z` |
| [MicrosoftDocs/SupportArticles-docs](https://github.com/MicrosoftDocs/SupportArticles-docs) | 92 | docs | 17 | 0 | `2026-12-18T18:07:14Z` |
| [MicrosoftDocs/learn](https://github.com/MicrosoftDocs/learn) | 92 | docs | 17 | 0 | `2026-12-18T17:29:30Z` |

## Repository Details

### MicrosoftDocs/azure-docs (106 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/30ae6254509b160b8a774193f2a04ba3a9dd9587) - `2026-12-18T18:08:58Z` - Learn Build Service GitHub App
- [Merge pull request #323839 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/3ea28371717c594bd9a548dfd92cdb32d70f4570) - `2026-12-18T18:07:35Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Confirm merge from repo_sync_working_branch to main to sync with http…](https://github.com/MicrosoftDocs/azure-docs/commit/edfaabccc5282c6ec1155c9c5b56f7ee69c82648) - `2026-12-18T17:48:39Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323823 from CLodwigDocs/docs-editor/transfer-subs…](https://github.com/MicrosoftDocs/azure-docs/commit/946d34770350d6851485dbb7e65ede4433a76a72) - `2026-12-18T17:47:03Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #323722 from msmbaldwin/sci-tls-terminology](https://github.com/MicrosoftDocs/azure-docs/commit/f1b09971200970d3c78e3da64d68ce475436bb3e) - `2026-12-18T16:48:48Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### dotnet/runtime (33 commit(s), signal 65)

Tags: `docs, human-authored`

- [Fix missing library Helix queues on non-PR builds (#138212)](https://github.com/dotnet/runtime/commit/7c007299b77a230a3e071e9cb2cb9974f3bd52a2) - `2026-12-18T18:10:00Z` - Alexander Köplinger (@akoeplinger) - PR: [Fix missing library Helix queues on non-PR builds](https://github.com/dotnet/runtime/pull/138212)
- [Report Unix file close errors (#138597)](https://github.com/dotnet/runtime/commit/f14dab9c978c723dbf7fa3c55708b8ce800dc3e5) - `2026-12-18T17:08:10Z` - Jan Kotas (@jkotas) - PR: [Report Unix file close errors](https://github.com/dotnet/runtime/pull/138597)
- [Clean up WebAssembly relink targets (#139531)](https://github.com/dotnet/runtime/commit/a8f588a4a559f446820db4b870dfea9d0acbd3f7) - `2026-12-18T15:22:04Z` - Jeremy Koritzinsky (@jkoritzinsky) - PR: [Clean up WebAssembly relink targets](https://github.com/dotnet/runtime/pull/139531)
- [Fix missed CancellationToken cancellation in ManualResetEventSlim.Wai…](https://github.com/dotnet/runtime/commit/f35965a0fa8927d0e9c25cdc3bed74e80788e2c3) - `2026-12-18T14:44:41Z` - Rohit Kumar Chandoliya (@rohitkrchandoliya) - PR: [Fix missed CancellationToken cancellation in ManualResetEventSlim.Wait](https://github.com/dotnet/runtime/pull/139033)
- [[browser] Fix Console.Clear on CoreCLR (#139514)](https://github.com/dotnet/runtime/commit/1b57f6049f559c7ab319ddeed7099d85cf3275be) - `2026-12-18T13:58:40Z` - Pavel Savara (@pavelsavara) - PR: [[browser] Fix Console.Clear on CoreCLR](https://github.com/dotnet/runtime/pull/139514)

### dotnet/roslyn (33 commit(s), signal 100)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Remove timeout from GenericInheritanceCascade_VisualBasic (#86895)](https://github.com/dotnet/roslyn/commit/67152896d70c3fde45402e52e8c5efec66e1cdbf) - `2026-12-18T18:06:24Z` - Jared Parsons (@jaredpar) - PR: [Remove timeout from GenericInheritanceCascade_VisualBasic](https://github.com/dotnet/roslyn/pull/86895)
- [Update BCL dependencies to 10.0.16 (#86884)](https://github.com/dotnet/roslyn/commit/3d6fc62ed7cc302c08ea2446c039b61cce2fa72c) - `2026-12-18T18:04:03Z` - David Barbet (@dibarbet) - PR: [Update BCL dependencies to 10.0.16](https://github.com/dotnet/roslyn/pull/86884)
- [Delete Rope test (#86903)](https://github.com/dotnet/roslyn/commit/bc106bb6e026ddfe42db8728389a12f14e0abc39) - `2026-12-18T17:26:28Z` - Jason Malinowski (@jasonmalinowski) - PR: [Delete Rope test](https://github.com/dotnet/roslyn/pull/86903)
- [Handle actual invocations used by foreach and spreads in ref safety a…](https://github.com/dotnet/roslyn/commit/1e7cb632085072e38ac6843eb901a0761fab1377) - `2026-12-18T09:09:49Z` - Jan Jones (@jjonescz) - PR: [Handle actual invocations used by foreach and spreads in ref safety analysis](https://github.com/dotnet/roslyn/pull/86849)
- [[main] Update dependencies from dotnet/arcade (#86905)](https://github.com/dotnet/roslyn/commit/567f4b123d50d8840bb624ff4f6d9b8eeac5ace5) - `2026-12-18T03:36:03Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/roslyn/pull/86905)

### MicrosoftDocs/fabric-docs (27 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3619 from MicrosoftDocs/main639332140353367537syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/eed8c5f33021ec7e451e9382daea92ac92f0569f) - `2026-12-18T18:07:32Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3619)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/f4cec747ae9c7b43ebeb298b209672ce399963ed) - `2026-12-18T18:07:12Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3619)
- [Merge pull request #17910 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/8bec37acf0666ef996659b07fb3219eb82f3f41a) - `2026-12-18T18:03:28Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3619)
- [Daspritha/business events wsm logs (#17904)](https://github.com/MicrosoftDocs/fabric-docs/commit/3ab827f8ab61737199e312c656960d27994e9cb5) - `2026-12-18T16:58:31Z` - Pritha Das (@prithads) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3619)
- [Update Solace PubSub+ source connector settings (#17906)](https://github.com/MicrosoftDocs/fabric-docs/commit/128bcacfccc27bc8853cc504e75b9ee585e4d859) - `2026-12-18T15:53:34Z` - Xu JIANG (@xujxu) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3619)

### MicrosoftDocs/entra-docs (24 commit(s), signal 99)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15352 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/801d93df79bccda20b76abbbdc3a16114214e2d3) - `2026-12-18T13:33:41Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Updating the Uber to WIF method (#15257)](https://github.com/MicrosoftDocs/entra-docs/commit/0e4349688c40c89862137d3e6a6dfa892eff588a) - `2026-12-18T09:34:38Z` - Hamsika-45 (@Hamsika-45)
- [Merge pull request #15351 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/b6ecb092f88cbd257def9096e6aea2e354bbc593) - `2026-12-18T08:33:43Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Document app management policy audit mode and redirect URI restrictio…](https://github.com/MicrosoftDocs/entra-docs/commit/0976a778aa40df1eec44cea2fa2056269f2ea9c4) - `2026-12-18T03:55:31Z` - aricrowe57 (@aricrowe57)
- [Merge pull request #15348 from will-bartlett/docs/retire-legacy-acr-g…](https://github.com/MicrosoftDocs/entra-docs/commit/e45c195d1939238b26f039d8c17cf8494773db78) - `2026-12-18T02:11:11Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### Azure/azure-sdk-for-net (21 commit(s), signal 146)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.4](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSub_1.10.4) - `2026-12-18T09:58:50Z`
- Release: [Microsoft.Azure.WebPubSub.AspNetCore_1.6.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebPubSub.AspNetCore_1.6.1) - `2026-12-18T09:58:25Z`
- Release: [Azure.Messaging.WebPubSub_1.7.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Messaging.WebPubSub_1.7.1) - `2026-12-18T07:39:32Z`
- Release: [Azure.ResourceManager.AIGateway_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.AIGateway_1.0.0-beta.1) - `2026-12-18T03:33:14Z`
- Release: [Azure.ResourceManager.EventGrid_1.2.0-beta.4](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.EventGrid_1.2.0-beta.4) - `2026-12-18T03:30:28Z`
- [Prepare for projects release (#65767)](https://github.com/Azure/azure-sdk-for-net/commit/89e02f9d999b71c59572b7802e067672144055ed) - `2026-12-18T18:02:13Z` - Nikolay Rovinskiy (@nick863) - PR: [Prepare for projects release](https://github.com/Azure/azure-sdk-for-net/pull/65767)
- [Increment package version after release of Azure.ResourceManager.Even…](https://github.com/Azure/azure-sdk-for-net/commit/cd11c528a89ad16672ac5d7d3db56f31e5edea91) - `2026-12-18T17:21:45Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for eventgrid releases](https://github.com/Azure/azure-sdk-for-net/pull/65775)
- [Increment package version after release of Azure.ResourceManager.AIGa…](https://github.com/Azure/azure-sdk-for-net/commit/4ba0d7151443667730f8c12b6df231604a0ab62b) - `2026-12-18T17:16:29Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for apimanagement releases](https://github.com/Azure/azure-sdk-for-net/pull/65776)
- [Increment version for webpubsub releases (#65785)](https://github.com/Azure/azure-sdk-for-net/commit/480eae141dea015bb532223909b25b77a9734245) - `2026-12-18T17:15:41Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for webpubsub releases](https://github.com/Azure/azure-sdk-for-net/pull/65785)
- [Increment version for webpubsub releases (#65784)](https://github.com/Azure/azure-sdk-for-net/commit/f2f67dada9effb199e21fce29996075bf6576552) - `2026-12-18T17:13:44Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for webpubsub releases](https://github.com/Azure/azure-sdk-for-net/pull/65784)

### microsoft/onnxruntime (20 commit(s), signal 60)

Tags: `human-authored, samples`

- [[WebGPU] Fix GQA score scaling, softcap ordering, and segmented buffe…](https://github.com/microsoft/onnxruntime/commit/322ca42a103609bc3ba248df87e726dde5b6dd67) - `2026-12-18T15:48:04Z` - Pierluigi Urru (@stwykd) - PR: [[WebGPU] Fix GQA score scaling, softcap ordering, and segmented buffer access](https://github.com/microsoft/onnxruntime/pull/34518)
- [[WebGPU] Remove the duplicate RotaryEmbeddingProgram definition (#34690)](https://github.com/microsoft/onnxruntime/commit/f0fa76651e9c6fa607bdef2dab12985e65507512) - `2026-12-18T12:35:08Z` - Xavier Dupré (@xadupre) - PR: [[WebGPU] Remove the duplicate RotaryEmbeddingProgram definition](https://github.com/microsoft/onnxruntime/pull/34690)
- [[WebGPU] Speed up TopK on wide rows using workgroup memory (#34589)](https://github.com/microsoft/onnxruntime/commit/23b39e8c1d7da14a0c78810d573f0bde683d626c) - `2026-12-18T11:14:20Z` - Rithik Sharma (@SharmaRithik) - PR: [[WebGPU] Speed up TopK on wide rows using workgroup memory](https://github.com/microsoft/onnxruntime/pull/34589)
- [[WebGPU] Add per-channel DP4A MatMulNBits path (#34450)](https://github.com/microsoft/onnxruntime/commit/9cc24aa1cbd9a7144ee81d8296596dbe9cd1057d) - `2026-12-18T10:41:47Z` - Zhenwei Jin (@kylo5aby) - PR: [[WebGPU] Add per-channel DP4A MatMulNBits path](https://github.com/microsoft/onnxruntime/pull/34450)
- [[WebGPU] Enable plugin EP GPU profiling (#34574)](https://github.com/microsoft/onnxruntime/commit/0c353eada4f3588b2fb866d88020295c6b7e3798) - `2026-12-18T09:59:22Z` - Xiaofei Han (@xiaofeihan1) - PR: [[WebGPU] Enable plugin EP GPU profiling](https://github.com/microsoft/onnxruntime/pull/34574)

### dotnet/android-api-docs (18 commit(s), signal 118)

Tags: `docs, human-authored, security, watchlist`

- [Add documentation claim-review rules and a changed-claims check (#2172)](https://github.com/dotnet/android-api-docs/commit/64425ecaf8f2c25aef5f6c3d40579551bf37ce87) - `2026-12-18T16:33:22Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Add documentation claim-review rules and a changed-claims check](https://github.com/dotnet/android-api-docs/pull/2172)
- [Fix documentation claims in Android.Icu methods (part 1 of 2) (#2170)](https://github.com/dotnet/android-api-docs/commit/5db803f10c39e70eee3f185f04d559eda85aa13f) - `2026-12-18T00:03:44Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Icu methods (part 1 of 2)](https://github.com/dotnet/android-api-docs/pull/2170)
- [Fix documentation claims in Android.Nfc, Animation, Print, Credential…](https://github.com/dotnet/android-api-docs/commit/015d796d706edd42dd5a1bfe9d7499c36315a5d9) - `2026-12-17T23:07:09Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Nfc, Animation, Print, Credentials, Gestures and Accounts methods (part 1 of 1)](https://github.com/dotnet/android-api-docs/pull/2169)
- [Fix documentation claims in Android.Locations, Android.Security and A…](https://github.com/dotnet/android-api-docs/commit/02fd57157e2dad405015e8f30fc07bc09795293d) - `2026-12-17T22:31:37Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Locations, Android.Security and Android.Speech methods](https://github.com/dotnet/android-api-docs/pull/2168)
- [Fix documentation claims in Android.Telecom family methods (#2166)](https://github.com/dotnet/android-api-docs/commit/0c006b05be201f712313e5eb353e833509c9e084) - `2026-12-17T22:17:18Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.Telecom family methods](https://github.com/dotnet/android-api-docs/pull/2166)

### MicrosoftDocs/SupportArticles-docs (17 commit(s), signal 92)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/4da2bfb7398aa8dc79adfc2d292744969f0d47c7) - `2026-12-18T18:07:14Z` - Learn Build Service GitHub App
- [Merge pull request #13093 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/c85ed80aca9c5b6a26b6a55868a87a2449d7f1bc) - `2026-12-18T18:05:17Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Order SLA KPI creation checks and distinguish missing timer display (…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/90b106945e1fb83985b5c0dc05dbc8824f02c653) - `2026-12-18T17:40:48Z` - SouravBihani1206 (@SouravBihani1206)
- [Clarify that Serial Console no longer needs storage access in Azure p…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/e3427bbe0c6eff9a6a1aeb3ed58aff3e1e759b44) - `2026-12-18T17:37:39Z` - Mitchell Bifeld (@mbifeld)
- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/d0cd907d8cf3d3699ff851c843e7bb89ad841bf0) - `2026-12-18T02:04:18Z` - Learn Build Service GitHub App

### MicrosoftDocs/learn (17 commit(s), signal 92)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/4522777cf70684f5959389d8c7d260bb7a4d27d0) - `2026-12-18T17:29:30Z` - Learn Build Service GitHub App
- [Merge pull request #57175 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/89b33caf648ab52594e6f8ff37349f2765c606d7) - `2026-12-18T17:20:05Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Refresh Choose data stores in Microsoft Fabric (#57136)](https://github.com/MicrosoftDocs/learn/commit/8608f6e44766a7ee8d9bdff6fd81594e4a7c906a) - `2026-12-18T17:07:19Z` - Angie Rudduck (@AngieRudduck)
- [Update Azure SQL deployment and high availability modules (#57162)](https://github.com/MicrosoftDocs/learn/commit/fcaa4cf59d6ed9cba5b76e2e5cb7f9389e4d0b87) - `2026-12-18T16:58:46Z` - JulianePadrao (@JulianePadrao)
- [NEW-GH700-modules -> main -- 12/18 - 17:00 UTC (09:00 AM PST) (#57117)](https://github.com/MicrosoftDocs/learn/commit/1bcdd802b3a235fd153dbc8ec3a7526b9d1b0a1b) - `2026-12-18T16:52:06Z` - Bowen Yang (@Albertyang0)

### Azure/azure-sdk-for-python (15 commit(s), signal 140)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure-mgmt-deviceregistry_2.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-deviceregistry_2.0.0) - `2026-12-18T07:40:15Z`
- Release: [azure-mgmt-web_11.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-web_11.1.0) - `2026-12-18T07:39:20Z`
- Release: [azure-mgmt-workloadorchestration_1.0.0b2](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-workloadorchestration_1.0.0b2) - `2026-12-18T06:12:43Z`
- Release: [azure-mgmt-frontdoor_2.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-frontdoor_2.1.0) - `2026-12-18T04:16:19Z`
- Release: [azure-mgmt-iotoperations_1.3.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-iotoperations_1.3.0) - `2026-12-18T03:43:37Z`
- [[ARH] Publish api.md and api.metadata.yml as PR artifacts (#50462)](https://github.com/Azure/azure-sdk-for-python/commit/82e1baa3d9b8c13bef87e8f6d31d40d8ff4ed54e) - `2026-12-18T15:18:15Z` - Travis Prescott (@tjprescott) - PR: [[ARH] Publish api.md and api.metadata.yml as PR artifacts](https://github.com/Azure/azure-sdk-for-python/pull/50462)
- [Bump version & changelog update (#50330)](https://github.com/Azure/azure-sdk-for-python/commit/803a069999062288f9ebbc08fc9af726c4ff02b5) - `2026-12-18T10:45:07Z` - Chakradhar886 (@Chakradhar886) - PR: [Bump version & changelog update](https://github.com/Azure/azure-sdk-for-python/pull/50330)
- [[AutoPR azure-mgmt-web]-generated-from-SDK Generation - Python-705654…](https://github.com/Azure/azure-sdk-for-python/commit/cc5a30d4ac553e79f10addc8fa09dd406d44c405) - `2026-12-18T06:06:40Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-mgmt-web]-generated-from-SDK Generation - Python-7056548](https://github.com/Azure/azure-sdk-for-python/pull/49811)
- [[AutoPR azure-mgmt-deviceregistry]-generated-from-SDK Generation - Py…](https://github.com/Azure/azure-sdk-for-python/commit/cfc0af07fe070862498ded9cf18368a9b808e060) - `2026-12-18T06:02:15Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-mgmt-deviceregistry]-generated-from-SDK Generation - Python-6811153](https://github.com/Azure/azure-sdk-for-python/pull/48959)
- [[AutoPR azure-mgmt-deviceregistrysoftwareupdate]-generated-from-SDK G…](https://github.com/Azure/azure-sdk-for-python/commit/8d323b58c34186f02515be7dbc89d80fcbea7675) - `2026-12-18T05:57:53Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-mgmt-deviceregistrysoftwareupdate]-generated-from-SDK Generation - Python-6950296](https://github.com/Azure/azure-sdk-for-python/pull/49107)

### Azure/azure-sdk-for-js (15 commit(s), signal 80)

Tags: `bot-only, docs, product:Azure SDK, release, watchlist`

- Release: [@azure/arm-costmanagement_1.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-costmanagement_1.1.0) - `2026-12-18T06:41:40Z`
- Release: [@azure/arm-appservice_19.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-appservice_19.1.0) - `2026-12-18T06:41:25Z`
- Release: [@azure/arm-iotoperations_3.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-iotoperations_3.0.0) - `2026-12-18T06:40:43Z`
- Release: [@azure/arm-quota_2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-quota_2.1.0-beta.1) - `2026-12-18T06:14:21Z`
- Release: [@azure/web-pubsub_1.2.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/web-pubsub_1.2.1) - `2026-12-18T02:13:41Z`
- [[AutoPR @azure-arm-deviceregistry]-generated-from-SDK Generation - JS…](https://github.com/Azure/azure-sdk-for-js/commit/ee3d3f3647bed837d65f1df04878220c74509ce7) - `2026-12-18T08:15:09Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-deviceregistry]-generated-from-SDK Generation - JS-6811151](https://github.com/Azure/azure-sdk-for-js/pull/39925)
- [[AutoPR @azure-arm-costmanagement]-generated-from-SDK Generation - JS…](https://github.com/Azure/azure-sdk-for-js/commit/3fee59993b6546d633dade3f0602fc37adb9f41f) - `2026-12-18T06:08:48Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-costmanagement]-generated-from-SDK Generation - JS-6689521](https://github.com/Azure/azure-sdk-for-js/pull/39561)
- [[AutoPR @azure-arm-appservice]-generated-from-SDK Generation - JS-705…](https://github.com/Azure/azure-sdk-for-js/commit/f27193de7aa4c8da5316f4049eaa14abcb5f3abd) - `2026-12-18T06:06:34Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-appservice]-generated-from-SDK Generation - JS-7052754](https://github.com/Azure/azure-sdk-for-js/pull/40633)
- [[AutoPR @azure-arm-iotoperations]-generated-from-SDK Generation - JS-…](https://github.com/Azure/azure-sdk-for-js/commit/1b7268688ce70367d7146671b44e74386214dedc) - `2026-12-18T06:05:15Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-iotoperations]-generated-from-SDK Generation - JS-6913931](https://github.com/Azure/azure-sdk-for-js/pull/40182)
- [[AutoPR @azure-arm-quota]-generated-from-SDK Generation - JS-7096734 …](https://github.com/Azure/azure-sdk-for-js/commit/4a18e1d701e5e061468bf7c7cc3209e421bf9ffa) - `2026-12-18T05:41:11Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-quota]-generated-from-SDK Generation - JS-7096734](https://github.com/Azure/azure-sdk-for-js/pull/39680)

### MicrosoftDocs/windowsserverdocs (13 commit(s), signal 88)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/ee53a6526a3ccbce67bfe270e1b47f14d9aaa32c) - `2026-12-18T00:28:35Z` - Learn Build Service GitHub App
- [Merge pull request #10809 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/windowsserverdocs/commit/38bab4cacad3f2e990acc1adf5bada25b8dc5b7b) - `2026-12-18T00:27:25Z` - Robin Harwood (@robinharwood)
- [Merge pull request #10808 from robinharwood/docs/pqc-tls-updates-649223](https://github.com/MicrosoftDocs/windowsserverdocs/commit/73f8e97544104d43d092a96a6ac9a7c73751e060) - `2026-12-18T00:23:32Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Restore TLS cipher suite explanation](https://github.com/MicrosoftDocs/windowsserverdocs/commit/93b6228ec226bc3c7120fa4dbf0f79bb0faef9c6) - `2026-12-18T00:19:13Z` - robinharwood (@robinharwood)
- [Move ML-DSA guidance after algorithm support](https://github.com/MicrosoftDocs/windowsserverdocs/commit/d7768dbf0aba5ed0c1220508364a13ec85f48843) - `2026-12-18T00:12:28Z` - robinharwood (@robinharwood)

### Azure/azure-sdk-for-java (12 commit(s), signal 97)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Migrate AI live-test resources to Bicep (#51709)](https://github.com/Azure/azure-sdk-for-java/commit/9b8ca464f8a390145208dc0d492b66f8ce94b3ca) - `2026-12-18T15:22:38Z` - Alan Zimmer (@alzimmermsft) - PR: [Migrate AI live-test resources to Bicep](https://github.com/Azure/azure-sdk-for-java/pull/51709)
- [Prepare Web PubSub Chat Java 1.0.0 release (#51749)](https://github.com/Azure/azure-sdk-for-java/commit/93914a57f616cacc9ce717d8efef64b28e93905e) - `2026-12-18T05:21:56Z` - yzt (@Y-Sindo) - PR: [[Web PubSub Chat] Prepare Java SDK 1.0.0 release](https://github.com/Azure/azure-sdk-for-java/pull/51749)
- [Prepare azure-messaging-webpubsub 1.6.3 release (#51742)](https://github.com/Azure/azure-sdk-for-java/commit/58f3ef745584523d08ae5349823916e7a74e2721) - `2026-12-18T01:27:11Z` - Liangying.Wei (@vicancy) - PR: [Update CHANGELOG for version 1.6.3](https://github.com/Azure/azure-sdk-for-java/pull/51742)
- [[Storage] Reject signed request headers/query parameters in shared ke…](https://github.com/Azure/azure-sdk-for-java/commit/01c809d9260635524d50552f8d3cb898de0035d7) - `2026-12-18T00:34:30Z` - Isabelle (@ibrandes) - PR: [[Storage] Reject signed request headers/query parameters in shared key SAS generation](https://github.com/Azure/azure-sdk-for-java/pull/51738)
- [[Web PubSub] Enforce strict validation of URL path parameters (#51726)](https://github.com/Azure/azure-sdk-for-java/commit/bd1e5f1d90004aacfed3a341d46a58b920d67f16) - `2026-12-18T00:09:31Z` - Liangying.Wei (@vicancy) - PR: [[Web PubSub] Enforce strict validation of URL path parameters](https://github.com/Azure/azure-sdk-for-java/pull/51726)

### dotnet/efcore (12 commit(s), signal 52)

Tags: `docs, human-authored`

- [Bump github/gh-aw-actions from 1.4.8 to 1.4.13 (#40052)](https://github.com/dotnet/efcore/commit/61831596cd8c45bff08ccb7e91e65e5db75e7382) - `2026-12-18T13:23:56Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/gh-aw-actions from 1.4.8 to 1.4.13](https://github.com/dotnet/efcore/pull/40052)
- [Merge pull request #40050 from DeagleGross/pr-docs-check-exclude-gith…](https://github.com/dotnet/efcore/commit/148d4678d7bdb9c0e0915d06dfea473e55af46f1) - `2026-12-18T12:59:18Z` - Korolev Dmitry (@DeagleGross) - PR: [Exclude github-actions bot PRs from pr-docs-check orchestrator](https://github.com/dotnet/efcore/pull/40050)
- [Translate more SQL Server COALESCE expressions to ISNULL safely (#39790)](https://github.com/dotnet/efcore/commit/a7f5dafa37f7a318e4ca9acbf25b635d8e5e627e) - `2026-12-18T12:57:38Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Translate more SQL Server COALESCE expressions to ISNULL safely](https://github.com/dotnet/efcore/pull/39790)
- [Fix Dependabot configuration for the npm mirror (#40045)](https://github.com/dotnet/efcore/commit/c78625c310fb9b09b72f4437acda56ed00fd33fe) - `2026-12-18T12:56:42Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Fix Dependabot configuration for the npm mirror](https://github.com/dotnet/efcore/pull/40045)
- [Exclude github-actions bot PRs from pr-docs-check orchestrator](https://github.com/dotnet/efcore/commit/2ab6f1499b3c669cf75b40cf2c769186c2bcf5f1) - `2026-12-18T10:19:01Z` - Korolev Dmitry (@DeagleGross) - PR: [Exclude github-actions bot PRs from pr-docs-check orchestrator](https://github.com/dotnet/efcore/pull/40050)

### MicrosoftDocs/azure-docs-sdk-python (11 commit(s), signal 86)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/60b3c1c88eec68ec34e00abe440a0833d0e94dbc) - `2026-12-18T08:07:57Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/2df6859e045ea74155047b245d8ed09bdebf8757) - `2026-12-18T08:05:34Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/bdb37c3eadd7e7e01338c037155a9c3d7816e812) - `2026-12-18T08:04:43Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/459c0260d7e265ab000dc811a842226ac7594d6b) - `2026-12-18T07:48:51Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/ed34150d755bceaef14deb6e6c9d853da579c49b) - `2026-12-18T06:44:19Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-stack-docs (11 commit(s), signal 86)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #4610 from MicrosoftDocs/main639331454529099768syn…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/102f5d4be9e4e2f2bd502a0b35ac721f63909c7d) - `2026-12-17T23:04:22Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4610)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-st…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/1e0ced882f96a7f997b4d948838b8976e8fb8e12) - `2026-12-17T23:04:09Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4610)
- [Merge pull request #22199 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-stack-docs/commit/aebad1abfaf4854ae7117d661cadcf02e003bb79) - `2026-12-17T23:02:43Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4610)
- [[Operator Nexus] Troubleshoot unresponsive Nexus Kubernetes workloads…](https://github.com/MicrosoftDocs/azure-stack-docs/commit/55e663f5e4c5c80f61a0107f83c04d6344966412) - `2026-12-17T21:12:23Z` - Alex Bailey (@abailey011) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4610)
- [Merge pull request #22198 from ManikaDhiman/md-2611-hf2-sha-uri](https://github.com/MicrosoftDocs/azure-stack-docs/commit/3b14957da8be40cd66a6df0ba8a05b4e098ad474) - `2026-12-17T21:10:19Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/azure-stack-docs/pull/4610)

### dotnet/docs (10 commit(s), signal 95)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Fix formatting for bool in nullable-analysis.md (#57241)](https://github.com/dotnet/docs/commit/2d34b400015cabfe3d235bea13c7bbb4cf009506) - `2026-12-18T15:42:19Z` - kurnakovv (@kurnakovv) - PR: [Fix formatting for bool in nullable-analysis.md](https://github.com/dotnet/docs/pull/57241)
- [Document network requirements and proxy configuration (#54132)](https://github.com/dotnet/docs/commit/9a4a45ae2576e921605d584f6cadf72edeb1fa8e) - `2026-12-18T15:38:14Z` - Mahmoud Elgohary (@melgoharyme) - PR: [Document network requirements and proxy configuration](https://github.com/dotnet/docs/pull/54132)
- [Add [MemberNotNull] and [MemberNotNullWhen] attributes to summary (#5…](https://github.com/dotnet/docs/commit/c63d4d5b387e52866f0e4e72c3a3d9581b09c207) - `2026-12-18T15:37:37Z` - kurnakovv (@kurnakovv) - PR: [Add [MemberNotNull] and [MemberNotNullWhen] attributes to summary](https://github.com/dotnet/docs/pull/57235)
- [Add code example for [MemberNotNullWhen] attribute (#57234)](https://github.com/dotnet/docs/commit/2464facda67c73c8a95ebdfaae4fb56f1f562acd) - `2026-12-18T15:33:14Z` - kurnakovv (@kurnakovv) - PR: [Add code example for [MemberNotNullWhen] attribute](https://github.com/dotnet/docs/pull/57234)
- [Update package index with latest published versions (#57233)](https://github.com/dotnet/docs/commit/b970e0492dd7927a1b9af46a965e25792fe77427) - `2026-12-18T15:26:32Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/dotnet/docs/pull/57233)

### Azure/azure-sdk-for-go (10 commit(s), signal 75)

Tags: `bot-only, docs, product:Azure SDK, release, watchlist`

- Release: [sdk/resourcemanager/costmanagement/armcostmanagement/v3.1.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/costmanagement/armcostmanagement/v3.1.0) - `2026-12-18T07:42:20Z`
- Release: [sdk/resourcemanager/iotoperations/armiotoperations/v1.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/iotoperations/armiotoperations/v1.3.0) - `2026-12-18T07:35:45Z`
- Release: [sdk/resourcemanager/appservice/armappservice/v6.1.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/appservice/armappservice/v6.1.0) - `2026-12-18T06:44:05Z`
- Release: [sdk/resourcemanager/deviceregistry/armdeviceregistry/v3.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/deviceregistry/armdeviceregistry/v3.0.0) - `2026-12-18T06:43:59Z`
- Release: [sdk/resourcemanager/quota/armquota/v2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/quota/armquota/v2.1.0-beta.1) - `2026-12-18T06:13:50Z`
- [[AutoPR sdk-resourcemanager/costmanagement/armcostmanagement]-generat…](https://github.com/Azure/azure-sdk-for-go/commit/324d18fa88bcc91bdfebe2502b019e73cc1e2561) - `2026-12-18T07:04:42Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/costmanagement/armcostmanagement]-generated-from-SDK Generation - Go-7052772](https://github.com/Azure/azure-sdk-for-go/pull/27367)
- [[AutoPR sdk-resourcemanager/iotoperations/armiotoperations]-generated…](https://github.com/Azure/azure-sdk-for-go/commit/6456040d19373538f147450d320f9d82a4507a0a) - `2026-12-18T06:58:59Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/iotoperations/armiotoperations]-generated-from-SDK Generation - Go-7052623](https://github.com/Azure/azure-sdk-for-go/pull/27667)
- [[AutoPR sdk-resourcemanager/appservice/armappservice]-generated-from-…](https://github.com/Azure/azure-sdk-for-go/commit/ab607665e7f2a5b66be141a6c3e14cd97ff8cdb4) - `2026-12-18T06:06:46Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/appservice/armappservice]-generated-from-SDK Generation - Go-7063559](https://github.com/Azure/azure-sdk-for-go/pull/27909)
- [[AutoPR sdk-resourcemanager/deviceregistry/armdeviceregistry]-generat…](https://github.com/Azure/azure-sdk-for-go/commit/fbf7ab8a2f89584ba4118f53bcc3a767e2d6aa6e) - `2026-12-18T06:02:06Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/deviceregistry/armdeviceregistry]-generated-from-SDK Generation - Go-7052637](https://github.com/Azure/azure-sdk-for-go/pull/27539)
- [[AutoPR sdk-resourcemanager/deviceregistry/armdeviceregistrysoftwareu…](https://github.com/Azure/azure-sdk-for-go/commit/710fe65c66836c42b5f7021bad8478916980654b) - `2026-12-18T05:57:26Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/deviceregistry/armdeviceregistrysoftwareupdate]-generated-from-SDK Generation - Go-7052624](https://github.com/Azure/azure-sdk-for-go/pull/27588)

### MicrosoftDocs/azure-docs-sdk-dotnet (9 commit(s), signal 84)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/0027ddffd0a6c2719c910e96dd2ba1d65fe17690) - `2026-12-18T10:09:50Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/2c4a12e3550554eae83c1961ed670daaacc2c8a9) - `2026-12-18T10:08:59Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/29c81ffd9e44efc1479674a785afd285ce33ecb8) - `2026-12-18T07:52:11Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/91308af2b2c916e91c3b0dc9ccbd49a81cbd0c6a) - `2026-12-18T03:44:40Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/f31beaff13238277d6695c9da54ced20a06f7398) - `2026-12-18T03:41:20Z` - azure-sdk (@azure-sdk)

### Azure/azure-cli-extensions (8 commit(s), signal 133)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [sovereign 1.0.0b1](https://github.com/Azure/azure-cli-extensions/releases/tag/sovereign-1.0.0b1) - `2026-12-18T01:17:23Z`
- Release: [ssh 2.0.10](https://github.com/Azure/azure-cli-extensions/releases/tag/ssh-2.0.10) - `2026-12-18T00:47:32Z`
- Release: [storage-preview 1.0.0b9](https://github.com/Azure/azure-cli-extensions/releases/tag/storage-preview-1.0.0b9) - `2026-12-18T00:41:07Z`
- Release: [storage-blob-preview 1.0.0b4](https://github.com/Azure/azure-cli-extensions/releases/tag/storage-blob-preview-1.0.0b4) - `2026-12-18T00:41:04Z`
- Release: [workload-manager 1.0.0b2](https://github.com/Azure/azure-cli-extensions/releases/tag/workload-manager-1.0.0b2) - `2026-12-18T00:08:09Z`
- [[Release] Update index.json for extension [ aks-preview-23.0.0b1 ]](https://github.com/Azure/azure-cli-extensions/commit/8d6e4016efdc1287dc9f45732c9ffbd666824054) - `2026-12-18T06:14:27Z` - Azure CLI Team (@azclibot)
- [aks-preview: Remove retired AKS Periscope integration (#10626)](https://github.com/Azure/azure-cli-extensions/commit/e54e47c0969970bb0987f216f502df2019375b6c) - `2026-12-18T06:01:09Z` - FumingZhang (@FumingZhang) - PR: [aks-preview: Remove retired AKS Periscope integration](https://github.com/Azure/azure-cli-extensions/pull/10626)
- [[Release] Update index.json for extension [ sovereign-1.0.0b1 ]](https://github.com/Azure/azure-cli-extensions/commit/fa5b3ac7700bbeab03744bc97de6ec99f1a26446) - `2026-12-18T01:16:20Z` - Azure CLI Team (@azclibot)
- [[Release] Update index.json for extension [ documentdb-1.2.0 ]](https://github.com/Azure/azure-cli-extensions/commit/767b8d4fa9b4616bc370e16e5dca9243fdf470c4) - `2026-12-18T01:06:06Z` - Azure CLI Team (@azclibot)
- [[Release] Update index.json for extension [ commvault-1.0.0b1 ]](https://github.com/Azure/azure-cli-extensions/commit/33fe804f729731f89c347654f51b5ef30f98724a) - `2026-12-18T00:49:57Z` - Azure CLI Team (@azclibot)

### MicrosoftDocs/azure-docs-sdk-node (7 commit(s), signal 82)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/f25e1c79fee9584273d1bc945b2ddcfd9b6e1070) - `2026-12-18T06:54:07Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/67587a11b8984a1ed7be9d9832ef46b35879a978) - `2026-12-18T06:54:02Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/0918cd685d5fd5e0c1fd1737c96ccc44ca28b640) - `2026-12-18T06:53:27Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/5bf3d21524af5f07fd68e79fc182d9286feb2454) - `2026-12-18T06:23:58Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/6db574980d05fe23ad6d696d1f15711f756f900a) - `2026-12-18T02:21:59Z` - azure-sdk (@azure-sdk)

### Azure/AI-Landing-Zones (6 commit(s), signal 91)

Tags: `docs, human-authored, release-language, watchlist`

- [Polish engineering workflow Step 6 (#196)](https://github.com/Azure/AI-Landing-Zones/commit/ecb1ef5ea753c10408395da92c4cf987601e6051) - `2026-12-18T17:11:06Z` - Paulo Lacerda (@placerda) - PR: [Polish Step 6 of the engineering workflow](https://github.com/Azure/AI-Landing-Zones/pull/196)
- [Shorten engineering workflow Step 6 (#195)](https://github.com/Azure/AI-Landing-Zones/commit/fcf016b66cca40e1c660b1886d2511ae65852cb0) - `2026-12-18T12:51:24Z` - Paulo Lacerda (@placerda) - PR: [Shorten Step 6 of engineering workflow](https://github.com/Azure/AI-Landing-Zones/pull/195)
- [Clarify implementation and bug workflow guidance (#194)](https://github.com/Azure/AI-Landing-Zones/commit/34d18be52e393a3e97adb4cb9437bc4dec082015) - `2026-12-18T12:17:34Z` - Paulo Lacerda (@placerda) - PR: [Clarify implementation and bug workflow guidance](https://github.com/Azure/AI-Landing-Zones/pull/194)
- [Document release preparation and publication (#193)](https://github.com/Azure/AI-Landing-Zones/commit/e3fb0b6a5c0736d74ef18d22560435fe78a58671) - `2026-12-18T12:01:11Z` - Paulo Lacerda (@placerda) - PR: [Document release preparation and publication](https://github.com/Azure/AI-Landing-Zones/pull/193)
- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/45860147c4e798f492796476646d3addb81644c4) - `2026-12-18T00:22:54Z` - github-actions[bot] (@github-actions[bot])

### MicrosoftDocs/Xandr-docs (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/e89da1c7b3cbe77e34d676238d0282b652c5145d) - `2026-12-17T23:40:24Z` - Learn Build Service GitHub App
- [Merge pull request #1582 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/40a977e7485736ab81920df841af1bc76486b52d) - `2026-12-17T23:39:57Z` - Rick Garitta (@rgaritta)
- [Remove review requirement for customer guide (#1581)](https://github.com/MicrosoftDocs/Xandr-docs/commit/dfa22c18e569c5912946fadfaf82c98f02875f04) - `2026-12-17T23:36:32Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/1bddb4c0ba008bb0c099548c821ebc4353d225bf) - `2026-12-17T23:31:41Z` - Learn Build Service GitHub App
- [Merge pull request #1580 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/4963e8bbcd47fee600105e05cd1b2c64a4a52418) - `2026-12-17T23:31:08Z` - Rick Garitta (@rgaritta)

### microsoft/AI-Solution-Review (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [The method: drop the Cowork plugins claim, clearer step wording; expa…](https://github.com/microsoft/AI-Solution-Review/commit/48592e34e2d2061b351d3a67217b657d9c461c0d) - `2026-12-17T19:19:10Z` - Serena Xie (@serenaxxiee)
- [Hero: cover agents already in production, not only pre-ship](https://github.com/microsoft/AI-Solution-Review/commit/aea48f94d1e66dbc3fdb9e3cccdf7f6a691c9329) - `2026-12-17T19:19:09Z` - Serena Xie (@serenaxxiee)
- [Results stay inside the installed solution; start with Agent Review C…](https://github.com/microsoft/AI-Solution-Review/commit/6fa2aae9fc39f57dd1cd7afc80efc28f7a945807) - `2026-12-17T19:19:09Z` - Serena Xie (@serenaxxiee)
- [Tool card: Agent Review Center + Copilot Agent Kit](https://github.com/microsoft/AI-Solution-Review/commit/930eb4439a25c6fe63eed25673a10d34d056de18) - `2026-12-17T19:19:09Z` - Serena Xie (@serenaxxiee)
- [Remove the claim that results are stored in the customer's Dataverse](https://github.com/microsoft/AI-Solution-Review/commit/c30788cf2ea340fc2c9609f8eea19cf9b069438c) - `2026-12-17T19:19:09Z` - Serena Xie (@serenaxxiee)

### MicrosoftDocs/data-tools (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #989 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/data-tools/commit/ee4b4869032983177b97e93f5799aadd0b9bb9a6) - `2026-12-18T16:31:57Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #988 from nilabjaball/docs/ssms-hyperscale-migrati…](https://github.com/MicrosoftDocs/data-tools/commit/967866f885fc252cdeb58a62d1f87194b20fe7fb) - `2026-12-18T06:57:00Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge remote-tracking branch 'upstream/main' into docs/ssms-hyperscal…](https://github.com/MicrosoftDocs/data-tools/commit/2e4805d9e03770d6a9de13255cbf460077a63a1e) - `2026-12-18T04:18:49Z` - User
- [Remove demo settings note from Hyperscale guide](https://github.com/MicrosoftDocs/data-tools/commit/9bd4d9e576278bac3ebdab5aa1b12c3efc3219aa) - `2026-12-18T04:17:41Z` - User
- [Merge pull request #987 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/data-tools/commit/4d0d083c2ef7667150865cd093345016325308da) - `2026-12-17T16:31:43Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure/azure-sdk (5 commit(s), signal 90)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [js release notes for the 2026-12 release (#10453)](https://github.com/Azure/azure-sdk/commit/b64686f9835c0c64a7b8171ba09c060ca9695f7d) - `2026-12-18T15:45:45Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [js release notes for the 2026-12 release](https://github.com/Azure/azure-sdk/pull/10453)
- [Sync eng/common for Tools PR 17770 (#10482)](https://github.com/Azure/azure-sdk/commit/24bfa460ec34907c08bf9961137402010c200fed) - `2026-12-17T20:55:42Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17770](https://github.com/Azure/azure-sdk/pull/10482)
- [Escape release catalog values in GitHub Pages HTML (#10503)](https://github.com/Azure/azure-sdk/commit/6b72480437a6265c79e3cad877120afb85fd04e1) - `2026-12-17T20:00:35Z` - Praveen Kuttappan (@praveenkuttappan) - PR: [Escape release catalog values in GitHub Pages HTML](https://github.com/Azure/azure-sdk/pull/10503)
- [Update package index with latest published versions (#10513)](https://github.com/Azure/azure-sdk/commit/d5deeeb00fbeda5dca5857ba4c517d1a71bf3fc3) - `2026-12-17T16:37:05Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/Azure/azure-sdk/pull/10513)
- [Update App Configuration .NET package catalog (#10514)](https://github.com/Azure/azure-sdk/commit/9f4b614828d09b1360ce817ec4a058e126547192) - `2026-12-17T16:34:42Z` - Jimmy Campbell (@jimmyca15) - PR: [Update App Configuration .NET package catalog](https://github.com/Azure/azure-sdk/pull/10514)

### microsoft/agent-host-protocol-contrib (4 commit(s), signal 79)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [chore: audit fix (#37)](https://github.com/microsoft/agent-host-protocol-contrib/commit/532e417dc4061be1978c405dbb20509423b1119f) - `2026-12-18T18:11:00Z` - Raymond Zhao (@rzhao271) - PR: [chore: audit fix](https://github.com/microsoft/agent-host-protocol-contrib/pull/37)
- [Bump proxy-addr from 2.0.7 to 2.0.8 in /samples/web/ahp-chat (#9)](https://github.com/microsoft/agent-host-protocol-contrib/commit/d92079cf85be1fdd8a70af2077f1bee7ad43533a) - `2026-12-17T21:57:01Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump proxy-addr from 2.0.7 to 2.0.8 in /samples/web/ahp-chat](https://github.com/microsoft/agent-host-protocol-contrib/pull/9)
- [Bump brace-expansion from 5.0.9 to 5.0.12 in /samples/web/ahp-chat (#6)](https://github.com/microsoft/agent-host-protocol-contrib/commit/c07721ff519f1daae4f1d4cd6375a3d0ad3bac2a) - `2026-12-17T19:42:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump brace-expansion from 5.0.9 to 5.0.12 in /samples/web/ahp-chat](https://github.com/microsoft/agent-host-protocol-contrib/pull/6)
- [Pin GitHub Actions to commit SHAs (#27)](https://github.com/microsoft/agent-host-protocol-contrib/commit/d5fa22da0918f3dc2d24b6d0c449f58588c18bdb) - `2026-12-17T19:32:09Z` - Raymond Zhao (@rzhao271) - PR: [Pin GitHub Actions to commit SHAs](https://github.com/microsoft/agent-host-protocol-contrib/pull/27)

### Azure/LogicAppsUX (4 commit(s), signal 119)

Tags: `docs, human-authored, release, watchlist`

- Release: [Release v5.1033.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1033.0) - `2026-12-18T17:25:46Z`
- Release: [Release v5.1032.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1032.0) - `2026-12-17T17:05:52Z`
- [feat(designer-v2): restore editable compare view and per-node revert …](https://github.com/Azure/LogicAppsUX/commit/6c7085345faaa8be5d636840452022eed63aca26) - `2026-12-18T17:24:04Z` - Riley Evans (@rllyy97) - PR: [feat(designer-v2): restore editable compare view and per-node revert](https://github.com/Azure/LogicAppsUX/pull/9850)
- [fix(vscode): preserve workspace-level project placement (#9859)](https://github.com/Azure/LogicAppsUX/commit/bfff176bab24e861aef359eb7a33ce6dbd23eb4c) - `2026-12-18T15:58:21Z` - Brian Lam (@lambrianmsft) - PR: [fix(vscode): preserve workspace-level project placement](https://github.com/Azure/LogicAppsUX/pull/9859)
- [fix(vscode): Remove codeful Program.cs update on workflow creation (#…](https://github.com/Azure/LogicAppsUX/commit/47122f6d4853e4946488a6d41daf932e86f5783f) - `2026-12-17T20:02:59Z` - Andrew Eldridge (@andrew-eldridge) - PR: [fix(vscode): Remove codeful Program.cs update on workflow creation](https://github.com/Azure/LogicAppsUX/pull/9856)
- [fix(designer-v2): remove compareUnchanged card styling overrides (#9855)](https://github.com/Azure/LogicAppsUX/commit/5fe0928ad9d9aacf699a600140ea13edfb7aab48) - `2026-12-17T18:02:07Z` - Riley Evans (@rllyy97) - PR: [fix(designer-v2): remove compareUnchanged card styling overrides](https://github.com/Azure/LogicAppsUX/pull/9855)

### microsoft/BuildXL (4 commit(s), signal 89)

Tags: `human-authored, release-language, samples, watchlist`

- [Merged PR 987019: Update Node.js to 24.24.0 LTS](https://github.com/microsoft/BuildXL/commit/6b12ec4823086d6ce0716a9249e42b2e17e6baf1) - `2026-12-18T16:49:08Z` - Michael Pysson (@mpysson)
- [Merged PR 986852: Fix service shutdown pip failures after the daemon …](https://github.com/microsoft/BuildXL/commit/6019c390383ef05b54b4c5cdf32f4dc4acc0cea3) - `2026-12-18T04:49:29Z` - Semih Okur (@semihokur)
- [Merged PR 972248: Throttle local process execution when machine CPU i…](https://github.com/microsoft/BuildXL/commit/2af517f945d9ff57709204d0ed63b59fcbc4aada) - `2026-12-18T00:18:55Z` - Viv Siless (@vsiless)
- [Merged PR 986755: Publish experimental rolling packages when release …](https://github.com/microsoft/BuildXL/commit/c923099c61b080ea6d551f8d551b52a6eb587b00) - `2026-12-17T19:45:49Z` - Semih Okur (@semihokur)

### MicrosoftDocs/copilot-connectors (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/copilot-…](https://github.com/MicrosoftDocs/copilot-connectors/commit/f73019ae01e5b3383f47d2cd472c7fece3f62e78) - `2026-12-18T16:39:42Z` - Learn Build Service GitHub App
- [Record conflict resolution of commit 7c834166d5b18821f3f749a2c223ec88…](https://github.com/MicrosoftDocs/copilot-connectors/commit/d5465b9cfcc32d08e9a465089e6fd08ff35f87b4) - `2026-12-18T16:39:33Z` - Learn Build Service GitHub App
- [Merge pull request #493 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/copilot-connectors/commit/83b74f7d76c5052d4bb4d237f47c16c6c56e9ba3) - `2026-12-18T16:39:08Z` - Jason Johnston (@jasonjoh)
- [Temporarily unpublish authoritative connector content (#492)](https://github.com/MicrosoftDocs/copilot-connectors/commit/d3ac035631ada75a7e22b30f5cc03836537ec03d) - `2026-12-18T16:35:29Z` - AnjanaValsan (@AnjanaValsan)

### microsoft/voice-agent (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Add a talking WebGL panda Voice Agent sample (#182)](https://github.com/microsoft/voice-agent/commit/2ab30af25631ee15625d6f37158eb0821aa793b0) - `2026-12-18T10:50:51Z` - szhaomsft (@szhaomsft) - PR: [Meet Miso: a talking WebGL panda powered by Foundry Voice Agent](https://github.com/microsoft/voice-agent/pull/182)
- [Use microsoft-decision-1.1 in the turn detection and WebRTC samples (…](https://github.com/microsoft/voice-agent/commit/a2ec47c52fbe53adddef9a6292cffad63e345320) - `2026-12-18T10:26:48Z` - Junying Shao (@shaojunying) - PR: [Use microsoft-decision-1.1 in the turn detection and WebRTC samples](https://github.com/microsoft/voice-agent/pull/181)
- [Update Genesys Audio Connector sample to /api/genesys/projects route …](https://github.com/microsoft/voice-agent/commit/8f2bca1f2a2a4a7ae15b2220bfb63eb1361114d2) - `2026-12-18T09:07:12Z` - liangxu (@21eutidyt9d67r1) - PR: [Update Genesys Audio Connector sample to /api/genesys/projects route with live AudioHook connect and trace verification](https://github.com/microsoft/voice-agent/pull/177)
- [Add Example 49: multilingual power utility Voice Agent sample (#179)](https://github.com/microsoft/voice-agent/commit/a914d9caaf1aa730f0b082ca57f9e4b7a5fe23c1) - `2026-12-18T09:06:53Z` - ZhaoChaoqun (@ZhaoChaoqun) - PR: [Add Example 49: multilingual power utility Voice Agent sample](https://github.com/microsoft/voice-agent/pull/179)

### MicrosoftDocs/Advertising (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/0515f8a2d0181f3ca67aff07175fa3a6c5101b7c) - `2026-12-17T22:30:48Z` - Learn Build Service GitHub App
- [Fix raw link markup in editorial reason codes and UserListSelector (#…](https://github.com/MicrosoftDocs/Advertising/commit/488eb2765b563617ebea7e8016de06a5152ec653) - `2026-12-17T22:29:23Z` - Ken Dale (@kendaleiv)
- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/89f666107c707fb3d33ce90f192237bc0d0322bd) - `2026-12-17T21:38:34Z` - Learn Build Service GitHub App
- [Update campaign.md (#843)](https://github.com/MicrosoftDocs/Advertising/commit/d1337ba41ccb54caea5e549d8ee34c2487395c20) - `2026-12-17T18:08:24Z` - giladharazy (@giladharazy)

### Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample (4 commit(s), signal 84)

Tags: `human-authored, release, samples`

- Release: [EPP dotnet Function ZIP 344.1](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/releases/tag/epp-packages-344-1-dotnet) - `2026-12-17T21:43:53Z`
- Release: [EPP python Function ZIP 344.1](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/releases/tag/epp-packages-344-1-python) - `2026-12-17T21:43:52Z`
- Release: [EPP javascript Function ZIP 344.1](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/releases/tag/epp-packages-344-1-javascript) - `2026-12-17T21:43:47Z`
- Release: [EPP javascript Function ZIP 340.1](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/releases/tag/epp-packages-340-1-javascript) - `2026-12-17T21:34:45Z`
- Release: [EPP python Function ZIP 340.1](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/releases/tag/epp-packages-340-1-python) - `2026-12-17T21:32:37Z`
- [Bump @azure/msal-node and @azure/identity in /javascript (#111)](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/commit/3164b513e6adae8f6a4479eb2593d3a74254af09) - `2026-12-17T21:40:42Z` - siyixian (@siyixian) - PR: [Bump @azure/msal-node and @azure/identity in /javascript](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/pull/111)
- [Bump @azure/msal-node and @azure/identity in /javascript](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/commit/736caf592632496b6ae23a9a1bd2ee397f73c431) - `2026-12-17T21:31:43Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump @azure/msal-node and @azure/identity in /javascript](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/pull/111)
- [Support only Node.js 24 for the JavaScript Azure Functions sample (#110)](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/commit/412d1b03bb71e44fbc308ae989fe2ea1181c01e1) - `2026-12-17T21:28:17Z` - Nisheet Jain (@nisheetjain) - PR: [Support only Node.js 24 for the JavaScript Azure Functions sample](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/pull/110)
- [Support only Node.js 24 for the JavaScript Azure Functions sample](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/commit/368ecfbd359822f44d26b89c64cd744cc8411e25) - `2026-12-17T20:38:29Z` - James Xian - PR: [Support only Node.js 24 for the JavaScript Azure Functions sample](https://github.com/Azure-Samples/ExternalPhoneProvider-AzureFunction-Sample/pull/110)

### MicrosoftDocs/minecraft-creator (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/minecraf…](https://github.com/MicrosoftDocs/minecraft-creator/commit/67bfd04e123e2b55213520e7e255ebde67053067) - `2026-12-17T19:13:06Z` - Learn Build Service GitHub App
- [Merge pull request #2371 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/minecraft-creator/commit/3f9100d47fb7d6e56a3f0758dedc68d96420d6c9) - `2026-12-17T19:11:52Z` - jacksonhardaway (@jacksonhardaway)
- [Restore both Notes in Overwriting Vanilla Assets (#2369)](https://github.com/MicrosoftDocs/minecraft-creator/commit/383c63883190578467c91833d5f2490e7f4e5dbd) - `2026-12-17T19:09:20Z` - Ken Dale (@kendaleiv)
- [Update MarketplaceMusic.md (#2370)](https://github.com/MicrosoftDocs/minecraft-creator/commit/1681c6685077360256e41290d25ffc8059371bd7) - `2026-12-17T18:54:45Z` - Jim Seaman (@JimSeaman42)

### MicrosoftDocs/sql-docs (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/1ce625b50c4d681ec420e1136ba4ab10d21a4b05) - `2026-12-17T18:39:17Z` - Learn Build Service GitHub App
- [Merge pull request #39032 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/6b3270798139f3e3e79bd02047ca846800be7377) - `2026-12-17T18:37:02Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #39031 from dlevy-msft-sql/dlevy-msft-sql-odbc-ope…](https://github.com/MicrosoftDocs/sql-docs/commit/c7ef5d44640b0cb313b98e9cf6ef983510c698cd) - `2026-12-17T18:25:35Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [docs: cover OpenSSL 4 load error in ODBC Linux and macOS known issues](https://github.com/MicrosoftDocs/sql-docs/commit/2ee1261fa996ff6cee5c43bb7272b61c2206f61b) - `2026-12-17T17:44:58Z` - David Levy (@dlevy-msft-sql)

### MicrosoftDocs/windows-driver-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3352 from robinharwood/robinharwood-fix-top-acces…](https://github.com/MicrosoftDocs/windows-driver-docs/commit/967761f2e21a897e78888d0754aecad60ece43b3) - `2026-12-18T18:07:35Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #3351 from robinharwood/robinharwood-fix-top-secur…](https://github.com/MicrosoftDocs/windows-driver-docs/commit/c9d2a55d30841c5d08a9252c7ca7e6f64591a923) - `2026-12-18T18:04:31Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Improve accessibility in conflict-free scan articles (#3349)](https://github.com/MicrosoftDocs/windows-driver-docs/commit/286f2612b1d0bffb7afd722a7150fe668d9a76fb) - `2026-12-18T18:03:34Z` - Robin Harwood (@robinharwood)

### MicrosoftLearning/MS-4021-Copilot-Immersion-Experience (3 commit(s), signal 78)

Tags: `human-authored, training, watchlist`

- [Update_skill](https://github.com/MicrosoftLearning/MS-4021-Copilot-Immersion-Experience/commit/dbd2ae7ce05d6e2b31a2021a24c66122e62f8a19) - `2026-12-18T17:43:37Z` - Matt Quinlan (@maquinl)
- [Merge pull request #21 from MicrosoftLearning/Ignite_workshop_test](https://github.com/MicrosoftLearning/MS-4021-Copilot-Immersion-Experience/commit/9cc7b312f94376db8a887d3be14fe317737e1ddd) - `2026-12-18T15:52:20Z` - Matt Quinlan (@maquinl) - PR: [Option_a](https://github.com/MicrosoftLearning/MS-4021-Copilot-Immersion-Experience/pull/21)
- [Option_a](https://github.com/MicrosoftLearning/MS-4021-Copilot-Immersion-Experience/commit/c649b22905d5434a687c39ddd2fc325bee60aebd) - `2026-12-18T15:51:03Z` - Matt Quinlan (@maquinl) - PR: [Option_a](https://github.com/MicrosoftLearning/MS-4021-Copilot-Immersion-Experience/pull/21)

### dotnet/AspNetCore.Docs (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [Replace obsolete X509Certificate2 certificate loading (#38168)](https://github.com/dotnet/AspNetCore.Docs/commit/52ce13bd5ae5a41046a84034201c4db551a875ca) - `2026-12-18T15:26:48Z` - Luke Latham (@guardrex) - PR: [Replace obsolete X509Certificate2 certificate loading](https://github.com/dotnet/AspNetCore.Docs/pull/38168)
- [Remove endpoint in a sample that's not referenced by docs (#38345)](https://github.com/dotnet/AspNetCore.Docs/commit/cfc1487d5cbb3af05c0f69f97c8e6513202be18e) - `2026-12-18T14:27:10Z` - Youssef Fahmy (@Youssef1313) - PR: [Remove endpoint in a sample that's not referenced by docs](https://github.com/dotnet/AspNetCore.Docs/pull/38345)
- [Fix the malformed session state documentation link (#38340)](https://github.com/dotnet/AspNetCore.Docs/commit/cd9eba563b9b9b61427f932ab65f1d439006ff20) - `2026-12-17T18:11:40Z` - Ken Dale (@kendaleiv) - PR: [Fix the malformed session state documentation link](https://github.com/dotnet/AspNetCore.Docs/pull/38340)

### Azure/dacs (3 commit(s), signal 78)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #226 from Azure/dependabot/github_actions/github-a…](https://github.com/Azure/dacs/commit/9e3970848458f38bb3cf14923d531d9cdc3b664e) - `2026-12-18T14:16:39Z` - Simon Croome (@croomes) - PR: [ci(deps): bump the github-actions group across 1 directory with 5 updates](https://github.com/Azure/dacs/pull/226)
- [fix(helm): namespace controller chart helpers to avoid subchart colli…](https://github.com/Azure/dacs/commit/54ec5ae36b3ba7e7085deb38c3e4131113251b1c) - `2026-12-18T14:12:22Z` - Hari (@hasethuraman) - PR: [fix(helm): namespace controller chart helpers to avoid subchart collisions](https://github.com/Azure/dacs/pull/189)
- [Merge pull request #218 from Azure/dependabot/docker/Docker/docker-2d…](https://github.com/Azure/dacs/commit/442e29bbad156abf57bdb42cb6394c2b017bdc1d) - `2026-12-18T13:01:04Z` - Simon Croome (@croomes) - PR: [build(deps): bump the docker group across 2 directories with 3 updates](https://github.com/Azure/dacs/pull/218)

### MicrosoftDocs/dynamics365smb-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/c04024e5f233b74fa6c8516a0ab56e24581e1bab) - `2026-12-18T13:04:19Z` - Learn Build Service GitHub App
- [Merge pull request #5350 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/b810fe6d3cfa59522736a91914e2a4ade00b77af) - `2026-12-18T13:03:31Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update Denmark local functionality documentation (#5346)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/cc56353518a12ccd983d4c049f7df31c380dd7c7) - `2026-12-18T08:57:08Z` - Aleksandar Totovic (@altotovi)

### microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator (3 commit(s), signal 78)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Merge pull request #549 from microsoft/dev](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator/commit/a6b8c87d165e4c4b5ae84564a9b8b392c9f7dda5) - `2026-12-18T12:34:03Z` - Prajwal-Microsoft (@Prajwal-Microsoft) - PR: [chore: dev to main merge](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator/pull/549)
- [Merge pull request #550 from microsoft/bugfix/aaudf-fabric-ayaz](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator/commit/a193f122bcc193f04a7455c3788fab2006b008b8) - `2026-12-18T08:52:33Z` - Prajwal-Microsoft (@Prajwal-Microsoft) - PR: [feat: add user_access_token validation](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator/pull/550)
- [add user_access_token validation](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator/commit/badfb8c88037fb8a4cc5954186d81b84af94d350) - `2026-12-18T05:58:13Z` - Ayaz-Microsoft (@Ayaz-Microsoft) - PR: [feat: add user_access_token validation](https://github.com/microsoft/agentic-applications-for-unified-data-foundation-solution-accelerator/pull/550)

### Azure/azure-dev (3 commit(s), signal 78)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Enforce contributor documentation reachability (#11117)](https://github.com/Azure/azure-dev/commit/4e9d37c0f7fcb2d60e3cd0de0f21583d33c2d33c) - `2026-12-18T04:49:13Z` - Kristen Womack (@kristenwomack) - PR: [Enforce contributor documentation reachability](https://github.com/Azure/azure-dev/pull/11117)
- [[microsoft.azd.extensions] Registry update for 0.15.0 (#11212)](https://github.com/Azure/azure-dev/commit/28d6de0dc993874373b767b4da995cff722a2c1f) - `2026-12-17T21:24:08Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[microsoft.azd.extensions] Registry update for 0.15.0](https://github.com/Azure/azure-dev/pull/11212)
- [Refresh the azd x Go scaffold and prepare 0.15.0 (#11195)](https://github.com/Azure/azure-dev/commit/2741f293edc517a9645f3c46218d87fa93ca8e6a) - `2026-12-17T19:34:57Z` - JeffreyCA (@JeffreyCA) - PR: [Refresh the azd x Go scaffold and prepare 0.15.0](https://github.com/Azure/azure-dev/pull/11195)

### microsoft/forge-lab (3 commit(s), signal 43)

Tags: `human-authored, training`

- [Update "How Project Hyenas found a missing reference in ksmbd"](https://github.com/microsoft/forge-lab/commit/01aa37a5cc6d23767ad4950f6979f6e49d9bdc52) - `2026-12-18T04:03:59Z` - Cen Zhang (@occia)
- [Pin actions/checkout to full commit SHA in pages.yml](https://github.com/microsoft/forge-lab/commit/087f5693391e9102f1595cd362892a9ffbc8e031) - `2026-12-17T21:12:55Z` - Cen Zhang (@occia)
- [Publish "How Hyenas found a missing reference in ksmbd"](https://github.com/microsoft/forge-lab/commit/3ba3de17b2f52a79887011feb5504fc0fe0fae3d) - `2026-12-17T21:06:34Z` - Cen Zhang (@occia)

### MicrosoftDocs/m365copilot-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/m365copi…](https://github.com/MicrosoftDocs/m365copilot-docs/commit/05bb80f4a1f52aa1344b3db9fbf3c0c8bb6b75a4) - `2026-12-17T21:07:19Z` - Learn Build Service GitHub App
- [Merge pull request #1888 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/m365copilot-docs/commit/ae1e1da3938d5ae8ebd61a696f841df397484b51) - `2026-12-17T21:06:51Z` - Jason Johnston (@jasonjoh)
- [Add document understanding capabilities to SharePoint Tools for Work …](https://github.com/MicrosoftDocs/m365copilot-docs/commit/25a340ab1c61c08de336e67f316862e2a8f8830c) - `2026-12-17T19:33:23Z` - Yogesh Ratnaparkhi (@yratna)

### MicrosoftLearning/SC-401T00-Information-Security-Administrator (3 commit(s), signal 103)

Tags: `human-authored, security, training, watchlist`

- [Merge pull request #160 from MicrosoftLearning/v-absamim-patch-1](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/024de741a767d6969a0d8af1cd44644bff180b13) - `2026-12-17T17:32:58Z` - v-absamim (@v-absamim) - PR: [Change 'ID' to 'Name' in keyword dictionary instructions](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/160)
- [Change 'Name' to 'ID' for keyword list](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/35508a2188b189fc7366b45d1fac987d4c99ac44) - `2026-12-17T17:14:11Z` - v-absamim (@v-absamim) - PR: [Change 'ID' to 'Name' in keyword dictionary instructions](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/160)
- [Change 'ID' to 'Name' in keyword dictionary instructions](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/commit/4fc7f612c9ca4d5eb2f6e0e7567ca1b1cc02eef0) - `2026-12-17T17:04:09Z` - v-absamim (@v-absamim) - PR: [Change 'ID' to 'Name' in keyword dictionary instructions](https://github.com/MicrosoftLearning/SC-401T00-Information-Security-Administrator/pull/160)

### SharePoint/sp-dev-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Archive legacy TOC guidance and restore root API navigation](https://github.com/SharePoint/sp-dev-docs/commit/efe7205b7c9e691bab849d99645edf40528bd989) - `2026-12-18T17:20:16Z` - vesaj
- [Refresh SPFx guidance and organize dashboard extensibility under SPFx](https://github.com/SharePoint/sp-dev-docs/commit/36d380121244d96587176ea0dfadce1e3a2e09e0) - `2026-12-18T16:43:43Z` - vesaj

### Azure/iot-operations-sdks (2 commit(s), signal 127)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, release-language, watchlist`

- Release: [[Rust] wasm_graph@v1.6.7](https://github.com/Azure/iot-operations-sdks/releases/tag/rust/wasm_graph/v1.6.7) - `2026-12-17T21:21:19Z`
- Release: [[Rust] wasm_graph_wit@v1.6.7](https://github.com/Azure/iot-operations-sdks/releases/tag/rust/wasm_graph_wit/v1.6.7) - `2026-12-17T21:21:18Z`
- [Add missing team members to CODEOWNERS (#1570)](https://github.com/Azure/iot-operations-sdks/commit/a7d6139a1dfb69f3d54b756ad28ac28cb6b677ab) - `2026-12-18T16:39:26Z` - Ewerton Scaboro da Silva (@ewertons) - PR: [Add missing team members to CODEOWNERS](https://github.com/Azure/iot-operations-sdks/pull/1570)
- [[Rust] Import GA WASM graph crates (#1567)](https://github.com/Azure/iot-operations-sdks/commit/d89363db83fb61941add5ad7e2dc3fde230fcb65) - `2026-12-17T17:18:27Z` - Carter Tinney (@cartertinney) - PR: [[Rust] Import GA WASM graph crates](https://github.com/Azure/iot-operations-sdks/pull/1567)

### Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2 (2 commit(s), signal 0)

Tags: `bot-only, samples`

- [Bump the github-actions group across 1 directory with 3 updates (#835)](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/9a560f829773de999aa3f94a6ce49cd85751d442) - `2026-12-18T13:34:34Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group across 1 directory with 3 updates](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/835)
- [IdWeb: update to 4.19.0 (#846)](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/071417a0076135059ee86029a4bcbaf0d44057c4) - `2026-12-18T13:33:13Z` - id4s-sample-maintenance-automation[bot] (@id4s-sample-maintenance-automation[bot]) - PR: [IdWeb: update to 4.19.0](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/846)

### microsoftgraph/msgraph-search-connector-sample (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #132 from microsoftgraph/dependabot/nuget/PartsInv…](https://github.com/microsoftgraph/msgraph-search-connector-sample/commit/4f6c0bd9b31d3ee005031d6ff2a86b5dbfb5e28f) - `2026-12-18T11:44:30Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump Microsoft.Graph from 6.12.0 to 6.13.0](https://github.com/microsoftgraph/msgraph-search-connector-sample/pull/132)
- [Bump Microsoft.Graph from 6.12.0 to 6.13.0](https://github.com/microsoftgraph/msgraph-search-connector-sample/commit/c9e47f7aabb75bbca7d3f457777b16f8bbaf3cb0) - `2026-12-18T11:43:31Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.Graph from 6.12.0 to 6.13.0](https://github.com/microsoftgraph/msgraph-search-connector-sample/pull/132)

### Azure/alz-terraform-accelerator (2 commit(s), signal 77)

Tags: `human-authored, samples, watchlist`

- [feat(platform): upgrade hub and spoke vnet module to 0.18.1 and expos…](https://github.com/Azure/alz-terraform-accelerator/commit/ea7a01ade710a0a15ad702d076dfea9e22e03110) - `2026-12-18T09:07:02Z` - Yingjie Chen (@Y1ngJ1eChen) - PR: [feat(platform): upgrade hub and spoke vnet module to 0.18.1 and expose new inputs](https://github.com/Azure/alz-terraform-accelerator/pull/331)
- [feat(platform)!: upgrade ALZ module to v0.23.0 (#333)](https://github.com/Azure/alz-terraform-accelerator/commit/da6ed18c696065d4d21cebb2ffc245c908855b08) - `2026-12-18T07:08:49Z` - Git-PrinceNagar (@Git-PrinceNagar) - PR: [feat(platform)!: upgrade ALZ module to v0.23.0](https://github.com/Azure/alz-terraform-accelerator/pull/333)

### microsoft/WindowsAppSDK (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Ensure WinUI Item Templates are displayed in the WinUI category (#7071)](https://github.com/microsoft/WindowsAppSDK/commit/8a827176ad2b70b48b27475dc858869149359b0f) - `2026-12-18T03:39:13Z` - Morten Nielsen (@dotMorten) - PR: [Ensure WinUI Item Templates are displayed in the WinUI category](https://github.com/microsoft/WindowsAppSDK/pull/7071)
- [Enable matching LKG CRT enforcement for all Foundation architectures …](https://github.com/microsoft/WindowsAppSDK/commit/31e7d3006f77a2ed328f72ca3bc69a68888bdfcb) - `2026-12-17T19:52:22Z` - Scott Jones (@Scottj1s) - PR: [Enable matching LKG CRT and fail on fallback for every Foundation architecture](https://github.com/microsoft/WindowsAppSDK/pull/7057)

### OfficeDev/microsoft-teams-library-js (2 commit(s), signal 112)

Tags: `docs, human-authored, release-language, security, watchlist`

- [Raise 11 dev and build dependencies within their majors for 25 securi…](https://github.com/OfficeDev/microsoft-teams-library-js/commit/6b877136bedad1720655568fccc4d33a8cf9fe5b) - `2026-12-18T00:09:33Z` - Patrick Latter (@palatter) - PR: [Raise 11 dev and build dependencies within their majors for 25 security alerts](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3260)
- [Allow rerunning the SDF Lockbox job and turn off debug logging in the…](https://github.com/OfficeDev/microsoft-teams-library-js/commit/9db7462ed75ffd849489f4826540f8cd126c3bdd) - `2026-12-17T18:25:42Z` - Patrick Latter (@palatter) - PR: [Allow rerunning the SDF Lockbox job and turn off debug logging in the SDF release](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3244)

### Azure/azure-sdk-for-rust (2 commit(s), signal 142)

Tags: `docs, human-authored, product:Azure SDK, release, security, watchlist`

- Release: [azure_messaging_eventhubs@0.17.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_messaging_eventhubs%400.17.1) - `2026-12-18T18:03:07Z`
- [Sync eng/common directory with azure-sdk-tools for PR 17770 (#5746)](https://github.com/Azure/azure-sdk-for-rust/commit/66b6366b653896ce61e81182715e9bd42e5ee3f1) - `2026-12-17T20:55:56Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17770](https://github.com/Azure/azure-sdk-for-rust/pull/5746)
- [fix(eventhubs): retry unchanged token refresh for JWT credentials (#5…](https://github.com/Azure/azure-sdk-for-rust/commit/d80405f31c063a33f800a7786726e11fd0a40c6a) - `2026-12-17T20:21:26Z` - Johnathan W (@j7nw4r) - PR: [fix(eventhubs): retry unchanged token refresh for JWT credentials](https://github.com/Azure/azure-sdk-for-rust/pull/5818)

### Azure/azure-sdk-for-cpp (2 commit(s), signal 102)

Tags: `docs, human-authored, product:Azure SDK, security, watchlist`

- [Honor AZURE_CLIENT_ID in DefaultAzureCredential managed identity (#7520)](https://github.com/Azure/azure-sdk-for-cpp/commit/899fb07b15b637d82d8c6f704b1417e46b31e864) - `2026-12-17T20:53:11Z` - Hari (@hasethuraman) - PR: [Honor AZURE_CLIENT_ID in DefaultAzureCredential managed identity](https://github.com/Azure/azure-sdk-for-cpp/pull/7520)
- [Sync eng/common for Tools PR 17770 (#7602)](https://github.com/Azure/azure-sdk-for-cpp/commit/9e043812e749255c98545e6ecc66ef7a4d806d66) - `2026-12-17T20:24:34Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17770](https://github.com/Azure/azure-sdk-for-cpp/pull/7602)

### OfficeDev/office-js-docs-reference (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [[Admin] Fix typo (#2679)](https://github.com/OfficeDev/office-js-docs-reference/commit/d18d004905f9689e2383bcf9a30a08273a038039) - `2026-12-17T20:29:40Z` - Elizabeth Samuel (@ElizabethSamuel-MSFT) - PR: [[Admin] Fix typo](https://github.com/OfficeDev/office-js-docs-reference/pull/2679)
- [Automatically generated docs (#2678)](https://github.com/OfficeDev/office-js-docs-reference/commit/c9bb7a0ae081b6a8f85e7e35104cdca2a785db53) - `2026-12-17T18:37:20Z` - Elizabeth Samuel (@ElizabethSamuel-MSFT) - PR: [Automatically generated docs](https://github.com/OfficeDev/office-js-docs-reference/pull/2678)

### microsoft/kiota (2 commit(s), signal 117)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, watchlist`

- Release: [v1.40.0-preview.202612170001](https://github.com/microsoft/kiota/releases/tag/v1.40.0-preview.202612170001) - `2026-12-17T19:02:38Z`
- [Refine plugin manifest file reference validation (#8774)](https://github.com/microsoft/kiota/commit/7e548253e69b1dd2a959a988c417ddc1d1fe9332) - `2026-12-17T19:33:21Z` - Gavin Barron (@gavinbarron) - PR: [Refine plugin manifest file reference validation](https://github.com/microsoft/kiota/pull/8774)
- [fix: http new line encodings (#8771)](https://github.com/microsoft/kiota/commit/821f390d463615e3540156db06a17062c87fde4a) - `2026-12-17T18:21:16Z` - Gavin Barron (@gavinbarron) - PR: [fix: http new line encodings](https://github.com/microsoft/kiota/pull/8771)

### MicrosoftLearning/mslearn-quantum (2 commit(s), signal 77)

Tags: `human-authored, training, watchlist`

- [Initial lab](https://github.com/MicrosoftLearning/mslearn-quantum/commit/52639437ba89a4c93f90cab4ff671924b262dea1) - `2026-12-17T19:26:40Z` - GraemeMalcolm (@GraemeMalcolm)
- [Initial commit](https://github.com/MicrosoftLearning/mslearn-quantum/commit/75a900ae7255f3efa80c05db9d5dc1aeb27287a0) - `2026-12-17T19:10:52Z` - Graeme Malcolm (@GraemeMalcolm)

### microsoft/WindowsAppSDK-Samples (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, product:PowerShell, samples, watchlist`

- [Add experimental C++ VideoScaler D3D11 reference (#691)](https://github.com/microsoft/WindowsAppSDK-Samples/commit/4249b3b340c9d9b64740c5a26ee03b4046834d3b) - `2026-12-17T18:42:34Z` - Bogdan Radakovic (@BogRa18) - PR: [Add experimental C++/WinRT VideoScaler D3D11 reference sample](https://github.com/microsoft/WindowsAppSDK-Samples/pull/691)
- [Add experimental C# VideoScaler reference sample (#690)](https://github.com/microsoft/WindowsAppSDK-Samples/commit/f4ed41818672f7b978f92dfdfc0258579bda8fe2) - `2026-12-17T18:42:31Z` - Bogdan Radakovic (@BogRa18) - PR: [Add experimental C# VideoScaler reference sample](https://github.com/microsoft/WindowsAppSDK-Samples/pull/690)

### Azure/azure-relay-node (2 commit(s), signal 117)

Tags: `docs, human-authored, release, watchlist`

- Release: [1.5.0](https://github.com/Azure/azure-relay-node/releases/tag/1.5.0) - `2026-12-17T18:38:45Z`
- [Merge pull request #136 from Azure/hyco-https-1.5.0](https://github.com/Azure/azure-relay-node/commit/94db91b8717e7b2efa4ce9ccd68d44efa7a2e634) - `2026-12-17T18:32:38Z` - Kala Anantharaman (@kalkeea) - PR: [Bump hyco-https to 1.5.0](https://github.com/Azure/azure-relay-node/pull/136)
- [Bump hyco-https to 1.5.0 and refresh lockfiles](https://github.com/Azure/azure-relay-node/commit/bc01c3dae583a7e33f224173edcaca48f58c5163) - `2026-12-17T18:08:47Z` - Jacob (@jbjordan) - PR: [Bump hyco-https to 1.5.0](https://github.com/Azure/azure-relay-node/pull/136)

### MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals (2 commit(s), signal 77)

Tags: `human-authored, training, watchlist`

- [Merge pull request #189 from skulthm-ms/fix/lab1-manual-room-table-fa…](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/commit/1de3f8feaf374338aa9204253918f7dda9211712) - `2026-12-17T18:27:03Z` - skulthm-ms (@skulthm-ms) - PR: [Add manual fallback for Lab 1 Room table creation](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/pull/189)
- [Add manual fallback for Lab 1 Room table creation](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/commit/ff7db55b5d8510e24533989f7d9a23ae7e6fc680) - `2026-12-17T18:20:47Z` - skulthm-ms (@skulthm-ms) - PR: [Add manual fallback for Lab 1 Room table creation](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/pull/189)

### Azure-Samples/netappfiles-go-dual-protocol-sdk-sample (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merge pull request #9 from Azure-Samples/pmarques/dependabot-go-20261215](https://github.com/Azure-Samples/netappfiles-go-dual-protocol-sdk-sample/commit/375a69696dbc75ce0b5c31cab2562b03eb015442) - `2026-12-17T18:20:31Z` - Paulo Marques (@paulomarquesc) - PR: [Update Go crypto and networking dependencies for the dual-protocol sample](https://github.com/Azure-Samples/netappfiles-go-dual-protocol-sdk-sample/pull/9)
- [Update x/net, x/text and x/crypto for Go 1.26](https://github.com/Azure-Samples/netappfiles-go-dual-protocol-sdk-sample/commit/79dc72cee1509a57153ce5972add09d11974abe1) - `2026-12-17T18:13:04Z` - paulomarquesc - PR: [Update Go crypto and networking dependencies for the dual-protocol sample](https://github.com/Azure-Samples/netappfiles-go-dual-protocol-sdk-sample/pull/9)

### Azure-Samples/netappfiles-go-pool-change-sdk-sample (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merge pull request #8 from Azure-Samples/pmarques/dependabot-go-20261215](https://github.com/Azure-Samples/netappfiles-go-pool-change-sdk-sample/commit/ebf904571c88592e19be5ca4dede74dbcc4547a5) - `2026-12-17T18:20:14Z` - Paulo Marques (@paulomarquesc) - PR: [Update Go crypto and networking dependencies for the pool change sample](https://github.com/Azure-Samples/netappfiles-go-pool-change-sdk-sample/pull/8)
- [Update x/net, x/text and x/crypto for Go 1.26](https://github.com/Azure-Samples/netappfiles-go-pool-change-sdk-sample/commit/8975f8201a270947242cf240396ddb12c3245a93) - `2026-12-17T18:13:04Z` - paulomarquesc - PR: [Update Go crypto and networking dependencies for the pool change sample](https://github.com/Azure-Samples/netappfiles-go-pool-change-sdk-sample/pull/8)

### Azure-Samples/netappfiles-go-crr-sdk-sample (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merge pull request #9 from Azure-Samples/pmarques/dependabot-go-20261215](https://github.com/Azure-Samples/netappfiles-go-crr-sdk-sample/commit/17da7aafafb19dfd0407a5ee342cc1d63e7150cb) - `2026-12-17T18:19:48Z` - Paulo Marques (@paulomarquesc) - PR: [Update Go crypto and networking dependencies for the CRR sample](https://github.com/Azure-Samples/netappfiles-go-crr-sdk-sample/pull/9)
- [Update x/net, x/text and x/crypto for Go 1.26](https://github.com/Azure-Samples/netappfiles-go-crr-sdk-sample/commit/24867ca074be42268153dc00788cf865e4636f54) - `2026-12-17T18:13:04Z` - paulomarquesc - PR: [Update Go crypto and networking dependencies for the CRR sample](https://github.com/Azure-Samples/netappfiles-go-crr-sdk-sample/pull/9)

### Azure-Samples/netappfiles-go-smb-sdk-sample (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merge pull request #13 from Azure-Samples/pmarques/dependabot-go-2026…](https://github.com/Azure-Samples/netappfiles-go-smb-sdk-sample/commit/a7efa6be4d904fe46e5e616a54981a4833d50412) - `2026-12-17T18:19:33Z` - Paulo Marques (@paulomarquesc) - PR: [Update Azure and Go dependencies to remove legacy JWT v3](https://github.com/Azure-Samples/netappfiles-go-smb-sdk-sample/pull/13)
- [Update x/net, x/text and x/crypto for Go 1.26](https://github.com/Azure-Samples/netappfiles-go-smb-sdk-sample/commit/7c7b2e55583bc30c1eb4869f6fc5d6392d418b4e) - `2026-12-17T18:13:04Z` - paulomarquesc - PR: [Update Azure and Go dependencies to remove legacy JWT v3](https://github.com/Azure-Samples/netappfiles-go-smb-sdk-sample/pull/13)

### Azure-Samples/netappfiles-go-sdk-sample (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merge pull request #12 from Azure-Samples/pmarques/dependabot-go-2026…](https://github.com/Azure-Samples/netappfiles-go-sdk-sample/commit/4cb1cf6c33e03d847a290f63e4cb42059bf671ff) - `2026-12-17T18:19:19Z` - Paulo Marques (@paulomarquesc) - PR: [Update Go crypto and networking dependencies](https://github.com/Azure-Samples/netappfiles-go-sdk-sample/pull/12)
- [Update x/net, x/text and x/crypto for Go 1.26](https://github.com/Azure-Samples/netappfiles-go-sdk-sample/commit/78e43868222d4900c8e57d19117c9b95c7289794) - `2026-12-17T18:13:03Z` - paulomarquesc - PR: [Update Go crypto and networking dependencies](https://github.com/Azure-Samples/netappfiles-go-sdk-sample/pull/12)

### microsoft/atlas-design (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions gro…](https://github.com/microsoft/atlas-design/commit/f74dc9bfc070dc5b7f24e32fae9ee9fe9860944d) - `2026-12-17T18:02:02Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoft/atlas-design/pull/959)
- [Patch semver development dependencies (#960)](https://github.com/microsoft/atlas-design/commit/24436344b072f21cb981260bd513c2256dc52dc3) - `2026-12-17T17:56:06Z` - Will Bjorn (@wibjorn) - PR: [Patch semver development dependencies](https://github.com/microsoft/atlas-design/pull/960)

### microsoft/kiota-authentication-azure-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #268 from microsoft/dependabot/github_actions/goog…](https://github.com/microsoft/kiota-authentication-azure-go/commit/090d04730363b57513705d7d5a50be7f2a83aaaa) - `2026-12-17T17:13:48Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.1 to 5.0.2](https://github.com/microsoft/kiota-authentication-azure-go/pull/268)
- [build(deps): bump googleapis/release-please-action from 5.0.1 to 5.0.2](https://github.com/microsoft/kiota-authentication-azure-go/commit/a8dc8d755c5db8df1580970d61306208bf966399) - `2026-12-17T17:11:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump googleapis/release-please-action from 5.0.1 to 5.0.2](https://github.com/microsoft/kiota-authentication-azure-go/pull/268)

### microsoft/kiota-typescript (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [auto dependabot: bump googleapis/release-please-action from 5.0.1 to …](https://github.com/microsoft/kiota-typescript/commit/8a24ec434ce6cbb0290a675069fbb3ce11b0008b) - `2026-12-17T17:07:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump googleapis/release-please-action from 5.0.1 to 5.0.2](https://github.com/microsoft/kiota-typescript/pull/2280)
- [auto dependabot: bump @types/node from 26.6.11 to 26.6.12 (#2281)](https://github.com/microsoft/kiota-typescript/commit/9e097fcad392aa959f647f0e930cffb72697e770) - `2026-12-17T17:07:14Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump @types/node from 26.6.11 to 26.6.12](https://github.com/microsoft/kiota-typescript/pull/2281)

### Azure-Samples/modernize-bootcamp (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #115 from Azure-Samples/sumit/modify-sql-hyperscale](https://github.com/Azure-Samples/modernize-bootcamp/commit/359e2fadfc38d869f62411a84afa5facd43e56a4) - `2026-12-18T17:55:53Z` - Sumit Sengupta (@sumitsengupta) - PR: [Updated ERD diagram](https://github.com/Azure-Samples/modernize-bootcamp/pull/115)

### dotnet/SkiaSharp-API-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Point repository references at the dotnet organization (#239)](https://github.com/dotnet/SkiaSharp-API-docs/commit/18f31c6be2ee54f56aa946de7e760036d3f7dde2) - `2026-12-18T17:09:13Z` - Matthew Leibowitz (@mattleibow) - PR: [Point repository references at the dotnet organization](https://github.com/dotnet/SkiaSharp-API-docs/pull/239)

### MicrosoftLearning/MB-230-Dynamics365forCustomerService (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Delete Instructions/Labs/LAB[MB-230]_M06Lab01_Create_Survey.md](https://github.com/MicrosoftLearning/MB-230-Dynamics365forCustomerService/commit/8d4bff5f273162e928d4cbec02e0445e1e8e6a28) - `2026-12-18T16:48:52Z` - Anna Jennings (@anjenni)

### dotnet/docs-maui (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [DatePicker (.NET 10 docs): restore the localization API link (#3696)](https://github.com/dotnet/docs-maui/commit/e2eecdea0cb154ac7e5324ea984de48048933aec) - `2026-12-18T13:50:37Z` - Ken Dale (@kendaleiv) - PR: [DatePicker (.NET 10 docs): restore the localization API link](https://github.com/dotnet/docs-maui/pull/3696)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/aafe1135e77179ec62b78ed3be61a5d5d5a223cc) - `2026-12-18T12:49:13Z` - docsreference@microsoft.com

### microsoft/bcsamples-bingmaps.pte (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Remove personal code signing certificate setting (#78)](https://github.com/microsoft/bcsamples-bingmaps.pte/commit/d276d7a8b8c65aac3b416c60f262198b6b8305f3) - `2026-12-18T11:48:07Z` - Maria Zhelezova (@mazhelez) - PR: [Remove personal code signing certificate setting](https://github.com/microsoft/bcsamples-bingmaps.pte/pull/78)

### MicrosoftDocs/dynamics365smb-devitpro-pb (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [Resolve syncing conflicts from repo_sync_working_branch to main (#3666)](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/a5b235b7e29f3baca186a2ab1e9d057836e6a677) - `2026-12-18T10:12:25Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Resolve syncing conflicts from repo_sync_working_branch to main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/pull/3666)

### dotnet/EntityFramework.Docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Fix two community standup documentation cross-references (#5588)](https://github.com/dotnet/EntityFramework.Docs/commit/6f80bb51a523b1b48a960f0e5479c61bee5835cb) - `2026-12-18T08:12:02Z` - Ken Dale (@kendaleiv) - PR: [Fix two community standup documentation cross-references](https://github.com/dotnet/EntityFramework.Docs/pull/5588)

### Azure-Samples/pizza-mcp-agents (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps-dev): bump vite from 6.4.5 to 6.4.6 in /src/pizza-webapp (…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/223c823fdf96c2bc4b3499653279368de6a9e9a2) - `2026-12-18T08:04:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump vite from 6.4.5 to 6.4.6 in /src/pizza-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/195)

### Azure-Samples/azure-openai-keyless-js (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump github/codeql-action/upload-sarif (#18)](https://github.com/Azure-Samples/azure-openai-keyless-js/commit/0894a292f99cc801634b24b83307ebc295668692) - `2026-12-18T08:03:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump github/codeql-action/upload-sarif from 4.39.5 to 4.39.6 in the github-actions group](https://github.com/Azure-Samples/azure-openai-keyless-js/pull/18)

### dotnet/dotnet-api-docs (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [Document DbTransaction savepoint release behavior (#13461)](https://github.com/dotnet/dotnet-api-docs/commit/7cc99ae4d80a97e5c033e190f2e864130dd2d530) - `2026-12-18T07:58:27Z` - Alaric Dailey (@alaricd) - PR: [Document DbTransaction savepoint release behavior](https://github.com/dotnet/dotnet-api-docs/pull/13461)

### OfficeDev/office-dev-program-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Merge pull request #303 from akagarwa-msft/akagarwa-microsoft-retirem…](https://github.com/OfficeDev/office-dev-program-docs/commit/c6735e2daa1ce1908d3424edfe821daf8e807f61) - `2026-12-18T06:48:20Z` - akagarwa-msft (@akagarwa-msft) - PR: [Clarify E5-only scope of legacy subscription retirement](https://github.com/OfficeDev/office-dev-program-docs/pull/303)

### Azure/homebrew-azd (1 commit(s), signal 86)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.42.0-beta.1-daily.7199781](https://github.com/Azure/homebrew-azd/commit/056b287af0ef8a9e4d115a078e9075b39aef357d) - `2026-12-18T06:22:44Z` - azure-sdk (@azure-sdk)

### Azure/logicapps (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Add messaging pattern samples and implementations table (#1580)](https://github.com/Azure/logicapps/commit/0e22058fdb1b83ec465e2828b2a12a1f76a2171e) - `2026-12-18T02:37:42Z` - Rohitha Hewawasam (@rohithah) - PR: [Add messaging pattern samples and implementations table](https://github.com/Azure/logicapps/pull/1580)

### Azure-Samples/quickstart-deploy-aspnet-core-app-service (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Retargeting from b1 to p0v3 (#9)](https://github.com/Azure-Samples/quickstart-deploy-aspnet-core-app-service/commit/fb4721525924ee2401c63e127b5259d6327d0e51) - `2026-12-18T01:06:13Z` - Byron Tardif (@btardif) - PR: [Retargeting from b1 to p0v3](https://github.com/Azure-Samples/quickstart-deploy-aspnet-core-app-service/pull/9)

### Azure-Samples/msdocs-python-django-webapp-quickstart (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Use P0v3 App Service plan SKU instead of B1 (#33)](https://github.com/Azure-Samples/msdocs-python-django-webapp-quickstart/commit/598eec346237de5eb29139d474b833eaba352945) - `2026-12-18T01:04:23Z` - Byron Tardif (@btardif) - PR: [Use P0v3 App Service plan SKU instead of B1](https://github.com/Azure-Samples/msdocs-python-django-webapp-quickstart/pull/33)

### microsoft/mcp-dotnet-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update metadata.json](https://github.com/microsoft/mcp-dotnet-samples/commit/7e466c37ad7222cc24a6766d0319be20c767534a) - `2026-12-18T00:24:00Z` - GitHub Actions (@actions-user)

### MicrosoftDocs/azure-docs-sdk-java (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/22ac07eb4e71226c2d91c601a5d931de455f2c60) - `2026-12-17T23:37:52Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/PowerShell-Docs-PSGet (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Knowledge Partnership - Invalid author change p2 \| global docfx (#404)](https://github.com/MicrosoftDocs/PowerShell-Docs-PSGet/commit/418ced36c68ea509231cdb7b9d6ef4f929e61521) - `2026-12-17T23:35:04Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change p2 \| global docfx](https://github.com/MicrosoftDocs/PowerShell-Docs-PSGet/pull/404)

### Azure/azure-quickstart-templates (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Add Entitlement Management CDPR Logic App sample (#14968)](https://github.com/Azure/azure-quickstart-templates/commit/79d76bb0bf70d3d6214467dcd26ec8af7d58dc87) - `2026-12-17T23:28:16Z` - Bhaskar Kamasani (@vikama-microsoft) - PR: [Add Entitlement Management CDPR Logic App sample](https://github.com/Azure/azure-quickstart-templates/pull/14968)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/91408a9128ff2e8c8ea07761d5fe2326453ec292) - `2026-12-17T23:18:43Z` - azure-sdk (@azure-sdk)

### dotnet/msbuild (1 commit(s), signal 51)

Tags: `docs, human-authored, release-language`

- [Optimize and clean up ConversionUtilities and hex formatting helpers …](https://github.com/dotnet/msbuild/commit/8b7439e7423993b37d4c4c7c89d96f42d7d044ee) - `2026-12-17T23:04:15Z` - Dustin Campbell (@DustinCampbell) - PR: [Optimize and clean up ConversionUtilities and hex formatting helpers](https://github.com/dotnet/msbuild/pull/15901)

### MicrosoftDocs/PowerShell-Docs-Modules (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Knowledge Partnership - Invalid author change p2 \| global docfx \| mig…](https://github.com/MicrosoftDocs/PowerShell-Docs-Modules/commit/26b755b423906edfc73dad3964680a320572787f) - `2026-12-17T22:55:46Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change p2 \| global docfx \| migreene](https://github.com/MicrosoftDocs/PowerShell-Docs-Modules/pull/465)

### MicrosoftDocs/windows-iot-public (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [Merge pull request #738 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/windows-iot-public/commit/5328b8faf69aa06934643aca293dfde4159b51b3) - `2026-12-17T22:01:25Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### dotnet/roslynator (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Add .NET 11 target to Roslynator.DotNet.Cli (#1884)](https://github.com/dotnet/roslynator/commit/706703127a32a9810c8d64deb0e632b74f19686a) - `2026-12-17T21:54:23Z` - Lior Banai (@LiorBanai) - PR: [Add .NET 11 target to Roslynator.DotNet.Cli](https://github.com/dotnet/roslynator/pull/1884)

### MicrosoftDocs/.github (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Add azure-waf-content-automation (#85)](https://github.com/MicrosoftDocs/.github/commit/7c6afa611cf608dbc2df4f63b28cc9c4b11cfe30) - `2026-12-17T21:38:26Z` - John Downs (@johndowns) - PR: [Add azure-waf-content-automation to CLA bot exceptions](https://github.com/MicrosoftDocs/.github/pull/85)

### MicrosoftDocs/PowerShell-Docs (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Knowledge Partnership - Invalid author change p2 \| global docfx and i…](https://github.com/MicrosoftDocs/PowerShell-Docs/commit/7fc681d1cd5cfb1a3129621e5be5d53fcee80f66) - `2026-12-17T20:52:50Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change p2 \| global docfx and include files \| migreene](https://github.com/MicrosoftDocs/PowerShell-Docs/pull/13469)

### MicrosoftDocs/microsoftgraph-docs-powershell (1 commit(s), signal 86)

Tags: `docs, human-authored, product:Microsoft Graph, product:PowerShell, release-language, watchlist`

- [Add Graph PowerShell version requirement notice (#2563)](https://github.com/MicrosoftDocs/microsoftgraph-docs-powershell/commit/39c1e3a1a332a5af6f49a058eee5ea26d6fe5cc2) - `2026-12-17T19:05:35Z` - rosefei (@rosefei) - PR: [Add Graph PowerShell version requirement notice](https://github.com/MicrosoftDocs/microsoftgraph-docs-powershell/pull/2563)

### OfficeDev/office-js-snippets (1 commit(s), signal 41)

Tags: `human-authored, training`

- [Add Word.Range.showAll sample coverage (#1174)](https://github.com/OfficeDev/office-js-snippets/commit/73030e643ab15361eb7b803b41e1011787d23516) - `2026-12-17T18:36:04Z` - Alex Jerabek (@AlexJerabek) - PR: [Add Word.Range.showAll sample coverage](https://github.com/OfficeDev/office-js-snippets/pull/1174)

### MicrosoftDocs/VBA-Docs (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Fix escaped and malformed links in Microsoft Forms articles (#1986)](https://github.com/MicrosoftDocs/VBA-Docs/commit/98410e36dbec545ad507cbca370a13c1b948b881) - `2026-12-17T18:26:30Z` - Ken Dale (@kendaleiv) - PR: [Fix escaped and malformed links in Microsoft Forms articles](https://github.com/MicrosoftDocs/VBA-Docs/pull/1986)

### microsoft/winget-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Require proper GUID format for MSI PCs (#6761)](https://github.com/microsoft/winget-cli/commit/3cd30920bb9b603bf350f92ec8578a9be9d68543) - `2026-12-17T18:13:49Z` - JohnMcPMS (@JohnMcPMS) - PR: [Require proper GUID format for MSI PCs](https://github.com/microsoft/winget-cli/pull/6761)

### MicrosoftLearning/mslearn-copilot (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [(minor) Refine lab instructions for Microsoft Copilot exercise post-I…](https://github.com/MicrosoftLearning/mslearn-copilot/commit/8c72238908107cb408a8d722a2a528262afa10a3) - `2026-12-17T18:01:06Z` - Rosemary Caperton (@rcaper)

### Azure/alz-bicep-accelerator (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [chore: bump github/codeql-action/upload-sarif from 4.39.5 to 4.39.6 (…](https://github.com/Azure/alz-bicep-accelerator/commit/46837f113fb8f9cb0a6e55a9df9f50cc570a1ce8) - `2026-12-17T17:53:49Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump github/codeql-action/upload-sarif from 4.39.5 to 4.39.6](https://github.com/Azure/alz-bicep-accelerator/pull/210)

### MicrosoftDocs/edge-developer (1 commit(s), signal 86)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [RelNotes PreviewRT 160, RT 159, PrerelSDK, SDK (#4041)](https://github.com/MicrosoftDocs/edge-developer/commit/d847e3393606e8a6ddcd79384d2b0edce0d9d6a6) - `2026-12-17T17:34:57Z` - Michael Hoffman (@mikehoffms) - PR: [RelNotes PreviewRT 160, RT 159, PrerelSDK, SDK](https://github.com/MicrosoftDocs/edge-developer/pull/4041)

### dotnet/docs-actions (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump the github-actions group with 3 updates (#63)](https://github.com/dotnet/docs-actions/commit/44ccc30fdb61588c14277fd82b747127eba18be9) - `2026-12-17T16:44:17Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 3 updates](https://github.com/dotnet/docs-actions/pull/63)

### microsoft/copilot-extensibility (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Merge branch 'main' of https://github.com/microsoft/copilot-extensibi…](https://github.com/microsoft/copilot-extensibility/commit/bee920ae85bed65211e33581a37fc6bf3d971638) - `2026-12-17T16:35:38Z` - Paolo Pialorsi (@PaoloPia)

</details>
