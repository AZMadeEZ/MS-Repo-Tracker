# Microsoft Ecosystem Daily Brief - 2026-12-04

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-04 21:31 UTC - Window: 31.6h from 2026-12-03 13:57 UTC to 2026-12-04 21:31 UTC.
> 149 repo(s) moved - 693 commit(s) - 23 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 23 release item(s) were detected during the window.
- Security-related changes appeared in Azure/azure-sdk-for-net, microsoft/amplifier-app-cli, dotnet/dotnet-api-docs.
- Start with human-authored changes in Azure/azure-sdk-for-net, microsoft/amplifier-app-cli, dotnet/dotnet-api-docs, dotnet/AspNetCore.Docs.
- 140 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16814 |
| Repositories after filters | 2511 |
| `pushed_at` candidates | 268 |
| Enrichment candidates | 268 |
| Repositories with movement | 149 |
| Default-branch commits | 693 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 100 | security_fix | human | low | [Promote System.ClientModel configuration and DI APIs to GA; keep the credential resolver APIs experimental](https://github.com/Azure/azure-sdk-for-net/pull/65245) | `2026-12-04T19:54:41Z` |
| [microsoft/amplifier-app-cli](https://github.com/microsoft/amplifier-app-cli) | 100 | security_fix | human | low | [security: enforce 'select, never define' for folder settings at run time](https://github.com/microsoft/amplifier-app-cli/pull/203) | `2026-12-04T16:20:52Z` |
| [dotnet/dotnet-api-docs](https://github.com/dotnet/dotnet-api-docs) | 100 | security_fix | human | low | [Clarify security guidance for restrictive XamlReader.Load and LoadAsync overloads](https://github.com/dotnet/dotnet-api-docs/pull/13308) | `2026-12-04T06:57:22Z` |
| [dotnet/dotnet-api-docs](https://github.com/dotnet/dotnet-api-docs) | 100 | security_fix | human | low | [Add security caution to Frame.SandboxExternalContent](https://github.com/dotnet/dotnet-api-docs/pull/13309) | `2026-12-04T06:55:21Z` |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 100 | security_fix | human | low | [Archive remaining security docs](https://github.com/dotnet/AspNetCore.Docs/pull/38254) | `2026-12-03T16:57:30Z` |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 100 | security_fix | human | low | [Document OpenApiSecurityScheme for interactive Swagger UI documentation](https://github.com/dotnet/AspNetCore.Docs/pull/37945) | `2026-12-03T14:53:37Z` |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 100 | release | human | low | [docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344) | `2026-12-04T21:13:29Z` |
| [microsoft/XBOX-MonoGame-NetRumble](https://github.com/microsoft/XBOX-MonoGame-NetRumble) | 100 | release | human | low | [Remove the version from the README banner and add a release badge](https://github.com/microsoft/XBOX-MonoGame-NetRumble/pull/30) | `2026-12-04T21:06:30Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | unknown | low | [@azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) | `2026-12-04T20:57:22Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) | `2026-12-04T20:49:26Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-core_1.62.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core_1.62.0) | `2026-12-04T20:47:05Z` |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 100 | release | human | low | [Add test fixtures for embedded Python in YAML](https://github.com/microsoft/pylance-release/pull/8342) | `2026-12-04T20:19:19Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 100 | release | human | low | [chore(pipeline): migrate release pipeline to azdo-pipelines template](https://github.com/Azure/LogicAppsUX/pull/9791) | `2026-12-04T19:58:26Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 100 | release | human | low | [[Storage] Update main changelog after Queue patch release](https://github.com/Azure/azure-sdk-for-python/pull/50245) | `2026-12-04T19:28:36Z` |
| [Azure-Samples/terraform-github-actions](https://github.com/Azure-Samples/terraform-github-actions) | 100 | release | human | low | [Pin GitHub Actions to latest release commit SHAs](https://github.com/Azure-Samples/terraform-github-actions/pull/41) | `2026-12-04T18:35:33Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 142 | 75 | 204 | 18 | 1 | [Promote System.ClientModel configuration and DI APIs to GA; keep the credential resolver APIs experimental](https://github.com/Azure/azure-sdk-for-net/pull/65245); [@azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1); [com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) |
| Unmapped Activity | 63 | 34 | 90 | 4 | 1 | [security: enforce 'select, never define' for folder settings at run time](https://github.com/microsoft/amplifier-app-cli/pull/203); [docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344); [Remove the version from the README banner and add a release badge](https://github.com/microsoft/XBOX-MonoGame-NetRumble/pull/30) |
| .NET | 26 | 12 | 43 | 1 | 4 | [Clarify security guidance for restrictive XamlReader.Load and LoadAsync overloads](https://github.com/dotnet/dotnet-api-docs/pull/13308); [Add security caution to Frame.SandboxExternalContent](https://github.com/dotnet/dotnet-api-docs/pull/13309); [Archive remaining security docs](https://github.com/dotnet/AspNetCore.Docs/pull/38254) |
| Identity | 15 | 4 | 15 | 0 | 0 | [Prevent DIY polling loops with server-side circuit breaker](https://github.com/microsoft/entrabot/pull/187); [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/0626b58c9e58b2a06d331d2957d174626abcd661); [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/89822389febeb1c3d674f096c414f0e28f5f83ef) |
| PowerShell | 11 | 5 | 12 | 0 | 0 | [feat(finops-hub): Add support for new price sheet schemas](https://github.com/microsoft/finops-toolkit/pull/2318); [Fix package name matching to ignore symbols like ® when omitted from query](https://github.com/microsoft/winget-cli/pull/6559); [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/8b05fdfaa3345dfca0467eb416215671ff5660c9) |
| Developer Tools | 10 | 2 | 10 | 0 | 0 | [Add scenario-specific customization cross-references to agent guides](https://github.com/microsoft/vscode-docs/pull/10820); [Update refactor-safely guide, add demo video, and refine docs-media learnings](https://github.com/microsoft/vscode-docs/pull/10819); [Update C# Dev Kit feedback instructions](https://github.com/microsoft/vscode-docs/pull/10824) |
| Microsoft 365 | 5 | 5 | 15 | 0 | 0 | [[Doc Improvement] Migrating content from Teams SDK -3](https://github.com/MicrosoftDocs/msteams-docs/pull/14817); [[Doc Improvement] Migrating content from Teams SDK -2](https://github.com/MicrosoftDocs/msteams-docs/pull/14815); [[Doc Improvement] Migrating content from Teams SDK -1](https://github.com/MicrosoftDocs/msteams-docs/pull/14814) |
| Windows | 4 | 3 | 5 | 0 | 0 | [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/cadbfed605b566125b8a41402e7e375e37238ed1); [Correct HotPatch table size example (#10767)](https://github.com/MicrosoftDocs/windowsserverdocs/commit/739ab6090781862ba217befc4b610d22d8f96135); [Revise technical support instructions for Partner Center (#3339)](https://github.com/MicrosoftDocs/windows-driver-docs/commit/9b24163ddfe7406961ccf9f362382b1fe49c3495) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Security-related change: Promote System.ClientModel configuration and DI APIs to GA; keep the credential resolver APIs experimental](https://github.com/Azure/azure-sdk-for-net/pull/65245) |
| 2 | [microsoft/amplifier-app-cli](https://github.com/microsoft/amplifier-app-cli) | [Security-related change: security: enforce 'select, never define' for folder settings at run time](https://github.com/microsoft/amplifier-app-cli/pull/203) |
| 3 | [dotnet/dotnet-api-docs](https://github.com/dotnet/dotnet-api-docs) | [Security-related change: Clarify security guidance for restrictive XamlReader.Load and LoadAsync overloads](https://github.com/dotnet/dotnet-api-docs/pull/13308) |
| 4 | [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | [Security-related change: Archive remaining security docs](https://github.com/dotnet/AspNetCore.Docs/pull/38254) |
| 5 | [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | [Release activity: docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344) |
| 6 | [microsoft/XBOX-MonoGame-NetRumble](https://github.com/microsoft/XBOX-MonoGame-NetRumble) | [Release activity: Remove the version from the README banner and add a release badge](https://github.com/microsoft/XBOX-MonoGame-NetRumble/pull/30) |
| 7 | [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [Release activity: @azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) |
| 8 | [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [Release activity: com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) |

## Noise and Automation

- 140 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure/azure-sdk, Azure-Samples/postgres-like-a-pro-vs-code, OfficeDev/Microsoft-Teams-Samples, microsoftgraph/msgraph-snippets-go, MicrosoftDocs/entra-docs.
- Noise mix: Dependency: 67, Docs: 44, CI/Infra: 18, Release: 3, Sample: 3, SDK: 2, Training: 1, Automation: 1.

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
| Detail batches | 5 |
| Repos counted | 268 |
| Repos enriched | 149 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 139 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 138 | docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 135 | docs, human-authored, product:Azure SDK, release-language, security, watchlist |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 133 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 132 | docs, human-authored, release, release-language, watchlist |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 129 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 129 | human-authored, release, release-language, samples, watchlist |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 128 | docs, human-authored, release, release-language, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 128 | docs, human-authored, product:Azure SDK, release, watchlist |
| [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | 118 | human-authored, release-language, samples, security, watchlist |
| [microsoft/fabric-data-agent-workshop](https://github.com/microsoft/fabric-data-agent-workshop) | 116 | human-authored, product:Azure AI, release, training, watchlist |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 115 | docs, human-authored, release, release-language |
| [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | 107 | human-authored, product:Azure SDK, samples, security, watchlist |
| [Azure-Samples/postgres-like-a-pro-vs-code](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code) | 106 | human-authored, samples, security, watchlist |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 104 | docs, human-authored, security, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 139 | products: Azure SDK; repos: Azure/azure-sdk-for-java; orgs: Azure; keywords: release, sdk |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 138 | products: Azure AI, Azure SDK; repos: Azure/azure-sdk-for-python; orgs: Azure; keywords: openai, release, sdk |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 135 | products: Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: copilot, sdk |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 133 | products: Azure SDK; orgs: Azure; keywords: release, sdk |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 132 | orgs: Azure; keywords: release |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 129 | products: Azure SDK; orgs: Azure; keywords: release, sdk |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 129 | orgs: Azure; keywords: release |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 128 | keywords: copilot, release |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 128 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: sdk |
| [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | 118 | keywords: release, security |
| [microsoft/fabric-data-agent-workshop](https://github.com/microsoft/fabric-data-agent-workshop) | 116 | products: Azure AI; keywords: agent |
| [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | 107 | products: Azure SDK; keywords: sdk, security |
| [Azure-Samples/postgres-like-a-pro-vs-code](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code) | 106 | keywords: security |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 104 | keywords: security |
| [Azure-Samples/decision-point](https://github.com/Azure-Samples/decision-point) | 104 | keywords: security |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | [SimpleChat 1.0.0](https://github.com/microsoft/simplechat/releases/tag/V1.0.0) | `2026-12-04T21:17:28Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) | `2026-12-04T20:57:22Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) | `2026-12-04T20:49:26Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-core_1.62.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core_1.62.0) | `2026-12-04T20:47:05Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [samples-d4fac26](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-d4fac26) | `2026-12-04T18:34:40Z` |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | [azure-core_1.16.5](https://github.com/Azure/azure-sdk-for-cpp/releases/tag/azure-core_1.16.5) | `2026-12-04T18:03:17Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/cosmos_4.10.3](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/cosmos_4.10.3) | `2026-12-04T17:57:10Z` |
| [microsoft/fabric-data-agent-workshop](https://github.com/microsoft/fabric-data-agent-workshop) | [2026.12](https://github.com/microsoft/fabric-data-agent-workshop/releases/tag/v1.0.5) | `2026-12-04T16:55:43Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager_2.67.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager_2.67.0) | `2026-12-04T08:28:12Z` |
| [dotnet/docfx](https://github.com/dotnet/docfx) | [v2.82.0](https://github.com/dotnet/docfx/releases/tag/v2.82.0) | `2026-12-04T06:41:24Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | [azure-mgmt-mongocluster_1.4.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-mongocluster_1.4.0b1) | `2026-12-04T03:42:22Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-batch_4.0.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-batch_4.0.0) | `2026-12-03T23:55:43Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | [samples-836cace](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-836cace) | `2026-12-03T23:18:10Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_data_cosmos@1.1.0](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos%401.1.0) | `2026-12-03T23:00:43Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_data_cosmos_driver@1.1.0](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_driver%401.1.0) | `2026-12-03T23:00:34Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | [azure_data_cosmos_macros@1.1.0](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_macros%401.1.0) | `2026-12-03T23:00:25Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/identity_4.15.0-beta.3](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/identity_4.15.0-beta.3) | `2026-12-03T20:50:03Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release v5.1015.3](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1015.3) | `2026-12-03T20:38:10Z` |
| [Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob) | [v1.1.1](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/releases/tag/v1.1.1) | `2026-12-03T19:15:38Z` |
| [Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob) | [v1.1.1](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob/releases/tag/v1.1.1) | `2026-12-03T19:12:40Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release v5.1015.2](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1015.2) | `2026-12-03T18:41:04Z` |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | [2026.4.102](https://github.com/microsoft/pylance-release/releases/tag/2026.4.102) | `2026-12-03T18:20:16Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release v5.1028.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1028.0) | `2026-12-03T17:08:13Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 0 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 5 |
| removed_repos | 0 |

## Recently Created Repositories

| Repository | Category | Created |
| --- | --- | --- |
| [MicrosoftLearning/EshopOnWebDN11](https://github.com/MicrosoftLearning/EshopOnWebDN11) | training | `2026-12-04T17:28:37Z` |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 84 |
| samples | 56 |
| training | 9 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| microsoft | 36 |
| Azure-Samples | 34 |
| MicrosoftDocs | 29 |
| Azure | 27 |
| dotnet | 12 |
| MicrosoftLearning | 4 |
| OfficeDev | 4 |
| microsoftgraph | 2 |
| SharePoint | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 139 | docs | 14 | 4 | `2026-12-04T18:20:37Z` |
| [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python) | 138 | docs | 13 | 1 | `2026-12-04T19:28:36Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 135 | docs | 26 | 0 | `2026-12-04T20:47:16Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 133 | docs | 8 | 3 | `2026-12-04T20:49:49Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 132 | docs | 7 | 3 | `2026-12-04T19:58:26Z` |
| [Azure/azure-sdk-for-cpp](https://github.com/Azure/azure-sdk-for-cpp) | 129 | docs | 4 | 1 | `2026-12-04T19:58:05Z` |
| [Azure/EdgeActionsSamples](https://github.com/Azure/EdgeActionsSamples) | 129 | samples | 4 | 2 | `2026-12-04T18:33:43Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 128 | docs | 13 | 3 | `2026-12-04T19:34:22Z` |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 128 | docs | 3 | 1 | `2026-12-04T21:13:29Z` |
| [Azure-Samples/ARGUS](https://github.com/Azure-Samples/ARGUS) | 118 | samples | 8 | 0 | `2026-12-04T10:36:18Z` |
| [microsoft/fabric-data-agent-workshop](https://github.com/microsoft/fabric-data-agent-workshop) | 116 | training | 1 | 1 | `2026-12-04T16:47:13Z` |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 115 | docs | 55 | 1 | `2026-12-04T21:16:38Z` |
| [OfficeDev/Microsoft-Teams-Samples](https://github.com/OfficeDev/Microsoft-Teams-Samples) | 107 | samples | 7 | 0 | `2026-12-04T05:54:22Z` |
| [Azure-Samples/postgres-like-a-pro-vs-code](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code) | 106 | samples | 6 | 0 | `2026-12-04T16:08:03Z` |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 104 | docs | 4 | 0 | `2026-12-04T13:57:20Z` |
| [Azure-Samples/decision-point](https://github.com/Azure-Samples/decision-point) | 104 | samples | 4 | 0 | `2026-12-03T22:35:33Z` |
| [dotnet/dotnet-api-docs](https://github.com/dotnet/dotnet-api-docs) | 103 | docs | 3 | 0 | `2026-12-04T06:57:22Z` |
| [microsoft/amplifier-app-cli](https://github.com/microsoft/amplifier-app-cli) | 101 | docs | 1 | 0 | `2026-12-04T16:20:52Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 100 | docs | 37 | 0 | `2026-12-04T18:11:27Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 98 | docs | 13 | 0 | `2026-12-04T18:37:19Z` |

## Repository Details

### microsoft/simplechat (55 commit(s), signal 115)

Tags: `docs, human-authored, release, release-language`

- Release: [SimpleChat 1.0.0](https://github.com/microsoft/simplechat/releases/tag/V1.0.0) - `2026-12-04T21:17:28Z`
- [Merge pull request #2055 from microsoft/Staging](https://github.com/microsoft/simplechat/commit/908ebad494fdb9a1320d50da294f6c206c6d7426) - `2026-12-04T21:16:38Z` - Paul Lizer (@paullizer) - PR: [Simple Chat 1.0.0](https://github.com/microsoft/simplechat/pull/2055)
- [Merge pull request #2056 from microsoft/Development](https://github.com/microsoft/simplechat/commit/dea32c0a35f744f3413a2cf18500094e032c5b1b) - `2026-12-04T21:16:17Z` - Paul Lizer (@paullizer) - PR: [Development to Staging for Simple Chat 1.0.0](https://github.com/microsoft/simplechat/pull/2056)
- [Merge main into Development so Staging and main line up for 1.0.0](https://github.com/microsoft/simplechat/commit/c753b612baec9f7b0dbbb253ef1fa841ff8bd879) - `2026-12-04T21:13:41Z` - Paul Lizer (@paullizer) - PR: [Development to Staging for Simple Chat 1.0.0](https://github.com/microsoft/simplechat/pull/2056)
- [Merge pull request #2054 from microsoft/Development](https://github.com/microsoft/simplechat/commit/926b3ac7642d7029a72dbaee75972c5be1a055b5) - `2026-12-04T21:11:15Z` - Paul Lizer (@paullizer) - PR: [Development -  1.0.0](https://github.com/microsoft/simplechat/pull/2054)
- [Merge pull request #2053 from paullizer/claude/simplechat-version-1-0-0](https://github.com/microsoft/simplechat/commit/64ead1c9ce19d86c1654a534f5637460e9ace618) - `2026-12-04T21:10:11Z` - Paul Lizer (@paullizer) - PR: [Move SimpleChat to version 1.0.0](https://github.com/microsoft/simplechat/pull/2053)

### MicrosoftDocs/fabric-docs (37 commit(s), signal 100)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3571 from MicrosoftDocs/main639320046674443101syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/4d0e66b56d4d5192671f0be07619174db363e757) - `2026-12-04T18:11:27Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3571)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/c65fa9daac2e7ca9f59e458a126b33008a53b6a2) - `2026-12-04T18:11:03Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3571)
- [Merge pull request #17704 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/3fd3fafa3e6e9d88e91779ae5f089c0006e3ed76) - `2026-12-04T18:06:58Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3571)
- [Confirm merge from repo_sync_working_branch to main to sync with http…](https://github.com/MicrosoftDocs/fabric-docs/commit/fb176d87a7415db1fbfc11ea629a188645f23d12) - `2026-12-04T17:54:51Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3571)
- [Plan billing (#17699)](https://github.com/MicrosoftDocs/fabric-docs/commit/8e7a217ea706ae4f2fd8bc6c7f993b8a258dcd98) - `2026-12-04T17:28:11Z` - deepthydileep (@deepthy-dileep) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3571)

### Azure/azure-sdk-for-net (26 commit(s), signal 135)

Tags: `docs, human-authored, product:Azure SDK, release-language, security, watchlist`

- [Make the CI analysis test fake honor the check-run filter (#65367)](https://github.com/Azure/azure-sdk-for-net/commit/11d99156352edc21959e930b793e4ff5680c7407) - `2026-12-04T20:47:16Z` - m-nash (@m-nash) - PR: [Make the CI analysis test fake honor the check-run filter](https://github.com/Azure/azure-sdk-for-net/pull/65367)
- [Cancel superseded pr-re-review runs and retry the Copilot CLI version…](https://github.com/Azure/azure-sdk-for-net/commit/fca6bf38653b754d27e70a619c0cb4a19ce30a0a) - `2026-12-04T20:43:31Z` - m-nash (@m-nash) - PR: [Cancel superseded pr-re-review runs and retry the Copilot CLI version probe](https://github.com/Azure/azure-sdk-for-net/pull/65355)
- [Promote System.ClientModel configuration and DI APIs to GA; keep the …](https://github.com/Azure/azure-sdk-for-net/commit/6d8d60062add1daa487b7bdb81bea0e652889d29) - `2026-12-04T19:54:41Z` - Jorge Rangel (@jorgerangel-msft) - PR: [Promote System.ClientModel configuration and DI APIs to GA; keep the credential resolver APIs experimental](https://github.com/Azure/azure-sdk-for-net/pull/65245)
- [Skip CI failure analysis when Azure Pipelines reruns the failed check…](https://github.com/Azure/azure-sdk-for-net/commit/43525eeff149da5836682eb1d57ee18add426ee3) - `2026-12-04T19:51:10Z` - m-nash (@m-nash) - PR: [Skip CI failure analysis when Azure Pipelines reruns the failed check](https://github.com/Azure/azure-sdk-for-net/pull/65354)
- [Read every package pin in pr-re-review's dependency report in linear …](https://github.com/Azure/azure-sdk-for-net/commit/ffc42d04c42e5ac7813f842b1e5eace80ba70b91) - `2026-12-04T19:35:15Z` - m-nash (@m-nash) - PR: [Read every package pin in pr-re-review's dependency report in linear time](https://github.com/Azure/azure-sdk-for-net/pull/65352)

### dotnet/docs (22 commit(s), signal 62)

Tags: `docs, human-authored`

- [Provide practical COM class example with properties, methods, events,…](https://github.com/dotnet/docs/commit/657306b1f59a35e9bcf1d7905bd9ee02174075b6) - `2026-12-04T20:40:54Z` - Manish Kumar (@Manish-1kumar) - PR: [Provide practical COM class example with properties, methods, events, and DispId (Fixes #41390, #37861)](https://github.com/dotnet/docs/pull/56690)
- [Restructure programming concepts overview with core paradigms and adv…](https://github.com/dotnet/docs/commit/4f20fa84364164e776ecd940e1dd916881dbaec3) - `2026-12-04T20:12:20Z` - Manish Kumar (@Manish-1kumar) - PR: [Restructure programming concepts overview with core paradigms and advanced topics (Fixes #38651)](https://github.com/dotnet/docs/pull/56688)
- [Document invariant validity positions and remediation for CS1961 (Fix…](https://github.com/dotnet/docs/commit/ea031f2fb26f67afe4ad10c64636c4534c392714) - `2026-12-04T20:10:10Z` - Manish Kumar (@Manish-1kumar) - PR: [Document invariant validity positions and remediation for CS1961 (Fixes #32014)](https://github.com/dotnet/docs/pull/56685)
- [Add InternalsVisibleToAttribute and compilation attributes to global …](https://github.com/dotnet/docs/commit/6462a82d6f4da885360a3d2c0b18ce12ea2feb87) - `2026-12-04T20:08:55Z` - Manish Kumar (@Manish-1kumar) - PR: [Add InternalsVisibleToAttribute and compilation attributes to global attributes reference (Fixes #42831)](https://github.com/dotnet/docs/pull/56644)
- [docs: fix spelling of parameter in il2111.md (#56850)](https://github.com/dotnet/docs/commit/65a5bb5dda68446a2575ffec63264c11c74c0d9d) - `2026-12-04T20:04:13Z` - Subham Kumar Keshari (@kumar246subham-afk) - PR: [docs: fix spelling of parameter in il2111.md](https://github.com/dotnet/docs/pull/56850)

### MicrosoftDocs/azure-docs (20 commit(s), signal 95)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/8ed046c75078299aa30dcb1b44e2895952524a40) - `2026-12-04T18:16:09Z` - Learn Build Service GitHub App
- [Merge pull request #323458 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/249f72c7c2774845c2653b5300d66fd89c9aff35) - `2026-12-04T18:11:29Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Document the auditAction effect (#128961) (#323444)](https://github.com/MicrosoftDocs/azure-docs/commit/ce8ca6b75ef9f327b4eafb53eb4d3e7115032572) - `2026-12-04T17:54:30Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323391 from Tonewall/docs/linux-consumption-power…](https://github.com/MicrosoftDocs/azure-docs/commit/438931ce29a6d2cac0bb648550b3ace3d326fe56) - `2026-12-04T17:29:03Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update and rename modern-authentication-methods-for-azure-vpn-client-…](https://github.com/MicrosoftDocs/azure-docs/commit/7cf45d376b81305a01114bf2f6fde71fce9c4975) - `2026-12-04T17:22:51Z` - kri1603 (@kri1603)

### MicrosoftDocs/visualstudio-docs (19 commit(s), signal 94)

Tags: `docs, human-authored, watchlist`

- [Document response files during MSBuild binary log replay (#11508)](https://github.com/MicrosoftDocs/visualstudio-docs/commit/b580740ea4d2a298d403f07287284f70abc8ab09) - `2026-12-04T16:17:59Z` - jfbqh8ewufh89efhe (@ccoquette) - PR: [Document response files during MSBuild binary log replay](https://github.com/MicrosoftDocs/visualstudio-docs/pull/11508)
- [Merge pull request #11507 from MicrosoftDocs/main639319324638605820sy…](https://github.com/MicrosoftDocs/visualstudio-docs/commit/80c12ce8151e47bc680563fdbae3a79db135c231) - `2026-12-03T22:08:05Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/visualstudio-docs/pull/11507)
- [Merging changes synced from https://github.com/MicrosoftDocs/visualst…](https://github.com/MicrosoftDocs/visualstudio-docs/commit/e220c500bb8c16ad914aa0e5f92d8e0c1f7277e3) - `2026-12-03T22:07:39Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/visualstudio-docs/pull/11507)
- [Merge pull request #15866 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/visualstudio-docs/commit/66e665584f5cdf334455102d20a114f904d60edb) - `2026-12-03T22:04:40Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/visualstudio-docs/pull/11507)
- [Describe the info bar appearance in Visual Studio 2026 (#11461)](https://github.com/MicrosoftDocs/visualstudio-docs/commit/f2e6ecaa489385f1f49aa95e5a89ba0a415f7219) - `2026-12-03T19:43:49Z` - Andrii Chebukin (@xperiandri) - PR: [Describe the info bar appearance in Visual Studio 2026](https://github.com/MicrosoftDocs/visualstudio-docs/pull/11461)

### dotnet/roslyn (18 commit(s), signal 93)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Avoid offering type refactorings when only members are selected (#86634)](https://github.com/dotnet/roslyn/commit/f1a3b89687417a8749a6c554e2bb1fbe39630dc0) - `2026-12-04T20:31:24Z` - David Barbet (@dibarbet) - PR: [Avoid offering type refactorings when only members are selected](https://github.com/dotnet/roslyn/pull/86634)
- [Filter ProjectData framework-pack analyzers to those the SDK enabled …](https://github.com/dotnet/roslyn/commit/75d6b3460cfa30691e747b08ce842cb550520555) - `2026-12-04T17:48:18Z` - Drew Noakes (@drewnoakes) - PR: [Filter ProjectData framework-pack analyzers to those the SDK enabled](https://github.com/dotnet/roslyn/pull/86643)
- [Merge branch 'main' into projectdata-framework-analyzer-selection](https://github.com/dotnet/roslyn/commit/a4de870d0e2e1396b92350373e2a4f605f17924a) - `2026-12-04T16:12:13Z` - Emanuel Fernandez Dell'Oca (@emaf) - PR: [Filter ProjectData framework-pack analyzers to those the SDK enabled](https://github.com/dotnet/roslyn/pull/86643)
- [Fix cross-drive paths in project data caches (#86706)](https://github.com/dotnet/roslyn/commit/c02124d30e56d207625215a83c96db9150d9cfa0) - `2026-12-04T16:07:38Z` - Drew Noakes (@drewnoakes) - PR: [Fix cross-drive paths in project data caches](https://github.com/dotnet/roslyn/pull/86706)
- [Keep trailing trivia in sync when reusing syntax nodes (#86582)](https://github.com/dotnet/roslyn/commit/ce0c96f0d2ce49825637d7e93c61be301ca113b3) - `2026-12-04T13:30:48Z` - Ian Qvist (@Genbox) - PR: [Keep trailing trivia in sync when reusing syntax nodes](https://github.com/dotnet/roslyn/pull/86582)

### microsoft/aspire-samples (18 commit(s), signal 58)

Tags: `docs, human-authored`

- [Fix flaky CustomResources integration test and improve wait timeout d…](https://github.com/microsoft/aspire-samples/commit/4bdbb8aaef20eb46487e24cbff2f25d99269a850) - `2026-12-04T20:02:44Z` - David Pine (@IEvangelist) - PR: [Fix flaky CustomResources integration test; better wait-timeout diagnostics](https://github.com/microsoft/aspire-samples/pull/2287)
- [Bump SkiaSharp from 4.157.0 to 4.158.0 (#2291)](https://github.com/microsoft/aspire-samples/commit/78a2b1912c4cfa18fa29e75235bfb336fc4e7393) - `2026-12-04T07:37:37Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump SkiaSharp from 4.157.0 to 4.158.0](https://github.com/microsoft/aspire-samples/pull/2291)
- [Bump SkiaSharp.NativeAssets.Linux.NoDependencies from 4.157.0 to 4.15…](https://github.com/microsoft/aspire-samples/commit/b4af80ec593a24ddc3a6631cdaa0d275ebebb8ac) - `2026-12-04T07:07:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump SkiaSharp.NativeAssets.Linux.NoDependencies from 4.157.0 to 4.158.0](https://github.com/microsoft/aspire-samples/pull/2292)
- [Bump Scalar.AspNetCore from 3.0.2 to 3.3.0 (#2290)](https://github.com/microsoft/aspire-samples/commit/14f649ef05550dc45341c5bd5d4a02c60e0eb16c) - `2026-12-04T07:05:38Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Scalar.AspNetCore from 3.0.2 to 3.3.0](https://github.com/microsoft/aspire-samples/pull/2290)
- [Bump Microsoft.Build.Tasks.Core from 18.11.0 to 18.12.2 (#2200)](https://github.com/microsoft/aspire-samples/commit/af72b4462217982905ba2db6ec7f93c3f41c803a) - `2026-12-04T03:55:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.Build.Tasks.Core from 18.11.0 to 18.12.2](https://github.com/microsoft/aspire-samples/pull/2200)

### MicrosoftDocs/SupportArticles-docs (16 commit(s), signal 91)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/a421eee65c96415c600e698099f705a691f79a93) - `2026-12-04T18:06:47Z` - Learn Build Service GitHub App
- [Merge pull request #13024 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/f58db0b01dd3f5e08e18b2746ec7817b377a7d84) - `2026-12-04T18:04:45Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Refresh Azure Serial Console screenshots and overview animation (#13008)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/dba8f6872d80877bedca169a3aaa523df1428c21) - `2026-12-04T17:02:56Z` - Mitchell Bifeld (@mbifeld)
- [AB#13327: AI Optimization and Freshness review: Servicing models for …](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/d90dbfc461e9f06c647b31ded545943f08cce298) - `2026-12-04T16:02:03Z` - Aarti Goyle (@aartig13)
- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/8dd6f8baa3740f3338007f71ace3c337a2f5283c) - `2026-12-04T02:06:18Z` - Learn Build Service GitHub App

### MicrosoftDocs/learn (15 commit(s), signal 90)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/1a68692441e6d870b84734fa7953823a8e23fb7c) - `2026-12-03T23:16:26Z` - Learn Build Service GitHub App
- [Merge pull request #57046 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/a53caeb2a9d20da5043478ba00bd2ecfc96e5e1f) - `2026-12-03T23:08:51Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Fix formatting and punctuation in language models section (#57044)](https://github.com/MicrosoftDocs/learn/commit/3ddcfb4f2bd12ce810ae8b0b500fb4a105c163d7) - `2026-12-03T22:59:53Z` - Bowen Yang (@Albertyang0)
- [Revise exercise instructions and update image link (#57045)](https://github.com/MicrosoftDocs/learn/commit/8ef86f4467cd7f8f5db0706aabca676634c08f10) - `2026-12-03T22:34:36Z` - Bowen Yang (@Albertyang0)
- [Update 4-exercise-return-values-input-parameters.yml (#57043)](https://github.com/MicrosoftDocs/learn/commit/706ab41f5b29e922534ef4003b6d71ae82da96fe) - `2026-12-03T20:08:16Z` - Bowen Yang (@Albertyang0)

### Azure/azure-sdk-for-java (14 commit(s), signal 139)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) - `2026-12-04T20:49:26Z`
- Release: [com.azure+azure-core_1.62.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core_1.62.0) - `2026-12-04T20:47:05Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager_2.67.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager_2.67.0) - `2026-12-04T08:28:12Z`
- Release: [com.azure.resourcemanager+azure-resourcemanager-batch_4.0.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-batch_4.0.0) - `2026-12-03T23:55:43Z`
- [Update GitHub Actions pins and scope Dependabot to Java-owned workflo…](https://github.com/Azure/azure-sdk-for-java/commit/f7fec684fa870f46c82b580a9fcb88bb44d3a305) - `2026-12-04T18:20:37Z` - vcolin7 (@vcolin7) - PR: [Update GitHub Actions pins and scope Dependabot to Java-owned workflows](https://github.com/Azure/azure-sdk-for-java/pull/51499)
- [Increment package versions for resourcemanager releases (#51503)](https://github.com/Azure/azure-sdk-for-java/commit/7f3b50888a4b39f3a1702888cfcbedc4bd129038) - `2026-12-04T09:47:52Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for resourcemanager releases](https://github.com/Azure/azure-sdk-for-java/pull/51503)
- [Fix Machine Learning live-test workspace storage kind (#50746)](https://github.com/Azure/azure-sdk-for-java/commit/e52b4e0db6e61c6f55fa77cc34ec76f5b2fd8e63) - `2026-12-04T08:55:58Z` - Weidong Xu (@weidongxu-microsoft) - PR: [Fix Machine Learning workspace live-test storage prerequisite](https://github.com/Azure/azure-sdk-for-java/pull/50746)
- [[Spring] Fix and clean up Spring dependency sync scripts (#51500)](https://github.com/Azure/azure-sdk-for-java/commit/7797cf125f91de812ec9edf4280ff8a336b92be8) - `2026-12-04T07:21:35Z` - Moary Chen (@moarychan) - PR: [[Spring] Fix and clean up Spring dependency sync scripts](https://github.com/Azure/azure-sdk-for-java/pull/51500)
- [Prepare azure-resourcemanager 2.67.0 release (#51498)](https://github.com/Azure/azure-sdk-for-java/commit/8a5e2bd36ca5a89f8b712a26190605bcaff5ee0f) - `2026-12-04T07:04:18Z` - Xiaofei Cao (@XiaofeiCao) - PR: [Prepare azure-resourcemanager 2.67.0 release](https://github.com/Azure/azure-sdk-for-java/pull/51498)

### Azure/azure-sdk-for-js (13 commit(s), signal 128)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [@azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) - `2026-12-04T20:57:22Z`
- Release: [@azure/cosmos_4.10.3](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/cosmos_4.10.3) - `2026-12-04T17:57:10Z`
- Release: [@azure/identity_4.15.0-beta.3](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/identity_4.15.0-beta.3) - `2026-12-03T20:50:03Z`
- [[EngSys] surface test failures in public pipeline checks (#40776)](https://github.com/Azure/azure-sdk-for-js/commit/b321c5fdc2e4c8a0dd06fb91c60ced82918c9995) - `2026-12-04T19:34:22Z` - Jeremy Meng (@jeremymeng) - PR: [[EngSys] surface test failures in public pipeline checks](https://github.com/Azure/azure-sdk-for-js/pull/40776)
- [[VoiceLive] Limit MCP tool telemetry (#41017)](https://github.com/Azure/azure-sdk-for-js/commit/0f123eee36734baa76d339127a555f2701e382b1) - `2026-12-04T18:44:36Z` - xitzhang (@xitzhang) - PR: [[VoiceLive] Limit MCP tool telemetry](https://github.com/Azure/azure-sdk-for-js/pull/41017)
- [[storage] Remove unused *OptionalParams from generated-classic-models…](https://github.com/Azure/azure-sdk-for-js/commit/b4c0b701245b80637cc071832c2a324f81bf2060) - `2026-12-04T18:36:18Z` - Jeremy Meng (@jeremymeng) - PR: [[storage] Remove unused *OptionalParams from generated-classic-models.ts](https://github.com/Azure/azure-sdk-for-js/pull/41014)
- [Fix Azure VM detection in Statsbeat and Use Upstream Resource Detecto…](https://github.com/Azure/azure-sdk-for-js/commit/319d29d6006f69179ab929d793e2be686fb37289) - `2026-12-04T18:28:17Z` - Jackson Weber (@JacksonWeber) - PR: [Fix Azure VM detection in Statsbeat and Use Upstream Resource Detectors](https://github.com/Azure/azure-sdk-for-js/pull/40992)
- [Fix Schema Registry operation request options (#40106)](https://github.com/Azure/azure-sdk-for-js/commit/9ba9a2069de2e98df14ad04c5b1198a090971a74) - `2026-12-04T17:59:36Z` - RKS (@rksharma-owg) - PR: [Fix Schema Registry operation request options](https://github.com/Azure/azure-sdk-for-js/pull/40106)

### Azure/azure-sdk-for-python (13 commit(s), signal 138)

Tags: `docs, human-authored, product:Azure AI, product:Azure SDK, release, release-language, watchlist`

- Release: [azure-mgmt-mongocluster_1.4.0b1](https://github.com/Azure/azure-sdk-for-python/releases/tag/azure-mgmt-mongocluster_1.4.0b1) - `2026-12-04T03:42:22Z`
- [[Storage] Update main changelog after Queue patch release (#50245)](https://github.com/Azure/azure-sdk-for-python/commit/f30cd9cb517beb3694aa703d1fafc5fddd89fe66) - `2026-12-04T19:28:36Z` - Jacob Lauzon (@jalauzon-msft) - PR: [[Storage] Update main changelog after Queue patch release](https://github.com/Azure/azure-sdk-for-python/pull/50245)
- [Add multi-endpoint routing benchmarks (#50143)](https://github.com/Azure/azure-sdk-for-python/commit/d7c55ff6327950a3a930a8f3b7479210960bc916) - `2026-12-04T17:44:57Z` - Radhika Gupta (@rads-1996) - PR: [Add multi-endpoint routing benchmarks](https://github.com/Azure/azure-sdk-for-python/pull/50143)
- [Bump @azure-tools/openai-typespec to 1.36.0 and add @typespec/http-cl…](https://github.com/Azure/azure-sdk-for-python/commit/4c2c458ee88bdbf5e55d2f2977791ff9d70a0c6f) - `2026-12-04T16:32:43Z` - Glenn Harper (@glharper) - PR: [Bump @azure-tools/openai-typespec to 1.36.0 and add @typespec/http-client to emitter package](https://github.com/Azure/azure-sdk-for-python/pull/50242)
- [[AutoPR azure-mgmt-mongocluster]-generated-from-SDK Generation - Pyth…](https://github.com/Azure/azure-sdk-for-python/commit/61d6803fd1f944b845cf63e11a27b054c8a61ca6) - `2026-12-04T01:24:29Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[AutoPR azure-mgmt-mongocluster]-generated-from-SDK Generation - Python-7126761](https://github.com/Azure/azure-sdk-for-python/pull/50181)
- [Normalize sampler names for case-insensitive, whitespace-tolerant mat…](https://github.com/Azure/azure-sdk-for-python/commit/e713c8c97d759dc2c164840cd1d6bab271a9441e) - `2026-12-03T22:05:43Z` - Radhika Gupta (@rads-1996) - PR: [Normalize sampler names for case-insensitive, whitespace-tolerant matching](https://github.com/Azure/azure-sdk-for-python/pull/50235)

### MicrosoftDocs/sql-docs (13 commit(s), signal 98)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/52301b3365270c2e75327c7df78cb1850e824c6f) - `2026-12-04T18:37:19Z` - Learn Build Service GitHub App
- [Merge pull request #38920 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/5f7cfb8d0854665f83822872d7a0b84a016b980f) - `2026-12-04T18:34:48Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #38919 from danimir/docs/mi-link-overview-replicat…](https://github.com/MicrosoftDocs/sql-docs/commit/0497d1159be5c1a1a93e748f8bd0531fb30d2d2b) - `2026-12-04T17:24:58Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Simplify link overview version and replica requirements](https://github.com/MicrosoftDocs/sql-docs/commit/4a4e477f6a5ad71ddc4bad365c1c34f9b01c883b) - `2026-12-04T16:53:10Z` - danimir (@danimir)
- [Clarify replication compatibility in Managed Instance link overview](https://github.com/MicrosoftDocs/sql-docs/commit/6c5e863002a51b150939535affd5eacc56b055c4) - `2026-12-04T16:37:50Z` - danimir (@danimir)

### MicrosoftDocs/entra-docs (13 commit(s), signal 88)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15163 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/e50dcde5df647e2570c2bd8b529ad176f7675d34) - `2026-12-04T13:43:45Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update dropboxforbusiness-provisioning-tutorial.md (#15126)](https://github.com/MicrosoftDocs/entra-docs/commit/3adfec45e26dd707d2eb25e64e4fdf7acc3c0dc8) - `2026-12-04T08:57:14Z` - Hamsika-45 (@Hamsika-45)
- [Merge pull request #15161 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/a8cf7a327513a3060c6a018e107246ddf6c56c3f) - `2026-12-04T08:39:13Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15158 from marinasanchezz1/docs/sms-voice-passkey…](https://github.com/MicrosoftDocs/entra-docs/commit/3af0a0fe8f759012352caa0b28c7c8f356ddf317) - `2026-12-03T23:34:19Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Merge pull request #15160 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/ca63595a9f0712de0744999da94de564e3450708) - `2026-12-03T23:33:32Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### MicrosoftDocs/azure-compute-docs (13 commit(s), signal 88)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/0d44bddf93ee7e471e576c82a3086483093c9a1f) - `2026-12-03T18:04:21Z` - Learn Build Service GitHub App
- [Merge pull request #4479 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-compute-docs/commit/65a7ea68309fe38fb090bfcf16754e9ce8f0a2f1) - `2026-12-03T18:03:20Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Replace invalid ownership aliases (#4478)](https://github.com/MicrosoftDocs/azure-compute-docs/commit/ec8e1b302cf26f12f68b8590ae351b020ab92986) - `2026-12-03T17:34:34Z` - Dina Berry (MSFT) (@diberry)
- [Replace invalid ownership aliases (#4477)](https://github.com/MicrosoftDocs/azure-compute-docs/commit/2d8250d10e699c9f536f4b6673dd7693c73b668e) - `2026-12-03T17:34:26Z` - Dina Berry (MSFT) (@diberry)
- [Replace invalid ownership aliases (#4476)](https://github.com/MicrosoftDocs/azure-compute-docs/commit/c4f60603140ff5e48552542218a3c95193b7b4e1) - `2026-12-03T17:34:19Z` - Dina Berry (MSFT) (@diberry)

### MicrosoftDocs/power-platform (12 commit(s), signal 87)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/8b05fdfaa3345dfca0467eb416215671ff5660c9) - `2026-12-04T19:05:28Z` - Learn Build Service GitHub App
- [Merge pull request #12302 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-platform/commit/25ccac86a796d59f7593d298c543a52a9ffe2b0a) - `2026-12-04T19:03:48Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Enhance alerts documentation with notification settings (#12297)](https://github.com/MicrosoftDocs/power-platform/commit/7ca1627539668980815d93125e4390d23ca55584) - `2026-12-04T15:34:19Z` - Arjun Mayur (@arjunmayur)
- [Clarify Dataverse guest access scope and controls (#12294)](https://github.com/MicrosoftDocs/power-platform/commit/49d9d6d48c9e5da98f122744d51a8884f10aca49) - `2026-12-04T15:00:17Z` - Gregg Barker (@Greggbarker-MS)
- [Merging changes synced from https://github.com/MicrosoftDocs/power-pl…](https://github.com/MicrosoftDocs/power-platform/commit/b01af577acf58662c28098f3c4dd30fb8b6ed3b2) - `2026-12-04T13:05:36Z` - Learn Build Service GitHub App

### MicrosoftDocs/dynamics365smb-devitpro-pb (12 commit(s), signal 87)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/89822389febeb1c3d674f096c414f0e28f5f83ef) - `2026-12-04T19:04:09Z` - Learn Build Service GitHub App
- [Merge pull request #8196 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/1f734ef33dcac9a06034547e515aacc4669527e0) - `2026-12-04T19:03:17Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Confirm merge from repo_sync_working_branch to main to sync with http…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/0264296ddd36140beed3ec08ebf83ee50459d3d7) - `2026-12-04T14:12:21Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [FieldRef.Value: Format(FieldRef) and Format(FieldRef.Value) return th…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/f41139f6668ad81c78b6d95083d5c9caa9a66f23) - `2026-12-04T14:06:57Z` - Stefan Maroń (@StefanMaron) - PR: [FieldRef.Value: Format(FieldRef) and Format(FieldRef.Value) return the same text](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/pull/3663)
- [Working with media: the MediaSet copy statement runs for any table an…](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/commit/2eb91c210a8d9984cc6b76b261d38915fe017d4e) - `2026-12-04T14:03:23Z` - Stefan Maroń (@StefanMaron) - PR: [Working with media: the MediaSet copy statement runs for any table and field](https://github.com/MicrosoftDocs/dynamics365smb-devitpro-pb/pull/3660)

### Azure/AI-Landing-Zones (12 commit(s), signal 87)

Tags: `docs, human-authored, watchlist`

- [docs: shorten deploy app only nav and balance workflow legend](https://github.com/Azure/AI-Landing-Zones/commit/40f7d830e0cf5e86d519ac4d6e689e8f2031d19b) - `2026-12-04T14:09:53Z` - Paulo Lacerda (@placerda)
- [docs: add deploy to an existing landing zone guide](https://github.com/Azure/AI-Landing-Zones/commit/4415cbbecead982873a143279aaff4b35b5e82e5) - `2026-12-04T03:56:22Z` - Paulo Lacerda (@placerda)
- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/90c6b8bfc7413f40d0ba980d0414b946fc1fa8c7) - `2026-12-04T00:36:15Z` - github-actions[bot] (@github-actions[bot])
- [docs: clarify infra-only entry point](https://github.com/Azure/AI-Landing-Zones/commit/e9c799a08ae61091dbe8e0b41837e96a98855499) - `2026-12-03T21:03:22Z` - Paulo Lacerda (@placerda)
- [docs: simplify engineering workflow diagram categories](https://github.com/Azure/AI-Landing-Zones/commit/e6740f78263c9732e7df80a6fd7b30b980bab6b9) - `2026-12-03T16:41:22Z` - Paulo Lacerda (@placerda)

### MicrosoftDocs/Advertising (10 commit(s), signal 85)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/df4f0ddbe661af51244f08136a8d7e0aefdb3ff4) - `2026-12-03T23:45:21Z` - Learn Build Service GitHub App
- [New Bulk records (#838)](https://github.com/MicrosoftDocs/Advertising/commit/9da14505da18c86d9eeac6c92147b2496e47441c) - `2026-12-03T23:44:33Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/c124035029c433bbe5d0f436023143e0ebfd3f9f) - `2026-12-03T23:28:32Z` - Learn Build Service GitHub App
- [Api updates 12 3 (#837)](https://github.com/MicrosoftDocs/Advertising/commit/7411fbea4e0393470d79f1990a9093684514396f) - `2026-12-03T23:27:50Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/3bb4d644667431f61c28e280d0c345d6fbe88fc0) - `2026-12-03T21:28:28Z` - Learn Build Service GitHub App

### MicrosoftDocs/msteams-docs (9 commit(s), signal 84)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Updates (#14817)](https://github.com/MicrosoftDocs/msteams-docs/commit/49a525e591b1e24e22d52af5eacc8fafd2bf1c81) - `2026-12-04T18:41:43Z` - SirajShaik-MSFT (@SirajShaik-MSFT) - PR: [[Doc Improvement] Migrating content from Teams SDK -3](https://github.com/MicrosoftDocs/msteams-docs/pull/14817)
- [[Doc Improvement] Migrating content from Teams SDK -2 (#14815)](https://github.com/MicrosoftDocs/msteams-docs/commit/89b84ed4aec5b8e75c00cf53540163646f27d293) - `2026-12-04T18:03:02Z` - SirajShaik-MSFT (@SirajShaik-MSFT) - PR: [[Doc Improvement] Migrating content from Teams SDK -2](https://github.com/MicrosoftDocs/msteams-docs/pull/14815)
- [[Doc Improvement] Migrating content from Teams SDK -1 (#14814)](https://github.com/MicrosoftDocs/msteams-docs/commit/85cb39d291d89588f64731a97c5dd203c8dffaf3) - `2026-12-04T17:57:07Z` - SirajShaik-MSFT (@SirajShaik-MSFT) - PR: [[Doc Improvement] Migrating content from Teams SDK -1](https://github.com/MicrosoftDocs/msteams-docs/pull/14814)
- [Document rich change notifications for meeting AI insights (#14699)](https://github.com/MicrosoftDocs/msteams-docs/commit/e356f894995647cfef05396826b712d495d9f3f9) - `2026-12-04T17:20:49Z` - Kanchan Mitra (@kanchm) - PR: [Document rich change notifications for meeting AI insights](https://github.com/MicrosoftDocs/msteams-docs/pull/14699)
- [Migrate CLI reference from SDK site (#14807)](https://github.com/MicrosoftDocs/msteams-docs/commit/50a3cfebdd7cf1a44eaa204efa38f1a823f2fcbd) - `2026-12-03T21:40:15Z` - Nick Walker (@nickwalkmsft) - PR: [Migrate CLI reference from SDK site](https://github.com/MicrosoftDocs/msteams-docs/pull/14807)

### Azure/azure-sdk-for-rust (8 commit(s), signal 133)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure_data_cosmos@1.1.0](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos%401.1.0) - `2026-12-03T23:00:43Z`
- Release: [azure_data_cosmos_driver@1.1.0](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_driver%401.1.0) - `2026-12-03T23:00:34Z`
- Release: [azure_data_cosmos_macros@1.1.0](https://github.com/Azure/azure-sdk-for-rust/releases/tag/azure_data_cosmos_macros%401.1.0) - `2026-12-03T23:00:25Z`
- [[Cosmos] Fixes in-memory emulator binary negotiation for feature-qual…](https://github.com/Azure/azure-sdk-for-rust/commit/1dbbc6d1ea3cbddb9cfaeea3fc2d97f28ba1fcf6) - `2026-12-04T20:49:49Z` - Kushagra Thapar (@kushagraThapar) - PR: [[Cosmos] Fixes in-memory emulator binary negotiation for feature-qualified format tokens](https://github.com/Azure/azure-sdk-for-rust/pull/5717)
- [Update query routing spec (#5713)](https://github.com/Azure/azure-sdk-for-rust/commit/d330357359b5560d46bb0675fef75c0476832324) - `2026-12-04T20:23:48Z` - Fabian Meiswinkel (@FabianMeiswinkel) - PR: [Update query routing spec](https://github.com/Azure/azure-sdk-for-rust/pull/5713)
- [Fix Resource Manager polling edge cases (#5649)](https://github.com/Azure/azure-sdk-for-rust/commit/96541b93806521a32e50dabbd555a026c292862a) - `2026-12-04T19:32:08Z` - Heath Stewart (@heaths) - PR: [Fix Resource Manager polling edge cases](https://github.com/Azure/azure-sdk-for-rust/pull/5649)
- [Bump github/gh-aw-actions/setup-cli from 1.3.1 to 1.4.0 in the github…](https://github.com/Azure/azure-sdk-for-rust/commit/dfd97a5ed13763b3fc093e432ce63eec8130284f) - `2026-12-04T00:19:55Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/gh-aw-actions/setup-cli from 1.3.1 to 1.4.0 in the github-actions group](https://github.com/Azure/azure-sdk-for-rust/pull/5703)
- [Increment versions for cosmos releases (#5709)](https://github.com/Azure/azure-sdk-for-rust/commit/09cce7ecc28182ff86a3a4d95a1cd3c6556e32d7) - `2026-12-04T00:19:28Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment versions for cosmos releases](https://github.com/Azure/azure-sdk-for-rust/pull/5709)

### Azure-Samples/ARGUS (8 commit(s), signal 118)

Tags: `human-authored, release-language, samples, security, watchlist`

- [Merge pull request #66: npm security updates and Node.js 26 LTS](https://github.com/Azure-Samples/ARGUS/commit/0d26e5c25b1883cc621ddf62309f6f4c08e8d992) - `2026-12-04T10:36:18Z` - albertaga27 (@albertaga27) - PR: [Resolve npm Dependabot alerts and upgrade to Next.js 16 / Node.js 26](https://github.com/Azure-Samples/ARGUS/pull/66)
- [Remediate npm alerts and upgrade the frontend to Node.js 26](https://github.com/Azure-Samples/ARGUS/commit/7ea26c28aaa44db2b3cb447c940125d8d91067a9) - `2026-12-04T10:27:04Z` - albertaga27 (@AlbertoAGA27) - PR: [Resolve npm Dependabot alerts and upgrade to Next.js 16 / Node.js 26](https://github.com/Azure-Samples/ARGUS/pull/66)
- [Merge pull request #56: pin actions, fix CI, and pause Azure releases](https://github.com/Azure-Samples/ARGUS/commit/00b4323ea49b3f2148918d94610555d4d3ad463f) - `2026-12-04T09:12:14Z` - albertaga27 (@albertaga27) - PR: [Fix/actions pinning python alerts](https://github.com/Azure-Samples/ARGUS/pull/56)
- [Pause Azure releases until deployment targets are verified](https://github.com/Azure-Samples/ARGUS/commit/f2bd72b3f63dfeadba47ff5835f437d114ce7454) - `2026-12-04T08:55:53Z` - albertaga27 (@AlbertoAGA27) - PR: [Fix/actions pinning python alerts](https://github.com/Azure-Samples/ARGUS/pull/56)
- [Run pytest with the repository on Python's import path](https://github.com/Azure-Samples/ARGUS/commit/831768f9bccba4e94b69907be23b56425febd3a9) - `2026-12-04T08:38:11Z` - albertaga27 (@AlbertoAGA27) - PR: [Fix/actions pinning python alerts](https://github.com/Azure-Samples/ARGUS/pull/56)

### MicrosoftDocs/quantum-docs (7 commit(s), signal 82)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/quantum-…](https://github.com/MicrosoftDocs/quantum-docs/commit/b4278ae0883e00beba099db89d085eb64a758253) - `2026-12-04T21:02:26Z` - Learn Build Service GitHub App
- [Merge pull request #1731 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/quantum-docs/commit/853e8d62645800807d25f892fc18cb9c03e27e3d) - `2026-12-04T21:01:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Fixed typo note (#1729)](https://github.com/MicrosoftDocs/quantum-docs/commit/8d69128a305136bb9a6e80535f858e8613673c47) - `2026-12-04T20:55:45Z` - Jeremy (@jlehnersd)
- [Merging changes synced from https://github.com/MicrosoftDocs/quantum-…](https://github.com/MicrosoftDocs/quantum-docs/commit/82ad4c03daa02865dab306e919882db06bc8e573) - `2026-12-03T19:02:55Z` - Learn Build Service GitHub App
- [Merge pull request #1728 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/quantum-docs/commit/47d3bb2d93e233272e62613f1aed0b34293db785) - `2026-12-03T19:02:32Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure/LogicAppsUX (7 commit(s), signal 132)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [Release v5.1015.3](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1015.3) - `2026-12-03T20:38:10Z`
- Release: [Release v5.1015.2](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1015.2) - `2026-12-03T18:41:04Z`
- Release: [Release v5.1028.0](https://github.com/Azure/LogicAppsUX/releases/tag/v5.1028.0) - `2026-12-03T17:08:13Z`
- [chore(pipeline): migrate release pipeline to azdo-pipelines template …](https://github.com/Azure/LogicAppsUX/commit/a2290335dafbaffa38834648d1f002fbe0920d69) - `2026-12-04T19:58:26Z` - Brian Lam (@lambrianmsft) - PR: [chore(pipeline): migrate release pipeline to azdo-pipelines template](https://github.com/Azure/LogicAppsUX/pull/9791)
- [fix(pr-explainer): rebrand public output to PR Review Helper (#9794)](https://github.com/Azure/LogicAppsUX/commit/bf2b6bb98d7f0633843b20bdf158fa395f482abd) - `2026-12-04T16:23:55Z` - Krrish Mittal (@takyyon) - PR: [fix(pr-explainer): rebrand public output to PR Review Helper](https://github.com/Azure/LogicAppsUX/pull/9794)
- [fix(pr-explainer): allow repo maintainers with private org membership…](https://github.com/Azure/LogicAppsUX/commit/74a782e13b4e227d9964be92e89d5c56d4a2b4ad) - `2026-12-04T00:39:07Z` - Krrish Mittal (@takyyon) - PR: [fix(pr-explainer): allow repo maintainers with private org membership and personal forks](https://github.com/Azure/LogicAppsUX/pull/9793)
- [fix(vscode): Azure connectors setup prompt on codeful ConnectionView …](https://github.com/Azure/LogicAppsUX/commit/2b4397c28c978f918d2b231dee6602156b5eafc4) - `2026-12-03T23:23:47Z` - Andrew Eldridge (@andrew-eldridge) - PR: [fix(vscode): Azure connectors setup prompt on codeful ConnectionView](https://github.com/Azure/LogicAppsUX/pull/9787)
- [chore(pipeline): force 1ES SDL eslint to Node 24 (#9789)](https://github.com/Azure/LogicAppsUX/commit/0ced4845c5780b53b7e6dfdce4c38625ccd07862) - `2026-12-03T21:26:08Z` - Brian Lam (@lambrianmsft) - PR: [chore(pipeline): force 1ES SDL eslint to Node 24](https://github.com/Azure/LogicAppsUX/pull/9789)

### microsoft/BuildXL (7 commit(s), signal 47)

Tags: `human-authored, samples`

- [Merged PR 970627: Fix worker shutdown crash after orchestrator termin…](https://github.com/microsoft/BuildXL/commit/bc4dfab7630d5e881f17535d0b48e66484898407) - `2026-12-04T19:39:06Z` - Viv Siless (@vsiless)
- [Merged PR 980458: Delete corrupt blobs during content recovery on eph…](https://github.com/microsoft/BuildXL/commit/42a614502fa4cd2955f19023b7938bd1f23d1238) - `2026-12-04T18:48:12Z` - Viv Siless (@vsiless)
- [Merged PR 974362: Reduce Rush test execution cost](https://github.com/microsoft/BuildXL/commit/02ae94ec4321dee949fa5b7bc1d52043ad984599) - `2026-12-04T01:31:56Z` - Michael Pysson (@mpysson)
- [Merged PR 978927: Add import and named exports to the MSBuild resolver](https://github.com/microsoft/BuildXL/commit/45d5731e51e4d2c6b2577e22362869749e3975a4) - `2026-12-04T01:22:40Z` - Suvam Mukherjee
- [Merged PR 981531: Don't sign Debug binaries that aren't shipped](https://github.com/microsoft/BuildXL/commit/91dba767d225d626cc9264a29853ae50247be550) - `2026-12-04T01:07:27Z` - Michael Pysson (@mpysson)

### OfficeDev/Microsoft-Teams-Samples (7 commit(s), signal 107)

Tags: `human-authored, product:Azure SDK, samples, security, watchlist`

- [Merge pull request #2534 from OfficeDev/dependabot/npm_and_yarn/sampl…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/a44a4b8e6981bcdc5ea2ec13ce516d37f55f5dd6) - `2026-12-04T05:54:22Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [build(deps): bump the npm-security group across 1 directory with 2 updates](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2534)
- [Merge pull request #2535 from OfficeDev/dependabot/npm_and_yarn/sampl…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/4c3db2aec7876bb57c4b823f71b6145e633877b6) - `2026-12-04T05:54:01Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /samples/TeamsSDK/Archived/meetings-app-icon-badging/nodejs](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2535)
- [Merge pull request #2536 from OfficeDev/dependabot/npm_and_yarn/sampl…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/e87916bb9a85fb61aa369d48bd2eea543983e5cc) - `2026-12-04T05:53:54Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [build(deps): bump ws from 7.5.10 to 7.5.14 in /samples/TeamsSDK/Archived/meetings-app-icon-badging/nodejs](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2536)
- [Merge pull request #2537 from OfficeDev/dependabot/npm_and_yarn/sampl…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/00818cf1258929dee42c1f063d67e534593c85f0) - `2026-12-04T05:53:43Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /samples/TeamsSDK/Archived/meetings-notification/nodejs](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2537)
- [Merge pull request #2538 from OfficeDev/dependabot/npm_and_yarn/sampl…](https://github.com/OfficeDev/Microsoft-Teams-Samples/commit/8b700da2a0ed9d98e4626977afd6c9a7706f47d9) - `2026-12-04T05:53:35Z` - Harikrishnan-MSFT (@Harikrishnan-MSFT) - PR: [build(deps): bump ws from 7.5.10 to 7.5.14 in /samples/TeamsSDK/Archived/meetings-notification/nodejs](https://github.com/OfficeDev/Microsoft-Teams-Samples/pull/2538)

### dotnet/efcore (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Preserve dotted migrations bundle names without .exe (#39895)](https://github.com/dotnet/efcore/commit/7c12604fcbb2384191b714192577cdfc8487bc99) - `2026-12-04T21:14:07Z` - Manish Kumar (@Manish-1kumar) - PR: [Preserve dotted migrations bundle names without .exe](https://github.com/dotnet/efcore/pull/39895)
- [Fix primitive collection scaffolding (#39875)](https://github.com/dotnet/efcore/commit/6228424d241924132ea7f4e9190a8b6b5d15f51a) - `2026-12-04T19:38:20Z` - Denys Shulhin (@EJ-Snowden) - PR: [Fix primitive collection scaffolding](https://github.com/dotnet/efcore/pull/39875)
- [Fix JSON_CONTAINS for nested JSON documents (#39715)](https://github.com/dotnet/efcore/commit/b30752bba3d52266a490d1ac6df18de974e64ecd) - `2026-12-04T10:11:27Z` - Jiri Cincura ↹ (@cincuranet) - PR: [Fix JSON_CONTAINS for nested JSON documents](https://github.com/dotnet/efcore/pull/39715)
- [Add opt-in EnableExceptionLogging to include exceptions in failure lo…](https://github.com/dotnet/efcore/commit/ed886194bdf68bbca1252e5d4b8452e5ae3ef17f) - `2026-12-04T08:39:40Z` - Simon Cropp (@SimonCropp) - PR: [Add opt-in EnableExceptionLogging to include exceptions in failure logs](https://github.com/dotnet/efcore/pull/39912)
- [Resolve the principal table of alternate keys on entity splitting fra…](https://github.com/dotnet/efcore/commit/6fcaff7aeafaf640d9d5387928aa503d087338c7) - `2026-12-03T23:33:33Z` - Armin Azar (@armin-azar) - PR: [Resolve the principal table of alternate keys on entity splitting fragments](https://github.com/dotnet/efcore/pull/39911)

### microsoft/AZD-for-beginners (6 commit(s), signal 56)

Tags: `human-authored, release-language, samples`

- [Merge pull request #170 from hyoshioka0128/patch-55](https://github.com/microsoft/AZD-for-beginners/commit/1c48fae97fa410782ae39ec76c297b095dc44861) - `2026-12-04T19:53:34Z` - Lee Stott (@leestott) - PR: [Translate course title to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/170)
- [Merge pull request #169 from hyoshioka0128/patch-54](https://github.com/microsoft/AZD-for-beginners/commit/a827d66beb41075658ffd8429730f0bcbd9f1a99) - `2026-12-04T19:53:24Z` - Lee Stott (@leestott) - PR: [Update changelog for AZD beginner version](https://github.com/microsoft/AZD-for-beginners/pull/169)
- [Merge pull request #168 from hyoshioka0128/patch-53](https://github.com/microsoft/AZD-for-beginners/commit/1c33a68d0398859ffb5463d7eb8697463dc5c287) - `2026-12-04T19:53:14Z` - Lee Stott (@leestott) - PR: [Update Japanese translation for installation instructions](https://github.com/microsoft/AZD-for-beginners/pull/168)
- [Translate course title to Japanese](https://github.com/microsoft/AZD-for-beginners/commit/cebba43fbff64f1dc49eeb74cfc3750ea901152c) - `2026-12-04T16:00:34Z` - Hiroshi Yoshioka (@hyoshioka0128) - PR: [Translate course title to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/170)
- [Update changelog for AZD beginner version](https://github.com/microsoft/AZD-for-beginners/commit/7ce5cccca29e9c5ed46bee2a95d5f170f9f3e705) - `2026-12-03T16:44:10Z` - Hiroshi Yoshioka (@hyoshioka0128) - PR: [Update changelog for AZD beginner version](https://github.com/microsoft/AZD-for-beginners/pull/169)

### Azure-Samples/postgres-like-a-pro-vs-code (6 commit(s), signal 106)

Tags: `human-authored, samples, security, watchlist`

- [Bump the github-actions group with 3 updates (#9)](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/commit/2a43b24ab268b2b23961b7f75270d21bedd35ea9) - `2026-12-04T16:08:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 3 updates](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/pull/9)
- [Resolve all open Dependabot security alerts (#10)](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/commit/db0594403b470e766720cd82aa760338e83602de) - `2026-12-03T22:35:40Z` - Jonathon Frost (@jjfrost) - PR: [Resolve all open Dependabot security alerts](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/pull/10)
- [Merge Dependabot fast-uri 3.1.9](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/commit/34e00c4abbe2edb1d2ce9ad294b3779fff49bc0d) - `2026-12-03T22:32:50Z` - jjfrost (@jjfrost) - PR: [Resolve all open Dependabot security alerts](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/pull/10)
- [Merge Dependabot sharp 0.35.5](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/commit/50dde4ea3a2a07e51f85cd129be3ed3e8bab3d2d) - `2026-12-03T22:32:50Z` - jjfrost (@jjfrost) - PR: [Resolve all open Dependabot security alerts](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/pull/10)
- [Merge Dependabot astro 7.4.7](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/commit/30bcad1e60e670666abb3e8757d6c436e5028b47) - `2026-12-03T22:32:50Z` - jjfrost (@jjfrost) - PR: [Resolve all open Dependabot security alerts](https://github.com/Azure-Samples/postgres-like-a-pro-vs-code/pull/10)

### Azure-Samples/modernize-bootcamp (6 commit(s), signal 81)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Merge pull request #112 from Azure-Samples/sumit/modify-sql-hyperscale](https://github.com/Azure-Samples/modernize-bootcamp/commit/4f75a28933f1ee75160e4b16638b4f21f9618b00) - `2026-12-04T15:05:49Z` - Sumit Sengupta (@sumitsengupta) - PR: [minor ixes to remove hardcoded names](https://github.com/Azure-Samples/modernize-bootcamp/pull/112)
- [minor ixes to remove hardcoded names](https://github.com/Azure-Samples/modernize-bootcamp/commit/15f2712a1d3255e445f451757112c9c74633cac9) - `2026-12-04T15:04:56Z` - sumitdatabase (@sumitdatabase) - PR: [minor ixes to remove hardcoded names](https://github.com/Azure-Samples/modernize-bootcamp/pull/112)
- [Merge pull request #111 from Azure-Samples/sumit/modify-sql-hyperscale](https://github.com/Azure-Samples/modernize-bootcamp/commit/bbccc40e14140df444aa8d19c83691a0a577758f) - `2026-12-03T20:41:02Z` - Sumit Sengupta (@sumitsengupta) - PR: [Lab8 - fix bash/ps header](https://github.com/Azure-Samples/modernize-bootcamp/pull/111)
- [Lab8 - fix bash/ps header](https://github.com/Azure-Samples/modernize-bootcamp/commit/e0e5033cdbc760cab38ac4722c33841424de1ba8) - `2026-12-03T20:39:43Z` - sumitdatabase (@sumitdatabase) - PR: [Lab8 - fix bash/ps header](https://github.com/Azure-Samples/modernize-bootcamp/pull/111)
- [Merge pull request #110 from Azure-Samples/sumit/modify-sql-hyperscale](https://github.com/Azure-Samples/modernize-bootcamp/commit/0bb1505cdb70f3cca679f01611bc12c65a31603a) - `2026-12-03T20:23:05Z` - Sumit Sengupta (@sumitsengupta) - PR: [Lab8 changes for SQLDB, and provide bash and powershell in tabs for lab8](https://github.com/Azure-Samples/modernize-bootcamp/pull/110)

### Azure-Samples/azure-monitor-lab (6 commit(s), signal 46)

Tags: `human-authored, samples`

- [Merge pull request #94 from Azure-Samples/integration](https://github.com/Azure-Samples/azure-monitor-lab/commit/58e29cdeda0bdf0fbf7e1a84f1d39077433bcf45) - `2026-12-04T14:22:42Z` - claestom (@claestom) - PR: [Promote Azure Observability Lab rebrand and Health Model lane](https://github.com/Azure-Samples/azure-monitor-lab/pull/94)
- [Merge pull request #93 from Azure-Samples/feature/azure-observability…](https://github.com/Azure-Samples/azure-monitor-lab/commit/99769d152c84d6c710042847d5f6c831b8b2b773) - `2026-12-04T14:13:35Z` - claestom (@claestom) - PR: [Rebrand as Azure Observability Lab and highlight Azure Health Model](https://github.com/Azure-Samples/azure-monitor-lab/pull/93)
- [test: scroll mobile controls clear of fixed feedback footer](https://github.com/Azure-Samples/azure-monitor-lab/commit/d81c8d4fd2ce8207bdd4ea723b1ad20f3fed9c2e) - `2026-12-04T14:05:05Z` - Tom Claes (@claestom) - PR: [Rebrand as Azure Observability Lab and highlight Azure Health Model](https://github.com/Azure-Samples/azure-monitor-lab/pull/93)
- [feat: dedicate explorer lane to Azure Health Model](https://github.com/Azure-Samples/azure-monitor-lab/commit/5a3c2bece126449cab2a31e937f23be505ba7e35) - `2026-12-04T13:42:38Z` - Tom Claes (@claestom) - PR: [Rebrand as Azure Observability Lab and highlight Azure Health Model](https://github.com/Azure-Samples/azure-monitor-lab/pull/93)
- [design: refine Azure Observability Lab wordmark](https://github.com/Azure-Samples/azure-monitor-lab/commit/e47f90e609ec609b999b1663102d4bc83552e182) - `2026-12-04T08:13:46Z` - Tom Claes (@claestom) - PR: [Rebrand as Azure Observability Lab and highlight Azure Health Model](https://github.com/Azure-Samples/azure-monitor-lab/pull/93)

### Azure/kars (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #648 from Azure/deps-headlamp-2026-12](https://github.com/Azure/kars/commit/02bdfaefadbd2268cebedfb93662d34ccee5b481) - `2026-12-04T13:18:06Z` - Pal Lakatos-Toth (@pallakatos) - PR: [Fix Headlamp plugin dependency advisories and gate npm audit](https://github.com/Azure/kars/pull/648)
- [Merge remote-tracking branch 'public/main' into deps-headlamp-2026-12](https://github.com/Azure/kars/commit/4917df8076b92c07e8b2dc9ada3d8287836c9343) - `2026-12-04T12:30:12Z` - pallakatos (@pallakatos) - PR: [Fix Headlamp plugin dependency advisories and gate npm audit](https://github.com/Azure/kars/pull/648)
- [Merge pull request #646 from Azure/deps-rustsec-2026-12](https://github.com/Azure/kars/commit/027c073ef2c9f45d1240280c07555060030dbbaa) - `2026-12-04T12:29:55Z` - Pal Lakatos-Toth (@pallakatos) - PR: [deps: fix RustSec advisories and CLI cross-spawn advisory](https://github.com/Azure/kars/pull/646)
- [Fix Headlamp plugin dependency advisories and gate npm audit](https://github.com/Azure/kars/commit/54bff4a409c5a4603e92ea1d938529719da9adf5) - `2026-12-03T18:54:36Z` - pallakatos (@pallakatos) - PR: [Fix Headlamp plugin dependency advisories and gate npm audit](https://github.com/Azure/kars/pull/648)
- [docs: record RustSec exceptions and openssl bans](https://github.com/Azure/kars/commit/982cf6bae7e498a6a60e813d85f7e40c1fb69f22) - `2026-12-03T18:40:36Z` - pallakatos (@pallakatos) - PR: [deps: fix RustSec advisories and CLI cross-spawn advisory](https://github.com/Azure/kars/pull/646)

### Azure/azure-dev (6 commit(s), signal 81)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [ci(azure.ai.agents): add live feature E2E pipeline (#11067)](https://github.com/Azure/azure-dev/commit/b4c37fd79e910a2afa2458cea43748c4494afd65) - `2026-12-04T08:28:49Z` - Hui Miao (@huimiu) - PR: [ci(azure.ai.agents): add live feature E2E pipeline](https://github.com/Azure/azure-dev/pull/11067)
- [feat(extensions): add Azure Spring Boot extension (azure.springboot) …](https://github.com/Azure/azure-dev/commit/7c247de5ce6d33f87a5c4cd8400a54620035ffcb) - `2026-12-04T07:44:54Z` - Xiaofei Cao (@XiaofeiCao) - PR: [feat(extensions): add Azure Spring Boot extension (azure.springboot)](https://github.com/Azure/azure-dev/pull/10781)
- [feat(agents): mark snapshot-enabled deployment completions (#11075)](https://github.com/Azure/azure-dev/commit/6e7dfd020bca2193cdf4f608c6ba19e2162df8a8) - `2026-12-04T03:02:35Z` - Yimin-Jin (@Yimin-Jin) - PR: [feat(agents): mark snapshot-enabled deployment completions](https://github.com/Azure/azure-dev/pull/11075)
- [Improve pipeline authentication prompt spacing (#11065)](https://github.com/Azure/azure-dev/commit/72bf3186a2659dbd40d241a97e37815b3985b47f) - `2026-12-04T01:15:36Z` - Hiyo Shin (@hyoshis) - PR: [Improve pipeline authentication prompt spacing](https://github.com/Azure/azure-dev/pull/11065)
- [chore(deps): bump the github-actions group across 2 directories with …](https://github.com/Azure/azure-dev/commit/804875c9681e4f225fe0594fb661ae83a3308555) - `2026-12-03T22:00:23Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the github-actions group across 2 directories with 1 update](https://github.com/Azure/azure-dev/pull/11074)

### dotnet/msbuild (6 commit(s), signal 46)

Tags: `docs, human-authored`

- [Enforce chained property-function allowlist behind Wave 18.15 (#15628)](https://github.com/dotnet/msbuild/commit/ad06fdcb82ca37bb19c01a4a0930f65af6715cd8) - `2026-12-04T02:37:08Z` - Chet Husk (@baronfel) - PR: [Enforce chained property-function allowlist behind Wave 18.15](https://github.com/dotnet/msbuild/pull/15628)
- [Add TarFiles task and FollowSymbolicLinks to the tar tasks (#15754)](https://github.com/dotnet/msbuild/commit/c9e9e8a61593d631c9a45bc0ba9cc50db68d497b) - `2026-12-03T21:56:26Z` - Viktor Hofer (@ViktorHofer) - PR: [Add TarFiles task and FollowSymbolicLinks to the tar tasks](https://github.com/dotnet/msbuild/pull/15754)
- [Track shared XML documentation as a compile input (#15756)](https://github.com/dotnet/msbuild/commit/bffd67086186cf038157be422c6e535c5a87123a) - `2026-12-03T19:47:15Z` - Chet Husk (@baronfel) - PR: [Track shared XML documentation as a compile input](https://github.com/dotnet/msbuild/pull/15756)
- [Bound binlog metadata reference cache to fix GC handle scanning (#15743)](https://github.com/dotnet/msbuild/commit/d28c88643aa381246ba87028e3167711d000d959) - `2026-12-03T16:29:16Z` - Aleš Prokop (@AlesProkop) - PR: [Bound binlog metadata reference cache to fix GC handle scanning](https://github.com/dotnet/msbuild/pull/15743)
- [Correct and share tar task runtime documentation (#15755)](https://github.com/dotnet/msbuild/commit/a5ab4b108be9b4d1a66d3466e512eb4e54577c5e) - `2026-12-03T16:27:16Z` - Chet Husk (@baronfel) - PR: [Correct and share tar task runtime documentation](https://github.com/dotnet/msbuild/pull/15755)

### MicrosoftDocs/azure-docs-sdk-node (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/d8118b0a6c9cf1a95fa98ff897b2fc9e9a21f8ef) - `2026-12-04T21:08:19Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/2e2280230cd98aa486a3aa30a3b26351785e1309) - `2026-12-04T18:02:31Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/c2d6cf5cb9b73e850ef6d9a7deb2c0b465b1a02e) - `2026-12-04T01:27:35Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/c5d43d5e53963008542d6795b53c13989b61fe1a) - `2026-12-03T23:04:59Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/30f3378c2e1559d5f89eeb1f291034bf09052617) - `2026-12-03T21:06:36Z` - azure-sdk (@azure-sdk)

### Azure/azure-sdk (5 commit(s), signal 40)

Tags: `bot-only, docs, product:Azure SDK, release-language, watchlist`

- [cpp release notes for the 2026-12 release (#10471)](https://github.com/Azure/azure-sdk/commit/75be8843287ceba59c5b5d10a4c1721e45ced675) - `2026-12-04T20:22:47Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [cpp release notes for the 2026-12 release](https://github.com/Azure/azure-sdk/pull/10471)
- [Update package index with latest published versions (#10456)](https://github.com/Azure/azure-sdk/commit/2f109cd72cd0a464ccda65ba1c3a380ea9494846) - `2026-12-04T19:40:00Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/Azure/azure-sdk/pull/10456)
- [rust release notes for the 2026-12 release (#10469)](https://github.com/Azure/azure-sdk/commit/dbe80d5c49c495d09981bb9ac42afec72063de3e) - `2026-12-04T19:37:11Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [rust release notes for the 2026-12 release](https://github.com/Azure/azure-sdk/pull/10469)
- [Sync eng/common for Tools PR 17677 (#10466)](https://github.com/Azure/azure-sdk/commit/fb3dcbafe3d5b73e3ea5572333e23e6dafab37c7) - `2026-12-03T20:16:12Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17677](https://github.com/Azure/azure-sdk/pull/10466)
- [Sync eng/common for Tools PR 17790 (#10462)](https://github.com/Azure/azure-sdk/commit/7af14bc4da52b1b129c3ba49baf47ea5ac3d871d) - `2026-12-03T16:34:18Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17790](https://github.com/Azure/azure-sdk/pull/10462)

### Azure-Samples/bicep-github-actions (5 commit(s), signal 90)

Tags: `human-authored, release-language, samples, watchlist`

- [Merge pull request #3 from Azure-Samples/tjcorr-patch-1](https://github.com/Azure-Samples/bicep-github-actions/commit/1e1a1c8a04ae75d2745fda58cb490eb21f78bab5) - `2026-12-04T18:04:22Z` - T.J. Corrigan (@tjcorr) - PR: [Fix missing link and add warning about what if not showing all changes.](https://github.com/Azure-Samples/bicep-github-actions/pull/3)
- [Remove what-if warning; keep only the missing link fix](https://github.com/Azure-Samples/bicep-github-actions/commit/6fb1b03203e0ff7d5baca2550a567964c5ca8d2f) - `2026-12-04T17:56:31Z` - T.J. Corrigan (@tjcorr) - PR: [Fix missing link and add warning about what if not showing all changes.](https://github.com/Azure-Samples/bicep-github-actions/pull/3)
- [Merge pull request #4 from davidelettieri/patch-1](https://github.com/Azure-Samples/bicep-github-actions/commit/e65c072b2305ad65d04eaafb4350afd28eff0f36) - `2026-12-04T17:54:07Z` - T.J. Corrigan (@tjcorr) - PR: [Remove reference to Terraform in bicep-whatif-deploy.yml](https://github.com/Azure-Samples/bicep-github-actions/pull/4)
- [Merge pull request #9 from tjcorr/thcorrig-msdemo-bicep-action-pins](https://github.com/Azure-Samples/bicep-github-actions/commit/285c42c587bdb1d844432bf455c4fea887bbef6c) - `2026-12-04T17:51:45Z` - T.J. Corrigan (@tjcorr) - PR: [Pin GitHub Actions to specific commit SHAs for stability](https://github.com/Azure-Samples/bicep-github-actions/pull/9)
- [Update pinned GitHub Actions to current releases](https://github.com/Azure-Samples/bicep-github-actions/commit/3044a682a070893e0a8bba9fc46a253ed0494b0f) - `2026-12-04T06:57:23Z` - T.J. Corrigan (@tjcorr) - PR: [Pin GitHub Actions to specific commit SHAs for stability](https://github.com/Azure-Samples/bicep-github-actions/pull/9)

### microsoft/vscode-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Update C# Dev Kit feedback instructions (#10824)](https://github.com/microsoft/vscode-docs/commit/9635b8f8536b8d2b0dd83dab88f4073c55eab653) - `2026-12-04T17:50:05Z` - Lin Hugo (@1chooo) - PR: [Update C# Dev Kit feedback instructions](https://github.com/microsoft/vscode-docs/pull/10824)
- [Update integrated browser send-to-chat settings (#10818)](https://github.com/microsoft/vscode-docs/commit/7b0f712a5a271a4d64c6e583d98d120d42f450b2) - `2026-12-04T17:45:56Z` - Arnab Dutta (@ArnabDutta01) - PR: [Update integrated browser send-to-chat settings](https://github.com/microsoft/vscode-docs/pull/10818)
- [remove inline chat settings that no longer exist from ai settings ref…](https://github.com/microsoft/vscode-docs/commit/33289a18381b7d00d4089bc59162f40885a2ee0f) - `2026-12-04T10:57:13Z` - Dhananjay Aggarwal (@dhananjay6561) - PR: [docs: remove inline chat settings that no longer exist from AI settings reference](https://github.com/microsoft/vscode-docs/pull/10826)
- [Add scenario-specific customization cross-references to agent guides …](https://github.com/microsoft/vscode-docs/commit/bd394d06dfe8beb46ff0124bce03f21fded07758) - `2026-12-03T15:53:00Z` - Nick Trogh (@ntrogh) - PR: [Add scenario-specific customization cross-references to agent guides](https://github.com/microsoft/vscode-docs/pull/10820)
- [Update refactor-safely guide, add demo video, and refine docs-media l…](https://github.com/microsoft/vscode-docs/commit/1e32acade85f658849c4257a730e68aa889ab59e) - `2026-12-03T14:44:36Z` - Nick Trogh (@ntrogh) - PR: [Update refactor-safely guide, add demo video, and refine docs-media learnings](https://github.com/microsoft/vscode-docs/pull/10819)

### dotnet/docfx (5 commit(s), signal 85)

Tags: `docs, human-authored, release`

- Release: [v2.82.0](https://github.com/dotnet/docfx/releases/tag/v2.82.0) - `2026-12-04T06:41:24Z`
- [fix: keep search working after loading a cached index (#11239)](https://github.com/dotnet/docfx/commit/313077c44426d596596696a799f0d672bf347920) - `2026-12-04T06:33:30Z` - Liangying.Wei (@vicancy) - PR: [fix: keep search working after loading a cached index](https://github.com/dotnet/docfx/pull/11239)
- [build(deps): bump the github-actions group with 3 updates (#11203)](https://github.com/dotnet/docfx/commit/9ea026a1653e34c92d63a6796812273cb127c2c3) - `2026-12-04T01:10:59Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the github-actions group with 3 updates](https://github.com/dotnet/docfx/pull/11203)
- [fix(pdf): give up on a page that does not answer after a load timeout…](https://github.com/dotnet/docfx/commit/287ad69a3db982cf87a6ef38dbdedb938c7739bf) - `2026-12-04T01:07:10Z` - MaceWindu (@MaceWindu) - PR: [fix(pdf): give up on a page that does not answer after a load timeout](https://github.com/dotnet/docfx/pull/11220)
- [fix: src attributes keep their query string and fragment (#11214)](https://github.com/dotnet/docfx/commit/70cdc59c696a1667b339dc6701f5881bcf2468f5) - `2026-12-04T01:01:20Z` - xen2 (@xen2) - PR: [fix: src attributes keep their query string and fragment](https://github.com/dotnet/docfx/pull/11214)
- [feat: right-to-left language support for the modern template and sear…](https://github.com/dotnet/docfx/commit/c64d62adf84e80d8cf58ea9174b2d02ec617d7df) - `2026-12-04T00:56:11Z` - soroshsabz (@soroshsabz) - PR: [feat: right-to-left language support for the modern template and search](https://github.com/dotnet/docfx/pull/11234)

### Azure/azure-sdk-for-cpp (4 commit(s), signal 129)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [azure-core_1.16.5](https://github.com/Azure/azure-sdk-for-cpp/releases/tag/azure-core_1.16.5) - `2026-12-04T18:03:17Z`
- [Increment package version after release of azure-core (#7592)](https://github.com/Azure/azure-sdk-for-cpp/commit/95d9a7e19833c979a85ab5361d35ea12bde7de40) - `2026-12-04T19:58:05Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for core releases](https://github.com/Azure/azure-sdk-for-cpp/pull/7592)
- [Azure Core 1.16.5 Release (#7591)](https://github.com/Azure/azure-sdk-for-cpp/commit/789071abee08041af2a71db1476e11690d304866) - `2026-12-03T22:22:37Z` - Anton Kolesnyk (@antkmsft) - PR: [Azure Core 1.16.5 Release](https://github.com/Azure/azure-sdk-for-cpp/pull/7591)
- [Sync eng/common for Tools PR 17677 (#7589)](https://github.com/Azure/azure-sdk-for-cpp/commit/f19756c4c0c30edfe923bdfb87e2881e48965035) - `2026-12-03T20:17:48Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17677](https://github.com/Azure/azure-sdk-for-cpp/pull/7589)
- [Sync eng/common for Tools PR 17790 (#7585)](https://github.com/Azure/azure-sdk-for-cpp/commit/224d017c53a5c4e03d603ad5f43e9b57d1c017b0) - `2026-12-03T16:35:34Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17790](https://github.com/Azure/azure-sdk-for-cpp/pull/7585)

### Azure/EdgeActionsSamples (4 commit(s), signal 129)

Tags: `human-authored, release, release-language, samples, watchlist`

- Release: [samples-d4fac26](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-d4fac26) - `2026-12-04T18:34:40Z`
- Release: [samples-836cace](https://github.com/Azure/EdgeActionsSamples/releases/tag/samples-836cace) - `2026-12-03T23:18:10Z`
- [Merge pull request #21 from Azure/antonzheng-microsoft-samples-index-…](https://github.com/Azure/EdgeActionsSamples/commit/d4fac260e66c8a78fddc3b29df21105efec3bfe9) - `2026-12-04T18:33:43Z` - Anton Zheng (@AntonZheng) - PR: [Add sample metadata and samples index release](https://github.com/Azure/EdgeActionsSamples/pull/21)
- [Run validation before release and skip existing releases](https://github.com/Azure/EdgeActionsSamples/commit/7f5290888f00fbe67207ed17f84a08cb493ab0be) - `2026-12-04T18:03:11Z` - Anton Zheng (@antonzheng96) - PR: [Add sample metadata and samples index release](https://github.com/Azure/EdgeActionsSamples/pull/21)
- [Revert "Temporarily run samples release from feature branch"](https://github.com/Azure/EdgeActionsSamples/commit/a48e00f02676a9f3b3304434d48a46c067444c83) - `2026-12-04T01:28:07Z` - Anton Zheng (@antonzheng96) - PR: [Add sample metadata and samples index release](https://github.com/Azure/EdgeActionsSamples/pull/21)
- [Fail on sample folders missing edge_action.js and fix unknown-key check](https://github.com/Azure/EdgeActionsSamples/commit/836cacebaba940561e8b80b32f59f21eef9e2eec) - `2026-12-03T23:17:54Z` - Anton Zheng (@antonzheng96) - PR: [Add sample metadata and samples index release](https://github.com/Azure/EdgeActionsSamples/pull/21)

### MicrosoftDocs/data-tools (4 commit(s), signal 89)

Tags: `docs, human-authored, release-language, watchlist`

- [Merge pull request #980 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/data-tools/commit/196ad2b857e103f223274ddeb8e076cc26dd6920) - `2026-12-04T16:31:57Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #979 from mbarickman/patch-1](https://github.com/MicrosoftDocs/data-tools/commit/e799552baec1d3c1bb95feaa8d2b7bdb2b08e8ba) - `2026-12-03T21:54:20Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Update ms.date to 12/03/2026](https://github.com/MicrosoftDocs/data-tools/commit/89172dd6ed8ba6ec7678fc44809ad865fc5b187a) - `2026-12-03T21:42:34Z` - Makena Barickman (@mbarickman)
- [SSMS 22.12.1 release notes: add Hot Exit (preview)](https://github.com/MicrosoftDocs/data-tools/commit/92101c90a21542644933f7c4e95dd68d55465081) - `2026-12-03T21:39:42Z` - Makena Barickman (@mbarickman)

### microsoftgraph/msgraph-snippets-go (4 commit(s), signal 19)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #259 from microsoftgraph/dependabot/go_modules/src…](https://github.com/microsoftgraph/msgraph-snippets-go/commit/373c8d1cc86b49bfa4882262020a9bf8272faa83) - `2026-12-04T16:29:55Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump github.com/microsoft/kiota-http-go from 1.7.0 to 1.7.1 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/259)
- [Bump github.com/microsoft/kiota-http-go from 1.7.0 to 1.7.1 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/commit/e2c920081fcdf68f09bc22cc656f6585d6dda61b) - `2026-12-04T16:27:12Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github.com/microsoft/kiota-http-go from 1.7.0 to 1.7.1 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/259)
- [Merge pull request #258 from microsoftgraph/dependabot/go_modules/src…](https://github.com/microsoftgraph/msgraph-snippets-go/commit/43e7ac435826dffa5853fe03e88032893d296dbd) - `2026-12-04T16:25:02Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/258)
- [Bump github.com/microsoft/kiota-abstractions-go in /src](https://github.com/microsoftgraph/msgraph-snippets-go/commit/02c5637f3110fd691e12330167412ab556150762) - `2026-12-04T16:22:10Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3 in /src](https://github.com/microsoftgraph/msgraph-snippets-go/pull/258)

### dotnet/AspNetCore.Docs (4 commit(s), signal 104)

Tags: `docs, human-authored, security, watchlist`

- [Update HTTP/2 target framework support (#38275)](https://github.com/dotnet/AspNetCore.Docs/commit/9d2de26bc3e31b64f5148c6cccbd760ba78a2ce4) - `2026-12-04T13:57:20Z` - Brennan (@BrennanConroy) - PR: [Update HTTP/2 target framework support](https://github.com/dotnet/AspNetCore.Docs/pull/38275)
- [Bump Grpc.Tools across 7 directories (#38268)](https://github.com/dotnet/AspNetCore.Docs/commit/12c347e4e3ae7df993c8fe5910358a6b81aa3e9c) - `2026-12-03T21:56:53Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Grpc.Tools across 7 directories](https://github.com/dotnet/AspNetCore.Docs/pull/38268)
- [Archive remaining security docs (#38254)](https://github.com/dotnet/AspNetCore.Docs/commit/fa07c2672561edea5ffb4977738b7fce09f8a9ed) - `2026-12-03T16:57:30Z` - Genevieve Warren (@gewarren) - PR: [Archive remaining security docs](https://github.com/dotnet/AspNetCore.Docs/pull/38254)
- [Document OpenApiSecurityScheme for interactive Swagger UI documentati…](https://github.com/dotnet/AspNetCore.Docs/commit/b2ae85db495519a604cfe37114a6605d036833e8) - `2026-12-03T14:53:37Z` - surya pratap singh (@SkyDevLab) - PR: [Document OpenApiSecurityScheme for interactive Swagger UI documentation](https://github.com/dotnet/AspNetCore.Docs/pull/37945)

### microsoft/kiota-serialization-multipart-go (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #161 from microsoft/dependabot/go_modules/github.c…](https://github.com/microsoft/kiota-serialization-multipart-go/commit/48248f29c07eb2ae31753d07c10f4e7888988273) - `2026-12-04T11:40:15Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-multipart-go/pull/161)
- [build(deps): bump github.com/microsoft/kiota-abstractions-go](https://github.com/microsoft/kiota-serialization-multipart-go/commit/ea0ebed816cd5658cff407bb3180ba8f0993a2e2) - `2026-12-04T11:12:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-multipart-go/pull/161)
- [Merge pull request #160 from microsoft/dependabot/go_modules/github.c…](https://github.com/microsoft/kiota-serialization-multipart-go/commit/36ebef7ef05553e32dc32bfcfce7c07a9e56952f) - `2026-12-04T11:03:43Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-serialization-json-go from 1.1.5 to 1.1.6](https://github.com/microsoft/kiota-serialization-multipart-go/pull/160)
- [build(deps): bump github.com/microsoft/kiota-serialization-json-go](https://github.com/microsoft/kiota-serialization-multipart-go/commit/c303cc4c5f53545896123ece21e488ac69747492) - `2026-12-04T00:41:58Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-serialization-json-go from 1.1.5 to 1.1.6](https://github.com/microsoft/kiota-serialization-multipart-go/pull/160)

### microsoft/kiota-java (4 commit(s), signal 29)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #2272 from microsoft/dependabot/gradle/org.mockito…](https://github.com/microsoft/kiota-java/commit/ac42b21032f7ebfdabe3a07ff0984f992a4d3901) - `2026-12-04T11:04:38Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump org.mockito:mockito-core from 5.24.0 to 5.25.0](https://github.com/microsoft/kiota-java/pull/2272)
- [Merge pull request #2273 from microsoft/dependabot/gradle/com.github.…](https://github.com/microsoft/kiota-java/commit/859fd513f7e2691b88a44fc3c21bbd21bfdfadcf) - `2026-12-04T11:04:22Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump com.github.spotbugs from 6.5.13 to 6.5.15](https://github.com/microsoft/kiota-java/pull/2273)
- [chore(deps): bump com.github.spotbugs from 6.5.13 to 6.5.15](https://github.com/microsoft/kiota-java/commit/162346f20b988b299ee073f903ae1981466ec17a) - `2026-12-03T23:34:31Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump com.github.spotbugs from 6.5.13 to 6.5.15](https://github.com/microsoft/kiota-java/pull/2273)
- [chore(deps): bump org.mockito:mockito-core from 5.24.0 to 5.25.0](https://github.com/microsoft/kiota-java/commit/cbbc6fe47749843e99f314ca7a5de7528df5f3b7) - `2026-12-03T23:33:06Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump org.mockito:mockito-core from 5.24.0 to 5.25.0](https://github.com/microsoft/kiota-java/pull/2272)

### MicrosoftDocs/azure-docs-sdk-java (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/ecd6a54021b924d9d5d25b4209199b55a2e784de) - `2026-12-04T08:54:21Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/abe216cfc85376469c1151fb07b9731030c5ba0d) - `2026-12-04T01:52:31Z` - docsreference@microsoft.com
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/b90f7690e1f5887aa9d6acd28e9f0a4f9b40bd77) - `2026-12-04T00:23:20Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/bf1698f165c8e903b909d3e04e5875c0227ef183) - `2026-12-03T23:44:38Z` - azure-sdk (@azure-sdk)

### Azure-Samples/decision-point (4 commit(s), signal 104)

Tags: `human-authored, samples, security, watchlist`

- [Resolve all open Dependabot security alerts (#8)](https://github.com/Azure-Samples/decision-point/commit/252297d52b4dbd9e97d0bed47a9260255676e75f) - `2026-12-03T22:35:33Z` - Jonathon Frost (@jjfrost) - PR: [Resolve all open Dependabot security alerts](https://github.com/Azure-Samples/decision-point/pull/8)
- [Merge Dependabot fast-uri 3.1.9](https://github.com/Azure-Samples/decision-point/commit/d81f881f471352900eebcd0aa91cb973b4c93f74) - `2026-12-03T22:32:45Z` - jjfrost (@jjfrost) - PR: [Resolve all open Dependabot security alerts](https://github.com/Azure-Samples/decision-point/pull/8)
- [Merge Dependabot astro 7.4.7](https://github.com/Azure-Samples/decision-point/commit/d3c1c8954ba325ad951e04d1ff8fb362136fe776) - `2026-12-03T22:32:45Z` - jjfrost (@jjfrost) - PR: [Resolve all open Dependabot security alerts](https://github.com/Azure-Samples/decision-point/pull/8)
- [Pin GitHub Actions to full-length commit SHAs (#7)](https://github.com/Azure-Samples/decision-point/commit/95399c01405bd05ee52b466c3445f6d26f26cd3e) - `2026-12-03T22:00:17Z` - Jonathon Frost (@jjfrost) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/decision-point/pull/7)

### microsoft/fabric-user-data-functions-samples (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Merge pull request #164 from microsoft/dev/cgiordano/dw-batch-samples…](https://github.com/microsoft/fabric-user-data-functions-samples/commit/26f59f4a2d4e2d4ef10ce1e94764a5a7e0ffeadd) - `2026-12-03T17:58:55Z` - cgiordanoms (@cgiordanoms) - PR: [Add batch-enabled Warehouse T-SQL samples in Prod](https://github.com/microsoft/fabric-user-data-functions-samples/pull/164)
- [Merge branch 'main' into dev/cgiordano/dw-batch-samples-main](https://github.com/microsoft/fabric-user-data-functions-samples/commit/18f0a18d743b371727ae2ef5b99333b737cbb995) - `2026-12-03T17:54:59Z` - cgiordanoms (@cgiordanoms) - PR: [Add batch-enabled Warehouse T-SQL samples in Prod](https://github.com/microsoft/fabric-user-data-functions-samples/pull/164)
- [Merge pull request #166 from microsoft/dev/cgiordano/check-zips-alway…](https://github.com/microsoft/fabric-user-data-functions-samples/commit/fa9fc3041f323b35c04f7ef5dc76e41cb2ac0fa9) - `2026-12-03T17:43:48Z` - cgiordanoms (@cgiordanoms) - PR: [ci: run check-zips on every PR so the required check always reports](https://github.com/microsoft/fabric-user-data-functions-samples/pull/166)
- [ci: run check-zips on every PR so the required check always reports](https://github.com/microsoft/fabric-user-data-functions-samples/commit/094275000430dd5ef311f0fac38d09296d347d55) - `2026-12-03T16:48:53Z` - Claire Giordano (FABRIC) - PR: [ci: run check-zips on every PR so the required check always reports](https://github.com/microsoft/fabric-user-data-functions-samples/pull/166)

### MicrosoftLearning/mslearn-copilotstudio (4 commit(s), signal 79)

Tags: `human-authored, training, watchlist`

- [Merge pull request #107 from massimobonanni/fix-CopilotHarnessName](https://github.com/MicrosoftLearning/mslearn-copilotstudio/commit/1689f5d48bee24247e47f307d195524e709b7e56) - `2026-12-03T17:31:25Z` - chandlersyal (@chandlersyal) - PR: [Update lab instructions to reference Microsoft Copilot harness](https://github.com/MicrosoftLearning/mslearn-copilotstudio/pull/107)
- [fix: update references from GitHub Copilot to Microsoft Copilot harne…](https://github.com/MicrosoftLearning/mslearn-copilotstudio/commit/467452c3007016765fad2d91f136dc8ac97c9823) - `2026-12-03T17:23:04Z` - Massimo Bonanni (@massimobonanni) - PR: [Update lab instructions to reference Microsoft Copilot harness](https://github.com/MicrosoftLearning/mslearn-copilotstudio/pull/107)
- [Merge pull request #106 from Desiderio25/Update-PL-7008-ILT-setup](https://github.com/MicrosoftLearning/mslearn-copilotstudio/commit/c5e9b91b7af118aeed4d2fc527761269dfc07706) - `2026-12-03T16:55:41Z` - chandlersyal (@chandlersyal) - PR: [Update ILT setup to use a sandbox environment](https://github.com/MicrosoftLearning/mslearn-copilotstudio/pull/106)
- [docs: clarify Teams setup and workflow navigation in standard harness…](https://github.com/MicrosoftLearning/mslearn-copilotstudio/commit/0d08c8dce5bad8ae1cd5a3cd933878d53dd13bc2) - `2026-12-03T16:03:36Z` - Desiderio.25 - PR: [Update ILT setup to use a sandbox environment](https://github.com/MicrosoftLearning/mslearn-copilotstudio/pull/106)

### microsoft/pylance-release (3 commit(s), signal 128)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [2026.4.102](https://github.com/microsoft/pylance-release/releases/tag/2026.4.102) - `2026-12-03T18:20:16Z`
- [docs: correct editable-install, narrowing, and Copilot tool guidance …](https://github.com/microsoft/pylance-release/commit/69448a185904da79be88fbed8e2128f1c551a867) - `2026-12-04T21:13:29Z` - Heejae Chang (@heejaechang) - PR: [docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344)
- [Add test fixtures for embedded Python in YAML (#8342)](https://github.com/microsoft/pylance-release/commit/2ea0cb5d27cf4de0543f058f69870f854475c00c) - `2026-12-04T20:19:19Z` - Bill Schnurr (@bschnurr) - PR: [Add test fixtures for embedded Python in YAML](https://github.com/microsoft/pylance-release/pull/8342)
- [Changelog, etc for 2026.4.102 (#8340)](https://github.com/microsoft/pylance-release/commit/fcc2bdc9c3ccae39c2066434b0868ba521d5fe40) - `2026-12-03T16:56:28Z` - Heejae Chang (@heejaechang) - PR: [Changelog, etc for 2026.4.102](https://github.com/microsoft/pylance-release/pull/8340)

### MicrosoftDocs/dynamics365smb-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/dynamics…](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/0626b58c9e58b2a06d331d2957d174626abcd661) - `2026-12-04T19:04:52Z` - Learn Build Service GitHub App
- [Merge pull request #5324 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/613cfe078f78fa6e14014d8282c8c6ca4ff9b57a) - `2026-12-04T19:04:10Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [update (#5320)](https://github.com/MicrosoftDocs/dynamics365smb-docs/commit/c40ce3c686af8f92c266710f87839afc5c6e4a7f) - `2026-12-04T14:26:47Z` - ventselartur (@ventselartur)

### microsoft/fabric-warehouse-training-lab (3 commit(s), signal 43)

Tags: `human-authored, training`

- [Increase scale factor for TPCH data generation](https://github.com/microsoft/fabric-warehouse-training-lab/commit/43200a8f15cffd89390c37585a4b1c1f5e0582c5) - `2026-12-04T16:08:26Z` - Mark Pryce-Maher (@MarkPryceMaherMSFT)
- [Increase scale factor for TPCH data generation](https://github.com/microsoft/fabric-warehouse-training-lab/commit/9d3b28376f1e0e6233a2c2244e44489ba252982e) - `2026-12-04T16:04:01Z` - Mark Pryce-Maher (@MarkPryceMaherMSFT)
- [Change scale factor for TPCH data generation](https://github.com/microsoft/fabric-warehouse-training-lab/commit/74db518358c6c8c1bec11a7793793250b6754deb) - `2026-12-04T16:01:47Z` - Mark Pryce-Maher (@MarkPryceMaherMSFT)

### MicrosoftDocs/power-pages-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #2096 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-pages-docs/commit/bb8ae4d4b65a5bd96fad3d5c690e41f1a1ee6189) - `2026-12-04T13:03:02Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Add non-SPA site support to Power Pages plugin docs](https://github.com/MicrosoftDocs/power-pages-docs/commit/b9a4a8218e6e8fa3fc17b4d83e33b78d59ad1c1d) - `2026-12-04T11:25:33Z` - Neeraj Nandwana (@neerajnandwana-msft)
- [Merge pull request #2094 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-pages-docs/commit/2fdc63010877beaec987a8831006e591376593c5) - `2026-12-03T19:02:36Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### dotnet/dotnet-api-docs (3 commit(s), signal 103)

Tags: `docs, human-authored, security, watchlist`

- [Clarify security guidance for restrictive XamlReader.Load and LoadAsy…](https://github.com/dotnet/dotnet-api-docs/commit/ce24e147916d7c9a969c007eed7269aaee10e477) - `2026-12-04T06:57:22Z` - Subhajit Mandal (@subhajitm) - PR: [Clarify security guidance for restrictive XamlReader.Load and LoadAsync overloads](https://github.com/dotnet/dotnet-api-docs/pull/13308)
- [Add security caution to Frame.SandboxExternalContent (#13309)](https://github.com/dotnet/dotnet-api-docs/commit/807cc8dd2339721d1de528a302de96021683f849) - `2026-12-04T06:55:21Z` - Subhajit Mandal (@subhajitm) - PR: [Add security caution to Frame.SandboxExternalContent](https://github.com/dotnet/dotnet-api-docs/pull/13309)
- [Update System.Diagnostics.Process start documentation (#13408)](https://github.com/dotnet/dotnet-api-docs/commit/50398e54b7db9839b7cd0eb889296d200ed89112) - `2026-12-03T21:46:28Z` - Adam Sitnik (@adamsitnik) - PR: [Update System.Diagnostics.Process start documentation](https://github.com/dotnet/dotnet-api-docs/pull/13408)

### dotnet/runtime (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [Correct runtime-async capability marker in spec (#138670)](https://github.com/dotnet/runtime/commit/6d574553e558082e62acb45eec182efb57f44762) - `2026-12-04T06:08:00Z` - Jan Kotas (@jkotas) - PR: [Correct runtime-async capability marker in spec](https://github.com/dotnet/runtime/pull/138670)
- [Reject function evaluations during startup (#138336)](https://github.com/dotnet/runtime/commit/3551629c6d64e0c4958ef908af4a19b0352bb84b) - `2026-12-04T04:30:23Z` - Tom McDonald (@tommcdon) - PR: [Reject function evaluations during startup](https://github.com/dotnet/runtime/pull/138336)
- [JIT: fold null checks of boxed Nullable<T> on import (#138443)](https://github.com/dotnet/runtime/commit/9ebed970ea97ded4856d380b544c201301c02405) - `2026-12-04T00:34:05Z` - JasonXuDeveloper - 傑 (@JasonXuDeveloper) - PR: [JIT: fold null checks of boxed Nullable<T> on import](https://github.com/dotnet/runtime/pull/138443)

### MicrosoftDocs/azure-docs-sdk-python (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/9830ba60b808327571ca26756ba54ee9092fc533) - `2026-12-04T04:23:33Z` - azure-sdk (@azure-sdk)
- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/851f437e495e3a475d17e24f52bd6fc3be7e8404) - `2026-12-04T03:39:49Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/b2eeec0c7834b0cebcd2cd71bcba1d16565cc016) - `2026-12-03T23:07:06Z` - azure-sdk (@azure-sdk)

### dotnet/android-api-docs (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [Apply java-member-crefs repair to Android.App (#2091)](https://github.com/dotnet/android-api-docs/commit/8e797cd3a496578d3fd9f5427c655118ba4e64ab) - `2026-12-04T01:50:26Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Apply java-member-crefs repair to Android.App](https://github.com/dotnet/android-api-docs/pull/2091)
- [Link Java member references in Android.Service.Voice docs (#2090)](https://github.com/dotnet/android-api-docs/commit/f8b9a100a6e78a2b7925f2c5f7468654aca5fc59) - `2026-12-04T01:35:36Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Link Java member references in Android.Service.Voice docs](https://github.com/dotnet/android-api-docs/pull/2090)
- [Add opt-in Java member cref repair (#2088)](https://github.com/dotnet/android-api-docs/commit/11ad2850fb916fad5fd4e3a723dde19255d752f9) - `2026-12-03T23:44:58Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Add opt-in Java member cref repair](https://github.com/dotnet/android-api-docs/pull/2088)

### MicrosoftDocs/powerapps-docs (3 commit(s), signal 88)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/c8994cd79717d1a938c259060b14a1da1119721f) - `2026-12-04T01:06:07Z` - Learn Build Service GitHub App
- [Merge pull request #12957 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/7dc211da21837076e67af02ccb828654d53c4bd5) - `2026-12-04T01:04:16Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Document modern Attachments GA and email and flow examples (#12940)](https://github.com/MicrosoftDocs/powerapps-docs/commit/9998033fa92cfbd8b01b047f36a43cb57057209c) - `2026-12-03T22:14:04Z` - Yogesh Gupta (@yogeshgupta698)

### MicrosoftDocs/power-automate-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-au…](https://github.com/MicrosoftDocs/power-automate-docs/commit/4272edc1731ec4f38bcad05d83e1942ae1c72e30) - `2026-12-04T01:03:10Z` - Learn Build Service GitHub App
- [Merge pull request #3976 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-automate-docs/commit/097084fed53b4e0f5ec5f6d547b191894ee086e1) - `2026-12-04T01:02:12Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update hosted-machine-groups.md with permissions details on custom ne…](https://github.com/MicrosoftDocs/power-automate-docs/commit/a27cd05f6bafb0bcf500c90c73358f79550aa59d) - `2026-12-03T19:14:52Z` - pihouchaMs (@pihouchaMs)

### MicrosoftDocs/azure-dev-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-de…](https://github.com/MicrosoftDocs/azure-dev-docs/commit/546986ff263497bcd79a84439a6fb28ccd1d2078) - `2026-12-04T00:03:41Z` - Learn Build Service GitHub App
- [Merge pull request #10066 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-dev-docs/commit/a6210c9940f5507335bb766330466c869d0db5a1) - `2026-12-04T00:02:51Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update ms.service for items with github (#10064)](https://github.com/MicrosoftDocs/azure-dev-docs/commit/ff773b1215f659b56d06ddc58d6094e9f41e5cee) - `2026-12-03T19:48:39Z` - Alvin Ashcraft (@alvinashcraft)

### MicrosoftDocs/windowsserverdocs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/windowss…](https://github.com/MicrosoftDocs/windowsserverdocs/commit/cadbfed605b566125b8a41402e7e375e37238ed1) - `2026-12-03T23:35:27Z` - Learn Build Service GitHub App
- [Merge pull request #10768 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/windowsserverdocs/commit/db547fe33eebdc1715a887f421af65799dbac6f8) - `2026-12-03T23:34:17Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Correct HotPatch table size example (#10767)](https://github.com/MicrosoftDocs/windowsserverdocs/commit/739ab6090781862ba217befc4b610d22d8f96135) - `2026-12-03T21:47:23Z` - John Kennedy (@GrantMeStrength)

### MicrosoftDocs/cloud-adoption-framework (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/cloud-ad…](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/398a15e184b3d731ee146a967a385cf831f074a3) - `2026-12-03T20:41:57Z` - Learn Build Service GitHub App
- [Merge pull request #7469 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/0cbe71de72cc5a40abdec4695a1cc7f89d89bdb8) - `2026-12-03T20:40:47Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Region updates (#7468)](https://github.com/MicrosoftDocs/cloud-adoption-framework/commit/3f2333bf5c2b6bb986f00b6d25f89787e043e179) - `2026-12-03T20:24:14Z` - Stephen Sumner (@stephen-sumner)

### Azure/azure-sdk-for-go (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Sync eng/common for Tools PR 17677 (#28178)](https://github.com/Azure/azure-sdk-for-go/commit/9e08a35cb20db152265fdbef7fcce9bd58c456bc) - `2026-12-03T20:16:22Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17677](https://github.com/Azure/azure-sdk-for-go/pull/28178)
- [Remove lint in CODEOWNERS (#28180)](https://github.com/Azure/azure-sdk-for-go/commit/b75ab0e1ec3081c0f6122c9bf21933c0fa80910b) - `2026-12-03T19:31:21Z` - Joel Hendrix (@jhendrixMSFT) - PR: [Remove lint in CODEOWNERS](https://github.com/Azure/azure-sdk-for-go/pull/28180)
- [Sync eng/common for Tools PR 17790 (#28166)](https://github.com/Azure/azure-sdk-for-go/commit/2b395e400f785e41f8961d8f6cf2ce88f830e5a1) - `2026-12-03T16:36:00Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17790](https://github.com/Azure/azure-sdk-for-go/pull/28166)

### microsoft/finops-toolkit (3 commit(s), signal 78)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [docs: Add renatocamara as a contributor for code (#2463)](https://github.com/microsoft/finops-toolkit/commit/9cd70e94e5a75d272601ad6e4b412af97e3a326b) - `2026-12-03T19:55:00Z` - allcontributors[bot] (@allcontributors[bot]) - PR: [docs: Add renatocamara as a contributor for code](https://github.com/microsoft/finops-toolkit/pull/2463)
- [feat(devops): Run pr-sweep and pr-loop without approval prompts (#2464)](https://github.com/microsoft/finops-toolkit/commit/7ea11b7bbd4225952168d7ada1ba4782d3524d59) - `2026-12-03T15:03:21Z` - Michael Flanakin (@flanakin) - PR: [feat(devops): Run pr-sweep and pr-loop without approval prompts](https://github.com/microsoft/finops-toolkit/pull/2464)
- [feat(finops-hub): Add support for new price sheet schemas (#2318)](https://github.com/microsoft/finops-toolkit/commit/b7d348ebb73e1796fe442686b1bd53b7f635faf2) - `2026-12-03T15:03:15Z` - Michael Flanakin (@flanakin) - PR: [feat(finops-hub): Add support for new price sheet schemas](https://github.com/microsoft/finops-toolkit/pull/2318)

### Azure-Samples/azuresandbox (3 commit(s), signal 88)

Tags: `human-authored, product:Microsoft Graph, release-language, samples, watchlist`

- [Merge pull request #1131 from Azure-Samples/vnext](https://github.com/Azure-Samples/azuresandbox/commit/a57c7d131e81adc554411c74f4c207037e2f55de) - `2026-12-03T18:38:31Z` - Roger Doherty (MSFT) (@doherty100) - PR: [Release vnext to main](https://github.com/Azure-Samples/azuresandbox/pull/1131)
- [Merge pull request #1130 from Azure-Samples/fix/oidc-msgraph-token](https://github.com/Azure-Samples/azuresandbox/commit/ec2187ec5bd2a7a0cf6ba4badc8bd89e2eb79904) - `2026-12-03T15:39:10Z` - Roger Doherty (MSFT) (@doherty100) - PR: [Get a Microsoft Graph token at runner OIDC sign-in](https://github.com/Azure-Samples/azuresandbox/pull/1130)
- [Get a Microsoft Graph token at runner OIDC sign-in](https://github.com/Azure-Samples/azuresandbox/commit/9e4113966d165e3a2d56db75d7cf09e44c911092) - `2026-12-03T15:23:43Z` - Roger Doherty (MSFT) (@doherty100) - PR: [Get a Microsoft Graph token at runner OIDC sign-in](https://github.com/Azure-Samples/azuresandbox/pull/1130)

### Azure-Samples/sherpa (3 commit(s), signal 43)

Tags: `human-authored, samples`

- [Merge pull request #161 from Azure-Samples/dependabot/uv/camps/camp2-…](https://github.com/Azure-Samples/sherpa/commit/d6da9ad119dd7bef0a5b9f709bafcb6ce7f10a98) - `2026-12-03T16:16:52Z` - David Barkol (@dbarkol) - PR: [chore(deps): bump dnspython from 2.9.0 to 2.9.2 in /camps/camp2-gateway/servers/sherpa-mcp-server](https://github.com/Azure-Samples/sherpa/pull/161)
- [Merge pull request #158 from Azure-Samples/dependabot/uv/camps/camp2-…](https://github.com/Azure-Samples/sherpa/commit/21674557fbe1b77747a43a5ad6397c501a97f6e7) - `2026-12-03T16:16:33Z` - David Barkol (@dbarkol) - PR: [chore(deps): bump opentelemetry-api from 1.39.1 to 1.45.2 in /camps/camp2-gateway/samples/mcp-custom-headers](https://github.com/Azure-Samples/sherpa/pull/158)
- [Merge pull request #157 from Azure-Samples/dependabot/uv/camps/camp1-…](https://github.com/Azure-Samples/sherpa/commit/766794a673f25d5e6c29e2947caa37bb625c0256) - `2026-12-03T16:16:02Z` - David Barkol (@dbarkol) - PR: [chore(deps): bump opentelemetry-api from 1.39.1 to 1.45.2 in /camps/camp1-identity](https://github.com/Azure-Samples/sherpa/pull/157)

### OfficeDev/Office-Add-in-samples (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [[Excel] Update sales tracker sample to React and Fluent UI (#1640)](https://github.com/OfficeDev/Office-Add-in-samples/commit/49c628679bf8ae2321f70d636f935e88ca2c339c) - `2026-12-04T20:12:39Z` - Sam Ramon (@samantharamon) - PR: [[Excel] Update sales tracker sample to React and Fluent UI](https://github.com/OfficeDev/Office-Add-in-samples/pull/1640)
- [[All hosts] Refresh NAA sample dependencies and manifest configuratio…](https://github.com/OfficeDev/Office-Add-in-samples/commit/703f86e1b361f4add4492aec15e31d5d35bce827) - `2026-12-04T20:03:35Z` - Sam Ramon (@samantharamon) - PR: [[All hosts] Refresh NAA sample dependencies and manifest configurations](https://github.com/OfficeDev/Office-Add-in-samples/pull/1638)

### dotnet/docs-desktop (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [replace ops build status check (#2314)](https://github.com/dotnet/docs-desktop/commit/542aa2c79729faee79374896d9caaf7bd1201f4e) - `2026-12-04T19:34:48Z` - Genevieve Warren (@gewarren) - PR: [Replace OPS build status check action with workflow](https://github.com/dotnet/docs-desktop/pull/2314)
- [Document support limits for untrusted XPS content (#2294)](https://github.com/dotnet/docs-desktop/commit/3cefdff558108761b27d2c47beeb9bf1ec256bef) - `2026-12-04T17:11:05Z` - Subhajit Mandal (@subhajitm) - PR: [Document support limits for untrusted XPS content](https://github.com/dotnet/docs-desktop/pull/2294)

### MicrosoftDocs/ai-builder (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #1264 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/ai-builder/commit/160fb51c67b19cf9306660b25e8e0d79df5fb0fa) - `2026-12-04T19:02:11Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Clarify AI Builder activity recording privileges (IcM 21000002520520)…](https://github.com/MicrosoftDocs/ai-builder/commit/1586c19f2a186d7e1cd8dc99fb32811f69f78ff2) - `2026-12-04T16:19:22Z` - Alessio Mongelluzzo (@AlessioMongelluzzo)

### MicrosoftLearning/AB-410T00-Build-intelligent-applications (2 commit(s), signal 77)

Tags: `human-authored, training, watchlist`

- [Merge pull request #32 from MicrosoftLearning/fix/lab11-microsoft-cop…](https://github.com/MicrosoftLearning/AB-410T00-Build-intelligent-applications/commit/45ca524995f80733ed335ca3d23be3ef3e7ed005) - `2026-12-04T18:30:36Z` - Anna Jennings (@anjenni) - PR: [Update Lab 11 for the Microsoft Copilot harness](https://github.com/MicrosoftLearning/AB-410T00-Build-intelligent-applications/pull/32)
- [Update Lab 11 for the Microsoft Copilot harness](https://github.com/MicrosoftLearning/AB-410T00-Build-intelligent-applications/commit/3667d197d84f0860bb63ddea0739f6280fd259af) - `2026-12-04T18:29:25Z` - Anna Jennings (@anjenni) - PR: [Update Lab 11 for the Microsoft Copilot harness](https://github.com/MicrosoftLearning/AB-410T00-Build-intelligent-applications/pull/32)

### MicrosoftDocs/azure-docs-sdk-cpp (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/055f6c295fdef2d597f4681f8c33cbbcfe23c558) - `2026-12-04T18:16:16Z` - azure-sdk (@azure-sdk)
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/45c63cfde9548e3ec8fda34a6f35e3ecd512d185) - `2026-12-03T23:23:26Z` - azure-sdk (@azure-sdk)

### OfficeDev/office-js-docs-pr (2 commit(s), signal 52)

Tags: `docs, human-authored, release-language`

- [[Word] Update Markdown conversion sample references (#5943)](https://github.com/OfficeDev/office-js-docs-pr/commit/dd92b3668958a86ce07bac4a8eb83015cbd8b290) - `2026-12-04T18:08:22Z` - Sam Ramon (@samantharamon) - PR: [[Word] Update Markdown conversion sample references](https://github.com/OfficeDev/office-js-docs-pr/pull/5943)
- [Update sensitivity labe; support table to reflect WXP support (#5941)](https://github.com/OfficeDev/office-js-docs-pr/commit/f8bbab71b56c539f26a8ddc31bdaabd84429352e) - `2026-12-03T18:34:11Z` - Alex Jerabek (@AlexJerabek) - PR: [[wxp] (Sensitivity Labels) Update sensitivity label support table to reflect WXP support](https://github.com/OfficeDev/office-js-docs-pr/pull/5941)

### microsoft/kiota-typescript (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, watchlist`

- [auto dependabot: bump tsc-alias from 1.9.11 to 1.9.12 (#2263)](https://github.com/microsoft/kiota-typescript/commit/4c62ebbab3c16341a99b7893ca4686cec621dba7) - `2026-12-04T15:07:35Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump tsc-alias from 1.9.11 to 1.9.12](https://github.com/microsoft/kiota-typescript/pull/2263)
- [auto dependabot: bump @types/node from 26.6.10 to 26.6.11 (#2262)](https://github.com/microsoft/kiota-typescript/commit/1a6cccab3e5340f4fc9cb06d8f4d51a495602647) - `2026-12-03T14:40:26Z` - dependabot[bot] (@dependabot[bot]) - PR: [auto dependabot: bump @types/node from 26.6.10 to 26.6.11](https://github.com/microsoft/kiota-typescript/pull/2262)

### microsoftgraph/msgraph-search-connector-sample (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #128 from microsoftgraph/dependabot/nuget/PartsInv…](https://github.com/microsoftgraph/msgraph-search-connector-sample/commit/0edd3a39790c1760b50f4165e408d297274eebf3) - `2026-12-04T11:50:19Z` - github-actions[bot] (@github-actions[bot]) - PR: [Bump Microsoft.Graph from 6.11.1 to 6.12.0](https://github.com/microsoftgraph/msgraph-search-connector-sample/pull/128)
- [Bump Microsoft.Graph from 6.11.1 to 6.12.0](https://github.com/microsoftgraph/msgraph-search-connector-sample/commit/fa539a9fd5727d93b091d4d7db3f80997119f934) - `2026-12-04T11:46:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.Graph from 6.11.1 to 6.12.0](https://github.com/microsoftgraph/msgraph-search-connector-sample/pull/128)

### microsoft/kiota-serialization-form-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #184 from microsoft/dependabot/go_modules/github.c…](https://github.com/microsoft/kiota-serialization-form-go/commit/83f0e05c1f95bfbde03956f0f0e620565d15d3d3) - `2026-12-04T11:04:54Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-form-go/pull/184)
- [build(deps): bump github.com/microsoft/kiota-abstractions-go](https://github.com/microsoft/kiota-serialization-form-go/commit/51cc0a9beb65a77e303025395eeccd89ef34ec5b) - `2026-12-03T22:36:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-form-go/pull/184)

### microsoft/kiota-serialization-text-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #204 from microsoft/dependabot/go_modules/github.c…](https://github.com/microsoft/kiota-serialization-text-go/commit/cd460058c7d4de3f54e36b0114793825874d1cb2) - `2026-12-04T11:03:09Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-text-go/pull/204)
- [build(deps): bump github.com/microsoft/kiota-abstractions-go](https://github.com/microsoft/kiota-serialization-text-go/commit/122ba043df34b501547a7dc92aba3e4e9ec59251) - `2026-12-04T02:41:44Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-text-go/pull/204)

### microsoft/kiota-serialization-json-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #251 from microsoft/dependabot/go_modules/github.c…](https://github.com/microsoft/kiota-serialization-json-go/commit/1bb33b34b932bccca78598f974d88531494bfc69) - `2026-12-04T11:02:55Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-json-go/pull/251)
- [build(deps): bump github.com/microsoft/kiota-abstractions-go](https://github.com/microsoft/kiota-serialization-json-go/commit/403e256631cc0e0da20f9ad9027cc16c727f916b) - `2026-12-04T06:41:46Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-serialization-json-go/pull/251)

### microsoft/kiota-http-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #323 from microsoft/dependabot/go_modules/github.c…](https://github.com/microsoft/kiota-http-go/commit/8caa910f7f1e5458e215078f30085af5a3a74ad2) - `2026-12-04T11:02:27Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-http-go/pull/323)
- [chore(deps): bump github.com/microsoft/kiota-abstractions-go](https://github.com/microsoft/kiota-http-go/commit/17b450085002a654449b8458aa8c31ce52b83fc2) - `2026-12-04T09:11:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-http-go/pull/323)

### Azure/dacs (2 commit(s), signal 77)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #212 from Azure/docs/nvme-storage-warning-checks](https://github.com/Azure/dacs/commit/49bdce6a0e3f76d2fe34bf4a986cf955e58ae3fc) - `2026-12-04T07:46:51Z` - Hrishikesh Kashyap (@Hrishikeshkashyap) - PR: [docs: explain post-install NVMe warning checks](https://github.com/Azure/dacs/pull/212)
- [docs: explain post-install NVMe warning checks](https://github.com/Azure/dacs/commit/ec4ad89fa2c493a8b19a5ec3ea2727344bfd8c15) - `2026-12-04T05:41:01Z` - Hrishikesh Kashyap (@Hrishikeshkashyap) - PR: [docs: explain post-install NVMe warning checks](https://github.com/Azure/dacs/pull/212)

### Azure-Samples/Spec2Cloud (2 commit(s), signal 0)

Tags: `bot-only, samples`

- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/52ebd8cb8cf6b442403d0c8bd9ad3fc29d966fdc) - `2026-12-04T03:06:55Z` - github-actions[bot] (@github-actions[bot])
- [Update templates.json [automated]](https://github.com/Azure-Samples/Spec2Cloud/commit/8284906ee34a0741c06dce4a945c9121dafacf0c) - `2026-12-04T02:08:20Z` - github-actions[bot] (@github-actions[bot])

### Azure/homebrew-azd (2 commit(s), signal 87)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.41.0-beta.1-daily.7142770](https://github.com/Azure/homebrew-azd/commit/7039917e6efc040e73c403da5e4f4e4b6fd59f11) - `2026-12-04T02:57:54Z` - azure-sdk (@azure-sdk)
- [Update for azd release 1.41.0-beta.1-daily.7140837](https://github.com/Azure/homebrew-azd/commit/4867d5957501bca56d2811a5881e4a3b8d362016) - `2026-12-03T19:34:45Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-dotnet (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/be4a8f31cc980416145ed60dbb231b37745f01fe) - `2026-12-04T02:18:53Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/9347e8405492c8fe794c79ef1641f66651d1c080) - `2026-12-03T23:52:58Z` - azure-sdk (@azure-sdk)

### microsoft/entrabot (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #187 from microsoft/fix/prevent-diy-polling-schedule](https://github.com/microsoft/entrabot/commit/0ed47d30b5f8359f25704600363cf6d589c1048d) - `2026-12-03T20:28:26Z` - Brandon Werner (@brandwe) - PR: [Prevent DIY polling loops with server-side circuit breaker](https://github.com/microsoft/entrabot/pull/187)
- [Prevent DIY polling loops with server-side circuit breaker and non-pu…](https://github.com/microsoft/entrabot/commit/9df0f893d275ac7ec35bb08b5b8cac65d985df08) - `2026-12-03T18:06:08Z` - B. Brandon Werner (@brandwe) - PR: [Prevent DIY polling loops with server-side circuit breaker](https://github.com/microsoft/entrabot/pull/187)

### microsoft/winget-cli (2 commit(s), signal 77)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Bump github/gh-aw-actions/setup from 1.3.1 to 1.4.0 in the github-act…](https://github.com/microsoft/winget-cli/commit/794d29b57265de6508aae1fefb41839b7e7a1006) - `2026-12-03T18:52:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump github/gh-aw-actions/setup from 1.3.1 to 1.4.0 in the github-actions group](https://github.com/microsoft/winget-cli/pull/6728)
- [Fix package name matching to ignore symbols like ® when omitted from …](https://github.com/microsoft/winget-cli/commit/51290132c2770406be6b159e48ea75a6890e23d9) - `2026-12-03T17:49:30Z` - Kaleb Luedtke (@Trenly) - PR: [Fix package name matching to ignore symbols like ® when omitted from query](https://github.com/microsoft/winget-cli/pull/6559)

### Azure-Samples/functions-quickstart-mcp-go-azd (2 commit(s), signal 77)

Tags: `human-authored, product:Azure SDK, samples, watchlist`

- [Add template descriptor for the Go Remote MCP Server (#6)](https://github.com/Azure-Samples/functions-quickstart-mcp-go-azd/commit/ff1cbbbb0441167bc56dd259681caaec28726f63) - `2026-12-03T18:37:53Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the Go Remote MCP Server](https://github.com/Azure-Samples/functions-quickstart-mcp-go-azd/pull/6)
- [Add MIT license (#5)](https://github.com/Azure-Samples/functions-quickstart-mcp-go-azd/commit/15b806cd4d1480ff26c0b7d621cee0827dedc3aa) - `2026-12-03T18:29:41Z` - pdthummar (@pdthummar) - PR: [Add MIT license to the Go MCP sample](https://github.com/Azure-Samples/functions-quickstart-mcp-go-azd/pull/5)

### microsoft/kiota-authentication-azure-go (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #262 from microsoft/dependabot/go_modules/github.c…](https://github.com/microsoft/kiota-authentication-azure-go/commit/7bf97f2a8924c5abb4b39de229c3feb51e2fe67c) - `2026-12-03T17:31:39Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-authentication-azure-go/pull/262)
- [build(deps): bump github.com/microsoft/kiota-abstractions-go](https://github.com/microsoft/kiota-authentication-azure-go/commit/d7ed97d725e50c7ccb177615aaab251f5ef6c14f) - `2026-12-03T17:12:30Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump github.com/microsoft/kiota-abstractions-go from 1.12.2 to 1.12.3](https://github.com/microsoft/kiota-authentication-azure-go/pull/262)

### microsoft/XBOX-Godot-NetRumble (1 commit(s), signal 51)

Tags: `human-authored, release-language, samples`

- [Remove the version number from the README banner (#41)](https://github.com/microsoft/XBOX-Godot-NetRumble/commit/7f81cbb8cb43805c039818a60f470d84fcfd4ecb) - `2026-12-04T21:06:37Z` - Zach Hooper (XBOX) (@zachhooper) - PR: [Remove the version number from the README banner](https://github.com/microsoft/XBOX-Godot-NetRumble/pull/41)

### microsoft/XBOX-MonoGame-NetRumble (1 commit(s), signal 86)

Tags: `human-authored, release-language, samples, watchlist`

- [Remove the version from the README banner and add a release badge (#30)](https://github.com/microsoft/XBOX-MonoGame-NetRumble/commit/3e8f0dfa0caaaa5d5503ad47a233741075267809) - `2026-12-04T21:06:30Z` - Zach Hooper (XBOX) (@zachhooper) - PR: [Remove the version from the README banner and add a release badge](https://github.com/microsoft/XBOX-MonoGame-NetRumble/pull/30)

### microsoft/CopilotStudioSamples (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [docs: improve ESS retirement notice and migration navigation (#561)](https://github.com/microsoft/CopilotStudioSamples/commit/8a1075b0eafa4734f33253c96191cb6778196c4c) - `2026-12-04T21:02:05Z` - roohyfatima2026 (@roohyfatima2026) - PR: [docs: improve ESS retirement notice and migration navigation](https://github.com/microsoft/CopilotStudioSamples/pull/561)

### microsoft/webiq-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Wording: rename "Customer Management API" to "Web IQ management API" …](https://github.com/microsoft/webiq-samples/commit/ec6b072831a34d1ec327bc5c723c4adad8302ac2) - `2026-12-04T20:40:05Z` - Luis Gonzalez (@LuigiDiMaui) - PR: [Wording: rename "Customer Management API" to "Web IQ management API" (naming alignment)](https://github.com/microsoft/webiq-samples/pull/30)

### Azure-Samples/explore-iot-operations (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Pin GitHub Actions to full-length commit SHAs (#214)](https://github.com/Azure-Samples/explore-iot-operations/commit/75b23d7eadc6cbf65127129aee432c69e06cc9ba) - `2026-12-04T19:39:32Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/explore-iot-operations/pull/214)

### microsoft/amplifier-module-provider-gemini (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix: allow ordinary text with session media enabled](https://github.com/microsoft/amplifier-module-provider-gemini/commit/7314b6e167fead672868d6469d84cc7f1d1c2914) - `2026-12-04T19:17:00Z` - Marc Goodner (@robotdad) - PR: [fix: allow ordinary text with session media enabled](https://github.com/microsoft/amplifier-module-provider-gemini/pull/71)

### Azure-Samples/terraform-github-actions (1 commit(s), signal 86)

Tags: `human-authored, release-language, samples, watchlist`

- [Pin GitHub Actions to latest release commit SHAs (#41)](https://github.com/Azure-Samples/terraform-github-actions/commit/edf60996ec8bc0c71ce486650225c7724d480a6e) - `2026-12-04T18:35:33Z` - T.J. Corrigan (@tjcorr) - PR: [Pin GitHub Actions to latest release commit SHAs](https://github.com/Azure-Samples/terraform-github-actions/pull/41)

### Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2 (1 commit(s), signal 86)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Merge pull request #833 from hossnrabbit/harness/autonomous-idweb-mai…](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/commit/5e577b657bea05bcfa32df25462e477dbe0d89ca) - `2026-12-04T18:29:15Z` - hossnrabbit (@hossnrabbit) - PR: [Add SDK version maintenance automation harness](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/pull/833)

### Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob (1 commit(s), signal 21)

Tags: `bot-only, dependency-noise, release, samples`

- Release: [v1.1.1](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob/releases/tag/v1.1.1) - `2026-12-03T19:12:40Z`
- [Bump fast-xml-parser from 5.12.0 to 5.12.1 in /src (#18)](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob/commit/97c1274d08c87904c6085aec69128ecae34df521) - `2026-12-04T18:25:10Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump fast-xml-parser from 5.12.0 to 5.12.1 in /src](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob/pull/18)

### Azure/AppConfiguration (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Python Feature Manager 2.3.0 (#1187)](https://github.com/Azure/AppConfiguration/commit/50048cefa1502959b9929567c5bf3b8020b288fb) - `2026-12-04T18:24:33Z` - Matthew Metcalf (@mrm9084) - PR: [Python Feature Manager 2.3.0](https://github.com/Azure/AppConfiguration/pull/1187)

### Azure/terraform-azurerm-avm-res-devtestlab-lab (1 commit(s), signal 26)

Tags: `bot-only, training, watchlist`

- [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-res-devtestlab-lab/commit/347093efe0c383dea9a89aca577daa5ba6a13d03) - `2026-12-04T18:02:50Z` - azure-verified-modules[bot] (@azure-verified-modules[bot]) - PR: [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-res-devtestlab-lab/pull/96)

### MicrosoftLearning/EshopOnWebDN11 (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Initial commit](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/9c3ebbc342f38ea3386aae27eaa4b64fcdb72785) - `2026-12-04T17:28:42Z` - Luiz Macedo (@LuizMacedo)

### Azure/terraform-azurerm-avm-ptn-commercial-marketplace (1 commit(s), signal 26)

Tags: `bot-only, samples, watchlist`

- [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/commit/44f2440154394d5fff7b6fd723e08fd5271b6ba6) - `2026-12-04T17:07:55Z` - azure-verified-modules[bot] (@azure-verified-modules[bot]) - PR: [chore: run avm pre-commit [skip ci]](https://github.com/Azure/terraform-azurerm-avm-ptn-commercial-marketplace/pull/81)

### microsoft/fabric-data-agent-workshop (1 commit(s), signal 116)

Tags: `human-authored, product:Azure AI, release, training, watchlist`

- Release: [2026.12](https://github.com/microsoft/fabric-data-agent-workshop/releases/tag/v1.0.5) - `2026-12-04T16:55:43Z`
- [Merge pull request #1 from pawarbi/main](https://github.com/microsoft/fabric-data-agent-workshop/commit/e674d8041773539ac016a57ac8f3f40a402879a0) - `2026-12-04T16:47:13Z` - Abid Nazir Guroo (@AbidGuroo) - PR: [Updated data agent workshop notebooks](https://github.com/microsoft/fabric-data-agent-workshop/pull/1)

### microsoft/amplifier-app-cli (1 commit(s), signal 101)

Tags: `docs, human-authored, security, watchlist`

- [security: enforce 'select, never define' for folder settings at run time](https://github.com/microsoft/amplifier-app-cli/commit/2ea132dd6f784c7bc1eacfa26e1396aab19fc123) - `2026-12-04T16:20:52Z` - Salil Das (@sadlilas) - PR: [security: enforce 'select, never define' for folder settings at run time](https://github.com/microsoft/amplifier-app-cli/pull/203)

### Azure/azureml-examples (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Update ai-platform-docs CODEOWNERS entries (#4160)](https://github.com/Azure/azureml-examples/commit/082b64a04320c373075cd7c6a60fadae42564743) - `2026-12-04T15:42:50Z` - Sheri Gilley (@sdgilley) - PR: [Update ai-platform-docs CODEOWNERS entries](https://github.com/Azure/azureml-examples/pull/4160)

### MicrosoftDocs/azure-docs-cli (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-cli/commit/3b727ad0cc20f01ab86cd4eb7d5705a759861c46) - `2026-12-04T12:53:47Z` - docsreference@microsoft.com

### Azure/mlops-project-template (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #153 from danfiedler-msft/danfiedler/pin-actions](https://github.com/Azure/mlops-project-template/commit/cab2bc09119c460e4e76e6939cc044672fcc1366) - `2026-12-04T10:45:27Z` - Ethan Jones (@ejones18) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure/mlops-project-template/pull/153)

### Azure/mlops-templates (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #94 from danfiedler-msft/danfiedler/pin-actions](https://github.com/Azure/mlops-templates/commit/7bf49acf060a5f6e48cc475c11257cc135e287c2) - `2026-12-04T10:42:52Z` - Ethan Jones (@ejones18) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure/mlops-templates/pull/94)

### dotnet/docs-maui (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Android (.NET 11): document R8 private-members default (#3664)](https://github.com/dotnet/docs-maui/commit/0ecaa08ca49f17d05b0ccd4a5ffcda332aa33f22) - `2026-12-04T08:13:17Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Android (.NET 11): document R8 private-members default](https://github.com/dotnet/docs-maui/pull/3664)

### Azure-Samples/azure-openai-keyless-js (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps): bump the github-actions group with 2 updates (#16)](https://github.com/Azure-Samples/azure-openai-keyless-js/commit/4d6c00e2103e841419bcef711e30d9a1a68cba6a) - `2026-12-04T08:02:23Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump the github-actions group with 2 updates](https://github.com/Azure-Samples/azure-openai-keyless-js/pull/16)

### microsoft/dynamics-365-contact-center (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Users/chealwoo/add license (#94)](https://github.com/microsoft/dynamics-365-contact-center/commit/41a036a934303f8c5a105da97ef3b0fff87965b2) - `2026-12-04T07:03:43Z` - Daniel Chealwoo Lee (@chealwoo) - PR: [Users/chealwoo/add license](https://github.com/microsoft/dynamics-365-contact-center/pull/94)

### microsoft/voice-agent (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #164 from uchihaqyf-bot/yufangqin/cascade-stage-fixes](https://github.com/microsoft/voice-agent/commit/2aa749fb9181c6ded4eb01d7627e39fa1b03bbab) - `2026-12-04T06:23:20Z` - Yulin Li (@yulin-li) - PR: [Workflow samples: stage fixes for hotel, travel, appointment setter and phone order](https://github.com/microsoft/voice-agent/pull/164)

### Azure/avdaccelerator (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #876 from danfiedler-msft/danfiedler/pin-actions](https://github.com/Azure/avdaccelerator/commit/9b253190637bb394e41a881f6d6b3ca4e7d3100f) - `2026-12-04T00:58:10Z` - Jason Masten (@jamasten) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure/avdaccelerator/pull/876)

### microsoft/playwright.dev (1 commit(s), signal 26)

Tags: `bot-only, docs, product:Azure AI, watchlist`

- [docs(agent-cli): document direct CDP WebSocket URLs (#2201)](https://github.com/microsoft/playwright.dev/commit/091c875e99d4fd6b0715399f2a4adc8f3ac4383d) - `2026-12-04T00:42:11Z` - microsoft-playwright-automation[bot] (@microsoft-playwright-automation[bot]) - PR: [docs(agent-cli): document direct CDP WebSocket URLs](https://github.com/microsoft/playwright.dev/pull/2201)

### Azure/awesome-azd (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [Generate repository metrics snapshot during release (#1147)](https://github.com/Azure/awesome-azd/commit/11cd0954a64413ecf68635d81ed73fc517b6dc12) - `2026-12-03T21:59:16Z` - hemarina (@hemarina) - PR: [Generate repository metrics snapshot during release](https://github.com/Azure/awesome-azd/pull/1147)

### SharePoint/sp-dev-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Revise storage limit for trial containers](https://github.com/SharePoint/sp-dev-docs/commit/2661da88b2fef8eb73f3f215b29656c742db9a79) - `2026-12-03T19:48:18Z` - Javier Alvarez (@javieralvarezchiang)

### Azure/aksArc (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [add sample gpu config and scripts (#465)](https://github.com/Azure/aksArc/commit/14e43d2c91b1a7e10d3a0e715ef31cceba308955) - `2026-12-03T19:14:21Z` - Jagadish Murugan (@jagadishmurugan) - PR: [add sample gpu config and scripts](https://github.com/Azure/aksArc/pull/465)

### Azure/data-api-builder (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Update linking table auth flow (#3941)](https://github.com/Azure/data-api-builder/commit/5c0b6e67568745d0589f17431b14e2dd2da93bb0) - `2026-12-03T19:09:43Z` - aaronburtle (@aaronburtle) - PR: [Update linking table auth flow](https://github.com/Azure/data-api-builder/pull/3941)

### Azure-Samples/durable-functions-quickstart-go-azd (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the Go Durable Functions Fan-Out/Fan-In (#4)](https://github.com/Azure-Samples/durable-functions-quickstart-go-azd/commit/9a31fa5ebe1c7f50bfbb4c96eb4d0ec7abddfb7f) - `2026-12-03T18:43:08Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the Go Durable Functions Fan-Out/Fan-In](https://github.com/Azure-Samples/durable-functions-quickstart-go-azd/pull/4)

### Azure-Samples/functions-quickstart-go-azd-cosmosdb (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the Go Cosmos DB Trigger (#4)](https://github.com/Azure-Samples/functions-quickstart-go-azd-cosmosdb/commit/9b463ed28c6cfdac55aa5fb2c29b533861bd0bf3) - `2026-12-03T18:43:02Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the Go Cosmos DB Trigger](https://github.com/Azure-Samples/functions-quickstart-go-azd-cosmosdb/pull/4)

### microsoft/react-native-windows-samples (1 commit(s), signal 41)

Tags: `bot-only, dependency-noise, samples, security, watchlist`

- [📦 Bump the security-updates group across 5 directories with 7 updates…](https://github.com/microsoft/react-native-windows-samples/commit/dfdf4c99ab465e427c9a31fb870d6f4e9800df0a) - `2026-12-03T18:37:40Z` - dependabot[bot] (@dependabot[bot]) - PR: [📦 Bump the security-updates group across 5 directories with 7 updates](https://github.com/microsoft/react-native-windows-samples/pull/1374)

### microsoft/ps-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Pin GitHub Actions to full-length commit SHAs (#25)](https://github.com/microsoft/ps-docs/commit/8dfcfcfa8ff3ff52d382f5d1b8caac6d81fcaac3) - `2026-12-03T18:36:20Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/ps-docs/pull/25)

### Azure/azure-iot-sdk-node (1 commit(s), signal 86)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Merge pull request #1274 from huguesBouvier/users/hubouvie/s360-fixed…](https://github.com/Azure/azure-iot-sdk-node/commit/d7d5f3b55725d7535521ac15d0773f016829439c) - `2026-12-03T18:33:57Z` - Ewerton Scaboro da Silva (@ewertons) - PR: [fix(deps): require patched TOML and redirect versions](https://github.com/Azure/azure-iot-sdk-node/pull/1274)

### OfficeDev/office-js-docs-reference (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Automatically generated docs (#2670)](https://github.com/OfficeDev/office-js-docs-reference/commit/c1504687f5f40238ea20e8064dde025b43d21f16) - `2026-12-03T18:24:45Z` - Elizabeth Samuel (@ElizabethSamuel-MSFT) - PR: [Automatically generated docs](https://github.com/OfficeDev/office-js-docs-reference/pull/2670)

### Azure-Samples/functions-connectors-typescript (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Polling Connectors samples (#18)](https://github.com/Azure-Samples/functions-connectors-typescript/commit/38480a1f030075f3af0a39e8d4df7dcd09cc017c) - `2026-12-03T18:24:01Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Polling Connectors samples](https://github.com/Azure-Samples/functions-connectors-typescript/pull/18)

### Azure/setup-azd (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, samples, watchlist`

- [Bump the "all-dependencies" group with 1 update across multiple ecosy…](https://github.com/Azure/setup-azd/commit/205bcaf28cc78207fc9ac9015689925a6cf60fa3) - `2026-12-03T18:23:01Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the "all-dependencies" group with 1 update across multiple ecosystems](https://github.com/Azure/setup-azd/pull/661)

### Azure-Samples/functions-quickstart-powershell-azd-eventhub (1 commit(s), signal 76)

Tags: `human-authored, product:PowerShell, samples, watchlist`

- [Add synthesis descriptor for the Event Hubs QuickStart (#3)](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventhub/commit/9fb50b015629ff7e1ae5afb494424363482ffc16) - `2026-12-03T18:12:15Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Event Hubs QuickStart](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventhub/pull/3)

### Azure-Samples/functions-quickstart-typescript-azd-cosmosdb (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Cosmos DB QuickStart (#14)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-cosmosdb/commit/1538da039fafcd78e3f45832a358753aba7bb68c) - `2026-12-03T18:12:09Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Cosmos DB QuickStart](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-cosmosdb/pull/14)

### Azure-Samples/simple-agent-functions-typescript (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add synthesis descriptor for the Simple Agent sample (#6)](https://github.com/Azure-Samples/simple-agent-functions-typescript/commit/56c91154b8172dcea9c71ab76cf05649677609f8) - `2026-12-03T18:12:07Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-typescript/pull/6)

### Azure-Samples/functions-quickstart-typescript-azd-sql (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the SQL QuickStart (#5)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql/commit/5d79afd19003290746e56be980d56e115a9e57e5) - `2026-12-03T18:12:07Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the SQL QuickStart](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql/pull/5)

### Azure-Samples/functions-quickstart-typescript-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Event Hubs QuickStart (#10)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventhub/commit/99b8e99d7ca347b275c9f4bc8e2f28e7f8b46bce) - `2026-12-03T18:12:00Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Event Hubs QuickStart](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventhub/pull/10)

### Azure-Samples/functions-quickstart-javascript-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Event Hubs QuickStart (#3)](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventhub/commit/c627081943dd4c28d62ff11c6d7d3f05bb3caf66) - `2026-12-03T18:12:00Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Event Hubs QuickStart](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventhub/pull/3)

### Azure-Samples/simple-agent-functions-java (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add synthesis descriptor for the Simple Agent sample (#2)](https://github.com/Azure-Samples/simple-agent-functions-java/commit/27bfecb233428257edb7137680baaa46f54d16ec) - `2026-12-03T18:11:53Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-java/pull/2)

### Azure-Samples/functions-quickstart-java-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Event Hubs QuickStart (#2)](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventhub/commit/23bb50c84f843234a056dea00b75fcdd734cb416) - `2026-12-03T18:11:53Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Event Hubs QuickStart](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventhub/pull/2)

### Azure-Samples/functions-connectors-python (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Polling Connectors samples (#27)](https://github.com/Azure-Samples/functions-connectors-python/commit/07babceed21a9a488739cef73d91eb8b22ad300c) - `2026-12-03T18:11:52Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Polling Connectors samples](https://github.com/Azure-Samples/functions-connectors-python/pull/27)

### Azure-Samples/simple-agent-functions-python (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add synthesis descriptor for the Simple Agent sample (#10)](https://github.com/Azure-Samples/simple-agent-functions-python/commit/4f15e4998ae072a5a8fc6640b078cb4dcce3d0d5) - `2026-12-03T18:11:46Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-python/pull/10)

### Azure-Samples/functions-quickstart-python-azd-sql (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the SQL QuickStart (#7)](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql/commit/87dc3fb10e9f2fe507991c215cc0506828ef7ae5) - `2026-12-03T18:11:45Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the SQL QuickStart](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql/pull/7)

### Azure-Samples/functions-quickstart-python-azd-eventhub (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the Event Hubs QuickStart (#5)](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventhub/commit/443328dd22e374389b46a56ae022dbad3eee1cd5) - `2026-12-03T18:11:45Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Event Hubs QuickStart](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventhub/pull/5)

### Azure-Samples/simple-agent-functions-dotnet (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, product:Azure SDK, samples, watchlist`

- [Add synthesis descriptor for the Simple Agent sample (#3)](https://github.com/Azure-Samples/simple-agent-functions-dotnet/commit/b8c3e3374a8d7410df8ed5ee407a86a9afa33715) - `2026-12-03T18:11:39Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the Simple Agent sample](https://github.com/Azure-Samples/simple-agent-functions-dotnet/pull/3)

### Azure-Samples/functions-quickstart-python-http-azd (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add template descriptor for the Python HTTP Trigger (#26)](https://github.com/Azure-Samples/functions-quickstart-python-http-azd/commit/cccae4c7675c355a500b87aef67a015e709851ec) - `2026-12-03T18:11:39Z` - pdthummar (@pdthummar) - PR: [Add template descriptor for the Python HTTP Trigger](https://github.com/Azure-Samples/functions-quickstart-python-http-azd/pull/26)

### Azure-Samples/functions-quickstart-dotnet-azd-sql (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Add synthesis descriptor for the SQL QuickStart (#18)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql/commit/31d13d51e51d38cdf94858ead12a6141f9c94abf) - `2026-12-03T18:11:38Z` - pdthummar (@pdthummar) - PR: [Add synthesis descriptor for the SQL QuickStart](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql/pull/18)

### microsoft/XBOX-Godot-Sample (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Move main to April 2026 Update 5 GDK (2604.5.7903) (#227)](https://github.com/microsoft/XBOX-Godot-Sample/commit/da42843d5c87f105855c502b6a94a1731c1a6560) - `2026-12-03T17:11:08Z` - James Lenell (@jameslen-atg) - PR: [Move main to April 2026 Update 5 GDK (2604.5.7903)](https://github.com/microsoft/XBOX-Godot-Sample/pull/227)

### microsoft/SPARROW (1 commit(s), signal 41)

Tags: `human-authored, training`

- [Merge pull request #93 from microsoft/dependabot/github_actions/githu…](https://github.com/microsoft/SPARROW/commit/ad0060b3504fc8191b1b28e24703a5187d16f80f) - `2026-12-03T16:57:26Z` - Federico Alves (@urucoder) - PR: [chore(deps): bump the github-actions group across 1 directory with 2 updates](https://github.com/microsoft/SPARROW/pull/93)

### dotnet/docs-actions (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [Bump the github-actions group with 3 updates (#56)](https://github.com/dotnet/docs-actions/commit/7d4f0cdb1d416bf58f5c8ffaceb6efcd9540ad5c) - `2026-12-03T16:45:13Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 3 updates](https://github.com/dotnet/docs-actions/pull/56)

### MicrosoftDocs/windows-driver-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Revise technical support instructions for Partner Center (#3339)](https://github.com/MicrosoftDocs/windows-driver-docs/commit/9b24163ddfe7406961ccf9f362382b1fe49c3495) - `2026-12-03T15:54:24Z` - Cymoki (@Cymoki)

### MicrosoftLearning/mslearn-fabric (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Clarify lab instructions and improve Activator scenario details (#479)](https://github.com/MicrosoftLearning/mslearn-fabric/commit/81e75d077d0990bb9b050bbdba16bbd4cd2936ed) - `2026-12-03T15:50:34Z` - v-vfarias (@v-vfarias) - PR: [Clarify lab instructions and improve Activator scenario details](https://github.com/MicrosoftLearning/mslearn-fabric/pull/479)

### microsoft/CopilotAnalyticsLabs (1 commit(s), signal 76)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #52 from microsoft/users/martinct/add-cowork-super…](https://github.com/microsoft/CopilotAnalyticsLabs/commit/8c0a01183ce98d9df662faed3c006fe29ced8a61) - `2026-12-03T15:08:21Z` - Martin Chan (@martinctc) - PR: [feat(templates): add Cowork Super User Report](https://github.com/microsoft/CopilotAnalyticsLabs/pull/52)

### microsoft/kiota-python (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, watchlist`

- [Merge pull request #944 from Muneer320/fix/retry-asctime-utc](https://github.com/microsoft/kiota-python/commit/5f084a59bb41cf716ebd7d69f547f2ef64aa81a0) - `2026-12-03T14:47:01Z` - Vincent Biret (@baywet) - PR: [fix(http): interpret asctime retry dates as UTC](https://github.com/microsoft/kiota-python/pull/944)

### Azure-Samples/foundry-hosted-agents-workshop (1 commit(s), signal 76)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [Step 4: use plain wording for the main.py change (#37)](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/commit/21c8b27a5b53de51e10371105faa0e885dee099b) - `2026-12-03T14:05:49Z` - Pierre Malarme (@pmalarme) - PR: [Step 4: use plain wording for the main.py change](https://github.com/Azure-Samples/foundry-hosted-agents-workshop/pull/37)

### microsoft/forge-lab (1 commit(s), signal 41)

Tags: `human-authored, training`

- [Configure automated blog publication at microsoft.github.io/forge-lab](https://github.com/microsoft/forge-lab/commit/66983de50364ee698ba1c68505299041da82c2cb) - `2026-12-03T14:01:42Z` - Taesoo Kim (@tsgates)

</details>
