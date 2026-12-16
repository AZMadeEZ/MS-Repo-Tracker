# Microsoft Ecosystem Daily Brief - 2026-12-16

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-16 06:40 UTC - Window: 24h from 2026-12-15 06:40 UTC to 2026-12-16 06:40 UTC.
> 88 repo(s) moved - 544 commit(s) - 29 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 29 release item(s) were detected during the window.
- Security-related changes appeared in Azure-Samples/ARGUS.
- Start with human-authored changes in Azure-Samples/ARGUS, Azure/azure-sdk-for-python, Azure/azure-dev, Azure/azure-sdk-for-rust.
- 83 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16798 |
| Repositories after filters | 2462 |
| `pushed_at` candidates | 143 |
| Enrichment candidates | 143 |
| Repositories with movement | 88 |
| Default-branch commits | 544 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | 100 | security_fix | human | low | [Close remaining security gaps in the public repository](https://github.com/Azure-Samples/ARGUS/pull/70) | `2026-12-15T10:33:49Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | human | low | [[Cosmos] Update changelog for release](https://github.com/Azure/azure-sdk-for-python/pull/50437) | `2026-12-16T05:55:03Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 100 | release | human | low | [Prepare azd v1.41.0 release changelog](https://github.com/Azure/azure-dev/pull/11191) | `2026-12-16T04:35:16Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 100 | release | unknown | low | [azure_core_macros@1.0.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_core_macros%401.0.1) | `2026-12-16T03:14:04Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 100 | release | human | low | [Release azure_core_macros 1.0.1 from main](https://github.com/Azure/azure-sdk-for-rust/pull/5803) | `2026-12-16T01:48:18Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | 100 | release | unknown | low | [@microsoft/kiota-serialization-text: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-text%401.0.0-preview.117) | `2026-12-16T00:36:07Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | 100 | release | unknown | low | [@microsoft/kiota-serialization-multipart: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-multipart%401.0.0-preview.117) | `2026-12-16T00:36:06Z` |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 100 | release | unknown | low | [Azure Sandbox v6.5.2](https://github.com/Azure-Samples/azuresandbox/releases/tag/v6.5.2) | `2026-12-15T23:01:35Z` |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 100 | release | human | low | [Release vnext to main](https://github.com/Azure-Samples/azuresandbox/pull/1166) | `2026-12-15T22:57:13Z` |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 100 | release | unknown | low | [v1.2.3](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.3) | `2026-12-15T22:17:39Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 100 | release | unknown | low | [azd-ext-azure-springboot_0.1.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-springboot_0.1.0) | `2026-12-15T22:13:33Z` |
| [microsoft/winget-cli](https://github.com/microsoft/winget-cli) | 100 | release | human | low | [Enable PR builds in release branches](https://github.com/microsoft/winget-cli/pull/6760) | `2026-12-15T22:01:16Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.Windows365.ServiceConnector_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Windows365.ServiceConnector_1.0.0-beta.1) | `2026-12-15T21:25:12Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 100 | release | unknown | low | [Release v5.1030.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1030.0) | `2026-12-15T17:04:39Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 100 | release | human | low | [Update for azd release 1.41.0-beta.1-daily.7184692](https://github.com/Azure/homebrew-azd/commit/16539f875c00071c09e22d97c012bcbd335be28f) | `2026-12-15T15:52:00Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 125 | 37 | 155 | 23 | 2 | [Close remaining security gaps in the public repository](https://github.com/Azure-Samples/ARGUS/pull/70); [[Cosmos] Update changelog for release](https://github.com/Azure/azure-sdk-for-python/pull/50437); [Prepare azd v1.41.0 release changelog](https://github.com/Azure/azure-dev/pull/11191) |
| Unmapped Activity | 25 | 19 | 44 | 1 | 0 | [Add content for third December 2026 publish](https://github.com/MicrosoftDocs/sysinternals/pull/1044); [Add Learn samples front matter to scenario READMEs](https://github.com/microsoft/Agent365-Samples/pull/367); [Fix PsExec article link](https://github.com/MicrosoftDocs/sysinternals/pull/1045) |
| .NET | 19 | 12 | 33 | 0 | 0 | [Fix query filter coalesce evaluation for context properties](https://github.com/dotnet/efcore/pull/39857); [Count NULL as a value in Distinct().Count() over a grouping](https://github.com/dotnet/efcore/pull/39766); [Skip missing props imports during VS insertion](https://github.com/dotnet/roslyn/pull/86855) |
| Microsoft Graph | 15 | 8 | 21 | 5 | 0 | [@microsoft/kiota-serialization-text: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-text%401.0.0-preview.117); [@microsoft/kiota-serialization-multipart: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-multipart%401.0.0-preview.117); [@microsoft/kiota-serialization-json: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-json%401.0.0-preview.117) |
| Identity | 14 | 4 | 15 | 0 | 0 | [Assistive agent policies in Conditional Access guidance (#14889)](https://github.com/MicrosoftDocs/entra-docs/commit/56bebdbe25897ea88e01248bc53086bd4af3085d); [Document entitlement management delegated role assignment limits (#15…](https://github.com/MicrosoftDocs/entra-docs/commit/369ba22bd95e273aa02443d85f48b061bbc630f9); [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/ec5935d7b6106652a059322bdcddc71a1130f136) |
| Developer Tools | 5 | 1 | 5 | 0 | 0 | [Add common AI developer scenario guidance across guides, best practices, FAQ, and prompts](https://github.com/microsoft/vscode-docs/pull/10925); [Add cetra to the OpenTelemetry observability backends](https://github.com/microsoft/vscode-docs/pull/10870); [Restructure OpenTelemetry monitoring guide with tabs](https://github.com/microsoft/vscode-docs/pull/10923) |
| Microsoft 365 | 2 | 6 | 9 | 0 | 1 | [[Admin] Restrict credential exposure and script execution in npm audit automation](https://github.com/OfficeDev/Office-Add-in-samples/pull/1660); [[All hosts] Reorganize Excel custom function samples and complete the sample catalog](https://github.com/OfficeDev/Office-Add-in-samples/pull/1659) |
| PowerShell | 2 | 1 | 3 | 0 | 0 | [Enable PR builds in release branches](https://github.com/microsoft/winget-cli/pull/6760); [Ignore .copilot directory used for personal kits](https://github.com/microsoft/winget-cli/pull/6737) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | [Security-related change: Close remaining security gaps in the public repository](https://github.com/Azure-Samples/ARGUS/pull/70) |
| 2 | [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [Release activity: [Cosmos] Update changelog for release](https://github.com/Azure/azure-sdk-for-python/pull/50437) |
| 3 | [Azure/azure-dev](https://github.com/Azure/azure-dev) | [Release activity: Prepare azd v1.41.0 release changelog](https://github.com/Azure/azure-dev/pull/11191) |
| 4 | [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [Release activity: azure_core_macros@1.0.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_core_macros%401.0.1) |
| 5 | [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | [Release activity: @microsoft/kiota-serialization-text: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-text%401.0.0-preview.117) |
| 6 | [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | [Release activity: Azure Sandbox v6.5.2](https://github.com/Azure-Samples/azuresandbox/releases/tag/v6.5.2) |
| 7 | [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | [Release activity: v1.2.3](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.3) |
| 8 | [microsoft/winget-cli](https://github.com/microsoft/winget-cli) | [Release activity: Enable PR builds in release branches](https://github.com/microsoft/winget-cli/pull/6760) |

## Noise and Automation

- 83 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure/azure-sdk, microsoft/contoso-real-estate-power-platform, Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart, MicrosoftDocs/fabric-docs, MicrosoftDocs/azure-docs.
- Noise mix: Dependency: 33, Docs: 30, SDK: 8, CI/Infra: 7, Release: 5.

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
| Repos counted | 143 |
| Repos enriched | 88 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 150 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 143 | docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 138 | docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 132 | human-authored, product:Azure AI, release, release-language, samples, watchlist |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | 128 | docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, release-language, watchlist |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 128 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 126 | human-authored, release, release-language, samples, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 124 | docs, human-authored, product:Azure AI, product:Azure SDK, release, watchlist |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 117 | docs, human-authored, release, watchlist |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 117 | human-authored, product:Azure AI, release, samples, watchlist |
| [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | 114 | human-authored, release-language, samples, security, watchlist |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 109 | docs, human-authored, product:Azure AI, release-language, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 100 | docs, human-authored, product:Azure SDK, watchlist |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 100 | human-authored, product:Azure AI, product:Azure SDK, samples, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 150 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 143 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: agent, release, sdk |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 138 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: azure ai, release, sdk |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 132 | products: Azure AI; orgs: Azure; keywords: foundry, release |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | 128 | products: Microsoft Graph, Azure SDK; keywords: graph, kiota, release, sdk |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 128 | products: Azure SDK; orgs: Azure; keywords: release, sdk |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 126 | keywords: release |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 124 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: agent, sdk |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 117 | orgs: Azure |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 117 | products: Azure AI; keywords: foundry |
| [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | 114 | keywords: release, security |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 109 | products: Azure AI; repos: microsoft/vscode-docs; keywords: agent |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | orgs: MicrosoftDocs |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 100 | products: Azure SDK; orgs: MicrosoftDocs; keywords: sdk |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 100 | products: Azure AI, Azure SDK; keywords: agent, sdk |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_core_macros@1.0.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_core_macros%401.0.1) | `2026-12-16T03:14:04Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | [@microsoft/kiota-serialization-text: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-text%401.0.0-preview.117) | `2026-12-16T00:36:07Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | [@microsoft/kiota-serialization-multipart: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-multipart%401.0.0-preview.117) | `2026-12-16T00:36:06Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | [@microsoft/kiota-serialization-json: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-json%401.0.0-preview.117) | `2026-12-16T00:36:05Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | [@microsoft/kiota-serialization-form: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-form%401.0.0-preview.117) | `2026-12-16T00:36:04Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | [@microsoft/kiota-http-fetchlibrary: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-http-fetchlibrary%401.0.0-preview.117) | `2026-12-16T00:36:02Z` |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | [Azure Sandbox v6.5.2](https://github.com/Azure-Samples/azuresandbox/releases/tag/v6.5.2) | `2026-12-15T23:01:35Z` |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | [v1.2.3](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.3) | `2026-12-15T22:17:39Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-springboot_0.1.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-springboot_0.1.0) | `2026-12-15T22:13:33Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Windows365.ServiceConnector_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Windows365.ServiceConnector_1.0.0-beta.1) | `2026-12-15T21:25:12Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | [Azure SRE Agent (v16 preview)](https://github.com/microsoft/finops-toolkit/releases/tag/v16-preview) | `2026-12-15T17:49:51Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release v5.1030.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1030.0) | `2026-12-15T17:04:39Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-azurestackhci_8.3.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-azurestackhci_8.3.0) | `2026-12-15T12:02:26Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/azurestackhci/armazurestackhci/v3.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/azurestackhci/armazurestackhci/v3.3.0) | `2026-12-15T10:58:55Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-azurestackhci_4.3.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-azurestackhci_4.3.0) | `2026-12-15T10:49:54Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-paloaltonetworksngfw_2.0.0-beta.2](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-paloaltonetworksngfw_2.0.0-beta.2) | `2026-12-15T10:21:58Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/paloaltonetworksngfw/armpanngfw/v2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/paloaltonetworksngfw/armpanngfw/v2.1.0-beta.1) | `2026-12-15T10:19:10Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-napsteromniagentapi_1.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-napsteromniagentapi_1.0.0) | `2026-12-15T10:19:01Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/napsteromniagentapi/armnapsteromniagentapi/v1.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/napsteromniagentapi/armnapsteromniagentapi/v1.0.0) | `2026-12-15T10:19:00Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-napsteromniagentapi_1.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-napsteromniagentapi_1.0.0) | `2026-12-15T09:06:12Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-loganalytics_14.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-loganalytics_14.1.0) | `2026-12-15T09:05:00Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Compute_1.19.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Compute_1.19.1) | `2026-12-15T08:12:26Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-purestorageblock_1.1.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-purestorageblock_1.1.0) | `2026-12-15T08:09:03Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-sphere_1.2.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-sphere_1.2.0) | `2026-12-15T07:53:00Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-networkcloud_2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-networkcloud_2.1.0-beta.1) | `2026-12-15T07:40:03Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 2 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 6 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 63 |
| samples | 23 |
| training | 2 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| microsoft | 24 |
| MicrosoftDocs | 18 |
| Azure | 16 |
| dotnet | 11 |
| Azure-Samples | 7 |
| microsoftgraph | 6 |
| OfficeDev | 5 |
| MicrosoftLearning | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 150 | docs | 38 | 5 | `2026-12-16T02:42:09Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 143 | docs | 18 | 2 | `2026-12-16T06:37:14Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 138 | docs | 13 | 4 | `2026-12-16T05:55:03Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 132 | samples | 7 | 1 | `2026-12-16T04:35:16Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 128 | docs | 3 | 1 | `2026-12-16T06:28:51Z` |
| [microsoft/kiota-typescript](https://github.com/microsoft/kiota-typescript) | 128 | docs | 3 | 5 | `2026-12-16T00:32:08Z` |
| [Azure-Samples/azuresandbox](https://github.com/Azure-Samples/azuresandbox) | 126 | samples | 1 | 1 | `2026-12-15T22:57:13Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 124 | docs | 9 | 4 | `2026-12-16T02:33:48Z` |
| [Azure-Samples/azure-functions-hosted-skills-samples](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples) | 117 | samples | 2 | 1 | `2026-12-15T21:31:13Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 117 | docs | 2 | 1 | `2026-12-15T17:02:54Z` |
| [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | 114 | samples | 4 | 0 | `2026-12-15T10:33:49Z` |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 109 | docs | 24 | 0 | `2026-12-15T23:59:44Z` |
| [Azure-Samples/azure-finops-agent](https://github.com/Azure-Samples/azure-finops-agent) | 100 | samples | 48 | 0 | `2026-12-15T21:55:09Z` |
| [MicrosoftDocs/azure-docs-sdk-java](https://github.com/MicrosoftDocs/azure-docs-sdk-java) | 100 | docs | 27 | 0 | `2026-12-16T01:52:43Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | docs | 25 | 0 | `2026-12-16T06:07:34Z` |
| [MicrosoftDocs/azure-compute-docs](https://github.com/MicrosoftDocs/azure-compute-docs) | 95 | docs | 10 | 0 | `2026-12-15T23:03:44Z` |
| [dotnet/docs](https://github.com/dotnet/docs) | 93 | docs | 8 | 0 | `2026-12-15T22:58:10Z` |
| [Azure/sap-automation-qa](https://github.com/Azure/sap-automation-qa) | 93 | docs | 8 | 0 | `2026-12-15T12:52:25Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs | 15 | 0 | `2026-12-16T06:12:19Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 89 | samples | 4 | 0 | `2026-12-15T15:52:00Z` |

## Repository Details

### Azure-Samples/azure-finops-agent (48 commit(s), signal 100)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Make consent, evidence coverage and report delivery reliable across c…](https://github.com/Azure-Samples/azure-finops-agent/commit/3f14e43d2639b96af4fe37734069b9671558d91d) - `2026-12-15T21:55:09Z` - alfarahn (@alfarahn)
- [Order the dependency entries as they happened](https://github.com/Azure-Samples/azure-finops-agent/commit/b80ab62534d94347221c20fb07129a0590e63887) - `2026-12-15T17:28:45Z` - alfarahn (@alfarahn)
- [Merge branch 'chore/merge-dependabot-2' into integrate/final](https://github.com/Azure-Samples/azure-finops-agent/commit/36557f8dd61c4853a7e0223ed6afd8a8a8538c9a) - `2026-12-15T17:27:36Z` - alfarahn (@alfarahn)
- [Close the remaining session and token gaps the second review named](https://github.com/Azure-Samples/azure-finops-agent/commit/453829d048ca89cf66ede5f07e462aa2947f7d65) - `2026-12-15T17:27:25Z` - alfarahn (@alfarahn)
- [Merge pull request #188 from Azure-Samples/dependabot/nuget/tests/Das…](https://github.com/Azure-Samples/azure-finops-agent/commit/5399d936a45620d2d0874315712980b8b4c689a0) - `2026-12-15T17:17:45Z` - alfarahn (@alfarahn) - PR: [Bump Microsoft.NET.Test.Sdk and xunit.runner.visualstudio](https://github.com/Azure-Samples/azure-finops-agent/pull/188)

### Azure/azure-sdk-for-java (38 commit(s), signal 150)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [com.azure.resourcemanager+azure-resourcemanager-purestorageblock_1.1.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-purestorageblock_1.1.0) - `2026-12-15T08:09:03Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-sphere_1.2.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-sphere_1.2.0) - `2026-12-15T07:53:00Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-machinelearning_2.1.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-machinelearning_2.1.0) - `2026-12-15T07:37:54Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-iotoperations_1.3.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-iotoperations_1.3.0) - `2026-12-15T07:32:38Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-frontdoor_1.2.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-frontdoor_1.2.0) - `2026-12-15T07:28:09Z`
- [Restore PR changelog dependencies from Azure Artifacts (#51608)](https://github.com/Azure/azure-sdk-for-java/commit/4c5ec28893051498ae5163944e88fc07f8bbf465) - `2026-12-16T02:42:09Z` - vcolin7 (@vcolin7) - PR: [Fix PR changelog validation when PSGallery isn't registered](https://github.com/Azure/azure-sdk-for-java/pull/51608)
- [December 2026 Patches Mergeback  (#51660)](https://github.com/Azure/azure-sdk-for-java/commit/3acea600d24c8427163ad020bdcb759116d9c4ea) - `2026-12-15T21:41:22Z` - Jair Myree (@jairmyree) - PR: [December 2026 Patches Mergeback](https://github.com/Azure/azure-sdk-for-java/pull/51660)
- [Increment Azure Stack HCI VM and Desktop Virtualization versions (#51…](https://github.com/Azure/azure-sdk-for-java/commit/b99892540603b0bae4e01cb0ba815ed9dd4f0781) - `2026-12-15T20:05:42Z` - Weidong Xu (@weidongxu-microsoft) - PR: [Increment Azure Stack HCI VM and Desktop Virtualization versions](https://github.com/Azure/azure-sdk-for-java/pull/51685)
- [[Cosmos] Bring the v5 SDK foundation to main (#51537)](https://github.com/Azure/azure-sdk-for-java/commit/d4b5d2b09e7a7dc8ec9f2ccf63e8e77d6dade611) - `2026-12-15T19:42:42Z` - Bhaskar Mallapragada (@mbhaskar) - PR: [[Cosmos] Bring the v5 SDK foundation to main](https://github.com/Azure/azure-sdk-for-java/pull/51537)
- [Increment package versions for netapp auto-releases (#51694)](https://github.com/Azure/azure-sdk-for-java/commit/2a76f80f53bea79024969234b58c995d6f502801) - `2026-12-15T18:00:53Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for netapp auto-releases](https://github.com/Azure/azure-sdk-for-java/pull/51694)

### dotnet/runtime (32 commit(s), signal 65)

Tags: `docs, human-authored`

- [Treat CEE_JMP as invalid IL on NativeAOT WASM (#139330)](https://github.com/dotnet/runtime/commit/186118f71074b018a6913bfe94fa450077e45522) - `2026-12-16T06:24:38Z` - Michal Strehovský (@MichalStrehovsky) - PR: [Treat CEE_JMP as invalid IL on NativeAOT WASM](https://github.com/dotnet/runtime/pull/139330)
- [Fix DCS_InvalidKnownTypeInCollectibleALC on ReadyToRun test legs (#13…](https://github.com/dotnet/runtime/commit/9feed59837799cddd434f8d0e491311169a47fdc) - `2026-12-16T05:23:42Z` - unity-christianb (@unity-christianb) - PR: [Fix DCS_InvalidKnownTypeInCollectibleALC on ReadyToRun test legs](https://github.com/dotnet/runtime/pull/139245)
- [Reject empty paths in NativeLibrary.Load(string) and TryLoad(string) …](https://github.com/dotnet/runtime/commit/c86785119bc076c31e0dbf9d1cec3d9696dfe44f) - `2026-12-16T02:28:59Z` - Adeel Mujahid (@am11) - PR: [Reject empty paths in NativeLibrary.Load(string) and TryLoad(string)](https://github.com/dotnet/runtime/pull/139378)
- [Take the JIT off the PAL (#139314)](https://github.com/dotnet/runtime/commit/9e751d0d54d49d62190eac78585fba6fefe8ffaf) - `2026-12-16T01:42:19Z` - Adeel Mujahid (@am11) - PR: [Take the JIT off the PAL](https://github.com/dotnet/runtime/pull/139314)
- [Replace CoreCLR eventing Python scripts with C# (#137468)](https://github.com/dotnet/runtime/commit/b7df026a0abf91e659e0b9f024856d49c1142ab3) - `2026-12-16T01:40:22Z` - Adeel Mujahid (@am11) - PR: [Replace CoreCLR eventing Python scripts with C#](https://github.com/dotnet/runtime/pull/137468)

### MicrosoftDocs/azure-docs-sdk-java (27 commit(s), signal 100)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/bf7f9fb0dec70a4add4c82cbaa21ab46322903d3) - `2026-12-16T01:52:43Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/35d1a15924d6409947a30f63c433ad4df26b18bb) - `2026-12-15T23:40:40Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/02b47b373cdbe7b84779f1c092401e051a93ceb4) - `2026-12-15T17:31:24Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/5aca57064c06d475d276303795ea6845beb492c5) - `2026-12-15T12:09:02Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/afc569856f3a7113228a01e1b5580c89fbf5fdb1) - `2026-12-15T11:56:56Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/fabric-docs (25 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3609 from MicrosoftDocs/main639329980381076647syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/42f65b31c07ab969ccd9ec9e34b8052ae7872c1c) - `2026-12-16T06:07:34Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3609)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/98c8b580d279eaf017bd2b5259c0dfd73b29d009) - `2026-12-16T06:07:15Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3609)
- [Merge pull request #17862 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/34da3fe00b62902889ff0a44a5c74cccfac0f140) - `2026-12-16T06:03:36Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3609)
- [Merge pull request #17860 from matt1883/matt1883-iceberg-virtualizati…](https://github.com/MicrosoftDocs/fabric-docs/commit/393f7627e15b01f1ffb85e13f8720c8879683130) - `2026-12-16T00:42:25Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3609)
- [Merge pull request #17828 from sukkaur/sukkaur-patch-301395](https://github.com/MicrosoftDocs/fabric-docs/commit/fd242f23283afc3db962b0667e36df01e28f6cb5) - `2026-12-16T00:35:51Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3609)

### microsoft/vscode-docs (24 commit(s), signal 109)

Tags: `docs, human-authored, product:Azure AI, release-language, watchlist`

- [Merge pull request #10925 from microsoft/ntrogh/agents/ai-developer-s…](https://github.com/microsoft/vscode-docs/commit/6adfbc86c33b569c89cba8e2bb3179b001867c73) - `2026-12-15T23:59:44Z` - Nick Trogh (@ntrogh) - PR: [Add common AI developer scenario guidance across guides, best practices, FAQ, and prompts](https://github.com/microsoft/vscode-docs/pull/10925)
- [Restructure OpenTelemetry monitoring guide with tabs (#10923)](https://github.com/microsoft/vscode-docs/commit/047e8d18f1eb93f997ba73b7751e7f1ff74e2331) - `2026-12-15T23:59:21Z` - Nick Trogh (@ntrogh) - PR: [Restructure OpenTelemetry monitoring guide with tabs](https://github.com/microsoft/vscode-docs/pull/10923)
- [Add common AI developer scenario guidance across guides, best practic…](https://github.com/microsoft/vscode-docs/commit/8699ebb034e526a445bde816e839950b6108921f) - `2026-12-15T23:08:31Z` - Nick Trogh (@ntrogh) - PR: [Add common AI developer scenario guidance across guides, best practices, FAQ, and prompts](https://github.com/microsoft/vscode-docs/pull/10925)
- [Add cetra to the OpenTelemetry observability backends (#10870)](https://github.com/microsoft/vscode-docs/commit/ad279a017b798665e16bdd35f5f955356b457c23) - `2026-12-15T21:06:54Z` - Sebastien Chapuis (@sebastiencs) - PR: [Add cetra to the OpenTelemetry observability backends](https://github.com/microsoft/vscode-docs/pull/10870)
- [Update PAT retirement date and minimum vsce version (#10913)](https://github.com/microsoft/vscode-docs/commit/f1c34a07af0e4ebe474548c7d782d25c68f342a4) - `2026-12-15T20:14:37Z` - Ayush Raj (@Ayush41) - PR: [Update global PAT retirement date and minimum vsce version for --oidc](https://github.com/microsoft/vscode-docs/pull/10913)

### Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart (20 commit(s), signal 35)

Tags: `bot-only, dependency-noise, product:Azure SDK, samples, watchlist`

- [Bump Azure/setup-azd from 2.4.0 to 2.4.1 (#278)](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/commit/24df219dba973652df61ed91c22f63fbad392ddc) - `2026-12-15T12:15:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Azure/setup-azd from 2.4.0 to 2.4.1](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/pull/278)
- [Bump github/codeql-action/init from 4.38.0 to 4.39.5 (#277)](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/commit/5f051f3460f3aa605db41081ef9a086536a494a0) - `2026-12-15T12:15:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/codeql-action/init from 4.38.0 to 4.39.5](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/pull/277)
- [Bump github/codeql-action/autobuild from 4.38.0 to 4.39.5 (#276)](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/commit/fca76d7ec23d1e3e82db1bdcf49810c8d031cdc7) - `2026-12-15T12:15:23Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/codeql-action/autobuild from 4.38.0 to 4.39.5](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/pull/276)
- [Bump github/codeql-action/analyze from 4.38.0 to 4.39.5 (#275)](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/commit/ccdde70f0fc11c813e5d6ffa736616f637e02879) - `2026-12-15T12:15:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/codeql-action/analyze from 4.38.0 to 4.39.5](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/pull/275)
- [Bump terser from 5.48.0 to 5.51.4 in /src/api (#274)](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/commit/49c01f1799ca5ee4ab2e1dbf47d762c220b8c96f) - `2026-12-15T12:15:07Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump terser from 5.48.0 to 5.51.4 in /src/api](https://github.com/Azure-Samples/app-service-javascript-sap-cloud-sdk-quickstart/pull/274)

### Azure/azure-sdk-for-net (18 commit(s), signal 143)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist`

- Release: [Azure.ResourceManager.Windows365.ServiceConnector_1.0.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Windows365.ServiceConnector_1.0.0-beta.1) - `2026-12-15T21:25:12Z`
- Release: [Azure.ResourceManager.Compute_1.19.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Compute_1.19.1) - `2026-12-15T08:12:26Z`
- [[AgentServer] Reference released Core 1.0.0 package from Invocations …](https://github.com/Azure/azure-sdk-for-net/commit/f6721c30bc1f67c8487932573112bbf798e6edc0) - `2026-12-16T06:37:14Z` - Shiva S (@Shivakishore14) - PR: [[AgentServer] Reference released Core 1.0.0 package from Invocations and Responses](https://github.com/Azure/azure-sdk-for-net/pull/65685)
- [[AgentServer] Add native A2A hosting adapter for .NET (#64283)](https://github.com/Azure/azure-sdk-for-net/commit/64d2be6a5dffe1e9455427885be899b790be9cad) - `2026-12-16T05:10:32Z` - Hameed Kunkanoor (@Hameedkunkanoor) - PR: [[AgentServer] Add native A2A hosting adapter for .NET](https://github.com/Azure/azure-sdk-for-net/pull/64283)
- [Update UnbrandedGeneratorVersion to 1.0.0-alpha.20261215.9 (#65715)](https://github.com/Azure/azure-sdk-for-net/commit/ee47419ac789c16a71091d3a36faa7d2f560a561) - `2026-12-16T05:06:06Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update UnbrandedGeneratorVersion to 1.0.0-alpha.20261215.9](https://github.com/Azure/azure-sdk-for-net/pull/65715)
- [Update azure-typespec/http-client-csharp version to prerelease 1.0.0-…](https://github.com/Azure/azure-sdk-for-net/commit/0c8898bf923c92b1912c34349a87c9db8b9ae20f) - `2026-12-16T05:05:18Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update azure-typespec/http-client-csharp version to prerelease 1.0.0-alpha.20261215.3](https://github.com/Azure/azure-sdk-for-net/pull/65699)
- [Increment version for core releases (#65697)](https://github.com/Azure/azure-sdk-for-net/commit/8e6d0a7f715a16e21cbaa8606a8ff30a2b9b4117) - `2026-12-15T23:00:30Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for core releases](https://github.com/Azure/azure-sdk-for-net/pull/65697)

### microsoft/onnxruntime (18 commit(s), signal 58)

Tags: `human-authored, samples`

- [[CUDA] Optimize DynamicSparseAttention INT8 decode/hot-cache copy and…](https://github.com/microsoft/onnxruntime/commit/cb88c1a811639d20ad8c353a253c7a1cc8438aae) - `2026-12-16T01:59:08Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA] Optimize DynamicSparseAttention INT8 decode/hot-cache copy and HyperConnection HC8 decode](https://github.com/microsoft/onnxruntime/pull/34564)
- [[WebGPU] Two-stage parallel reduction for InstanceNorm and ReduceShar…](https://github.com/microsoft/onnxruntime/commit/c3dabb94a3c291ff6d599150935c60b153059b87) - `2026-12-16T01:58:35Z` - Robin Lobel (@divideconcept) - PR: [[WebGPU] Two-stage parallel reduction for InstanceNorm and ReduceShared](https://github.com/microsoft/onnxruntime/pull/34524)
- [[CUDA][QMoE] Balance homogeneous 4-byte STRP admission and honor acti…](https://github.com/microsoft/onnxruntime/commit/578495c9695ec6ec54a18c35379ec62278f93dc7) - `2026-12-16T01:57:02Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA][QMoE] Balance homogeneous 4-byte STRP admission and honor active_rows in SpeculativePrefixCommit](https://github.com/microsoft/onnxruntime/pull/34551)
- [[CUDA] Add SM100-family support to Windows ARM64 CUDA 13 packages (#3…](https://github.com/microsoft/onnxruntime/commit/a3d7ec7c395eba1b875007cec93903b2ef5e5ba8) - `2026-12-16T01:56:34Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA] Add SM100-family support to Windows ARM64 CUDA 13 packages](https://github.com/microsoft/onnxruntime/pull/34603)
- [[CPU/MLAS] Parallelize and speed up MatMulNBits::PrePack on x86-64 (#…](https://github.com/microsoft/onnxruntime/commit/277665542286451e7ccf50d054c4dc4cf6670725) - `2026-12-16T00:18:11Z` - poojapatel45 (@poojapatel45) - PR: [[CPU/MLAS] Parallelize and speed up MatMulNBits::PrePack on x86-64](https://github.com/microsoft/onnxruntime/pull/34595)

### microsoft/contoso-real-estate-power-platform (17 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [chore(deps-dev): bump @tootallnate/once in /src/controls/image-grid-p…](https://github.com/microsoft/contoso-real-estate-power-platform/commit/4c4de45161d8f87d7945ed60ccf798a2cfb241cf) - `2026-12-15T18:34:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump @tootallnate/once from 2.0.0 to 2.0.1 in /src/controls/image-grid-pcf](https://github.com/microsoft/contoso-real-estate-power-platform/pull/73)
- [chore(deps-dev): bump @babel/plugin-transform-modules-systemjs (#74)](https://github.com/microsoft/contoso-real-estate-power-platform/commit/c0023a74ecae2acf6bfa83c31a029c4eefacfc92) - `2026-12-15T18:34:15Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump @babel/plugin-transform-modules-systemjs from 7.25.9 to 7.29.18 in /src/controls/image-grid-pcf](https://github.com/microsoft/contoso-real-estate-power-platform/pull/74)
- [chore(deps-dev): bump follow-redirects in /src/controls/image-grid-pc…](https://github.com/microsoft/contoso-real-estate-power-platform/commit/370561a8eaf44ea87ca06762a2ba8ebf47a7527f) - `2026-12-15T18:34:06Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump follow-redirects from 1.15.9 to 1.16.3 in /src/controls/image-grid-pcf](https://github.com/microsoft/contoso-real-estate-power-platform/pull/75)
- [chore(deps): bump lodash in /src/portal/PortalReactUI (#76)](https://github.com/microsoft/contoso-real-estate-power-platform/commit/575dccbb67ee418c0eb79f244b36d1778c06487d) - `2026-12-15T18:33:58Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump lodash from 4.17.21 to 4.18.1 in /src/portal/PortalReactUI](https://github.com/microsoft/contoso-real-estate-power-platform/pull/76)
- [chore(deps-dev): bump webpack in /src/portal/portal-react-ui (#22)](https://github.com/microsoft/contoso-real-estate-power-platform/commit/b8d5a42875b248f34ddecaae93c15c188c0bac18) - `2026-12-15T18:30:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump webpack from 5.96.1 to 5.105.0 in /src/portal/portal-react-ui](https://github.com/microsoft/contoso-real-estate-power-platform/pull/22)

### MicrosoftDocs/azure-docs (15 commit(s), signal 90)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/009fa7cad7f1a9dea0ccbe7e664fcd008834d92e) - `2026-12-16T06:12:19Z` - Learn Build Service GitHub App
- [Merge pull request #323738 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/c2037476efe1cd6a7b16c3fe72cff30761d80f52) - `2026-12-16T06:08:53Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323736 from weng5e/weng5e/managed-grafana-private…](https://github.com/MicrosoftDocs/azure-docs/commit/a33d25e13af57afdb3d587f4efd8a4744e8d8e29) - `2026-12-16T05:34:38Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #323735 from ivapplyr/patch-56](https://github.com/MicrosoftDocs/azure-docs/commit/14450b173dc01b0bd9091c7b95c33875545b2042) - `2026-12-16T05:29:29Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Revise warning message for ASG private endpoints](https://github.com/MicrosoftDocs/azure-docs/commit/b34a58a8f6bbc548b84f023fbf611b7a1ef2cf95) - `2026-12-16T05:17:41Z` - Ivens Applyrs (@ivapplyr)

### Azure/azure-sdk-for-python (13 commit(s), signal 138)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist`

- Release: [azure-mgmt-azurestackhci_8.3.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-azurestackhci_8.3.0) - `2026-12-15T12:02:26Z`
- Release: [azure-mgmt-napsteromniagentapi_1.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-napsteromniagentapi_1.0.0) - `2026-12-15T09:06:12Z`
- Release: [azure-mgmt-loganalytics_14.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-loganalytics_14.1.0) - `2026-12-15T09:05:00Z`
- Release: [azure-mgmt-resource-deploymentstacks_1.0.1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-resource-deploymentstacks_1.0.1) - `2026-12-15T07:33:29Z`
- [[Cosmos] Update changelog for release (#50437)](https://github.com/Azure/azure-sdk-for-python/commit/1d1e7240d3a42f4bcfb38ba60d70d1b33e218c9b) - `2026-12-16T05:55:03Z` - Simon Moreno (@simorenoh) - PR: [[Cosmos] Update changelog for release](https://github.com/Azure/azure-sdk-for-python/pull/50437)
- [[azure-ai-projects] Drop preview header from prompt and endpoint eval…](https://github.com/Azure/azure-sdk-for-python/commit/384e47d3b3b95ca004a491863638ddb0d824f52f) - `2026-12-15T22:44:27Z` - aprilk-ms (@aprilk-ms) - PR: [[azure-ai-projects] Drop preview header from prompt and endpoint evaluator samples](https://github.com/Azure/azure-sdk-for-python/pull/50408)
- [Avoid plaintext sensitive prints in exporter samples (#50436)](https://github.com/Azure/azure-sdk-for-python/commit/45b53f0f77c20caa8b29ad68c674a5241910d7f9) - `2026-12-15T22:29:14Z` - Radhika Gupta (@rads-1996) - PR: [Avoid plaintext sensitive prints in exporter samples](https://github.com/Azure/azure-sdk-for-python/pull/50436)
- [[Cosmos] Preserve query scope across topology recovery (#50379)](https://github.com/Azure/azure-sdk-for-python/commit/4f5f0a9c0e6062684a518f1e42256c9a0c3b5727) - `2026-12-15T21:57:33Z` - Simon Moreno (@simorenoh) - PR: [[Cosmos] Preserve query scope across topology recovery](https://github.com/Azure/azure-sdk-for-python/pull/50379)
- [Feature/azure ai projects/vnext (#50434)](https://github.com/Azure/azure-sdk-for-python/commit/e73036296b897ed5b14aca37af4efe3c9ac66992) - `2026-12-15T19:29:36Z` - Howie Leung (@howieleung) - PR: [Feature/azure ai projects/vnext](https://github.com/Azure/azure-sdk-for-python/pull/50434)

### dotnet/efcore (13 commit(s), signal 88)

Tags: `docs, human-authored, watchlist`

- [Count NULL as a value in Distinct().Count() over a grouping (#39766)](https://github.com/dotnet/efcore/commit/2f7836b78bbb9320be7f9a7127d5f6022070f755) - `2026-12-16T05:04:22Z` - SERAG AHMED (@seragAhmed) - PR: [Count NULL as a value in Distinct().Count() over a grouping](https://github.com/dotnet/efcore/pull/39766)
- [Throw for change-tracking proxy properties whose setters cannot be ov…](https://github.com/dotnet/efcore/commit/8827462f9c8403a3897cc863358b3a7e56c82b3f) - `2026-12-16T00:35:35Z` - Arthur Vickers (@ajcvickers) - PR: [Throw for change-tracking proxy properties whose setters cannot be overridden](https://github.com/dotnet/efcore/pull/39592)
- [Fix query filter coalesce evaluation for context properties (#39857)](https://github.com/dotnet/efcore/commit/3b801cbb8c1dce394f6b3803fd6aa66a65ad2f02) - `2026-12-16T00:17:05Z` - S.H Jeong (@z0rimo) - PR: [Fix query filter coalesce evaluation for context properties](https://github.com/dotnet/efcore/pull/39857)
- [Escape table names in SQL Server temporal table migration SQL (#39854)](https://github.com/dotnet/efcore/commit/3dc197b4eeb2b6243bdd062a8f3be2adb8acdcd8) - `2026-12-15T22:32:59Z` - İlker amca (@ilkertskn) - PR: [Escape table names in SQL Server temporal table migration SQL](https://github.com/dotnet/efcore/pull/39854)
- [Bump Testcontainers.CosmosDb from 4.16.0 to 4.17.0 (#39864)](https://github.com/dotnet/efcore/commit/0441d14e440485af64ba25787b8b51e7a2f557bf) - `2026-12-15T22:31:51Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Testcontainers.CosmosDb from 4.16.0 to 4.17.0](https://github.com/dotnet/efcore/pull/39864)

### Azure/azure-sdk (11 commit(s), signal 46)

Tags: `bot-only, docs, product:Azure SDK, release-language, watchlist`

- [Update package index with latest published versions (#10509)](https://github.com/Azure/azure-sdk/commit/e17ede86eea7bb18dada8ea9c2d931fcdd554227) - `2026-12-15T21:14:02Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/Azure/azure-sdk/pull/10509)
- [python release notes for the 2026-12 release (#10451)](https://github.com/Azure/azure-sdk/commit/df8b6ddaafd74083488e2a1019e4f9f0377c2052) - `2026-12-15T21:13:23Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [python release notes for the 2026-12 release](https://github.com/Azure/azure-sdk/pull/10451)
- [go release notes for the 2027-01 release (#10506)](https://github.com/Azure/azure-sdk/commit/339b4f0acd1dd7a98d79a8e9fb15bcf66c8a22e6) - `2026-12-15T18:23:14Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [go release notes for the 2027-01 release](https://github.com/Azure/azure-sdk/pull/10506)
- [python release notes for the 2027-01 release (#10508)](https://github.com/Azure/azure-sdk/commit/fe86ad31e8bf63b3631233d40686340086a344e0) - `2026-12-15T18:23:07Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [python release notes for the 2027-01 release](https://github.com/Azure/azure-sdk/pull/10508)
- [java release notes for the 2027-01 release (#10507)](https://github.com/Azure/azure-sdk/commit/c67625cd88d33ec62bc91b9894edbe7b093d5ced) - `2026-12-15T18:22:55Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [java release notes for the 2027-01 release](https://github.com/Azure/azure-sdk/pull/10507)

### MicrosoftDocs/azure-compute-docs (10 commit(s), signal 95)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/4f75f1601cdde1cef9eb2bcfc807ceb888b86c3a) - `2026-12-15T23:03:44Z` - Learn Build Service GitHub App
- [Merge pull request #4501 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-compute-docs/commit/356cd6bffdeb7ced3ca2bdf4d596e57e0442dc02) - `2026-12-15T23:02:33Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Revise OS versions for GPU-accelerated VM overview (#4500)](https://github.com/MicrosoftDocs/azure-compute-docs/commit/42233c6eed12baa74d9aac98537bcf7a05274125) - `2026-12-15T22:56:56Z` - Timileyin Adebisi (@Timileyin5)
- [updating link reliability article (#4027)](https://github.com/MicrosoftDocs/azure-compute-docs/commit/3f02f5f3dcc31e8a41e56faa6001d3aaff1fb339) - `2026-12-15T22:51:56Z` - Niall Glynn (@glynnniall)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/7bffa517618e05279fa72dc59ab77f80023105f5) - `2026-12-15T14:07:33Z` - Learn Build Service GitHub App

### MicrosoftDocs/sql-docs (10 commit(s), signal 85)

Tags: `docs, human-authored, watchlist`

- [Repo sync for protected branch (#10544)](https://github.com/MicrosoftDocs/sql-docs/commit/2a018a379ceacbfd6711423240220550619b29d9) - `2026-12-15T19:02:04Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/sql-docs/pull/10544)
- [Merge pull request #10545 from MicrosoftDocs/main639329567318020294sy…](https://github.com/MicrosoftDocs/sql-docs/commit/a2dee47af3f25a32de3b9698b29a167945639f47) - `2026-12-15T19:00:48Z` - Jason Howell (@JasonWHowell) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/sql-docs/pull/10545)
- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/ad9fda0997aafb3ed38f78e3b341e338587b34bd) - `2026-12-15T18:38:48Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/sql-docs/pull/10545)
- [Merge pull request #39014 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/a65988f33ad8b5ed0e0f4e5816a36ad2e1d92b21) - `2026-12-15T18:36:30Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/sql-docs/pull/10545)
- [State the pre-2016 default of TARGET_RECOVERY_TIME correctly (#10505)](https://github.com/MicrosoftDocs/sql-docs/commit/afdcdb5013ba15cfe44a99c1faf5703d7b1c2af7) - `2026-12-15T15:44:11Z` - Rudi Bruchez (@rudi-bruchez) - PR: [State the pre-2016 default of TARGET_RECOVERY_TIME correctly](https://github.com/MicrosoftDocs/sql-docs/pull/10505)

### Azure/azure-sdk-for-js (9 commit(s), signal 124)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, watchlist`

- Release: [@azure/arm-azurestackhci_4.3.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-azurestackhci_4.3.0) - `2026-12-15T10:49:54Z`
- Release: [@azure/arm-paloaltonetworksngfw_2.0.0-beta.2](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-paloaltonetworksngfw_2.0.0-beta.2) - `2026-12-15T10:21:58Z`
- Release: [@azure/arm-napsteromniagentapi_1.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-napsteromniagentapi_1.0.0) - `2026-12-15T10:19:01Z`
- Release: [@azure/arm-networkcloud_2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-networkcloud_2.1.0-beta.1) - `2026-12-15T07:40:03Z`
- [[mgmt] add ignoreQueryParameter for cognitiveservices testing files (…](https://github.com/Azure/azure-sdk-for-js/commit/64c72d785101caba44921eee5fb9bf8096b648c3) - `2026-12-16T02:33:48Z` - ZiWei Chen (@kazrael2119) - PR: [[mgmt] add ignoreQueryParameter for cognitiveservices testing files](https://github.com/Azure/azure-sdk-for-js/pull/41019)
- [[mgmt] add ignoreQueryParameter for edgeactions testing files (#41018)](https://github.com/Azure/azure-sdk-for-js/commit/84e2971df239ba9bb7489a8564f1afd51cb5aade) - `2026-12-16T02:17:24Z` - ZiWei Chen (@kazrael2119) - PR: [[mgmt] add ignoreQueryParameter for edgeactions testing files](https://github.com/Azure/azure-sdk-for-js/pull/41018)
- [Upgrade agentic workflows (gh aw v1.4.8) (#41152)](https://github.com/Azure/azure-sdk-for-js/commit/ce5946ad13c2601ee40e2737d3cf6b7cf6825b67) - `2026-12-15T23:09:52Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Upgrade agentic workflows (gh aw v1.4.8)](https://github.com/Azure/azure-sdk-for-js/pull/41152)
- [Remove area-specific PR reviewer workflows and agents (#41150)](https://github.com/Azure/azure-sdk-for-js/commit/d4d31ce9313522af18b889d56d406971092f8c42) - `2026-12-15T18:09:04Z` - Jeff Fisher (@xirzec) - PR: [Remove area-specific PR reviewer workflows and agents](https://github.com/Azure/azure-sdk-for-js/pull/41150)
- [[ai-projects] Upload only regular files from local folders (#41146)](https://github.com/Azure/azure-sdk-for-js/commit/a8e84dea7e5dfc57d397c974115de8e0d8513499) - `2026-12-15T17:36:06Z` - Yeshwanth N (@yeshsurya) - PR: [[ai-projects] Upload only regular files from local folders](https://github.com/Azure/azure-sdk-for-js/pull/41146)

### MicrosoftDocs/azure-docs-sdk-dotnet (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/64ff3430fca94aec399d70eee1a89d55a7528788) - `2026-12-16T02:16:07Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/9134e6002d875e206c1eafc5960771f135b0fd6e) - `2026-12-15T23:49:27Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/544895fa155f22098076cb60ba70096e33d19baa) - `2026-12-15T21:40:23Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/7b513a3f0dc7c27fd21ba0e37bedab0c6f4c03f7) - `2026-12-15T21:17:22Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/c3e717e6087f19734df74f2d8dff1cb4656d5a69) - `2026-12-15T10:08:08Z` - azure-sdk (@azure-sdk)

### microsoftgraph/microsoft-graph-docs-contrib (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Microsoft Graph, watchlist`

- [Merge pull request #10139 from microsoftgraph/main639329789310832190s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/82eeda57d2ae503b97970bf706b0eee921c544d3) - `2026-12-16T00:49:08Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10139)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/f49bd733b14cabc1014fa4955418af47168a83a4) - `2026-12-16T00:48:44Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10139)
- [Merge pull request #30118 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/cf12a7d7b80e6295abd47db4579c964fd4f23f08) - `2026-12-16T00:41:26Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10139)
- [Update delegatedadmincustomer.md (#30108)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/edad4112cc27d828631d485909e841337e629299) - `2026-12-15T23:35:26Z` - Jarbas Horst (@JarbasHorst) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10139)
- [Mark message: reportMessage as available in China (21Vianet) (#29903)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/2669fc07a7969c2663da2ba2ae4194f1046cee72) - `2026-12-15T22:27:19Z` - evarelaMS (@evarelaMS) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10139)

### dotnet/docs (8 commit(s), signal 93)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Document Rust ABI support (#57218)](https://github.com/dotnet/docs/commit/f9040677774478d3e496abfa5f9b58e34c159f4c) - `2026-12-15T22:58:10Z` - Aaron R Robinson (@AaronRobinsonMSFT) - PR: [Document Rust ABI support](https://github.com/dotnet/docs/pull/57218)
- [Include the path-only NativeLibrary overloads in the empty name break…](https://github.com/dotnet/docs/commit/834cbb6ca4c1808ff058fd9c47f5088d6ebec54f) - `2026-12-15T22:29:08Z` - Adeel Mujahid (@am11) - PR: [Include the path-only NativeLibrary overloads in the empty name breaking change](https://github.com/dotnet/docs/pull/57217)
- [Document NativeLibrary empty-name breaking change (#57210)](https://github.com/dotnet/docs/commit/8ca9c245ac6025d1e05213c3d79cef9708da0d61) - `2026-12-15T20:58:11Z` - Bill Wagner (@BillWagner) - PR: [Document NativeLibrary empty-name breaking change](https://github.com/dotnet/docs/pull/57210)
- [Update package index with latest published versions (#57213)](https://github.com/dotnet/docs/commit/50bc40dd68498d98a99c98a18918356f551f642c) - `2026-12-15T20:17:47Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/dotnet/docs/pull/57213)
- [Fix the cached ML.NET estimator chain example (#57208)](https://github.com/dotnet/docs/commit/ff898417a046ac95bed8bd2bf9619f953d7f20aa) - `2026-12-15T13:19:03Z` - John Kennedy (@GrantMeStrength) - PR: [Project Noobie: Fix the ML.NET cached training pipeline example](https://github.com/dotnet/docs/pull/57208)

### Azure/sap-automation-qa (8 commit(s), signal 93)

Tags: `docs, human-authored, product:Microsoft Graph, release-language, watchlist`

- [fix: update SAP-0002 applicability checks and enhance ASCS node crash…](https://github.com/Azure/sap-automation-qa/commit/c3b8e81265174b1c5034547f0b0786af138862ac) - `2026-12-15T12:52:25Z` - hdamecharla (@hdamecharla) - PR: [Release/november 2026](https://github.com/Azure/sap-automation-qa/pull/414)
- [fix: change command to shell for ENSA version check and add debug tas…](https://github.com/Azure/sap-automation-qa/commit/f84830c3c58acf089af5c988a2480cb0d93386a7) - `2026-12-15T12:52:25Z` - Kimmo Forss - PR: [Release/november 2026](https://github.com/Azure/sap-automation-qa/pull/414)
- [fix: add RHEL mapping to OS type in configuration check module](https://github.com/Azure/sap-automation-qa/commit/6ac416208eba2df73f4d580e49bc2a785e9875b3) - `2026-12-15T12:52:25Z` - hdamecharla (@hdamecharla) - PR: [Release/november 2026](https://github.com/Azure/sap-automation-qa/pull/414)
- [fix: enhance SAP-0002 OS/DB support checks and add fallback logic](https://github.com/Azure/sap-automation-qa/commit/e5b0483744ea16bf160a6592b0a88f3ed15ea852) - `2026-12-15T12:52:25Z` - hdamecharla (@hdamecharla) - PR: [Release/november 2026](https://github.com/Azure/sap-automation-qa/pull/414)
- [Bump cryptography from 50.0.0 to 50.0.2](https://github.com/Azure/sap-automation-qa/commit/c03846dd0bb945a6ffa58ef8559b09e3164ab008) - `2026-12-15T12:52:25Z` - dependabot[bot] (@dependabot[bot]) - PR: [Release/november 2026](https://github.com/Azure/sap-automation-qa/pull/414)

### Azure/azure-dev (7 commit(s), signal 132)

Tags: `human-authored, product:Azure AI, release, release-language, samples, watchlist`

- Release: [azd-ext-azure-springboot_0.1.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-springboot_0.1.0) - `2026-12-15T22:13:33Z`
- [Prepare azd v1.41.0 release changelog (#11191)](https://github.com/Azure/azure-dev/commit/d277f37ccfe19749cae4b21bd72fc0fbf19c4f5c) - `2026-12-16T04:35:16Z` - Victor Vazquez (@vhvb1989) - PR: [Prepare azd v1.41.0 release changelog](https://github.com/Azure/azure-dev/pull/11191)
- [Upgrade azd and extensions to Go 1.27.5 (#11181)](https://github.com/Azure/azure-dev/commit/bb8a8228294006484d51b89b3ec7082eec704759) - `2026-12-16T02:41:09Z` - Victor Vazquez (@vhvb1989) - PR: [Upgrade azd and extensions to Go 1.27.5](https://github.com/Azure/azure-dev/pull/11181)
- [Split extension framework documentation into focused pages (#11114)](https://github.com/Azure/azure-dev/commit/ad952e883af50cb0833ee61abe47cc26b20a6981) - `2026-12-16T00:51:05Z` - Kristen Womack (@kristenwomack) - PR: [Split extension framework documentation into focused pages](https://github.com/Azure/azure-dev/pull/11114)
- [Run Foundry live tests in the TME test subscription (#11182)](https://github.com/Azure/azure-dev/commit/cba87cdb10c4e48cd0dcea21f64d52f703913d9d) - `2026-12-15T23:36:57Z` - Daniel Jurek (@danieljurek) - PR: [Run Foundry live tests in the TME test subscription](https://github.com/Azure/azure-dev/pull/11182)
- [Contributor docs: give each topic an owning page (#11113)](https://github.com/Azure/azure-dev/commit/bea2fe6805083eb1ce778956f6afbfa361109fbd) - `2026-12-15T19:51:58Z` - Kristen Womack (@kristenwomack) - PR: [Contributor docs: give each topic an owning page](https://github.com/Azure/azure-dev/pull/11113)

### dotnet/roslyn (7 commit(s), signal 82)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [[main] Source code updates from dotnet/dotnet (#86857)](https://github.com/dotnet/roslyn/commit/5f46a9efdebe31ca9c01f15515e7e9f4be6641eb) - `2026-12-16T03:53:34Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Source code updates from dotnet/dotnet](https://github.com/dotnet/roslyn/pull/86857)
- [Skip missing props imports during VS insertion (#86855)](https://github.com/dotnet/roslyn/commit/9d4f8bbc44baeec32ee45f26ffd8b52c70a121c0) - `2026-12-16T02:30:53Z` - David Barbet (@dibarbet) - PR: [Skip missing props imports during VS insertion](https://github.com/dotnet/roslyn/pull/86855)
- [Remove CoreXT insertion test](https://github.com/dotnet/roslyn/commit/10599a58f38fbc68295dae63ed70a04d59444284) - `2026-12-16T01:09:18Z` - David Barbet (@dibarbet) - PR: [Skip missing props imports during VS insertion](https://github.com/dotnet/roslyn/pull/86855)
- [Skip missing props imports during VS insertion](https://github.com/dotnet/roslyn/commit/0f1e5ee4fc563c41491a44d68ccffaec496ba865) - `2026-12-16T00:58:19Z` - David Barbet (@dibarbet) - PR: [Skip missing props imports during VS insertion](https://github.com/dotnet/roslyn/pull/86855)
- [Persist evaluated ProjectData launch properties (#86806)](https://github.com/dotnet/roslyn/commit/650eb6b57476472f12d3cf187d827b68462fd4fd) - `2026-12-15T20:25:25Z` - Emanuel Fernandez Dell'Oca (@emaf) - PR: [Persist evaluated ProjectData launch properties](https://github.com/dotnet/roslyn/pull/86806)

### MicrosoftDocs/dynamics365smb-docs (7 commit(s), signal 82)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/ec5935d7b6106652a059322bdcddc71a1130f136) - `2026-12-15T19:05:57Z` - Learn Build Service GitHub App
- [Merge pull request #5341 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/f2363110d0eeb6e13af8e3e1525171a59a19e991) - `2026-12-15T19:05:06Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [664178 audit article gl entries (#5331)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/f0b742c134ad6ae90daa53a53a4e823fb0c7d3c4) - `2026-12-15T15:15:47Z` - Brent Holtorf (@brentholtorf)
- [665147 dk saf t (#5340)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/004f75887b50d7bfc41d3000320c2d488e4b08ad) - `2026-12-15T13:26:22Z` - Brent Holtorf (@brentholtorf)
- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/eab3267a6ffb15521988b42b42eb3e46b29abbb5) - `2026-12-15T13:03:57Z` - Learn Build Service GitHub App

### Azure/azure-quickstart-templates (7 commit(s), signal 82)

Tags: `human-authored, samples, watchlist`

- [Restore azuredeploy.json for app-service-docs-windows-container (fork…](https://github.com/Azure/azure-quickstart-templates/commit/13af6b46004dfca37140cea25fd12fb4677f176e) - `2026-12-15T18:00:17Z` - Alex Frankel (@alex-frankel) - PR: [Restore azuredeploy.json for app-service-docs-windows-container (fork-gap #14769 from #14964)](https://github.com/Azure/azure-quickstart-templates/pull/14967)
- [Restore azuredeploy.json for app-service-docs-windows (fork-gap #1476…](https://github.com/Azure/azure-quickstart-templates/commit/44f677e4990b2971a917707033589a4268a530e1) - `2026-12-15T18:00:12Z` - Alex Frankel (@alex-frankel) - PR: [Restore azuredeploy.json for app-service-docs-windows (fork-gap #14769 from #14963)](https://github.com/Azure/azure-quickstart-templates/pull/14966)
- [Restore azuredeploy.json for app-service-docs-linux (fork-gap #14769 …](https://github.com/Azure/azure-quickstart-templates/commit/63428f1bf7276f4f66f70e39ddca637c5ee07196) - `2026-12-15T18:00:06Z` - Alex Frankel (@alex-frankel) - PR: [Restore azuredeploy.json for app-service-docs-linux (fork-gap #14769 from #14962)](https://github.com/Azure/azure-quickstart-templates/pull/14965)
- [[App Configuration] Update AFD template to remove regex scoping rules…](https://github.com/Azure/azure-quickstart-templates/commit/cadda52df3814881e0fab023c06fc6dee720e0ba) - `2026-12-15T16:39:25Z` - Avani Gupta (@avanigupta) - PR: [[App Configuration] Update AFD template to remove regex scoping rules](https://github.com/Azure/azure-quickstart-templates/pull/14933)
- [Fix App Service Windows container quickstart image and port (#14964)](https://github.com/Azure/azure-quickstart-templates/commit/7d866df46ad6ca1db1f23d1bd8823a173dc22ddb) - `2026-12-15T16:39:17Z` - Byron Tardif (@btardif) - PR: [Fix App Service Windows container quickstart image and port](https://github.com/Azure/azure-quickstart-templates/pull/14964)

### MicrosoftDocs/azure-docs-sdk-node (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/f7deda47322318fa80f80b1f6ee368e790db3dab) - `2026-12-16T01:47:02Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/36ce89ad8d55dc1a061f58fb405180991d5a5ccc) - `2026-12-15T23:04:57Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/a0b65873a41721da7caccd7891e0eaee2814ecc4) - `2026-12-15T11:09:41Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/c047692283891a8f8fc5ff8b08ccdc34f94149a7) - `2026-12-15T10:33:02Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/9181267b51fd8e59dffcc5c317f07b99526cf8fa) - `2026-12-15T10:25:49Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/entra-docs (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #15312 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/8caf4f2d6bedd8f0669fe86a5cc0e0e140003a85) - `2026-12-15T23:39:30Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Assistive agent policies in Conditional Access guidance (#14889)](https://github.com/MicrosoftDocs/entra-docs/commit/56bebdbe25897ea88e01248bc53086bd4af3085d) - `2026-12-15T22:42:36Z` - Grace Nagy (@gracecnagy)
- [Document entitlement management delegated role assignment limits (#15…](https://github.com/MicrosoftDocs/entra-docs/commit/369ba22bd95e273aa02443d85f48b061bbc630f9) - `2026-12-15T21:13:17Z` - jconley76 (@jconley76)
- [Merge pull request #15302 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/0ffe2463f947ac50bc46b13af1374052ecaceaee) - `2026-12-15T18:39:09Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Document UPAD password writeback and tenant-wide SSPR requirements (#…](https://github.com/MicrosoftDocs/entra-docs/commit/8d0f3ec33139c22f69a89c19beb6d1b8f9fc45cf) - `2026-12-15T17:38:08Z` - Dhanyah Krishnamoorthy (@dhanyahk)

### MicrosoftDocs/azure-docs-sdk-python (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/49aeb9dc6265b2205f2f49effb10285e68e5fc13) - `2026-12-15T23:07:54Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/ed12a249757197b78f8b0a8f77697952a7562ff5) - `2026-12-15T12:18:16Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/fd625e550a42fef56686308ae33c31fae8482f13) - `2026-12-15T09:24:16Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/48dcc90960d5987df86f00ef6f87020b3b713256) - `2026-12-15T09:18:59Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/00d4cfb42b7f932e6931164a4345ed45db4cad70) - `2026-12-15T09:17:42Z` - azure-sdk (@azure-sdk)

### Azure/AI-Landing-Zones (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/c681621fc60ae5307bc522d5d9332144a165e76a) - `2026-12-16T00:31:47Z` - github-actions[bot] (@github-actions[bot])
- [docs: redesign Deployment settings page for scanability](https://github.com/Azure/AI-Landing-Zones/commit/528a189073958945cff7aac195890d218ee8bae9) - `2026-12-15T22:38:56Z` - Paulo Lacerda (@placerda)
- [docs: correct deploy permissions for firewall, principal settings, Ho…](https://github.com/Azure/AI-Landing-Zones/commit/b7692b068084d0cfd3681e0a9993809e43c2f9aa) - `2026-12-15T18:28:41Z` - Paulo Lacerda (@placerda)
- [docs: restructure deployment prerequisites around least privilege](https://github.com/Azure/AI-Landing-Zones/commit/39116a51f7b4aa8694e50980e477a284cd4f373d) - `2026-12-15T18:15:29Z` - Paulo Lacerda (@placerda)
- [docs: remove incorrect Entra directory-read requirement for identity …](https://github.com/Azure/AI-Landing-Zones/commit/1bf4bbd018c62b61c19013f7a48656ee0f581986) - `2026-12-15T18:09:35Z` - Paulo Lacerda (@placerda)

### microsoft/databricks-mlops-workshop (5 commit(s), signal 45)

Tags: `human-authored, training`

- [Keep demo deployment workflow non-executable (#26)](https://github.com/microsoft/databricks-mlops-workshop/commit/09cd87d044da996386b31689d9586805dc1d0eff) - `2026-12-15T09:53:12Z` - Ben Constable (@BenConstable9) - PR: [Keep demo deployment workflow non-executable](https://github.com/microsoft/databricks-mlops-workshop/pull/26)
- [Merge main and preserve CI and deployment documentation](https://github.com/microsoft/databricks-mlops-workshop/commit/762bbf7c59cf73a89e04d6bf78a50c52277aa383) - `2026-12-15T09:52:00Z` - Ben Constable (@BenConstable9) - PR: [Keep demo deployment workflow non-executable](https://github.com/microsoft/databricks-mlops-workshop/pull/26)
- [Keep demo deployment workflow non-executable](https://github.com/microsoft/databricks-mlops-workshop/commit/67ec4d2def18f058ef94b2dbbdda63db1d930e2b) - `2026-12-15T09:50:18Z` - Ben Constable (@BenConstable9) - PR: [Keep demo deployment workflow non-executable](https://github.com/microsoft/databricks-mlops-workshop/pull/26)
- [Exclude PAN and CVV from bronze card storage (#25)](https://github.com/microsoft/databricks-mlops-workshop/commit/02104f429bc3548e4f8dfb4733c035ac2fba4cfd) - `2026-12-15T09:43:23Z` - Ben Constable (@BenConstable9) - PR: [Exclude card numbers and CVVs from Bronze storage](https://github.com/microsoft/databricks-mlops-workshop/pull/25)
- [Exclude PAN and CVV from bronze card storage](https://github.com/microsoft/databricks-mlops-workshop/commit/7f7be916191ae27282e8600eeef71a1db6cd2712) - `2026-12-15T09:42:02Z` - Ben Constable (@BenConstable9) - PR: [Exclude card numbers and CVVs from Bronze storage](https://github.com/microsoft/databricks-mlops-workshop/pull/25)

### MicrosoftDocs/data-api-builder-docs (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/data-api…](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/7ff1b2de17df70de4fb0161ec668622f778fd05a) - `2026-12-16T06:01:52Z` - Learn Build Service GitHub App
- [Merge pull request #549 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/b1ff7d83a46bd8daaabb74e382430a5f71c3f58c) - `2026-12-16T06:01:33Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Replace invalid ownership aliases (#548)](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/80c51cb5bf7b5a257eeaf6da5747cfd9972fd099) - `2026-12-16T01:41:17Z` - Dina Berry (MSFT) (@diberry)
- [Replace invalid ownership aliases (#547)](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/cb70a0cd2725cb6c3b2f573d2d2d5418e359f2d0) - `2026-12-16T01:40:44Z` - Dina Berry (MSFT) (@diberry)

### Azure/homebrew-azd (4 commit(s), signal 89)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.41.0-beta.1-daily.7184692](https://github.com/Azure/homebrew-azd/commit/16539f875c00071c09e22d97c012bcbd335be28f) - `2026-12-15T15:52:00Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.41.0-beta.1-daily.7183774](https://github.com/Azure/homebrew-azd/commit/777b6fb28ec227ef5314b2e330d2f4234a289197) - `2026-12-15T10:15:28Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.41.0-beta.1-daily.7182914](https://github.com/Azure/homebrew-azd/commit/09630081f791cb9039b48402e8c6310cc937fe93) - `2026-12-15T08:22:35Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.41.0-beta.1-daily.7182710](https://github.com/Azure/homebrew-azd/commit/a21d694a57a4439a4a68e2970217d58691e11331) - `2026-12-15T06:47:52Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/dynamics365smb-devitpro-pb (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/59c66dddeb252cd9ad379d9bbd33bda4c9f1ddad) - `2026-12-15T13:03:23Z` - Learn Build Service GitHub App
- [Merge pull request #8217 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/5720e0f518fc8960acf76a8e7fa0b7779bac488a) - `2026-12-15T13:02:37Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [BC plug-in for Cowork (#8214)](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/344fe0eb5aa8fb8e78b4aaee8868b9c54bb7369d) - `2026-12-15T12:56:56Z` - jswymer (@jswymer)
- [Moving implementation guidance in TOC (#8216)](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/500e1bc2451d6ab9f929af91ebe5ddb1fcf67b6d) - `2026-12-15T09:33:58Z` - Kennie Nybo Pontoppidan (@KennieNP)

### Azure-Samples/ARGUS (4 commit(s), signal 114)

Tags: `human-authored, release-language, samples, security, watchlist`

- [Merge pull request #70 from Azure-Samples/fix/security-compliance](https://github.com/Azure-Samples/ARGUS/commit/d74eba9a94600dc57021da526b99012319e1f898) - `2026-12-15T10:33:49Z` - albertaga27 (@albertaga27) - PR: [Close remaining security gaps in the public repository](https://github.com/Azure-Samples/ARGUS/pull/70)
- [Close remaining security gaps in the public repository](https://github.com/Azure-Samples/ARGUS/commit/b876af675929f2a52b6963c245aeff5d33e2fc84) - `2026-12-15T10:27:51Z` - albertaga27 (@AlbertoAGA27) - PR: [Close remaining security gaps in the public repository](https://github.com/Azure-Samples/ARGUS/pull/70)
- [Merge pull request #68 from Azure-Samples/fix/secure-image-release](https://github.com/Azure-Samples/ARGUS/commit/39e97d5062515e15ae548be6fc861aed341fb170) - `2026-12-15T10:10:15Z` - albertaga27 (@albertaga27) - PR: [Release images through a gated, secretless pipeline](https://github.com/Azure-Samples/ARGUS/pull/68)
- [Release images through a gated, secretless pipeline](https://github.com/Azure-Samples/ARGUS/commit/7e72b210f8436c9dd72fa4297d2c3131bb7661af) - `2026-12-15T09:44:13Z` - albertaga27 (@AlbertoAGA27) - PR: [Release images through a gated, secretless pipeline](https://github.com/Azure-Samples/ARGUS/pull/68)

### Azure/azure-sdk-for-rust (3 commit(s), signal 128)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure_core_macros@1.0.1](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_core_macros%401.0.1) - `2026-12-16T03:14:04Z`
- [Fix registry baselines for semver checks (#5811)](https://github.com/Azure/azure-sdk-for-rust/commit/b7e4c076ebda50905cabe7c05a4f29ab54a15497) - `2026-12-16T06:28:51Z` - Heath Stewart (@heaths) - PR: [Fix registry baselines for semver checks](https://github.com/Azure/azure-sdk-for-rust/pull/5811)
- [Publish released crates to the Azure dev feed (#5806)](https://github.com/Azure/azure-sdk-for-rust/commit/76a9eb04f43c3b6ac75d05ae1adb4bd59bfb0199) - `2026-12-16T02:28:21Z` - Heath Stewart (@heaths) - PR: [Publish released crates to the Azure dev feed](https://github.com/Azure/azure-sdk-for-rust/pull/5806)
- [Release azure_core_macros 1.0.1 from main (#5803)](https://github.com/Azure/azure-sdk-for-rust/commit/a591559884085befc3b9691ecec64d71787cc5d3) - `2026-12-16T01:48:18Z` - Heath Stewart (@heaths) - PR: [Release azure_core_macros 1.0.1 from main](https://github.com/Azure/azure-sdk-for-rust/pull/5803)

### microsoft/winget-cli (3 commit(s), signal 88)

Tags: `docs, human-authored, product:PowerShell, release-language, watchlist`

- [Bump the github-actions group with 2 updates (#6755)](https://github.com/microsoft/winget-cli/commit/6fbe43b96503c669dbc4640806d6ef0067f65754) - `2026-12-16T01:01:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 2 updates](https://github.com/microsoft/winget-cli/pull/6755)
- [Ignore .copilot directory used for personal kits (#6737)](https://github.com/microsoft/winget-cli/commit/7e705732b517c6625ddaaf5d168146648b4b6989) - `2026-12-15T22:53:00Z` - Kaleb Luedtke (@Trenly) - PR: [Ignore .copilot directory used for personal kits](https://github.com/microsoft/winget-cli/pull/6737)
- [Enable PR builds in release branches (#6760)](https://github.com/microsoft/winget-cli/commit/f7312755796115fa4f26633df7485c999827c5a4) - `2026-12-15T22:01:16Z` - JohnMcPMS (@JohnMcPMS) - PR: [Enable PR builds in release branches](https://github.com/microsoft/winget-cli/pull/6760)

### microsoft/amplifier-module-provider-gemini (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [fix: add bounded countTokens retries and classified TokenCountError (…](https://github.com/microsoft/amplifier-module-provider-gemini/commit/b9a74949745d02fc5027d393b5c037519be54859) - `2026-12-16T00:54:44Z` - Brian Krabach (@bkrabach) - PR: [fix: add bounded countTokens retries and classified TokenCountError](https://github.com/microsoft/amplifier-module-provider-gemini/pull/85)
- [fix: raise retryable MalformedFunctionCallError and capture finish_me…](https://github.com/microsoft/amplifier-module-provider-gemini/commit/606d9732af0753d48b3aa1cc60579f3476d4056a) - `2026-12-15T21:33:48Z` - Brian Krabach (@bkrabach) - PR: [fix: raise retryable MalformedFunctionCallError and capture finish_message](https://github.com/microsoft/amplifier-module-provider-gemini/pull/84)
- [fix: add tool-part count reserve and reactive recover_context_overflo…](https://github.com/microsoft/amplifier-module-provider-gemini/commit/cf85e422ebfb887b460270699a6937ae5cba0d80) - `2026-12-15T10:38:47Z` - Brian Krabach (@bkrabach) - PR: [fix: add tool-part count reserve and reactive recover_context_overflow](https://github.com/microsoft/amplifier-module-provider-gemini/pull/83)

### microsoft/kiota-typescript (3 commit(s), signal 128)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, release-language, watchlist`

- Release: [@microsoft/kiota-serialization-text: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-text%401.0.0-preview.117) - `2026-12-16T00:36:07Z`
- Release: [@microsoft/kiota-serialization-multipart: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-multipart%401.0.0-preview.117) - `2026-12-16T00:36:06Z`
- Release: [@microsoft/kiota-serialization-json: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-json%401.0.0-preview.117) - `2026-12-16T00:36:05Z`
- Release: [@microsoft/kiota-serialization-form: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-serialization-form%401.0.0-preview.117) - `2026-12-16T00:36:04Z`
- Release: [@microsoft/kiota-http-fetchlibrary: v1.0.0-preview.117](https://github.com/microsoft/kiota-typescript/releases/tag/%40microsoft/kiota-http-fetchlibrary%401.0.0-preview.117) - `2026-12-16T00:36:02Z`
- [chore: release main (#2276)](https://github.com/microsoft/kiota-typescript/commit/f0632640c877153f3a73653703f28327a430732d) - `2026-12-16T00:32:08Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore: release main](https://github.com/microsoft/kiota-typescript/pull/2276)
- [fix(json): escape property names when serializing (#2266)](https://github.com/microsoft/kiota-typescript/commit/04bcf140fe939d35a816841b3908baa19a689d36) - `2026-12-16T00:05:43Z` - Tamil Adhavan S K (@adhavan18) - PR: [fix(json): escape property names when serializing](https://github.com/microsoft/kiota-typescript/pull/2266)
- [fix(abstractions): respect multipart binary view boundaries (#2275)](https://github.com/microsoft/kiota-typescript/commit/921829526e4b2f1ccd5eb0b1e29d04c609032cdf) - `2026-12-15T22:56:04Z` - Gavin Barron (@gavinbarron) - PR: [fix(abstractions): respect multipart binary view boundaries](https://github.com/microsoft/kiota-typescript/pull/2275)

### MicrosoftDocs/azure-docs-cli (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Replace invalid ownership aliases (#6440)](https://github.com/MicrosoftDocs/azure-docs-cli/commit/27a7e4bf69337fecbf5163faae407070f53c2a65) - `2026-12-15T23:56:03Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change p2 \| article fallback](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6440)
- [Knowledge Partnership - Invalid author change p2 \|  global docfx (#6442)](https://github.com/MicrosoftDocs/azure-docs-cli/commit/34785f3ca486371163799447317c6954cb857715) - `2026-12-15T23:54:33Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change p2 \|  global docfx](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6442)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/7ad3b0a328d589179c759f08c72442bb5b594930) - `2026-12-15T12:48:34Z` - docsreference@microsoft.com - PR: [Auto Publish – main to live - 2026-12-15 23:00 UTC](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6443)

### dotnet/msbuild (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [Rework condition Scanner and Parser: item metadata diagnostics and fa…](https://github.com/dotnet/msbuild/commit/97c949546c1b1ca62b8907cde73143f5b2a07299) - `2026-12-15T23:33:22Z` - Dustin Campbell (@DustinCampbell) - PR: [Rework condition Scanner and Parser: item metadata diagnostics and faster parsing](https://github.com/dotnet/msbuild/pull/15844)
- [[main] Update dependencies from dotnet/arcade (#15875)](https://github.com/dotnet/msbuild/commit/a617a369a8821661e568165a3fcdb37fabb6c89b) - `2026-12-15T21:48:18Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/msbuild/pull/15875)
- [Make the timeout for new nodes to connect configurable (#15884)](https://github.com/dotnet/msbuild/commit/d5aae276b8a28241719c330412d8a0d54e934d1b) - `2026-12-15T18:35:15Z` - Viktor Hofer (@ViktorHofer) - PR: [Make the timeout for new nodes to connect configurable](https://github.com/dotnet/msbuild/pull/15884)

### MicrosoftDocs/Xandr-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/f847c7da576d67275c325a0520d0452d03de3ade) - `2026-12-15T22:38:40Z` - Learn Build Service GitHub App
- [Merge pull request #1577 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/6e7ccc9dbcc875adef667a2a8c2d09cfd80e75e1) - `2026-12-15T22:38:11Z` - Rick Garitta (@rgaritta)
- [Update to existing Bidder facing docs (#1576)](https://github.com/MicrosoftDocs/Xandr-docs/commit/2b1506bb60cc6d38def41a831d6f8800ab78a7a1) - `2026-12-15T22:35:20Z` - Rick Garitta (@rgaritta)

### OfficeDev/Office-Add-in-samples (3 commit(s), signal 68)

Tags: `human-authored, samples, security`

- [[All hosts] Reorganize Excel custom function samples and complete the…](https://github.com/OfficeDev/Office-Add-in-samples/commit/a1b2d3aaa05d713fd3cc17b444353ae70c435f45) - `2026-12-15T21:21:26Z` - Sam Ramon (@samantharamon) - PR: [[All hosts] Reorganize Excel custom function samples and complete the sample catalog](https://github.com/OfficeDev/Office-Add-in-samples/pull/1659)
- [Fix compatible Dependabot advisories across Office samples (#1655)](https://github.com/OfficeDev/Office-Add-in-samples/commit/548908e1f852424ef87afeb10298a702fa8988dc) - `2026-12-15T18:24:51Z` - Alex Jerabek (@AlexJerabek) - PR: [Resolve 176 Dependabot alerts across Office Add-in samples](https://github.com/OfficeDev/Office-Add-in-samples/pull/1655)
- [[Admin] Restrict credential exposure and script execution in npm audi…](https://github.com/OfficeDev/Office-Add-in-samples/commit/d4be4d6e4d7437a2853d5e691a1db47ab4d9fc96) - `2026-12-15T18:23:45Z` - Sam Ramon (@samantharamon) - PR: [[Admin] Restrict credential exposure and script execution in npm audit automation](https://github.com/OfficeDev/Office-Add-in-samples/pull/1660)

### MicrosoftDocs/cloud-adoption-framework (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/cloud-ad…](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/b17148821ded6aab3f97084cd0e9f20b7ff02ec5) - `2026-12-15T20:33:51Z` - Learn Build Service GitHub App
- [Merge pull request #7483 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/995866965a0002da1fe14b4199e6fc7c57da6444) - `2026-12-15T20:32:22Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update executive-strategy.md (#7482)](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/960b3439a1ea36355b5364c1570c2c27d5310f86) - `2026-12-15T20:29:17Z` - Stephen Sumner (@stephen-sumner)

### MicrosoftDocs/SupportArticles-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/ab4ad97a2ff7116b0c174735dcae8ce971f22a24) - `2026-12-15T18:07:20Z` - Learn Build Service GitHub App
- [Merge pull request #13071 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/3fe5772bd8ddcef25b9ad790b6bb06cdc1d078b8) - `2026-12-15T18:05:14Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update support-for-windows-containers-docker-on-premises-scenarios.md…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/6d1511d54e7cf72034f5a241a5785e7523281691) - `2026-12-15T16:07:52Z` - Steven Graves (@stgraves)

### dotnet/dotnet-api-docs (3 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump System.Net.Http.WinHttpHandler from 11.0.0 to 11.0.1 (#13466)](https://github.com/dotnet/dotnet-api-docs/commit/7827a5eee444cce3b7337fa4b9478e084707aee7) - `2026-12-15T14:47:23Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.Net.Http.WinHttpHandler from 11.0.0 to 11.0.1](https://github.com/dotnet/dotnet-api-docs/pull/13466)
- [Bump xunit.v3 in /snippets/csharp/System.Reflection.Context/CustomRef…](https://github.com/dotnet/dotnet-api-docs/commit/c1549be98c7edfd57eb080930736a25668b2dbfd) - `2026-12-15T14:33:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump xunit.v3 in /snippets/csharp/System.Reflection.Context/CustomReflectionContext](https://github.com/dotnet/dotnet-api-docs/pull/13465)
- [Bump xunit.v3 in /snippets/csharp/System.Text.RegularExpressions/Rege…](https://github.com/dotnet/dotnet-api-docs/commit/0c405e80a3018037740be6ce02de542a21a803a1) - `2026-12-15T14:15:56Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump xunit.v3 in /snippets/csharp/System.Text.RegularExpressions/Regex/Match](https://github.com/dotnet/dotnet-api-docs/pull/13464)

### Azure/azure-sdk-for-go (3 commit(s), signal 68)

Tags: `bot-only, docs, product:Azure AI, product:Azure SDK, release, watchlist`

- Release: [sdk/resourcemanager/azurestackhci/armazurestackhci/v3.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/azurestackhci/armazurestackhci/v3.3.0) - `2026-12-15T10:58:55Z`
- Release: [sdk/resourcemanager/paloaltonetworksngfw/armpanngfw/v2.1.0-beta.1](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/paloaltonetworksngfw/armpanngfw/v2.1.0-beta.1) - `2026-12-15T10:19:10Z`
- Release: [sdk/resourcemanager/napsteromniagentapi/armnapsteromniagentapi/v1.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/napsteromniagentapi/armnapsteromniagentapi/v1.0.0) - `2026-12-15T10:19:00Z`
- [[AutoPR sdk-resourcemanager/azurestackhci/armazurestackhci]-generated…](https://github.com/Azure/azure-sdk-for-go/commit/622701a3b79028372ddcbd052c2ab762b00a42a8) - `2026-12-15T10:09:11Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/azurestackhci/armazurestackhci]-generated-from-SDK Generation - Go-7134092](https://github.com/Azure/azure-sdk-for-go/pull/28146)
- [[AutoPR sdk-resourcemanager/paloaltonetworksngfw/armpanngfw]-generate…](https://github.com/Azure/azure-sdk-for-go/commit/4b1e30acf66fb4aa81b6fe5585ced06a258bd32b) - `2026-12-15T09:47:18Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/paloaltonetworksngfw/armpanngfw]-generated-from-SDK Generation - Go-7052775](https://github.com/Azure/azure-sdk-for-go/pull/27361)
- [[AutoPR sdk-resourcemanager/napsteromniagentapi/armnapsteromniagentap…](https://github.com/Azure/azure-sdk-for-go/commit/ea0dc052fc9b467f708997b40e18cbaa9ffd39f0) - `2026-12-15T09:46:42Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/napsteromniagentapi/armnapsteromniagentapi]-generated-from-SDK Generation - Go-7052771](https://github.com/Azure/azure-sdk-for-go/pull/27370)

### microsoft/terraform-provider-azuredevops (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [`azuredevops_repository_policy_max_file_size` - Change `max_file_size…](https://github.com/microsoft/terraform-provider-azuredevops/commit/16d2a965782d0eb3cb1663da6caebc25c8328e79) - `2026-12-16T05:30:49Z` - v-kenntan (@v-kenntan) - PR: [`azuredevops_repository_policy_max_file_size` - Change `max_file_size` to allow non-fixed values](https://github.com/microsoft/terraform-provider-azuredevops/pull/1636)
- [`azuredevops_build_definition` - Fix import crash when repository has…](https://github.com/microsoft/terraform-provider-azuredevops/commit/8b12a05dd993eae443cf1821378a687e544be92b) - `2026-12-16T05:30:20Z` - v-kenntan (@v-kenntan) - PR: [`azuredevops_build_definition` - Fix import crash when repository has no `defaultBranch`](https://github.com/microsoft/terraform-provider-azuredevops/pull/1637)

### Azure/azure-cli-extensions (2 commit(s), signal 87)

Tags: `docs, human-authored, release-language, watchlist`

- [{CI} Drop Python 3.10 from CI as it is incompatible with the latest a…](https://github.com/Azure/azure-cli-extensions/commit/89cbfdac35b93106d7e0e33121b732d6cf18828b) - `2026-12-16T03:35:12Z` - Naga Nandyala (@naga-nandyala) - PR: [{CI} Drop Python 3.10 from CI as it is incompatible with the latest azure-cli-core](https://github.com/Azure/azure-cli-extensions/pull/10666)
- [[Storage-Preview] [Storage-Blob-Preview] Validate storage account nam…](https://github.com/Azure/azure-cli-extensions/commit/cef48f56674133999c589676a51cd05096867700) - `2026-12-16T00:01:07Z` - Seb C (@Sebby37) - PR: [[Storage-Preview] [Storage-Blob-Preview] Validate storage account names, storage URLs and batch download paths](https://github.com/Azure/azure-cli-extensions/pull/10658)

### microsoft/WindowsAppSDK (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Adds ability to sign nuget packages inside VSIX (#7061)](https://github.com/microsoft/WindowsAppSDK/commit/9f298e0e3b74ec82e3565a16538c6d86f4f5b8ca) - `2026-12-16T01:58:36Z` - Morten Nielsen (@dotMorten) - PR: [Adds ability to sign nuget packages inside VSIX](https://github.com/microsoft/WindowsAppSDK/pull/7061)
- [Support build-selected runtime publisher identity for nonproduction p…](https://github.com/microsoft/WindowsAppSDK/commit/8aa0a498aabde9cf418cef59a90ef15edb1507f3) - `2026-12-15T19:29:40Z` - Scott Jones (@Scottj1s) - PR: [Support build-selected runtime publisher identity for nonproduction packages](https://github.com/microsoft/WindowsAppSDK/pull/7047)

### microsoftgraph/msgraph-sample-reactspa (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Azure SDK, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #417 from microsoftgraph/dependabot/npm_and_yarn/g…](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/3e53c1b40951e2db0c9f0946eeb32857b7747634) - `2026-12-15T22:59:14Z` - github-actions[bot] (@github-actions[bot]) - PR: [build(deps): bump semver from 6.3.1 to 6.3.2 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/417)
- [build(deps): bump semver from 6.3.1 to 6.3.2 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/d133d1904594d84be62294fdb83892008f705c9a) - `2026-12-15T22:58:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump semver from 6.3.1 to 6.3.2 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/417)

### Azure/Managed-Instance-on-Azure-App-Service (2 commit(s), signal 77)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #17 from Azure/user/maya/add-more-installscript](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/commit/0d8a3840491b132adf43ab934c8e1d662845f722) - `2026-12-15T22:59:10Z` - Andrew Westgarth (@apwestgarth) - PR: [Add install script template for dotnet and Java](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/17)
- [Better logic to find java.exe and set JAVA_HOME](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/commit/34cdb5a381a65dc3f2f1cb0f8c57c1131c5e17fe) - `2026-12-15T20:52:20Z` - Max Yang (@ms-maya) - PR: [Add install script template for dotnet and Java](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/17)

### microsoft/kiota (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, watchlist`

- [fix: bound Teams Toolkit failure telemetry (#8741)](https://github.com/microsoft/kiota/commit/3074c62ff642e369aaa552222ac130db2bd5fa83) - `2026-12-15T22:49:57Z` - Gavin Barron (@gavinbarron) - PR: [fix: bound Teams Toolkit failure telemetry](https://github.com/microsoft/kiota/pull/8741)
- [fix: minimize deep-link telemetry payloads (#8737)](https://github.com/microsoft/kiota/commit/c0df4ccb579c0f978a629afa072b74e37d5151b0) - `2026-12-15T21:13:47Z` - Gavin Barron (@gavinbarron) - PR: [fix: minimize deep-link telemetry payloads](https://github.com/microsoft/kiota/pull/8737)

### MicrosoftDocs/Advertising (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/4146d24c1485add2cb6133a5ce015ed7be07978b) - `2026-12-15T22:36:29Z` - Learn Build Service GitHub App
- [Update mmmperformancereportrequest.md (#842)](https://github.com/MicrosoftDocs/Advertising/commit/a7e5679f938eef9377d6160faaf27c24383691aa) - `2026-12-15T22:35:22Z` - Rick Garitta (@rgaritta)

### dotnet/EntityFramework.Docs (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [Workaround broken links (#5569)](https://github.com/dotnet/EntityFramework.Docs/commit/588a52b273edd0786a751b19ab06706de635af49) - `2026-12-15T21:47:42Z` - Jiri Cincura ↹ (@cincuranet) - PR: [Workaround broken links](https://github.com/dotnet/EntityFramework.Docs/pull/5569)
- [Document SQLite partial indexes for Boolean filters (#5571)](https://github.com/dotnet/EntityFramework.Docs/commit/9bd32d7604a5309d6747da6caec386b530e6cae2) - `2026-12-15T10:24:50Z` - Emre Menekşe (@emremenekse) - PR: [Document SQLite partial indexes for Boolean filters](https://github.com/dotnet/EntityFramework.Docs/pull/5571)

### Azure-Samples/azure-functions-hosted-skills-samples (2 commit(s), signal 117)

Tags: `human-authored, product:Azure AI, release, samples, watchlist`

- Release: [v1.2.3](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/releases/tag/v1.2.3) - `2026-12-15T22:17:39Z`
- [Merge pull request #19 from Azure-Samples/tsuyoshiushio-disable-found…](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/commit/334739eefd840514a025bb23f341e99494bcc89f) - `2026-12-15T21:31:13Z` - Tsuyoshi Ushio (@TsuyoshiUshio) - PR: [Disable key auth on every Foundry account](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/pull/19)
- [Disable key auth on every Foundry account](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/commit/3327ff6154037277d283832d7000df1ff7789d8e) - `2026-12-15T07:50:29Z` - Tsuyoshi Ushio (@TsuyoshiUshio) - PR: [Disable key auth on every Foundry account](https://github.com/Azure-Samples/azure-functions-hosted-skills-samples/pull/19)

### microsoft/BuildXL (2 commit(s), signal 77)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [Merged PR 985408: DirectGraph: support inline and file-backed process…](https://github.com/microsoft/BuildXL/commit/db9dd87d29d987e2cb9f36132daa397741e9b5bc) - `2026-12-15T19:59:47Z` - John Erickson (@johnterickson)
- [Merged PR 984561: Skip Detours NtClose overlay bookkeeping after payl…](https://github.com/microsoft/BuildXL/commit/2e8dca99b24cbcbfa8b9e6d93d1f12ee1c49fe15) - `2026-12-15T19:56:24Z` - Viv Siless (@vsiless)

### MicrosoftDocs/sysinternals (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Fix PsExec article link (#1045)](https://github.com/MicrosoftDocs/sysinternals/commit/94dbc69d328beed450333f59312f2be6739fe1c9) - `2026-12-15T18:05:42Z` - Alex Mihaiuc (@foxmsft) - PR: [Fix PsExec article link](https://github.com/MicrosoftDocs/sysinternals/pull/1045)
- [Add content for third December 2026 publish (#1044)](https://github.com/MicrosoftDocs/sysinternals/commit/e16918aaa2872d8bad6db8072421521cc4b594e7) - `2026-12-15T17:40:09Z` - Alex Mihaiuc (@foxmsft) - PR: [Add content for third December 2026 publish](https://github.com/MicrosoftDocs/sysinternals/pull/1044)

### Azure/LogicAppsUX (2 commit(s), signal 117)

Tags: `docs, human-authored, release, watchlist`

- Release: [Release v5.1030.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1030.0) - `2026-12-15T17:04:39Z`
- [feat(designer-v2): add combined draft vs production compare view (#9823)](https://github.com/Azure/LogicAppsUX/commit/220f13190295e72510c25fb8fe21240cb27b4efe) - `2026-12-15T17:02:54Z` - Riley Evans (@rllyy97) - PR: [feat(designer-v2): add combined draft vs production compare view](https://github.com/Azure/LogicAppsUX/pull/9823)
- [fix(designer): tighten run ID not-found handling and refresh state (#…](https://github.com/Azure/LogicAppsUX/commit/ff4b3f8e0b37cb7d08f32f804fb0c224018b9927) - `2026-12-15T17:02:06Z` - Riley Evans (@rllyy97) - PR: [fix(designer): tighten run ID not-found handling and refresh state](https://github.com/Azure/LogicAppsUX/pull/9847)

### microsoft/MDCPP-samples (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Only accept picked items from the signed-in user's tenant (#16)](https://github.com/microsoft/MDCPP-samples/commit/a062eed79bb4f2c449d2dcfa0071fc29e0b7054c) - `2026-12-15T16:29:49Z` - estebanm123 (@estebanm123) - PR: [Only accept picked items from the signed-in user's tenant](https://github.com/microsoft/MDCPP-samples/pull/16)
- [Validate message origin before accepting the file picker channel (#15)](https://github.com/microsoft/MDCPP-samples/commit/890fd0eb68f7d268d13c80ffc4a1dd17bfc254b7) - `2026-12-15T16:29:25Z` - estebanm123 (@estebanm123) - PR: [Validate message origin before accepting the file picker channel](https://github.com/microsoft/MDCPP-samples/pull/15)

### microsoft/power-pages-samples (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Upgrade the 311 sample app to React Native 0.88.1 (#253)](https://github.com/microsoft/power-pages-samples/commit/93d9f54b658b399ed962da8b2db7c35fb4026722) - `2026-12-15T14:12:43Z` - bipuldeora (@bipuldeora) - PR: [Upgrade the 311 sample app to React Native 0.88.1 to fix the image-size alerts](https://github.com/microsoft/power-pages-samples/pull/253)
- [Fix css-what Dependabot alerts in the Power Pages SDK sample (#252)](https://github.com/microsoft/power-pages-samples/commit/2011ac3e99d2352faccd5dcdce98817d3f8a0a0d) - `2026-12-15T14:12:43Z` - bipuldeora (@bipuldeora) - PR: [Fix css-what Dependabot alerts in the Power Pages SDK sample](https://github.com/microsoft/power-pages-samples/pull/252)

### microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #1192 from microsoft/dev](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/commit/da47e1650efe2baaa85b6c924b4798e62e93105b) - `2026-12-16T06:31:58Z` - Roopan-Microsoft (@Roopan-Microsoft) - PR: [feat: merging the changes from dev to main](https://github.com/microsoft/Multi-Agent-Custom-Automation-Engine-Solution-Accelerator/pull/1192)

### microsoft/AzureResiliency (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add project description to README](https://github.com/microsoft/AzureResiliency/commit/710955028bdaf46fbe2a33cd8408581e27061111) - `2026-12-16T06:18:26Z` - Aditya Balaji (@adityabalaji-msft)

### dotnet/android-api-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Repair Javadoc import leftovers (part 3 of 4: Java.Text to Java.Util …](https://github.com/dotnet/android-api-docs/commit/ad2865f60cc48be94300b0fdef036b2311ebf869) - `2026-12-16T05:28:31Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Repair Javadoc import leftovers (part 3 of 4: Java.Text to Java.Util namespace)](https://github.com/dotnet/android-api-docs/pull/2141)

### dotnet/ef6 (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [[main] Update dependencies from dotnet/arcade (#2416)](https://github.com/dotnet/ef6/commit/3686ac312beaebf82f35c9dbc3dd5aa2a838c6b2) - `2026-12-16T05:05:45Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/ef6/pull/2416)

### microsoft/dbt-fabricspark (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [feat: add session statement retry controls (#348)](https://github.com/microsoft/dbt-fabricspark/commit/457e6f90317fe249815e84ba8fa15f9f293b7cbe) - `2026-12-16T02:28:38Z` - Raki (@mdrakiburrahman) - PR: [feat: add session statement retry controls](https://github.com/microsoft/dbt-fabricspark/pull/348)

### microsoft/mcp-dotnet-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update metadata.json](https://github.com/microsoft/mcp-dotnet-samples/commit/c30459696d347b99d7235ef51731a976a149e110) - `2026-12-16T01:08:45Z` - GitHub Actions (@actions-user)

### microsoft/voice-agent (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Cost Lab: add region selection for all Voice Live regions (#174)](https://github.com/microsoft/voice-agent/commit/7cb3885bd25ac70991df15c4ef1ad795a8963709) - `2026-12-16T00:56:13Z` - Osman Ipek (@prettyprettyprettygood) - PR: [Cost Lab: add region selection for all Voice Live regions](https://github.com/microsoft/voice-agent/pull/174)

### Azure-Samples/msdocs-python-flask-webapp-quickstart (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Use P0v3 App Service plan SKU instead of B1 (#84)](https://github.com/Azure-Samples/msdocs-python-flask-webapp-quickstart/commit/1eaf12e0163b5a83e466093c0b8920383c520346) - `2026-12-15T23:58:55Z` - Byron Tardif (@btardif) - PR: [Use P0v3 App Service plan SKU instead of B1](https://github.com/Azure-Samples/msdocs-python-flask-webapp-quickstart/pull/84)

### OfficeDev/office-js-docs-reference (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Automatically generated docs (#2675)](https://github.com/OfficeDev/office-js-docs-reference/commit/da13359d9af92b355775f3d2d8280e48e9d8736c) - `2026-12-15T23:13:31Z` - Elizabeth Samuel (@ElizabethSamuel-MSFT) - PR: [Automatically generated docs](https://github.com/OfficeDev/office-js-docs-reference/pull/2675)

### microsoftgraph/msgraph-sdk-java (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Generated  models and request builders (#2738)](https://github.com/microsoftgraph/msgraph-sdk-java/commit/dfa87313541d40b5265e2db4e175a773c3fb49a1) - `2026-12-15T23:06:17Z` - microsoft-graph-devx-bot[bot] (@microsoft-graph-devx-bot[bot]) - PR: [Generated  models and request builders](https://github.com/microsoftgraph/msgraph-sdk-java/pull/2738)

### microsoftgraph/msgraph-beta-sdk-java (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Generated beta models and request builders (#1457)](https://github.com/microsoftgraph/msgraph-beta-sdk-java/commit/06b865859986a4d9c578a9a8a5dff4d8c3ebd4ee) - `2026-12-15T23:06:17Z` - microsoft-graph-devx-bot[bot] (@microsoft-graph-devx-bot[bot]) - PR: [Generated beta models and request builders](https://github.com/microsoftgraph/msgraph-beta-sdk-java/pull/1457)

### microsoftgraph/msgraph-sdk-go (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Generated  models and request builders (#1090)](https://github.com/microsoftgraph/msgraph-sdk-go/commit/37a3b65f1ab8b36e6695c9fed78bfcad20c9184a) - `2026-12-15T23:06:05Z` - microsoft-graph-devx-bot[bot] (@microsoft-graph-devx-bot[bot]) - PR: [Generated  models and request builders](https://github.com/microsoftgraph/msgraph-sdk-go/pull/1090)

### microsoftgraph/msgraph-beta-sdk-go (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Generated beta models and request builders (#712)](https://github.com/microsoftgraph/msgraph-beta-sdk-go/commit/fdafa75576d76258c9f134a047787d00180f5f54) - `2026-12-15T23:06:05Z` - microsoft-graph-devx-bot[bot] (@microsoft-graph-devx-bot[bot]) - PR: [Generated beta models and request builders](https://github.com/microsoftgraph/msgraph-beta-sdk-go/pull/712)

### Azure-Samples/azuresandbox (1 commit(s), signal 126)

Tags: `human-authored, release, release-language, samples, watchlist`

- Release: [Azure Sandbox v6.5.2](https://github.com/Azure-Samples/azuresandbox/releases/tag/v6.5.2) - `2026-12-15T23:01:35Z`
- [Merge pull request #1166 from Azure-Samples/vnext](https://github.com/Azure-Samples/azuresandbox/commit/16fda731e4113767674568e9f7d0b3f89eb0c899) - `2026-12-15T22:57:13Z` - Roger Doherty (MSFT) (@doherty100) - PR: [Release vnext to main](https://github.com/Azure-Samples/azuresandbox/pull/1166)

### OfficeDev/open-xml-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [[Admin] Delete OPS build script (#359)](https://github.com/OfficeDev/open-xml-docs/commit/19668f012998ef6290e84965b9ba3c17bc2391f2) - `2026-12-15T19:59:29Z` - Elizabeth Samuel (@ElizabethSamuel-MSFT) - PR: [[Admin] Delete OPS build script](https://github.com/OfficeDev/open-xml-docs/pull/359)

### OfficeDev/office-js-docs-pr (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [[All hosts] (Script Lab) Document upcoming change (#5953)](https://github.com/OfficeDev/office-js-docs-pr/commit/2296de21ad44868e09f07f96cc0c2a5c0264c79b) - `2026-12-15T18:28:43Z` - Sam Ramon (@samantharamon) - PR: [[All hosts] (Script Lab) Document upcoming change](https://github.com/OfficeDev/office-js-docs-pr/pull/5953)

### Azure/azure-sdk-for-cpp (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, watchlist`

- [chore(deps): bump github.com/microsoft/vcpkg from 2026.07.29 to 2026.…](https://github.com/Azure/azure-sdk-for-cpp/commit/1f8e44b1ee6df44aa86a06f28187d7d28028651b) - `2026-12-15T18:21:29Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump github.com/microsoft/vcpkg from 2026.07.29 to 2026.10.16](https://github.com/Azure/azure-sdk-for-cpp/pull/7507)

### OfficeDev/office-scripts-docs-reference (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions gro…](https://github.com/OfficeDev/office-scripts-docs-reference/commit/62ece5e91853e28c8266f1c0ab307032ddceef8f) - `2026-12-15T18:06:22Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/OfficeDev/office-scripts-docs-reference/pull/474)

### microsoft/SampleOutOfProcRdpPlugin (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #10 from vamsimanda3001/user/vamsimanda/processkill](https://github.com/microsoft/SampleOutOfProcRdpPlugin/commit/0b654eb4e332ed7515fc40f43ae152cd17244401) - `2026-12-15T17:54:41Z` - Rishab Banerjee (@coda-nsit) - PR: [Better coding + Ping pong + Adding numbers](https://github.com/microsoft/SampleOutOfProcRdpPlugin/pull/10)

### MicrosoftLearning/mslearn-foundry-toolkit (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, training, watchlist`

- [Replace image](https://github.com/MicrosoftLearning/mslearn-foundry-toolkit/commit/d2e0f07800c16c4da33c169328c8b922eaef2c65) - `2026-12-15T17:43:16Z` - GraemeMalcolm (@GraemeMalcolm)

### microsoft/Agent365-Samples (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Add Learn samples front matter to scenario READMEs (#367)](https://github.com/microsoft/Agent365-Samples/commit/6455fb21d7468958683ed865989ba67fea6a0438) - `2026-12-15T16:35:43Z` - Rick Brighenti (@rbrighenti) - PR: [Add Learn samples front matter to scenario READMEs](https://github.com/microsoft/Agent365-Samples/pull/367)

### microsoft/playwright.dev (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [chore(deps): bump actions/setup-node (#2211)](https://github.com/microsoft/playwright.dev/commit/9e0331e785d8a21ee7b2130f2c5c3b546ce721e2) - `2026-12-15T16:11:34Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoft/playwright.dev/pull/2211)

### microsoft/amplifier-module-provider-openai (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [fix: fall back from native apply_patch on custom endpoints and classi…](https://github.com/microsoft/amplifier-module-provider-openai/commit/0a6dbcae49ba805ffd0a3a50ca1c2d12962af13f) - `2026-12-15T15:59:31Z` - Brian Krabach (@bkrabach) - PR: [fix: fall back from native apply_patch on custom endpoints and classify llama.cpp context overflows](https://github.com/microsoft/amplifier-module-provider-openai/pull/170)

### dotnet/AspNetCore.Docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Correct Razor Pages scaffolding destination (#38322)](https://github.com/dotnet/AspNetCore.Docs/commit/fcb4b29786ecd07117f66423580ffed35dbd8ccb) - `2026-12-15T13:15:55Z` - Luke Latham (@guardrex) - PR: [Correct Razor Pages scaffolding destination](https://github.com/dotnet/AspNetCore.Docs/pull/38322)

### dotnet/docs-maui (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump the github-actions group with 2 updates (#3693)](https://github.com/dotnet/docs-maui/commit/f0013ed81dae40bcd0eaf4c247976791432336da) - `2026-12-15T10:05:47Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 2 updates](https://github.com/dotnet/docs-maui/pull/3693)

### microsoft/codecoverage (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump danielpalme/ReportGenerator-GitHub-Action (#265)](https://github.com/microsoft/codecoverage/commit/38b1e3012123d836d60aa486eeeb35bed48f61cb) - `2026-12-15T09:07:36Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump danielpalme/ReportGenerator-GitHub-Action from 5.6.1 to 5.6.3 in the github-actions group](https://github.com/microsoft/codecoverage/pull/265)

### microsoft/bcsamples-bingmaps.pte (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump the github-actions group across 1 directory with 43 updates (#77)](https://github.com/microsoft/bcsamples-bingmaps.pte/commit/1af9c8573052c4130faa68b528101647a801c85a) - `2026-12-15T08:17:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group across 1 directory with 43 updates](https://github.com/microsoft/bcsamples-bingmaps.pte/pull/77)

### Azure-Samples/azure-openai-rag-workshop (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump actions/setup-node](https://github.com/Azure-Samples/azure-openai-rag-workshop/commit/1a55129ba44fc94b9cab60af7413a0428b4e839b) - `2026-12-15T08:03:43Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/Azure-Samples/azure-openai-rag-workshop/pull/54)

</details>
