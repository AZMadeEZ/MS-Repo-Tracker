# Microsoft Ecosystem Daily Brief - 2026-12-11

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-11 06:40 UTC - Window: 28.4h from 2026-12-10 02:18 UTC to 2026-12-11 06:40 UTC.
> 98 repo(s) moved - 709 commit(s) - 34 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 34 release item(s) were detected during the window.
- Security-related changes appeared in OfficeDev/Microsoft-Teams-Samples.
- Start with human-authored changes in OfficeDev/Microsoft-Teams-Samples, Azure/azure-sdk-for-go, Azure/azure-cli-extensions, Azure/azure-sdk-for-python.
- 109 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16812 |
| Repositories after filters | 2489 |
| `pushed_at` candidates | 169 |
| Enrichment candidates | 169 |
| Repositories with movement | 98 |
| Default-branch commits | 709 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | 100 | security_fix | human | low | [fix: remediate high-severity TeamsJS JWT and serialization alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2562) | `2026-12-10T10:57:32Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | human | low | [[App Configuration] prepare release v2.3.2](https://github.com/Azure/azure-sdk-for-go/pull/28235) | `2026-12-11T06:25:08Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.Hci.Vm_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Hci.Vm_1.0.0-beta.3) | `2026-12-11T04:42:03Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/batch/armbatch/v5.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/batch/armbatch/v5.0.0) | `2026-12-11T03:25:32Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | unknown | low | [appnet 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/appnet-1.0.0) | `2026-12-11T03:17:56Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | human | low | [[Release] Update index.json for extension [ appnet-1.0.0 ]](https://github.com/Azure/azure-cli-extensions/commit/cfa00798dabe174f8b31d7c4ad62f75d8c6833b8) | `2026-12-11T03:17:02Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | unknown | low | [@azure/arm-appnetwork_1.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-appnetwork_1.0.0) | `2026-12-11T00:51:11Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | unknown | low | [@azure/batch_14.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/batch_14.0.0) | `2026-12-11T00:46:31Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 100 | release | unknown | low | [samples-d3fb6aa](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-d3fb6aa) | `2026-12-11T00:35:46Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 100 | release | unknown | low | [samples-0ea8677](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-0ea8677) | `2026-12-11T00:16:59Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | human | low | [Distro release 1.8.13](https://github.com/Azure/azure-sdk-for-python/pull/50371) | `2026-12-11T00:15:55Z` |
| [Azure/AppConfiguration](https://github.com/Azure/AppConfiguration) | 100 | release | human | low | [Add release notes for K8s Provider v2.6.10](https://github.com/Azure/AppConfiguration/pull/1191) | `2026-12-10T23:11:11Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | unknown | low | [azure-ai-projects_2.12.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-projects_2.12.0) | `2026-12-10T21:29:34Z` |
| [microsoft/powerplatform-msg-samples](https://github.com/microsoft/powerplatform-msg-samples) | 100 | release | human | low | [Remove the release-sample workflow and release download instructions](https://github.com/microsoft/powerplatform-msg-samples/pull/9) | `2026-12-10T21:11:49Z` |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | 100 | release | unknown | low | [v0.3.0](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/releases/tag/v0.3.0) | `2026-12-10T14:43:01Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 133 | 42 | 168 | 33 | 0 | [[App Configuration] prepare release v2.3.2](https://github.com/Azure/azure-sdk-for-go/pull/28235); [Azure.ResourceManager.Hci.Vm_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Hci.Vm_1.0.0-beta.3); [sdk/resourcemanager/batch/armbatch/v5.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/batch/armbatch/v5.0.0) |
| Unmapped Activity | 43 | 26 | 70 | 0 | 0 | [Remove the release-sample workflow and release download instructions](https://github.com/microsoft/powerplatform-msg-samples/pull/9); [Add content for the second December 2026 publish](https://github.com/MicrosoftDocs/sysinternals/pull/1038); [lab06 fix Issue#5 - validate and wait for EntraId to be present befor…](https://github.com/MicrosoftLearning/mslearn-ai-multi-agents/commit/f5e4ebadd94d2071c7e3f16fb32ed1412ecd4414) |
| .NET | 24 | 15 | 48 | 1 | 0 | [v18.13.1](https://github.com/dotnet/msbuild/releases/tag/v18.13.1); [Fix SetValues for a required complex property nested in a complex collection](https://github.com/dotnet/efcore/pull/39968); [Throw for proxy navigations whose accessors cannot be overridden](https://github.com/dotnet/efcore/pull/39591) |
| Microsoft 365 | 9 | 5 | 19 | 0 | 1 | [fix: remediate high-severity TeamsJS JWT and serialization alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2562); [fix(deps): remediate TeamsJS Babel and cryptography high alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2561); [Raise the app tree-shaking size limit so main CI builds again after launchSource](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3245) |
| Identity | 8 | 2 | 8 | 0 | 0 | [Clarify refresh token lifetimes for federated public clients (#15256)](https://github.com/MicrosoftDocs/entra-docs/commit/5f6ad61f847493f4851c57fdd7281f02d86a2806); [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/a75becfbf3bf136d7a10622c7d8b9b124af7de64); [Document custom-role administrative unit permissions (#15217)](https://github.com/MicrosoftDocs/entra-docs/commit/768b88018699dccd072d94457a599ea6ea7622d0) |
| PowerShell | 6 | 2 | 8 | 0 | 0 | [Fix Power Platform API authentication and add-on allocation samples (…](https://github.com/MicrosoftDocs/power-platform/commit/62e5e5fa1aabe23741d471c90fae1fee56638079); [fix(finops-hub): Abbreviate negative numbers in numberstring()](https://github.com/microsoft/finops-toolkit/pull/2470); [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/93987beff60386933ca65cc65e0bc7b53da191e7) |
| Microsoft Graph | 5 | 5 | 13 | 0 | 0 | [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10134) |
| Developer Tools | 5 | 1 | 5 | 0 | 0 | [Update Insiders release notes](https://github.com/microsoft/vscode-docs/pull/10869); [SSH tutorial: default to RSA keys and add post-quantum guidance](https://github.com/microsoft/vscode-docs/pull/10859); [Secure Remote Tunnels CLI download instructions](https://github.com/microsoft/vscode-docs/pull/10871) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | [Security-related change: fix: remediate high-severity TeamsJS JWT and serialization alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2562) |
| 2 | [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [Release activity: [App Configuration] prepare release v2.3.2](https://github.com/Azure/azure-sdk-for-go/pull/28235) |
| 3 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Release activity: Azure.ResourceManager.Hci.Vm_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Hci.Vm_1.0.0-beta.3) |
| 4 | [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [Release activity: appnet 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/appnet-1.0.0) |
| 5 | [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [Release activity: @azure/arm-appnetwork_1.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-appnetwork_1.0.0) |
| 6 | [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [Release activity: samples-d3fb6aa](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-d3fb6aa) |
| 7 | [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [Release activity: Distro release 1.8.13](https://github.com/Azure/azure-sdk-for-python/pull/50371) |
| 8 | [Azure/AppConfiguration](https://github.com/Azure/AppConfiguration) | [Release activity: Add release notes for K8s Provider v2.6.10](https://github.com/Azure/AppConfiguration/pull/1191) |

## Noise and Automation

- 109 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: microsoft/dragon-copilot-extension-samples, Azure-Samples/pizza-mcp-agents, Azure/azure-sdk-for-rust, microsoft/powerplatform-msg-samples, MicrosoftDocs/fabric-docs.
- Noise mix: Dependency: 54, Docs: 35, CI/Infra: 9, SDK: 6, Sample: 3, Fix: 1, Release: 1.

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
| Repos counted | 169 |
| Repos enriched | 98 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 150 | docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 137 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 136 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 134 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 133 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 132 | docs, human-authored, release, release-language, watchlist |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 123 | human-authored, product:Azure AI, product:Azure SDK, release, samples, watchlist |
| [dotnet/msbuild](https://github.com/dotnet/msbuild) | 122 | docs, human-authored, product:Azure AI, product:Azure SDK, release, watchlist |
| [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | 120 | human-authored, product:Microsoft Graph, samples, security, watchlist |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 119 | human-authored, release, samples, watchlist |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | 117 | human-authored, release, samples, watchlist |
| [dotnet/docs-mobile](https://github.com/dotnet/docs-mobile) | 113 | docs, human-authored, release-language, security, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | docs, human-authored, release-language, watchlist |
| [microsoftgraph/microsoft-graph-docs-contrib](https://github.com/microsoftgraph/microsoft-graph-docs-contrib) | 105 | docs, human-authored, product:Microsoft Graph, release-language, watchlist |
| [dotnet/blazor-samples](https://github.com/dotnet/blazor-samples) | 103 | human-authored, samples, security, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 150 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: agent, sdk |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 137 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 136 | products: Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 134 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: sdk |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 133 | products: Azure SDK; orgs: Azure; keywords: release, sdk |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 132 | orgs: Azure; keywords: release |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 123 | products: Azure AI, Azure SDK; orgs: Azure; keywords: agent, sdk |
| [dotnet/msbuild](https://github.com/dotnet/msbuild) | 122 | products: Azure AI, Azure SDK; keywords: agent, sdk |
| [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | 120 | products: Microsoft Graph; keywords: copilot, graph, security |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 119 | orgs: Azure |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | 117 | orgs: Azure |
| [dotnet/docs-mobile](https://github.com/dotnet/docs-mobile) | 113 | keywords: security |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | orgs: MicrosoftDocs |
| [microsoftgraph/microsoft-graph-docs-contrib](https://github.com/microsoftgraph/microsoft-graph-docs-contrib) | 105 | products: Microsoft Graph; orgs: microsoftgraph; keywords: graph, release |
| [dotnet/blazor-samples](https://github.com/dotnet/blazor-samples) | 103 | keywords: security |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Hci.Vm_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Hci.Vm_1.0.0-beta.3) | `2026-12-11T04:42:03Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/batch/armbatch/v5.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/batch/armbatch/v5.0.0) | `2026-12-11T03:25:32Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [appnet 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/appnet-1.0.0) | `2026-12-11T03:17:56Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-appnetwork_1.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-appnetwork_1.0.0) | `2026-12-11T00:51:11Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/batch_14.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/batch_14.0.0) | `2026-12-11T00:46:31Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [samples-d3fb6aa](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-d3fb6aa) | `2026-12-11T00:35:46Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [samples-0ea8677](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-0ea8677) | `2026-12-11T00:16:59Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [aksarc 2.0.0b46](https://github.com/Azure/azure-cli-extensions/releases/tag/aksarc-2.0.0b46) | `2026-12-11T00:02:37Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/ai-projects_2.12.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-projects_2.12.0) | `2026-12-10T23:44:43Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-ai-projects_2.12.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-projects_2.12.0) | `2026-12-10T21:29:34Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/appnetwork/armappnetwork/v1.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/appnetwork/armappnetwork/v1.0.0) | `2026-12-10T20:41:44Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-netapp_19.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-netapp_19.1.0) | `2026-12-10T20:06:36Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-netapp_26.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-netapp_26.1.0) | `2026-12-10T19:13:29Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-containerinstance_12.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-containerinstance_12.0.0) | `2026-12-10T18:08:11Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/containerinstance/armcontainerinstance/v4.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/containerinstance/armcontainerinstance/v4.0.0) | `2026-12-10T18:03:46Z` |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | [v0.3.0](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/releases/tag/v0.3.0) | `2026-12-10T14:43:01Z` |
| [dotnet/msbuild](https://github.com/dotnet/msbuild) | [v18.13.1](https://github.com/dotnet/msbuild/releases/tag/v18.13.1) | `2026-12-10T14:32:18Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [health-models 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/health-models-1.0.0) | `2026-12-10T13:07:21Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [vm-repair 2.5.2](https://github.com/Azure/azure-cli-extensions/releases/tag/vm-repair-2.5.2) | `2026-12-10T11:53:49Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.NetworkSecurity_1.0.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.NetworkSecurity_1.0.0-beta.2) | `2026-12-10T11:30:00Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-template-two_1.0.0b7166698](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template-two_1.0.0b7166698) | `2026-12-10T11:18:04Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-paloaltonetworks-ngfw_1.4.0-beta.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-paloaltonetworks-ngfw_1.4.0-beta.1) | `2026-12-10T11:15:11Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-template_1.0.0b7166698](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template_1.0.0b7166698) | `2026-12-10T10:44:29Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-loganalytics_2.3.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-loganalytics_2.3.0) | `2026-12-10T10:33:21Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-napsteromniagentapi_1.0.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-napsteromniagentapi_1.0.0) | `2026-12-10T10:32:37Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 4 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 5 |
| removed_repos | 0 |

## Recently Created Repositories

| Repository | Category | Created |
| --- | --- | --- |
| [MicrosoftLearning/FBC_AI_Workforce_Accelerator](https://github.com/MicrosoftLearning/FBC_AI_Workforce_Accelerator) | training | `2026-12-10T02:45:53Z` |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 56 |
| samples | 36 |
| training | 6 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 21 |
| Azure | 18 |
| microsoft | 18 |
| dotnet | 14 |
| Azure-Samples | 13 |
| OfficeDev | 5 |
| microsoftgraph | 5 |
| MicrosoftLearning | 4 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 150 | docs | 25 | 5 | `2026-12-11T06:31:03Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 137 | docs | 12 | 5 | `2026-12-11T06:11:22Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 136 | docs | 11 | 5 | `2026-12-11T01:26:57Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 134 | docs | 19 | 5 | `2026-12-11T02:21:28Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 133 | docs | 8 | 3 | `2026-12-11T06:25:08Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 132 | docs | 7 | 4 | `2026-12-11T03:17:02Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 123 | samples | 8 | 3 | `2026-12-11T01:20:54Z` |
| [dotnet/msbuild](https://github.com/dotnet/msbuild) | 122 | docs | 7 | 1 | `2026-12-10T18:12:24Z` |
| [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | 120 | samples | 20 | 0 | `2026-12-10T11:26:11Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 119 | samples | 4 | 2 | `2026-12-11T00:35:10Z` |
| [Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment) | 117 | samples | 2 | 1 | `2026-12-10T16:53:48Z` |
| [dotnet/docs-mobile](https://github.com/dotnet/docs-mobile) | 113 | docs | 3 | 0 | `2026-12-10T17:46:20Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 110 | docs | 45 | 0 | `2026-12-11T06:10:13Z` |
| [microsoftgraph/microsoft-graph-docs-contrib](https://github.com/microsoftgraph/microsoft-graph-docs-contrib) | 105 | docs | 20 | 0 | `2026-12-11T00:44:40Z` |
| [dotnet/blazor-samples](https://github.com/dotnet/blazor-samples) | 103 | samples | 3 | 0 | `2026-12-10T19:37:39Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs | 79 | 0 | `2026-12-11T06:11:20Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 100 | docs | 35 | 0 | `2026-12-10T23:37:05Z` |
| [MicrosoftDocs/powerapps-docs](https://github.com/MicrosoftDocs/powerapps-docs) | 92 | docs | 7 | 0 | `2026-12-11T01:11:35Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 91 | docs | 16 | 0 | `2026-12-10T23:33:21Z` |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 91 | docs | 6 | 0 | `2026-12-10T19:44:02Z` |

## Repository Details

### MicrosoftDocs/azure-docs (79 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/73e0303694f4ed58c763881a9fd17e3f423f0941) - `2026-12-11T06:11:20Z` - Learn Build Service GitHub App
- [Merge pull request #323615 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/4cc50ad950d372b6cfb93d966d6bbafd6d8c3285) - `2026-12-11T06:06:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323595 from zhiyuanliang-ms/zhiyuanliang/update-p…](https://github.com/MicrosoftDocs/azure-docs/commit/654e8305d1de746c1a1a02507b45340da4d33e41) - `2026-12-11T05:40:32Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #323613 from rosydutt22/patch-6](https://github.com/MicrosoftDocs/azure-docs/commit/f42e87d423187ac53d8949bd3f5c8bef5eacf4f5) - `2026-12-11T00:59:16Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Remove VMware HCX licensing and upgrade details](https://github.com/MicrosoftDocs/azure-docs/commit/df534c0c7680ea3e929e9563e140ee85bbc94efe) - `2026-12-11T00:41:56Z` - Rosy Dutt (@rosydutt22)

### dotnet/runtime (49 commit(s), signal 65)

Tags: `docs, human-authored`

- [Avoid allocations in nullable box null checks (#139050)](https://github.com/dotnet/runtime/commit/cc588db7b119533ae03096de78b0305c39336a45) - `2026-12-11T05:40:00Z` - Vlad Brezae (@BrzVlad) - PR: [Avoid allocations in nullable box null checks](https://github.com/dotnet/runtime/pull/139050)
- [JIT: Ensure required narrowing when optimizing away a box (#138661)](https://github.com/dotnet/runtime/commit/3cb9d6806c92bed46a616e172a368d5c549a410a) - `2026-12-11T04:46:23Z` - Rachel Jarvi (@rcj1) - PR: [JIT: Ensure required narrowing when optimizing away a box](https://github.com/dotnet/runtime/pull/138661)
- [Fix StackWalk SetContextWorker size check for XSTATE contexts (#139073)](https://github.com/dotnet/runtime/commit/0796d384153fe1b57d1fd9fca9e1d2c56750abbb) - `2026-12-11T04:45:43Z` - Rachel Jarvi (@rcj1) - PR: [Fix StackWalk SetContextWorker size check for XSTATE contexts](https://github.com/dotnet/runtime/pull/139073)
- [Enable software write watch for NativeAOT on arm32 (#138773)](https://github.com/dotnet/runtime/commit/3a79be74f4e577f6739e9335b3a7ca4a07b7f9bc) - `2026-12-11T04:17:15Z` - lltwist (@lltwist) - PR: [Enable software write watch for NativeAOT on arm32](https://github.com/dotnet/runtime/pull/138773)
- [Simplify first-chance exception metrics on .NET 12+ (#139021)](https://github.com/dotnet/runtime/commit/0e2aad58bd53b24778486b5ea99af7005ee0c9a0) - `2026-12-11T04:12:33Z` - Jan Kotas (@jkotas) - PR: [Simplify first-chance exception metrics on .NET 12+](https://github.com/dotnet/runtime/pull/139021)

### MicrosoftDocs/fabric-docs (45 commit(s), signal 110)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #3599 from MicrosoftDocs/main639325661954317490syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/146c9c7518206d8c4d6d320b34d0645f7ac71be8) - `2026-12-11T06:10:13Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3599)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/7ab4e0b0f824d2c6655240fd841857645bbdd0af) - `2026-12-11T06:09:50Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3599)
- [Merge pull request #17793 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/b013382255f240d07ae7ef2a8894de79d8681a76) - `2026-12-11T06:06:45Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3599)
- [Merge pull request #17790 from knshivaprasad/fix/delegated-shortcuts-…](https://github.com/MicrosoftDocs/fabric-docs/commit/1ba57d21907980e466d6ac4ca6d5a0e0df8a97ba) - `2026-12-11T01:24:36Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3599)
- [Mark delegated OneLake shortcuts as public preview](https://github.com/MicrosoftDocs/fabric-docs/commit/f2e565ad5b975cda04119f8db9b3126cd9828373) - `2026-12-11T01:20:02Z` - Shiv Narayanan - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3599)

### MicrosoftDocs/sql-docs (35 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/08563bdcdf9f4592965f72df2f36f48bf385479d) - `2026-12-10T23:37:05Z` - Learn Build Service GitHub App
- [Merge pull request #38984 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/4c1fe3de3b8249dedc396f579732ac9b6de8ca4b) - `2026-12-10T23:35:09Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #38631 from dnethi/patch-11](https://github.com/MicrosoftDocs/sql-docs/commit/56bc31f4ea348fffc4ae5e48d57911166a141190) - `2026-12-10T20:20:03Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #38966 from dnethi/patch-12](https://github.com/MicrosoftDocs/sql-docs/commit/e40dd0687af8cd72a8dc43ab7e5effd3d6943fc3) - `2026-12-10T19:38:25Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Apply suggestion from @learn-build-service-prod-08[bot]](https://github.com/MicrosoftDocs/sql-docs/commit/cd9c157b1e6725d9d2c7b2e226ce84778edabe66) - `2026-12-10T19:37:08Z` - Dinakar Nethi (@dnethi)

### Azure/azure-sdk-for-net (25 commit(s), signal 150)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist`

- Release: [Azure.ResourceManager.Hci.Vm_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Hci.Vm_1.0.0-beta.3) - `2026-12-11T04:42:03Z`
- Release: [Azure.ResourceManager.NetworkSecurity_1.0.0-beta.2](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.NetworkSecurity_1.0.0-beta.2) - `2026-12-10T11:30:00Z`
- Release: [Azure.Template_1.0.3-beta.7166685](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Template_1.0.3-beta.7166685) - `2026-12-10T09:53:39Z`
- Release: [Azure.ResourceManager.HorizonDB_1.0.0-beta.3](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.HorizonDB_1.0.0-beta.3) - `2026-12-10T08:26:40Z`
- Release: [Azure.Template_1.0.3-beta.7166041](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Template_1.0.3-beta.7166041) - `2026-12-10T07:13:40Z`
- [[AgentServer] Address Invocations 1.0.0 APIView feedback (#65546)](https://github.com/Azure/azure-sdk-for-net/commit/8ce41dfdd86fad2347dcf061883259e2a3b2c15d) - `2026-12-11T06:31:03Z` - Shiva S (@Shivakishore14) - PR: [[AgentServer] Address Invocations 1.0.0 APIView feedback](https://github.com/Azure/azure-sdk-for-net/pull/65546)
- [Update UnbrandedGeneratorVersion to 1.0.0-alpha.20261210.4 (#65590)](https://github.com/Azure/azure-sdk-for-net/commit/bae6a0b6eaf72d2af0202e20bb60c1331b0fb462) - `2026-12-11T04:57:25Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update UnbrandedGeneratorVersion to 1.0.0-alpha.20261210.4](https://github.com/Azure/azure-sdk-for-net/pull/65590)
- [Patch System.Text.Json to 10.0.16 (#65582)](https://github.com/Azure/azure-sdk-for-net/commit/8b83e457efc65c4326b6c4ebf06b093b67341583) - `2026-12-11T04:16:07Z` - Jorge Rangel (@jorgerangel-msft) - PR: [Patch System.Text.Json to 10.0.16](https://github.com/Azure/azure-sdk-for-net/pull/65582)
- [[AutoPR Azure.ResourceManager.Hci.Vm]-generated-from-SDK Generation -…](https://github.com/Azure/azure-sdk-for-net/commit/202bb28c9ef981cb1784c5219ce4751a67f5134f) - `2026-12-11T03:25:27Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR Azure.ResourceManager.Hci.Vm]-generated-from-SDK Generation - .NET-6971795](https://github.com/Azure/azure-sdk-for-net/pull/63886)
- [[AutoPR Azure.ResourceManager.Compute.WorkloadManager]-generated-from…](https://github.com/Azure/azure-sdk-for-net/commit/6466731587599b59afea783dc8a35fcb2e3cb630) - `2026-12-11T02:36:05Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR Azure.ResourceManager.Compute.WorkloadManager]-generated-from-SDK Generation - .NET-7140288](https://github.com/Azure/azure-sdk-for-net/pull/65341)

### Azure-Samples/pizza-mcp-agents (25 commit(s), signal 40)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump esbuild and tsx in /src/pizza-data (#86)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/387a78b0099a1d5e7871fd32762cfd4a29a8e35c) - `2026-12-10T13:54:49Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump esbuild and tsx in /src/pizza-data](https://github.com/Azure-Samples/pizza-mcp-agents/pull/86)
- [chore(deps): bump the github-actions group across 1 directory with 7 …](https://github.com/Azure-Samples/pizza-mcp-agents/commit/4f3ac3102a2699e143a1e7dec6b82969dbe88be6) - `2026-12-10T13:54:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the github-actions group across 1 directory with 7 updates](https://github.com/Azure-Samples/pizza-mcp-agents/pull/157)
- [chore(deps): bump lodash from 4.17.21 to 4.18.1 in /src/registration-…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/ad9f5f4a4d542075deb92aa456c7ff43f57584aa) - `2026-12-10T13:54:17Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump lodash from 4.17.21 to 4.18.1 in /src/registration-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/60)
- [chore(deps-dev): bump lodash from 4.17.21 to 4.18.1 in /src/pizza-web…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/c87157be9ccb95b43e63852765f81ec6b0b9a696) - `2026-12-10T13:54:04Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump lodash from 4.17.21 to 4.18.1 in /src/pizza-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/61)
- [chore(deps): bump lodash in /src/registration-webapp (#63)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/672c0a4d95b9a2a608914620c48a62bbc3f0c743) - `2026-12-10T13:53:52Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump lodash from 4.17.21 to 4.18.1 in /src/registration-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/63)

### microsoftgraph/microsoft-graph-docs-contrib (20 commit(s), signal 105)

Tags: `docs, human-authored, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #10134 from microsoftgraph/main639325466519884334s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/e488f92c8e8058c7f024906423dea90327b29229) - `2026-12-11T00:44:40Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10134)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/d10fd85a339212eb723aeeb5d39136282fa3b090) - `2026-12-11T00:44:07Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10134)
- [Merge pull request #30090 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/de324be85a8892bbde90058bfb5a9c1d8324b932) - `2026-12-11T00:37:46Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10134)
- [Document pull print releaseWait change notifications (#29951)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/cc4ce99415451d42417928b6bab986ce69aca8ad) - `2026-12-10T19:59:11Z` - nilakhan (@nilakhan) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10134)
- [MCP Server for IT Admins: fix request_access troubleshooting and add …](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/cceba300454ae53843251243143500dd9bf2687a) - `2026-12-10T19:31:34Z` - Luca Spolidoro [MSFT] (@Licantrop0) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10134)

### OfficeDev/Microsoft-Teams-Samples (20 commit(s), signal 120)

Tags: `human-authored, product:Microsoft Graph, samples, security, watchlist`

- [Merge pull request #2562 from OfficeDev/copilot/fix-teamsjs-jwt-seria…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/91dd703c279d4a200db23c1a68ac7cc3c9bd5084) - `2026-12-10T11:26:11Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix: remediate high-severity TeamsJS JWT and serialization alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2562)
- [Merge remote-tracking branch 'origin/main' into copilot/fix-teamsjs-j…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/7556487a3bec1b0c9ffe15d6874b2d8e451f628b) - `2026-12-10T11:20:02Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix: remediate high-severity TeamsJS JWT and serialization alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2562)
- [Merge pull request #2561 from OfficeDev/copilot/fix-teamsjs-high-babe…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/a8e1a8768c7fe1158034e96ee587973bbbe5d15f) - `2026-12-10T10:59:03Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix(deps): remediate TeamsJS Babel and cryptography high alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2561)
- [fix: remediate TeamsJS JWT and serialization security alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/6eeec5b4f80fc2951fec61e6d8f120a0da0303d6) - `2026-12-10T10:57:32Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix: remediate high-severity TeamsJS JWT and serialization alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2562)
- [fix(deps): address TeamsJS Babel and cryptography high alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/9a461f381aca2f834bfe563aa4d57fb3ec1b04ab) - `2026-12-10T10:43:28Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [fix(deps): remediate TeamsJS Babel and cryptography high alerts](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2561)

### Azure/azure-sdk-for-java (19 commit(s), signal 134)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [com.azure.resourcemanager+azure-resourcemanager-paloaltonetworks-ngfw_1.4.0-beta.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-paloaltonetworks-ngfw_1.4.0-beta.1) - `2026-12-10T11:15:11Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-loganalytics_2.3.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-loganalytics_2.3.0) - `2026-12-10T10:33:21Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-napsteromniagentapi_1.0.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-napsteromniagentapi_1.0.0) - `2026-12-10T10:32:37Z`
- Release: [com.azure+azure-sdk-template_1.2.1-beta.7166681](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template_1.2.1-beta.7166681) - `2026-12-10T09:58:17Z`
- Release: [com.azure+azure-sdk-template_1.2.1-beta.7166028](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-sdk-template_1.2.1-beta.7166028) - `2026-12-10T07:11:25Z`
- [Use staged Maven mirror settings for Java API review builds (#51615)](https://github.com/Azure/azure-sdk-for-java/commit/3cd299a679d10494602627fcb7149f2a21d46474) - `2026-12-11T02:21:28Z` - Weidong Xu (@weidongxu-microsoft) - PR: [Use staged Maven mirror settings for Java API reviews](https://github.com/Azure/azure-sdk-for-java/pull/51615)
- [Sync eng/common for Tools PR 17212 (#51587)](https://github.com/Azure/azure-sdk-for-java/commit/af2dc8f52ef1ddf00731267cfb52b958a301c88e) - `2026-12-11T01:27:13Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17212](https://github.com/Azure/azure-sdk-for-java/pull/51587)
- [[Storage] Fix content MD5 on BlobProperties returned by ranged downlo…](https://github.com/Azure/azure-sdk-for-java/commit/4c50d30e1edb0e79de0ce5c2b4ec41615f5f0c8c) - `2026-12-10T18:53:23Z` - browndav-msft (@browndav-msft) - PR: [[Storage] Fix content MD5 on BlobProperties returned by ranged downloads](https://github.com/Azure/azure-sdk-for-java/pull/51600)
- [[skip ci] [Automation] Generate SDK based on TypeSpec 0.50.0 (#51623)](https://github.com/Azure/azure-sdk-for-java/commit/8c98968b9fdc9196c19ecdb89d4d4148685fe2ef) - `2026-12-10T15:22:20Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] [Automation] Generate SDK based on TypeSpec 0.50.0](https://github.com/Azure/azure-sdk-for-java/pull/51623)
- [Modify CODEOWNERS to adjust file ownership (#51610)](https://github.com/Azure/azure-sdk-for-java/commit/d44ffd8967796982c14e5c6b43ecb8868e79fa24) - `2026-12-10T14:16:30Z` - vcolin7 (@vcolin7) - PR: [Updated CODEOWNERS to explicitly name `@Azure/azure-java-sdk` in `/.github` subfolder entries](https://github.com/Azure/azure-sdk-for-java/pull/51610)

### dotnet/AspNetCore.Docs (19 commit(s), signal 59)

Tags: `docs, human-authored`

- [Inline HybridCache overview content (#38291)](https://github.com/dotnet/AspNetCore.Docs/commit/417129bcc336ccfe85ea4d6c37c4a70643742847) - `2026-12-10T19:17:53Z` - Luke Latham (@guardrex) - PR: [Inline HybridCache overview content](https://github.com/dotnet/AspNetCore.Docs/pull/38291)
- [Reconfig repo to remove guardrex (#38315)](https://github.com/dotnet/AspNetCore.Docs/commit/230a780918f54d0c111e0c8403c0a9d5b717cacb) - `2026-12-10T19:03:18Z` - Luke Latham (@guardrex) - PR: [Remove guardrex 🦖 from the repo](https://github.com/dotnet/AspNetCore.Docs/pull/38315)
- [Document 0.0.0.0 and [::] wildcards in ForwardedHeadersOptions.Allowe…](https://github.com/dotnet/AspNetCore.Docs/commit/3a29d48a5a9ee65acbafb3e1d34adf467494b883) - `2026-12-10T17:19:21Z` - Roman Konecny (@rokonec) - PR: [Document 0.0.0.0 and [::] wildcards in ForwardedHeadersOptions.AllowedHosts](https://github.com/dotnet/AspNetCore.Docs/pull/38312)
- [Add NCache.OSS.Caching.Hybrid (NCache-HybridCache) coverage (#38289)](https://github.com/dotnet/AspNetCore.Docs/commit/ab79d45daa09e5615c0c86c4cb4a733802672ae4) - `2026-12-10T16:36:40Z` - Faisal Iqbal (@ncache-admin) - PR: [Add NCache.OSS.Caching.Hybrid (NCache-HybridCache) coverage](https://github.com/dotnet/AspNetCore.Docs/pull/38289)
- [Bump System.Numerics.Vectors across 2 directories (#38310)](https://github.com/dotnet/AspNetCore.Docs/commit/ef0705f3d91615cf18391ce4f36031174fcb5c32) - `2026-12-10T05:41:22Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.Numerics.Vectors across 2 directories](https://github.com/dotnet/AspNetCore.Docs/pull/38310)

### microsoft/onnxruntime (16 commit(s), signal 56)

Tags: `human-authored, samples`

- [[WebGPU] Fix shader key collisions (#34220)](https://github.com/microsoft/onnxruntime/commit/f41b0ea54ecb3fff908b2c06614f4c0cbcfe93c9) - `2026-12-11T02:39:18Z` - Edward Chen (@edgchen1) - PR: [[WebGPU] Fix shader key collisions](https://github.com/microsoft/onnxruntime/pull/34220)
- [Validate SparseAttention inputs and return status on runtime checks (…](https://github.com/microsoft/onnxruntime/commit/90737426c8e0d22e1217fc4c188c12e9b6137f1b) - `2026-12-10T23:38:13Z` - Gopalakrishnan Nallasamy (@GopalakrishnanN) - PR: [Validate SparseAttention inputs and return status on runtime checks](https://github.com/microsoft/onnxruntime/pull/34367)
- [Remove prebuilt DXC download from Windows WebGPU packaging (#34467)](https://github.com/microsoft/onnxruntime/commit/588ac885b5b67557f41b44862a6f74fb2f1cec86) - `2026-12-10T23:01:13Z` - Edward Chen (@edgchen1) - PR: [Remove prebuilt DXC download from Windows WebGPU packaging](https://github.com/microsoft/onnxruntime/pull/34467)
- [[CUDA/CPU] Add Inkling-2-Mini operators, relative-bias PagedAttention…](https://github.com/microsoft/onnxruntime/commit/e332cb36781f2fe5b66c89234f9acd6be979da02) - `2026-12-10T17:33:56Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA/CPU] Add Inkling-2-Mini operators, relative-bias PagedAttention, and SM12.x MoE/Conv optimizations](https://github.com/microsoft/onnxruntime/pull/34371)
- [[CUDA] Upgrade MoEPacked offload (elastic VMM, 2-8 GPU peer co-execut…](https://github.com/microsoft/onnxruntime/commit/d38bbcb3be38ddd73e95e3de03ef464a3d81913b) - `2026-12-10T17:33:55Z` - Tianlei Wu (@tianleiwu) - PR: [[CUDA] Upgrade MoEPacked offload (elastic VMM, 2-8 GPU peer co-execution, fused routing/SiTU) and L2-aware kernels](https://github.com/microsoft/onnxruntime/pull/34396)

### MicrosoftDocs/entra-docs (16 commit(s), signal 91)

Tags: `docs, human-authored, product:Azure AI, product:Microsoft Graph, watchlist`

- [Merge pull request #15269 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/07d28f75aad6a110d106bfb8eb1dcba1d6fea97d) - `2026-12-10T23:33:21Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Clarify refresh token lifetimes for federated public clients (#15256)](https://github.com/MicrosoftDocs/entra-docs/commit/5f6ad61f847493f4851c57fdd7281f02d86a2806) - `2026-12-10T20:22:19Z` - vimrang (@vimrang)
- [Document custom-role administrative unit permissions (#15217)](https://github.com/MicrosoftDocs/entra-docs/commit/768b88018699dccd072d94457a599ea6ea7622d0) - `2026-12-10T18:49:36Z` - saiatluri4949 (@saiatluri4949)
- [Merge pull request #15264 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/6f10b7fee757ce381d41cd7975f1e38cf5d0c52e) - `2026-12-10T18:34:39Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15247 from ebasseri/ebasseri-agent-risk-graph-cor…](https://github.com/MicrosoftDocs/entra-docs/commit/32277520a77695e7daf36ac2f95fde39b4cd9ca8) - `2026-12-10T17:55:26Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### MicrosoftDocs/azure-docs-sdk-dotnet (13 commit(s), signal 88)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/106210f63206fbc77b5584819d5fb0f89b4775fc) - `2026-12-11T06:27:04Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/3afa95bcdef56e5d3e51e0fcac69eb09eff16f60) - `2026-12-11T04:58:17Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/e8ac2e9b8b6049f02a19a331df71b63e97ebc1a2) - `2026-12-11T02:11:13Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/56b8b79ab7d3866c0bc5a9ee61d1acd13f0067e2) - `2026-12-10T23:47:32Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/a6beb186fd5ad0e21869a7098e3932ff5973c892) - `2026-12-10T11:48:21Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/learn (13 commit(s), signal 88)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/b0d63b70a101fa7041e53df6de381af0e20499a3) - `2026-12-10T23:22:11Z` - Learn Build Service GitHub App
- [Merge pull request #57120 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/3cf208772eb437c9cf951525c2bd49ae87dcb893) - `2026-12-10T23:08:56Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [New quantum module (#57118) (#57119)](https://github.com/MicrosoftDocs/learn/commit/4ae7186b4e2e44cf1ca7c9c3a9a7c2e75ee88929) - `2026-12-10T22:52:51Z` - Graeme Malcolm (@GraemeMalcolm)
- [Retire training module - Void detection on Edge devices (#56815)](https://github.com/MicrosoftDocs/learn/commit/1ed3164e3e3009944c8167c9e090bdf3619750a5) - `2026-12-10T20:31:23Z` - Mick Alberts (@v-albemi)
- [Complete Sovereignty learning path with all 13 current modules (#57115)](https://github.com/MicrosoftDocs/learn/commit/813f2ca7affee8d8ba41508a00f79ee80f617c95) - `2026-12-10T20:14:18Z` - madiepev (@madiepev)

### Azure/azure-quickstart-templates (13 commit(s), signal 88)

Tags: `human-authored, samples, watchlist`

- [Normalize parameter default casing in migration comparisons (#14950)](https://github.com/Azure/azure-quickstart-templates/commit/e3490ef36069d3e625cf4edeb5e4a7e9ccc1fae1) - `2026-12-10T22:42:43Z` - Anthony Martin (@anthony-c-martin) - PR: [Bicep migration: Normalize parameter default casing](https://github.com/Azure/azure-quickstart-templates/pull/14950)
- [Support Boolean constants in migration snapshots (#14952)](https://github.com/Azure/azure-quickstart-templates/commit/ee15f354b30477e8d18069a7e316132f01d15861) - `2026-12-10T22:42:39Z` - Anthony Martin (@anthony-c-martin) - PR: [Support Boolean constants in migration snapshots](https://github.com/Azure/azure-quickstart-templates/pull/14952)
- [[Bicep Migration] Convert 39 quickstarts with Tier 1 equivalence chec…](https://github.com/Azure/azure-quickstart-templates/commit/bed639cd7072d8f6b2b9b96dfc2c06b0e96c3123) - `2026-12-10T19:02:26Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Convert 39 quickstarts with equivalence checks](https://github.com/Azure/azure-quickstart-templates/pull/14946)
- [[Bicep Migration] Convert 48 quickstarts with equivalence checks (#14…](https://github.com/Azure/azure-quickstart-templates/commit/a306913ff2ffc900b8b3d35b1e6271b1f3f78ee0) - `2026-12-10T19:01:09Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Convert 48 quickstarts with snapshot equivalence checks](https://github.com/Azure/azure-quickstart-templates/pull/14938)
- [[Bicep Migration] Convert extended zones VM quickstart (#14949)](https://github.com/Azure/azure-quickstart-templates/commit/a38b01a2d42523b26a8872d3e1892f2f5bc65e2e) - `2026-12-10T18:59:40Z` - Anthony Martin (@anthony-c-martin) - PR: [[Bicep Migration] Convert extended zones VM quickstart](https://github.com/Azure/azure-quickstart-templates/pull/14949)

### Azure/azure-sdk-for-js (12 commit(s), signal 137)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [@azure/arm-appnetwork_1.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-appnetwork_1.0.0) - `2026-12-11T00:51:11Z`
- Release: [@azure/batch_14.0.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/batch_14.0.0) - `2026-12-11T00:46:31Z`
- Release: [@azure/ai-projects_2.12.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-projects_2.12.0) - `2026-12-10T23:44:43Z`
- Release: [@azure/arm-netapp_26.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-netapp_26.1.0) - `2026-12-10T19:13:29Z`
- Release: [@azure/arm-compute_25.3.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-compute_25.3.1) - `2026-12-10T05:39:31Z`
- [[storage] Restore the service's error message and details on failed r…](https://github.com/Azure/azure-sdk-for-js/commit/8ae36c8bddd5e58682d91ccd9278113a3e7b1c22) - `2026-12-11T06:11:22Z` - Anubhav (@aanubhav-msft) - PR: [[storage] Restore the service's error message and details on failed requests](https://github.com/Azure/azure-sdk-for-js/pull/40864)
- [Sync eng/common directory with azure-sdk-tools for PR 17212 (#41083)](https://github.com/Azure/azure-sdk-for-js/commit/edfb8a2eabfe85e73143d85da228c47ec579fef5) - `2026-12-11T01:27:04Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17212](https://github.com/Azure/azure-sdk-for-js/pull/41083)
- [[AutoPR @azure-arm-appnetwork]-generated-from-SDK Generation - JS-716…](https://github.com/Azure/azure-sdk-for-js/commit/9263eccf2d3f963de39d4b50dccd3b5183ae1e02) - `2026-12-11T00:12:57Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-appnetwork]-generated-from-SDK Generation - JS-7160588](https://github.com/Azure/azure-sdk-for-js/pull/41063)
- [[Batch] Set 14.0.0 release date (#41110)](https://github.com/Azure/azure-sdk-for-js/commit/7151fdedd6bd260048abbcea4cb32f5ba1d95284) - `2026-12-10T22:55:21Z` - iwang2 (@iwang2) - PR: [[Batch] Set 14.0.0 release date](https://github.com/Azure/azure-sdk-for-js/pull/41110)
- [Remove retired Azure Germany references from Identity docs (#41099)](https://github.com/Azure/azure-sdk-for-js/commit/6d010f17b371250c268a377adac72bfe89133d9d) - `2026-12-10T20:48:58Z` - Jeremy Meng (@jeremymeng) - PR: [Remove retired Azure Germany references from Identity docs](https://github.com/Azure/azure-sdk-for-js/pull/41099)

### microsoft/AZD-for-beginners (12 commit(s), signal 52)

Tags: `human-authored, samples`

- [Merge pull request #182 from microsoft/leestott-opentelemetry-depende…](https://github.com/microsoft/AZD-for-beginners/commit/01cdb3ccd783219a28482494f0c4a5b17e32e722) - `2026-12-10T22:28:46Z` - Lee Stott (@leestott) - PR: [Fix sensitive query exposure in HTTP telemetry](https://github.com/microsoft/AZD-for-beginners/pull/182)
- [fix: redact sensitive HTTP telemetry query parameters](https://github.com/microsoft/AZD-for-beginners/commit/22a5c76bf8870fa101ec3c5793f3311eb4c70b2d) - `2026-12-10T22:27:33Z` - Lee Stott (@leestott) - PR: [Fix sensitive query exposure in HTTP telemetry](https://github.com/microsoft/AZD-for-beginners/pull/182)
- [Merge pull request #181 from microsoft/leestott-cleanup-confirmation](https://github.com/microsoft/AZD-for-beginners/commit/bbc07009ae5e5ce50051847c44a41ec89db35da8) - `2026-12-10T15:32:31Z` - Lee Stott (@leestott) - PR: [Record verified retail cleanup completion](https://github.com/microsoft/AZD-for-beginners/pull/181)
- [Record verified retail cleanup completion](https://github.com/microsoft/AZD-for-beginners/commit/9a67065ac925ca1333ba0eae65d5f5199eb6584b) - `2026-12-10T15:30:39Z` - Lee Stott (@leestott) - PR: [Record verified retail cleanup completion](https://github.com/microsoft/AZD-for-beginners/pull/181)
- [Merge pull request #179 from hyoshioka0128/patch-65](https://github.com/microsoft/AZD-for-beginners/commit/330ccabbf4e549532221081bdb62b2862e92c78a) - `2026-12-10T15:24:17Z` - Lee Stott (@leestott) - PR: [Translate Azure Developer CLI resources to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/179)

### dotnet/roslyn (12 commit(s), signal 87)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Verify IL assembler errors in test helpers (#86782)](https://github.com/dotnet/roslyn/commit/251f00a0a1e4141d75c8031b9782e504b36b3778) - `2026-12-10T22:02:11Z` - Fred Silberberg (@333fred) - PR: [Verify IL assembler errors in test helpers](https://github.com/dotnet/roslyn/pull/86782)
- [Ban Path.GetTempPath repo-wide (#86784)](https://github.com/dotnet/roslyn/commit/9fa0a44e950d8c6364f5888755a2b723948bce6c) - `2026-12-10T18:28:30Z` - Rikki Gibson (@RikkiGibson) - PR: [Ban Path.GetTempPath repo-wide](https://github.com/dotnet/roslyn/pull/86784)
- [Await stale CodeLens request assertion before server disposal (#86794)](https://github.com/dotnet/roslyn/commit/8e0f02d2e675b7d2005cbf3d56466574f07564d5) - `2026-12-10T18:27:00Z` - Jan Jones (@jjonescz) - PR: [Await stale CodeLens request assertion before server disposal](https://github.com/dotnet/roslyn/pull/86794)
- [Unsafe evolution: remove warning for pointers/sizeof with managed typ…](https://github.com/dotnet/roslyn/commit/da9c4acd29207cadaa510aebc5bad6b6abadbea9) - `2026-12-10T18:26:27Z` - Jan Jones (@jjonescz) - PR: [Unsafe evolution: remove warning for pointers/sizeof with managed types](https://github.com/dotnet/roslyn/pull/86773)
- [Inline arrays: disallow capture with address-of (#86325)](https://github.com/dotnet/roslyn/commit/8e73aa6826bf49a6c3f9ed56967034a0704adf69) - `2026-12-10T16:43:01Z` - Jan Jones (@jjonescz) - PR: [Inline arrays: disallow capture with address-of](https://github.com/dotnet/roslyn/pull/86325)

### MicrosoftDocs/azure-docs-sdk-node (11 commit(s), signal 86)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/73a3dad9990853f931e559127d7b563ac0928657) - `2026-12-11T01:42:27Z` - docsreference@microsoft.com
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/f4f89014fc08e1233c47fd2beaf6ae36a0fbb555) - `2026-12-11T00:58:13Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/ecb356c2e0cd183bab37c627a85b7dae6129a94e) - `2026-12-11T00:55:24Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/591bb1d886c2cfaab91ea9c5b0fea5ac88f5a5bc) - `2026-12-10T23:53:57Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/bce635cb32d3e6a912bef5660122a470f931275f) - `2026-12-10T23:04:59Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-python (11 commit(s), signal 136)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure-ai-projects_2.12.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-projects_2.12.0) - `2026-12-10T21:29:34Z`
- Release: [azure-mgmt-netapp_19.1.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-netapp_19.1.0) - `2026-12-10T20:06:36Z`
- Release: [azure-mgmt-containerinstance_12.0.0](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-containerinstance_12.0.0) - `2026-12-10T18:08:11Z`
- Release: [azure-template-two_1.0.0b7166698](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template-two_1.0.0b7166698) - `2026-12-10T11:18:04Z`
- Release: [azure-template_1.0.0b7166698](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-template_1.0.0b7166698) - `2026-12-10T10:44:29Z`
- [Sync eng/common for Tools PR 17212 (#50339)](https://github.com/Azure/azure-sdk-for-python/commit/6c0b32bf39e1c5011b29c0e9108b82780b1578ee) - `2026-12-11T01:26:57Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17212](https://github.com/Azure/azure-sdk-for-python/pull/50339)
- [Distro release 1.8.13 (#50371)](https://github.com/Azure/azure-sdk-for-python/commit/2b98c11a9200e76c4cf1cbeddf25b2c09031fdad) - `2026-12-11T00:15:55Z` - Radhika Gupta (@rads-1996) - PR: [Distro release 1.8.13](https://github.com/Azure/azure-sdk-for-python/pull/50371)
- [[Cosmos] Fix query result replay and loss during partition-split reco…](https://github.com/Azure/azure-sdk-for-python/commit/5f3966db2549535d2583181b973f1255d29f8eb8) - `2026-12-10T23:38:24Z` - Simon Moreno (@simorenoh) - PR: [[Cosmos] Fix query result replay and loss during partition-split recovery](https://github.com/Azure/azure-sdk-for-python/pull/50223)
- [Increment package version after release of azure-monitor-opentelemetr…](https://github.com/Azure/azure-sdk-for-python/commit/70319c9322cf6e4381251ce4d845e91d92ba3199) - `2026-12-10T21:15:35Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for monitor releases](https://github.com/Azure/azure-sdk-for-python/pull/50369)
- [Exporter release 1.0.0b61 (#50366)](https://github.com/Azure/azure-sdk-for-python/commit/5dd68ac07da1c3587da5d07cd8ae6623d1d2a668) - `2026-12-10T19:07:09Z` - Radhika Gupta (@rads-1996) - PR: [Exporter release 1.0.0b61](https://github.com/Azure/azure-sdk-for-python/pull/50366)

### microsoft/BuildXL (10 commit(s), signal 50)

Tags: `human-authored, samples`

- [Merged PR 984249: Remove .NET 9 target framework support](https://github.com/microsoft/BuildXL/commit/63ccbcff677e8676a05a50a25c3f696be77f6ed4) - `2026-12-11T01:36:10Z` - Michael Pysson (@mpysson)
- [Merged PR 983803: Move daemon tools to net11.0](https://github.com/microsoft/BuildXL/commit/2593dede417d97efb880914c0a468479a33f81f4) - `2026-12-11T01:16:02Z` - Oleksii Kononenko (@olkononenko)
- [Merged PR 983815: [WSL support] Unify symlink treatment for EBPF acro…](https://github.com/microsoft/BuildXL/commit/d604f2489a7b49ff0312fa0c91b14caf67bd7a6a) - `2026-12-10T23:55:37Z` - Serge Mera (@smera)
- [Merged PR 984193: Auto-mount bpf filesystem if needed](https://github.com/microsoft/BuildXL/commit/72068891a4eab3cc531657842a3c8571a85ae967) - `2026-12-10T23:27:18Z` - Serge Mera (@smera)
- [Merged PR 984082: Remove unused macOS runtime package](https://github.com/microsoft/BuildXL/commit/4ca735cf27908bd4f5ee9fb55ffd3d6644cd5ee9) - `2026-12-10T21:03:58Z` - Michael Pysson (@mpysson)

### MicrosoftDocs/azure-docs-sdk-python (9 commit(s), signal 84)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/9d874c0a94b251bd4581f6d443cbe4f7b6d960d5) - `2026-12-10T23:06:22Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/846301252a7dcebe29954f8c14c6dfada5bf901d) - `2026-12-10T21:59:14Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/ba73b791efcfb0a8f3750f07ded816ff0f3f6b59) - `2026-12-10T20:50:25Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/f7085206b18dfbd034304a88d55436bdc448e564) - `2026-12-10T20:26:33Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/06e75a57a8b067832d03a68421fbd05843861a69) - `2026-12-10T18:20:50Z` - azure-sdk (@azure-sdk)

### dotnet/docs (9 commit(s), signal 49)

Tags: `docs, human-authored`

- [Add additional undocumented C# 6 diagnostics (#57175)](https://github.com/dotnet/docs/commit/be195efe89f9e0137e46252bba08c71527f71f07) - `2026-12-10T22:28:31Z` - Bill Wagner (@BillWagner) - PR: [Add additional undocumented C# 6 diagnostics](https://github.com/dotnet/docs/pull/57175)
- [Fix RunWorkingDirectory default in MSBuild reference (#57161)](https://github.com/dotnet/docs/commit/ed8302271da2910d1bfdb7fba89fccc4135163ea) - `2026-12-10T20:55:53Z` - ANIKET GHOSH (@ketu98) - PR: [Fix RunWorkingDirectory default in MSBuild reference](https://github.com/dotnet/docs/pull/57161)
- [Clarify why the SafeHandle dispose sample still synchronizes Dispose(…](https://github.com/dotnet/docs/commit/dd6d5c177ca87ad2e7ca425a996bd527b49f8122) - `2026-12-10T20:55:13Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Clarify why the SafeHandle dispose sample still synchronizes Dispose(bool)](https://github.com/dotnet/docs/pull/57178)
- [Update msbuild-props.md for TargetFramework usage (#57158)](https://github.com/dotnet/docs/commit/d3f590e43d8c66b914ca2070c7778ad895bf710e) - `2026-12-10T20:11:39Z` - Drew Noakes (@drewnoakes) - PR: [Update msbuild-props.md for TargetFramework usage](https://github.com/dotnet/docs/pull/57158)
- [Note how to set supportedRuntime sku when a project multi-targets (#5…](https://github.com/dotnet/docs/commit/db00928c4d8f124605e1d3f342af808df2e12f78) - `2026-12-10T19:58:59Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Note how to set supportedRuntime sku when a project multi-targets](https://github.com/dotnet/docs/pull/57180)

### MicrosoftDocs/Xandr-docs (9 commit(s), signal 84)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/214ddca9d757022794f3f17cf72a69ee4cbd600a) - `2026-12-10T21:53:31Z` - Learn Build Service GitHub App
- [Merge pull request #1575 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/dcd718bbdb9c7559b32fa176bcf21dbc423a14be) - `2026-12-10T21:53:01Z` - Rick Garitta (@rgaritta)
- [Update to existing Bidder & Supply facing docs (#1574)](https://github.com/MicrosoftDocs/Xandr-docs/commit/b9303f46ab721f7bfe4fc3f80f88b3cbb877f97c) - `2026-12-10T21:50:48Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/22d91bc6286122a6aa816c3ef89033dd5d9c0702) - `2026-12-10T20:20:26Z` - Learn Build Service GitHub App
- [Merge pull request #1573 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/7ea970963e8405d9d54dab199816ffd993638112) - `2026-12-10T20:19:56Z` - Rick Garitta (@rgaritta)

### Azure/azure-sdk-for-go (8 commit(s), signal 133)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [sdk/resourcemanager/batch/armbatch/v5.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/batch/armbatch/v5.0.0) - `2026-12-11T03:25:32Z`
- Release: [sdk/resourcemanager/appnetwork/armappnetwork/v1.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/appnetwork/armappnetwork/v1.0.0) - `2026-12-10T20:41:44Z`
- Release: [sdk/resourcemanager/containerinstance/armcontainerinstance/v4.0.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/containerinstance/armcontainerinstance/v4.0.0) - `2026-12-10T18:03:46Z`
- [[App Configuration] prepare release v2.3.2 (#28235)](https://github.com/Azure/azure-sdk-for-go/commit/320af9c6de27e0ecca80175cbe799e6c3adb9124) - `2026-12-11T06:25:08Z` - linglingye001 (@linglingye001) - PR: [[App Configuration] prepare release v2.3.2](https://github.com/Azure/azure-sdk-for-go/pull/28235)
- [[App Configuration] fix AcceptDateTime when list settings/revisions (…](https://github.com/Azure/azure-sdk-for-go/commit/c7616902a1c126faec244699bf6ea438e874e22c) - `2026-12-11T04:16:11Z` - linglingye001 (@linglingye001) - PR: [[App Configuration] fix AcceptDateTime when list settings/revisions](https://github.com/Azure/azure-sdk-for-go/pull/28132)
- [[AutoPR sdk-resourcemanager/batch/armbatch]-generated-from-SDK Genera…](https://github.com/Azure/azure-sdk-for-go/commit/49eeb5ab72375832e46884ad8b66a057528c70d5) - `2026-12-11T02:46:07Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/batch/armbatch]-generated-from-SDK Generation - Go-7096345](https://github.com/Azure/azure-sdk-for-go/pull/28087)
- [Sync eng/common for Tools PR 17212 (#28214)](https://github.com/Azure/azure-sdk-for-go/commit/a61aabcc0661dc59db0d79e6397677dfe663ad32) - `2026-12-11T01:27:30Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17212](https://github.com/Azure/azure-sdk-for-go/pull/28214)
- [[AutoPR sdk-resourcemanager/appnetwork/armappnetwork]-generated-from-…](https://github.com/Azure/azure-sdk-for-go/commit/2f291a49556b7697704b3fc380ff6e7b2967dc14) - `2026-12-10T20:11:26Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/appnetwork/armappnetwork]-generated-from-SDK Generation - Go-7160592](https://github.com/Azure/azure-sdk-for-go/pull/28199)

### Azure/azure-dev (8 commit(s), signal 123)

Tags: `human-authored, product:Azure AI, product:Azure SDK, release, samples, watchlist`

- Release: [azd-ext-azure-ai-agents_1.3.1](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.3.1) - `2026-12-10T07:46:16Z`
- Release: [azd-ext-azure-ai-projects_1.1.3](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-projects_1.1.3) - `2026-12-10T07:18:59Z`
- Release: [azd-ext-azure-ai-connections_1.0.3](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-connections_1.0.3) - `2026-12-10T06:58:23Z`
- [Fix contributor documentation links (#11112)](https://github.com/Azure/azure-dev/commit/296e5a2e7eb68b2190fbe168cc1e907723832cbb) - `2026-12-11T01:20:54Z` - Kristen Womack (@kristenwomack) - PR: [Fix contributor documentation links](https://github.com/Azure/azure-dev/pull/11112)
- [Isolate spans in the VS RPC telemetry test (#11153)](https://github.com/Azure/azure-dev/commit/c183d247be4a8cbb8b03c0c651a8de6c8bfc2ba0) - `2026-12-11T00:26:09Z` - Richard Park (@richardpark-msft) - PR: [Isolate spans in the VS RPC telemetry test](https://github.com/Azure/azure-dev/pull/11153)
- [chore(deps): bump the github-actions group across 2 directories with …](https://github.com/Azure/azure-dev/commit/aa54e845bd7ad36c225b635d8f829ca4264cbd47) - `2026-12-10T23:02:59Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the github-actions group across 2 directories with 1 update](https://github.com/Azure/azure-dev/pull/11142)
- [[azure.ai.agents] Registry update for 1.3.1 (#11148)](https://github.com/Azure/azure-dev/commit/08a0aadabef10e56c3bbe977c8cfa6b0d0aaf9a0) - `2026-12-10T08:01:25Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.agents] Registry update for 1.3.1](https://github.com/Azure/azure-dev/pull/11148)
- [[azure.ai.projects] Registry update for 1.1.3 (#11146)](https://github.com/Azure/azure-dev/commit/1310a33e2913c67b5ebe7384afad4196ddc52d60) - `2026-12-10T07:43:50Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.projects] Registry update for 1.1.3](https://github.com/Azure/azure-dev/pull/11146)

### Azure/azure-cli-extensions (7 commit(s), signal 132)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [appnet 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/appnet-1.0.0) - `2026-12-11T03:17:56Z`
- Release: [aksarc 2.0.0b46](https://github.com/Azure/azure-cli-extensions/releases/tag/aksarc-2.0.0b46) - `2026-12-11T00:02:37Z`
- Release: [health-models 1.0.0](https://github.com/Azure/azure-cli-extensions/releases/tag/health-models-1.0.0) - `2026-12-10T13:07:21Z`
- Release: [vm-repair 2.5.2](https://github.com/Azure/azure-cli-extensions/releases/tag/vm-repair-2.5.2) - `2026-12-10T11:53:49Z`
- [[Release] Update index.json for extension [ appnet-1.0.0 ]](https://github.com/Azure/azure-cli-extensions/commit/cfa00798dabe174f8b31d7c4ad62f75d8c6833b8) - `2026-12-11T03:17:02Z` - Azure CLI Team (@azclibot)
- [[appnet] Add stable extension for API 2026-11-01 (#10645)](https://github.com/Azure/azure-cli-extensions/commit/f439f40b7aeb5c4b3540b08399029a5548fc617d) - `2026-12-11T03:05:43Z` - German Robayo (@german1608) - PR: [[appnet] Add stable extension for API 2026-11-01](https://github.com/Azure/azure-cli-extensions/pull/10645)
- [add aksarc whl version 2.0.0.b46 (#10653)](https://github.com/Azure/azure-cli-extensions/commit/ed9b5bf5917d3452ed46b25c733a1fffd9b94cf5) - `2026-12-11T00:01:29Z` - Jagadish Murugan (@jagadishmurugan) - PR: [add aksarc whl version 2.0.0.b46](https://github.com/Azure/azure-cli-extensions/pull/10653)
- [[Release] Update index.json for extension [ health-models-1.0.0 ]](https://github.com/Azure/azure-cli-extensions/commit/67767d282fc835b673ffd2b496c158e7ca912e2c) - `2026-12-10T13:06:14Z` - Azure CLI Team (@azclibot)
- [Azure Monitor health models extension to API 2026-11-01 STABLE (#10466)](https://github.com/Azure/azure-cli-extensions/commit/9d8ed0d90f08b6952ba0f4bbaa6ddec9e371128a) - `2026-12-10T12:49:57Z` - Andre Bossard (@abossard) - PR: [Azure Monitor health models extension to API 2026-11-01 STABLE](https://github.com/Azure/azure-cli-extensions/pull/10466)

### MicrosoftDocs/azure-docs-sdk-java (7 commit(s), signal 82)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/6c433b809a18a9793d68774a33fa7eb570fbcb90) - `2026-12-11T01:57:06Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/3e7b2385a18d9df1ebb5a0165b30cecff2ca73c7) - `2026-12-10T23:45:05Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/5df8ca528c38c7b79c254dc2bc45f92c79cd4927) - `2026-12-10T11:45:30Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/1b6522490a2c4dea75f5616de3ef91a18814cb79) - `2026-12-10T11:04:39Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/4bc9fb1f5559ab3d4e3076dab1792e6d2b61dd24) - `2026-12-10T10:59:57Z` - azure-sdk (@azure-sdk)

### dotnet/efcore (7 commit(s), signal 82)

Tags: `docs, human-authored, watchlist`

- [Throw for proxy navigations whose accessors cannot be overridden (#39…](https://github.com/dotnet/efcore/commit/38370a94aa5dccc7eaa77fd03f0c061779c4ae50) - `2026-12-11T01:30:41Z` - Arthur Vickers (@ajcvickers) - PR: [Throw for proxy navigations whose accessors cannot be overridden](https://github.com/dotnet/efcore/pull/39591)
- [Let migrations remove find the migration files via --output-dir (#39567)](https://github.com/dotnet/efcore/commit/fa00abe7c9a361afc63a00aec7098fa91fcade03) - `2026-12-11T00:53:10Z` - Arthur Vickers (@ajcvickers) - PR: [Let migrations remove find the migration files via --output-dir](https://github.com/dotnet/efcore/pull/39567)
- [Fix SetValues for a required complex property nested in a complex col…](https://github.com/dotnet/efcore/commit/2bb9ae9a2d288e884630e774b8cff0e4b583991c) - `2026-12-10T21:29:03Z` - İlker amca (@ilkertskn) - PR: [Fix SetValues for a required complex property nested in a complex collection](https://github.com/dotnet/efcore/pull/39968)
- [Qualify GetSchemaTable metadata lookups with the column's database in…](https://github.com/dotnet/efcore/commit/dbb376d031921ac534969529beb1b7b128908fec) - `2026-12-10T21:27:38Z` - İlker amca (@ilkertskn) - PR: [Qualify GetSchemaTable metadata lookups with the column's database in Microsoft.Data.Sqlite](https://github.com/dotnet/efcore/pull/39966)
- [Translate char.ToString() to nvarchar(1) on SQL Server (#39969)](https://github.com/dotnet/efcore/commit/c9dd9531d51b1d5aab9605d205ac3efef7cd7293) - `2026-12-10T21:23:44Z` - İlker amca (@ilkertskn) - PR: [Translate char.ToString() to nvarchar(1) on SQL Server](https://github.com/dotnet/efcore/pull/39969)

### MicrosoftDocs/powerapps-docs (7 commit(s), signal 92)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/a349fb0979621c462e83bf281d21022ec639daa3) - `2026-12-11T01:11:35Z` - Learn Build Service GitHub App
- [Merge pull request #12981 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/2d5cbb3da6a960d02f0f60656d0c45a7937d2dc5) - `2026-12-11T01:09:25Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Jasongre custom telemetry docs preview (#12969)](https://github.com/MicrosoftDocs/powerapps-docs/commit/d04522d0b6b8608af670b158382d000f5de16129) - `2026-12-11T01:04:33Z` - Jason Green (@jasongre)
- [Update date and feedback section in use-open-types.md (#12980)](https://github.com/MicrosoftDocs/powerapps-docs/commit/c5d6fd98704c7a1de13325bf36d1d16bd72ba812) - `2026-12-10T23:41:28Z` - Jim Daly (@JimDaly)
- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/c02246a9372ba89e29f6a60c67f48b6f03bae67e) - `2026-12-10T19:10:02Z` - Learn Build Service GitHub App

### MicrosoftDocs/power-platform (7 commit(s), signal 82)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/93987beff60386933ca65cc65e0bc7b53da191e7) - `2026-12-11T01:04:21Z` - Learn Build Service GitHub App
- [Merge pull request #12324 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-platform/commit/90cd05f5bf0c850f5464c090bca41cde1703cc71) - `2026-12-11T01:02:34Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update case studies overview and what's new for newest addition (#12321)](https://github.com/MicrosoftDocs/power-platform/commit/6144b7df71a9253a9187e783e9901000b062de56) - `2026-12-10T21:19:01Z` - Jeanne Haskett (@jhaskett-msft)
- [Fix Power Platform API authentication and add-on allocation samples (…](https://github.com/MicrosoftDocs/power-platform/commit/62e5e5fa1aabe23741d471c90fae1fee56638079) - `2026-12-10T21:06:10Z` - Lane Swenka (@laneswenka)
- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/75a7514e2686b79aef699a07239de48d4d1e0dcd) - `2026-12-10T19:08:32Z` - Learn Build Service GitHub App

### MicrosoftDocs/SupportArticles-docs (7 commit(s), signal 82)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/8940fc3328c4c97cfc085a3ac9de249ac2d33222) - `2026-12-10T22:06:16Z` - Learn Build Service GitHub App
- [Merge pull request #13052 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/bfaa61de778a132bf49ecaaa8145dececc771690) - `2026-12-10T22:04:44Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [AB#13309: [Windows Client/Server] RPC Server Unavailable (0x800706BA …](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/d658e815ef4869e7ad494d12dc0001fa77a1a07a) - `2026-12-10T18:43:36Z` - Teresa Appelgate (@v-tappelgate)
- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/284b7bfbcca57385e493fc2e80fa2ddd927b1399) - `2026-12-10T18:07:09Z` - Learn Build Service GitHub App
- [Merge pull request #13049 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/69b8b3b1be5104db313f11ec4418939a675dbd80) - `2026-12-10T18:05:17Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### dotnet/msbuild (7 commit(s), signal 122)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, watchlist`

- Release: [v18.13.1](https://github.com/dotnet/msbuild/releases/tag/v18.13.1) - `2026-12-10T14:32:18Z`
- [Bump dotnet-sdk from 11.0.100 to 11.0.101 (#15833)](https://github.com/dotnet/msbuild/commit/d6f18e4cf3fcd24aa70b59d4d5782ff6fbdb17d3) - `2026-12-10T18:12:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump dotnet-sdk from 11.0.100 to 11.0.101](https://github.com/dotnet/msbuild/pull/15833)
- [Disable the Dependabot cooldown for .NET SDK updates (#15828)](https://github.com/dotnet/msbuild/commit/2ec0f7589c59c0c1624c2a9be729d376aeeee06e) - `2026-12-10T17:17:13Z` - Viktor Hofer (@ViktorHofer) - PR: [Keep MSBuild SDK pins current with Dependabot](https://github.com/dotnet/msbuild/pull/15828)
- [Avoid unnecessary property-function environment reads (#15685)](https://github.com/dotnet/msbuild/commit/f9803ea9d82528f367e26a521d8a183763222433) - `2026-12-10T12:12:53Z` - Aleš Prokop (@AlesProkop) - PR: [Avoid unnecessary property-function environment reads](https://github.com/dotnet/msbuild/pull/15685)
- [Use the evaluation context file system for file property functions (#…](https://github.com/dotnet/msbuild/commit/7573b1273d4cccc8457c9c66c7c9a3e4dc824b1b) - `2026-12-10T11:10:39Z` - Andy Gerlicher (@AndyGerlicher) - PR: [Use the evaluation context file system for file property functions](https://github.com/dotnet/msbuild/pull/15760)
- [Add agentic workflow for PerfStar MT regressions (#14406)](https://github.com/dotnet/msbuild/commit/913e2dd5a4c09dea9e7512351cb236edb317693e) - `2026-12-10T07:19:35Z` - Aleš Prokop (@AlesProkop) - PR: [Add agentic workflow for PerfStar MT regressions](https://github.com/dotnet/msbuild/pull/14406)

### Azure/LogicAppsUX (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [feat(data-mapper-v3): add BizTalk-compatible Data Mapper v3 to the VS…](https://github.com/Azure/LogicAppsUX/commit/157150491764c4e4c6a267a1e956ef6e3e2ac4a7) - `2026-12-10T22:29:59Z` - preetriti1 (@preetriti1) - PR: [feat(data-mapper-v3): add BizTalk-compatible Data Mapper v3 to the VS Code extension](https://github.com/Azure/LogicAppsUX/pull/9812)
- [feat(designer): animate panel width, viewport pan, and zoom controls …](https://github.com/Azure/LogicAppsUX/commit/efa421f6474607bfa4639ef6f5b66d8b1b58f04f) - `2026-12-10T19:09:44Z` - Riley Evans (@rllyy97) - PR: [feat(designer): animate panel width, viewport pan, and zoom controls](https://github.com/Azure/LogicAppsUX/pull/9824)
- [fix(designer): disable draft run and retry buttons for stateless work…](https://github.com/Azure/LogicAppsUX/commit/dc1e552399f2665a5117cc2de4368593c62ac6a9) - `2026-12-10T18:01:53Z` - Riley Evans (@rllyy97) - PR: [fix(designer): disable draft run and retry buttons for stateless workflows](https://github.com/Azure/LogicAppsUX/pull/9830)
- [fix(designer): Stop appending ISE filter to custom connector nextLink…](https://github.com/Azure/LogicAppsUX/commit/af3857e4e0ba1265d1079ea26d1a9121cd6f7d95) - `2026-12-10T16:14:10Z` - Riley Evans (@rllyy97) - PR: [fix(designer): Stop appending ISE filter to custom connector nextLinks](https://github.com/Azure/LogicAppsUX/pull/9829)
- [feat(designer): enable secure error response setting for Standard wor…](https://github.com/Azure/LogicAppsUX/commit/2ae30b04919c1251684063a92a9e602ce9dafc96) - `2026-12-10T06:28:05Z` - Sasi Kumar Reddy D (@Sasi-D) - PR: [feat(designer): enable secure error response setting for Standard workflows](https://github.com/Azure/LogicAppsUX/pull/9814)

### microsoft/vscode-docs (6 commit(s), signal 91)

Tags: `docs, human-authored, release-language, watchlist`

- [Secure Remote Tunnels CLI download instructions (#10871)](https://github.com/microsoft/vscode-docs/commit/63090a8af58c8891a34f18f1e10e6b60c286ff46) - `2026-12-10T19:44:02Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [Secure Remote Tunnels CLI download instructions](https://github.com/microsoft/vscode-docs/pull/10871)
- [SSH tutorial: default to RSA keys and add post-quantum guidance (#10859)](https://github.com/microsoft/vscode-docs/commit/63340e2d1a9bf8971c14ef39c49b3fea186fbc7e) - `2026-12-10T18:39:46Z` - Dmitriy Vasyura (@dmitrivMS) - PR: [SSH tutorial: default to RSA keys and add post-quantum guidance](https://github.com/microsoft/vscode-docs/pull/10859)
- [Blog post: VS Code Sweeper (#10868)](https://github.com/microsoft/vscode-docs/commit/c5411d161772f16f9cd39356e168f5a155eec6c7) - `2026-12-10T13:38:25Z` - Erich Gamma (@egamma) - PR: [Blog post: VS Code Sweeper](https://github.com/microsoft/vscode-docs/pull/10868)
- [Merge pull request #10869 from microsoft/ntrogh/insiders-relnotes](https://github.com/microsoft/vscode-docs/commit/4d4d678efa3bbd023df2c94f013b56edce27b473) - `2026-12-10T10:16:00Z` - Nick Trogh (@ntrogh) - PR: [Update Insiders release notes](https://github.com/microsoft/vscode-docs/pull/10869)
- [Update Insiders release notes](https://github.com/microsoft/vscode-docs/commit/818f8220e2cc0c049ba86b97781357dbb5fe3a8b) - `2026-12-10T10:09:35Z` - Nick Trogh (@ntrogh) - PR: [Update Insiders release notes](https://github.com/microsoft/vscode-docs/pull/10869)

### Azure/azure-sdk-for-rust (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Sync eng/common directory with azure-sdk-tools for PR 17212 (#5758)](https://github.com/Azure/azure-sdk-for-rust/commit/f23f6fedaf21e4e47e1c7773976ecf433ec0648e) - `2026-12-11T01:29:08Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17212](https://github.com/Azure/azure-sdk-for-rust/pull/5758)
- [Update dependencies (#5747)](https://github.com/Azure/azure-sdk-for-rust/commit/d07cc3fa4c4dda8c42f3f783f969a2609b4cef75) - `2026-12-10T23:01:53Z` - Heath Stewart (@heaths) - PR: [Update dependencies](https://github.com/Azure/azure-sdk-for-rust/pull/5747)
- [Bump github/gh-aw-actions/setup-cli from 1.4.0 to 1.4.5 in the github…](https://github.com/Azure/azure-sdk-for-rust/commit/2f877d03b38e59089fdc17bce74658f7c0b2d12e) - `2026-12-10T19:41:18Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/gh-aw-actions/setup-cli from 1.4.0 to 1.4.5 in the github-actions group](https://github.com/Azure/azure-sdk-for-rust/pull/5776)
- [Declare TriggeringPaths in the Rust CI template (#5775)](https://github.com/Azure/azure-sdk-for-rust/commit/12fa5efc64f0ecd8213dfa592a94ca555b9b2aae) - `2026-12-10T19:21:09Z` - Tomas Varon (@tvaron3) - PR: [Declare TriggeringPaths in the Rust CI template](https://github.com/Azure/azure-sdk-for-rust/pull/5775)
- [Sync eng/common directory with azure-sdk-tools for PR 17829 (#5743)](https://github.com/Azure/azure-sdk-for-rust/commit/3ac9e19c7b39f4551a4ea882cb82b6df8ae6b198) - `2026-12-10T02:28:22Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-rust/pull/5743)

### MicrosoftDocs/azure-compute-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/346fb1f9379614442fdb3415b7a0ce941211f2a9) - `2026-12-10T23:04:17Z` - Learn Build Service GitHub App
- [Merge pull request #4488 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-compute-docs/commit/0b7a51fd01b9dd1437792087d277955475bd5668) - `2026-12-10T23:03:03Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Windows Server 2012 corrections (#4486)](https://github.com/MicrosoftDocs/azure-compute-docs/commit/5009dedb4129254f359c35d5568bbb5e204cc6d4) - `2026-12-10T21:04:52Z` - kegregoi (@kegregoi)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/111349c2041110fba73ca065bcf968fd6a22b5a5) - `2026-12-10T07:03:40Z` - Learn Build Service GitHub App
- [Merge pull request #4485 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-compute-docs/commit/6c8c89b50815cfc45961a2d20ad7b9fae7de28a0) - `2026-12-10T07:02:26Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### microsoft/powerplatform-msg-samples (5 commit(s), signal 90)

Tags: `human-authored, release-language, samples, watchlist`

- [Dataverse migration toolkit 1.5.1: dependency-aware deployment and Ig…](https://github.com/microsoft/powerplatform-msg-samples/commit/5aa57c653777354600a44dc1906eef385a72b00c) - `2026-12-10T21:20:32Z` - Lane Swenka (@laneswenka) - PR: [Dataverse migration toolkit 1.5.1: dependency-aware deployment and IgnoreSolutions](https://github.com/microsoft/powerplatform-msg-samples/pull/19)
- [Dataverse migration toolkit 1.5.1: dependency-aware deployment and Ig…](https://github.com/microsoft/powerplatform-msg-samples/commit/e403818e9e92c1f9ec21def973e6dbfba86d7c70) - `2026-12-10T21:18:18Z` - Lane Swenka (@laneswenka) - PR: [Dataverse migration toolkit 1.5.1: dependency-aware deployment and IgnoreSolutions](https://github.com/microsoft/powerplatform-msg-samples/pull/19)
- [Pin GitHub Actions to full-length commit SHAs (#20)](https://github.com/microsoft/powerplatform-msg-samples/commit/76432cbc00cd59bdc8776fec2e0c30ed72f8f3ea) - `2026-12-10T21:18:11Z` - Lane Swenka (@laneswenka) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/powerplatform-msg-samples/pull/20)
- [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/powerplatform-msg-samples/commit/b2cb5852933439ff2a99b3d5b7d9aeab7c4302ff) - `2026-12-10T21:15:46Z` - Lane Swenka (@laneswenka) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/powerplatform-msg-samples/pull/20)
- [Remove the release-sample workflow and release download instructions …](https://github.com/microsoft/powerplatform-msg-samples/commit/30aa8bff8fc90e81f63e7a3285a17d9ed09b0058) - `2026-12-10T21:11:49Z` - Lane Swenka (@laneswenka) - PR: [Remove the release-sample workflow and release download instructions](https://github.com/microsoft/powerplatform-msg-samples/pull/9)

### OfficeDev/microsoft-teams-library-js (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Bump the Blazor test app's .NET SDK to 10.0.405 (#3251)](https://github.com/OfficeDev/microsoft-teams-library-js/commit/82471115c6376dc30735d0dfcc48df74caa64901) - `2026-12-10T20:20:47Z` - vhuseinova-msft (@vhuseinova-msft) - PR: [Bump the Blazor test app's .NET SDK to 10.0.405](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3251)
- [Raise the tree-shaking size limit for app.Context.app.launchSource (#…](https://github.com/OfficeDev/microsoft-teams-library-js/commit/e5aa7665a6d21e5206794bb657e4311a566624d6) - `2026-12-10T18:57:30Z` - Patrick Latter (@palatter) - PR: [Raise the app tree-shaking size limit so main CI builds again after launchSource](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3245)
- [Tighten the GitHub Actions workflows: read-only token, cancel superse…](https://github.com/OfficeDev/microsoft-teams-library-js/commit/e72b2a71f6bfaa9f86d7642d814d6110afbd4495) - `2026-12-10T18:22:54Z` - Patrick Latter (@palatter) - PR: [Tighten the GitHub Actions workflows: read-only token, cancel superseded PR runs, job timeouts](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3243)
- [Pin the IdentityModel packages in the Blazor test app to 8.25.0 (#3246)](https://github.com/OfficeDev/microsoft-teams-library-js/commit/129847e7601b833f18e1f8289c0a444e22941d2e) - `2026-12-10T17:19:47Z` - vhuseinova-msft (@vhuseinova-msft) - PR: [Pin the IdentityModel packages in the Blazor test app to 8.25.0](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3246)
- [Scope the SSR failureSuccess POST counter to the app session (#3105)](https://github.com/OfficeDev/microsoft-teams-library-js/commit/814a653048a6fc26e773f93afd18958a2ab32c13) - `2026-12-10T16:16:47Z` - Patrick Latter (@palatter) - PR: [Scope the SSR failureSuccess POST counter to the app session](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3105)

### microsoft/dragon-copilot-extension-samples (5 commit(s), signal 30)

Tags: `bot-only, dependency-noise, product:Azure SDK, release-language, samples, watchlist`

- [deps(deps-dev): Bump @types/node in /tools/dragon-copilot-cli (#379)](https://github.com/microsoft/dragon-copilot-extension-samples/commit/b2d70e00979dfbf3fa182d685d92de5aa9f0fd2d) - `2026-12-10T19:56:33Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps(deps-dev): Bump @types/node from 26.6.6 to 26.6.11 in /tools/dragon-copilot-cli](https://github.com/microsoft/dragon-copilot-extension-samples/pull/379)
- [deps(deps): Bump softprops/action-gh-release from 3.0.4 to 3.0.5 (#380)](https://github.com/microsoft/dragon-copilot-extension-samples/commit/3a1c7d27e03242eef47b99f46f4df1e32dcaefdf) - `2026-12-10T19:56:13Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps(deps): Bump softprops/action-gh-release from 3.0.4 to 3.0.5](https://github.com/microsoft/dragon-copilot-extension-samples/pull/380)
- [deps: Bump Microsoft.NET.Test.Sdk from 18.0.1 to 18.12.0 (#383)](https://github.com/microsoft/dragon-copilot-extension-samples/commit/21ed934bc95cc6fbd505fc207ea9c6b168bbfcb0) - `2026-12-10T19:55:26Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps: Bump Microsoft.NET.Test.Sdk from 18.0.1 to 18.12.0](https://github.com/microsoft/dragon-copilot-extension-samples/pull/383)
- [deps(deps): Bump the codeql-action group across 1 directory with 2 up…](https://github.com/microsoft/dragon-copilot-extension-samples/commit/5198562ae600c45ba0351fe91da1cfb994c85beb) - `2026-12-10T19:55:04Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps(deps): Bump the codeql-action group across 1 directory with 2 updates](https://github.com/microsoft/dragon-copilot-extension-samples/pull/377)
- [deps: Bump xunit.runner.visualstudio from 3.1.5 to 4.0.2 (#385)](https://github.com/microsoft/dragon-copilot-extension-samples/commit/e38d5dcaa2f1415c1050bc71ba9276067638ec25) - `2026-12-10T19:54:44Z` - dependabot[bot] (@dependabot[bot]) - PR: [deps: Bump xunit.runner.visualstudio from 3.1.5 to 4.0.2](https://github.com/microsoft/dragon-copilot-extension-samples/pull/385)

### Azure/EdgeActionsSamples (4 commit(s), signal 119)

Tags: `human-authored, release, samples, watchlist`

- Release: [samples-d3fb6aa](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-d3fb6aa) - `2026-12-11T00:35:46Z`
- Release: [samples-0ea8677](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-0ea8677) - `2026-12-11T00:16:59Z`
- [Merge pull request #25 from Azure/fix-readonly-experimental-origins](https://github.com/Azure/EdgeActionsSamples/commit/d3fb6aaaa45298dbd2de07184deaff12aae8d962) - `2026-12-11T00:35:10Z` - Anton Zheng (@AntonZheng) - PR: [Accept readonly origins in the A/B experimentation sample](https://github.com/Azure/EdgeActionsSamples/pull/25)
- [Accept readonly origins in the A/B experimentation sample](https://github.com/Azure/EdgeActionsSamples/commit/574dfbab5458d399d47f372ba9439d57b39a7fe4) - `2026-12-11T00:28:30Z` - Anton Zheng (@antonzheng96) - PR: [Accept readonly origins in the A/B experimentation sample](https://github.com/Azure/EdgeActionsSamples/pull/25)
- [Merge pull request #23 from Azure/antonzheng-microsoft/remove-query-s…](https://github.com/Azure/EdgeActionsSamples/commit/0ea8677a5a5a21e88c6fcfaeaefea5eeaa2e1e0b) - `2026-12-11T00:16:02Z` - Anton Zheng (@AntonZheng) - PR: [Remove query string manipulation from url-rewrite sample and mark writable fields](https://github.com/Azure/EdgeActionsSamples/pull/23)
- [Mark writable fields in edgeactions-js README](https://github.com/Azure/EdgeActionsSamples/commit/c6236d8293277fba1caeb27a37c28f478fc25e85) - `2026-12-10T02:20:12Z` - Anton Zheng (@antonzheng96) - PR: [Remove query string manipulation from url-rewrite sample and mark writable fields](https://github.com/Azure/EdgeActionsSamples/pull/23)

### MicrosoftDocs/azure-monitor-docs (4 commit(s), signal 89)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #5908 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/57561ebcb14fd3e35ee00358b7e45efb03f23057) - `2026-12-10T23:11:16Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Document Azure Monitor pipeline VMSS preview support (#5905)](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/c8f2bf4736f4283972d50f61b8a8c052a963c6af) - `2026-12-10T20:34:30Z` - Nathan Mangum (@Nathan-Mangum)
- [Merge pull request #5906 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/2245c1da56fd5a5174ac0305d5f9d6570e26666c) - `2026-12-10T18:08:41Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Add ingestionid auth OTLP support (#5897)](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/92552fa86f2c251930dcc2a2ea745a9d158e21e7) - `2026-12-10T17:37:47Z` - kayodeprinceMS (@kayodeprinceMS)

### Azure-Samples/iot-edge-opc-plc (4 commit(s), signal 79)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Migrate to .NET 11 (#622)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/83ff13e4982834bd2fd116cbfa5831d20cc8f2b8) - `2026-12-10T19:04:04Z` - Luis Cantero (@luiscantero) - PR: [Migrate to .NET 11](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/622)
- [Bump Microsoft.SourceLink.GitHub from 11.0.100 to 11.0.101 (#621)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/8d8b11f180075143a49dac2c7c60d7f519a9835d) - `2026-12-10T18:57:31Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.SourceLink.GitHub from 11.0.100 to 11.0.101](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/621)
- [Bump Microsoft.NET.Test.Sdk from 18.12.0 to 18.13.0 (#620)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/3779f0ab5a92c264a5308e912077c7e6f0a941fb) - `2026-12-10T18:57:09Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.NET.Test.Sdk from 18.12.0 to 18.13.0](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/620)
- [Bump NUnit3TestAdapter from 6.3.1 to 6.4.0 (#613)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/613c64326c8bd3ad6284f66262d7cc3cf6a15c94) - `2026-12-10T08:12:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump NUnit3TestAdapter from 6.3.1 to 6.4.0](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/613)

### OfficeDev/office-dev-program-docs (4 commit(s), signal 44)

Tags: `docs, human-authored`

- [Merge pull request #301 from v-siddhant-ms/vl-exemption-retirement-cl…](https://github.com/OfficeDev/office-dev-program-docs/commit/e0448b619049877b493a6df37302dbb421f6a1ec) - `2026-12-10T08:18:50Z` - akagarwa-msft (@akagarwa-msft) - PR: [Clarify Volume Licensing exemption from legacy developer subscription retirement](https://github.com/OfficeDev/office-dev-program-docs/pull/301)
- [Fix note formatting in join-with-visual-studio.md](https://github.com/OfficeDev/office-dev-program-docs/commit/3bf1a0e7d0a913db02cdab174d5e948d1fa3d50f) - `2026-12-10T06:05:14Z` - v-siddhant-ms (@v-siddhant-ms) - PR: [Clarify Volume Licensing exemption from legacy developer subscription retirement](https://github.com/OfficeDev/office-dev-program-docs/pull/301)
- [Update legacy subscription retirement FAQ for clarity](https://github.com/OfficeDev/office-dev-program-docs/commit/c2fbb1155aec967bc15b7b2dc74fc870340c08e2) - `2026-12-10T06:04:43Z` - v-siddhant-ms (@v-siddhant-ms) - PR: [Clarify Volume Licensing exemption from legacy developer subscription retirement](https://github.com/OfficeDev/office-dev-program-docs/pull/301)
- [Add exemption eligibility support route to Where can I get help](https://github.com/OfficeDev/office-dev-program-docs/commit/583a39ac50f49a132db50d85ea5ba0535b697eec) - `2026-12-10T05:51:58Z` - v-siddhant-ms (@v-siddhant-ms) - PR: [Clarify Volume Licensing exemption from legacy developer subscription retirement](https://github.com/OfficeDev/office-dev-program-docs/pull/301)

### Azure/azure-sdk (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Hide Azure Functions template packages in dotnet package index (#10495)](https://github.com/Azure/azure-sdk/commit/cbc853fa8114cd5a74af6de65a11a386d8fadb3d) - `2026-12-11T04:20:50Z` - Daniel Jurek (@danieljurek) - PR: [Hide Azure Functions template packages in dotnet package index](https://github.com/Azure/azure-sdk/pull/10495)
- [Sync eng/common for Tools PR 17212 (#10487)](https://github.com/Azure/azure-sdk/commit/189b2f87c2e7ad845f8bcb7b5a7a0b896de90532) - `2026-12-11T01:29:13Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17212](https://github.com/Azure/azure-sdk/pull/10487)
- [Sync eng/common for Tools PR 17829 (#10480)](https://github.com/Azure/azure-sdk/commit/bf96ad5bc32180604f57680c3e9ac3b78dda0168) - `2026-12-10T02:27:49Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk/pull/10480)

### MicrosoftDocs/azure-docs-cli (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [azure-cli upcoming breaking changes (#6427)](https://github.com/MicrosoftDocs/azure-docs-cli/commit/52c36692739488e5b8a35fecffab1660a0a3c77e) - `2026-12-10T22:57:30Z` - Azure CLI Bot (@azclibot) - PR: [Update Upcoming Breaking Changes doc](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6427)
- [Update CLI extensions available doc (#6424)](https://github.com/MicrosoftDocs/azure-docs-cli/commit/38aa50f8b71a5ebcc2adc11d59c76961159b5e09) - `2026-12-10T22:56:33Z` - Azure CLI Bot (@azclibot) - PR: [Update CLI extensions available doc](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6424)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/d24f84a67b4faa366e36f669b5c32e0ca072e974) - `2026-12-10T13:31:32Z` - docsreference@microsoft.com - PR: [Auto Publish – main to live - 2026-12-10 23:01 UTC](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6428)

### Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2 (3 commit(s), signal 78)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #845 from hossnrabbit/fix/anyorg-graph-scopes](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/6d7240ee0aebf52c260a26e65c6d212d643468f1) - `2026-12-10T22:05:42Z` - hossnrabbit (@hossnrabbit) - PR: [Honor configured Graph scopes in the AnyOrg Todo API](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/845)
- [Honor the configured AnyOrg Graph OBO scopes](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/cfc088943c36d7a116bba9aad70c348b24de5681) - `2026-12-10T20:41:02Z` - Jalil Abdullayev - PR: [Honor configured Graph scopes in the AnyOrg Todo API](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/845)
- [Merge pull request #843 from hossnrabbit/test/robust-sample-signin](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/fcdc51562cfe15940777fc1b8284c8c1267cdc27) - `2026-12-10T17:19:12Z` - hossnrabbit (@hossnrabbit) - PR: [Harden sample tests and use GitHub App maintenance publishing](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/843)

### microsoft/finops-toolkit (3 commit(s), signal 78)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [fix(finops-hub): Abbreviate negative numbers in numberstring() (#2470)](https://github.com/microsoft/finops-toolkit/commit/ac4f31b0bddd256f8bda1365dedb2caba2886d2b) - `2026-12-10T20:50:22Z` - Michael Flanakin (@flanakin) - PR: [fix(finops-hub): Abbreviate negative numbers in numberstring()](https://github.com/microsoft/finops-toolkit/pull/2470)
- [ci: Bump psmodulecache to v6.4 for SHA-pinned actions/cache (#2474)](https://github.com/microsoft/finops-toolkit/commit/dfc8dce15a47ac2592037e249d9dd6717602f327) - `2026-12-10T14:00:48Z` - Michael Flanakin (@flanakin) - PR: [ci: Bump psmodulecache to v6.4 for SHA-pinned actions/cache](https://github.com/microsoft/finops-toolkit/pull/2474)
- [chore(deps): Bump actions/create-github-app-token from 2.2.2 to 3.4.0…](https://github.com/microsoft/finops-toolkit/commit/2a9bcda7f3007b343c90e62dc85558b0d92086f2) - `2026-12-10T10:59:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): Bump actions/create-github-app-token from 2.2.2 to 3.4.0 in the github-actions group](https://github.com/microsoft/finops-toolkit/pull/2472)

### dotnet/blazor-samples (3 commit(s), signal 103)

Tags: `human-authored, samples, security, watchlist`

- [Create the 11.0 BlazorSample_BlazorWebAssembly sample app (#699)](https://github.com/dotnet/blazor-samples/commit/ad093d767827afb01882c06e6f4a37e90605ed3a) - `2026-12-10T19:37:39Z` - Luke Latham (@guardrex) - PR: [Create the 11.0 BlazorSample_BlazorWebAssembly sample app](https://github.com/dotnet/blazor-samples/pull/699)
- [Bump the nuget group with 3 updates (#703)](https://github.com/dotnet/blazor-samples/commit/f808c6e1f1f9a23bcf59bcea9c8f01a6059cf395) - `2026-12-10T17:45:33Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the nuget group with 3 updates](https://github.com/dotnet/blazor-samples/pull/703)
- [Bump step-security/harden-runner (#702)](https://github.com/dotnet/blazor-samples/commit/9d38626f40101697f8c2a3839697ab56c24d5560) - `2026-12-10T17:44:22Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump step-security/harden-runner from 2.23.0 to 2.24.0 in the github-actions group](https://github.com/dotnet/blazor-samples/pull/702)

### MicrosoftDocs/dynamics365smb-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/a75becfbf3bf136d7a10622c7d8b9b124af7de64) - `2026-12-10T19:05:16Z` - Learn Build Service GitHub App
- [Merge pull request #5330 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/d9ba936646315c0d64367bea25b1db308f83e28c) - `2026-12-10T19:04:01Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Copilot: Retire item substitution operational guidance (#5329)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/719d4a0bd366dc09cb0de2692210a6c2f6153a91) - `2026-12-10T13:57:27Z` - AndreiPanko (@AndreiPanko)

### dotnet/cli-lab (3 commit(s), signal 78)

Tags: `human-authored, product:Azure SDK, training, watchlist`

- [Merge pull request #459 from joeloff/joeloff-microsoft-uninstall-tool…](https://github.com/dotnet/cli-lab/commit/d26e29ef8865f490cb8dac044c98d64349a32597) - `2026-12-10T18:52:24Z` - Jacques Eloff (@joeloff) - PR: [Update to WiX 7](https://github.com/dotnet/cli-lab/pull/459)
- [Update to WiX 7](https://github.com/dotnet/cli-lab/commit/ea1fbeb7898c6a6d6c4c773128ad7b0493b72110) - `2026-12-10T05:10:04Z` - Jacques Eloff (@joeloff) - PR: [Update to WiX 7](https://github.com/dotnet/cli-lab/pull/459)
- [Merge pull request #458 from dotnet/darc-main-70e0d3ad-5d31-4bb4-bc34…](https://github.com/dotnet/cli-lab/commit/4bd389180ee1bcec48ae06c87b85674694104d6f) - `2026-12-10T05:08:18Z` - Jacques Eloff (@joeloff) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/cli-lab/pull/458)

### OfficeDev/office-js-docs-reference (3 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump minimatch and @microsoft/api-extractor in /generate-docs (#2674)](https://github.com/OfficeDev/office-js-docs-reference/commit/8df75892fa4407e10a0e3b4f6562c17822228589) - `2026-12-10T17:53:35Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump minimatch and @microsoft/api-extractor in /generate-docs](https://github.com/OfficeDev/office-js-docs-reference/pull/2674)
- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions gro…](https://github.com/OfficeDev/office-js-docs-reference/commit/afaa23aeee0eb27c2a83d59b7987f1369e0b931c) - `2026-12-10T17:53:11Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/OfficeDev/office-js-docs-reference/pull/2673)
- [Bump cross-spawn from 7.0.6 to 7.1.2 in /generate-docs/scripts (#2671)](https://github.com/OfficeDev/office-js-docs-reference/commit/41334239a8459895e203134838aef690c642749e) - `2026-12-10T17:52:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump cross-spawn from 7.0.6 to 7.1.2 in /generate-docs/scripts](https://github.com/OfficeDev/office-js-docs-reference/pull/2671)

### dotnet/docs-mobile (3 commit(s), signal 113)

Tags: `docs, human-authored, release-language, security, watchlist`

- [[android] Document Android tooling versions for .NET 11 (#165)](https://github.com/dotnet/docs-mobile/commit/8ae687438b1fad55dfcadb48e42c61cb2d601fc2) - `2026-12-10T17:46:20Z` - Jonathan Peppers (@jonathanpeppers) - PR: [[android] Document Android tooling versions for .NET 11](https://github.com/dotnet/docs-mobile/pull/165)
- [Bump step-security/harden-runner from 2.22.4 to 2.24.0 (#166)](https://github.com/dotnet/docs-mobile/commit/6bb79f6599fbd117dbc83899c4d8db119bfe8046) - `2026-12-10T17:45:17Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump step-security/harden-runner from 2.22.4 to 2.24.0](https://github.com/dotnet/docs-mobile/pull/166)
- [[actions] Run build warnings check on `pull_request` (#167)](https://github.com/dotnet/docs-mobile/commit/e11b2968c39018a71861148f125dd43a24a6643c) - `2026-12-10T17:41:18Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Run the build warnings check on pull_request](https://github.com/dotnet/docs-mobile/pull/167)

### Azure-Samples/portability-patterns-library (3 commit(s), signal 43)

Tags: `human-authored, samples`

- [Replace Ingress NGINX controller in the Order Management sample (#58)](https://github.com/Azure-Samples/portability-patterns-library/commit/99be7385bdbe733fbde311dc39532ac1f0654a4e) - `2026-12-10T11:52:44Z` - Shriyansh Singh Sengar (@sshriyansh) - PR: [Replace Ingress NGINX controller in the Order Management sample](https://github.com/Azure-Samples/portability-patterns-library/pull/58)
- [Bump the dotnet group (#61)](https://github.com/Azure-Samples/portability-patterns-library/commit/2af67e64ce2c1a40bc75597caec06ad7fa69086c) - `2026-12-10T09:34:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the dotnet group in /samples/OrderManagementApp/docker with 3 updates](https://github.com/Azure-Samples/portability-patterns-library/pull/61)
- [Bump the nuget group with 11 updates (#62)](https://github.com/Azure-Samples/portability-patterns-library/commit/42a71c285935ace1e35086a4278c77937a1fceb0) - `2026-12-10T09:31:06Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the nuget group with 11 updates](https://github.com/Azure-Samples/portability-patterns-library/pull/62)

### microsoft/dbt-fabricspark (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [fix: preserve Spark SQL optimizer hints in Livy submissions (#344)](https://github.com/microsoft/dbt-fabricspark/commit/d74c028fd710620a9d590462fc6d7e49731207ac) - `2026-12-11T03:25:27Z` - Raki (@mdrakiburrahman) - PR: [fix: preserve Spark SQL optimizer hints in Livy submissions](https://github.com/microsoft/dbt-fabricspark/pull/344)
- [fix: verify session-mode Delta table replacements before retrying (#343)](https://github.com/microsoft/dbt-fabricspark/commit/71b75a981c54f842c13b4dded3d12d0b2849a62b) - `2026-12-10T20:07:07Z` - Raki (@mdrakiburrahman) - PR: [fix: verify session-mode Delta table replacements before retrying](https://github.com/microsoft/dbt-fabricspark/pull/343)

### Azure/azure-sdk-for-cpp (2 commit(s), signal 27)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17212 (#7607)](https://github.com/Azure/azure-sdk-for-cpp/commit/8f5a956c50ef6e9b1134b159c657e8da8670edfd) - `2026-12-11T01:29:11Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17212](https://github.com/Azure/azure-sdk-for-cpp/pull/7607)
- [Sync eng/common for Tools PR 17829 (#7600)](https://github.com/Azure/azure-sdk-for-cpp/commit/002705031be07b624fa94e8a9f2f931ee5ee3126) - `2026-12-10T02:27:53Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17829](https://github.com/Azure/azure-sdk-for-cpp/pull/7600)

### microsoft/mcp-dotnet-samples (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Update metadata.json](https://github.com/microsoft/mcp-dotnet-samples/commit/c1a8e0cb1d65e28a31087e5a02d591b6bd7afe32) - `2026-12-11T00:28:19Z` - GitHub Actions (@actions-user)
- [Update metadata.json](https://github.com/microsoft/mcp-dotnet-samples/commit/33079d7a4af44204327acd1b999500a6dd5dcd9e) - `2026-12-10T03:13:45Z` - GitHub Actions (@actions-user)

### Azure/AI-Landing-Zones (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/ca525aca352940fc1ecd08a719367565418451ef) - `2026-12-11T00:26:27Z` - github-actions[bot] (@github-actions[bot])
- [Document regional validation fallback](https://github.com/Azure/AI-Landing-Zones/commit/b3705a5d732b988a29226cc99d27e86e640e996c) - `2026-12-10T21:08:49Z` - Paulo Lacerda (@placerda)

### microsoftgraph/msgraph-sample-github-connector-typescript (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #320 from microsoftgraph/dependabot/github_actions…](https://github.com/microsoftgraph/msgraph-sample-github-connector-typescript/commit/1ff753045136b02d6299f85aa460d1c8dde4b4f6) - `2026-12-11T00:24:36Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoftgraph/msgraph-sample-github-connector-typescript/pull/320)
- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoftgraph/msgraph-sample-github-connector-typescript/commit/2212abb5ef068ec588d1aea4ba9e2806812856af) - `2026-12-11T00:23:44Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoftgraph/msgraph-sample-github-connector-typescript/pull/320)

### Azure/AppConfiguration (2 commit(s), signal 87)

Tags: `human-authored, release-language, samples, watchlist`

- [Add release notes for K8s Provider v2.6.10 (#1191)](https://github.com/Azure/AppConfiguration/commit/42fb1127a7d354962337b634e6d24a4cbb3069d0) - `2026-12-10T23:11:11Z` - linglingye001 (@linglingye001) - PR: [Add release notes for K8s Provider v2.6.10](https://github.com/Azure/AppConfiguration/pull/1191)
- [add release notes for v2.6.9 (#1190)](https://github.com/Azure/AppConfiguration/commit/10dcaedfaebd792b193b37449dab20e6bf8e39d0) - `2026-12-10T04:06:00Z` - linglingye001 (@linglingye001) - PR: [Add release notes for K8s Provider v2.6.9](https://github.com/Azure/AppConfiguration/pull/1190)

### dotnet/dotnet-api-docs (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [Correct LastIndexOfAnyExcept return descriptions (#13441)](https://github.com/dotnet/dotnet-api-docs/commit/ce09e62f8293eecdad184b0691b1b72427c09c86) - `2026-12-10T23:01:43Z` - Jan Kotas (@jkotas) - PR: [Correct LastIndexOfAnyExcept return descriptions](https://github.com/dotnet/dotnet-api-docs/pull/13441)
- [XmlDocument: note XmlResolver=null for untrusted XML (#13070)](https://github.com/dotnet/dotnet-api-docs/commit/3859a0f7101ddc5afcf792b7a5c49fd465fb6de0) - `2026-12-10T19:52:22Z` - Krzysztof Wicher (@krwq) - PR: [XmlDocument: note XmlResolver=null for untrusted XML](https://github.com/dotnet/dotnet-api-docs/pull/13070)

### OfficeDev/office-js-snippets (2 commit(s), signal 42)

Tags: `human-authored, training`

- [Expand Word tracked-change sample coverage (#1171)](https://github.com/OfficeDev/office-js-snippets/commit/ecc9ab5bc513446df879d1a1d5bed85721176ed7) - `2026-12-10T21:29:21Z` - Alex Jerabek (@AlexJerabek) - PR: [Expand Word tracked-change sample coverage](https://github.com/OfficeDev/office-js-snippets/pull/1171)
- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions gro…](https://github.com/OfficeDev/office-js-snippets/commit/a4aa4f7c0b2da91df21d1ef7cb3ff793eb32c9c6) - `2026-12-10T17:56:44Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/OfficeDev/office-js-snippets/pull/1172)

### microsoftgraph/msgraph-sample-angularspa (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Azure SDK, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #337 from microsoftgraph/dependabot/github_actions…](https://github.com/microsoftgraph/msgraph-sample-angularspa/commit/ea44730f2d2fc56659e967d68138474de374fc90) - `2026-12-10T19:13:14Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoftgraph/msgraph-sample-angularspa/pull/337)
- [Bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoftgraph/msgraph-sample-angularspa/commit/d9a1e1ca4cd3ebfc2a9fb63bd7abcd112e34a499) - `2026-12-10T19:11:44Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoftgraph/msgraph-sample-angularspa/pull/337)

### microsoftgraph/msgraph-sample-react-native (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Azure SDK, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #193 from microsoftgraph/dependabot/github_actions…](https://github.com/microsoftgraph/msgraph-sample-react-native/commit/2f99d2bdc92746606c053742d63a06a803fbad21) - `2026-12-10T19:03:20Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoftgraph/msgraph-sample-react-native/pull/193)
- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoftgraph/msgraph-sample-react-native/commit/0c5560cd971bcfaa000edfac9e481411efb246e1) - `2026-12-10T18:53:51Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/microsoftgraph/msgraph-sample-react-native/pull/193)

### Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment (2 commit(s), signal 117)

Tags: `human-authored, release, samples, watchlist`

- Release: [v0.3.0](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/releases/tag/v0.3.0) - `2026-12-10T14:43:01Z`
- [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/commit/2b63fe6dfabc6bebb3e1fc1a5b50df6814352af6) - `2026-12-10T16:53:48Z` - azure-verified-modules[bot] (@azure-verified-modules[bot]) - PR: [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/pull/123)
- [Map non-standard regions to AzureCloud service tags in spoke NSG rule…](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/commit/a871cc402f54bb37a5e31b2c30e95e2875c1873a) - `2026-12-10T14:37:27Z` - Sam Cogan (@sam-cogan) - PR: [Map non-standard regions to AzureCloud service tags in spoke NSG rules](https://github.com/Azure/terraform-azurerm-avm-ptn-aca-lza-hosting-environment/pull/119)

### microsoftgraph/msgraph-snippets-python (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #163 from microsoftgraph/dependabot/pip/azure-iden…](https://github.com/microsoftgraph/msgraph-snippets-python/commit/00a653ff4642473769a0a3613e6f0f7f019d8973) - `2026-12-10T15:13:47Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump azure-identity from 1.27.0 to 1.27.1](https://github.com/microsoftgraph/msgraph-snippets-python/pull/163)
- [Bump azure-identity from 1.27.0 to 1.27.1](https://github.com/microsoftgraph/msgraph-snippets-python/commit/7cbe3fd8c5867d4881ac5cbccfe3b14df17410b8) - `2026-12-10T15:12:42Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump azure-identity from 1.27.0 to 1.27.1](https://github.com/microsoftgraph/msgraph-snippets-python/pull/163)

### MicrosoftDocs/edge-developer (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [New article "View the properties of DOM objects" (#3857)](https://github.com/MicrosoftDocs/edge-developer/commit/27368c67878234b168c47bbac12f4b22e6cd5ab8) - `2026-12-10T15:08:58Z` - Michael Hoffman (@mikehoffms) - PR: [New article "View the properties of DOM objects"](https://github.com/MicrosoftDocs/edge-developer/pull/3857)
- [Bump ws from 8.21.0 to 8.23.1 in /scripts (#4037)](https://github.com/MicrosoftDocs/edge-developer/commit/8c6da311cfbf8ca2ec024ce76e33d78d9372dc3f) - `2026-12-10T09:05:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump ws from 8.21.0 to 8.23.1 in /scripts](https://github.com/MicrosoftDocs/edge-developer/pull/4037)

### microsoft/fabric-event-streams (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Bump org.json:json in /Custom Stream Connector/examples/usgs-earthqua…](https://github.com/microsoft/fabric-event-streams/commit/87855d7daca15dc63dbd1c3aebf9cd7fcde70c48) - `2026-12-10T12:54:09Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump org.json:json from 20240303 to 20260719 in /Custom Stream Connector/examples/usgs-earthquakes](https://github.com/microsoft/fabric-event-streams/pull/22)
- [Custom stream connector starter kit: AI agent prompts and REST API co…](https://github.com/microsoft/fabric-event-streams/commit/1cb5910ed356b3984472edea163f9884caf98ce1) - `2026-12-10T12:53:00Z` - Xu JIANG (@xujxu) - PR: [Custom stream connector starter kit: AI agent prompts and REST API converter explanation](https://github.com/microsoft/fabric-event-streams/pull/23)

### MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals (2 commit(s), signal 77)

Tags: `human-authored, training, watchlist`

- [Merge pull request #187 from Desiderio25/Fix-Issue#183](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/commit/3ee5b0f49ac672173679076801f633ec67c008e7) - `2026-12-10T08:54:03Z` - skulthm-ms (@skulthm-ms) - PR: [Update Lab 4 for the retirement of Copilot in the Power Automate designer](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/pull/187)
- [Merge pull request #186 from Desiderio25/New-updates-PL-900](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/commit/cc1a06a669bbc245a23bdb1be18cd5e08906762c) - `2026-12-10T08:53:42Z` - skulthm-ms (@skulthm-ms) - PR: [Clarify Dataverse settings and canvas app header instructions in Labs 1 and 2](https://github.com/MicrosoftLearning/PL-900-Microsoft-Power-Platform-Fundamentals/pull/186)

### microsoft/WhatTheHack (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Revise Challenge-03 for clarity on model usage and costs (#1308)](https://github.com/microsoft/WhatTheHack/commit/dbb6c85b9387c7b0538646636c2f4a18406edf96) - `2026-12-11T02:08:32Z` - Andressa Siqueira (@AndressaSiqueira) - PR: [Revise Challenge-03 for clarity on model usage and costs](https://github.com/microsoft/WhatTheHack/pull/1308)

### microsoft/AI-Solution-Review (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Redesign Agent Review Program landing page (#34)](https://github.com/microsoft/AI-Solution-Review/commit/d897fa5dd3b53025421fb0fb912c09d8aeda6fde) - `2026-12-11T00:52:19Z` - serenaxxiee (@serenaxxiee) - PR: [Redesign Agent Review Program landing page](https://github.com/microsoft/AI-Solution-Review/pull/34)

### Azure-Samples/quote-of-the-day-dotnet (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #23 from Azure-Samples/dependabot/github_actions/g…](https://github.com/Azure-Samples/quote-of-the-day-dotnet/commit/54c9038f4de95f4c32a77a305b0356d3ec38fd3a) - `2026-12-10T23:46:07Z` - Matthew Metcalf (@mrm9084) - PR: [Bump the github-actions group across 1 directory with 3 updates](https://github.com/Azure-Samples/quote-of-the-day-dotnet/pull/23)

### Azure-Samples/quote-of-the-day-python (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #15 from Azure-Samples/dependabot/github_actions/g…](https://github.com/Azure-Samples/quote-of-the-day-python/commit/cc66f9290faf8ba45a63ad9277c684b259a3bfd2) - `2026-12-10T23:39:21Z` - Matthew Metcalf (@mrm9084) - PR: [Bump the github-actions group with 3 updates](https://github.com/Azure-Samples/quote-of-the-day-python/pull/15)

### microsoft/mu_oem_sample (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [pip: bump  edk2-pytool-library to 0.23.18, edk2-pytool-extensions to …](https://github.com/microsoft/mu_oem_sample/commit/9b94609629aa407ee35dd94149529e6b75818677) - `2026-12-10T23:29:42Z` - dependabot[bot] (@dependabot[bot]) - PR: [pip: bump  edk2-pytool-library to 0.23.18, edk2-pytool-extensions to 0.31.4, regex to 2026.11.23](https://github.com/microsoft/mu_oem_sample/pull/384)

### MicrosoftLearning/EshopOnWebDN11 (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [removing hardcoded SQL Pw](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/b432fc41ae0e01357ca3bdf800051a815dcea7eb) - `2026-12-10T20:02:28Z` - Peter De Tender (@petender)

### MicrosoftDocs/sysinternals (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Add content for the second December 2026 publish (#1038)](https://github.com/MicrosoftDocs/sysinternals/commit/fcdca8bb021552ba03aa36d764db112a68c009e2) - `2026-12-10T19:55:20Z` - Alex Mihaiuc (@foxmsft) - PR: [Add content for the second December 2026 publish](https://github.com/MicrosoftDocs/sysinternals/pull/1038)

### dotnet/samples (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump actions/setup-node from 7.1.0 to 7.2.0 in the dotnet group (#7147)](https://github.com/dotnet/samples/commit/0548526c92d9ade7f272bf53fbd9c04fc2618688) - `2026-12-10T19:18:42Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump actions/setup-node from 7.1.0 to 7.2.0 in the dotnet group](https://github.com/dotnet/samples/pull/7147)

### MicrosoftDocs/quantum-docs (1 commit(s), signal 41)

Tags: `bot-only, dependency-noise, docs, security, watchlist`

- [Bump step-security/harden-runner (#710)](https://github.com/MicrosoftDocs/quantum-docs/commit/643d251d296a49cca2c23544753a38165b28e4d5) - `2026-12-10T18:42:31Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump step-security/harden-runner from 2.23.0 to 2.24.0 in the github-actions group](https://github.com/MicrosoftDocs/quantum-docs/pull/710)

### Azure-Samples/functions-quickstart-typescript-azd-eventhub (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [build(deps): bump minimatch and rimraf (#12)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventhub/commit/eed81531e8404ab089c6564ec6a1b76babeaed01) - `2026-12-10T18:41:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump minimatch and rimraf](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventhub/pull/12)

### Azure/setup-azd (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [Bump the "all-dependencies" group with 1 update across multiple ecosy…](https://github.com/Azure/setup-azd/commit/2335dae3dfebb0eb5d4277b8089ef9314eae4ff2) - `2026-12-10T18:21:37Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the "all-dependencies" group with 1 update across multiple ecosystems](https://github.com/Azure/setup-azd/pull/664)

### microsoft/aspire-samples (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Use Aspire 17 JavaScript publish APIs and browser logs in samples (#2…](https://github.com/microsoft/aspire-samples/commit/f4d56b5aa55ca724c41748eadb5944fd449160e8) - `2026-12-10T17:39:44Z` - David Pine (@IEvangelist) - PR: [Use JavaScript publish APIs and browser logs in samples](https://github.com/microsoft/aspire-samples/pull/2319)

### Azure-Samples/image-search-aisearch (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add title and favicon to MCP app HTML (#136)](https://github.com/Azure-Samples/image-search-aisearch/commit/53013949c5c7d5e94ff349cf2ae4c23a336b5527) - `2026-12-10T17:01:08Z` - Pamela Fox (@pamelafox) - PR: [Add title and favicon to MCP app HTML](https://github.com/Azure-Samples/image-search-aisearch/pull/136)

### MicrosoftLearning/mslearn-ai-multi-agents (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, training, watchlist`

- [lab06 fix Issue#5 - validate and wait for EntraId to be present befor…](https://github.com/MicrosoftLearning/mslearn-ai-multi-agents/commit/f5e4ebadd94d2071c7e3f16fb32ed1412ecd4414) - `2026-12-10T16:49:14Z` - Peter De Tender (@petender)

### dotnet/docs-actions (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump the github-actions group with 2 updates (#59)](https://github.com/dotnet/docs-actions/commit/b329fba1089460e042eb2267fc56a64124864ef7) - `2026-12-10T16:44:07Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 2 updates](https://github.com/dotnet/docs-actions/pull/59)

### microsoft/playwright.dev (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [docs(mcp): do not limit CDP endpoints to Chromium-based browsers (#2208)](https://github.com/microsoft/playwright.dev/commit/607ed85420a391240975ed3b582b4ba9ab46913b) - `2026-12-10T16:35:22Z` - Pavel Feldman (@pavelfeldman) - PR: [docs(mcp): do not limit CDP endpoints to Chromium-based browsers](https://github.com/microsoft/playwright.dev/pull/2208)

### MicrosoftLearning/mslearn-github-labs (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [no longer part of Skillable hosted labs](https://github.com/MicrosoftLearning/mslearn-github-labs/commit/14325c79da226fa46ff8c6030d40e44d0debdb3b) - `2026-12-10T16:35:08Z` - Peter De Tender (@petender)

### microsoft/perfview (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add async-profiler support to TraceEvent. (#2517)](https://github.com/microsoft/perfview/commit/60db56b23ebf8995fcd202012c5ff070f1fb52ef) - `2026-12-10T16:25:45Z` - Johan Lorensson (@lateralusX) - PR: [Add async-profiler support to TraceEvent.](https://github.com/microsoft/perfview/pull/2517)

### microsoft/Agent365-Samples (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Support chat-selected W365 StartSession idleTimeoutMinutes (#365)](https://github.com/microsoft/Agent365-Samples/commit/84a53bb03fb35666b5a4cda065289ba527226071) - `2026-12-10T15:54:56Z` - Denzel Pfeifer (@denzelpfeifer) - PR: [Support chat-selected W365 StartSession idleTimeoutMinutes](https://github.com/microsoft/Agent365-Samples/pull/365)

### dotnet/docs-maui (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [[docs] Explain Google Play DEX requirements for .NET 10 and 11 (#3682)](https://github.com/dotnet/docs-maui/commit/e5f08e744e09e1bb176e3cdfceff501d6d7dc6b5) - `2026-12-10T15:40:37Z` - Jonathan Peppers (@jonathanpeppers) - PR: [[docs] Explain Google Play DEX requirements for .NET 10 and 11](https://github.com/dotnet/docs-maui/pull/3682)

### Azure-Samples/simple-foundry-hosted-agent-dotnet-aigateway (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Use Entra ID and scoped RBAC for AI Gateway (#9)](https://github.com/Azure-Samples/simple-foundry-hosted-agent-dotnet-aigateway/commit/9383fee5d31311638b4870bf03c435943795c834) - `2026-12-10T15:24:25Z` - Paul Yuknewicz (@paulyuk) - PR: [Use Entra ID and scoped RBAC for AI Gateway](https://github.com/Azure-Samples/simple-foundry-hosted-agent-dotnet-aigateway/pull/9)

### Azure-Samples/simple-foundry-hosted-agent-python-aigateway (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Use Entra ID and asset-scoped runtime roles (#41)](https://github.com/Azure-Samples/simple-foundry-hosted-agent-python-aigateway/commit/34c13ada319377e1e1f07d3a8e72bb135460b5a4) - `2026-12-10T15:24:20Z` - Paul Yuknewicz (@paulyuk) - PR: [Use Entra ID and asset-scoped runtime roles](https://github.com/Azure-Samples/simple-foundry-hosted-agent-python-aigateway/pull/41)

### Azure-Samples/ms-identity-ciam-native-javascript-samples (1 commit(s), signal 76)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Unify Angular Native Auth V2 sample flows and result handling (#73)](https://github.com/Azure-Samples/ms-identity-ciam-native-javascript-samples/commit/c599ab8c02caa0e7fa63232b9745a6db598ca781) - `2026-12-10T15:20:51Z` - Yongdi Wang (@yongdiw) - PR: [Unify Angular Native Auth V2 sample flows and result handling](https://github.com/Azure-Samples/ms-identity-ciam-native-javascript-samples/pull/73)

### dotnet/android-api-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Fix documentation claims in Android.App methods (#2119)](https://github.com/dotnet/android-api-docs/commit/c0d5602e6ed7525c892757425e3b2444f9ad0f85) - `2026-12-10T15:08:22Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Fix documentation claims in Android.App methods](https://github.com/dotnet/android-api-docs/pull/2119)

### Azure-Samples/serverless-chat-langchainjs (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [docs: guide new users to their first grounded RAG answer (#129)](https://github.com/Azure-Samples/serverless-chat-langchainjs/commit/263977144b2304fefb5a9740f85e110bfafe3c59) - `2026-12-10T09:38:41Z` - Glaucia Lemos (@glaucia86) - PR: [docs: guide new users to their first grounded RAG answer](https://github.com/Azure-Samples/serverless-chat-langchainjs/pull/129)

### Azure-Samples/mcp-agent-langchainjs (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump the github-actions group across 1 directory with 11…](https://github.com/Azure-Samples/mcp-agent-langchainjs/commit/a70b9199cbd976c4c946cd55441dcb93094c1ae4) - `2026-12-10T09:35:00Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the github-actions group across 1 directory with 11 updates](https://github.com/Azure-Samples/mcp-agent-langchainjs/pull/27)

### Azure/confidential-computing-cvm-guest-attestation (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Enforce allowed hash functions only (sha2, sha3, sha512) for codeql i…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/3617ba52d27a0feb3594495f2c2327eb25e7c01e) - `2026-12-10T09:29:05Z` - Fikret Can (@canfikret) - PR: [Enforce allowed hash functions only (sha2, sha3, sha512) for codeql issue](https://github.com/Azure/confidential-computing-cvm-guest-attestation/pull/108)

### microsoft/power-pages-samples (1 commit(s), signal 76)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Fix Dependabot alerts in the Power Pages SDK sample (#251)](https://github.com/microsoft/power-pages-samples/commit/830fe156b2f7fa10ae1b3464f71a8913b33c2e1b) - `2026-12-10T09:03:34Z` - bipuldeora (@bipuldeora) - PR: [Fix Dependabot alerts in the Power Pages SDK sample](https://github.com/microsoft/power-pages-samples/pull/251)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/76a18551b68b0d5872f478158549a364981a2c1b) - `2026-12-10T06:46:31Z` - azure-sdk (@azure-sdk)

</details>
