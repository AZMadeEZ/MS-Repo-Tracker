# Microsoft Ecosystem Daily Brief - 2026-12-05

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-05 21:21 UTC - Window: 25.8h from 2026-12-04 19:31 UTC to 2026-12-05 21:21 UTC.
> 62 repo(s) moved - 303 commit(s) - 8 release item(s) - 25 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 8 release item(s) were detected during the window.
- Security-related changes appeared in Azure/confidential-computing-cvm-guest-attestation.
- Start with human-authored changes in Azure/confidential-computing-cvm-guest-attestation, Azure/AI-Landing-Zones, Azure/azure-cli-extensions, microsoft/pylance-release.
- 72 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16816 |
| Repositories after filters | 2512 |
| `pushed_at` candidates | 125 |
| Enrichment candidates | 125 |
| Repositories with movement | 62 |
| Default-branch commits | 303 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 100 | security_fix | human | low | [Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/161b856e5df5b93f1cc2818327bd036ed7d4fa4c) | `2026-12-04T22:17:54Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 100 | release | human | low | [docs: publish capability-host naming and validated release guidance](https://github.com/Azure/AI-Landing-Zones/commit/e4abeaa569cf20993a89cd69b3d588e065089e15) | `2026-12-05T15:24:15Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | unknown | low | [arcappliance 1.9.0](https://github.com/Azure/azure-cli-extensions/releases/tag/arcappliance-1.9.0) | `2026-12-05T00:46:40Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | human | low | [ArcAppliance CLI 1.9.0 Release](https://github.com/Azure/azure-cli-extensions/pull/10640) | `2026-12-05T00:45:32Z` |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 100 | release | human | low | [docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344) | `2026-12-04T21:13:29Z` |
| [microsoft/XBOX-MonoGame-NetRumble](https://github.com/microsoft/XBOX-MonoGame-NetRumble) | 100 | release | human | low | [Remove the version from the README banner and add a release badge](https://github.com/microsoft/XBOX-MonoGame-NetRumble/pull/30) | `2026-12-04T21:06:30Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 100 | release | unknown | low | [@azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) | `2026-12-04T20:57:22Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) | `2026-12-04T20:49:26Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 100 | release | unknown | low | [com.azure+azure-core_1.62.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core_1.62.0) | `2026-12-04T20:47:05Z` |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 100 | release | human | low | [Add test fixtures for embedded Python in YAML](https://github.com/microsoft/pylance-release/pull/8342) | `2026-12-04T20:19:19Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 100 | release | human | low | [chore(pipeline): migrate release pipeline to azdo-pipelines template](https://github.com/Azure/LogicAppsUX/pull/9791) | `2026-12-04T19:58:26Z` |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 90 | release | unknown | low | [SimpleChat 1.0.0](https://github.com/microsoft/simplechat/releases/tag/V1.0.0) | `2026-12-04T21:17:28Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 90 | feature | human | low | [[instrumentation-azure-sdk] feat: add OpenTelemetry SDK 3 support](https://github.com/Azure/azure-sdk-for-js/pull/40577) | `2026-12-05T16:17:04Z` |
| [microsoft/voice-agent](https://github.com/microsoft/voice-agent) | 90 | feature | human | low | [Add Voice Agent prewarming and sharing samples](https://github.com/microsoft/voice-agent/pull/162) | `2026-12-05T05:50:42Z` |
| [microsoft/voice-agent](https://github.com/microsoft/voice-agent) | 90 | feature | human | low | [Redesign demo collection, remove Cost Lab from hub, and add Latest STT showcase](https://github.com/microsoft/voice-agent/pull/170) | `2026-12-05T05:19:02Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 66 | 25 | 82 | 4 | 1 | [Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/161b856e5df5b93f1cc2818327bd036ed7d4fa4c); [docs: publish capability-host naming and validated release guidance](https://github.com/Azure/AI-Landing-Zones/commit/e4abeaa569cf20993a89cd69b3d588e065089e15); [arcappliance 1.9.0](https://github.com/Azure/azure-cli-extensions/releases/tag/arcappliance-1.9.0) |
| Unmapped Activity | 60 | 25 | 75 | 4 | 0 | [docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344); [Remove the version from the README banner and add a release badge](https://github.com/microsoft/XBOX-MonoGame-NetRumble/pull/30); [Add test fixtures for embedded Python in YAML](https://github.com/microsoft/pylance-release/pull/8342) |
| .NET | 5 | 7 | 22 | 0 | 0 | [Enable ProjectData/.lscache on build for Roslyn](https://github.com/dotnet/roslyn/pull/86685); [Suppress diagnostic fixes when multiple members are selected](https://github.com/dotnet/roslyn/pull/86635); [Handle connection resets during JSON-RPC test teardown](https://github.com/dotnet/roslyn/pull/86682) |
| Identity | 5 | 1 | 5 | 0 | 0 | [Remove E5 license claims from developer tenant guidance](https://github.com/MicrosoftDocs/entra-docs/commit/93f08bc7419e5fc718a4897e13ed7d0251b1df72); [Clean up Global Secure Access file-level ownership metadata (#15170)](https://github.com/MicrosoftDocs/entra-docs/commit/f3618f18ef15433c6467c3e8cc03d05b57842ed3); [Merge pull request #15206 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/557a2fe0cb2b9deaf5b886c9d1c62e7c9b35e739) |
| Microsoft Graph | 4 | 4 | 10 | 0 | 0 | [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10123); [fix: Verify file paths on the plugin generation service](https://github.com/microsoft/kiota/pull/8680) |
| PowerShell | 3 | 1 | 3 | 0 | 0 | [Pdt eshoponwebdn11 move](https://github.com/MicrosoftLearning/mslearn-devops/pull/59) |
| Microsoft 365 | 2 | 2 | 5 | 0 | 0 | [Merging changes synced from https://github.com/MicrosoftDocs/m365copi…](https://github.com/MicrosoftDocs/m365copilot-docs/commit/a11b2301abf0184c18784140c75740af724a0f40); [Merge pull request #1873 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/m365copilot-docs/commit/1752162beb213511a341a11fc4c4be75a6a45ec8) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | [Security-related change: Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/161b856e5df5b93f1cc2818327bd036ed7d4fa4c) |
| 2 | [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | [Release activity: docs: publish capability-host naming and validated release guidance](https://github.com/Azure/AI-Landing-Zones/commit/e4abeaa569cf20993a89cd69b3d588e065089e15) |
| 3 | [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [Release activity: arcappliance 1.9.0](https://github.com/Azure/azure-cli-extensions/releases/tag/arcappliance-1.9.0) |
| 4 | [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | [Release activity: docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344) |
| 5 | [microsoft/XBOX-MonoGame-NetRumble](https://github.com/microsoft/XBOX-MonoGame-NetRumble) | [Release activity: Remove the version from the README banner and add a release badge](https://github.com/microsoft/XBOX-MonoGame-NetRumble/pull/30) |
| 6 | [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [Release activity: @azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) |
| 7 | [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [Release activity: com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) |
| 8 | [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | [Release activity: chore(pipeline): migrate release pipeline to azdo-pipelines template](https://github.com/Azure/LogicAppsUX/pull/9791) |

## Noise and Automation

- 72 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: MicrosoftLearning/EshopOnWebDN11, Azure/azure-sdk-for-java, Azure/azure-sdk, microsoftgraph/msgraph-sample-reactspa, Azure/azure-sdk-for-cpp.
- Noise mix: Docs: 49, Dependency: 14, CI/Infra: 5, Release: 2, SDK: 1, Automation: 1.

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
| Repos counted | 125 |
| Repos enriched | 62 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | docs, human-authored, release, release-language, watchlist |
| [MicrosoftLearning/EshopOnWebDN11](https://github.com/MicrosoftLearning/EshopOnWebDN11) | 122 | human-authored, security, training, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 120 | docs, human-authored, product:Azure SDK, release, watchlist |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 109 | docs, human-authored, release, release-language |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 101 | human-authored, samples, security, watchlist |
| [microsoft/aspire-samples](https://github.com/microsoft/aspire-samples) | 100 | docs, human-authored, product:Azure AI, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 99 | docs, human-authored, watchlist |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 93 | docs, human-authored, product:Azure SDK, release-language, watchlist |
| [MicrosoftDocs/data-api-builder-docs](https://github.com/MicrosoftDocs/data-api-builder-docs) | 90 | docs, human-authored, release-language, watchlist |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 88 | docs, human-authored, release-language, watchlist |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 87 | docs, human-authored, release-language, watchlist |
| [microsoft/XBOX-MonoGame-NetRumble](https://github.com/microsoft/XBOX-MonoGame-NetRumble) | 86 | human-authored, release-language, samples, watchlist |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 86 | docs, human-authored, watchlist |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 86 | docs, human-authored, release-language, watchlist |
| [MicrosoftDocs/SupportArticles-docs](https://github.com/MicrosoftDocs/SupportArticles-docs) | 85 | docs, human-authored, watchlist |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | orgs: Azure; keywords: release |
| [MicrosoftLearning/EshopOnWebDN11](https://github.com/MicrosoftLearning/EshopOnWebDN11) | 122 | orgs: MicrosoftLearning |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 120 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: sdk |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 101 | orgs: Azure |
| [microsoft/aspire-samples](https://github.com/microsoft/aspire-samples) | 100 | products: Azure AI; keywords: agent |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 99 | orgs: MicrosoftDocs |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 93 | products: Azure SDK; repos: Azure/azure-sdk-for-net; orgs: Azure; keywords: copilot, sdk |
| [MicrosoftDocs/data-api-builder-docs](https://github.com/MicrosoftDocs/data-api-builder-docs) | 90 | orgs: MicrosoftDocs |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 88 | orgs: Azure; keywords: release |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 87 | keywords: copilot, release |
| [microsoft/XBOX-MonoGame-NetRumble](https://github.com/microsoft/XBOX-MonoGame-NetRumble) | 86 | keywords: release |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 86 | orgs: MicrosoftDocs; keywords: entra |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 86 | orgs: Azure; keywords: release |
| [MicrosoftDocs/SupportArticles-docs](https://github.com/MicrosoftDocs/SupportArticles-docs) | 85 | orgs: MicrosoftDocs |
| [MicrosoftDocs/Xandr-docs](https://github.com/MicrosoftDocs/Xandr-docs) | 84 | orgs: MicrosoftDocs |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure-Samples/azure-ai-vision-sdk](https://github.com/Azure-Samples/azure-ai-vision-sdk) | [Azure AI Vision SDK 1.6.0 Release](https://github.com/Azure-Samples/azure-ai-vision-sdk/releases/tag/1.6.0) | `2026-12-05T01:51:57Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [arcappliance 1.9.0](https://github.com/Azure/azure-cli-extensions/releases/tag/arcappliance-1.9.0) | `2026-12-05T00:46:40Z` |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | [v1.13.15](https://github.com/microsoft/dbt-fabricspark/releases/tag/v1.13.15) | `2026-12-04T23:46:50Z` |
| [microsoft/jaz](https://github.com/microsoft/jaz) | [v1.0.7](https://github.com/microsoft/jaz/releases/tag/v1.0.7) | `2026-12-04T22:40:53Z` |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | [SimpleChat 1.0.0](https://github.com/microsoft/simplechat/releases/tag/V1.0.0) | `2026-12-04T21:17:28Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [@azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) | `2026-12-04T20:57:22Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) | `2026-12-04T20:49:26Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | [com.azure+azure-core_1.62.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core_1.62.0) | `2026-12-04T20:47:05Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 1 |
| category_changed | 0 |
| default_branch_changed | 1 |
| fork_changed | 0 |
| new_repos | 2 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 45 |
| samples | 13 |
| training | 4 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 20 |
| microsoft | 14 |
| Azure | 12 |
| dotnet | 7 |
| MicrosoftLearning | 4 |
| Azure-Samples | 2 |
| microsoftgraph | 2 |
| OfficeDev | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 126 | docs | 1 | 1 | `2026-12-05T00:45:32Z` |
| [MicrosoftLearning/EshopOnWebDN11](https://github.com/MicrosoftLearning/EshopOnWebDN11) | 122 | training | 22 | 0 | `2026-12-05T20:00:40Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 120 | docs | 5 | 1 | `2026-12-05T16:17:04Z` |
| [microsoft/simplechat](https://github.com/microsoft/simplechat) | 109 | docs | 19 | 1 | `2026-12-04T21:16:38Z` |
| [Azure/confidential-computing-cvm-guest-attestation](https://github.com/Azure/confidential-computing-cvm-guest-attestation) | 101 | samples | 1 | 0 | `2026-12-04T22:17:54Z` |
| [microsoft/aspire-samples](https://github.com/microsoft/aspire-samples) | 100 | docs | 30 | 0 | `2026-12-05T18:24:07Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 99 | docs | 24 | 0 | `2026-12-05T18:06:49Z` |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | 93 | docs | 8 | 0 | `2026-12-05T15:15:25Z` |
| [MicrosoftDocs/data-api-builder-docs](https://github.com/MicrosoftDocs/data-api-builder-docs) | 90 | docs | 5 | 0 | `2026-12-05T06:01:43Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 88 | docs | 3 | 0 | `2026-12-05T15:24:15Z` |
| [microsoft/pylance-release](https://github.com/microsoft/pylance-release) | 87 | docs | 2 | 0 | `2026-12-04T21:13:29Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 86 | docs | 11 | 0 | `2026-12-05T18:32:56Z` |
| [microsoft/XBOX-MonoGame-NetRumble](https://github.com/microsoft/XBOX-MonoGame-NetRumble) | 86 | samples | 1 | 0 | `2026-12-04T21:06:30Z` |
| [Azure/LogicAppsUX](https://github.com/Azure/LogicAppsUX) | 86 | docs | 1 | 0 | `2026-12-04T19:58:26Z` |
| [MicrosoftDocs/SupportArticles-docs](https://github.com/MicrosoftDocs/SupportArticles-docs) | 85 | docs | 10 | 0 | `2026-12-05T02:05:11Z` |
| [MicrosoftDocs/Xandr-docs](https://github.com/MicrosoftDocs/Xandr-docs) | 84 | docs | 9 | 0 | `2026-12-05T18:21:38Z` |
| [microsoft/voice-agent](https://github.com/microsoft/voice-agent) | 83 | docs | 8 | 0 | `2026-12-05T05:50:42Z` |
| [Azure/azure-sdk-for-java](https://github.com/Azure/azure-sdk-for-java) | 81 | docs | 6 | 2 | `2026-12-05T15:48:44Z` |
| [Azure/azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) | 81 | docs | 6 | 0 | `2026-12-05T15:08:09Z` |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 81 | docs | 6 | 0 | `2026-12-05T01:10:08Z` |

## Repository Details

### microsoft/aspire-samples (30 commit(s), signal 100)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [vite-react-fastapi: team task board with OpenAPI/Scalar, domain telem…](https://github.com/microsoft/aspire-samples/commit/fb65f124f72dea3108712d1fcb8007f968b7e2c8) - `2026-12-05T18:24:07Z` - David Pine (@IEvangelist) - PR: [vite-react-fastapi: team task board with OpenAPI/Scalar, domain telemetry, browser OTel, and dashboard commands](https://github.com/microsoft/aspire-samples/pull/2272)
- [spring-petclinic: front-desk visit booking with Scalar, Java agent te…](https://github.com/microsoft/aspire-samples/commit/808449d65af5c795236c3b734dfb50a54213af46) - `2026-12-05T18:23:59Z` - David Pine (@IEvangelist) - PR: [spring-petclinic: front-desk visit booking with Scalar, Java agent telemetry, and browser-to-Postgres traces](https://github.com/microsoft/aspire-samples/pull/2269)
- [rag-document-qa-svelte: handbook Q&A with GenAI telemetry, browser tr…](https://github.com/microsoft/aspire-samples/commit/524b7f11c0a5d51460c1be42866e07b15d8ab447) - `2026-12-05T18:23:46Z` - David Pine (@IEvangelist) - PR: [rag-document-qa-svelte: handbook Q&A with GenAI telemetry, browser tracing, and Scalar](https://github.com/microsoft/aspire-samples/pull/2268)
- [python-fastapi-postgres: Contoso Customers CRM API with psycopg trace…](https://github.com/microsoft/aspire-samples/commit/4346906a467b1eae945b9614c17dafaa0ec556f7) - `2026-12-05T18:23:34Z` - David Pine (@IEvangelist) - PR: [python-fastapi-postgres: Contoso Customers CRM API with psycopg traces, domain metrics, Scalar, and dashboard commands](https://github.com/microsoft/aspire-samples/pull/2267)
- [orleans-voting: Grain Tickets box office with cross-silo grain tracin…](https://github.com/microsoft/aspire-samples/commit/42d9f32b1747ccd9b6e5f81f910fcdfe35d8d50a) - `2026-12-05T18:23:20Z` - David Pine (@IEvangelist) - PR: [orleans-voting: Grain Tickets box office with cross-silo grain tracing, contention metrics, and Scalar](https://github.com/microsoft/aspire-samples/pull/2265)

### MicrosoftDocs/fabric-docs (24 commit(s), signal 99)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3575 from MicrosoftDocs/main639320907897606277syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/d389ce9cd96f72006bc3b024240535b6cd7d2d7d) - `2026-12-05T18:06:49Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3575)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/6af16536f6e907856d6cf81f8d4f4855ffad3d4a) - `2026-12-05T18:06:27Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3575)
- [Merge pull request #17717 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/b047765274ca8408ead7212dd40cbb62b6abb830) - `2026-12-05T18:02:27Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3575)
- [Merge pull request #17715 from goupadhy/patch-2](https://github.com/MicrosoftDocs/fabric-docs/commit/db40e5ab732c0d59612f7aa7a1f852f1cab9a253) - `2026-12-05T14:19:09Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3575)
- [Fix formatting in US Government Community Cloud document](https://github.com/MicrosoftDocs/fabric-docs/commit/bacd95a2bda54e8eb3c06f5bbe08fcf23a15269d) - `2026-12-05T14:15:07Z` - Goutham Upadhyaya (@goupadhy) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3575)

### MicrosoftLearning/EshopOnWebDN11 (22 commit(s), signal 122)

Tags: `human-authored, security, training, watchlist`

- [Merge pull request #8 from MicrosoftLearning/dependabot/nuget/Ardalis…](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/a69b35274d423e3be5ba5bbe7c3a618ec6f7e8b9) - `2026-12-05T20:00:40Z` - Peter De Tender (@petender) - PR: [Bump Ardalis.Specification.EntityFrameworkCore from 9.3.1 to 10.0.0](https://github.com/MicrosoftLearning/EshopOnWebDN11/pull/8)
- [Merge pull request #10 from MicrosoftLearning/dependabot/nuget/coverl…](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/1e9cf51b30db91b2cfc003dff90df16356d66417) - `2026-12-05T20:00:17Z` - Peter De Tender (@petender) - PR: [Bump coverlet.collector from 6.0.2 to 10.1.1](https://github.com/MicrosoftLearning/EshopOnWebDN11/pull/10)
- [Merge pull request #9 from MicrosoftLearning/dependabot/nuget/Azure.E…](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/048cbcf0b3a29c02ab3ba5c46c45147343f16e7b) - `2026-12-05T19:59:59Z` - Peter De Tender (@petender) - PR: [Bump Azure.Extensions.AspNetCore.Configuration.Secrets from 1.4.0 to 1.5.2](https://github.com/MicrosoftLearning/EshopOnWebDN11/pull/9)
- [Merge branch 'main' into dependabot/nuget/Ardalis.Specification.Entit…](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/a64b66fbbabdba986694f81e0c6c10d3d14d70f3) - `2026-12-05T19:59:13Z` - Peter De Tender (@petender) - PR: [Bump Ardalis.Specification.EntityFrameworkCore from 9.3.1 to 10.0.0](https://github.com/MicrosoftLearning/EshopOnWebDN11/pull/8)
- [Merge pull request #7 from MicrosoftLearning/dependabot/nuget/Ardalis…](https://github.com/MicrosoftLearning/EshopOnWebDN11/commit/39d726ba5955b169bfd7bc89cc29628c1920e40c) - `2026-12-05T19:58:39Z` - Peter De Tender (@petender) - PR: [Bump Ardalis.Specification from 9.3.1 to 10.0.0](https://github.com/MicrosoftLearning/EshopOnWebDN11/pull/7)

### microsoft/simplechat (19 commit(s), signal 109)

Tags: `docs, human-authored, release, release-language`

- Release: [SimpleChat 1.0.0](https://github.com/microsoft/simplechat/releases/tag/V1.0.0) - `2026-12-04T21:17:28Z`
- [Merge pull request #2055 from microsoft/Staging](https://github.com/microsoft/simplechat/commit/908ebad494fdb9a1320d50da294f6c206c6d7426) - `2026-12-04T21:16:38Z` - Paul Lizer (@paullizer) - PR: [Simple Chat 1.0.0](https://github.com/microsoft/simplechat/pull/2055)
- [Merge pull request #2056 from microsoft/Development](https://github.com/microsoft/simplechat/commit/dea32c0a35f744f3413a2cf18500094e032c5b1b) - `2026-12-04T21:16:17Z` - Paul Lizer (@paullizer) - PR: [Development to Staging for Simple Chat 1.0.0](https://github.com/microsoft/simplechat/pull/2056)
- [Merge main into Development so Staging and main line up for 1.0.0](https://github.com/microsoft/simplechat/commit/c753b612baec9f7b0dbbb253ef1fa841ff8bd879) - `2026-12-04T21:13:41Z` - Paul Lizer (@paullizer) - PR: [Development to Staging for Simple Chat 1.0.0](https://github.com/microsoft/simplechat/pull/2056)
- [Merge pull request #2054 from microsoft/Development](https://github.com/microsoft/simplechat/commit/926b3ac7642d7029a72dbaee75972c5be1a055b5) - `2026-12-04T21:11:15Z` - Paul Lizer (@paullizer) - PR: [Development -  1.0.0](https://github.com/microsoft/simplechat/pull/2054)
- [Merge pull request #2053 from paullizer/claude/simplechat-version-1-0-0](https://github.com/microsoft/simplechat/commit/64ead1c9ce19d86c1654a534f5637460e9ace618) - `2026-12-04T21:10:11Z` - Paul Lizer (@paullizer) - PR: [Move SimpleChat to version 1.0.0](https://github.com/microsoft/simplechat/pull/2053)

### MicrosoftDocs/entra-docs (11 commit(s), signal 86)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15206 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/557a2fe0cb2b9deaf5b886c9d1c62e7c9b35e739) - `2026-12-05T18:32:56Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #15204 from rogulati/docs/remove-developer-tenant-…](https://github.com/MicrosoftDocs/entra-docs/commit/80f7a76219cbbb1aa502cc6137ddd6951b68dbc2) - `2026-12-05T14:47:28Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Remove E5 license claims from developer tenant guidance](https://github.com/MicrosoftDocs/entra-docs/commit/93f08bc7419e5fc718a4897e13ed7d0251b1df72) - `2026-12-05T14:36:11Z` - Rohit Gulati (@rogulati)
- [Merge pull request #15202 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/6ae042bc8564fbde81f976507610e45d040e1760) - `2026-12-05T08:33:23Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Clean up Global Secure Access file-level ownership metadata (#15170)](https://github.com/MicrosoftDocs/entra-docs/commit/f3618f18ef15433c6467c3e8cc03d05b57842ed3) - `2026-12-05T03:22:23Z` - Celeste de Guzman (@CelesteDG)

### dotnet/efcore (10 commit(s), signal 50)

Tags: `docs, human-authored`

- [Quote JSON property names in json_each and json_set paths on SQLite (…](https://github.com/dotnet/efcore/commit/79e7f0124719ce4b90a24476aeb53b01c652e637) - `2026-12-05T02:54:30Z` - İlker amca (@ilkertskn) - PR: [Quote JSON property names in json_each and json_set paths on SQLite](https://github.com/dotnet/efcore/pull/39853)
- [Fix SQLite IndexOf StringComparison overload matching (#39755)](https://github.com/dotnet/efcore/commit/c48b2c7f42c54d73380648ce96cdf5e5010f1fa0) - `2026-12-05T01:19:29Z` - Harsh Varudkar (@harshvarudkar) - PR: [Fix SQLite IndexOf StringComparison overload matching](https://github.com/dotnet/efcore/pull/39755)
- [Skip null-collection validation for null complex collection elements …](https://github.com/dotnet/efcore/commit/71f085c41ef7da1fac02fc9a4418a99baf83520d) - `2026-12-05T00:55:22Z` - Bart Koelman (@bkoelman) - PR: [Skip null-collection validation for null complex collection elements](https://github.com/dotnet/efcore/pull/39886)
- [Don't rewrite `Any`/`All` to `Contains` when the item references the …](https://github.com/dotnet/efcore/commit/7a29bc4ee8ad6971921f317153fa43fbab55c07e) - `2026-12-05T00:54:01Z` - Bart Koelman (@bkoelman) - PR: [Don't rewrite `Any`/`All` to `Contains` when the item references the lambda parameter](https://github.com/dotnet/efcore/pull/39847)
- [Don't report stale changes for statements that return rows in Microso…](https://github.com/dotnet/efcore/commit/124b12f08827a4fedf2703cc18be6a3d235448fd) - `2026-12-05T00:22:16Z` - İlker amca (@ilkertskn) - PR: [Don't report stale changes for statements that return rows in Microsoft.Data.Sqlite](https://github.com/dotnet/efcore/pull/39850)

### MicrosoftDocs/SupportArticles-docs (10 commit(s), signal 85)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/6f8d5c5e96d25b7322d3778398aaeb31b9add275) - `2026-12-05T02:05:11Z` - Learn Build Service GitHub App
- [Merge pull request #13029 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/e1545782365338e996c1369cf1cf8779ab255aa5) - `2026-12-05T02:03:11Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Document HTTP requirement for Windows Update endpoints (0x80072F8F) (…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/18cebe95d7289f939f9e6e8cc4a7ba9e6b97a314) - `2026-12-05T00:17:41Z` - Scott Roberts (Azure) (@ScottAzure)
- [AB#13441 - Retire migrated production troubleshooting articles (#12922)](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/139d089f914197e9ddb93068d717feb6616242eb) - `2026-12-04T22:45:46Z` - Sloan Haywood (@haywoodsloan)
- [Merging changes synced from https://github.com/MicrosoftDocs/SupportA…](https://github.com/MicrosoftDocs/SupportArticles-docs/commit/b5693b3cd13885207b9b88223bd6e324a43be114) - `2026-12-04T22:05:51Z` - Learn Build Service GitHub App

### MicrosoftDocs/Xandr-docs (9 commit(s), signal 84)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/e045b7b633ef13e02cd62d22aa36c1c1ffbf1c64) - `2026-12-05T18:21:38Z` - Learn Build Service GitHub App
- [Merge pull request #1561 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/0d284d2d186e5ab8195876496c27c6b8319a218e) - `2026-12-05T18:21:12Z` - Rick Garitta (@rgaritta)
- [New page for delivery destination service (#1560)](https://github.com/MicrosoftDocs/Xandr-docs/commit/6e6b9d0e964d12eacdfdef33dc3edba42c2d2e5f) - `2026-12-05T18:18:01Z` - Rick Garitta (@rgaritta)
- [Merging changes synced from https://github.com/MicrosoftDocs/xandr-do…](https://github.com/MicrosoftDocs/Xandr-docs/commit/d0942e26e1f2470d40710ef4b3d0a1717fa08c60) - `2026-12-04T22:59:36Z` - Learn Build Service GitHub App
- [Merge pull request #1559 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/Xandr-docs/commit/c9d818ba840b6c5599eb8f9d1b81739d5894a970) - `2026-12-04T22:59:10Z` - Rick Garitta (@rgaritta)

### dotnet/docs (9 commit(s), signal 49)

Tags: `docs, human-authored`

- [Provide practical COM class example with properties, methods, events,…](https://github.com/dotnet/docs/commit/657306b1f59a35e9bcf1d7905bd9ee02174075b6) - `2026-12-04T20:40:54Z` - Manish Kumar (@Manish-1kumar) - PR: [Provide practical COM class example with properties, methods, events, and DispId (Fixes #41390, #37861)](https://github.com/dotnet/docs/pull/56690)
- [Restructure programming concepts overview with core paradigms and adv…](https://github.com/dotnet/docs/commit/4f20fa84364164e776ecd940e1dd916881dbaec3) - `2026-12-04T20:12:20Z` - Manish Kumar (@Manish-1kumar) - PR: [Restructure programming concepts overview with core paradigms and advanced topics (Fixes #38651)](https://github.com/dotnet/docs/pull/56688)
- [Document invariant validity positions and remediation for CS1961 (Fix…](https://github.com/dotnet/docs/commit/ea031f2fb26f67afe4ad10c64636c4534c392714) - `2026-12-04T20:10:10Z` - Manish Kumar (@Manish-1kumar) - PR: [Document invariant validity positions and remediation for CS1961 (Fixes #32014)](https://github.com/dotnet/docs/pull/56685)
- [Add InternalsVisibleToAttribute and compilation attributes to global …](https://github.com/dotnet/docs/commit/6462a82d6f4da885360a3d2c0b18ce12ea2feb87) - `2026-12-04T20:08:55Z` - Manish Kumar (@Manish-1kumar) - PR: [Add InternalsVisibleToAttribute and compilation attributes to global attributes reference (Fixes #42831)](https://github.com/dotnet/docs/pull/56644)
- [docs: fix spelling of parameter in il2111.md (#56850)](https://github.com/dotnet/docs/commit/65a5bb5dda68446a2575ffec63264c11c74c0d9d) - `2026-12-04T20:04:13Z` - Subham Kumar Keshari (@kumar246subham-afk) - PR: [docs: fix spelling of parameter in il2111.md](https://github.com/dotnet/docs/pull/56850)

### Azure/azure-sdk-for-net (8 commit(s), signal 93)

Tags: `docs, human-authored, product:Azure SDK, release-language, watchlist`

- [Honor -TargetBranch in Detect-Api-Changes (#65376)](https://github.com/Azure/azure-sdk-for-net/commit/d13e863e302419c5906d33f9d80d9abeba5c68b4) - `2026-12-05T15:15:25Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk-for-net/pull/65376)
- [Honor -WhatIf in Add-IssueComment and Add-IssueLabels (#65377)](https://github.com/Azure/azure-sdk-for-net/commit/9bcb636fc5a6c6aa0035191db14d542825f9ecc7) - `2026-12-05T15:13:19Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk-for-net/pull/65377)
- [Use platform PATH separator in Get-CommonInstallDirectory (#65375)](https://github.com/Azure/azure-sdk-for-net/commit/b8323eee7d465b32965f1edd1fee74360c7097df) - `2026-12-05T15:09:20Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk-for-net/pull/65375)
- [Make the CI analysis test fake honor the check-run filter (#65367)](https://github.com/Azure/azure-sdk-for-net/commit/11d99156352edc21959e930b793e4ff5680c7407) - `2026-12-04T20:47:16Z` - m-nash (@m-nash) - PR: [Make the CI analysis test fake honor the check-run filter](https://github.com/Azure/azure-sdk-for-net/pull/65367)
- [Cancel superseded pr-re-review runs and retry the Copilot CLI version…](https://github.com/Azure/azure-sdk-for-net/commit/fca6bf38653b754d27e70a619c0cb4a19ce30a0a) - `2026-12-04T20:43:31Z` - m-nash (@m-nash) - PR: [Cancel superseded pr-re-review runs and retry the Copilot CLI version probe](https://github.com/Azure/azure-sdk-for-net/pull/65355)

### microsoft/voice-agent (8 commit(s), signal 83)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Add Voice Agent prewarming and sharing samples with Hosted echo (#162)](https://github.com/microsoft/voice-agent/commit/b4a6bc6479993db2ba44e61e263d2546b488210a) - `2026-12-05T05:50:42Z` - knit (@knitvoger) - PR: [Add Voice Agent prewarming and sharing samples](https://github.com/microsoft/voice-agent/pull/162)
- [Bump fast-xml-parser from 5.12.0 to 5.12.1 in /samples/gpt_live/js (#…](https://github.com/microsoft/voice-agent/commit/304bf762f3d263e73a5907caa25b66e3d0112548) - `2026-12-05T05:49:35Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump fast-xml-parser from 5.12.0 to 5.12.1 in /samples/gpt_live/js](https://github.com/microsoft/voice-agent/pull/165)
- [Restore Cost Lab top nav link, remove duplicate STT links, and bust C…](https://github.com/microsoft/voice-agent/commit/104ccff68ddacd07dc8a9cacc3bfdbf8d4e04126) - `2026-12-05T05:26:25Z` - szhaomsft (@szhaomsft) - PR: [Restore Cost Lab top nav link, remove duplicate STT links, and bust CSS cache](https://github.com/microsoft/voice-agent/pull/171)
- [Redesign demo collection, remove Cost Lab from hub, and add Latest ST…](https://github.com/microsoft/voice-agent/commit/8986bd0566116b22287e786f6859522c39bb4a16) - `2026-12-05T05:19:02Z` - szhaomsft (@szhaomsft) - PR: [Redesign demo collection, remove Cost Lab from hub, and add Latest STT showcase](https://github.com/microsoft/voice-agent/pull/170)
- [Place Cost Lab first in the GitHub Pages demo collection (#169)](https://github.com/microsoft/voice-agent/commit/738afd4d82fe3007965e8281e7d0e3b09c059e08) - `2026-12-05T04:10:47Z` - szhaomsft (@szhaomsft) - PR: [Place Cost Lab first in the GitHub Pages demo collection](https://github.com/microsoft/voice-agent/pull/169)

### Azure/azure-sdk-for-java (6 commit(s), signal 81)

Tags: `bot-only, docs, product:Azure SDK, release, release-language, watchlist`

- Release: [com.azure+azure-core-serializer-json-jackson_1.7.1](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core-serializer-json-jackson_1.7.1) - `2026-12-04T20:49:26Z`
- Release: [com.azure+azure-core_1.62.0](https://github.com/Azure/azure-sdk-for-java/releases/tag/com.azure%2Bazure-core_1.62.0) - `2026-12-04T20:47:05Z`
- [[skip ci] [Automation] Generate SDK based on TypeSpec 0.49.3 (#51505)](https://github.com/Azure/azure-sdk-for-java/commit/de595025f9e50025192f4f06154f4216454363e2) - `2026-12-05T15:48:44Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] [Automation] Generate SDK based on TypeSpec 0.49.3](https://github.com/Azure/azure-sdk-for-java/pull/51505)
- [Honor -WhatIf in Add-IssueComment and Add-IssueLabels (#51527)](https://github.com/Azure/azure-sdk-for-java/commit/4006a8eb3b61be95737a95af8f899368488324fa) - `2026-12-05T15:07:23Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk-for-java/pull/51527)
- [Honor -TargetBranch in Detect-Api-Changes (#51526)](https://github.com/Azure/azure-sdk-for-java/commit/d10124d81d6fe8c92509f5031967eb43cceb42f6) - `2026-12-05T15:06:22Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk-for-java/pull/51526)
- [Use platform PATH separator in Get-CommonInstallDirectory (#51525)](https://github.com/Azure/azure-sdk-for-java/commit/c44aa7d8657d06846f280ccb9e56fc8a05be3702) - `2026-12-05T15:02:19Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk-for-java/pull/51525)
- [Increment package versions for core releases (#51515)](https://github.com/Azure/azure-sdk-for-java/commit/f61cfa3a714e6f61efb4640a0f6d93b4d2c7dbc5) - `2026-12-04T23:04:59Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [[skip ci] Increment versions for core releases](https://github.com/Azure/azure-sdk-for-java/pull/51515)

### Azure/azure-sdk-for-rust (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Sync eng/common directory with azure-sdk-tools for PR 17580 (#5725)](https://github.com/Azure/azure-sdk-for-rust/commit/e17d8e66cd5928021115a2efd8aac4da3e50bfff) - `2026-12-05T15:08:09Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk-for-rust/pull/5725)
- [Sync eng/common directory with azure-sdk-tools for PR 17574 (#5724)](https://github.com/Azure/azure-sdk-for-rust/commit/9ef2026075fccb282cac874c77162309e5ea6be6) - `2026-12-05T15:04:16Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk-for-rust/pull/5724)
- [Sync eng/common directory with azure-sdk-tools for PR 17573 (#5723)](https://github.com/Azure/azure-sdk-for-rust/commit/d96a482644c933185e1cd7074ce6792dda9c7db0) - `2026-12-05T15:03:12Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk-for-rust/pull/5723)
- [[Cosmos] Fixes in-memory emulator binary negotiation for feature-qual…](https://github.com/Azure/azure-sdk-for-rust/commit/1dbbc6d1ea3cbddb9cfaeea3fc2d97f28ba1fcf6) - `2026-12-04T20:49:49Z` - Kushagra Thapar (@kushagraThapar) - PR: [[Cosmos] Fixes in-memory emulator binary negotiation for feature-qualified format tokens](https://github.com/Azure/azure-sdk-for-rust/pull/5717)
- [Update query routing spec (#5713)](https://github.com/Azure/azure-sdk-for-rust/commit/d330357359b5560d46bb0675fef75c0476832324) - `2026-12-04T20:23:48Z` - Fabian Meiswinkel (@FabianMeiswinkel) - PR: [Update query routing spec](https://github.com/Azure/azure-sdk-for-rust/pull/5713)

### Azure/azure-sdk (6 commit(s), signal 41)

Tags: `bot-only, docs, product:Azure SDK, release-language, watchlist`

- [Honor -TargetBranch in Detect-Api-Changes (#10474)](https://github.com/Azure/azure-sdk/commit/ca9d980190cd6f9ac0c631315460e22b2a36eb9d) - `2026-12-05T15:00:51Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk/pull/10474)
- [Honor -WhatIf in Add-IssueComment and Add-IssueLabels (#10475)](https://github.com/Azure/azure-sdk/commit/b685165e97411511fe46e0327e61ac2a83a58694) - `2026-12-05T15:00:20Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk/pull/10475)
- [Use platform PATH separator in Get-CommonInstallDirectory (#10473)](https://github.com/Azure/azure-sdk/commit/a6564915f9877bcf7d84edd11303a31f122ba814) - `2026-12-05T14:57:30Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk/pull/10473)
- [cpp release notes for the 2026-12 release (#10471)](https://github.com/Azure/azure-sdk/commit/75be8843287ceba59c5b5d10a4c1721e45ced675) - `2026-12-04T20:22:47Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [cpp release notes for the 2026-12 release](https://github.com/Azure/azure-sdk/pull/10471)
- [Update package index with latest published versions (#10456)](https://github.com/Azure/azure-sdk/commit/2f109cd72cd0a464ccda65ba1c3a380ea9494846) - `2026-12-04T19:40:00Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Update package index with latest published versions](https://github.com/Azure/azure-sdk/pull/10456)

### dotnet/roslyn (6 commit(s), signal 81)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Enable ProjectData/.lscache on build for Roslyn (#86685)](https://github.com/dotnet/roslyn/commit/b1af1b7ed8a906bfeb989d4e35eebd438ed196e1) - `2026-12-05T01:10:08Z` - Jason Malinowski (@jasonmalinowski) - PR: [Enable ProjectData/.lscache on build for Roslyn](https://github.com/dotnet/roslyn/pull/86685)
- [Handle connection resets during JSON-RPC test teardown (#86682)](https://github.com/dotnet/roslyn/commit/cdce3a66ee96d5cc8f4740456a64f569861aa415) - `2026-12-04T22:54:48Z` - David Barbet (@dibarbet) - PR: [Handle connection resets during JSON-RPC test teardown](https://github.com/dotnet/roslyn/pull/86682)
- [Mark the ProjectData tasks as requiring the .NET runtime](https://github.com/dotnet/roslyn/commit/83f1d0f67723c299764b1429584e6273ea571b78) - `2026-12-04T21:58:29Z` - Jason Malinowski (@jasonmalinowski) - PR: [Enable ProjectData/.lscache on build for Roslyn](https://github.com/dotnet/roslyn/pull/86685)
- [Suppress diagnostic fixes when multiple members are selected (#86635)](https://github.com/dotnet/roslyn/commit/d783cb8d7a4dfbbb7577c97e20b2f29b660e3ff2) - `2026-12-04T21:48:33Z` - David Barbet (@dibarbet) - PR: [Suppress diagnostic fixes when multiple members are selected](https://github.com/dotnet/roslyn/pull/86635)
- [Don't generate lscache files for packaging projects](https://github.com/dotnet/roslyn/commit/84b072a38984e0c7fd40b4e3f86205895c89e319) - `2026-12-04T21:42:05Z` - Jason Malinowski (@jasonmalinowski) - PR: [Enable ProjectData/.lscache on build for Roslyn](https://github.com/dotnet/roslyn/pull/86685)

### Azure/azure-sdk-for-js (5 commit(s), signal 120)

Tags: `docs, human-authored, product:Azure SDK, release, watchlist`

- Release: [@azure/ai-voicelive_1.1.1](https://github.com/Azure/azure-sdk-for-js/releases/tag/%40azure/ai-voicelive_1.1.1) - `2026-12-04T20:57:22Z`
- [[instrumentation-azure-sdk] feat: add OpenTelemetry SDK 3 support (#4…](https://github.com/Azure/azure-sdk-for-js/commit/cb864c108558fa85d65856dd44007031ee8903bf) - `2026-12-05T16:17:04Z` - Alberto De Agostini (@albertodeago) - PR: [[instrumentation-azure-sdk] feat: add OpenTelemetry SDK 3 support](https://github.com/Azure/azure-sdk-for-js/pull/40577)
- [Sync eng/common directory with azure-sdk-tools for PR 17580 (#41031)](https://github.com/Azure/azure-sdk-for-js/commit/62688b4a45a3bf5dc046996812839b9b33974d2f) - `2026-12-05T15:07:43Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk-for-js/pull/41031)
- [Sync eng/common directory with azure-sdk-tools for PR 17574 (#41030)](https://github.com/Azure/azure-sdk-for-js/commit/dc27fb9ad743a69c1f558ae2c891354d291a6a48) - `2026-12-05T15:07:01Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk-for-js/pull/41030)
- [Sync eng/common directory with azure-sdk-tools for PR 17573 (#41029)](https://github.com/Azure/azure-sdk-for-js/commit/46126d5467c36a45a51764e0e4e3f00be68f4f6d) - `2026-12-05T15:02:42Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk-for-js/pull/41029)
- [[EngSys] surface test failures in public pipeline checks (#40776)](https://github.com/Azure/azure-sdk-for-js/commit/b321c5fdc2e4c8a0dd06fb91c60ced82918c9995) - `2026-12-04T19:34:22Z` - Jeremy Meng (@jeremymeng) - PR: [[EngSys] surface test failures in public pipeline checks](https://github.com/Azure/azure-sdk-for-js/pull/40776)

### MicrosoftDocs/data-api-builder-docs (5 commit(s), signal 90)

Tags: `docs, human-authored, release-language, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/data-api…](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/528cb5267449e3cee9fa90c55a85e2bc7a10fdcf) - `2026-12-05T06:01:43Z` - Learn Build Service GitHub App
- [Merge pull request #546 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/c712a03587e710e5bb22233ad847c12f8f42cfb2) - `2026-12-05T06:01:22Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [20261204 updated for version 2.1 series (#545)](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/61d11b4c20f195fb5e89fff8322af1d702cc2c69) - `2026-12-05T00:53:39Z` - mhyon (@mhyon)
- [Merge pull request #544 from mhyon/20261204-update-xml-data-type-support](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/f380be217745c43882fa5c072dd0dcd1a319e87b) - `2026-12-05T00:06:03Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [20261204 updated for xml and json support](https://github.com/MicrosoftDocs/data-api-builder-docs/commit/36f2bc9b175f7584c1f4a8622ea5f56432c4877c) - `2026-12-04T23:04:08Z` - Matt Hyon

### MicrosoftLearning/mslearn-ai-multi-agents (5 commit(s), signal 80)

Tags: `human-authored, product:Azure AI, product:PowerShell, training, watchlist`

- [Added the explicit local startup command.](https://github.com/MicrosoftLearning/mslearn-ai-multi-agents/commit/83414f508438720c74a20c751ace7b8d82e4236b) - `2026-12-05T01:48:15Z` - Peter De Tender (@petender)
- [Update lab instructions to require PowerShell 7 or later and adjust f…](https://github.com/MicrosoftLearning/mslearn-ai-multi-agents/commit/d0a28a463f269e30bd8f096b8bdf684735dc24cb) - `2026-12-05T01:17:38Z` - Peter De Tender (@petender)
- [adding instructions to install PowerShell 7, since some steps fail wi…](https://github.com/MicrosoftLearning/mslearn-ai-multi-agents/commit/b97174a4b31143292eaf9811788a8303fa38d3cb) - `2026-12-05T01:14:41Z` - Peter De Tender (@petender)
- [Merge branch 'main' of https://github.com/MicrosoftLearning/mslearn-a…](https://github.com/MicrosoftLearning/mslearn-ai-multi-agents/commit/343576f6d94788a0750257c817c5da763aba1a65) - `2026-12-05T01:08:07Z` - Peter De Tender (@petender)
- [fixing lab06 - add az container registry + MCP container authenticati…](https://github.com/MicrosoftLearning/mslearn-ai-multi-agents/commit/a3c13e14db2e6f9efca966f9c4cad58449ed06c2) - `2026-12-05T01:08:01Z` - Peter De Tender (@petender)

### MicrosoftDocs/powerapps-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/powerapp…](https://github.com/MicrosoftDocs/powerapps-docs/commit/7d93a97f47b9d9ed1e06fdb66df1b197cf938d5d) - `2026-12-05T01:07:41Z` - Learn Build Service GitHub App
- [Merge pull request #12960 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/powerapps-docs/commit/b3a261e09ba17ddec825d69fea814af9f9cc9312) - `2026-12-05T01:04:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Elaborate on best practices for async use of contexts (#10423)](https://github.com/MicrosoftDocs/powerapps-docs/commit/861febb895b9b8639dbaea564c0dbb06a4db3a7b) - `2026-12-05T00:24:52Z` - Tah Wei Hoon (@tahoon-ms)
- [Fix System Settings link in Set up timeline control (#12959)](https://github.com/MicrosoftDocs/powerapps-docs/commit/54f9b4a2ef723c1a24c04c9e75eccf98e91e936f) - `2026-12-04T23:16:48Z` - lalexms (@lalexms)
- [Removing unnecessary HTML line breaks (#12958)](https://github.com/MicrosoftDocs/powerapps-docs/commit/0b8b2519820992f3a2637cb9d5de1d5b7c3ce521) - `2026-12-04T21:20:28Z` - Matt Peart (@Mattp123)

### MicrosoftDocs/azure-dev-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-de…](https://github.com/MicrosoftDocs/azure-dev-docs/commit/6e93d4475acbd5d6632eede55025cc6b523decdd) - `2026-12-05T00:04:36Z` - Learn Build Service GitHub App
- [Merge pull request #10072 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-dev-docs/commit/b3b125e15dcb19d643d4b2407b67fb6266d51f7d) - `2026-12-05T00:03:48Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Refresh language developer centers (#10071)](https://github.com/MicrosoftDocs/azure-dev-docs/commit/119159f0f201cae0de6be61ac1c7201b8c9cedb9) - `2026-12-04T23:26:26Z` - Lori Fraleigh (@lfraleigh)
- [Update Azure developer and passwordless overviews (#10070)](https://github.com/MicrosoftDocs/azure-dev-docs/commit/5bdb81563905f4275289992b0049f2da31b7dfe6) - `2026-12-04T22:02:17Z` - Lori Fraleigh (@lfraleigh)
- [Update what's new for September through November 2026 (#10069)](https://github.com/MicrosoftDocs/azure-dev-docs/commit/d579d3d7e109efddfdf590c6e160b83422310a97) - `2026-12-04T21:47:03Z` - Lori Fraleigh (@lfraleigh)

### MicrosoftDocs/azure-monitor-docs (5 commit(s), signal 80)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #5894 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/50aafc9e3f6623f5c166072391037ac099aced1d) - `2026-12-04T23:14:03Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [BULK fix validation issues (#5890)](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/6a2008c88f24e06136f164e5834139f0d1c0796c) - `2026-12-04T21:25:39Z` - Theano Petersen (@v-thepet)
- [Merge pull request #5889 from kayodeprinceMS/docs-editor/trace-derive…](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/5c004926ed3a64c26cfea54f51ce49349bcea9a3) - `2026-12-04T20:05:17Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [Learn Editor: Update trace-derived-metrics.md](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/b626d7849ba6c4c6b834d85a51115be4847aa59e) - `2026-12-04T19:53:12Z` - kayodeprinceMS (@kayodeprinceMS)
- [Learn Editor: Update trace-derived-metrics.md](https://github.com/MicrosoftDocs/azure-monitor-docs/commit/d2ab648d10bac032ff903b5f1ad9c73c18a24099) - `2026-12-04T19:53:02Z` - kayodeprinceMS (@kayodeprinceMS)

### microsoftgraph/msgraph-sample-reactspa (4 commit(s), signal 19)

Tags: `bot-only, dependency-noise, product:Azure SDK, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #414 from microsoftgraph/dependabot/npm_and_yarn/g…](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/d832a6a93e9618fb2a73bbbd056a97b365adefa6) - `2026-12-05T18:16:19Z` - github-actions[bot] (@github-actions[bot]) - PR: [build(deps): bump @azure/msal-react from 2.0.22 to 2.1.0 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/414)
- [build(deps): bump @azure/msal-react in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/4ceb5988bfcb646b2eddf5de5cb6d8b0dd871c2f) - `2026-12-05T18:14:58Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump @azure/msal-react from 2.0.22 to 2.1.0 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/414)
- [Merge pull request #412 from microsoftgraph/dependabot/npm_and_yarn/g…](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/0cefd7361fda43481ca0ff1bf87a7c7e22ee8c60) - `2026-12-05T18:13:46Z` - github-actions[bot] (@github-actions[bot]) - PR: [build(deps-dev): bump @microsoft/microsoft-graph-types from 2.40.0 to 2.43.1 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/412)
- [build(deps-dev): bump @microsoft/microsoft-graph-types](https://github.com/microsoftgraph/msgraph-sample-reactspa/commit/6529b8d406956efd3034e253feb906c5d41e2080) - `2026-12-05T18:12:21Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps-dev): bump @microsoft/microsoft-graph-types from 2.40.0 to 2.43.1 in /graph-tutorial](https://github.com/microsoftgraph/msgraph-sample-reactspa/pull/412)

### Azure/azure-sdk-for-cpp (4 commit(s), signal 39)

Tags: `bot-only, docs, product:Azure SDK, release-language, watchlist`

- [Honor -TargetBranch in Detect-Api-Changes (#7594)](https://github.com/Azure/azure-sdk-for-cpp/commit/33d074c385d3aa2a7cdba09eeac5c95620e7090a) - `2026-12-05T16:15:03Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk-for-cpp/pull/7594)
- [Honor -WhatIf in Add-IssueComment and Add-IssueLabels (#7595)](https://github.com/Azure/azure-sdk-for-cpp/commit/397031c6114aa6bd31ac8c4bbed35879134c5dd9) - `2026-12-05T15:47:39Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk-for-cpp/pull/7595)
- [Use platform PATH separator in Get-CommonInstallDirectory (#7593)](https://github.com/Azure/azure-sdk-for-cpp/commit/fcf2073084ee3a50076a6780985a92ed945e0e00) - `2026-12-05T15:39:46Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk-for-cpp/pull/7593)
- [Increment package version after release of azure-core (#7592)](https://github.com/Azure/azure-sdk-for-cpp/commit/95d9a7e19833c979a85ab5361d35ea12bde7de40) - `2026-12-04T19:58:05Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Increment version for core releases](https://github.com/Azure/azure-sdk-for-cpp/pull/7592)

### Azure/azure-sdk-for-python (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Honor -WhatIf in Add-IssueComment and Add-IssueLabels (#50273)](https://github.com/Azure/azure-sdk-for-python/commit/ab34e7186e5edc656fd48f60f1685fa9d861eb26) - `2026-12-05T15:25:39Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk-for-python/pull/50273)
- [Honor -TargetBranch in Detect-Api-Changes (#50272)](https://github.com/Azure/azure-sdk-for-python/commit/b3f1c582dc41034c404bfedda8f2e40a2ba472bc) - `2026-12-05T15:25:32Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk-for-python/pull/50272)
- [Use platform PATH separator in Get-CommonInstallDirectory (#50271)](https://github.com/Azure/azure-sdk-for-python/commit/342fcddd5b20f9ded699492bb5047c68b07d5824) - `2026-12-05T15:25:27Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk-for-python/pull/50271)
- [[Storage] Add additional options to Blob perf tests (#50269)](https://github.com/Azure/azure-sdk-for-python/commit/aef8c53336d428a6b9c688996f3177854c88b5c0) - `2026-12-05T00:26:17Z` - Jacob Lauzon (@jalauzon-msft) - PR: [[Storage] Add additional options to Blob perf tests](https://github.com/Azure/azure-sdk-for-python/pull/50269)

### Azure/azure-sdk-for-go (4 commit(s), signal 79)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Honor -WhatIf in Add-IssueComment and Add-IssueLabels (#28187)](https://github.com/Azure/azure-sdk-for-go/commit/9002405f09c1b7733a028b7a181c6f71b8335502) - `2026-12-05T15:06:43Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17580](https://github.com/Azure/azure-sdk-for-go/pull/28187)
- [Honor -TargetBranch in Detect-Api-Changes (#28186)](https://github.com/Azure/azure-sdk-for-go/commit/d13d51148275858aabed01d12bdb06a8e2ab51f8) - `2026-12-05T15:06:02Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17574](https://github.com/Azure/azure-sdk-for-go/pull/28186)
- [Use platform PATH separator in Get-CommonInstallDirectory (#28185)](https://github.com/Azure/azure-sdk-for-go/commit/735b05a72e4a679270ee7b26dbe632ee0d06193f) - `2026-12-05T15:01:49Z` - azure-sdk-automation[bot] (@azure-sdk-automation[bot]) - PR: [Sync eng/common directory with azure-sdk-tools for PR 17573](https://github.com/Azure/azure-sdk-for-go/pull/28185)
- [[azcertificates] Remove NewPlatformManaged constructor (#28001)](https://github.com/Azure/azure-sdk-for-go/commit/c43593ef5ab1b710ba7f30ecdf1f635df1d7475b) - `2026-12-05T00:08:39Z` - ROHIT SINGHAL (@rohitsinghal4u) - PR: [[azcertificates] Remove NewPlatformManaged constructor](https://github.com/Azure/azure-sdk-for-go/pull/28001)

### dotnet/android-api-docs (4 commit(s), signal 44)

Tags: `docs, human-authored`

- [Link Java member references in package, camera, location and Java doc…](https://github.com/dotnet/android-api-docs/commit/6ee94ea879a2cc4d8e0ba38a78aee6354c837951) - `2026-12-05T08:25:58Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Link Java member references in package, camera, location and Java docs (java-member-crefs group 8)](https://github.com/dotnet/android-api-docs/pull/2096)
- [Link Java member references in Accounts, Animation, Content and relat…](https://github.com/dotnet/android-api-docs/commit/4e3fbe2dfb301ceb3285384c341fedec64567820) - `2026-12-05T07:56:14Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Link Java member references in Accounts, Animation, Content and related docs (java-member-crefs group 4)](https://github.com/dotnet/android-api-docs/pull/2095)
- [Link Java member references in Provider and group 1 docs (java-member…](https://github.com/dotnet/android-api-docs/commit/4fcaf92a4f609a92163591f0ddc1fc6b74e21336) - `2026-12-05T05:25:18Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Link Java member references in Provider and group 1 docs (java-member-crefs group 1)](https://github.com/dotnet/android-api-docs/pull/2094)
- [Skip java-member-crefs self-links (#2093)](https://github.com/dotnet/android-api-docs/commit/d480a407aee3e9ffbea905f8648434aaffef138b) - `2026-12-04T22:16:21Z` - Jonathan Peppers (@jonathanpeppers) - PR: [Skip java-member-crefs self-links](https://github.com/dotnet/android-api-docs/pull/2093)

### microsoft/BuildXL (4 commit(s), signal 44)

Tags: `human-authored, samples`

- [Merged PR 982078: Stop building the DebugNet10 qualifier in CI](https://github.com/microsoft/BuildXL/commit/c6d66b272447487be43d2cddcb284eeee81bc864) - `2026-12-05T00:46:12Z` - Michael Pysson (@mpysson)
- [Merged PR 982043: Add YAML entry point for RunCheckInTests PR validat…](https://github.com/microsoft/BuildXL/commit/9a46e22c000f43c789e092eef67cfb61ace909ac) - `2026-12-04T23:14:23Z` - Michael Pysson (@mpysson)
- [Merged PR 975845: Reduce FileAccessManifest preparation, construction…](https://github.com/microsoft/BuildXL/commit/9d335167cde0f829a77624fe62288b27d9152e8d) - `2026-12-04T22:31:33Z` - Michael Schlitt (@mwschlitt)
- [Merged PR 970627: Fix worker shutdown crash after orchestrator termin…](https://github.com/microsoft/BuildXL/commit/bc4dfab7630d5e881f17535d0b48e66484898407) - `2026-12-04T19:39:06Z` - Viv Siless (@vsiless)

### MicrosoftDocs/sql-docs (4 commit(s), signal 79)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/sql-docs…](https://github.com/MicrosoftDocs/sql-docs/commit/c6a82573179a10f44587761968c99458f029eb0b) - `2026-12-04T23:37:17Z` - Learn Build Service GitHub App
- [Merge pull request #38921 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/sql-docs/commit/7eff5037b43cafbcbf7570aaeb4d3187402d3778) - `2026-12-04T23:35:06Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Merge pull request #38917 from dlevy-msft-sql/dlevy-msft-sql-include-…](https://github.com/MicrosoftDocs/sql-docs/commit/f5bfb4bf859596611c82b03538907399557c1631) - `2026-12-04T19:38:29Z` - prmerger-automator[bot] (@prmerger-automator[bot])
- [docs: add LocalDB and Azure SQL Database container to create-database…](https://github.com/MicrosoftDocs/sql-docs/commit/69ad5d392e04ac97db07fcd8392e7d131d1fd138) - `2026-12-04T19:31:46Z` - David Levy (@dlevy-msft-sql)

### MicrosoftLearning/mslearn-devops (3 commit(s), signal 78)

Tags: `human-authored, product:PowerShell, training, watchlist`

- [Merge pull request #59 from MicrosoftLearning/pdt-eshoponwebdn11-move](https://github.com/MicrosoftLearning/mslearn-devops/commit/1a256ce2f315f72ca9c9dcd77fbfa03656cd526e) - `2026-12-05T17:28:09Z` - Peter De Tender (@petender) - PR: [Pdt eshoponwebdn11 move](https://github.com/MicrosoftLearning/mslearn-devops/pull/59)
- [update references to new EShopOnWebDN11 repo](https://github.com/MicrosoftLearning/mslearn-devops/commit/e5b9abc738822e888f560593fea2966f1aa90135) - `2026-12-05T17:26:30Z` - Peter De Tender (@petender) - PR: [Pdt eshoponwebdn11 move](https://github.com/MicrosoftLearning/mslearn-devops/pull/59)
- [move EShopOnWebDN11 to its own repo for AZ-401 course labs](https://github.com/MicrosoftLearning/mslearn-devops/commit/8ecb4bdd2f9042676c42397c003988e664d71752) - `2026-12-05T17:26:01Z` - Peter De Tender (@petender) - PR: [Pdt eshoponwebdn11 move](https://github.com/MicrosoftLearning/mslearn-devops/pull/59)

### Azure/AI-Landing-Zones (3 commit(s), signal 88)

Tags: `docs, human-authored, release-language, watchlist`

- [docs: publish capability-host naming and validated release guidance](https://github.com/Azure/AI-Landing-Zones/commit/e4abeaa569cf20993a89cd69b3d588e065089e15) - `2026-12-05T15:24:15Z` - Paulo Lacerda (@placerda)
- [docs: refresh engineering workflow guide (#187)](https://github.com/Azure/AI-Landing-Zones/commit/e40ec2c9074a987c41841eb2ef8b0b7f54e7684d) - `2026-12-05T14:10:24Z` - Paulo Lacerda (@placerda) - PR: [docs: refresh engineering workflow guide](https://github.com/Azure/AI-Landing-Zones/pull/187)
- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/2c8791345b2fb6971071b77c503631a1ddde0bd5) - `2026-12-05T01:05:05Z` - github-actions[bot] (@github-actions[bot])

### MicrosoftDocs/azure-docs-sdk-node (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/8d41003ce705efab59a2cac329b2eca6fef3ca1f) - `2026-12-05T01:28:42Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/b6e4a6fce3221b2932e987133a2dfd5a248c49a9) - `2026-12-04T23:04:22Z` - azure-sdk (@azure-sdk)
- [Update docs metadata](https://github.com/MicrosoftDocs/azure-docs-sdk-node/commit/d8118b0a6c9cf1a95fa98ff897b2fc9e9a21f8ef) - `2026-12-04T21:08:19Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/power-automate-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/power-au…](https://github.com/MicrosoftDocs/power-automate-docs/commit/17eab14651233678a0e3a64776640844b99dd250) - `2026-12-05T01:03:07Z` - Learn Build Service GitHub App
- [Merge pull request #3977 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/power-automate-docs/commit/64232bf7513900e9a3ef7d8093fc100076d86865) - `2026-12-05T01:02:13Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [November freshness - Power Automate non-desktop flows: 11 article upd…](https://github.com/MicrosoftDocs/power-automate-docs/commit/ec0cc65998a60ee7ee6967d8dcced4d20ba3af8c) - `2026-12-04T21:17:46Z` - Cyril Anderson (@cyrilanderson)

### microsoftgraph/microsoft-graph-docs-contrib (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Microsoft Graph, watchlist`

- [Merge pull request #10123 from microsoftgraph/main639320284538128256s…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/2ceb6e0e4c8a6d3ecf430b4eb3db582287d43638) - `2026-12-05T00:48:06Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10123)
- [Merging changes synced from https://github.com/microsoftgraph/microso…](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/5f01a81952f95360413a18276e365d2baf959695) - `2026-12-05T00:47:28Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10123)
- [Merge pull request #30060 from microsoftgraph/main](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/commit/d0b169d46aa7377b70af319ae8e1aec39c9b20c1) - `2026-12-05T00:40:42Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/microsoftgraph/microsoft-graph-docs-contrib/pull/10123)

### MicrosoftDocs/learn (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/learn-pr…](https://github.com/MicrosoftDocs/learn/commit/793b27312eaa468e88dcfa94182d1233a7d1cf77) - `2026-12-04T23:18:09Z` - Learn Build Service GitHub App
- [Merge pull request #57048 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/learn/commit/45d64b6eb3572fe7ab698965bbc3a29fe8ccf66d) - `2026-12-04T23:09:29Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Update metadata dates and improve documentation clarity for Azure SQL…](https://github.com/MicrosoftDocs/learn/commit/966933672ed92392c7ddfdef8fbdeffd5bd858d6) - `2026-12-04T21:36:10Z` - JulianePadrao (@JulianePadrao)

### OfficeDev/Office-Add-in-samples (3 commit(s), signal 43)

Tags: `human-authored, samples`

- [[PowerPoint] Move and update sample (#1639)](https://github.com/OfficeDev/Office-Add-in-samples/commit/213fba1124f261959c58a8ac09c5f027ce3a748a) - `2026-12-04T23:14:03Z` - Sam Ramon (@samantharamon) - PR: [[PowerPoint] Move and update sample](https://github.com/OfficeDev/Office-Add-in-samples/pull/1639)
- [[Excel] Update sales tracker sample to React and Fluent UI (#1640)](https://github.com/OfficeDev/Office-Add-in-samples/commit/49c628679bf8ae2321f70d636f935e88ca2c339c) - `2026-12-04T20:12:39Z` - Sam Ramon (@samantharamon) - PR: [[Excel] Update sales tracker sample to React and Fluent UI](https://github.com/OfficeDev/Office-Add-in-samples/pull/1640)
- [[All hosts] Refresh NAA sample dependencies and manifest configuratio…](https://github.com/OfficeDev/Office-Add-in-samples/commit/703f86e1b361f4add4492aec15e31d5d35bce827) - `2026-12-04T20:03:35Z` - Sam Ramon (@samantharamon) - PR: [[All hosts] Refresh NAA sample dependencies and manifest configurations](https://github.com/OfficeDev/Office-Add-in-samples/pull/1638)

### MicrosoftDocs/quantum-docs (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/quantum-…](https://github.com/MicrosoftDocs/quantum-docs/commit/b4278ae0883e00beba099db89d085eb64a758253) - `2026-12-04T21:02:26Z` - Learn Build Service GitHub App
- [Merge pull request #1731 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/quantum-docs/commit/853e8d62645800807d25f892fc18cb9c03e27e3d) - `2026-12-04T21:01:59Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Fixed typo note (#1729)](https://github.com/MicrosoftDocs/quantum-docs/commit/8d69128a305136bb9a6e80535f858e8613673c47) - `2026-12-04T20:55:45Z` - Jeremy (@jlehnersd)

### microsoft/AZD-for-beginners (3 commit(s), signal 53)

Tags: `human-authored, release-language, samples`

- [Merge pull request #170 from hyoshioka0128/patch-55](https://github.com/microsoft/AZD-for-beginners/commit/1c48fae97fa410782ae39ec76c297b095dc44861) - `2026-12-04T19:53:34Z` - Lee Stott (@leestott) - PR: [Translate course title to Japanese](https://github.com/microsoft/AZD-for-beginners/pull/170)
- [Merge pull request #169 from hyoshioka0128/patch-54](https://github.com/microsoft/AZD-for-beginners/commit/a827d66beb41075658ffd8429730f0bcbd9f1a99) - `2026-12-04T19:53:24Z` - Lee Stott (@leestott) - PR: [Update changelog for AZD beginner version](https://github.com/microsoft/AZD-for-beginners/pull/169)
- [Merge pull request #168 from hyoshioka0128/patch-53](https://github.com/microsoft/AZD-for-beginners/commit/1c33a68d0398859ffb5463d7eb8697463dc5c287) - `2026-12-04T19:53:14Z` - Lee Stott (@leestott) - PR: [Update Japanese translation for installation instructions](https://github.com/microsoft/AZD-for-beginners/pull/168)

### microsoft/kiota-java (2 commit(s), signal 27)

Tags: `bot-only, dependency-noise, docs, product:Azure SDK, product:Microsoft Graph, release-language, watchlist`

- [Merge pull request #2274 from microsoft/dependabot/gradle/gradle-wrap…](https://github.com/microsoft/kiota-java/commit/5ee9ff3c5b59d0a442cd7544199bd0ecefcc0e81) - `2026-12-05T11:14:48Z` - release-please-token-provider[bot] (@release-please-token-provider[bot]) - PR: [chore(deps): bump gradle-wrapper from 9.9.2 to 9.9.3](https://github.com/microsoft/kiota-java/pull/2274)
- [chore(deps): bump gradle-wrapper from 9.9.2 to 9.9.3](https://github.com/microsoft/kiota-java/commit/e1d5649d4e4a9187c2585d0e977c4524566f8df7) - `2026-12-04T22:32:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps): bump gradle-wrapper from 9.9.2 to 9.9.3](https://github.com/microsoft/kiota-java/pull/2274)

### microsoft/uefi-fdo-sample (2 commit(s), signal 77)

Tags: `human-authored, samples, watchlist`

- [Merge pull request #30 from microsoft/Notice_update](https://github.com/microsoft/uefi-fdo-sample/commit/a2365d8e0a879414e7401704510ac04a79d06676) - `2026-12-05T04:47:22Z` - JasonHung-USA (@JasonHung-USA) - PR: [Updated NOTICE.txt](https://github.com/microsoft/uefi-fdo-sample/pull/30)
- [Merge pull request #28 from microsoft/copilot/generate-buddy-notice](https://github.com/microsoft/uefi-fdo-sample/commit/c88ffa2e4c5c7b5118ff34129e9287d96adc6c4e) - `2026-12-05T04:44:54Z` - JasonHung-USA (@JasonHung-USA) - PR: [Copilot/generate buddy notice](https://github.com/microsoft/uefi-fdo-sample/pull/28)

### MicrosoftDocs/azure-docs-sdk-python (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/8aadd5fa76787122605924c9ace35ab611cd0670) - `2026-12-05T03:52:15Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-python/commit/d9ccac88b2eaad18fcb24768881aefc68deb0ecf) - `2026-12-04T23:06:01Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-dotnet (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/f3fbaa9b3114f47daa25e1655c0857c14b182e7b) - `2026-12-05T02:14:22Z` - docsreference@microsoft.com
- [Update docs CI configuration](https://github.com/MicrosoftDocs/azure-docs-sdk-dotnet/commit/c72ba35c92f9b12a9790ac2bbd2080c8b3744b11) - `2026-12-04T23:48:09Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs-sdk-cpp (2 commit(s), signal 77)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [CI Update](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/1ced43880f416a032fea3c5de7e836637598c74c) - `2026-12-04T23:24:18Z` - docsreference@microsoft.com
- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-cpp/commit/da562ecc6577514c8cbf472144f72371b0881fdb) - `2026-12-04T23:19:33Z` - azure-sdk (@azure-sdk)

### MicrosoftDocs/azure-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/ffc3ba27ddb255a4b2c829bf3ab0790bf168dfa7) - `2026-12-04T23:11:07Z` - Learn Build Service GitHub App
- [Merge pull request #323462 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/136c2ec577692bec12f82672a7ea285e4b35a0b0) - `2026-12-04T23:07:29Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])

### MicrosoftDocs/Advertising (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/Advertis…](https://github.com/MicrosoftDocs/Advertising/commit/dedde39c6dc5338f283971ac495fc399576ebc7c) - `2026-12-04T21:57:50Z` - Learn Build Service GitHub App
- [Add new partners (#839)](https://github.com/MicrosoftDocs/Advertising/commit/b8c65e7532357e31d1b4974f9842c336fc47d305) - `2026-12-04T21:56:59Z` - Rick Garitta (@rgaritta)

### MicrosoftDocs/m365copilot-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/m365copi…](https://github.com/MicrosoftDocs/m365copilot-docs/commit/a11b2301abf0184c18784140c75740af724a0f40) - `2026-12-04T21:38:35Z` - Learn Build Service GitHub App
- [Merge pull request #1873 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/m365copilot-docs/commit/1752162beb213511a341a11fc4c4be75a6a45ec8) - `2026-12-04T21:38:10Z` - Jason Johnston (@jasonjoh)

### microsoft/pylance-release (2 commit(s), signal 87)

Tags: `docs, human-authored, release-language, watchlist`

- [docs: correct editable-install, narrowing, and Copilot tool guidance …](https://github.com/microsoft/pylance-release/commit/69448a185904da79be88fbed8e2128f1c551a867) - `2026-12-04T21:13:29Z` - Heejae Chang (@heejaechang) - PR: [docs: correct editable-install, narrowing, and Copilot tool guidance for Pylance 2026.4.102](https://github.com/microsoft/pylance-release/pull/8344)
- [Add test fixtures for embedded Python in YAML (#8342)](https://github.com/microsoft/pylance-release/commit/2ea0cb5d27cf4de0543f058f69870f854475c00c) - `2026-12-04T20:19:19Z` - Bill Schnurr (@bschnurr) - PR: [Add test fixtures for embedded Python in YAML](https://github.com/microsoft/pylance-release/pull/8342)

### dotnet/docs-maui (1 commit(s), signal 51)

Tags: `docs, human-authored, release-language`

- [Fix .NET 11 iOS and Mac Catalyst minimum versions in supported platfo…](https://github.com/dotnet/docs-maui/commit/0440b378b60581fb1a89ba6fc3cbd0a469169793) - `2026-12-05T19:45:00Z` - Ahmed Mohamed (@AhmedMohamedGaber) - PR: [Supported platforms (.NET 11): fix iOS and Mac Catalyst minimum versions](https://github.com/dotnet/docs-maui/pull/3666)

### MicrosoftLearning/mslearn-ai-information-extraction (1 commit(s), signal 76)

Tags: `human-authored, training, watchlist`

- [Merge pull request #51 from v-vfarias/main](https://github.com/MicrosoftLearning/mslearn-ai-information-extraction/commit/d112e6f5ada4a49a86214c2e502985f8285f9fa2) - `2026-12-05T10:03:26Z` - Graeme Malcolm (@GraemeMalcolm) - PR: [Update content understanding exercise instructions and JSON schema](https://github.com/MicrosoftLearning/mslearn-ai-information-extraction/pull/51)

### Azure-Samples/openai-secure-ui-js (1 commit(s), signal 16)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [build(deps): bump the github-actions group with 2 updates (#25)](https://github.com/Azure-Samples/openai-secure-ui-js/commit/d7e452411f498c6fb73dfb30c7736f7379a800d8) - `2026-12-05T08:02:05Z` - dependabot[bot] (@dependabot[bot]) - PR: [build(deps): bump the github-actions group with 2 updates](https://github.com/Azure-Samples/openai-secure-ui-js/pull/25)

### dotnet/ef6 (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Fix database name collision in data annotation test (#2418)](https://github.com/dotnet/ef6/commit/0074b5d6e63db6b6ec78d791222dc27c7a3d4e4f) - `2026-12-05T07:16:08Z` - Andriy Svyryd (@AndriySvyryd) - PR: [Fix database name collision in data annotation test](https://github.com/dotnet/ef6/pull/2418)

### Azure/azure-cli-extensions (1 commit(s), signal 126)

Tags: `docs, human-authored, release, release-language, watchlist`

- Release: [arcappliance 1.9.0](https://github.com/Azure/azure-cli-extensions/releases/tag/arcappliance-1.9.0) - `2026-12-05T00:46:40Z`
- [ArcAppliance CLI 1.9.0 Release (#10640)](https://github.com/Azure/azure-cli-extensions/commit/8ba0e751f200cc7db5022f1898bf3f9399030649) - `2026-12-05T00:45:32Z` - Saisankar Gochhayat (@saisankargochhayat) - PR: [ArcAppliance CLI 1.9.0 Release](https://github.com/Azure/azure-cli-extensions/pull/10640)

### MicrosoftDocs/azure-docs-sdk-java (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Update docs CI configuration Build: https://dev.azure.com/azure-sdk/i…](https://github.com/MicrosoftDocs/azure-docs-sdk-java/commit/4caa5435101cf42cf3b580d31114aef84f039e14) - `2026-12-04T23:39:18Z` - azure-sdk (@azure-sdk)

### microsoft/fabric-user-data-functions-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #120 from danfiedler-msft/danfiedler/pin-actions](https://github.com/microsoft/fabric-user-data-functions-samples/commit/e86b9c3f6ce06eeb76f2a6193335b2ba2b4c23c7) - `2026-12-04T23:35:18Z` - Vairavan (@vasivara-MSFT) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/microsoft/fabric-user-data-functions-samples/pull/120)

### microsoft/kiota (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, product:Microsoft Graph, watchlist`

- [fix: Verify file paths on the plugin generation service (#8680)](https://github.com/microsoft/kiota/commit/1f7e2670bf433f613a6bd02d665f79f751a6357c) - `2026-12-04T22:49:07Z` - Adrian (@adrian05-ms) - PR: [fix: Verify file paths on the plugin generation service](https://github.com/microsoft/kiota/pull/8680)

### Azure/confidential-computing-cvm-guest-attestation (1 commit(s), signal 101)

Tags: `human-authored, samples, security, watchlist`

- [Sync SecretsProvisioningLibrary from ADO PR branch 'refs/heads/master…](https://github.com/Azure/confidential-computing-cvm-guest-attestation/commit/161b856e5df5b93f1cc2818327bd036ed7d4fa4c) - `2026-12-04T22:17:54Z` - CVMPS Pipeline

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

### Azure/LogicAppsUX (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [chore(pipeline): migrate release pipeline to azdo-pipelines template …](https://github.com/Azure/LogicAppsUX/commit/a2290335dafbaffa38834648d1f002fbe0920d69) - `2026-12-04T19:58:26Z` - Brian Lam (@lambrianmsft) - PR: [chore(pipeline): migrate release pipeline to azdo-pipelines template](https://github.com/Azure/LogicAppsUX/pull/9791)

### Azure-Samples/explore-iot-operations (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Pin GitHub Actions to full-length commit SHAs (#214)](https://github.com/Azure-Samples/explore-iot-operations/commit/75b23d7eadc6cbf65127129aee432c69e06cc9ba) - `2026-12-04T19:39:32Z` - Dan Fiedler (@danfiedler-msft) - PR: [Pin GitHub Actions to full-length commit SHAs](https://github.com/Azure-Samples/explore-iot-operations/pull/214)

### dotnet/docs-desktop (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [replace ops build status check (#2314)](https://github.com/dotnet/docs-desktop/commit/542aa2c79729faee79374896d9caaf7bd1201f4e) - `2026-12-04T19:34:48Z` - Genevieve Warren (@gewarren) - PR: [Replace OPS build status check action with workflow](https://github.com/dotnet/docs-desktop/pull/2314)

</details>
