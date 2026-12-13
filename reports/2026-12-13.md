# Microsoft Ecosystem Daily Brief - 2026-12-13

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-13 05:17 UTC - Window: 24.7h from 2026-12-12 04:37 UTC to 2026-12-13 05:17 UTC.
> 28 repo(s) moved - 93 commit(s) - 8 release item(s) - 12 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 8 release item(s) were detected during the window.
- Security-related changes appeared in Azure/Managed-Instance-on-Azure-App-Service, dotnet/android-api-docs, microsoft/MCP-Server-and-PostgreSQL-Sample-Retail.
- Start with human-authored changes in Azure/Managed-Instance-on-Azure-App-Service, dotnet/android-api-docs, Azure/azure-cli-extensions, microsoft/MCP-Server-and-PostgreSQL-Sample-Retail.
- 27 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16814 |
| Repositories after filters | 2489 |
| `pushed_at` candidates | 91 |
| Enrichment candidates | 91 |
| Repositories with movement | 28 |
| Default-branch commits | 93 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [Azure/Managed-Instance-on-Azure-App-Service](https://github.com/Azure/Managed-Instance-on-Azure-App-Service) | 100 | security_fix | human | low | [Updated vulnerable packages](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/15) | `2026-12-12T18:32:58Z` |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 100 | security_fix | human | low | [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136) | `2026-12-12T05:30:49Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | unknown | low | [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) | `2026-12-12T05:53:38Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | human | low | [[Release] Update index.json for extension [azure-iot-ops-2.12.0]](https://github.com/Azure/azure-cli-extensions/pull/10660) | `2026-12-12T05:52:37Z` |
| [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | 95 | security_fix | human | low | [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47) | `2026-12-13T03:32:58Z` |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 90 | release | unknown | low | [SimpleChat 1.0.187](https://github.com/microsoft/simplechat/releases/tag/v1.0.187) | `2026-12-12T20:53:51Z` |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | 90 | release | unknown | low | [v1.13.16](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.16) | `2026-12-12T14:54:39Z` |
| [Azure/Managed-Instance-on-Azure-App-Service](https://github.com/Azure/Managed-Instance-on-Azure-App-Service) | 90 | bug_fix | human | low | [Updated packages and fixed assembly redirects](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/16) | `2026-12-12T22:25:19Z` |
| [Azure/ALZ-Bicep](https://github.com/Azure/ALZ-Bicep) | 90 | bug_fix | human | low | [fix: preserve generated policy IDs through loop-local lint checks](https://github.com/Azure/ALZ-Bicep/pull/1187) | `2026-12-12T06:35:56Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 90 | docs_update | human | low | [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/86e1a2947e78b11a958a1719a5ba7dae25416bcb) | `2026-12-12T22:24:07Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 90 | docs_update | human | low | [Merge pull request #38997 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/938f2c1326199e5e9c89420dde930d40686f9caf) | `2026-12-12T22:21:55Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 90 | docs_update | human | low | [Update links to point to main branch in documentation](https://github.com/MicrosoftDocs/sql-docs/pull/10540) | `2026-12-12T21:46:28Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 90 | docs_update | human | low | [Change default branch from 'live' to 'main' (#38995)](https://github.com/MicrosoftDocs/sql-docs/commit/1cee10bc6684fafe9c92504b68417a446518b288) | `2026-12-12T21:32:41Z` |
| [microsoft/amplifier-module-provider-openai](https://github.com/microsoft/amplifier-module-provider-openai) | 90 | docs_update | human | low | [feat: advertise fast/cheap model capabilities and remove purpose_recommendations](https://github.com/microsoft/amplifier-module-provider-openai/pull/168) | `2026-12-12T18:18:31Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs_update | human | low | [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/346d27fe1d90ac889523b7054b4505f5f7e6f8ad) | `2026-12-12T18:12:21Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 21 | 12 | 36 | 1 | 2 | [Updated vulnerable packages](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/15); [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0); [[Release] Update index.json for extension [azure-iot-ops-2.12.0]](https://github.com/Azure/azure-cli-extensions/pull/10660) |
| Unmapped Activity | 9 | 9 | 22 | 7 | 2 | [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47); [SimpleChat 1.0.187](https://github.com/microsoft/simplechat/releases/tag/v1.0.187); [v1.13.16](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.16) |
| .NET | 1 | 3 | 7 | 0 | 1 | [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136) |
| Microsoft Graph | 0 | 1 | 4 | 0 | 0 |  |
| Microsoft 365 | 0 | 2 | 2 | 0 | 0 |  |
| Windows | 0 | 1 | 2 | 0 | 0 |  |
| Identity | 0 | 1 | 1 | 0 | 0 |  |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [Azure/Managed-Instance-on-Azure-App-Service](https://github.com/Azure/Managed-Instance-on-Azure-App-Service) | [Security-related change: Updated vulnerable packages](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/15) |
| 2 | [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | [Security-related change: Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136) |
| 3 | [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [Release activity: azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) |
| 4 | [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | [Security-related change: Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47) |
| 5 | [microsoft/simplechat](https://github.com/microsoft/simplechat) | [Release activity: SimpleChat 1.0.187](https://github.com/microsoft/simplechat/releases/tag/v1.0.187) |
| 6 | [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | [Release activity: v1.13.16](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.16) |
| 7 | [Azure/ALZ-Bicep](https://github.com/Azure/ALZ-Bicep) | [Fix signal: fix: preserve generated policy IDs through loop-local lint checks](https://github.com/Azure/ALZ-Bicep/pull/1187) |
| 8 | [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | [Docs update: Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/86e1a2947e78b11a958a1719a5ba7dae25416bcb) |

## Noise and Automation

- 27 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure-Samples/pizza-mcp-agents, microsoftgraph/msgraph-sample-reactspa, Azure/alz-bicep-accelerator, microsoft/MCP-Server-and-PostgreSQL-Sample-Retail, MicrosoftDocs/azure-docs.
- Noise mix: Dependency: 19, Docs: 7, CI/Infra: 1.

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
| Count batches | 3 |
| Detail batches | 1 |
| Repos counted | 91 |
| Repos enriched | 28 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | docs, human-authored, release, release-language, watchlist |
| [Azure/Managed-Instance-on-Azure-App-Service](https://github.com/Azure/Managed-Instance-on-Azure-App-Service) | 106 | human-authored, samples, security, watchlist |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 101 | docs, human-authored, security, watchlist |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 86 | docs, human-authored, watchlist |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | 82 | docs, human-authored, release |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 81 | docs, human-authored, release |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 80 | docs, human-authored, watchlist |
| [MicrosoftDocs/azure-compute-docs](https://github.com/MicrosoftDocs/azure-compute-docs) | 77 | docs, human-authored, watchlist |
| [microsoft/amplifier-module-provider-openai](https://github.com/microsoft/amplifier-module-provider-openai) | 76 | docs, human-authored, product:Azure AI, watchlist |
| [Azure/Azure-Landing-Zones](https://github.com/Azure/Azure-Landing-Zones) | 76 | docs, human-authored, watchlist |
| [Azure/ALZ-Bicep](https://github.com/Azure/ALZ-Bicep) | 76 | docs, human-authored, watchlist |
| [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | 72 | human-authored, samples, security |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | orgs: Azure; keywords: release |
| [Azure/Managed-Instance-on-Azure-App-Service](https://github.com/Azure/Managed-Instance-on-Azure-App-Service) | 106 | orgs: Azure; keywords: copilot |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 101 | keywords: security |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 86 | repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 80 | orgs: MicrosoftDocs |
| [MicrosoftDocs/azure-compute-docs](https://github.com/MicrosoftDocs/azure-compute-docs) | 77 | orgs: MicrosoftDocs |
| [microsoft/amplifier-module-provider-openai](https://github.com/microsoft/amplifier-module-provider-openai) | 76 | products: Azure AI; keywords: openai |
| [Azure/Azure-Landing-Zones](https://github.com/Azure/Azure-Landing-Zones) | 76 | orgs: Azure |
| [Azure/ALZ-Bicep](https://github.com/Azure/ALZ-Bicep) | 76 | orgs: Azure |
| [Azure/alz-bicep-accelerator](https://github.com/Azure/alz-bicep-accelerator) | 54 | orgs: Azure; keywords: release, security |
| [microsoft/react-native-windows-samples](https://github.com/microsoft/react-native-windows-samples) | 42 | keywords: security |
| [Azure-Samples/pizza-mcp-agents](https://github.com/Azure-Samples/pizza-mcp-agents) | 34 | products: Azure AI; keywords: agent |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 26 | orgs: MicrosoftDocs; keywords: entra |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 26 | orgs: Azure |
| [microsoftgraph/msgraph-sample-reactspa](https://github.com/microsoftgraph/msgraph-sample-reactspa) | 19 | products: Microsoft Graph, Azure SDK; orgs: microsoftgraph; keywords: graph, msgraph, sdk |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | [SimpleChat 1.0.187](https://github.com/microsoft/simplechat/releases/tag/v1.0.187) | `2026-12-12T20:53:51Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-search_2.56.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-search_2.56.1) | `2026-12-12T17:05:30Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-servicebus_2.54.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-servicebus_2.54.2) | `2026-12-12T17:05:03Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-trafficmanager_2.55.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-trafficmanager_2.55.2) | `2026-12-12T17:04:49Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-sql_2.55.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-sql_2.55.2) | `2026-12-12T17:02:17Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure.resourcemanager+azure-resourcemanager-storage_2.60.2](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure.resourcemanager%2Bazure-resourcemanager-storage_2.60.2) | `2026-12-12T17:00:52Z` |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | [v1.13.16](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.16) | `2026-12-12T14:54:39Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) | `2026-12-12T05:53:38Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 0 |
| category_changed | 0 |
| default_branch_changed | 1 |
| fork_changed | 0 |
| new_repos | 0 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 18 |
| samples | 10 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| microsoft | 10 |
| Azure | 6 |
| MicrosoftDocs | 4 |
| dotnet | 3 |
| Azure-Samples | 2 |
| OfficeDev | 2 |
| microsoftgraph | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | docs | 1 | 1 | `2026-12-12T05:52:37Z` |
| [Azure/Managed-Instance-on-Azure-App-Service](https://github.com/Azure/Managed-Instance-on-Azure-App-Service) | 106 | samples | 6 | 0 | `2026-12-12T22:25:19Z` |
| [dotnet/android-api-docs](https://github.com/dotnet/android-api-docs) | 101 | docs | 1 | 0 | `2026-12-12T05:30:49Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 86 | docs | 11 | 0 | `2026-12-12T18:12:21Z` |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | 82 | docs | 2 | 1 | `2026-12-12T14:52:58Z` |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 81 | docs | 1 | 1 | `2026-12-12T20:53:28Z` |
| [MicrosoftDocs/sql-docs](https://github.com/MicrosoftDocs/sql-docs) | 80 | docs | 5 | 0 | `2026-12-12T22:24:07Z` |
| [MicrosoftDocs/azure-compute-docs](https://github.com/MicrosoftDocs/azure-compute-docs) | 77 | docs | 2 | 0 | `2026-12-12T07:04:32Z` |
| [microsoft/amplifier-module-provider-openai](https://github.com/microsoft/amplifier-module-provider-openai) | 76 | docs | 1 | 0 | `2026-12-12T18:18:31Z` |
| [Azure/Azure-Landing-Zones](https://github.com/Azure/Azure-Landing-Zones) | 76 | docs | 1 | 0 | `2026-12-12T10:55:14Z` |
| [Azure/ALZ-Bicep](https://github.com/Azure/ALZ-Bicep) | 76 | docs | 1 | 0 | `2026-12-12T06:35:56Z` |
| [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | 72 | samples | 7 | 0 | `2026-12-13T03:52:43Z` |
| [Azure/alz-bicep-accelerator](https://github.com/Azure/alz-bicep-accelerator) | 54 | samples | 4 | 0 | `2026-12-12T06:25:51Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 49 | docs | 9 | 0 | `2026-12-13T05:02:14Z` |
| [microsoft/AZD-for-beginners](https://github.com/microsoft/AZD-for-beginners) | 44 | samples | 4 | 0 | `2026-12-12T21:53:53Z` |
| [microsoft/amplifier-module-provider-gemini](https://github.com/microsoft/amplifier-module-provider-gemini) | 42 | docs | 2 | 0 | `2026-12-12T20:50:33Z` |
| [microsoft/react-native-windows-samples](https://github.com/microsoft/react-native-windows-samples) | 42 | samples | 2 | 0 | `2026-12-12T14:28:39Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 42 | samples | 2 | 0 | `2026-12-12T05:57:58Z` |
| [OfficeDev/Office-Add-in-samples](https://github.com/OfficeDev/Office-Add-in-samples) | 41 | samples | 1 | 0 | `2026-12-13T00:58:23Z` |
| [microsoft/amplifier-module-hooks-streaming-ui](https://github.com/microsoft/amplifier-module-hooks-streaming-ui) | 41 | docs | 1 | 0 | `2026-12-12T21:09:16Z` |

## Repository Details

### Azure-Samples/pizza-mcp-agents (19 commit(s), signal 34)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps-dev): bump axios in /src/registration-webapp (#152)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/667f8e482c61776c1d53df709b7855bfed310bf9) - `2026-12-12T08:07:41Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump axios from 1.11.0 to 1.22.0 in /src/registration-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/152)
- [chore(deps-dev): bump cross-spawn in /src/registration-webapp (#163)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/6e70120a2bda7befd0df846a059b66d70b80eb9a) - `2026-12-12T08:07:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /src/registration-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/163)
- [chore(deps): bump qs and express in /src/registration-api (#164)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/50806ba688c282021a5e08b9ba987d02ec9124f0) - `2026-12-12T08:07:22Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump qs and express in /src/registration-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/164)
- [chore(deps-dev): bump proxy-addr in /src/registration-api (#166)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/c12cdc07101515ab6a04807c55c39870cc62ee01) - `2026-12-12T08:07:14Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump proxy-addr from 2.0.7 to 2.0.8 in /src/registration-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/166)
- [chore(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /src/pizza-a…](https://github.com/Azure-Samples/pizza-mcp-agents/commit/2734fe827557cd6ef0a2b7a4724c320a80e63267) - `2026-12-12T08:07:05Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /src/pizza-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/165)

### MicrosoftDocs/azure-docs (11 commit(s), signal 86)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/346d27fe1d90ac889523b7054b4505f5f7e6f8ad) - `2026-12-12T18:12:21Z` - Learn Build Service GitHub App
- [Merge pull request #323641 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/c1eb474e44abab34c95e81924cff571ed2387ccb) - `2026-12-12T18:09:27Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #323640 from btardif/qs-bicep-p0v3](https://github.com/MicrosoftDocs/azure-docs/commit/bd8c126aae4b368bc9bae1251cb57771a2bc1dd7) - `2026-12-12T17:46:06Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Simplify sku parameter description in Bicep quickstart](https://github.com/MicrosoftDocs/azure-docs/commit/b5fb17ed0741959296d3b0be89522a0e22fe79e2) - `2026-12-12T17:25:14Z` - btardif (@btardif)
- [Use --support active in Bicep runtime lookup command](https://github.com/MicrosoftDocs/azure-docs/commit/9223097cdb2c9a976e2b013a565b213b6c9ffdbd) - `2026-12-12T17:21:27Z` - btardif (@btardif)

### dotnet/runtime (9 commit(s), signal 49)

Tags: `docs, human-authored`

- [Set alignment on COFF unwind sections (#139203)](https://github.com/dotnet/runtime/commit/ae989d4dc9599943d80ff5ba833ec07eead71a11) - `2026-12-13T05:02:14Z` - Nino Floris (@NinoFloris) - PR: [Set alignment on COFF unwind sections](https://github.com/dotnet/runtime/pull/139203)
- [Link minipal with pthread for glibc older than 2.34 (#139196)](https://github.com/dotnet/runtime/commit/34753a4811937ec9c6b21377d7fe9d425eb0d37b) - `2026-12-12T22:10:00Z` - Adeel Mujahid (@am11) - PR: [Link minipal with pthread for glibc older than 2.34](https://github.com/dotnet/runtime/pull/139196)
- [[main] Source code updates from dotnet/dotnet (#139128)](https://github.com/dotnet/runtime/commit/2cf5a2d59808154bbe7e1ad130a669c011b9c97a) - `2026-12-12T20:30:08Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Source code updates from dotnet/dotnet](https://github.com/dotnet/runtime/pull/139128)
- [JIT: Preserve the result type when folding subtraction by zero (#139195)](https://github.com/dotnet/runtime/commit/66132fefb207ef955be407ab43cd96399a1cebd6) - `2026-12-12T20:04:35Z` - Steve (@hez2010) - PR: [JIT: Preserve the result type when folding subtraction by zero](https://github.com/dotnet/runtime/pull/139195)
- [JIT: Clear stale handle flags when folding address offsets in LowerAd…](https://github.com/dotnet/runtime/commit/f9831a1b27a5ef49847deb57f9cfddf89a7a2dba) - `2026-12-12T18:07:04Z` - Steve (@hez2010) - PR: [JIT: Clear stale handle flags when folding address offsets in LowerAdd](https://github.com/dotnet/runtime/pull/139194)

### microsoft/MCP-Server-and-PostgreSQL-Sample-Retail (7 commit(s), signal 72)

Tags: `human-authored, samples, security`

- [Add CodeQL analysis workflow configuration](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/13977b69195e3b6f9d118bc97aa13e7f80564d06) - `2026-12-13T03:52:43Z` - Lee Stott (@leestott)
- [Merge pull request #47 from microsoft/public-hardening/2026-12-13](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/6d3e942833ae989f0fdb9f60e6314dc5d93218d0) - `2026-12-13T03:32:58Z` - Lee Stott (@leestott) - PR: [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47)
- [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/32ad115c5eb95a1d620dc47370e9ed2068babcc2) - `2026-12-13T03:22:27Z` - Lee Stott (@leestott) - PR: [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47)
- [Merge pull request #46 from microsoft/content-validation/2026-12-12](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/bee542ebb5e595f2ca55f3a34231832830cadd57) - `2026-12-13T02:47:07Z` - Lee Stott (@leestott) - PR: [Refresh retail sample documentation, dependencies and setup](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/46)
- [docs: align retail setup, models and learning guidance](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/2a9995cc6be58fd06c5be6939be8c5601def4f7f) - `2026-12-13T02:39:49Z` - Lee Stott (@leestott) - PR: [Refresh retail sample documentation, dependencies and setup](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/46)

### Azure/Managed-Instance-on-Azure-App-Service (6 commit(s), signal 106)

Tags: `human-authored, samples, security, watchlist`

- [Merge pull request #16 from apwestgarth/DevShopSample](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/commit/4379c30a37b22c6beceda5f6fdc32b0033ce19a5) - `2026-12-12T22:25:19Z` - Andrew Westgarth (@apwestgarth) - PR: [Updated packages and fixed assembly redirects](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/16)
- [Updated packages in light of copilot comments](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/commit/0f449b5f44b6b65bed675d1dd1f346872c876153) - `2026-12-12T21:23:59Z` - Andrew Westgarth (@apwestgarth) - PR: [Updated packages and fixed assembly redirects](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/16)
- [Updated packages and fixed assembly redirects](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/commit/1117e3afdf897856bfea86cb1f4ca59194ec272c) - `2026-12-12T21:12:32Z` - Andrew Westgarth (@apwestgarth) - PR: [Updated packages and fixed assembly redirects](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/16)
- [Merge pull request #15 from apwestgarth/DevShopSample](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/commit/346a06135e450e26d8600293baecae0dcc4eefa1) - `2026-12-12T18:32:58Z` - Andrew Westgarth (@apwestgarth) - PR: [Updated vulnerable packages](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/15)
- [Updated vulnerable packages](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/commit/28b0b829cb676fcd8f832ca976030ddf8d29228b) - `2026-12-12T18:31:38Z` - Andrew Westgarth (@apwestgarth) - PR: [Updated vulnerable packages](https://github.com/Azure/Managed-Instance-on-Azure-App-Service/pull/15)

### MicrosoftDocs/sql-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/86e1a2947e78b11a958a1719a5ba7dae25416bcb) - `2026-12-12T22:24:07Z` - Learn Build Service GitHub App
- [Merge pull request #38997 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/938f2c1326199e5e9c89420dde930d40686f9caf) - `2026-12-12T22:21:55Z` - Jason Howell (@JasonWHowell)
- [Confirm merge from repo_sync_working_branch to main to sync with http…](https://github.com/MicrosoftDocs/sql-docs/commit/0bbbeabd001aa50ebee9887dcd5b61611c5fc599) - `2026-12-12T21:56:41Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update links to point to main branch in documentation (#10540)](https://github.com/MicrosoftDocs/sql-docs/commit/76ba3c18521295fab7f76aa4425e7c9f132bb5fd) - `2026-12-12T21:46:28Z` - Jason Howell (@JasonWHowell) - PR: [Update links to point to main branch in documentation](https://github.com/MicrosoftDocs/sql-docs/pull/10540)
- [Change default branch from 'live' to 'main' (#38995)](https://github.com/MicrosoftDocs/sql-docs/commit/1cee10bc6684fafe9c92504b68417a446518b288) - `2026-12-12T21:32:41Z` - Jason Howell (@JasonWHowell)

### microsoft/AZD-for-beginners (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Merge pull request #185 from hyoshioka0128/patch-67](https://github.com/microsoft/AZD-for-beginners/commit/f38dcc450173b3072b69827ad2635badba79b1c3) - `2026-12-12T21:53:53Z` - Lee Stott (@leestott) - PR: [Translate course home link to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/185)
- [Merge pull request #183 from hyoshioka0128/patch-66](https://github.com/microsoft/AZD-for-beginners/commit/37b55be624b5cc32cee5d3502215e023bc89c0c2) - `2026-12-12T21:53:42Z` - Lee Stott (@leestott) - PR: [Revise Japanese translation of bring your own app section](https://github.com/microsoft/AZD-for-beginners/pull/183)
- [Translate course home link to Japanese](https://github.com/microsoft/AZD-for-beginners/commit/81aed3e1aaba17d6643646f23dc7897fee613b3f) - `2026-12-12T16:23:57Z` - Hiroshi Yoshioka (@hyoshioka0128) - PR: [Translate course home link to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/185)
- [Update course navigation link text to Japanese](https://github.com/microsoft/AZD-for-beginners/commit/ef67b4e85c05cfd5b5557d879586c5bc6bf2a271) - `2026-12-12T16:10:45Z` - Hiroshi Yoshioka (@hyoshioka0128) - PR: [Revise Japanese translation of bring your own app section](https://github.com/microsoft/AZD-for-beginners/pull/183)

### microsoftgraph/msgraph-sample-reactspa (4 commit(s), signal 19)

Tags: `bot-only, dependency-noise, product:Azure SDK, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #416 from microsoftgraph/dependabot/npm_and_yarn/g…](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/cc4ebd5b7e1419ab77ef1e9e28eb53d02ed381ba) - `2026-12-12T18:13:39Z` - github-actions[bot] (@github-actions[bot]) - PR: [build(deps): bump react-bootstrap from 2.10.4 to 2.10.10 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/416)
- [Merge pull request #415 from microsoftgraph/dependabot/github_actions…](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/5dce376669030b40deaea2098db87a172dcece55) - `2026-12-12T18:12:59Z` - github-actions[bot] (@github-actions[bot]) - PR: [build(deps): bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/415)
- [build(deps): bump react-bootstrap in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/d041147328640737bbf441be18acdd5120bdd9f1) - `2026-12-12T18:12:19Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump react-bootstrap from 2.10.4 to 2.10.10 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/416)
- [build(deps): bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/c382bc2af59febb1e01393e8ff95b41266484f4f) - `2026-12-12T18:11:32Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump actions/setup-node from 7.1.0 to 7.2.0](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/415)

### Azure/alz-bicep-accelerator (4 commit(s), signal 54)

Tags: `bot-only, dependency-noise, release-language, samples, security, watchlist`

- [chore: bump amannn/action-semantic-pull-request from 6.1.2 to 6.1.4 (…](https://github.com/Azure/alz-bicep-accelerator/commit/786059a5d9705510f3d9e79495879f6b36a4270f) - `2026-12-12T06:25:51Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump amannn/action-semantic-pull-request from 6.1.2 to 6.1.4](https://github.com/Azure/alz-bicep-accelerator/pull/204)
- [chore: bump github/codeql-action/upload-sarif from 4.39.3 to 4.39.5 (…](https://github.com/Azure/alz-bicep-accelerator/commit/1e052494be8440010dfc002a184059c0deb7f2ff) - `2026-12-12T06:25:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump github/codeql-action/upload-sarif from 4.39.3 to 4.39.5](https://github.com/Azure/alz-bicep-accelerator/pull/205)
- [chore: bump step-security/harden-runner from 2.23.0 to 2.24.0 (#207)](https://github.com/Azure/alz-bicep-accelerator/commit/3f16f7353e71f658611094f565f91c9df09db1e2) - `2026-12-12T06:24:54Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump step-security/harden-runner from 2.23.0 to 2.24.0](https://github.com/Azure/alz-bicep-accelerator/pull/207)
- [chore: bump softprops/action-gh-release from 3.0.4 to 3.0.5 (#208)](https://github.com/Azure/alz-bicep-accelerator/commit/94605230ab2d2fa4db482102812bfa8c3fd1eea1) - `2026-12-12T06:24:15Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore: bump softprops/action-gh-release from 3.0.4 to 3.0.5](https://github.com/Azure/alz-bicep-accelerator/pull/208)

### microsoft/amplifier-module-provider-gemini (2 commit(s), signal 42)

Tags: `docs, human-authored`

- [Reserve output in the shared Neon context window (#78)](https://github.com/microsoft/amplifier-module-provider-gemini/commit/1cf24c25c912f4f6927a89571ca8a07e20f6219f) - `2026-12-12T20:50:33Z` - Brian Krabach (@bkrabach) - PR: [Reserve Neon output within API-discovered shared context](https://github.com/microsoft/amplifier-module-provider-gemini/pull/78)
- [feat: advertise fast/cheap capabilities in ModelInfo (#80)](https://github.com/microsoft/amplifier-module-provider-gemini/commit/4f27b570c4774c7e7231c864d858fb7edbaeb62c) - `2026-12-12T18:18:41Z` - Brian Krabach (@bkrabach) - PR: [feat: advertise fast/cheap capabilities in ModelInfo](https://github.com/microsoft/amplifier-module-provider-gemini/pull/80)

### microsoft/dbt-fabricspark (2 commit(s), signal 82)

Tags: `docs, human-authored, release`

- Release: [v1.13.16](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.16) - `2026-12-12T14:54:39Z`
- [fix: verify clustered Delta replacements before retrying (#346)](https://github.com/microsoft/dbt-fabricspark/commit/7c466f6340ae22fb436299ab8d2e7a32daaf2be4) - `2026-12-12T14:52:58Z` - Raki (@mdrakiburrahman) - PR: [fix: verify clustered Delta replacements before retrying](https://github.com/microsoft/dbt-fabricspark/pull/346)
- [fix: retry wrapped OneLake reads during initial analysis (#345)](https://github.com/microsoft/dbt-fabricspark/commit/ff7beaf81771b96c3e8dec44dfbbfcb2d4930aa5) - `2026-12-12T11:18:13Z` - Raki (@mdrakiburrahman) - PR: [fix: retry wrapped OneLake reads during initial analysis](https://github.com/microsoft/dbt-fabricspark/pull/345)

### microsoft/react-native-windows-samples (2 commit(s), signal 42)

Tags: `bot-only, dependency-noise, samples, security, watchlist`

- [📦 Bump the security-updates group across 2 directories with 1 update …](https://github.com/microsoft/react-native-windows-samples/commit/e997f46ad2db4852e9f990b77cd3fd0ed9158ad0) - `2026-12-12T14:28:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [📦 Bump the security-updates group across 2 directories with 1 update](https://github.com/microsoft/react-native-windows-samples/pull/1378)
- [📦 Bump the all-dependencies group across 3 directories with 3 updates…](https://github.com/microsoft/react-native-windows-samples/commit/7d331457e9ca0b92fd0a68936b2ef2f5034a985b) - `2026-12-12T14:28:16Z` - dependabot[bot] (@dependabot[bot]) - PR: [📦 Bump the all-dependencies group across 3 directories with 3 updates](https://github.com/microsoft/react-native-windows-samples/pull/1380)

### MicrosoftDocs/azure-compute-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-co…](https://github.com/MicrosoftDocs/azure-compute-docs/commit/8565ac161c0f20f3be3437b508b50907fefc3721) - `2026-12-12T07:04:32Z` - Learn Build Service GitHub App
- [Merge pull request #4490 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-compute-docs/commit/9f7ce98ff547eaeaa429cbe6c26b0bd364dec5bd) - `2026-12-12T07:03:26Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### microsoft/onnxruntime (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [[WebGPU] Return Status from BufferManager::Download instead of aborti…](https://github.com/microsoft/onnxruntime/commit/f7dc7e6c9ae7b2b6cf09ca933ef2a664eec94695) - `2026-12-12T05:57:58Z` - poojapatel45 (@poojapatel45) - PR: [[WebGPU] Return Status from BufferManager::Download instead of aborting on readback failure](https://github.com/microsoft/onnxruntime/pull/34546)
- [[CPU] Dispatch float SkipLayerNormalization to SIMD MlasLayerNormF32 …](https://github.com/microsoft/onnxruntime/commit/a8269ef9d311abcf98d4ab14ed20bd838f25ab1e) - `2026-12-12T05:45:34Z` - poojapatel45 (@poojapatel45) - PR: [[CPU] Dispatch float SkipLayerNormalization to SIMD MlasLayerNormF32](https://github.com/microsoft/onnxruntime/pull/34465)

### OfficeDev/Office-Add-in-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Convert run on doc open to unified manifest (#1528)](https://github.com/OfficeDev/Office-Add-in-samples/commit/49d41d71bd5d83da2117c48f7d19c95d6137b3ca) - `2026-12-13T00:58:23Z` - Rick Kirkham (@Rick-Kirkham) - PR: [Convert run on doc open to unified manifest](https://github.com/OfficeDev/Office-Add-in-samples/pull/1528)

### Azure/AI-Landing-Zones (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/a9d07dbfd6308f68296589b33e4fdd1b226a9427) - `2026-12-13T00:37:42Z` - github-actions[bot] (@github-actions[bot])

### microsoft/amplifier-module-hooks-streaming-ui (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Clean tool display fields without losing following lines (#38)](https://github.com/microsoft/amplifier-module-hooks-streaming-ui/commit/15fad13007604d7df80fee4a2c83ee79a4c214e5) - `2026-12-12T21:09:16Z` - Brian Krabach (@bkrabach) - PR: [Normalize external tool display fields independently](https://github.com/microsoft/amplifier-module-hooks-streaming-ui/pull/38)

### microsoft/simplechat (1 commit(s), signal 81)

Tags: `docs, human-authored, release`

- Release: [SimpleChat 1.0.187](https://github.com/microsoft/simplechat/releases/tag/v1.0.187) - `2026-12-12T20:53:51Z`
- [Merge pull request #2200 from microsoft/Staging](https://github.com/microsoft/simplechat/commit/1825592fae67545e0013eb202dae9d2b057d5555) - `2026-12-12T20:53:28Z` - Paul Lizer (@paullizer) - PR: [Staging to main for SimpleChat 1.0.187](https://github.com/microsoft/simplechat/pull/2200)

### microsoft/amplifier-module-provider-anthropic (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [feat: advertise fast/cheap model capabilities and remove purpose_reco…](https://github.com/microsoft/amplifier-module-provider-anthropic/commit/9a165b8a0743daf2896f9190b7faadb75cae919e) - `2026-12-12T18:18:36Z` - Brian Krabach (@bkrabach) - PR: [feat: advertise fast/cheap model capabilities and remove purpose_recommendations](https://github.com/microsoft/amplifier-module-provider-anthropic/pull/156)

### microsoft/amplifier-module-provider-openai (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [feat: advertise fast/cheap model capabilities and remove purpose_reco…](https://github.com/microsoft/amplifier-module-provider-openai/commit/430122024e2219b15c67fddc371a859b5759c8ee) - `2026-12-12T18:18:31Z` - Brian Krabach (@bkrabach) - PR: [feat: advertise fast/cheap model capabilities and remove purpose_recommendations](https://github.com/microsoft/amplifier-module-provider-openai/pull/168)

### OfficeDev/microsoft-teams-library-js (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Raise dev and build dependencies for 8 critical and 57 high Dependabo…](https://github.com/OfficeDev/microsoft-teams-library-js/commit/162e5492b56a45a665423e1c7aebd6cee03aa9a8) - `2026-12-12T16:05:31Z` - Patrick Latter (@palatter) - PR: [Raise dev and build dependencies for 8 critical and 57 high Dependabot alerts](https://github.com/OfficeDev/microsoft-teams-library-js/pull/3235)

### Azure/Azure-Landing-Zones (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [docs(bicep): note that deployment stacks support what-if (#4335)](https://github.com/Azure/Azure-Landing-Zones/commit/bfa9691d68249fd2b61a9d6a141cd0cdd405572d) - `2026-12-12T10:55:14Z` - Torrey Trahanovsky (@torreymicrosoft) - PR: [docs(bicep): note that deployment stacks support what-if](https://github.com/Azure/Azure-Landing-Zones/pull/4335)

### MicrosoftDocs/entra-docs (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [Merge pull request #15278 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/abc5c8960ade5b5e9957b6a23bc76806077bef71) - `2026-12-12T08:37:48Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### Azure-Samples/openai-secure-ui-js (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [build(deps): bump actions/setup-node (#26)](https://github.com/Azure-Samples/openai-secure-ui-js/commit/2edd521002e2cc8429782a7fee88e72fe004b767) - `2026-12-12T08:04:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump actions/setup-node from 7.1.0 to 7.2.0 in the github-actions group](https://github.com/Azure-Samples/openai-secure-ui-js/pull/26)

### Azure/ALZ-Bicep (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Preserve generated policy IDs through loop-local lint checks (#1187)](https://github.com/Azure/ALZ-Bicep/commit/10994076ccae9d720af893ebf1133ee457dabd57) - `2026-12-12T06:35:56Z` - Andy Jordan (@andyleejordan) - PR: [fix: preserve generated policy IDs through loop-local lint checks](https://github.com/Azure/ALZ-Bicep/pull/1187)

### Azure/azure-cli-extensions (1 commit(s), signal 126)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [azure-iot-ops 2.12.0](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-iot-ops-2.12.0) - `2026-12-12T05:53:38Z`
- [[Release] Update index.json for extension [azure-iot-ops-2.12.0] (#10…](https://github.com/Azure/azure-cli-extensions/commit/8bdcfb6053cbda36b0b0f18f9c50eafc4ffed6c0) - `2026-12-12T05:52:37Z` - Yue-Du (@Yue-Du) - PR: [[Release] Update index.json for extension [azure-iot-ops-2.12.0]](https://github.com/Azure/azure-cli-extensions/pull/10660)

### dotnet/efcore (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Don't apply a char type mapping to a string constant in string method…](https://github.com/dotnet/efcore/commit/c4c74fdb4139b288ee88546fe899b0c926d7162f) - `2026-12-12T05:45:57Z` - Manish Kumar (@Manish-1kumar) - PR: [Don't apply a char type mapping to a string constant in string methods](https://github.com/dotnet/efcore/pull/39981)

### dotnet/android-api-docs (1 commit(s), signal 101)

Tags: `docs, human-authored, security, watchlist`

- [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Se…](https://github.com/dotnet/android-api-docs/commit/f7dd16059f87136dcd106f4eec7892dc003a93f2) - `2026-12-12T05:30:49Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Repair Javadoc import leftovers (part 2 of 4: Android.Util to Java.Security namespace)](https://github.com/dotnet/android-api-docs/pull/2136)

</details>
