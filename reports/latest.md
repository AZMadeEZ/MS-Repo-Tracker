# Microsoft Ecosystem Daily Brief - 2026-12-03

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-03 15:57 UTC - Window: 30.1h from 2026-12-02 09:52 UTC to 2026-12-03 15:57 UTC.
> 181 repo(s) moved - 737 commit(s) - 24 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, Microsoft Graph led the visible product-area activity in this window.
- 24 release item(s) were detected during the window.
- Security-related changes appeared in dotnet/AspNetCore.Docs, Azure/confidential-computing-cvm-guest-attestation, OfficeDev/office-js-snippets.
- Start with human-authored changes in dotnet/AspNetCore.Docs, Azure/confidential-computing-cvm-guest-attestation, OfficeDev/office-js-snippets, Azure-Samples/AzureLocal.
- 184 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16809 |
| Repositories after filters | 2510 |
| `pushed_at` candidates | 252 |
| Enrichment candidates | 252 |
| Repositories with movement | 181 |
| Default-branch commits | 737 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 100 | security_fix | human | low | [Document OpenApiSecurityScheme for interactive Swagger UI documentation](https://github.com/dotnet/AspNetCore.Docs/pull/37945) | `2026-12-03T14:53:37Z` |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 100 | security_fix | human | low | [Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/761b08474eaf2bdaa3f5e7b743f82946434fa60e) | `2026-12-03T11:56:02Z` |
| [OfficeDev/office-js-snippets](https://github.com/OfficeDev/office-js-snippets) | 100 | security_fix | human | low | [Fix security alerts and strengthen repository checks](https://github.com/OfficeDev/office-js-snippets/pull/1169) | `2026-12-02T22:03:22Z` |
| [Azure-Samples/AzureLocal](https://github.com/Azure-Samples/AzureLocal) | 100 | security_fix | human | low | [Fix ClearVirtualMemoryPageFile registry key in the 2610 security baseline CSVs](https://github.com/Azure-Samples/AzureLocal/pull/116) | `2026-12-02T21:03:44Z` |
| [Azure/terraform-azurerm-avm-ptn-commercial-marketplace](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace) | 100 | release | unknown | low | [v0.1.2](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/releases/tag/v0.1.2) | `2026-12-03T10:55:19Z` |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 100 | release | human | low | [Update Insiders release notes](https://github.com/microsoft/vscode-docs/pull/10815) | `2026-12-03T10:35:03Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure.resourcemanager+azure-resourcemanager-compute_2.63.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-compute_2.63.2) | `2026-12-03T08:58:59Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 100 | release | unknown | low | [samples-34fb20c](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-34fb20c) | `2026-12-03T07:18:51Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 100 | release | unknown | low | [azd-ext-azure-ai-agents_1.3.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.3.0) | `2026-12-03T07:07:35Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 100 | release | unknown | low | [azd-ext-azure-ai-toolboxes_1.1.1](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-toolboxes_1.1.1) | `2026-12-03T06:45:20Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 100 | release | unknown | low | [samples-e91cc2c](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-e91cc2c) | `2026-12-03T06:39:20Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 100 | release | unknown | low | [sdk/resourcemanager/dataprotection/armdataprotection/v4.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/dataprotection/armdataprotection/v4.3.0) | `2026-12-03T05:56:28Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO_1.1.0) | `2026-12-03T05:55:09Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | unknown | low | [@azure/arm-dataprotection_5.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-dataprotection_5.1.0) | `2026-12-03T05:51:25Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | release | unknown | low | [Azure.ResourceManager.Batch_1.8.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Batch_1.8.0) | `2026-12-03T05:33:11Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 162 | 96 | 251 | 22 | 4 | [Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/761b08474eaf2bdaa3f5e7b743f82946434fa60e); [Fix ClearVirtualMemoryPageFile registry key in the 2610 security baseline CSVs](https://github.com/Azure-Samples/AzureLocal/pull/116); [v0.1.2](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/releases/tag/v0.1.2) |
| Unmapped Activity | 55 | 35 | 81 | 1 | 1 | [Merged PR 980861: Init.cmd: install the credential provider only when…](https://github.com/microsoft/BuildXL/commit/3371c3be24feb2921c942272b4a648d15f3474aa); [feat(templates): add Cowork Super User Report](https://github.com/microsoft/CopilotAnalyticsLabs/pull/52); [Add three Azure Serial Console regions (#13006)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/e422631db772320d6f57742975363db1a9a5e532) |
| Microsoft Graph | 21 | 16 | 43 | 1 | 0 | [chore(main): release 1.108.0](https://github.com/microsoftgraph/msgraph-sdk-go/pull/1084); [chore(main): release 6.68.0](https://github.com/microsoftgraph/msgraph-beta-sdk-java/pull/1447); [chore(main): release 0.170.0](https://github.com/microsoftgraph/msgraph-beta-sdk-go/pull/707) |
| .NET | 19 | 16 | 42 | 0 | 1 | [Document OpenApiSecurityScheme for interactive Swagger UI documentation](https://github.com/dotnet/AspNetCore.Docs/pull/37945); [Fix Bruno OAuth callback and import guidance](https://github.com/microsoft/SharePoint-Embedded-Samples/pull/269); [Implement changes from API review](https://github.com/dotnet/efcore/pull/39888) |
| Identity | 18 | 5 | 21 | 0 | 0 | [CI: move the Pages upload to a release that pins its own inner action](https://github.com/microsoft/entrabot/pull/183); [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/b2e0c9423497aaf662cba8fcb43c05e167c463c1); [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/d2e47261430c2e45c84c0923c5ef586461bba7d5) |
| PowerShell | 12 | 6 | 12 | 0 | 0 | [feat(finops-hub): Add support for new price sheet schemas](https://github.com/microsoft/finops-toolkit/pull/2318); [Add LTIMindtree case study (#12293)](https://github.com/MicrosoftDocs/power-platform/commit/a42c1f594d6914c331f7e59aacbbe53253b78db1); [fix(finops-hub): Grant Data Factory Fabric admin and warn on storage firewall](https://github.com/microsoft/finops-toolkit/pull/2366) |
| Windows | 6 | 4 | 8 | 0 | 0 | [Update WinDbg December Release Notes](https://github.com/MicrosoftDocs/windows-driver-docs/commit/1d2d38aff2d37261c48615ed33dd93bf0c4d1c3d); [Revise technical support instructions for Partner Center (#3339)](https://github.com/MicrosoftDocs/windows-driver-docs/commit/9b24163ddfe7406961ccf9f362382b1fe49c3495); [Update WDK and SDK NuGet references to 10.0.28000.3231](https://github.com/microsoft/Windows-driver-samples/pull/1432) |
| Developer Tools | 4 | 1 | 5 | 0 | 0 | [Update Insiders release notes](https://github.com/microsoft/vscode-docs/pull/10815); [Add scenario-specific customization cross-references to agent guides](https://github.com/microsoft/vscode-docs/pull/10820); [Update refactor-safely guide, add demo video, and refine docs-media learnings](https://github.com/microsoft/vscode-docs/pull/10819) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | [Security-related change: Document OpenApiSecurityScheme for interactive Swagger UI documentation](https://github.com/dotnet/AspNetCore.Docs/pull/37945) |
| 2 | [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | [Security-related change: Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/761b08474eaf2bdaa3f5e7b743f82946434fa60e) |
| 3 | [OfficeDev/office-js-snippets](https://github.com/OfficeDev/office-js-snippets) | [Security-related change: Fix security alerts and strengthen repository checks](https://github.com/OfficeDev/office-js-snippets/pull/1169) |
| 4 | [Azure-Samples/AzureLocal](https://github.com/Azure-Samples/AzureLocal) | [Security-related change: Fix ClearVirtualMemoryPageFile registry key in the 2610 security baseline CSVs](https://github.com/Azure-Samples/AzureLocal/pull/116) |
| 5 | [Azure/terraform-azurerm-avm-ptn-commercial-marketplace](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace) | [Release activity: v0.1.2](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/releases/tag/v0.1.2) |
| 6 | [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | [Release activity: Update Insiders release notes](https://github.com/microsoft/vscode-docs/pull/10815) |
| 7 | [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [Release activity: com.azure.resourcemanager+azure-resourcemanager-compute_2.63.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-compute_2.63.2) |
| 8 | [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [Release activity: samples-34fb20c](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-34fb20c) |

## Noise and Automation

- 184 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: microsoft/kiota-typescript, microsoft/kiota-ruby, aspnet/AzureSignalR-samples, microsoftgraph/msgraph-snippets-typescript, microsoft/MultiAgent-Accelerator.
- Noise mix: Dependency: 77, Docs: 48, CI/Infra: 44, SDK: 7, Sample: 4, Release: 4.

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
| Count batches | 8 |
| Detail batches | 6 |
| Repos counted | 252 |
| Repos enriched | 181 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 145 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 137 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 132 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [microsoftgraph/msgraph-sdk-java](https://github.com/microsoftgraph/msgraph-sdk-java) | 128 | docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, release-language, watchlist |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 128 | human-authored, product:Azure AI, product:Azure SDK, release, samples, watchlist |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 127 | docs, human-authored, release, release-language, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 125 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 120 | human-authored, release, samples, watchlist |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 119 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure/terraform-azurerm-avm-ptn-commercial-marketplace](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace) | 116 | human-authored, release, samples, watchlist |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 113 | docs, human-authored, security, watchlist |
| [Azure-Samples/AzureLocal](https://github.com/Azure-Samples/AzureLocal) | 103 | human-authored, samples, security, watchlist |
| [microsoft/react-native-windows-samples](https://github.com/microsoft/react-native-windows-samples) | 102 | human-authored, samples, security, watchlist |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 102 | human-authored, samples, security, watchlist |
| [OfficeDev/office-js-snippets](https://github.com/OfficeDev/office-js-snippets) | 101 | human-authored, security, training, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 145 | products: Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 137 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: breaking change, release, sdk |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 132 | products: Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: sdk |
| [microsoftgraph/msgraph-sdk-java](https://github.com/microsoftgraph/msgraph-sdk-java) | 128 | products: Microsoft Graph, Azure SDK; repos: microsoftgraph/msgraph-sdk-java; orgs: microsoftgraph; keywords: graph, msgraph, release, sdk |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 128 | products: Azure AI, Azure SDK; orgs: Azure; keywords: agent, foundry, sdk |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 127 | orgs: Azure; keywords: release |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 125 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: sdk |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 120 | orgs: Azure |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 119 | products: Azure SDK; orgs: Azure; keywords: sdk |
| [Azure/terraform-azurerm-avm-ptn-commercial-marketplace](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace) | 116 | orgs: Azure |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 113 | keywords: security |
| [Azure-Samples/AzureLocal](https://github.com/Azure-Samples/AzureLocal) | 103 | keywords: security |
| [microsoft/react-native-windows-samples](https://github.com/microsoft/react-native-windows-samples) | 102 | keywords: security |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 102 | orgs: Azure |
| [OfficeDev/office-js-snippets](https://github.com/OfficeDev/office-js-snippets) | 101 | keywords: security |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/terraform-azurerm-avm-ptn-commercial-marketplace](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace) | [v0.1.2](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/releases/tag/v0.1.2) | `2026-12-03T10:55:19Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-compute_2.63.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-compute_2.63.2) | `2026-12-03T08:58:59Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [samples-34fb20c](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-34fb20c) | `2026-12-03T07:18:51Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-ai-agents_1.3.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.3.0) | `2026-12-03T07:07:35Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-ai-toolboxes_1.1.1](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-toolboxes_1.1.1) | `2026-12-03T06:45:20Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-ai-connections_1.0.2](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-connections_1.0.2) | `2026-12-03T06:39:59Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [samples-e91cc2c](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-e91cc2c) | `2026-12-03T06:39:20Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-ai-skills_1.0.1](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-skills_1.0.1) | `2026-12-03T06:25:43Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | [azd-ext-azure-ai-projects_1.1.2](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-projects_1.1.2) | `2026-12-03T06:00:44Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | [sdk/resourcemanager/dataprotection/armdataprotection/v4.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/dataprotection/armdataprotection/v4.3.0) | `2026-12-03T05:56:28Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO_1.1.0) | `2026-12-03T05:55:09Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/arm-dataprotection_5.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-dataprotection_5.1.0) | `2026-12-03T05:51:25Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [samples-513fbe6](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-513fbe6) | `2026-12-03T05:34:46Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.Batch_1.8.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Batch_1.8.0) | `2026-12-03T05:33:11Z` |
| [Azure-Samples/functions-quickstart-go-azd](https://github.com/Azure-Samples/functions-quickstart-go-azd) | [v1.1.1](https://github.com/Azure-Samples/functions-quickstart-go-azd/releases/tag/v1.1.1) | `2026-12-03T04:53:10Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.ResourceManager.NetApp_1.21.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.NetApp_1.21.0-beta.1) | `2026-12-03T04:48:25Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.Compute.Batch_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Compute.Batch_1.1.0) | `2026-12-03T02:10:09Z` |
| [microsoftgraph/msgraph-sdk-java](https://github.com/microsoftgraph/msgraph-sdk-java) | [v6.75.0](https://github.com/microsoftgraph/msgraph-sdk-java/releases/tag/v6.75.0) | `2026-12-03T00:35:53Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [aosm 2.0.0b7](https://github.com/Azure/azure-cli-extensions/releases/tag/aosm-2.0.0b7) | `2026-12-02T23:40:04Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/monitor-opentelemetry-exporter_1.0.0-beta.48](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/monitor-opentelemetry-exporter_1.0.0-beta.48) | `2026-12-02T18:54:14Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-ai-agentserver-responses_2.5.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-agentserver-responses_2.5.0b1) | `2026-12-02T18:30:03Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-ai-agentserver-invocations_1.4.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-agentserver-invocations_1.4.0b1) | `2026-12-02T18:29:41Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-ai-agentserver-core_2.4.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-agentserver-core_2.4.0b1) | `2026-12-02T17:12:58Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Azure.Communication.PhoneNumbers_1.6.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Communication.PhoneNumbers_1.6.0-beta.1) | `2026-12-02T11:12:37Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 3 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 5 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 88 |
| samples | 82 |
| training | 11 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| Azure-Samples | 54 |
| microsoft | 42 |
| MicrosoftDocs | 31 |
| Azure | 28 |
| dotnet | 14 |
| microsoftgraph | 6 |
| MicrosoftLearning | 3 |
| OfficeDev | 2 |
| aspnet | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 145 | docs | 20 | 5 | `2026-12-03T04:43:15Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 137 | docs | 12 | 1 | `2026-12-03T14:25:50Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 132 | docs | 7 | 3 | `2026-12-03T14:59:48Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 128 | samples | 13 | 5 | `2026-12-03T08:04:47Z` |
| [microsoftgraph/msgraph-sdk-java](https://github.com/microsoftgraph/msgraph-sdk-java) | 128 | docs | 3 | 1 | `2026-12-03T00:35:30Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 127 | docs | 2 | 1 | `2026-12-02T23:39:06Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 125 | docs | 10 | 2 | `2026-12-03T05:09:30Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 120 | samples | 5 | 3 | `2026-12-02T23:48:43Z` |
| [Azure/azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) | 119 | docs | 4 | 1 | `2026-12-03T05:09:26Z` |
| [Azure/terraform-azurerm-avm-ptn-commercial-marketplace](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace) | 116 | samples | 1 | 1 | `2026-12-03T10:54:19Z` |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 113 | docs | 13 | 0 | `2026-12-03T14:53:37Z` |
| [Azure-Samples/AzureLocal](https://github.com/Azure-Samples/AzureLocal) | 103 | samples | 3 | 0 | `2026-12-02T21:03:44Z` |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 102 | samples | 2 | 0 | `2026-12-03T11:56:02Z` |
| [microsoft/react-native-windows-samples](https://github.com/microsoft/react-native-windows-samples) | 102 | samples | 2 | 0 | `2026-12-03T01:55:35Z` |
| [OfficeDev/office-js-snippets](https://github.com/OfficeDev/office-js-snippets) | 101 | training | 1 | 0 | `2026-12-02T22:03:22Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 100 | docs | 82 | 0 | `2026-12-02T23:37:34Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 100 | docs | 30 | 0 | `2026-12-03T12:39:27Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | docs | 30 | 0 | `2026-12-03T12:07:14Z` |
| [microsoftgraph/microsoft-graph-docs-contrib](https://github.com/microsoftgraph/microsoft-graph-docs-contrib) | 99 | docs | 24 | 0 | `2026-12-03T00:52:24Z` |
| [MicrosoftDocs/azure-compute-docs](https://github.com/MicrosoftDocs/azure-compute-docs) | 95 | docs | 10 | 0 | `2026-12-02T23:05:21Z` |

## Repository Details

### MicrosoftDocs/sql-docs (82 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merge branch '72162cf09381db5b4b87519a71305d2c/live' into live](https://github.com/MicrosoftDocs/sql-docs/commit/58c081684b5dfd0fab7190f4b22f78c3fa709ea1) - `2026-12-02T23:37:34Z` - Learn Build Service GitHub App
- [Merge pull request #38912 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/fe2ca2a784f61d63e94635d9ad053e762173c6cb) - `2026-12-02T23:35:06Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #38813 from diberry/20261202-215723-sql-docs-pr-ro…](https://github.com/MicrosoftDocs/sql-docs/commit/a77eea1b163e1b8603e279763fab95dd44a56c72) - `2026-12-02T23:26:22Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #38831 from diberry/20261202-215723-sql-docs-pr-ro…](https://github.com/MicrosoftDocs/sql-docs/commit/9138db0b261b1d9baa29a154fae2c6c3f4475664) - `2026-12-02T23:25:56Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #38835 from diberry/20261202-215723-sql-docs-pr-ro…](https://github.com/MicrosoftDocs/sql-docs/commit/34c911418bde07bbac0a4096cfa25f5d3209eec0) - `2026-12-02T23:25:41Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### MicrosoftDocs/azure-docs (30 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/a6ba86c1a2eeba5b2dc30cb1b9eaf3b29b97e5cf) - `2026-12-03T12:39:27Z` - Learn Build Service GitHub App
- [Merge pull request #323432 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/bb984daf348201f88b7dc2896ae6f0a6efa66b8b) - `2026-12-03T12:38:13Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Clarify MAA operations and two-token flow for Linux workload attestat…](https://github.com/MicrosoftDocs/azure-docs/commit/e31b39f9b0ed536c0e729bfad758febedd156575) - `2026-12-03T11:57:15Z` - Flavius Mazilu (@fmazilu-microsoft)
- [Merge pull request #323431 from netapp-manishc/patch-676708](https://github.com/MicrosoftDocs/azure-docs/commit/29b39e1f6a80961d0f7c4cbc6afae49d27735b03) - `2026-12-03T11:26:34Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Refine Azure NetApp Files introduction for clarity](https://github.com/MicrosoftDocs/azure-docs/commit/68a7b8368f124be28e5338a65bee97f25b936125) - `2026-12-03T11:15:06Z` - Manish Chabbria (@netapp-manishc)

### MicrosoftDocs/fabric-docs (30 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3567 from MicrosoftDocs/main639318964130481876syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/8341a65a9df0a514f24adb25bc14dd6b734456a3) - `2026-12-03T12:07:14Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3567)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/1fccb93fd3c6acb13cc2516f264fcabcfc55fea4) - `2026-12-03T12:06:49Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3567)
- [Merge pull request #17681 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/d7add1bda7334db616d838dc6a74a690303e82ab) - `2026-12-03T12:02:56Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3567)
- [Fabric IQ integrations overhaul: item search and governance concepts …](https://github.com/MicrosoftDocs/fabric-docs/commit/580fc325cac6b54afb2cb1d37e3a4b943f00e4dd) - `2026-12-03T08:48:05Z` - Sara Vredevoogd (@PM-Sara) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3567)
- [Merge pull request #3566 from MicrosoftDocs/main639318748083200260syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/23e135f253766a60b8291b91aeedae5f44f02699) - `2026-12-03T06:07:07Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3566)

### microsoftgraph/microsoft-graph-docs-contrib (24 commit(s), signal 99)

Tags: `docs, human-authored, product:Microsoft Graph, watchlist`

- [Merge pull request #10117 from microsoftgraph/main639318559222596816s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/fd931766fb99cd9c6f1964425173d1032d1ec6d3) - `2026-12-03T00:52:24Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10117)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/793f95635940455fba1f33ef3e0c436eaa5b4ea8) - `2026-12-03T00:51:56Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10117)
- [Merge pull request #30054 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/1baf06f18a686b1f7f2ae61d84bfc16432d12e31) - `2026-12-03T00:45:23Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10117)
- [Update generated permissions tables with build 267567 (#29985)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/a682fc78b146dbc754194079dad79a8489777127) - `2026-12-02T16:08:39Z` - snippet-gen-pull-automation[bot] (@snippet-gen-pull-automation[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10117)
- [Update generated permissions tables with build 268054 (#29991)](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/45255a619f0357d9e8630718219ca4cef3fb7673) - `2026-12-02T16:08:05Z` - snippet-gen-pull-automation[bot] (@snippet-gen-pull-automation[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10117)

### dotnet/docs (22 commit(s), signal 62)

Tags: `docs, human-authored`

- [Support culture-independent seconds matching in millisecond date form…](https://github.com/dotnet/docs/commit/82af630dfebe8666e4c6011c52b049f0300cf5fc) - `2026-12-02T23:57:52Z` - Manish Kumar (@Manish-1kumar) - PR: [Support culture-independent seconds matching in millisecond date formatting (Fixes #40356)](https://github.com/dotnet/docs/pull/56664)
- [Enable issuer and audience validation in JWT bearer samples (#56638)](https://github.com/dotnet/docs/commit/1c394fe1676e6142c2ff072f6394b675519877cf) - `2026-12-02T18:05:15Z` - Korolev Dmitry (@DeagleGross) - PR: [Enable issuer and audience validation in JWT bearer samples](https://github.com/dotnet/docs/pull/56638)
- [docs: Explain ASP.NET SameSite cookies during Framework upgrades (#57…](https://github.com/dotnet/docs/commit/08fad1446f4f543e9111c242f4a61537eb825083) - `2026-12-02T17:07:06Z` - Matt Van Horn (@mvanhorn) - PR: [docs: Explain ASP.NET SameSite cookies during Framework upgrades](https://github.com/dotnet/docs/pull/57037)
- [Clarify distinction and add cross-references between nullable referen…](https://github.com/dotnet/docs/commit/9521227a819b81a67744c900357a3760a2ddb43e) - `2026-12-02T16:11:04Z` - Manish Kumar (@Manish-1kumar) - PR: [Clarify distinction and add cross-references between nullable reference types and nullable value types (Fixes #36934)](https://github.com/dotnet/docs/pull/56679)
- [Fix method parameter mismatch and clarify GitHub API headers in HTTP …](https://github.com/dotnet/docs/commit/c7b72c7bf90691415d4123eb419e57f147e176b7) - `2026-12-02T16:00:47Z` - Manish Kumar (@Manish-1kumar) - PR: [Fix method parameter mismatch and clarify GitHub API headers in HTTP client tutorial (Fixes #33590)](https://github.com/dotnet/docs/pull/56680)

### Azure/azure-sdk-for-net (20 commit(s), signal 145)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO_1.1.0) - `2026-12-03T05:55:09Z`
- Release: [Azure.ResourceManager.Batch_1.8.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.Batch_1.8.0) - `2026-12-03T05:33:11Z`
- Release: [Azure.ResourceManager.NetApp_1.21.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.ResourceManager.NetApp_1.21.0-beta.1) - `2026-12-03T04:48:25Z`
- Release: [Azure.Compute.Batch_1.1.0](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Compute.Batch_1.1.0) - `2026-12-03T02:10:09Z`
- Release: [Azure.Communication.PhoneNumbers_1.6.0-beta.1](https://github.com/Azure/azure-sdk-for-net/releases/tag/Azure.Communication.PhoneNumbers_1.6.0-beta.1) - `2026-12-02T11:12:37Z`
- [Prepare Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO 1.1.0…](https://github.com/Azure/azure-sdk-for-net/commit/80a6ff8267f92a37bc31a36669dd5e5e8309d80d) - `2026-12-03T04:43:15Z` - Chenyang Liu (@zackliu) - PR: [Prepare Microsoft.Azure.WebJobs.Extensions.WebPubSubForSocketIO 1.1.0](https://github.com/Azure/azure-sdk-for-net/pull/65327)
- [Update NetApp SDK and service code owner (#65326)](https://github.com/Azure/azure-sdk-for-net/commit/3fec6c3752baff57fab2032ff9d1fa010b0e09e4) - `2026-12-03T04:42:51Z` - Nandakumar Siddavaram (@nandakus2) - PR: [Update NetApp SDK and service code owner](https://github.com/Azure/azure-sdk-for-net/pull/65326)
- [[AutoPR Azure.ResourceManager.NetApp]-generated-from-SDK Generation -…](https://github.com/Azure/azure-sdk-for-net/commit/c0d3445f1f16ca6a1ccad061d535088d3868cb1a) - `2026-12-03T03:42:46Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR Azure.ResourceManager.NetApp]-generated-from-SDK Generation - .NET-7135241](https://github.com/Azure/azure-sdk-for-net/pull/65235)
- [Update EdgeOperator beta release date (#65300)](https://github.com/Azure/azure-sdk-for-net/commit/ef7c1cae861121d9e15a332bf7f4683078d136eb) - `2026-12-03T02:07:03Z` - Dapeng Zhang (@ArcturusZhang) - PR: [Update EdgeOperator beta release date](https://github.com/Azure/azure-sdk-for-net/pull/65300)
- [Sync eng/common for Tools PR 17698 (#65320)](https://github.com/Azure/azure-sdk-for-net/commit/0b4795d8429542c7d87b3e191a7dc250993cad92) - `2026-12-03T01:30:28Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17698](https://github.com/Azure/azure-sdk-for-net/pull/65320)

### MicrosoftDocs/entra-docs (19 commit(s), signal 94)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15155 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/670712f015d2cca4e3dc40cbd2cfc3c3fdc09c65) - `2026-12-03T13:33:27Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15154 from lirazbarak/lirazbarak-gsa-windows-upda…](https://github.com/MicrosoftDocs/entra-docs/commit/fd07d16bb4d3c13a33f075084c5db9458144396d) - `2026-12-03T09:24:30Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update GSA Windows Update rollout to January 2027](https://github.com/MicrosoftDocs/entra-docs/commit/ad85f4db120bbc1277376d9732d1290b397e72fb) - `2026-12-03T09:04:46Z` - Liraz Barak
- [Merge pull request #15153 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/6b27f1a6d1bd45fa80819509e5e2d24e820eb042) - `2026-12-03T08:32:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Updating the Datadog with WIF method (#15135)](https://github.com/MicrosoftDocs/entra-docs/commit/52a0427fccb4b67947adf03ebedb5250d157fe93) - `2026-12-03T03:11:57Z` - Hamsika-45 (@Hamsika-45)

### dotnet/AspNetCore.Docs (13 commit(s), signal 113)

Tags: `docs, human-authored, security, watchlist`

- [Document OpenApiSecurityScheme for interactive Swagger UI documentati…](https://github.com/dotnet/AspNetCore.Docs/commit/b2ae85db495519a604cfe37114a6605d036833e8) - `2026-12-03T14:53:37Z` - surya pratap singh (@SkyDevLab) - PR: [Document OpenApiSecurityScheme for interactive Swagger UI documentation](https://github.com/dotnet/AspNetCore.Docs/pull/37945)
- [Bump Grpc.Tools across 2 directories (#38272)](https://github.com/dotnet/AspNetCore.Docs/commit/0f4df4d8ae7689584fc44f9dc3ff9d044a2d35d9) - `2026-12-03T05:34:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Grpc.Tools across 2 directories](https://github.com/dotnet/AspNetCore.Docs/pull/38272)
- [Bump xunit.runner.visualstudio in /aspnetcore/tutorials/dotnet-watch/…](https://github.com/dotnet/AspNetCore.Docs/commit/1a016f58f3b454776fa63ebb2901b8e5464a982a) - `2026-12-03T05:31:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump xunit.runner.visualstudio in /aspnetcore/tutorials/dotnet-watch/samples/WebAppTests](https://github.com/dotnet/AspNetCore.Docs/pull/38271)
- [Bump Azure.Extensions.AspNetCore.DataProtection.Keys across 2 directo…](https://github.com/dotnet/AspNetCore.Docs/commit/8c02451c88482c9131b54d3159e6e3dbeb563b3a) - `2026-12-03T05:29:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Azure.Extensions.AspNetCore.DataProtection.Keys across 2 directories](https://github.com/dotnet/AspNetCore.Docs/pull/38270)
- [Bump protobuf-net.Grpc.AspNetCore in /aspnetcore/grpc/code-first/samp…](https://github.com/dotnet/AspNetCore.Docs/commit/80ed7c71f7b21019b1861d4da01f655471da8d8d) - `2026-12-03T05:29:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump protobuf-net.Grpc.AspNetCore in /aspnetcore/grpc/code-first/samples/6.x/GrpcGreeter](https://github.com/dotnet/AspNetCore.Docs/pull/38269)

### Azure/azure-dev (13 commit(s), signal 128)

Tags: `human-authored, product:Azure AI, product:Azure SDK, release, samples, watchlist`

- Release: [azd-ext-azure-ai-agents_1.3.0](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-agents_1.3.0) - `2026-12-03T07:07:35Z`
- Release: [azd-ext-azure-ai-toolboxes_1.1.1](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-toolboxes_1.1.1) - `2026-12-03T06:45:20Z`
- Release: [azd-ext-azure-ai-connections_1.0.2](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-connections_1.0.2) - `2026-12-03T06:39:59Z`
- Release: [azd-ext-azure-ai-skills_1.0.1](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-skills_1.0.1) - `2026-12-03T06:25:43Z`
- Release: [azd-ext-azure-ai-projects_1.1.2](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-ai-projects_1.1.2) - `2026-12-03T06:00:44Z`
- [Add microsoft.foundry 1.3.0 to extension registry (#11076)](https://github.com/Azure/azure-dev/commit/e1d93abde3c166a080a598d2dfef4fb73fc5501d) - `2026-12-03T08:04:47Z` - Hui Miao (@huimiu) - PR: [Add microsoft.foundry 1.3.0 to extension registry](https://github.com/Azure/azure-dev/pull/11076)
- [[azure.ai.agents] Registry update for 1.3.0 (#11081)](https://github.com/Azure/azure-dev/commit/98f6aeb7c6228c0ee2f433a0a4a325f03fe6fc5c) - `2026-12-03T07:47:35Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.agents] Registry update for 1.3.0](https://github.com/Azure/azure-dev/pull/11081)
- [[azure.ai.toolboxes] Registry update for 1.1.1 (#11080)](https://github.com/Azure/azure-dev/commit/5f5c0171f3da1d8a6fa9cad59234901534e86d3b) - `2026-12-03T07:18:25Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.toolboxes] Registry update for 1.1.1](https://github.com/Azure/azure-dev/pull/11080)
- [[azure.ai.connections] Registry update for 1.0.2 (#11079)](https://github.com/Azure/azure-dev/commit/1ca4139075d5c82fe52f2dac4907eb29c357cb3a) - `2026-12-03T06:57:23Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.connections] Registry update for 1.0.2](https://github.com/Azure/azure-dev/pull/11079)
- [[azure.ai.skills] Registry update for 1.0.1 (#11078)](https://github.com/Azure/azure-dev/commit/409b6070f29324790608aac3d4babc58fdb7b500) - `2026-12-03T06:44:06Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[azure.ai.skills] Registry update for 1.0.1](https://github.com/Azure/azure-dev/pull/11078)

### MicrosoftDocs/SupportArticles-docs (13 commit(s), signal 88)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/f7609ed41b26f6ffa4106776e8196ad2999eb12a) - `2026-12-03T02:04:59Z` - Learn Build Service GitHub App
- [Merge pull request #13009 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/c35e2f88716b84feb52b604353259bb19dd030c5) - `2026-12-03T02:03:09Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Add three Azure Serial Console regions (#13006)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/e422631db772320d6f57742975363db1a9a5e532) - `2026-12-02T23:15:37Z` - Mitchell Bifeld (@mbifeld)
- [AB#13623: AI Optimization and Freshness review: Troubleshoot common S…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/231e317370ea5c4ed5922ce2314be71c833d46e8) - `2026-12-02T22:22:16Z` - Aarti Goyle (@aartig13)
- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/d53764ad73e6e021a044b81cfb8deb4cd2043a20) - `2026-12-02T22:05:02Z` - Learn Build Service GitHub App

### microsoft/AZD-for-beginners (13 commit(s), signal 53)

Tags: `human-authored, samples`

- [Merge pull request #166 from hyoshioka0128/patch-52](https://github.com/microsoft/AZD-for-beginners/commit/724b655c68938d96111e386e78381d97490bdc0b) - `2026-12-02T21:58:04Z` - Lee Stott (@leestott) - PR: [Update Japanese changelog for name change](https://github.com/microsoft/AZD-for-beginners/pull/166)
- [Merge pull request #165 from hyoshioka0128/patch-51](https://github.com/microsoft/AZD-for-beginners/commit/387612856f6b7c869a1932303c618274fb5f474a) - `2026-12-02T21:57:40Z` - Lee Stott (@leestott) - PR: [Update title and text for Japanese CONTRIBUTING.md](https://github.com/microsoft/AZD-for-beginners/pull/165)
- [Merge pull request #164 from hyoshioka0128/patch-50](https://github.com/microsoft/AZD-for-beginners/commit/711071f23c81901e894a68cd6506e4c1426e3db1) - `2026-12-02T21:57:27Z` - Lee Stott (@leestott) - PR: [Update wrap-up section with formatted takeaway messages](https://github.com/microsoft/AZD-for-beginners/pull/164)
- [Merge pull request #163 from hyoshioka0128/patch-49](https://github.com/microsoft/AZD-for-beginners/commit/1ef8a43f9fd0b0fa8b83e21a97af59eac24994b1) - `2026-12-02T21:57:18Z` - Lee Stott (@leestott) - PR: [Revise formatting for teardown infrastructure instructions](https://github.com/microsoft/AZD-for-beginners/pull/163)
- [Merge pull request #162 from hyoshioka0128/patch-48](https://github.com/microsoft/AZD-for-beginners/commit/4c88942f6b19df67a7889c080a7d8c0b9b983d92) - `2026-12-02T21:57:04Z` - Lee Stott (@leestott) - PR: [Update markdown formatting for instructions](https://github.com/microsoft/AZD-for-beginners/pull/162)

### Azure/azure-sdk-for-java (12 commit(s), signal 137)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [com.azure.resourcemanager+azure-resourcemanager-compute_2.63.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-compute_2.63.2) - `2026-12-03T08:58:59Z`
- [Increment package versions for servicefabricmanagedclusters auto-rele…](https://github.com/Azure/azure-sdk-for-java/commit/3a51c74b00742f792f589c1d7bd32056c7d68ec4) - `2026-12-03T14:25:50Z` - Weidong Xu (@weidongxu-microsoft) - PR: [[skip ci] Increment versions for servicefabricmanagedclusters auto-releases](https://github.com/Azure/azure-sdk-for-java/pull/51479)
- [Increment package versions for compute auto-releases (#51485)](https://github.com/Azure/azure-sdk-for-java/commit/e772d4ea1a87eccad503940d414819d03d10bb9d) - `2026-12-03T11:01:07Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for compute auto-releases](https://github.com/Azure/azure-sdk-for-java/pull/51485)
- [consistent breaking change text in changelog and in breakingchangeIte…](https://github.com/Azure/azure-sdk-for-java/commit/f4bc91e73d7a06ce66fe5450e472d6c2f7854ab5) - `2026-12-03T07:58:01Z` - Crystal YU (@chunyu3) - PR: [consistent breaking change text in changelog and in breakingchangeItem](https://github.com/Azure/azure-sdk-for-java/pull/51481)
- [[AutoPR azure-resourcemanager-compute]-generated-from-SDK Generation …](https://github.com/Azure/azure-sdk-for-java/commit/381661dd1a86d78cd3a49cecef8d538e68477eb8) - `2026-12-03T07:35:09Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-resourcemanager-compute]-generated-from-SDK Generation - Java-7136022](https://github.com/Azure/azure-sdk-for-java/pull/51471)
- [Harden Key Vault pagination and authentication state (#51364)](https://github.com/Azure/azure-sdk-for-java/commit/41eee6e5aeeff2dd27755251f048b8db084e20ce) - `2026-12-03T03:43:01Z` - ROHIT SINGHAL (@rohitsinghal4u) - PR: [Harden Key Vault pagination and authentication state](https://github.com/Azure/azure-sdk-for-java/pull/51364)

### Azure/AI-Landing-Zones (11 commit(s), signal 86)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [docs: rename Agent LZ Board references](https://github.com/Azure/AI-Landing-Zones/commit/0e0aaec8cdd98c9fab872253cf2f9994a13679a4) - `2026-12-03T15:28:38Z` - Paulo Lacerda (@placerda)
- [docs: clarify engineering workflow responsibilities](https://github.com/Azure/AI-Landing-Zones/commit/8b3671b06ef82ba63ee27eb8721a246f3adadb1b) - `2026-12-03T15:19:31Z` - Paulo Lacerda (@placerda)
- [docs: polish engineering workflow guide](https://github.com/Azure/AI-Landing-Zones/commit/388e84f6ec0f4c1f52a528f04d02566c7d63c0ab) - `2026-12-03T14:26:04Z` - Paulo Lacerda (@placerda)
- [docs: distinguish infrastructure and application repos](https://github.com/Azure/AI-Landing-Zones/commit/b0cf2d232386ef20f6b08c0985d36c1a3ea43348) - `2026-12-03T14:19:46Z` - Paulo Lacerda (@placerda)
- [docs: bust workflow diagram cache](https://github.com/Azure/AI-Landing-Zones/commit/24186ee23249cf8cfa011baa840fe2f5187679d8) - `2026-12-03T14:14:37Z` - Paulo Lacerda (@placerda)

### Azure/azure-sdk-for-js (10 commit(s), signal 125)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [@azure/arm-dataprotection_5.1.0](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/arm-dataprotection_5.1.0) - `2026-12-03T05:51:25Z`
- Release: [@azure/monitor-opentelemetry-exporter_1.0.0-beta.48](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/monitor-opentelemetry-exporter_1.0.0-beta.48) - `2026-12-02T18:54:14Z`
- [[AutoPR @azure-arm-dataprotection]-generated-from-SDK Generation - JS…](https://github.com/Azure/azure-sdk-for-js/commit/dc3c951908326fe046fa74bf0a925310aed5b7bd) - `2026-12-03T05:09:30Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR @azure-arm-dataprotection]-generated-from-SDK Generation - JS-7128367](https://github.com/Azure/azure-sdk-for-js/pull/40903)
- [Sync eng/common directory with azure-sdk-tools for PR 17698 (#40995)](https://github.com/Azure/azure-sdk-for-js/commit/e2fd4c677197c52a7ab7f60880832ead9c00ba51) - `2026-12-03T01:24:50Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17698](https://github.com/Azure/azure-sdk-for-js/pull/40995)
- [[core-client] Preserve the Unix epoch during timestamp deserializatio…](https://github.com/Azure/azure-sdk-for-js/commit/55b5340fa1c44e764426d56568d945f6378c9cd2) - `2026-12-02T23:30:33Z` - Pradeep Ramola (@pradeep-ramola) - PR: [[core-client] Preserve the Unix epoch during timestamp deserialization](https://github.com/Azure/azure-sdk-for-js/pull/40930)
- [[Cosmos] Make FTS ranking expectations RID-aware (#40980)](https://github.com/Azure/azure-sdk-for-js/commit/943d11a3c1f203931c2899629e07ed180e76f020) - `2026-12-02T22:19:44Z` - Simon Moreno (@simorenoh) - PR: [[Cosmos] Make FTS ranking expectations RID-aware](https://github.com/Azure/azure-sdk-for-js/pull/40980)
- [[core-client] Preserve equals signs in existing query parameter value…](https://github.com/Azure/azure-sdk-for-js/commit/815d7917492dee2a3ae61a6262b6cf7ae38d94fc) - `2026-12-02T22:04:26Z` - Pradeep Ramola (@pradeep-ramola) - PR: [[core-client] Preserve equals signs in existing query parameter values](https://github.com/Azure/azure-sdk-for-js/pull/40921)

### MicrosoftDocs/azure-compute-docs (10 commit(s), signal 95)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/89c36bbeadef84d22282a5673ae440ba5a5feaa2) - `2026-12-02T23:05:21Z` - Learn Build Service GitHub App
- [Merge pull request #4468 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-compute-docs/commit/23e7412a697fac8d8bf77e176b6e7af2d94f8ee0) - `2026-12-02T23:04:04Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #4467 from v-rchinthala/11.9_release_updates](https://github.com/MicrosoftDocs/azure-compute-docs/commit/78382d59a8fa0f666dd2023bdeb411218f0f92d4) - `2026-12-02T21:22:51Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Updated public document versions page with 11.9 release changes](https://github.com/MicrosoftDocs/azure-compute-docs/commit/55e8a3f8024be28fab0485e8f76ab61d4180a674) - `2026-12-02T21:05:56Z` - Rakesh Kumar Chinthala (LTIMindtree Limited) (@v-rchinthala)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/42f02bc2cea491da856dc76238d27a85b57aeb2f) - `2026-12-02T18:34:27Z` - Learn Build Service GitHub App

### microsoft/vscode-docs (9 commit(s), signal 94)

Tags: `docs, human-authored, product:Azure AI, release-language, watchlist`

- [Add scenario-specific customization cross-references to agent guides …](https://github.com/microsoft/vscode-docs/commit/bd394d06dfe8beb46ff0124bce03f21fded07758) - `2026-12-03T15:53:00Z` - Nick Trogh (@ntrogh) - PR: [Add scenario-specific customization cross-references to agent guides](https://github.com/microsoft/vscode-docs/pull/10820)
- [Update refactor-safely guide, add demo video, and refine docs-media l…](https://github.com/microsoft/vscode-docs/commit/1e32acade85f658849c4257a730e68aa889ab59e) - `2026-12-03T14:44:36Z` - Nick Trogh (@ntrogh) - PR: [Update refactor-safely guide, add demo video, and refine docs-media learnings](https://github.com/microsoft/vscode-docs/pull/10819)
- [Merge pull request #10749 from microsoft/dependabot/npm_and_yarn/mult…](https://github.com/microsoft/vscode-docs/commit/dfd35d362a088185a7629551f2af4968941ad9de) - `2026-12-03T13:28:00Z` - Nick Trogh (@ntrogh) - PR: [build(deps): bump minimatch and glob](https://github.com/microsoft/vscode-docs/pull/10749)
- [Update Insiders release notes (#10815)](https://github.com/microsoft/vscode-docs/commit/e8fa51e818d933eafc06a73470fa003d525bb01a) - `2026-12-03T10:35:03Z` - Nick Trogh (@ntrogh) - PR: [Update Insiders release notes](https://github.com/microsoft/vscode-docs/pull/10815)
- [Refine the documentation media capture workflow (#10814)](https://github.com/microsoft/vscode-docs/commit/caa91bd46ddc47514927ad6a75ad9e4e14d1e318) - `2026-12-03T10:13:15Z` - Nick Trogh (@ntrogh) - PR: [Refine the documentation media capture workflow](https://github.com/microsoft/vscode-docs/pull/10814)

### MicrosoftDocs/learn (9 commit(s), signal 84)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/9c1726d4d6bca8111abe7500c18e959df34601ce) - `2026-12-02T23:27:06Z` - Learn Build Service GitHub App
- [Merge pull request #57031 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/def4ae21b1258784beb59a27115ec99e53c6af2d) - `2026-12-02T23:19:25Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #57030 from JulianePadrao/update-data-science-lear…](https://github.com/MicrosoftDocs/learn/commit/8abe4c4e186638e70d97af88ed8dae3050c12524) - `2026-12-02T22:18:21Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update GitHub Copilot module content (#56994)](https://github.com/MicrosoftDocs/learn/commit/9a10bd834221d0c795e3c59742689ad54bdf3cc2) - `2026-12-02T22:12:42Z` - Antony William (@v-antonyvieira)
- [Update metadata date for data science and machine learning learning path](https://github.com/MicrosoftDocs/learn/commit/2e46c391f192442593c6275db905bc629d044aff) - `2026-12-02T22:00:12Z` - JulianePadrao (@JulianePadrao)

### Azure/sap-automation (9 commit(s), signal 94)

Tags: `docs, human-authored, product:PowerShell, release-language, watchlist`

- [Remove unnecessary environment variable exports from deploy_server.sh…](https://github.com/Azure/sap-automation/commit/5b06d229857dd81657db81b3834949efa820b34f) - `2026-12-02T14:40:33Z` - Kimmo Forss (@KimForss) - PR: [Release/november 2026](https://github.com/Azure/sap-automation/pull/1411)
- [Hotfix/review (#1412)](https://github.com/Azure/sap-automation/commit/363a0f5234ca9217a5807c050d394c2c87edb5cf) - `2026-12-02T14:40:33Z` - Kimmo Forss (@KimForss) - PR: [Release/november 2026](https://github.com/Azure/sap-automation/pull/1411)
- [Update the PowerShell readme for SDAFUtilities (#1406)](https://github.com/Azure/sap-automation/commit/e66ddbbf11d6d3f9c32bec53487366c45609e115) - `2026-12-02T14:40:33Z` - Kimmo Forss (@KimForss) - PR: [Release/november 2026](https://github.com/Azure/sap-automation/pull/1411)
- [Bump Azure.ResourceManager.Network from 1.17.0 to 1.18.0 (#1403)](https://github.com/Azure/sap-automation/commit/d12204af38145368f1f9427073b18cdbd5633343) - `2026-12-02T14:40:33Z` - dependabot[bot] (@dependabot[bot]) - PR: [Release/november 2026](https://github.com/Azure/sap-automation/pull/1411)
- [Bump version to 3.25.0 and update changelog for enhancements (#1404)](https://github.com/Azure/sap-automation/commit/6d386557b32977b5c8e31d6fd2621bea6610517a) - `2026-12-02T14:40:33Z` - Kimmo Forss (@KimForss) - PR: [Release/november 2026](https://github.com/Azure/sap-automation/pull/1411)

### Azure/azure-sdk-for-rust (8 commit(s), signal 93)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Use OffsetDateTime for Cosmos diagnostics times (#5702)](https://github.com/Azure/azure-sdk-for-rust/commit/c23e82bc6d0cb6d21e3228d0c308bfb2ae34d438) - `2026-12-03T13:08:03Z` - Tomas Varon (@tvaron3) - PR: [Use OffsetDateTime for Cosmos diagnostics times](https://github.com/Azure/azure-sdk-for-rust/pull/5702)
- [Sync eng/common directory with azure-sdk-tools for PR 17698 (#5699)](https://github.com/Azure/azure-sdk-for-rust/commit/ff9455310672df26fd5fbc2e1fb2be93ddf32007) - `2026-12-03T01:15:38Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17698](https://github.com/Azure/azure-sdk-for-rust/pull/5699)
- [Prepare Cosmos 1.1.0 release (#5696)](https://github.com/Azure/azure-sdk-for-rust/commit/ae748ad69f4d4a8b01e3d6f193deca6c7cc293af) - `2026-12-02T23:35:13Z` - Tomas Varon (@tvaron3) - PR: [Prepare Cosmos 1.1.0 release](https://github.com/Azure/azure-sdk-for-rust/pull/5696)
- [Sync eng/common directory with azure-sdk-tools for PR 17788 (#5697)](https://github.com/Azure/azure-sdk-for-rust/commit/9b85928bfc852efa3d19119112d0756296cd33c9) - `2026-12-02T21:10:09Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17788](https://github.com/Azure/azure-sdk-for-rust/pull/5697)
- [fix(eventhubs): reject claims with an ETag for an absent key (#5692)](https://github.com/Azure/azure-sdk-for-rust/commit/516c558d33482158dab6edb62397d6599db678ae) - `2026-12-02T20:18:54Z` - Johnathan W (@j7nw4r) - PR: [fix(eventhubs): reject claims with an ETag for an absent key](https://github.com/Azure/azure-sdk-for-rust/pull/5692)

### MicrosoftDocs/azure-monitor-docs (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #5885 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/0db929b2d677aab76090557f225805a9d68c8f04) - `2026-12-03T13:03:51Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Clarify DCE limitations for Azure Monitor Agent on Windows clients (#…](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/0a16bed21aeaa1facb47a609d21d20148bd20d53) - `2026-12-03T10:38:28Z` - shayoniseth (@shayoniseth)
- [Add Azure DocumentDB reliability recommendations (#5880)](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/d27a698601ffb4d4084b251560b82b81bc1db2b4) - `2026-12-03T08:52:15Z` - Ira Zotova (@ikhapova)
- [Merge pull request #5883 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/b1d6abba46282353db6543ae910ea46f410e12ed) - `2026-12-03T07:03:24Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #5881 from ikhapova/ikhapova/advisor-missing-learn…](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/a95507e6de42c711a7977839aa30f87ddfcb1f65) - `2026-12-03T02:31:52Z` - prmerger-automator[bot] (@prmerger-automator[bot])

### microsoft/entrabot (8 commit(s), signal 93)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #185 from microsoft/ci/docs-deploy-retry](https://github.com/microsoft/entrabot/commit/04532de27e9780b1927f94c2a9aa4d01d7f3d1a0) - `2026-12-02T23:33:32Z` - Brandon Werner (@brandwe) - PR: [CI: wait and retry once when deploying the docs to Pages](https://github.com/microsoft/entrabot/pull/185)
- [CI: wait and retry once when deploying the docs to Pages](https://github.com/microsoft/entrabot/commit/164dd763d863ea230718c7e40d18170226f2d994) - `2026-12-02T21:33:55Z` - B. Brandon Werner (@brandwe) - PR: [CI: wait and retry once when deploying the docs to Pages](https://github.com/microsoft/entrabot/pull/185)
- [Merge pull request #184 from microsoft/ci/pages-artifact-v4](https://github.com/microsoft/entrabot/commit/71cfe98c54eff8461a3ed8737413b857003a8247) - `2026-12-02T21:23:21Z` - Brandon Werner (@brandwe) - PR: [CI: use Pages upload v4.0.0, which the pinned deploy action can read](https://github.com/microsoft/entrabot/pull/184)
- [CI: use Pages upload v4.0.0, which the pinned deploy action can read](https://github.com/microsoft/entrabot/commit/2912643bc3235c9299836e6cb7955dd0dfc6e260) - `2026-12-02T20:33:47Z` - B. Brandon Werner (@brandwe) - PR: [CI: use Pages upload v4.0.0, which the pinned deploy action can read](https://github.com/microsoft/entrabot/pull/184)
- [Merge pull request #183 from microsoft/ci/pin-pages-artifact](https://github.com/microsoft/entrabot/commit/622ad19999140e505e9099ac81500d8e8768130b) - `2026-12-02T20:29:06Z` - Brandon Werner (@brandwe) - PR: [CI: move the Pages upload to a release that pins its own inner action](https://github.com/microsoft/entrabot/pull/183)

### microsoft/MultiAgent-Accelerator (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #18 from microsoft/dependabot/github_actions/githu…](https://github.com/microsoft/MultiAgent-Accelerator/commit/0ae3203827b3877f0b31ad53b612bf450d772d59) - `2026-12-02T16:18:12Z` - Ana María López Moreno (@darkanita) - PR: [Bump the github-actions group across 1 directory with 6 updates](https://github.com/microsoft/MultiAgent-Accelerator/pull/18)
- [Merge pull request #6 from microsoft/dependabot/pip/web_ui/requests-2…](https://github.com/microsoft/MultiAgent-Accelerator/commit/a4bf675ec4754a9e39d4865d1422c0424b70699d) - `2026-12-02T16:17:54Z` - Ana María López Moreno (@darkanita) - PR: [Bump requests from 2.32.3 to 2.33.0 in /web_ui](https://github.com/microsoft/MultiAgent-Accelerator/pull/6)
- [Merge branch 'main' into dependabot/pip/web_ui/requests-2.33.0](https://github.com/microsoft/MultiAgent-Accelerator/commit/fc6fc2546ef5ed3c4d37723f18f21fc255cd67d7) - `2026-12-02T16:17:14Z` - Ana María López Moreno (@darkanita) - PR: [Bump requests from 2.32.3 to 2.33.0 in /web_ui](https://github.com/microsoft/MultiAgent-Accelerator/pull/6)
- [Merge remote-tracking branch 'origin/main' into dependabot/github_act…](https://github.com/microsoft/MultiAgent-Accelerator/commit/1dc9e4120536afe91d9aa289fab3267aa521fb9a) - `2026-12-02T16:16:52Z` - darkanita (@darkanita) - PR: [Bump the github-actions group across 1 directory with 6 updates](https://github.com/microsoft/MultiAgent-Accelerator/pull/18)
- [Merge pull request #5 from microsoft/dependabot/pip/web_ui/streamlit-…](https://github.com/microsoft/MultiAgent-Accelerator/commit/59568d69b08455d0bd1795228afc6266fc7747d3) - `2026-12-02T16:15:45Z` - Ana María López Moreno (@darkanita) - PR: [Bump streamlit from 1.39.0 to 1.54.0 in /web_ui](https://github.com/microsoft/MultiAgent-Accelerator/pull/5)

### microsoft/aspire-samples (7 commit(s), signal 47)

Tags: `docs, human-authored`

- [Build(deps-dev): Bump cross-spawn in /samples/python-script (#2285)](https://github.com/microsoft/aspire-samples/commit/0612e73a89f3bae4c33c2b838e276be89c6f76d8) - `2026-12-03T15:42:43Z` - dependabot[bot] (@dependabot[bot]) - PR: [Build(deps-dev): Bump cross-spawn from 7.0.6 to 7.1.2 in /samples/python-script](https://github.com/microsoft/aspire-samples/pull/2285)
- [aspire-with-azure-functions: claim photo intake with one trace per up…](https://github.com/microsoft/aspire-samples/commit/c98028cbd150e79b301fffa01e8bd55d7a285677) - `2026-12-03T15:20:10Z` - David Pine (@IEvangelist) - PR: [aspire-with-azure-functions: claim photo intake with one trace per upload across a blob-triggered function](https://github.com/microsoft/aspire-samples/pull/2253)
- [Add CONTRIBUTING.md with the sample quality bar (#2238)](https://github.com/microsoft/aspire-samples/commit/6b9ac027bc54bfa8b2bb2d30483db2d7209c093d) - `2026-12-03T15:15:57Z` - David Pine (@IEvangelist) - PR: [Add CONTRIBUTING.md with the sample quality bar](https://github.com/microsoft/aspire-samples/pull/2238)
- [Build(deps-dev): Bump cross-spawn (#2284)](https://github.com/microsoft/aspire-samples/commit/19485c1344dc5cd5383dd269583d88e0c41d1c3d) - `2026-12-03T07:50:26Z` - dependabot[bot] (@dependabot[bot]) - PR: [Build(deps-dev): Bump cross-spawn from 7.0.6 to 7.1.2 in /samples/terminals/basics-typescript](https://github.com/microsoft/aspire-samples/pull/2284)
- [Bump Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs from 6…](https://github.com/microsoft/aspire-samples/commit/06079ab6bf8517b33feea699c89935faa7cc2084) - `2026-12-03T07:34:48Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs from 6.8.2 to 6.8.3](https://github.com/microsoft/aspire-samples/pull/2280)

### microsoft/finops-toolkit (7 commit(s), signal 82)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [feat(devops): Run pr-sweep and pr-loop without approval prompts (#2464)](https://github.com/microsoft/finops-toolkit/commit/7ea11b7bbd4225952168d7ada1ba4782d3524d59) - `2026-12-03T15:03:21Z` - Michael Flanakin (@flanakin) - PR: [feat(devops): Run pr-sweep and pr-loop without approval prompts](https://github.com/microsoft/finops-toolkit/pull/2464)
- [feat(finops-hub): Add support for new price sheet schemas (#2318)](https://github.com/microsoft/finops-toolkit/commit/b7d348ebb73e1796fe442686b1bd53b7f635faf2) - `2026-12-03T15:03:15Z` - Michael Flanakin (@flanakin) - PR: [feat(finops-hub): Add support for new price sheet schemas](https://github.com/microsoft/finops-toolkit/pull/2318)
- [fix(finops-hub): Grant Data Factory Fabric admin and warn on storage …](https://github.com/microsoft/finops-toolkit/commit/120da4214b73045b91d0874c5190682446455ad9) - `2026-12-03T12:05:19Z` - Michael Flanakin (@flanakin) - PR: [fix(finops-hub): Grant Data Factory Fabric admin and warn on storage firewall](https://github.com/microsoft/finops-toolkit/pull/2366)
- [[Open Data] Update commitment discount eligibility (November 2026) (#…](https://github.com/microsoft/finops-toolkit/commit/f7f6b9e33b44962c400d44c91bb42aac03529e37) - `2026-12-03T10:48:58Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [[Open Data] Update commitment discount eligibility (November 2026)](https://github.com/microsoft/finops-toolkit/pull/2460)
- [[Open Data] Update instance size flexibility ratios (November 2026) (…](https://github.com/microsoft/finops-toolkit/commit/c91b1f0f63c9213e978d711e3bea477361bff0f5) - `2026-12-03T10:48:54Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [[Open Data] Update instance size flexibility ratios (November 2026)](https://github.com/microsoft/finops-toolkit/pull/2459)

### Azure/azure-sdk-for-python (7 commit(s), signal 132)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure-ai-agentserver-responses_2.5.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-agentserver-responses_2.5.0b1) - `2026-12-02T18:30:03Z`
- Release: [azure-ai-agentserver-invocations_1.4.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-agentserver-invocations_1.4.0b1) - `2026-12-02T18:29:41Z`
- Release: [azure-ai-agentserver-core_2.4.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-ai-agentserver-core_2.4.0b1) - `2026-12-02T17:12:58Z`
- [[azure-ai-ml] Keep job download outputs inside the download folder (#…](https://github.com/Azure/azure-sdk-for-python/commit/d56b426c72b14c18a017e8845762c72d7123ebb4) - `2026-12-03T14:59:48Z` - Swarup Chanda (@swarupecenits) - PR: [[azure-ai-ml] Keep job download outputs inside the download folder](https://github.com/Azure/azure-sdk-for-python/pull/50194)
- [Sync eng/common for Tools PR 17698 (#50226)](https://github.com/Azure/azure-sdk-for-python/commit/7a5afb02feefaa1471024ff292941d961e538143) - `2026-12-03T01:47:19Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17698](https://github.com/Azure/azure-sdk-for-python/pull/50226)
- [fix(eventhub): accept bare proxy hosts in async WebSocket connections…](https://github.com/Azure/azure-sdk-for-python/commit/fc299133cbc49ecc59acb0772c2fb6fcd8fe6aaf) - `2026-12-02T23:55:02Z` - Johnathan W (@j7nw4r) - PR: [fix(eventhub): accept bare proxy hosts in async WebSocket connections](https://github.com/Azure/azure-sdk-for-python/pull/50216)
- [[Search] Add live-validated November preview samples and recordings (…](https://github.com/Azure/azure-sdk-for-python/commit/cd74172428c91699eb8edc98fd71663d7f724b98) - `2026-12-02T23:21:18Z` - hillarykhuu (@hillarykhuu) - PR: [[Search] Add live-validated November preview samples and recordings](https://github.com/Azure/azure-sdk-for-python/pull/50040)
- [Sync eng/common for Tools PR 17788 (#50221)](https://github.com/Azure/azure-sdk-for-python/commit/9ab36fe4803f505a7d6d3a6516eecf6de4564fe3) - `2026-12-02T21:10:22Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17788](https://github.com/Azure/azure-sdk-for-python/pull/50221)

### MicrosoftDocs/dynamics365smb-devitpro-pb (7 commit(s), signal 82)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/d2e47261430c2e45c84c0923c5ef586461bba7d5) - `2026-12-03T13:03:27Z` - Learn Build Service GitHub App
- [Merge pull request #8193 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/1618abebc3a487ee7951719ad0813485877fbf09) - `2026-12-03T13:02:40Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Revise readiness document for partners (#8191)](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/84e34643ffa3b01c26154bfd3f60545a6d9bc864) - `2026-12-03T12:57:02Z` - RyomMaya (@RyomMaya)
- [Document AI model rollout for agents and managed resources (#8189)](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/0af5bbe9164c0df45fe26e1288b9ddd0d49ec8db) - `2026-12-03T12:52:10Z` - Susanne Windfeld Pedersen (@SusanneWindfeldPedersen)
- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/90952459413658e03d6d8fb14ff00620f9d17c87) - `2026-12-02T13:03:42Z` - Learn Build Service GitHub App

### MicrosoftDocs/azure-docs-sdk-dotnet (7 commit(s), signal 82)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/6680996e61ad59aa3b29bc05ccf05ee343b21c5c) - `2026-12-03T06:12:06Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/e6878ccee74b6012a3ba5e926ab1b10256dbc1bc) - `2026-12-03T05:49:20Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/042728220b0e271bdd90ee1999a6f373dadb0e1d) - `2026-12-03T05:04:46Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/b59d8799d95e99d19e8804e6cb892f47448db799) - `2026-12-03T02:29:38Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/d738adffb3a474639542f2dc3093d3eefc97895c) - `2026-12-03T02:15:33Z` - docsreference@microsoft.com

### MicrosoftDocs/powerapps-docs (7 commit(s), signal 82)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/1c68cc9f33159b2b7d5a6cf75a58dca1b263dc38) - `2026-12-03T01:06:50Z` - Learn Build Service GitHub App
- [Merge pull request #12955 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/c49613a373debd981531208f06d27d3c974cedde) - `2026-12-03T01:04:58Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Download app source code using PowerShell command (#12950)](https://github.com/MicrosoftDocs/powerapps-docs/commit/1f16dbbc0e56a518433c5c7f43beb25fc66d32ff) - `2026-12-03T00:25:58Z` - Jessica Lo (@jessicaszelo)
- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/026764b2d6295718416fe027f799be31cde2d841) - `2026-12-02T19:09:29Z` - Learn Build Service GitHub App
- [Merge pull request #12954 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/1b4e6e648ed2abf5fab951ea356044e64a12aff0) - `2026-12-02T19:06:26Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### microsoft/kiota-typescript (6 commit(s), signal 21)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [auto dependabot: bump @types/node from 26.6.10 to 26.6.11 (#2262)](https://github.com/microsoft/kiota-typescript/commit/1a6cccab3e5340f4fc9cb06d8f4d51a495602647) - `2026-12-03T14:40:26Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump @types/node from 26.6.10 to 26.6.11](https://github.com/microsoft/kiota-typescript/pull/2262)
- [auto dependabot: bump cross-spawn from 7.0.6 to 7.1.2 (#2261)](https://github.com/microsoft/kiota-typescript/commit/6f643eeed86ea0494080b8da25cbee9d666a5afe) - `2026-12-02T15:07:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump cross-spawn from 7.0.6 to 7.1.2](https://github.com/microsoft/kiota-typescript/pull/2261)
- [auto dependabot: bump undici and nx (#2246)](https://github.com/microsoft/kiota-typescript/commit/60171493140a03b7a315286ae57cdcf3e64d4718) - `2026-12-02T14:53:02Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump undici and nx](https://github.com/microsoft/kiota-typescript/pull/2246)
- [auto dependabot: bump the vitest group with 4 updates (#2258)](https://github.com/microsoft/kiota-typescript/commit/56e6cce462750d8c926f0650c0b814340428a95e) - `2026-12-02T14:38:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump the vitest group with 4 updates](https://github.com/microsoft/kiota-typescript/pull/2258)
- [auto dependabot: bump @types/node from 26.6.6 to 26.6.10 (#2259)](https://github.com/microsoft/kiota-typescript/commit/9d0c78b74eb62fe4862cb270eeb8cbd8cede088a) - `2026-12-02T14:38:28Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump @types/node from 26.6.6 to 26.6.10](https://github.com/microsoft/kiota-typescript/pull/2259)

### dotnet/msbuild (6 commit(s), signal 46)

Tags: `docs, human-authored`

- [Extract links and fix filters in Untar, add ownership to TarDirectory…](https://github.com/dotnet/msbuild/commit/4bb18e6d1059f58a327b291b33e56d38b90305aa) - `2026-12-03T14:14:12Z` - Viktor Hofer (@ViktorHofer) - PR: [Extract links and fix filters in Untar, add ownership to TarDirectory](https://github.com/dotnet/msbuild/pull/15747)
- [Improve array pooling on .NET Framework (#15665)](https://github.com/dotnet/msbuild/commit/b343ad8f140d93e9948a0ec0a8b37efe6299c18d) - `2026-12-03T11:08:52Z` - Dustin Campbell (@DustinCampbell) - PR: [Improve array pooling on .NET Framework](https://github.com/dotnet/msbuild/pull/15665)
- [Fix MSBuild Server failure when loading input results caches on a reu…](https://github.com/dotnet/msbuild/commit/455f9981c700b94333a9e0639535356070b1aca7) - `2026-12-03T10:35:55Z` - Jan Provazník (@JanProvaznik) - PR: [Fix MSBuild Server failure when loading input results caches on a reused BuildManager](https://github.com/dotnet/msbuild/pull/15700)
- [[main] Update dependencies from dotnet/roslyn (#15719)](https://github.com/dotnet/msbuild/commit/ac008eefc7debdfe4ebee162e443eef420897843) - `2026-12-03T09:26:13Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/roslyn](https://github.com/dotnet/msbuild/pull/15719)
- [[main] Update dependencies from dotnet/arcade (#15717)](https://github.com/dotnet/msbuild/commit/8e59703e3579f0817cb96374db7214bea164ee87) - `2026-12-03T08:37:52Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/msbuild/pull/15717)

### dotnet/efcore (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Implement changes from API review (#39888)](https://github.com/dotnet/efcore/commit/c2a1a1cb8ae7ccb4747e3f2c8c975e64f23156eb) - `2026-12-03T12:31:53Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Implement changes from API review](https://github.com/dotnet/efcore/pull/39888)
- [Document CLI configuration trust boundary (#39909)](https://github.com/dotnet/efcore/commit/f003b0f712b7455011fc7336d9ec6db7f21f730d) - `2026-12-03T12:31:02Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Document dotnet ef configuration trust boundary](https://github.com/dotnet/efcore/pull/39909)
- [Remove Will from CODEOWNERS for .agents and benchmark (#39907)](https://github.com/dotnet/efcore/commit/7b48a650bb27e61f7402b2536a2073fbd599365e) - `2026-12-03T12:30:37Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Remove Will from CODEOWNERS for .agents and benchmark](https://github.com/dotnet/efcore/pull/39907)
- [Generate a deterministic model ID for compiled models (#39856)](https://github.com/dotnet/efcore/commit/278afdb0aa4b8789c89991d5bec199a62766dbd9) - `2026-12-03T06:16:20Z` - Robbie Groenewoudt (@rgroenewoudt) - PR: [Generate a deterministic model ID for compiled models](https://github.com/dotnet/efcore/pull/39856)
- [Look for IDesignTimeServices in target assembly (#39899)](https://github.com/dotnet/efcore/commit/8ede7bf8b5e30700a0a352d235db5863ff81634b) - `2026-12-03T02:23:38Z` - Manish Kumar (@Manish-1kumar) - PR: [Look for IDesignTimeServices in target assembly](https://github.com/dotnet/efcore/pull/39899)

### Azure-Samples/Legacy-Modernization-Agents (6 commit(s), signal 91)

Tags: `human-authored, product:Azure AI, product:Microsoft Graph, release-language, samples, watchlist`

- [Merge pull request #239 from Azure-Samples/feat/starforge-assisted-gr…](https://github.com/Azure-Samples/Legacy-Modernization-Agents/commit/dcd149981c6df0aba80311a9060044a1149df2e1) - `2026-12-03T09:58:31Z` - Gustav Kaleta (@gkaleta) - PR: [feat: Starforge .NET parser, teach-parser loop, assisted conversion gate, and graph-enabled Chat/MCP](https://github.com/Azure-Samples/Legacy-Modernization-Agents/pull/239)
- [test: normalize TestEstate paths for Windows separator compatibility](https://github.com/Azure-Samples/Legacy-Modernization-Agents/commit/2bf0a94805f0c60439b5c379c5a54ffbe512beea) - `2026-12-03T09:45:12Z` - Gustav Kaleta (@gkaleta) - PR: [feat: Starforge .NET parser, teach-parser loop, assisted conversion gate, and graph-enabled Chat/MCP](https://github.com/Azure-Samples/Legacy-Modernization-Agents/pull/239)
- [fix: address PR 239 Windows CI, CodeQL, Code Quality, and Copilot rev…](https://github.com/Azure-Samples/Legacy-Modernization-Agents/commit/7873d8548508efa2c5c85e3fbf6a74713db20289) - `2026-12-03T09:33:58Z` - Gustav Kaleta (@gkaleta) - PR: [feat: Starforge .NET parser, teach-parser loop, assisted conversion gate, and graph-enabled Chat/MCP](https://github.com/Azure-Samples/Legacy-Modernization-Agents/pull/239)
- [docs: add Quick Start workflow colors, teach-parser demo GIF, and Doc…](https://github.com/Azure-Samples/Legacy-Modernization-Agents/commit/9bec988fe8ef4ca67693979fc746b49e30c90957) - `2026-12-03T09:01:22Z` - Gustav Kaleta (@gkaleta) - PR: [feat: Starforge .NET parser, teach-parser loop, assisted conversion gate, and graph-enabled Chat/MCP](https://github.com/Azure-Samples/Legacy-Modernization-Agents/pull/239)
- [Add EstateReadiness snapshot, graph-enabled Chat/MCP, MIT copybooks, …](https://github.com/Azure-Samples/Legacy-Modernization-Agents/commit/ba18b62a47b20ccf1277d682e3da6d7ee35afb89) - `2026-12-02T18:02:15Z` - Gustav Kaleta (@gkaleta) - PR: [feat: Starforge .NET parser, teach-parser loop, assisted conversion gate, and graph-enabled Chat/MCP](https://github.com/Azure-Samples/Legacy-Modernization-Agents/pull/239)

### microsoft/kiota-ruby (6 commit(s), signal 31)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #239 from microsoft/dependabot/github_actions/ruby…](https://github.com/microsoft/kiota-ruby/commit/8c05a0cbd5cd85599d3da0c409dfabe77060e630) - `2026-12-03T07:01:25Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump ruby/setup-ruby from 1.344.0 to 1.345.0](https://github.com/microsoft/kiota-ruby/pull/239)
- [build(deps): bump ruby/setup-ruby from 1.344.0 to 1.345.0](https://github.com/microsoft/kiota-ruby/commit/a9c4a7846b058335097cd267fa5c91228eb16065) - `2026-12-03T03:25:11Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump ruby/setup-ruby from 1.344.0 to 1.345.0](https://github.com/microsoft/kiota-ruby/pull/239)
- [Merge pull request #238 from microsoft/dependabot/bundler/components/…](https://github.com/microsoft/kiota-ruby/commit/e6a22c605f121335b76c471f2b86ebb8f3e54f82) - `2026-12-02T10:38:17Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): update json requirement from >= 2.6.3, < 3.2.0 to >= 2.6.3, < 3.3.0 in /components/serialization/multipart](https://github.com/microsoft/kiota-ruby/pull/238)
- [Merge pull request #237 from microsoft/dependabot/bundler/components/…](https://github.com/microsoft/kiota-ruby/commit/321d6f6f86ea1ee4148145f144828113287799d9) - `2026-12-02T10:38:05Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): update json requirement from >= 2.6.3, < 3.2.0 to >= 2.6.3, < 3.3.0 in /components/serialization/json](https://github.com/microsoft/kiota-ruby/pull/237)
- [Merge pull request #235 from microsoft/dependabot/github_actions/ruby…](https://github.com/microsoft/kiota-ruby/commit/2e8719c19ac31fe65873d1d228bf2937f3fb7ae1) - `2026-12-02T10:37:27Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump ruby/setup-ruby from 1.343.0 to 1.344.0](https://github.com/microsoft/kiota-ruby/pull/235)

### aspnet/AzureSignalR-samples (6 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump glob in /samples/ServerlessChatWithAuth/v4-model (#388)](https://github.com/aspnet/AzureSignalR-samples/commit/cc6d09f490f9e70d4cd830cf9760a92850ee6e99) - `2026-12-03T06:03:37Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump glob from 14.0.4 to 14.0.7 in /samples/ServerlessChatWithAuth/v4-model](https://github.com/aspnet/AzureSignalR-samples/pull/388)
- [Bump minimatch and rimraf (#386)](https://github.com/aspnet/AzureSignalR-samples/commit/e4d64e14aa0a3b2b6efa776a4afeb48069ee83b8) - `2026-12-03T05:36:02Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump minimatch and rimraf in /samples/QuickStartServerless/javascript/v4-programming-model](https://github.com/aspnet/AzureSignalR-samples/pull/386)
- [Bump ws from 7.5.11 to 7.5.14 in /samples/Whiteboard/MCPServer (#390)](https://github.com/aspnet/AzureSignalR-samples/commit/38555acb6a1004d580e0a52d663ea96f1b898ff1) - `2026-12-03T05:35:35Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump ws from 7.5.11 to 7.5.14 in /samples/Whiteboard/MCPServer](https://github.com/aspnet/AzureSignalR-samples/pull/390)
- [Bump cross-spawn from 7.0.6 to 7.1.2 in /samples/Whiteboard/MCPServer…](https://github.com/aspnet/AzureSignalR-samples/commit/a6e0a3f9606c5f8fa589adb1f8351eb4bd0bf1ff) - `2026-12-03T05:34:52Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump cross-spawn from 7.0.6 to 7.1.2 in /samples/Whiteboard/MCPServer](https://github.com/aspnet/AzureSignalR-samples/pull/392)
- [Bump fast-xml-parser in /samples/EventGridIntegration/javascript (#391)](https://github.com/aspnet/AzureSignalR-samples/commit/f485b40bcfef35bb245aa5ee11a55e4779f42fcb) - `2026-12-03T05:32:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump fast-xml-parser from 5.12.0 to 5.12.1 in /samples/EventGridIntegration/javascript](https://github.com/aspnet/AzureSignalR-samples/pull/391)

### Azure/homebrew-azd (6 commit(s), signal 91)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.40.1-daily.7137464](https://github.com/Azure/homebrew-azd/commit/e888e7e402d081a3fa0848227099f4d3964c63b0) - `2026-12-03T03:26:30Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.40.1-daily.7137427](https://github.com/Azure/homebrew-azd/commit/76915ffbeadb5c33bf7e6119ecdae0d9c10c4bc9) - `2026-12-03T03:13:03Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.40.1-daily.7136756](https://github.com/Azure/homebrew-azd/commit/ecccc003f60260ee6932ccbb58666c431dadb83a) - `2026-12-03T00:30:41Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.40.1-daily.7136585](https://github.com/Azure/homebrew-azd/commit/bc88c94ed8cc737f355cb4212aa979cda9ec5639) - `2026-12-02T23:51:40Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.40.1](https://github.com/Azure/homebrew-azd/commit/3ef2c097f7ddd2e9a3b2f28fa48313017b1a6f92) - `2026-12-02T21:40:47Z` - azure-sdk (@azure-sdk)

### microsoftgraph/msgraph-snippets-typescript (6 commit(s), signal 21)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #458 from microsoftgraph/dependabot/npm_and_yarn/c…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/57ee2040c7af68d9765f78da7298e3282af7cb66) - `2026-12-03T03:17:22Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump cross-spawn from 7.0.6 to 7.1.2](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/458)
- [Bump cross-spawn from 7.0.6 to 7.1.2](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/6313ead31e370cf7c0d931d5dc41b89cd101cc9a) - `2026-12-03T03:16:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump cross-spawn from 7.0.6 to 7.1.2](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/458)
- [Merge pull request #455 from microsoftgraph/dependabot/npm_and_yarn/t…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/9b653aaba1f2d760ad8df7b628371a6b6af735cd) - `2026-12-03T02:59:32Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump @types/node from 26.6.6 to 26.6.11](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/455)
- [Merge pull request #456 from microsoftgraph/dependabot/npm_and_yarn/t…](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/394142e90031392d111da4daebf622e589c7c0bd) - `2026-12-03T02:59:08Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump typescript-eslint from 8.72.2 to 8.74.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/456)
- [Bump typescript-eslint from 8.72.2 to 8.74.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/commit/0baa3cb2bf74c24a741b802002dbcf5a4fcdc4b0) - `2026-12-03T02:58:35Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump typescript-eslint from 8.72.2 to 8.74.0](https://github.com/microsoftgraph/msgraph-snippets-typescript/pull/456)

### MicrosoftDocs/azure-docs-sdk-python (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/166d1faae7ddfdd985e8358c45dd44fefa7b83ed) - `2026-12-03T00:29:36Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/a0f0ad2d0379184111e198349a9d1f5e1c7e1e7a) - `2026-12-02T23:10:40Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/2ccc9081e0d0aca71b32f973b095f65f185f6a96) - `2026-12-02T21:12:41Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/26ae67b1c68864c49391073a6d8c014fe8ad823d) - `2026-12-02T18:55:29Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/9bfb3948f7f966a77fc4f0d93d73d69cc926d732) - `2026-12-02T18:51:33Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/Xandr-docs (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/81c4aed4f0573ff85469c379cd8b025dc2311e87) - `2026-12-02T21:57:13Z` - Learn Build Service GitHub App
- [Merge pull request #1555 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/c8de705c5e73072b52c6f85df01ca20e89b4012a) - `2026-12-02T21:56:43Z` - Rick Garitta (@rgaritta)
- [Update to existing Bidder & Supply facing docs (#1554)](https://github.com/MicrosoftDocs/Xandr-docs/commit/e63bb01a60dbfb32843643e7280fe631280ee6ff) - `2026-12-02T21:53:47Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/1caddc19509771ed3e8cafa473215032a7aa6b7b) - `2026-12-02T21:29:32Z` - Learn Build Service GitHub App
- [Merge pull request #1553 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/0c193f100e1347fdd3678cf911e9d1439ccf2958) - `2026-12-02T21:29:01Z` - Rick Garitta (@rgaritta)

### Azure-Samples/foundry-hosted-agents-workshop (5 commit(s), signal 90)

Tags: `human-authored, product:Azure AI, release-language, samples, watchlist`

- [Step 4: use plain wording for the main.py change (#37)](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/commit/21c8b27a5b53de51e10371105faa0e885dee099b) - `2026-12-03T14:05:49Z` - Pierre Malarme (@pmalarme) - PR: [Step 4: use plain wording for the main.py change](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/pull/37)
- [Align the Step 5 environment block with the workshop guide (#36)](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/commit/90f6b267e4248c95642daf5fbeabcc9102b3ada5) - `2026-12-03T06:47:07Z` - Pierre Malarme (@pmalarme) - PR: [Align the Step 5 environment block with the workshop guide](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/pull/36)
- [Step 5: retrieve destination facts with Foundry IQ through the toolbo…](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/commit/92b7f6db8fa7655e35dcbdd55f5cf5386c4dbcdd) - `2026-12-03T00:41:40Z` - Pierre Malarme (@pmalarme) - PR: [Step 5: retrieve destination facts with Foundry IQ through the toolbox](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/pull/35)
- [Merge pull request #34 from Azure-Samples/pmalarme-dependabot-templat…](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/commit/149a8819190199da94e16b7eda9fb2d6a28f9c96) - `2026-12-02T16:15:41Z` - Pierre Malarme (@pmalarme) - PR: [Prevent Dependabot version updates in workshop instances](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/pull/34)
- [Prevent Dependabot updates in workshop instances](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/commit/2244e283c0be620500a4b65a1620e93c1c9375dd) - `2026-12-02T15:58:31Z` - Pierre Malarme (@pmalarme) - PR: [Prevent Dependabot version updates in workshop instances](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/pull/34)

### microsoft/BuildXL (5 commit(s), signal 70)

Tags: `human-authored, samples, security`

- [Merged PR 980861: Init.cmd: install the credential provider only when…](https://github.com/microsoft/BuildXL/commit/3371c3be24feb2921c942272b4a648d15f3474aa) - `2026-12-03T00:52:00Z` - Oleksii Kononenko (@olkononenko)
- [Merged PR 980794: Upgrade minimatch](https://github.com/microsoft/BuildXL/commit/824f358a504f05828dbc575e5b3b8cea6061bbb5) - `2026-12-03T00:37:26Z` - Agency
- [Merged PR 980529: Classify locked copy destinations as infrastructure…](https://github.com/microsoft/BuildXL/commit/5635f0194e7cf822f884f9f70215d3641788be30) - `2026-12-03T00:22:37Z` - Michael Pysson (@mpysson)
- [Merged PR 980795: Upgrade Microsoft.IdentityModel packages to 8.23.0](https://github.com/microsoft/BuildXL/commit/338952b25b6103e08cabd94a884635d81e5da5a1) - `2026-12-02T20:32:56Z` - Agency
- [Merged PR 980439: [BlobDaemon] Match Content-Type extensions by exact…](https://github.com/microsoft/BuildXL/commit/999220be6e3096ff0c0c779f8414fbea2bf18da7) - `2026-12-02T18:51:41Z` - Oleksii Kononenko (@olkononenko)

### Azure/EdgeActionsSamples (5 commit(s), signal 120)

Tags: `human-authored, release, samples, watchlist`

- Release: [samples-34fb20c](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-34fb20c) - `2026-12-03T07:18:51Z`
- Release: [samples-e91cc2c](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-e91cc2c) - `2026-12-03T06:39:20Z`
- Release: [samples-513fbe6](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-513fbe6) - `2026-12-03T05:34:46Z`
- [Merge pull request #22 from Azure/antonzheng-microsoft-sample-runtime…](https://github.com/Azure/EdgeActionsSamples/commit/0a0e2641a7b6c2f9fa2ef32d4ab5171c850cdca1) - `2026-12-02T23:48:43Z` - Anton Zheng (@AntonZheng) - PR: [Validate samples with edgeaction CLI in CI](https://github.com/Azure/EdgeActionsSamples/pull/22)
- [Use latest edgeactiondev image](https://github.com/Azure/EdgeActionsSamples/commit/684a9e7a9ac2a02cbdbe2ab0e480e63fa96734ad) - `2026-12-02T22:29:30Z` - Anton Zheng (@antonzheng96) - PR: [Validate samples with edgeaction CLI in CI](https://github.com/Azure/EdgeActionsSamples/pull/22)
- [Drop KVM udev step](https://github.com/Azure/EdgeActionsSamples/commit/644bd290f7d9b8012cec5179b4d549f435810317) - `2026-12-02T22:28:41Z` - Anton Zheng (@antonzheng96) - PR: [Validate samples with edgeaction CLI in CI](https://github.com/Azure/EdgeActionsSamples/pull/22)
- [Use actions/checkout@v5](https://github.com/Azure/EdgeActionsSamples/commit/668f73bf3a1a390c05c72173886df495ba2bbba9) - `2026-12-02T22:27:22Z` - Anton Zheng (@antonzheng96) - PR: [Validate samples with edgeaction CLI in CI](https://github.com/Azure/EdgeActionsSamples/pull/22)
- [Add workflow to validate samples with edgeaction CLI](https://github.com/Azure/EdgeActionsSamples/commit/3fa2d3f459c2b9fa7d61dbd8f7a06fc1dc8a22b6) - `2026-12-02T22:17:44Z` - Anton Zheng (@antonzheng96) - PR: [Validate samples with edgeaction CLI in CI](https://github.com/Azure/EdgeActionsSamples/pull/22)

### microsoft/outlook-pst-rs (5 commit(s), signal 90)

Tags: `docs, human-authored, release-language, watchlist`

- [fix(ci): specify required Rust toolchain input (#97)](https://github.com/microsoft/outlook-pst-rs/commit/c27b280ae59b142f6c50b1c42ed9e79d84132732) - `2026-12-02T19:01:13Z` - Bill Avery (@wravery) - PR: [fix(ci): specify required Rust toolchain input](https://github.com/microsoft/outlook-pst-rs/pull/97)
- [chore(deps): bump actions/checkout from 6.1.0 to 7.0.1 (#66)](https://github.com/microsoft/outlook-pst-rs/commit/f364615e8a9d21e4a10ea6cd533249cdee34670d) - `2026-12-02T17:53:53Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump actions/checkout from 6.1.0 to 7.0.1](https://github.com/microsoft/outlook-pst-rs/pull/66)
- [chore(deps): bump rust-lang/crates-io-auth-action from 1.0.5 to 1.0.6…](https://github.com/microsoft/outlook-pst-rs/commit/e5d2f6603c73d3f3064bd0e62883b4cd3336b101) - `2026-12-02T17:53:05Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump rust-lang/crates-io-auth-action from 1.0.5 to 1.0.6](https://github.com/microsoft/outlook-pst-rs/pull/76)
- [Pin GitHub Actions to full-length commit SHAs (#73)](https://github.com/microsoft/outlook-pst-rs/commit/80d0f8c7d0acced3ce1b6cefc87dfc1c6bcafbe9) - `2026-12-02T17:51:55Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/outlook-pst-rs/pull/73)
- [chore(deps): bump MarcoIeni/release-plz-action from 0.5.129 to 0.5.14…](https://github.com/microsoft/outlook-pst-rs/commit/d7fe86721dd0e2ddb064abfd4c11f80fcfbd577a) - `2026-12-02T17:47:17Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump MarcoIeni/release-plz-action from 0.5.129 to 0.5.148](https://github.com/microsoft/outlook-pst-rs/pull/96)

### Azure/dacs (4 commit(s), signal 89)

Tags: `human-authored, release-language, samples, watchlist`

- [Merge pull request #208 from Azure/dependabot/github_actions/github-a…](https://github.com/Azure/dacs/commit/e751f4c6179347a95bef5dc8edde9d17ddbcce3b) - `2026-12-03T13:57:23Z` - Simon Croome (@croomes) - PR: [ci(deps): bump the github-actions group with 4 updates](https://github.com/Azure/dacs/pull/208)
- [Merge pull request #210 from Azure/fix-prereq-missing-nvme-mount](https://github.com/Azure/dacs/commit/42378483041e8cfd7bb9884cb6788ff5436111b1) - `2026-12-03T11:18:53Z` - Hrishikesh Kashyap (@Hrishikeshkashyap) - PR: [fix(prereq): warn when NVMe cache storage is unavailable](https://github.com/Azure/dacs/pull/210)
- [fix(prereq): warn when NVMe cache storage is unavailable](https://github.com/Azure/dacs/commit/a3aee19d0b3aab136449c32840531168c9810373) - `2026-12-03T10:37:22Z` - Hrishikesh Kashyap (@Hrishikeshkashyap) - PR: [fix(prereq): warn when NVMe cache storage is unavailable](https://github.com/Azure/dacs/pull/210)
- [Merge pull request #209 from Azure/dependabot/pip/dot-github/workflow…](https://github.com/Azure/dacs/commit/7bffa390224bd6729c84022526e392b0202ee258) - `2026-12-02T17:53:14Z` - Simon Croome (@croomes) - PR: [build(deps): bump the pip-version-updates group across 3 directories with 2 updates](https://github.com/Azure/dacs/pull/209)

### Azure/kars (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #640 from Azure/router-egress-fetch-dns-validation](https://github.com/Azure/kars/commit/8922de0227b1a1f77753997ea69b4ca86c637612) - `2026-12-03T13:42:42Z` - Pal Lakatos-Toth (@pallakatos) - PR: [router: validate resolved addresses for egress fetch](https://github.com/Azure/kars/pull/640)
- [Merge pull request #641 from Azure/deps-npm-advisories-2026-12](https://github.com/Azure/kars/commit/bb44fe75ac18b7098d449819ce5465a8248e7387) - `2026-12-03T13:42:17Z` - Pal Lakatos-Toth (@pallakatos) - PR: [deps: bump ws to 8.23.0 (GHSA-37g9-w4hg-h9qr)](https://github.com/Azure/kars/pull/641)
- [deps: bump ws to 8.23.0 (GHSA-37g9-w4hg-h9qr)](https://github.com/Azure/kars/commit/81788621cc84d817b58463fb271df814947bf151) - `2026-12-03T11:24:46Z` - pallakatos (@pallakatos) - PR: [deps: bump ws to 8.23.0 (GHSA-37g9-w4hg-h9qr)](https://github.com/Azure/kars/pull/641)
- [router: validate resolved addresses for egress fetch](https://github.com/Azure/kars/commit/2841c35888319136cbc8e8ff3c40de269bdc0611) - `2026-12-03T11:11:19Z` - pallakatos (@pallakatos) - PR: [router: validate resolved addresses for egress fetch](https://github.com/Azure/kars/pull/640)

### MicrosoftDocs/azure-docs-sdk-java (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/6f88d82fd171f68604370ad639f63001b0a7c22e) - `2026-12-03T09:35:57Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/c8d8c75610a6335db819a0ab078cca67344b53b6) - `2026-12-03T01:54:22Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/ed7ae03ab772b48b8c3e9543069839d1a68344b4) - `2026-12-02T23:43:01Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/d5fffc5087ef5afbc6f126605d24fa9ccfa0df8d) - `2026-12-02T22:24:52Z` - azure-sdk (@azure-sdk)

### Azure-Samples/portability-patterns-library (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Merge pull request #56 from Azure-Samples/dependabot/nuget/samples/Or…](https://github.com/Azure-Samples/portability-patterns-library/commit/68ddda45892de289c45f3e2d6703ff9204546ef4) - `2026-12-03T08:35:18Z` - Shriyansh Singh Sengar (@sshriyansh) - PR: [Bump Microsoft.Data.SqlClient from 7.1.2 to 8.0.0](https://github.com/Azure-Samples/portability-patterns-library/pull/56)
- [Merge pull request #55 from Azure-Samples/dependabot/nuget/samples/Or…](https://github.com/Azure-Samples/portability-patterns-library/commit/945763e9ca9d0bb63006a005e8d308bf787d3314) - `2026-12-03T08:18:57Z` - Shriyansh Singh Sengar (@sshriyansh) - PR: [Bump the nuget group with 1 update](https://github.com/Azure-Samples/portability-patterns-library/pull/55)
- [Bump Microsoft.Data.SqlClient from 7.1.2 to 8.0.0](https://github.com/Azure-Samples/portability-patterns-library/commit/b02520e9f0d3f8765024be99eeefa1420a57e3fc) - `2026-12-03T04:27:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.Data.SqlClient from 7.1.2 to 8.0.0](https://github.com/Azure-Samples/portability-patterns-library/pull/56)
- [Bump the nuget group with 1 update](https://github.com/Azure-Samples/portability-patterns-library/commit/2b4318229b964390dc272caac014a1e276f824e7) - `2026-12-03T04:27:06Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the nuget group with 1 update](https://github.com/Azure-Samples/portability-patterns-library/pull/55)

### MicrosoftDocs/azure-docs-sdk-node (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/df4650eed8817beda79f01ac31efb6a392867a33) - `2026-12-03T06:04:12Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/9372cf73c4172c18673df6110abf03d2bf2eee8f) - `2026-12-03T01:39:07Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/20d21f84dea7f3a3723a3a5020070ce85013ef91) - `2026-12-02T23:09:36Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/3ab98090bd27edd83c9c24d9d219d8ff031b454b) - `2026-12-02T19:03:08Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk-for-go (4 commit(s), signal 119)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [sdk/resourcemanager/dataprotection/armdataprotection/v4.3.0](https://github.com/Azure/azure-sdk-for-go/releases/tag/sdk/resourcemanager/dataprotection/armdataprotection/v4.3.0) - `2026-12-03T05:56:28Z`
- [[AutoPR sdk-resourcemanager/dataprotection/armdataprotection]-generat…](https://github.com/Azure/azure-sdk-for-go/commit/3cdc0ffba9e65d2368ca2d3e8c4e011c53ff3355) - `2026-12-03T05:09:26Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR sdk-resourcemanager/dataprotection/armdataprotection]-generated-from-SDK Generation - Go-7128369](https://github.com/Azure/azure-sdk-for-go/pull/28126)
- [Sync eng/common for Tools PR 17698 (#28168)](https://github.com/Azure/azure-sdk-for-go/commit/f7cb2a104db20609dcf68f0de02f38759100a666) - `2026-12-03T01:23:46Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17698](https://github.com/Azure/azure-sdk-for-go/pull/28168)
- [Fix race in test (#28165)](https://github.com/Azure/azure-sdk-for-go/commit/fe7b7ebaece1bc14383c80a314f99c95870d32ef) - `2026-12-02T23:08:21Z` - Joel Hendrix (@jhendrixMSFT) - PR: [Fix race in test](https://github.com/Azure/azure-sdk-for-go/pull/28165)
- [Sync eng/common for Tools PR 17788 (#28164)](https://github.com/Azure/azure-sdk-for-go/commit/7aba8ba60934c2b3bcf5e03ec6b15df0a934b07e) - `2026-12-02T21:11:03Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17788](https://github.com/Azure/azure-sdk-for-go/pull/28164)

### dotnet/roslyn (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Replace path-separator checks in PlatformInformation with RuntimeInfo…](https://github.com/dotnet/roslyn/commit/eef62713f4ac1bd0a07310e85c23cf45135ea71b) - `2026-12-02T22:39:08Z` - Сабака Чабака (@sabaka-chabaka) - PR: [Replace path-separator checks in PlatformInformation with RuntimeInformation.IsOSPlatform](https://github.com/dotnet/roslyn/pull/86628)
- [Stop scanning preceding siblings in SyntaxNavigator.GetNextToken/GetP…](https://github.com/dotnet/roslyn/commit/3b97f1916f6b909b5534224aea0659ee52e9672b) - `2026-12-02T19:36:42Z` - X6m (@X6M-Work) - PR: [Stop scanning preceding siblings in SyntaxNavigator.GetNextToken/GetPreviousToken](https://github.com/dotnet/roslyn/pull/86352)
- [Clarify when to split data-driven tests (#86667)](https://github.com/dotnet/roslyn/commit/007d4964548ab41fadcf3e2944fac5916559dafa) - `2026-12-02T18:43:16Z` - Joey Robichaud (@JoeRobich) - PR: [Clarify when to split data-driven tests](https://github.com/dotnet/roslyn/pull/86667)
- [Correct AI contributor guidance (#86674)](https://github.com/dotnet/roslyn/commit/8761305d0dfaabd27485ac056e11b59282796c68) - `2026-12-02T18:42:01Z` - Ankita Khera (@akhera99) - PR: [Correct AI contributor guidance](https://github.com/dotnet/roslyn/pull/86674)

### Azure/LogicAppsUX (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [fix(ci): pin GitHub Actions to immutable SHAs (#9781)](https://github.com/Azure/LogicAppsUX/commit/fdacd294aecd1fcd8548f3ff9a4bc43e94b49d8b) - `2026-12-02T21:45:14Z` - Krrish Mittal (@takyyon) - PR: [fix(ci): pin GitHub Actions to immutable SHAs](https://github.com/Azure/LogicAppsUX/pull/9781)
- [feat(vscode): add Azure DevOps WIF authentication (#9767)](https://github.com/Azure/LogicAppsUX/commit/93a4af133bb880706084875c0aaf494df1d7cc89) - `2026-12-02T21:43:01Z` - Brian Lam (@lambrianmsft) - PR: [feat(vscode): add Azure DevOps WIF authentication](https://github.com/Azure/LogicAppsUX/pull/9767)
- [chore(pr-explainer): target reusable PR-CI GitHub Environment (#9777)](https://github.com/Azure/LogicAppsUX/commit/ccf765c1ebb3a724f5ad18403ddc26f57031cb62) - `2026-12-02T16:36:26Z` - Krrish Mittal (@takyyon) - PR: [chore(pr-explainer): target reusable PR-CI GitHub Environment](https://github.com/Azure/LogicAppsUX/pull/9777)
- [fix(ci): disable setup-node package-manager-cache in PR explainer wor…](https://github.com/Azure/LogicAppsUX/commit/7843b19f555c4e5b500c6a8f4440b4e9b592f474) - `2026-12-02T15:22:24Z` - Krrish Mittal (@takyyon) - PR: [fix(ci): disable setup-node package-manager-cache in PR explainer workflow](https://github.com/Azure/LogicAppsUX/pull/9775)

### microsoft/SharePoint-Embedded-Samples (4 commit(s), signal 79)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #270 from microsoft/marcwindle-deprecate-mcp-sample](https://github.com/microsoft/SharePoint-Embedded-Samples/commit/4454ff2c917dcaf0b5761e6cd0cf1d1b64218a1a) - `2026-12-02T21:26:46Z` - Gregory Joseph (@gnjoseph) - PR: [Remove deprecated MCP sample and point to @microsoft/spe-mcp](https://github.com/microsoft/SharePoint-Embedded-Samples/pull/270)
- [Remove deprecated MCP sample implementation](https://github.com/microsoft/SharePoint-Embedded-Samples/commit/66290a4d9b3e41efcfb5f4b485f46ee210eaf407) - `2026-12-02T21:13:47Z` - Marc Windle (@marcwindle) - PR: [Remove deprecated MCP sample and point to @microsoft/spe-mcp](https://github.com/microsoft/SharePoint-Embedded-Samples/pull/270)
- [Deprecate legacy SPE MCP sample in favor of official server](https://github.com/microsoft/SharePoint-Embedded-Samples/commit/94412870c986863ae34969b99183c76b3e506262) - `2026-12-02T21:01:52Z` - Marc Windle (@marcwindle) - PR: [Remove deprecated MCP sample and point to @microsoft/spe-mcp](https://github.com/microsoft/SharePoint-Embedded-Samples/pull/270)
- [Fix Bruno OAuth callback and import guidance (#269)](https://github.com/microsoft/SharePoint-Embedded-Samples/commit/5e5985fb7743d3f5d9bd6c0cee59661c0ecfdcff) - `2026-12-02T17:23:13Z` - Alex Jordache (@therealAJ) - PR: [Fix Bruno OAuth callback and import guidance](https://github.com/microsoft/SharePoint-Embedded-Samples/pull/269)

### Azure-Samples/Apim-Samples (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Add preflight checks for AI model samples (#357)](https://github.com/Azure-Samples/Apim-Samples/commit/33662291c20a49a5719536c4dc10e66393f5b8f9) - `2026-12-02T21:15:21Z` - Simon Kurtz (@simonkurtz-MSFT) - PR: [Add preflight checks for AI model samples](https://github.com/Azure-Samples/Apim-Samples/pull/357)
- [Update AI models for inference-failover sample (#356)](https://github.com/Azure-Samples/Apim-Samples/commit/810f07ee2484ee5e9116c3b53fa422d8384b193f) - `2026-12-02T19:41:40Z` - Simon Kurtz (@simonkurtz-MSFT) - PR: [Update AI models for inference-failover sample](https://github.com/Azure-Samples/Apim-Samples/pull/356)
- [Bump coverage from 7.17.4 to 7.17.5 in the python-packages group (#354)](https://github.com/Azure-Samples/Apim-Samples/commit/e9194658f59867ae02f6595d531b6887b8be81e6) - `2026-12-02T19:25:29Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump coverage from 7.17.4 to 7.17.5 in the python-packages group](https://github.com/Azure-Samples/Apim-Samples/pull/354)
- [Bump the github-actions group with 4 updates (#355)](https://github.com/Azure-Samples/Apim-Samples/commit/5851e9a4ff34f8aa081b6f4313a03e8268c5bc09) - `2026-12-02T18:31:35Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 4 updates](https://github.com/Azure-Samples/Apim-Samples/pull/355)

### Azure-Samples/modernize-bootcamp (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Merge pull request #109 from Azure-Samples/sojorgensen/removestuff](https://github.com/Azure-Samples/modernize-bootcamp/commit/0d8d4dd0892d1fb36774285d6bed4d24a3f30b7f) - `2026-12-02T20:33:13Z` - Sophie Jorgensen (@sophiejorgensen) - PR: [Remove bundled application source and lab deployment workflows](https://github.com/Azure-Samples/modernize-bootcamp/pull/109)
- [Remove bundled application source and lab deployment workflows](https://github.com/Azure-Samples/modernize-bootcamp/commit/c090b20320c76032b1f5dd0f724fde1865cd2ff6) - `2026-12-02T20:31:05Z` - Sophie Jorgensen - PR: [Remove bundled application source and lab deployment workflows](https://github.com/Azure-Samples/modernize-bootcamp/pull/109)
- [Merge pull request #108 from Azure-Samples/sumit/modify-sql-hyperscale](https://github.com/Azure-Samples/modernize-bootcamp/commit/4eb98ce7259f16d27af569992fefe470cf26e6e5) - `2026-12-02T15:18:24Z` - Sumit Sengupta (@sumitsengupta) - PR: [Lab5 - remove skillable naming convention at the top](https://github.com/Azure-Samples/modernize-bootcamp/pull/108)
- [Lab5 - remove skillable naming convention at the top](https://github.com/Azure-Samples/modernize-bootcamp/commit/46a4786760b31ecb751ee513bd31f406fa0f97f0) - `2026-12-02T15:17:36Z` - sumitdatabase (@sumitdatabase) - PR: [Lab5 - remove skillable naming convention at the top](https://github.com/Azure-Samples/modernize-bootcamp/pull/108)

### MicrosoftDocs/windows-driver-docs (3 commit(s), signal 88)

Tags: `docs, human-authored, release-language, watchlist`

- [Revise technical support instructions for Partner Center (#3339)](https://github.com/MicrosoftDocs/windows-driver-docs/commit/9b24163ddfe7406961ccf9f362382b1fe49c3495) - `2026-12-03T15:54:24Z` - Cymoki (@Cymoki)
- [Merge pull request #3340 from jschultz-msft/user/joschult/user/jschul…](https://github.com/MicrosoftDocs/windows-driver-docs/commit/c8b09f0934c0adb85d809b54c896f0857ffeb1cf) - `2026-12-02T21:08:14Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update WinDbg December Release Notes](https://github.com/MicrosoftDocs/windows-driver-docs/commit/1d2d38aff2d37261c48615ed33dd93bf0c4d1c3d) - `2026-12-02T21:01:59Z` - John Schultz

### microsoft/kiota-python (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #944 from Muneer320/fix/retry-asctime-utc](https://github.com/microsoft/kiota-python/commit/5f084a59bb41cf716ebd7d69f547f2ef64aa81a0) - `2026-12-03T14:47:01Z` - Vincent Biret (@baywet) - PR: [fix(http): interpret asctime retry dates as UTC](https://github.com/microsoft/kiota-python/pull/944)
- [test(http): cover retry dates across timezones](https://github.com/microsoft/kiota-python/commit/1d5a9da663bdf50442109f1fcc3dc1cab13545fe) - `2026-12-02T22:30:16Z` - muneer320 (@Muneer320) - PR: [fix(http): interpret asctime retry dates as UTC](https://github.com/microsoft/kiota-python/pull/944)
- [fix(http): interpret asctime retry dates as UTC](https://github.com/microsoft/kiota-python/commit/f78f39a3153d33ec92589cb7575549cb62514247) - `2026-12-02T16:37:43Z` - muneer320 (@Muneer320) - PR: [fix(http): interpret asctime retry dates as UTC](https://github.com/microsoft/kiota-python/pull/944)

### MicrosoftDocs/dynamics365smb-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/b2e0c9423497aaf662cba8fcb43c05e167c463c1) - `2026-12-03T13:03:49Z` - Learn Build Service GitHub App
- [Merge pull request #5321 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/146200accebcb01db4c81a9e30e2b764743b02c1) - `2026-12-03T13:03:04Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update custom agent model rollout guidance (#5316)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/af4798d1c09d698291bb59b0a42ada8572fb760c) - `2026-12-03T12:47:08Z` - Susanne Windfeld Pedersen (@SusanneWindfeldPedersen)

### dotnet/docfx (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /templates (…](https://github.com/dotnet/docfx/commit/d31ef354109b8bd13ef7d76f6989f0538a0f98dd) - `2026-12-03T05:46:52Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /templates](https://github.com/dotnet/docfx/pull/11237)
- [deps: Update NuGet package dependencies (#11225)](https://github.com/dotnet/docfx/commit/c09972b1600971ae9cac0e45bbae40b38ec579ac) - `2026-12-03T05:31:32Z` - filzrev (@filzrev) - PR: [deps: Update NuGet package dependencies](https://github.com/dotnet/docfx/pull/11225)
- [fix(modern): Inactive tabs being hidden on PDF documentation (#11221)](https://github.com/dotnet/docfx/commit/3b74d1f6e3ef0ad74147aadebfd73b5dfa75a02a) - `2026-12-03T05:11:22Z` - ferafiks (@ferafiks) - PR: [fix(modern): Inactive tabs being hidden on PDF documentation](https://github.com/dotnet/docfx/pull/11221)

### microsoft/ai-regulatory-inspection-accelerator (3 commit(s), signal 43)

Tags: `human-authored, samples`

- [Merge pull request #71 from microsoft/dependabot/github_actions/githu…](https://github.com/microsoft/ai-regulatory-inspection-accelerator/commit/2af58e399410e7f83a78055ace2df12336be0ae5) - `2026-12-03T03:17:42Z` - M V Nishant (@nishantmv) - PR: [build(deps): bump the github-actions group with 4 updates](https://github.com/microsoft/ai-regulatory-inspection-accelerator/pull/71)
- [build(deps): bump the github-actions group with 4 updates](https://github.com/microsoft/ai-regulatory-inspection-accelerator/commit/3d4b7e253af30ccc8ad5d92b91b0181b8bc280de) - `2026-12-02T16:32:48Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the github-actions group with 4 updates](https://github.com/microsoft/ai-regulatory-inspection-accelerator/pull/71)
- [Merge pull request #70 from msftgits/action-pinning/pin-actions](https://github.com/microsoft/ai-regulatory-inspection-accelerator/commit/26f1b28e4cdad4872d8d89140a1581bf6fd18cab) - `2026-12-02T16:31:59Z` - Gauri-11-MS (@Gauri-11-MS) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/ai-regulatory-inspection-accelerator/pull/70)

### Azure/data-api-builder (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Fix Warehouse stored procedure metadata for quoted identifiers (#3949)](https://github.com/Azure/data-api-builder/commit/298bf2333aea6ee967fcedd0af2d7f87c5b5ce35) - `2026-12-03T02:17:54Z` - vadeveka (@vadeveka) - PR: [Fix Warehouse stored procedure metadata for quoted identifiers](https://github.com/Azure/data-api-builder/pull/3949)
- [Pin GitHub Actions to full-length commit SHAs (#3789)](https://github.com/Azure/data-api-builder/commit/7e7026677829f54922caacd13bda7c074fb78cad) - `2026-12-03T00:28:41Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure/data-api-builder/pull/3789)
- [Omit stored procedure defaults from MCP discovery (#3948)](https://github.com/Azure/data-api-builder/commit/baac2389eb51ad4c1e796b0e3625c6c47dfb21b8) - `2026-12-02T14:09:02Z` - Souvik Ghosh (@souvikghosh04) - PR: [Omit stored procedure defaults from MCP discovery](https://github.com/Azure/data-api-builder/pull/3948)

### Azure/azure-sdk-for-cpp (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17698 (#7586)](https://github.com/Azure/azure-sdk-for-cpp/commit/9369a37a581788df0cb68df4fe7b09f9e834ae62) - `2026-12-03T01:53:28Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17698](https://github.com/Azure/azure-sdk-for-cpp/pull/7586)
- [Sync eng/common for Tools PR 17788 (#7584)](https://github.com/Azure/azure-sdk-for-cpp/commit/419da1114cb92446d96146e1af39643814b02652) - `2026-12-02T21:11:09Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17788](https://github.com/Azure/azure-sdk-for-cpp/pull/7584)
- [fix(eventhubs): keep the sender on a server-busy rejection (#7333) (#…](https://github.com/Azure/azure-sdk-for-cpp/commit/ed86bacf6e8af9ad01a54ad613d2330e9934b89c) - `2026-12-02T20:18:52Z` - Johnathan W (@j7nw4r) - PR: [fix(eventhubs): keep the sender on a server-busy rejection (#7333)](https://github.com/Azure/azure-sdk-for-cpp/pull/7581)

### microsoftgraph/msgraph-sdk-go (3 commit(s), signal 88)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #1084 from microsoftgraph/release-please--branches…](https://github.com/microsoftgraph/msgraph-sdk-go/commit/166429dbdfeca972c2081a618cbf8d8ba28d3ea7) - `2026-12-03T01:27:51Z` - Peter Ombwa (@peombwa) - PR: [chore(main): release 1.108.0](https://github.com/microsoftgraph/msgraph-sdk-go/pull/1084)
- [chore(main): release 1.108.0](https://github.com/microsoftgraph/msgraph-sdk-go/commit/8a27e54088b3f66da3371bbf5fba7662e76ae392) - `2026-12-02T23:01:53Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(main): release 1.108.0](https://github.com/microsoftgraph/msgraph-sdk-go/pull/1084)
- [Merge pull request #1083 from microsoftgraph/v1.0/pipelinebuild/269961](https://github.com/microsoftgraph/msgraph-sdk-go/commit/0ae3ff2231b1f8d519b9d955859ec1d2615038b8) - `2026-12-02T23:01:06Z` - Peter Ombwa (@peombwa) - PR: [Generated  models and request builders](https://github.com/microsoftgraph/msgraph-sdk-go/pull/1083)

### microsoftgraph/msgraph-beta-sdk-java (3 commit(s), signal 88)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #1447 from microsoftgraph/release-please--branches…](https://github.com/microsoftgraph/msgraph-beta-sdk-java/commit/e920ad20477d24818c24460aa704e1c5bb25343e) - `2026-12-03T01:25:40Z` - Peter Ombwa (@peombwa) - PR: [chore(main): release 6.68.0](https://github.com/microsoftgraph/msgraph-beta-sdk-java/pull/1447)
- [chore(main): release 6.68.0](https://github.com/microsoftgraph/msgraph-beta-sdk-java/commit/5457317aecc213e431ed44851a7c90a38b45b709) - `2026-12-03T00:25:18Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(main): release 6.68.0](https://github.com/microsoftgraph/msgraph-beta-sdk-java/pull/1447)
- [Merge pull request #1446 from microsoftgraph/beta/pipelinebuild/269961](https://github.com/microsoftgraph/msgraph-beta-sdk-java/commit/917c98c173b78cf14617d3e22925d1ddad066f22) - `2026-12-03T00:24:13Z` - Peter Ombwa (@peombwa) - PR: [Generated beta models and request builders](https://github.com/microsoftgraph/msgraph-beta-sdk-java/pull/1446)

### dotnet/docs-actions (3 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump cross-spawn from 7.0.6 to 7.1.2 in /status-checker (#55)](https://github.com/dotnet/docs-actions/commit/ebbf0c8d70fd5bca06951d1914b1a615ef90a5b9) - `2026-12-03T01:22:56Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump cross-spawn from 7.0.6 to 7.1.2 in /status-checker](https://github.com/dotnet/docs-actions/pull/55)
- [Bump cross-spawn from 7.0.6 to 7.1.2 in /ops-build-reporter (#54)](https://github.com/dotnet/docs-actions/commit/3e96eccfed78ad9fbcca0fc12f700288ad860525) - `2026-12-03T01:17:05Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump cross-spawn from 7.0.6 to 7.1.2 in /ops-build-reporter](https://github.com/dotnet/docs-actions/pull/54)
- [Bump @types/node in /ops-build-reporter in the npm group (#53)](https://github.com/dotnet/docs-actions/commit/07a210e3f3d2610255f545e7eb2cf48f40f0d526) - `2026-12-02T17:03:02Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump @types/node from 26.6.6 to 26.6.11 in /ops-build-reporter in the npm group](https://github.com/dotnet/docs-actions/pull/53)

### MicrosoftDocs/power-platform (3 commit(s), signal 78)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/f14cb8fa0145a0786db3cef4b9811a84a279d964) - `2026-12-03T01:04:40Z` - Learn Build Service GitHub App
- [Merge pull request #12296 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-platform/commit/e7cec482b7ee71d933d9355450c9780bf1715aaf) - `2026-12-03T01:02:40Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Add LTIMindtree case study (#12293)](https://github.com/MicrosoftDocs/power-platform/commit/a42c1f594d6914c331f7e59aacbbe53253b78db1) - `2026-12-02T19:50:43Z` - Erika Doyle Navara (@erikadoyle)

### microsoftgraph/msgraph-beta-sdk-go (3 commit(s), signal 88)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #707 from microsoftgraph/release-please--branches-…](https://github.com/microsoftgraph/msgraph-beta-sdk-go/commit/1dc317d9596e26c53887fd4fb48197f98df41115) - `2026-12-03T00:38:42Z` - Peter Ombwa (@peombwa) - PR: [chore(main): release 0.170.0](https://github.com/microsoftgraph/msgraph-beta-sdk-go/pull/707)
- [chore(main): release 0.170.0](https://github.com/microsoftgraph/msgraph-beta-sdk-go/commit/b671cf71e0300b7f3d90c24df5d62be52d735f6a) - `2026-12-03T00:22:24Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(main): release 0.170.0](https://github.com/microsoftgraph/msgraph-beta-sdk-go/pull/707)
- [Merge pull request #706 from microsoftgraph/beta/pipelinebuild/269961](https://github.com/microsoftgraph/msgraph-beta-sdk-go/commit/d70ef7f10e9b7b25e203000d4cac910c8236138d) - `2026-12-03T00:21:31Z` - Peter Ombwa (@peombwa) - PR: [Generated beta models and request builders](https://github.com/microsoftgraph/msgraph-beta-sdk-go/pull/706)

### microsoftgraph/msgraph-sdk-java (3 commit(s), signal 128)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, release, release-language, watchlist`

- Release: [v6.75.0](https://github.com/microsoftgraph/msgraph-sdk-java/releases/tag/v6.75.0) - `2026-12-03T00:35:53Z`
- [Merge pull request #2728 from microsoftgraph/release-please--branches…](https://github.com/microsoftgraph/msgraph-sdk-java/commit/63e27b0bfc0081fae394d232e75f8372dce16f07) - `2026-12-03T00:35:30Z` - Peter Ombwa (@peombwa) - PR: [chore(main): release 6.75.0](https://github.com/microsoftgraph/msgraph-sdk-java/pull/2728)
- [chore(main): release 6.75.0](https://github.com/microsoftgraph/msgraph-sdk-java/commit/62bf5a1fd3dc60b33abb9c4987048f7a0301e568) - `2026-12-03T00:09:47Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(main): release 6.75.0](https://github.com/microsoftgraph/msgraph-sdk-java/pull/2728)
- [Merge pull request #2727 from microsoftgraph/v1.0/pipelinebuild/269961](https://github.com/microsoftgraph/msgraph-sdk-java/commit/06a348651f5d754eed91a0e202cf59550ad7a08c) - `2026-12-03T00:08:59Z` - Peter Ombwa (@peombwa) - PR: [Generated  models and request builders](https://github.com/microsoftgraph/msgraph-sdk-java/pull/2727)

### Azure-Samples/call-center-voice-agent-accelerator (3 commit(s), signal 78)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Merge pull request #86 from Azure-Samples/fix/pin-template-validation…](https://github.com/Azure-Samples/call-center-voice-agent-accelerator/commit/f9f6efbcba1b5301b12438f3e6d62974babcde40) - `2026-12-02T22:58:09Z` - Emma-ms (@Emma-ms) - PR: [Pin template validation action and its dependencies](https://github.com/Azure-Samples/call-center-voice-agent-accelerator/pull/86)
- [Pin template validation action and its dependencies](https://github.com/Azure-Samples/call-center-voice-agent-accelerator/commit/4872fff5cb6f5bddc0409e9083a8157d0b622002) - `2026-12-02T22:43:59Z` - enchen (@Emma-ms) - PR: [Pin template validation action and its dependencies](https://github.com/Azure-Samples/call-center-voice-agent-accelerator/pull/86)
- [Merge pull request #72 from danfiedler-msft/danfiedler/pin-actions](https://github.com/Azure-Samples/call-center-voice-agent-accelerator/commit/8dd24c429efc767c8db3302f3095464b6be11515) - `2026-12-02T21:48:54Z` - Emma-ms (@Emma-ms) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/call-center-voice-agent-accelerator/pull/72)

### Azure-Samples/AzureLocal (3 commit(s), signal 103)

Tags: `human-authored, samples, security, watchlist`

- [Merge pull request #116 from carlosmayol/fix-2610-clearpagefile-key](https://github.com/Azure-Samples/AzureLocal/commit/463c1cace1e0a90952e975fb4f2db1b4ab96c082) - `2026-12-02T21:03:44Z` - Manika Dhiman (@ManikaDhiman) - PR: [Fix ClearVirtualMemoryPageFile registry key in the 2610 security baseline CSVs](https://github.com/Azure-Samples/AzureLocal/pull/116)
- [Fix ClearVirtualMemoryPageFile registry key in the 2610 security base…](https://github.com/Azure-Samples/AzureLocal/commit/51797483bdb221346dcf0709ad08355a7d15fe20) - `2026-12-02T20:08:21Z` - Carlos Mayol (MSFT) (@carlosmayol) - PR: [Fix ClearVirtualMemoryPageFile registry key in the 2610 security baseline CSVs](https://github.com/Azure-Samples/AzureLocal/pull/116)
- [Fix ClearVirtualMemoryPageFile registry key in the 2610 security base…](https://github.com/Azure-Samples/AzureLocal/commit/8a48e873b2e4d43544ec60308bd554114a798519) - `2026-12-02T20:08:18Z` - Carlos Mayol (MSFT) (@carlosmayol) - PR: [Fix ClearVirtualMemoryPageFile registry key in the 2610 security baseline CSVs](https://github.com/Azure-Samples/AzureLocal/pull/116)

### MicrosoftDocs/power-automate-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-au…](https://github.com/MicrosoftDocs/power-automate-docs/commit/802adc977bb7ad8be1e676a8164335eb8fd08bc3) - `2026-12-02T19:02:37Z` - Learn Build Service GitHub App
- [Merge pull request #3974 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-automate-docs/commit/5d513a6feb632f97cadaa23c1ed6388af09676a1) - `2026-12-02T19:01:42Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Retire "Copilot in designer" and "describe it to design it" (#3968)](https://github.com/MicrosoftDocs/power-automate-docs/commit/d9800355ba33411b4848e00f72d36a83c96625e5) - `2026-12-02T18:32:18Z` - Cyril Anderson (@cyrilanderson)

### MicrosoftDocs/azure-dev-docs (3 commit(s), signal 88)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-de…](https://github.com/MicrosoftDocs/azure-dev-docs/commit/d3e262fc826be1752cf3c3a993937a4e7720b704) - `2026-12-02T18:27:38Z` - Learn Build Service GitHub App
- [Merge pull request #10062 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-dev-docs/commit/9943c92a82bf38522febd92f351a5f9502dbf2ea) - `2026-12-02T18:21:27Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update azd installation version example (#10061)](https://github.com/MicrosoftDocs/azure-dev-docs/commit/b3dfdfd7e224876c88b17a7087bd046add40e034) - `2026-12-02T16:08:42Z` - Kristen Womack (@kristenwomack)

### microsoft/GlobalSecureAccess (3 commit(s), signal 53)

Tags: `docs, human-authored, release-language`

- [Delete website/docs/GSAFeatureUsageAnalysis.md](https://github.com/microsoft/GlobalSecureAccess/commit/2f048ed77e0e937cbb16dec5034f962010697d38) - `2026-12-02T16:18:51Z` - Jeffrey Bley (@JeffBley)
- [Remove GSA Feature Usage Analysis from sidebars](https://github.com/microsoft/GlobalSecureAccess/commit/367c6dd13f8c858102e9a6c25e2a5a3c3438909b) - `2026-12-02T16:18:34Z` - Jeffrey Bley (@JeffBley)
- [Revise GSA-TraceRT documentation for version updates](https://github.com/microsoft/GlobalSecureAccess/commit/188d4d8ae43e834a29ea7c9b849f5aab5b61aa80) - `2026-12-02T16:15:41Z` - Jeffrey Bley (@JeffBley)

### Azure-Samples/ms-identity-ciam-native-auth-ios-sample (3 commit(s), signal 53)

Tags: `human-authored, release-language, samples`

- [Merge pull request #54 from Azure-Samples/spetrescu/native-auth-v2-re…](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-ios-sample/commit/e0afbcdf9e5513b90a0a093e7b7f0fb054e5d473) - `2026-12-02T15:55:23Z` - Sergei Demchenko (@antrix1989) - PR: [Remove experimental and preview wording from native auth sample](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-ios-sample/pull/54)
- [update readme to match latest version](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-ios-sample/commit/a1c2f3b187b27fc8b823429dea42fafb6631545b) - `2026-12-02T14:22:27Z` - Silviu Petrescu (@spetrescu84) - PR: [Remove experimental and preview wording from native auth sample](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-ios-sample/pull/54)
- [update to lastest](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-ios-sample/commit/c46add54aa4b698c035b839f26f880f2df9f7e29) - `2026-12-02T14:20:14Z` - Silviu Petrescu (@spetrescu84) - PR: [Remove experimental and preview wording from native auth sample](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-ios-sample/pull/54)

### microsoft/CopilotAnalyticsLabs (2 commit(s), signal 77)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #52 from microsoft/users/martinct/add-cowork-super…](https://github.com/microsoft/CopilotAnalyticsLabs/commit/8c0a01183ce98d9df662faed3c006fe29ced8a61) - `2026-12-03T15:08:21Z` - Martin Chan (@martinctc) - PR: [feat(templates): add Cowork Super User Report](https://github.com/microsoft/CopilotAnalyticsLabs/pull/52)
- [feat(templates): add Cowork Super User Report](https://github.com/microsoft/CopilotAnalyticsLabs/commit/3fa0b5f37be694b427a8c913ebbf713ddf8ab17d) - `2026-12-03T09:59:42Z` - Martin Chan (@martinctc) - PR: [feat(templates): add Cowork Super User Report](https://github.com/microsoft/CopilotAnalyticsLabs/pull/52)

### microsoft/copilot-extensibility (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #9 from microsoft/fix-github-actions](https://github.com/microsoft/copilot-extensibility/commit/b6fd62acac38835c906784e81fee33d3269490e9) - `2026-12-03T13:41:43Z` - Paolo Pialorsi (@PaoloPia) - PR: [fix: pin GitHub Actions to immutable SHAs](https://github.com/microsoft/copilot-extensibility/pull/9)
- [fix: pin GitHub Actions to immutable SHAs](https://github.com/microsoft/copilot-extensibility/commit/97e9da3ffa6fe14bac081d9e0c8a20633799d947) - `2026-12-03T13:38:46Z` - Paolo Pialorsi (@PaoloPia) - PR: [fix: pin GitHub Actions to immutable SHAs](https://github.com/microsoft/copilot-extensibility/pull/9)

### MicrosoftDocs/azure-docs-cli (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/c4a31fc11e54a415caccff0ff7ecd31b3bdca38f) - `2026-12-03T13:32:36Z` - docsreference@microsoft.com
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/27bdfbd3ade464bdd7b087dc9e6763e61371a1db) - `2026-12-02T12:48:18Z` - docsreference@microsoft.com - PR: [Auto Publish – main to live - 2026-12-02 23:01 UTC](https://github.com/MicrosoftDocs/azure-docs-cli/pull/6406)

### Azure-Samples/azure_support_ticket_mcp (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #28 from Azure-Samples/ci/pin-actions-2026-12-02](https://github.com/Azure-Samples/azure_support_ticket_mcp/commit/4836f61aaf3a3fd13bac6d052498c01bc06a8828) - `2026-12-03T13:17:36Z` - Artem Lovan (@artlovan) - PR: [ci: pin GitHub Actions while preserving existing behavior](https://github.com/Azure-Samples/azure_support_ticket_mcp/pull/28)
- [ci: pin actions without changing effective revisions](https://github.com/Azure-Samples/azure_support_ticket_mcp/commit/cd59c512df8dbe0b176527e8857522b66d3bcbc8) - `2026-12-02T17:10:21Z` - Artem Lovan (@artlovan) - PR: [ci: pin GitHub Actions while preserving existing behavior](https://github.com/Azure-Samples/azure_support_ticket_mcp/pull/28)

### Azure/confidential-computing-cvm-guest-attestation (2 commit(s), signal 102)

Tags: `human-authored, samples, security, watchlist`

- [Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/761b08474eaf2bdaa3f5e7b743f82946434fa60e) - `2026-12-03T11:56:02Z` - CVMPS Pipeline
- [Pin GitHub Actions to full-length commit SHAs (#98)](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/102e154d2a736958b3f2f484264b03d304067b28) - `2026-12-02T17:03:34Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure/confidential-computing-cvm-guest-attestation/pull/98)

### Azure-Samples/AI-Gateway (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Pin GitHub Actions to full-length commit SHAs (#395)](https://github.com/Azure-Samples/AI-Gateway/commit/caa5f145a8fa60714e3063663601b26f86a288f2) - `2026-12-03T10:54:55Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/AI-Gateway/pull/395)
- [Harden lab jumpbox access: Bastion-only and per-run VM passwords (#413)](https://github.com/Azure-Samples/AI-Gateway/commit/d48f0769d77cee0801d3a260169ef6746ccfeb8e) - `2026-12-02T17:27:06Z` - ethanlao-microsoft (@ethanlao-microsoft) - PR: [Harden lab jumpbox access: Bastion-only and per-run VM passwords](https://github.com/Azure-Samples/AI-Gateway/pull/413)

### Azure-Samples/functions-connectors-python (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Bump ruff from 0.17.5 to 0.17.6 in /.github (#25)](https://github.com/Azure-Samples/functions-connectors-python/commit/09f5b71be8b22dd1e95e05690c7693578f96a6cc) - `2026-12-03T05:26:18Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump ruff from 0.17.5 to 0.17.6 in /.github](https://github.com/Azure-Samples/functions-connectors-python/pull/25)
- [Add MIT license (#26)](https://github.com/Azure-Samples/functions-connectors-python/commit/41174323012fede4a05018beb7f8b2de02cc1eb1) - `2026-12-03T03:06:14Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the Python Polling Connectors sample](https://github.com/Azure-Samples/functions-connectors-python/pull/26)

### Azure-Samples/functions-quickstart-javascript-azd-cosmosdb (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [fix: add leases container to Bicep, set createLeaseContainerIfNotExis…](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-cosmosdb/commit/9bee98c4eaaebfa46a245610ae1d0e7c3f6eb348) - `2026-12-03T05:22:02Z` - Glenn Gailey (@ggailey777) - PR: [Fix Cosmos DB trigger: add leases container and update to Node.js 22](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-cosmosdb/pull/1)
- [Update README documentation links (#4)](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-cosmosdb/commit/51cc784c82de51061ab9d2b2692d7793846f0605) - `2026-12-03T03:44:19Z` - Madhura Bharadwaj (@MadhuraBharadwaj-MSFT) - PR: [Update README links to Microsoft Learn](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-cosmosdb/pull/4)

### Azure/terraform-ai-gateway-landing-zone (2 commit(s), signal 77)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #18 from Azure/fix-workflows](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/f87e3a72b0bb79bc7794b9ad13cc409067c7423c) - `2026-12-03T04:24:20Z` - nadeemis (@nadeemis) - PR: [chore(workflows): remove obsolete workflow files for CI, apply, drift…](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/18)
- [chore(workflows): remove obsolete workflow files for CI, apply, drift…](https://github.com/Azure/terraform-ai-gateway-landing-zone/commit/5976e6ee3bc2da42af49dad4866198cc4f35e4bb) - `2026-12-03T04:23:26Z` - Nadeem Ishqair (@nadeemis) - PR: [chore(workflows): remove obsolete workflow files for CI, apply, drift…](https://github.com/Azure/terraform-ai-gateway-landing-zone/pull/18)

### Azure-Samples/functions-quickstart-dotnet-azd-eventhub (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Event Hubs QuickStart (#6)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventhub/commit/a05335b719f7c79da53d9e7cc89ad4624def9727) - `2026-12-03T03:54:53Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Event Hubs QuickStart](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventhub/pull/6)
- [Add MIT license to the .NET Event Hubs sample (#5)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventhub/commit/27aa5e4f71d9bec8483b3056e33e2afe573188e8) - `2026-12-02T22:41:38Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the .NET Event Hubs sample](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventhub/pull/5)

### MicrosoftDocs/msteams-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [docs: add typing indicator guidance (#14811)](https://github.com/MicrosoftDocs/msteams-docs/commit/42da711689c2e4dadfca367d06e7cd093a4a0ea2) - `2026-12-03T02:40:22Z` - Adrian Solis (@aosolis) - PR: [docs: add typing indicator guidance](https://github.com/MicrosoftDocs/msteams-docs/pull/14811)
- [New fields update (#14809)](https://github.com/MicrosoftDocs/msteams-docs/commit/9f441b7e2477ff9963a6013bd0f459e2227dd623) - `2026-12-02T18:20:15Z` - Nick Walker (@nickwalkmsft) - PR: [New fields update](https://github.com/MicrosoftDocs/msteams-docs/pull/14809)

### microsoft/react-native-windows-samples (2 commit(s), signal 102)

Tags: `human-authored, samples, security, watchlist`

- [📦 Bump the all-dependencies group across 3 directories with 2 updates…](https://github.com/microsoft/react-native-windows-samples/commit/6c134935c1b9751149ea5b91efc990815192d838) - `2026-12-03T01:55:35Z` - dependabot[bot] (@dependabot[bot]) - PR: [📦 Bump the all-dependencies group across 3 directories with 2 updates](https://github.com/microsoft/react-native-windows-samples/pull/1373)
- [Group Dependabot security updates and apply the usual title prefix (#…](https://github.com/microsoft/react-native-windows-samples/commit/820d001614b84b0c7cf0aee9e84e65fe0abe7867) - `2026-12-03T00:06:41Z` - Vladimir Morozov (@vmoroz) - PR: [Group Dependabot security updates and apply the usual title prefix](https://github.com/microsoft/react-native-windows-samples/pull/1372)

### Azure/azure-sdk (2 commit(s), signal 27)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17698 (#10463)](https://github.com/Azure/azure-sdk/commit/93669dbd8dbb05da1e4de8fc5367427674d54682) - `2026-12-03T01:07:26Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17698](https://github.com/Azure/azure-sdk/pull/10463)
- [Sync eng/common for Tools PR 17788 (#10461)](https://github.com/Azure/azure-sdk/commit/c8e3d9b90fc0a24124351f38fd3f4cbf253dbf6f) - `2026-12-02T21:11:14Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17788](https://github.com/Azure/azure-sdk/pull/10461)

### Azure-Samples/image-search-aisearch (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Add private image demo, MAI image generation, MCP Apps viewers, and F…](https://github.com/Azure-Samples/image-search-aisearch/commit/439509665d1488dbd2b7f66d6a5abc0b3f4c9d4d) - `2026-12-03T00:51:17Z` - Pamela Fox (@pamelafox) - PR: [Add private image demo, MAI image generation, MCP Apps viewers, and FastMCP 4](https://github.com/Azure-Samples/image-search-aisearch/pull/132)
- [Drop Python 3.10 support, add 3.14 (#133)](https://github.com/Azure-Samples/image-search-aisearch/commit/7f290741f0e040f803b29b6065814948c2f6645c) - `2026-12-02T21:37:43Z` - Pamela Fox (@pamelafox) - PR: [Drop Python 3.10 support, add 3.14](https://github.com/Azure-Samples/image-search-aisearch/pull/133)

### Azure/azure-cli-extensions (2 commit(s), signal 127)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [aosm 2.0.0b7](https://github.com/Azure/azure-cli-extensions/releases/tag/aosm-2.0.0b7) - `2026-12-02T23:40:04Z`
- [[Release] Update index.json for extension [ aosm-2.0.0b7 ]](https://github.com/Azure/azure-cli-extensions/commit/b77e84aae1a80d0f12e59b35c1df2903678073cf) - `2026-12-02T23:39:06Z` - Azure CLI Team (@azclibot)
- [AOSM CLI version 2.0.0b7 to fix CVEs (#10631)](https://github.com/Azure/azure-cli-extensions/commit/15f30773b24ad0e4e67085d3f860db9aa508de2d) - `2026-12-02T22:09:47Z` - idanielsteven (@idanielsteven) - PR: [AOSM CLI version 2.0.0b7 to fix CVEs](https://github.com/Azure/azure-cli-extensions/pull/10631)

### microsoft/perfview (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Pass the full map buffer size to every TdhGetEventMapInformation call…](https://github.com/microsoft/perfview/commit/f3b925198f7695d15276bf7c9ba258f3157d55a0) - `2026-12-02T22:24:52Z` - John U (@jdu2600) - PR: [Pass the full map buffer size to every TdhGetEventMapInformation call](https://github.com/microsoft/perfview/pull/2513)
- [Name the counted inTypes after their winmeta.xml names (#2511)](https://github.com/microsoft/perfview/commit/eceb844630a7ff6ee98246e4b092dbfcc22569f8) - `2026-12-02T21:04:03Z` - John U (@jdu2600) - PR: [Name the counted inTypes after their winmeta.xml names](https://github.com/microsoft/perfview/pull/2511)

### OfficeDev/Office-Add-in-samples (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Automatically run npm audit fix (#1637)](https://github.com/OfficeDev/Office-Add-in-samples/commit/fc7816f74a4a34f342332b91c55f74af5821fdeb) - `2026-12-02T22:03:18Z` - Alex Jerabek (@AlexJerabek) - PR: [Automatically run npm audit fix](https://github.com/OfficeDev/Office-Add-in-samples/pull/1637)
- [[Word] Move and update sample (#1636)](https://github.com/OfficeDev/Office-Add-in-samples/commit/abd7751cdedf3091378f357b0a53c7e083a98439) - `2026-12-02T21:33:56Z` - Sam Ramon (@samantharamon) - PR: [[Word] Move and update sample](https://github.com/OfficeDev/Office-Add-in-samples/pull/1636)

### Azure-Samples/ai-policy-engine (2 commit(s), signal 77)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Merge pull request #116 from Azure-Samples/feature/foundry-gateway-tr…](https://github.com/Azure-Samples/ai-policy-engine/commit/1e6d558190e8cf7f25399675b11a034776b04ed0) - `2026-12-02T21:03:45Z` - Zack Way (@seiggy) - PR: [Add Foundry model gateway and OTEL trace dashboard](https://github.com/Azure-Samples/ai-policy-engine/pull/116)
- [Add Foundry gateway and trace dashboard](https://github.com/Azure-Samples/ai-policy-engine/commit/ab17599854f303a3db60e9df579e97282ca7d12d) - `2026-12-02T17:38:05Z` - Zack Way (@seiggy) - PR: [Add Foundry model gateway and OTEL trace dashboard](https://github.com/Azure-Samples/ai-policy-engine/pull/116)

### microsoft/Windows-driver-samples (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Merge pull request #1432 from microsoft/user/5an7y-Microsoft/wdk-2800…](https://github.com/microsoft/Windows-driver-samples/commit/bc620750290b6bd463a8168ade5e54255ab9cac7) - `2026-12-02T20:34:41Z` - 5an7y-Microsoft (@5an7y-Microsoft) - PR: [Update WDK and SDK NuGet references to 10.0.28000.3231](https://github.com/microsoft/Windows-driver-samples/pull/1432)
- [Exclude MSVC backward-compatibility failures for WDK build 28000](https://github.com/microsoft/Windows-driver-samples/commit/9fd66d0ab37b5d09f09dbc88501f99577f876ced) - `2026-12-02T19:25:58Z` - 5an7y (@5an7y) - PR: [Update WDK and SDK NuGet references to 10.0.28000.3231](https://github.com/microsoft/Windows-driver-samples/pull/1432)

### MicrosoftDocs/minecraft-creator (2 commit(s), signal 87)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/minecraf…](https://github.com/MicrosoftDocs/minecraft-creator/commit/b067ea50b9d480f28d621f3c6945f93c2eec9e75) - `2026-12-02T19:48:17Z` - Learn Build Service GitHub App
- [Updating reference documentation for 1.27.0-preview.20](https://github.com/MicrosoftDocs/minecraft-creator/commit/73e5d3c303f38d2f6fb769c7448ff717a2dc0741) - `2026-12-02T19:46:54Z` - mcautoma (@mcbuildmsft)

### Azure/iot-operations-sdks (2 commit(s), signal 87)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Update file watchers to maintained notify dependencies (#1557)](https://github.com/Azure/iot-operations-sdks/commit/fe488a070ece943ea10386af35d8d850eb2f338b) - `2026-12-02T17:10:26Z` - Gordon Wang (@gordonwang0) - PR: [Update file watchers to maintained notify dependencies](https://github.com/Azure/iot-operations-sdks/pull/1557)
- [[CI][Rust] Clarify releases and verify SDK tag commits (#1556)](https://github.com/Azure/iot-operations-sdks/commit/d98172ed6986920a10d7533b58da2ba971673302) - `2026-12-02T15:45:58Z` - Carter Tinney (@cartertinney) - PR: [[CI][Rust] Clarify releases and verify SDK tag commits](https://github.com/Azure/iot-operations-sdks/pull/1556)

### Azure-Samples/azure-monitor-lab (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [Merge pull request #92 from Azure-Samples/integration](https://github.com/Azure-Samples/azure-monitor-lab/commit/9ddfa1dc089854c8d12f8f28c5a871b578ba714d) - `2026-12-02T16:42:50Z` - claestom (@claestom) - PR: [ci: pin GitHub Actions to full commit SHAs](https://github.com/Azure-Samples/azure-monitor-lab/pull/92)
- [ci: pin GitHub Actions to full commit SHAs](https://github.com/Azure-Samples/azure-monitor-lab/commit/76ecd47a9165df75af1e1ac5751465e01e891f83) - `2026-12-02T16:24:27Z` - Tom Claes (@claestom) - PR: [ci: pin GitHub Actions to full commit SHAs](https://github.com/Azure-Samples/azure-monitor-lab/pull/92)

### microsoft/SPARROW (2 commit(s), signal 42)

Tags: `human-authored, training`

- [Merge pull request #96 from microsoft/fix-setup-no-gui-exit](https://github.com/microsoft/SPARROW/commit/81e791665a1dd09c99ae1165cbad082c4bf1ccb6) - `2026-12-02T14:38:14Z` - Bruno Demuro (@brucedemuro) - PR: [setup: fix silent exit 1 when run with --no-gui](https://github.com/microsoft/SPARROW/pull/96)
- [setup: fix silent exit 1 when run with --no-gui](https://github.com/microsoft/SPARROW/commit/faa984d244562e8e694ede2b3e15d397773c7b93) - `2026-12-02T10:54:52Z` - Carl Chalmers - PR: [setup: fix silent exit 1 when run with --no-gui](https://github.com/microsoft/SPARROW/pull/96)

### MicrosoftDocs/power-pages-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #2088 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-pages-docs/commit/0ecd628debc6923989e4fe410818ac5f301d6b20) - `2026-12-02T13:03:03Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Copilot chat in VS code deprecated](https://github.com/MicrosoftDocs/power-pages-docs/commit/67eef047f6040f86d36e2c3ebf03ba8312775d4f) - `2026-12-02T10:44:41Z` - Shweta (@shwetamurkute)

### MicrosoftLearning/mslearn-fabric (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Clarify lab instructions and improve Activator scenario details (#479)](https://github.com/MicrosoftLearning/mslearn-fabric/commit/81e75d077d0990bb9b050bbdba16bbd4cd2936ed) - `2026-12-03T15:50:34Z` - v-vfarias (@v-vfarias) - PR: [Clarify lab instructions and improve Activator scenario details](https://github.com/MicrosoftLearning/mslearn-fabric/pull/479)

### microsoft/forge-lab (1 commit(s), signal 41)

Tags: `human-authored, training`

- [Configure automated blog publication at microsoft.github.io/forge-lab](https://github.com/microsoft/forge-lab/commit/66983de50364ee698ba1c68505299041da82c2cb) - `2026-12-03T14:01:42Z` - Taesoo Kim (@tsgates)

### MicrosoftDocs/PowerShell-Docs-DSC (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Knowledge Partnership - Invalid author change (#442)](https://github.com/MicrosoftDocs/PowerShell-Docs-DSC/commit/362d62ab59b2f1266e60cc5bb93cbe2b52ecb2b7) - `2026-12-03T13:50:18Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change](https://github.com/MicrosoftDocs/PowerShell-Docs-DSC/pull/442)

### Azure-Samples/voicelive-api-salescoach (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Pin GitHub Actions to full-length commit SHAs (#44)](https://github.com/Azure-Samples/voicelive-api-salescoach/commit/3c2eeef4597698e8126facbe0a066231e0eeb333) - `2026-12-03T12:33:42Z` - Aymen (@aymenfurter) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/voicelive-api-salescoach/pull/44)

### dotnet/EntityFramework.Docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Correct compiled model proxy support guidance (#5552)](https://github.com/dotnet/EntityFramework.Docs/commit/f35501ac866a0010b15380c4e633ee1cda2d4ea8) - `2026-12-03T12:26:08Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Correct compiled model proxy support guidance](https://github.com/dotnet/EntityFramework.Docs/pull/5552)

### Azure/terraform-azurerm-avm-ptn-commercial-marketplace (1 commit(s), signal 116)

Tags: `human-authored, release, samples, watchlist`

- Release: [v0.1.2](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/releases/tag/v0.1.2) - `2026-12-03T10:55:19Z`
- [chore: retire ModTM dependencies (#80)](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/commit/bd9fb7aed1b98c45bc06d17d19eddc066b146d25) - `2026-12-03T10:54:19Z` - Jared Holgate (@jaredfholgate) - PR: [chore: retire ModTM dependencies](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/pull/80)

### Azure/accelerator-bootstrap-modules (1 commit(s), signal 86)

Tags: `human-authored, release-language, samples, watchlist`

- [fix: update terraform CLI version to latest in ci/cd pipelines (#155)](https://github.com/Azure/accelerator-bootstrap-modules/commit/b04969687674c83b7667388adca7fb31e8ae543f) - `2026-12-03T08:09:22Z` - Qi Zhang (@Zhangqi910) - PR: [fix: update terraform CLI version to latest in ci/cd pipelines](https://github.com/Azure/accelerator-bootstrap-modules/pull/155)

### Azure-Samples/azure-spring-apps-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Pin GitHub Actions to full-length commit SHAs (#85)](https://github.com/Azure-Samples/azure-spring-apps-samples/commit/47b103264f6f084c0f8ef041ec75ad04e5b2bfe8) - `2026-12-03T07:54:50Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/azure-spring-apps-samples/pull/85)

### microsoft/TileFusion (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Pin GitHub Actions to full-length commit SHAs (#135)](https://github.com/microsoft/TileFusion/commit/b4d0d216bc710cf3cea6902c106ccd3b6a5b2421) - `2026-12-03T06:37:06Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/TileFusion/pull/135)

### Azure-Samples/serverless-chat-langchainjs-purview (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #57 from danfiedler-msft/danfiedler/pin-actions](https://github.com/Azure-Samples/serverless-chat-langchainjs-purview/commit/fe16bbb65a11bd864b95a045a9e58f75a86d12df) - `2026-12-03T04:26:17Z` - Pramod HK (@PramodKumarHK89) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/serverless-chat-langchainjs-purview/pull/57)

### dotnet/android-api-docs (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Remove AOSP attribution notices from managed-only members (#2087)](https://github.com/dotnet/android-api-docs/commit/27f3ba809cdc3f853323021d573d207eefca74ad) - `2026-12-03T04:24:34Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Remove AOSP attribution notices from managed-only members](https://github.com/dotnet/android-api-docs/pull/2087)

### Azure-Samples/Durable-Functions-Order-Processing (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the .NET Durable Functions Order Processi…](https://github.com/Azure-Samples/Durable-Functions-Order-Processing/commit/aabc46db57c89a28c077c8b2abdc28b4284476c7) - `2026-12-03T04:02:04Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the .NET Durable Functions Order Processing QuickStart](https://github.com/Azure-Samples/Durable-Functions-Order-Processing/pull/7)

### Azure-Samples/functions-quickstart-powershell-azd-timer (1 commit(s), signal 76)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Add template descriptor for the PowerShell Timer Trigger (#6)](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-timer/commit/381a3f6bd44ef52d4136ab586e8a2ca8e309f154) - `2026-12-03T04:01:32Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the PowerShell Timer Trigger](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-timer/pull/6)

### Azure-Samples/functions-quickstart-powershell-azd-eventgrid-blob (1 commit(s), signal 76)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Add template descriptor for the PowerShell Event Grid Blob Trigger (#4)](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventgrid-blob/commit/a8090265793b87ce02299d0d81d93f8e3be5b0e5) - `2026-12-03T03:56:44Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the PowerShell Event Grid Blob Trigger](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventgrid-blob/pull/4)

### Azure-Samples/functions-quickstart-powershell-azd (1 commit(s), signal 76)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Add template descriptor for the PowerShell HTTP Trigger (#13)](https://github.com/Azure-Samples/functions-quickstart-powershell-azd/commit/a37dad3b6ebfe75f54bcb0fda2aeee408bfe3cb2) - `2026-12-03T03:56:35Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the PowerShell HTTP Trigger](https://github.com/Azure-Samples/functions-quickstart-powershell-azd/pull/13)

### Azure-Samples/functions-quickstart-powershell-azd-cosmosdb (1 commit(s), signal 76)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Clarify Windows PowerShell setup instructions (#3)](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-cosmosdb/commit/85216c4c9c08e4e4fb798a49e6afa233ef60706b) - `2026-12-03T03:44:23Z` - Madhura Bharadwaj (@MadhuraBharadwaj-MSFT) - PR: [Clarify Windows PowerShell setup instructions](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-cosmosdb/pull/3)

### Azure-Samples/functions-quickstart-java-azd-cosmosdb (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Refresh Microsoft Learn links (#3)](https://github.com/Azure-Samples/functions-quickstart-java-azd-cosmosdb/commit/96db164fa08207ec29a564b35e3a984039a0ab24) - `2026-12-03T03:44:16Z` - Madhura Bharadwaj (@MadhuraBharadwaj-MSFT) - PR: [Refresh Microsoft Learn links](https://github.com/Azure-Samples/functions-quickstart-java-azd-cosmosdb/pull/3)

### Azure-Samples/m365-inbox-serverless-agent-python (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Pin GitHub Actions to full-length commit SHAs (#30)](https://github.com/Azure-Samples/m365-inbox-serverless-agent-python/commit/15357a601fc5e67f031a10a795927659ea6cdd99) - `2026-12-03T03:30:53Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/m365-inbox-serverless-agent-python/pull/30)

### Azure-Samples/m365-inbox-agent-functions-markdown (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Pin GitHub Actions to full-length commit SHAs (#13)](https://github.com/Azure-Samples/m365-inbox-agent-functions-markdown/commit/b6e8177cdc8d1a0c6cf207f21ca46dd25cfe4c56) - `2026-12-03T03:30:18Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/m365-inbox-agent-functions-markdown/pull/13)

### Azure-Samples/simple-agent-functions-java (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add MIT license (#1)](https://github.com/Azure-Samples/simple-agent-functions-java/commit/e0c05afbef7b03f59a63ebaef33d759d9c399f7b) - `2026-12-03T03:06:30Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the Java Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-java/pull/1)

### Azure-Samples/functions-quickstart-java-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#1)](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventhub/commit/a94d4668636d98ddca4ba3cf71b45dc8b4e02263) - `2026-12-03T03:06:21Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the Java Event Hubs sample](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventhub/pull/1)

### Azure-Samples/simple-agent-functions-python (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add MIT license (#9)](https://github.com/Azure-Samples/simple-agent-functions-python/commit/f7c0e3859259d194f3a6737ce3488bafba8cfadd) - `2026-12-03T03:06:06Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the Python Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-python/pull/9)

### Azure-Samples/functions-quickstart-python-azd-sql (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#6)](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql/commit/b9ca486de1557e0fb615845968d33c4af3a67648) - `2026-12-03T03:05:59Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the Python SQL sample](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql/pull/6)

### Azure-Samples/functions-quickstart-python-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#4)](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventhub/commit/180a5018749bf8b12b291f20c1032db582edae3a) - `2026-12-03T03:05:53Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the Python Event Hubs sample](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventhub/pull/4)

### Azure-Samples/simple-agent-functions-dotnet (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add MIT license (#2)](https://github.com/Azure-Samples/simple-agent-functions-dotnet/commit/c633c576fa432dde044ee11718d9ea4ed1a799f2) - `2026-12-03T02:29:38Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the .NET Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-dotnet/pull/2)

### Azure-Samples/functions-quickstart-dotnet-azd-sql (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#17)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql/commit/4ba6f796ca7aa30c49f890286ab53d0ad2f777bf) - `2026-12-03T02:29:12Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the .NET SQL sample](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql/pull/17)

### Azure-Samples/functions-quickstart-powershell-azd-eventhub (1 commit(s), signal 76)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Add MIT license (#2)](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventhub/commit/0063f2a43f65123caf7ebb1bf1900525e988859a) - `2026-12-03T02:28:53Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the PowerShell Event Hubs sample](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventhub/pull/2)

### Azure-Samples/functions-quickstart-typescript-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#9)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventhub/commit/8c10494f6672b94af0672d55e036920c84616b33) - `2026-12-03T02:28:36Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the TypeScript Event Hubs sample](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventhub/pull/9)

### Azure-Samples/functions-quickstart-javascript-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#2)](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventhub/commit/19c501163bb2a128ea247e62136108cc0c4f21a7) - `2026-12-03T02:28:28Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the JavaScript Event Hubs sample](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventhub/pull/2)

### Azure-Samples/functions-quickstart-typescript-azd-cosmosdb (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#13)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-cosmosdb/commit/f6bd930ba892b6d21ecd2055ae5a76dad2df13c8) - `2026-12-03T02:28:13Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the TypeScript Cosmos DB sample](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-cosmosdb/pull/13)

### Azure-Samples/simple-agent-functions-typescript (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add MIT license (#5)](https://github.com/Azure-Samples/simple-agent-functions-typescript/commit/382b95c2ae53b3a6b71de39efc33cb70522f0e06) - `2026-12-03T02:28:08Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the TypeScript Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-typescript/pull/5)

### Azure-Samples/functions-connectors-typescript (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#17)](https://github.com/Azure-Samples/functions-connectors-typescript/commit/b915f9c40b1e7a17a7c88e3a2d0cfee89acf1a70) - `2026-12-03T02:28:03Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the TypeScript Polling Connectors sample](https://github.com/Azure-Samples/functions-connectors-typescript/pull/17)

### Azure-Samples/functions-quickstart-typescript-azd-sql (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add MIT license (#4)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql/commit/b67e6f071ba8bfde78bad09edf8a544c5faa0328) - `2026-12-03T02:27:58Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the TypeScript SQL sample](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql/pull/4)

### Azure/awesome-azd (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [Stabilize website release browser tests (#1144)](https://github.com/Azure/awesome-azd/commit/76c63277eff01d1478d92bccccfd4e733be8ea87) - `2026-12-03T01:37:46Z` - hemarina (@hemarina) - PR: [Stabilize website release browser tests](https://github.com/Azure/awesome-azd/pull/1144)

### microsoft/winget-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Minify and compress schemas in binaries (#6722)](https://github.com/microsoft/winget-cli/commit/05e9d6984607c27b283ba5972d361534d493e1ac) - `2026-12-03T00:41:01Z` - JohnMcPMS (@JohnMcPMS) - PR: [Minify and compress schemas in binaries](https://github.com/microsoft/winget-cli/pull/6722)

### dotnet/cli-lab (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure SDK, training, watchlist`

- [Update dependencies from https://github.com/dotnet/arcade build 20261…](https://github.com/dotnet/cli-lab/commit/ec3ad55c127606713c2fa884f4b5fda1a83d3608) - `2026-12-03T00:29:23Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/cli-lab/pull/452)

### Azure-Samples/azure-genesys-audiohook (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Pin GitHub Actions to full-length commit SHAs (#71)](https://github.com/Azure-Samples/azure-genesys-audiohook/commit/1016088c1f4dcd6428016ffb6c6abadc6acd6046) - `2026-12-02T23:47:04Z` - Emma-ms (@Emma-ms) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/azure-genesys-audiohook/pull/71)

### Azure/setup-azd (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [Bump the "all-dependencies" group with 2 updates across multiple ecos…](https://github.com/Azure/setup-azd/commit/7f9897a2e5b3a0a39b953c4718657f46d0ebc3b6) - `2026-12-02T23:37:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the "all-dependencies" group with 2 updates across multiple ecosystems](https://github.com/Azure/setup-azd/pull/660)

### MicrosoftDocs/azure-docs-sdk-cpp (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/2854518ac5aee5c22ea57f68ee6855c3f9670ce3) - `2026-12-02T23:22:23Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/edge-developer (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Expose site actions to AI agents with WebMCP (#4024)](https://github.com/MicrosoftDocs/edge-developer/commit/179f03ad060f07f870d921f76702fb476298dbb7) - `2026-12-02T22:59:07Z` - Patrick Brosset (@captainbrosset) - PR: [Expose site actions to AI agents with WebMCP](https://github.com/MicrosoftDocs/edge-developer/pull/4024)

### OfficeDev/office-js-snippets (1 commit(s), signal 101)

Tags: `human-authored, security, training, watchlist`

- [Fix security alerts and strengthen repository checks (#1169)](https://github.com/OfficeDev/office-js-snippets/commit/29641c14adb37c789803cace19bb871f45c5b6bc) - `2026-12-02T22:03:22Z` - Alex Jerabek (@AlexJerabek) - PR: [Fix security alerts and strengthen repository checks](https://github.com/OfficeDev/office-js-snippets/pull/1169)

### microsoft/jbpf-protobuf (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update checkout action to specific commit (#35)](https://github.com/microsoft/jbpf-protobuf/commit/8f82d6f564d41176769164c23b5650f9168aed53) - `2026-12-02T21:59:38Z` - Connor Settle (@connorsettle) - PR: [Update checkout action to specific commit](https://github.com/microsoft/jbpf-protobuf/pull/35)

### Azure-Samples/azure-search-python-samples (1 commit(s), signal 76)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [Add earnings topic intelligence sample (topic graphs, 12.2.0b1) (#196)](https://github.com/Azure-Samples/azure-search-python-samples/commit/28f7bfa0a6b9e2e7bed19aeb7393fa5ddcadc7bf) - `2026-12-02T21:43:07Z` - Matt (@mattgotteiner) - PR: [Add earnings topic intelligence sample (topic graphs, 12.2.0b1)](https://github.com/Azure-Samples/azure-search-python-samples/pull/196)

### microsoft/XBOX-Godot-Sample (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Restrict main to the April 2026 GDK family (#224)](https://github.com/microsoft/XBOX-Godot-Sample/commit/dd41425fa36139b3ebe214077e0a167bfbc2f95d) - `2026-12-02T21:33:15Z` - James Lenell (@jameslen-atg) - PR: [Restrict main to the April 2026 GDK family](https://github.com/microsoft/XBOX-Godot-Sample/pull/224)

### microsoft/Federal-Business-Applications (1 commit(s), signal 76)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Pin GitHub Actions to full-length commit SHAs (#91)](https://github.com/microsoft/Federal-Business-Applications/commit/795b03a0ad3fa622bb858b4eb4cf02dc3d025511) - `2026-12-02T21:31:47Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/Federal-Business-Applications/pull/91)

### Azure-Samples/durable-functions-quickstart-dotnet-azd (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the .NET Durable Functions Fan-Out/Fan-In…](https://github.com/Azure-Samples/durable-functions-quickstart-dotnet-azd/commit/d789371ed6e13e23d507cfa55d8d6645b4f8f017) - `2026-12-02T20:51:44Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the .NET Durable Functions Fan-Out/Fan-In QuickStart](https://github.com/Azure-Samples/durable-functions-quickstart-dotnet-azd/pull/16)

### Azure-Samples/functions-quickstart-dotnet-azd-cosmosdb (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the .NET Cosmos DB Trigger QuickStart (#10)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-cosmosdb/commit/ba9a8b495a86be554216606056e2c6eacbe20692) - `2026-12-02T20:51:35Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the .NET Cosmos DB Trigger QuickStart](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-cosmosdb/pull/10)

### Azure-Samples/functions-quickstart-dotnet-azd-eventgrid-blob (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the .NET Event Grid Blob Trigger QuickSta…](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventgrid-blob/commit/98a6dcff62e6db4530542bcc533728fc21c53fdb) - `2026-12-02T20:51:26Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the .NET Event Grid Blob Trigger QuickStart](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventgrid-blob/pull/19)

### Azure-Samples/functions-quickstart-dotnet-azd-tf (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the .NET HTTP Trigger (Terraform) QuickSt…](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-tf/commit/6323ff360e1d5344418015a73ff7cbaf9d359e5f) - `2026-12-02T20:51:20Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the .NET HTTP Trigger (Terraform) QuickStart](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-tf/pull/9)

### Azure-Samples/functions-quickstart-dotnet-azd (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the .NET HTTP Trigger (Bicep) QuickStart …](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd/commit/c93125599f4da579213919f9a5dceca6f5df45dc) - `2026-12-02T20:51:11Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the .NET HTTP Trigger (Bicep) QuickStart](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd/pull/34)

### Azure-Samples/functions-quickstart-dotnet-azd-timer (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the .NET Timer Trigger QuickStart (#19)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-timer/commit/6078017bfe7f95058cb150ec0707ced1b1f0e904) - `2026-12-02T20:50:18Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the .NET Timer Trigger QuickStart](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-timer/pull/19)

### microsoft/AI-Solution-Review (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Publish Agent Review Center 20261125.2 download](https://github.com/microsoft/AI-Solution-Review/commit/ed9ec12bb4818a36eff8275e084b5b5bdd2d311a) - `2026-12-02T20:43:11Z` - Serena Xie (@serenaxxiee)

### Azure/aca-dotnet-workshop (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Feature/add dotnet 11 (#190)](https://github.com/Azure/aca-dotnet-workshop/commit/0a03edb3fb912a46a493c96259f918cef2f49d59) - `2026-12-02T20:42:10Z` - Simon Kurtz (@simonkurtz-MSFT) - PR: [Feature/add dotnet 11](https://github.com/Azure/aca-dotnet-workshop/pull/190)

### microsoft/azure-monitor-lab (1 commit(s), signal 41)

Tags: `human-authored, training`

- [Merge pull request #11 from danfiedler-msft/danfiedler/pin-actions](https://github.com/microsoft/azure-monitor-lab/commit/536280b53b975ca8586062935ee8fdd1ca020653) - `2026-12-02T20:18:08Z` - Orin Thomas (@Orin-Thomas) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/azure-monitor-lab/pull/11)

### microsoft/MegaDetector (1 commit(s), signal 41)

Tags: `human-authored, training`

- [fix(ci): pin actions to immutable commits before enforcement](https://github.com/microsoft/MegaDetector/commit/54d50c3a84d968cc1e21be49284440d4aef788d6) - `2026-12-02T20:11:16Z` - zhmiao (@zhmiao)

### microsoft/MegaDetector-Classifier (1 commit(s), signal 41)

Tags: `human-authored, training`

- [fix(ci): pin actions to immutable commits before enforcement](https://github.com/microsoft/MegaDetector-Classifier/commit/5bff8cbb441c38aa59295367cf2b455f76f322b9) - `2026-12-02T20:10:49Z` - zhmiao (@zhmiao)

### dotnet/runtime (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Clarify CoreCLR shared layout check instructions (#138620)](https://github.com/dotnet/runtime/commit/2ddb3e7d43cadc7dfe4b4f687a1c0fe20f7dcff5) - `2026-12-02T19:51:59Z` - Jeremy Koritzinsky (@jkoritzinsky) - PR: [Clarify CoreCLR shared layout check instructions](https://github.com/dotnet/runtime/pull/138620)

### MicrosoftDocs/winrt-api (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Document CurrentAppSimulator deprecation and SDK removal (#2566)](https://github.com/MicrosoftDocs/winrt-api/commit/5955c185f63ce3305d03189a1c2814d93767b78e) - `2026-12-02T19:18:10Z` - mstestelzawats (@mstestelzawats) - PR: [Document CurrentAppSimulator deprecation and SDK removal](https://github.com/MicrosoftDocs/winrt-api/pull/2566)

### microsoft/CopilotStudioSamples (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [docs: announce Employee Self-Service samples retirement (#558)](https://github.com/microsoft/CopilotStudioSamples/commit/6a2b3db625cbb1e9364412aa9fa566bc20521a95) - `2026-12-02T18:42:03Z` - roohyfatima2026 (@roohyfatima2026) - PR: [docs: announce Employee Self-Service samples retirement](https://github.com/microsoft/CopilotStudioSamples/pull/558)

### MicrosoftLearning/MD-102T00-Microsoft-365-Endpoint-Administrator (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Merge pull request #265 from WigF1/master](https://github.com/MicrosoftLearning/MD-102T00-Microsoft-365-Endpoint-Administrator/commit/bc9a4ca30d78eafdc46aa02dcbd1e8a695df49ea) - `2026-12-02T18:32:26Z` - AnikaMicrosoft (@AnikaMicrosoft) - PR: [Post-delivery changes](https://github.com/MicrosoftLearning/MD-102T00-Microsoft-365-Endpoint-Administrator/pull/265)

### Azure/azure-quickstart-templates (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Add Azure Pipelines bootstrap for validation migration  (#14930)](https://github.com/Azure/azure-quickstart-templates/commit/270af5de9b6996f2f8e9d3a906dc261d40b637d2) - `2026-12-02T18:25:47Z` - Ould (@ouldsid) - PR: [Add Azure Pipelines bootstrap for validation migration](https://github.com/Azure/azure-quickstart-templates/pull/14930)

### Azure/aca-landing-zone-accelerator (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Pin GitHub Actions to full-length commit SHAs (#181)](https://github.com/Azure/aca-landing-zone-accelerator/commit/0bf8fe3ac9a46398c9aeb31808236de3261d3ba6) - `2026-12-02T17:14:03Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure/aca-landing-zone-accelerator/pull/181)

### Azure-Samples/azure-open-ai-rag-oyd-text-images (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #11 from danfiedler-msft/danfiedler/pin-actions](https://github.com/Azure-Samples/azure-open-ai-rag-oyd-text-images/commit/01dcf6064f932315f1b0b011bf4f1732cccbe001) - `2026-12-02T17:06:26Z` - Artem Lovan (@artlovan) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/azure-open-ai-rag-oyd-text-images/pull/11)

### Azure-Samples/communication-services-openai-sample (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Merge pull request #12 from danfiedler-msft/danfiedler/pin-actions](https://github.com/Azure-Samples/communication-services-openai-sample/commit/c4c1bf9ded5ba4653c9462800baf6d8975148cce) - `2026-12-02T16:53:10Z` - edwardlee-msft (@edwardlee-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/communication-services-openai-sample/pull/12)

### dotnet/blazor-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Removed invalid 'checked' options (#695)](https://github.com/dotnet/blazor-samples/commit/71a1e6b8e4f28760d6ac998da4ce2cd3de9a77d2) - `2026-12-02T16:49:12Z` - Luke Latham (@guardrex) - PR: [Removed invalid 'checked' options](https://github.com/dotnet/blazor-samples/pull/695)

### microsoft/msbuild-extractor-sample (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #11 from danfiedler-msft/danfiedler/pin-actions](https://github.com/microsoft/msbuild-extractor-sample/commit/490fe4ccfb44afc39ee7668608fc92996e94ac9d) - `2026-12-02T16:42:54Z` - Ion Todirel (@itodirel) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/msbuild-extractor-sample/pull/11)

### MicrosoftDocs/.github (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Add skilling-content-agent to CLA bot list (#84)](https://github.com/MicrosoftDocs/.github/commit/de8d655d11f7f72b4fff6ec231cb0101c47660b0) - `2026-12-02T16:42:37Z` - Mark Smith (@markjulmar) - PR: [Add skilling-content-agent to CLA bot list](https://github.com/MicrosoftDocs/.github/pull/84)

### MicrosoftDocs/data-tools (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [Merge pull request #978 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/data-tools/commit/1c1577bec59f4b462a18f9683ebe5f46cd957c44) - `2026-12-02T16:42:03Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure-Samples/eventgrid-viewer-blazor (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Pin GitHub Actions to full-length commit SHAs (#29)](https://github.com/Azure-Samples/eventgrid-viewer-blazor/commit/b38397cb6a2d2558ee6618801dbd8e4e6070ef61) - `2026-12-02T16:28:47Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/eventgrid-viewer-blazor/pull/29)

### microsoft/dbt-fabricspark (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [chore(deps): consolidate Dependabot updates for v1.13.15 (#340)](https://github.com/microsoft/dbt-fabricspark/commit/cbe650dec9b8d0d12b9e22e7d455443e10ce5c00) - `2026-12-02T16:11:29Z` - Raki (@mdrakiburrahman) - PR: [chore(deps): consolidate Dependabot updates for v1.13.15](https://github.com/microsoft/dbt-fabricspark/pull/340)

### MicrosoftDocs/PowerShell-Docs (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Knowledge Partnership - Invalid author change (#13424)](https://github.com/MicrosoftDocs/PowerShell-Docs/commit/c142a568eefad9841eb4beb39b0265ffff9a182c) - `2026-12-02T16:08:59Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change](https://github.com/MicrosoftDocs/PowerShell-Docs/pull/13424)

### Azure-Samples/ms-identity-ciam-native-auth-android-sample (1 commit(s), signal 51)

Tags: `human-authored, release-language, samples`

- [Merge pull request #66 from Azure-Samples/spetrescu/native-auth-v2-re…](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-android-sample/commit/fb85fa73b11b07aaeb3ab81f5bca69e2ad962698) - `2026-12-02T15:55:53Z` - Sergei Demchenko (@antrix1989) - PR: [Remove experimental and preview wording from native auth sample](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-android-sample/pull/66)

### microsoft/webiq-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add Auto base prompt skill and guidance (#29)](https://github.com/microsoft/webiq-samples/commit/5691b1f11c6a4830a6d9488a8dc26db2943cb814) - `2026-12-02T14:37:25Z` - Jayanth Janardhan (@jayanth-janardhan) - PR: [Add Auto base prompt skill and guidance](https://github.com/microsoft/webiq-samples/pull/29)

### MicrosoftLearning/mslearn-ai-agent-impact (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, training, watchlist`

- [Merge pull request #3 from okalb/l400-caldova-exercises-3-4](https://github.com/MicrosoftLearning/mslearn-ai-agent-impact/commit/a496b2505b382ff16ad633d8f2933eec37604d81) - `2026-12-02T14:29:32Z` - Simon DIckenson (@salisburysimon) - PR: [Update Caldova Exercises 3 and 4 for local hands-on delivery](https://github.com/MicrosoftLearning/mslearn-ai-agent-impact/pull/3)

### dotnet/docs-maui (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Knowledge Partnership - Invalid author change (#3658)](https://github.com/dotnet/docs-maui/commit/04af60718a1f3fbaed7adccf188675e6b354b328) - `2026-12-02T13:36:32Z` - Dina Berry (MSFT) (@diberry) - PR: [Knowledge Partnership - Invalid author change](https://github.com/dotnet/docs-maui/pull/3658)

### dotnet/roslyn-api-docs (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure SDK, watchlist`

- [Remove ms.subservice = microsoft.codeanalysis paired with ms.service …](https://github.com/dotnet/roslyn-api-docs/commit/0cba9b27aaea368513ea491196df47c1269699bc) - `2026-12-02T13:26:18Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [[METADATA UPDATE][Merge by 2026-08-03] Global ms.service and ms.subservice metadata update](https://github.com/dotnet/roslyn-api-docs/pull/152)

### microsoft/viva-insights-sample-code (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #50 from microsoft/dependabot/github_actions/githu…](https://github.com/microsoft/viva-insights-sample-code/commit/9e2c3020f6641e4777e9c211ce63767d4d326a9e) - `2026-12-02T10:39:50Z` - Martin Chan (@martinctc) - PR: [build(deps): bump ruby/setup-ruby from 1.339.0 to 1.344.0 in the github-actions group](https://github.com/microsoft/viva-insights-sample-code/pull/50)

### microsoft/kiota-java (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #2271 from microsoft/dependabot/github_actions/cod…](https://github.com/microsoft/kiota-java/commit/cf86a3181444fbb3aae85b50eaf049fe0afa67e8) - `2026-12-02T10:37:39Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-java/pull/2271)

### microsoft/kiota-serialization-multipart-go (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #159 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-serialization-multipart-go/commit/3f70e17a9a04598f2ded13de9162edc355f00396) - `2026-12-02T10:36:53Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-serialization-multipart-go/pull/159)

### microsoft/kiota-dotnet (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [build(deps): bump the codeql group with 2 updates (#888)](https://github.com/microsoft/kiota-dotnet/commit/503b0739c14ba73ab55525852064ad82889832bb) - `2026-12-02T10:36:36Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the codeql group with 2 updates](https://github.com/microsoft/kiota-dotnet/pull/888)

### microsoft/kiota-serialization-text-go (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #203 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-serialization-text-go/commit/fb4b00ec42fb9e67dd01707932173b5b38abaf55) - `2026-12-02T10:36:07Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-text-go/pull/203)

### microsoft/kiota-serialization-json-go (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #250 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-serialization-json-go/commit/af12fb01c6bbf806336735a0d1e3c17a3183397c) - `2026-12-02T10:35:49Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump the codeql-actions group with 3 updates](https://github.com/microsoft/kiota-serialization-json-go/pull/250)

### microsoft/kiota-abstractions-go (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #336 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-abstractions-go/commit/8d4d27192b8fa6e1c2928e504789cde8795dba66) - `2026-12-02T10:35:33Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-abstractions-go/pull/336)

### microsoft/kiota-http-go (1 commit(s), signal 26)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #322 from microsoft/dependabot/github_actions/code…](https://github.com/microsoft/kiota-http-go/commit/655f42660628e37068a605d2efd336b821fe9e25) - `2026-12-02T10:35:17Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump the codeql group with 3 updates](https://github.com/microsoft/kiota-http-go/pull/322)

### Azure-Samples/iot-edge-opc-plc (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Skip image build stage for PR validation builds (#611)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/25bd194c479fd51dae660421e034ebe1eb04cace) - `2026-12-02T10:30:21Z` - Luis Cantero (@luiscantero) - PR: [Skip image build stage for PR validation builds](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/611)

</details>
