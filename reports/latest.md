# Microsoft Ecosystem Daily Brief - 2026-12-14

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-14 04:27 UTC - Window: 25.2h from 2026-12-13 03:17 UTC to 2026-12-14 04:27 UTC.
> 24 repo(s) moved - 68 commit(s) - 2 release item(s) - 13 high-signal repo(s).

## Plain-English Summary

- Azure, .NET led the visible product-area activity in this window.
- 2 release item(s) were detected during the window.
- Security-related changes appeared in microsoft/MCP-Server-and-PostgreSQL-Sample-Retail.
- Start with human-authored changes in Azure/homebrew-azd, microsoft/MCP-Server-and-PostgreSQL-Sample-Retail, Azure/azure-sdk-for-js, dotnet/roslyn.
- 14 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16785 |
| Repositories after filters | 2461 |
| `pushed_at` candidates | 60 |
| Enrichment candidates | 60 |
| Repositories with movement | 24 |
| Default-branch commits | 68 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 100 | release | human | low | [Update for azd release 1.40.2-daily.7177162](https://github.com/Azure/homebrew-azd/commit/fb368990841b7afa9140b34c6ec25913bfdda1ae) | `2026-12-14T03:30:23Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 100 | release | unknown | low | [azure-sphere 1.0.5](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-sphere-1.0.5) | `2026-12-13T22:59:08Z` |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 100 | release | unknown | low | [v5.1.0](https://github.com/dotnet/roslynator/releases/tag/v5.1.0) | `2026-12-13T17:55:17Z` |
| [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | 93 | security_fix | human | low | [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47) | `2026-12-13T03:32:58Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 90 | feature | human | low | [[mgmt] add ignoreQueryParameter for deviceregistry testing files](https://github.com/Azure/azure-sdk-for-js/pull/41016) | `2026-12-14T02:00:17Z` |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 90 | feature | human | low | [Add regression tests for Razor script and style end tags that share a body line](https://github.com/dotnet/roslyn/pull/86428) | `2026-12-14T00:32:53Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 90 | bug_fix | human | low | [fix(projects): detect locally resolved BYO AKS hosting from compiled template](https://github.com/Azure/azure-dev/pull/11048) | `2026-12-14T02:33:22Z` |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 90 | bug_fix | human | low | [Fix RCS1169 and RCS1213 reporting on InlineArray instance fields](https://github.com/dotnet/roslynator/pull/1870) | `2026-12-13T17:50:12Z` |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 90 | bug_fix | human | low | [Fix RCS1141 firing on unnamed extension block parameters](https://github.com/dotnet/roslynator/pull/1868) | `2026-12-13T17:49:28Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 90 | bug_fix | human | low | [fix(finops-hub): Fail hub initialization when a command fails and retry open data loads](https://github.com/microsoft/finops-toolkit/pull/2481) | `2026-12-13T07:55:08Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 90 | bug_fix | human | low | [fix(finops-hub): Stop joining open data to every price row in the price transform](https://github.com/microsoft/finops-toolkit/pull/2478) | `2026-12-13T07:54:44Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 90 | sample_update | human | low | [refactor(extensions): migrate to shared Foundry telemetry](https://github.com/Azure/azure-dev/pull/11163) | `2026-12-14T03:54:38Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 90 | sample_update | human | low | [feat(telemetry): validate direct shared Foundry event forwarding](https://github.com/Azure/azure-dev/pull/11144) | `2026-12-14T01:32:33Z` |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 90 | docs_update | human | low | [Keep the contents of multiline Razor attribute values](https://github.com/dotnet/roslyn/pull/86309) | `2026-12-14T00:30:14Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 90 | docs_update | human | low | [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3604) | `2026-12-13T23:10:32Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Azure | 9 | 9 | 16 | 1 | 0 | [Update for azd release 1.40.2-daily.7177162](https://github.com/Azure/homebrew-azd/commit/fb368990841b7afa9140b34c6ec25913bfdda1ae); [azure-sphere 1.0.5](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-sphere-1.0.5); [[mgmt] add ignoreQueryParameter for deviceregistry testing files](https://github.com/Azure/azure-sdk-for-js/pull/41016) |
| .NET | 8 | 7 | 20 | 1 | 0 | [v5.1.0](https://github.com/dotnet/roslynator/releases/tag/v5.1.0); [Add regression tests for Razor script and style end tags that share a body line](https://github.com/dotnet/roslyn/pull/86428); [Fix RCS1169 and RCS1213 reporting on InlineArray instance fields](https://github.com/dotnet/roslynator/pull/1870) |
| Unmapped Activity | 8 | 7 | 13 | 0 | 2 | [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47); [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3604); [Migrate documentation site to Astro](https://github.com/microsoft/enterprise-copilot-solutions/pull/2) |
| PowerShell | 2 | 1 | 2 | 0 | 0 | [fix(finops-hub): Fail hub initialization when a command fails and retry open data loads](https://github.com/microsoft/finops-toolkit/pull/2481); [fix(finops-hub): Stop joining open data to every price row in the price transform](https://github.com/microsoft/finops-toolkit/pull/2478) |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | [Release activity: Update for azd release 1.40.2-daily.7177162](https://github.com/Azure/homebrew-azd/commit/fb368990841b7afa9140b34c6ec25913bfdda1ae) |
| 2 | [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [Release activity: azure-sphere 1.0.5](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-sphere-1.0.5) |
| 3 | [dotnet/roslynator](https://github.com/dotnet/roslynator) | [Release activity: v5.1.0](https://github.com/dotnet/roslynator/releases/tag/v5.1.0) |
| 4 | [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | [Security-related change: Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47) |
| 5 | [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | [Feature or capability signal: [mgmt] add ignoreQueryParameter for deviceregistry testing files](https://github.com/Azure/azure-sdk-for-js/pull/41016) |
| 6 | [dotnet/roslyn](https://github.com/dotnet/roslyn) | [Feature or capability signal: Add regression tests for Razor script and style end tags that share a body line](https://github.com/dotnet/roslyn/pull/86428) |
| 7 | [Azure/azure-dev](https://github.com/Azure/azure-dev) | [Fix signal: fix(projects): detect locally resolved BYO AKS hosting from compiled template](https://github.com/Azure/azure-dev/pull/11048) |
| 8 | [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | [Fix signal: fix(finops-hub): Fail hub initialization when a command fails and retry open data loads](https://github.com/microsoft/finops-toolkit/pull/2481) |

## Noise and Automation

- 14 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: Azure/template-reference-generator, MicrosoftDocs/fabric-docs, dotnet/runtime, dotnet/roslynator, Azure-Samples/pizza-mcp-agents.
- Noise mix: Dependency: 9, Docs: 3, CI/Infra: 2.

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
| Count batches | 2 |
| Detail batches | 1 |
| Repos counted | 60 |
| Repos enriched | 24 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 132 | docs, human-authored, product:Azure SDK, release, release-language, watchlist |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 116 | docs, human-authored, release, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 89 | docs, human-authored, watchlist |
| [MicrosoftDocs/CommunityToolkit](https://github.com/MicrosoftDocs/CommunityToolkit) | 86 | docs, human-authored, release-language, watchlist |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 86 | human-authored, product:Azure SDK, release-language, samples, watchlist |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 78 | docs, human-authored, product:Azure SDK, watchlist |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 78 | human-authored, product:Azure AI, samples, watchlist |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 77 | docs, human-authored, product:PowerShell, watchlist |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 77 | docs, human-authored, watchlist |
| [microsoft/enterprise-copilot-solutions](https://github.com/microsoft/enterprise-copilot-solutions) | 76 | docs, human-authored, watchlist |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 76 | docs, human-authored, product:Azure SDK, watchlist |
| [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | 68 | human-authored, samples, security |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 53 | docs, human-authored |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 132 | products: Azure SDK; keywords: sdk |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 116 | orgs: Azure |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 89 | orgs: MicrosoftDocs |
| [MicrosoftDocs/CommunityToolkit](https://github.com/MicrosoftDocs/CommunityToolkit) | 86 | orgs: MicrosoftDocs; keywords: release |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 86 | products: Azure SDK; orgs: Azure; keywords: release, sdk |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 78 | products: Azure SDK; keywords: sdk |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 78 | products: Azure AI; orgs: Azure; keywords: foundry |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 77 | products: PowerShell; keywords: powershell |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 77 | orgs: Azure |
| [microsoft/enterprise-copilot-solutions](https://github.com/microsoft/enterprise-copilot-solutions) | 76 | keywords: copilot |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 76 | products: Azure SDK; repos: Azure/azure-sdk-for-js; orgs: Azure; keywords: sdk |
| [Azure/template-reference-generator](https://github.com/Azure/template-reference-generator) | 17 | orgs: Azure |
| [Azure-Samples/pizza-mcp-agents](https://github.com/Azure-Samples/pizza-mcp-agents) | 17 | products: Azure AI; keywords: agent |

## Releases

| Repository | Release | Published |
| --- | --- | --- |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | [azure-sphere 1.0.5](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-sphere-1.0.5) | `2026-12-13T22:59:08Z` |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | [v5.1.0](https://github.com/dotnet/roslynator/releases/tag/v5.1.0) | `2026-12-13T17:55:17Z` |

## Repository Lifecycle

| Change | Count |
| --- | ---: |
| archived_changed | 0 |
| category_changed | 0 |
| default_branch_changed | 0 |
| fork_changed | 0 |
| new_repos | 0 |
| removed_repos | 0 |

## Category Summary

| Category | Repositories |
| --- | ---: |
| docs | 15 |
| reference | 1 |
| samples | 8 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| microsoft | 8 |
| Azure | 6 |
| dotnet | 5 |
| Azure-Samples | 3 |
| MicrosoftDocs | 2 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [dotnet/roslynator](https://github.com/dotnet/roslynator) | 132 | docs | 7 | 1 | `2026-12-13T21:18:15Z` |
| [Azure/azure-cli-extensions](https://github.com/Azure/azure-cli-extensions) | 116 | docs | 1 | 1 | `2026-12-13T22:58:06Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 89 | docs | 14 | 0 | `2026-12-13T23:10:51Z` |
| [Azure/homebrew-azd](https://github.com/Azure/homebrew-azd) | 86 | samples | 1 | 0 | `2026-12-14T03:30:23Z` |
| [MicrosoftDocs/CommunityToolkit](https://github.com/MicrosoftDocs/CommunityToolkit) | 86 | docs | 1 | 0 | `2026-12-13T09:46:06Z` |
| [Azure/azure-dev](https://github.com/Azure/azure-dev) | 78 | samples | 3 | 0 | `2026-12-14T03:54:38Z` |
| [dotnet/roslyn](https://github.com/dotnet/roslyn) | 78 | docs | 3 | 0 | `2026-12-14T00:32:53Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 77 | docs | 2 | 0 | `2026-12-14T00:40:11Z` |
| [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) | 77 | docs | 2 | 0 | `2026-12-13T07:55:08Z` |
| [Azure/azure-sdk-for-js](https://github.com/Azure/azure-sdk-for-js) | 76 | docs | 1 | 0 | `2026-12-14T02:00:17Z` |
| [microsoft/enterprise-copilot-solutions](https://github.com/microsoft/enterprise-copilot-solutions) | 76 | docs | 1 | 0 | `2026-12-13T18:51:56Z` |
| [microsoft/MCP-Server-and-PostgreSQL-Sample-Retail](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) | 68 | samples | 3 | 0 | `2026-12-13T03:52:43Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 53 | docs | 13 | 0 | `2026-12-14T01:42:49Z` |
| [dotnet/AspNetCore.Docs](https://github.com/dotnet/AspNetCore.Docs) | 43 | docs | 3 | 0 | `2026-12-13T15:17:18Z` |
| [Azure-Samples/msdocs-python-fastapi-webapp-quickstart](https://github.com/Azure-Samples/msdocs-python-fastapi-webapp-quickstart) | 42 | samples | 2 | 0 | `2026-12-14T01:49:11Z` |
| [microsoft/amplifier-module-loop-streaming](https://github.com/microsoft/amplifier-module-loop-streaming) | 41 | docs | 1 | 0 | `2026-12-14T03:11:29Z` |
| [Azure-Samples/java-docs-spring-hello-world](https://github.com/Azure-Samples/java-docs-spring-hello-world) | 41 | samples | 1 | 0 | `2026-12-14T01:43:39Z` |
| [microsoft/mcp-dotnet-samples](https://github.com/microsoft/mcp-dotnet-samples) | 41 | samples | 1 | 0 | `2026-12-14T00:30:55Z` |
| [microsoft/amplifier-app-cli](https://github.com/microsoft/amplifier-app-cli) | 41 | docs | 1 | 0 | `2026-12-13T19:22:20Z` |
| [microsoft/dbt-fabricspark](https://github.com/microsoft/dbt-fabricspark) | 41 | docs | 1 | 0 | `2026-12-13T12:51:30Z` |

## Repository Details

### MicrosoftDocs/fabric-docs (14 commit(s), signal 89)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3604 from MicrosoftDocs/main639328002350872690syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/dc2eb2d5a0c08573a1dfdac313477c6203af8dbd) - `2026-12-13T23:10:51Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3604)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/638dba63b3713af4e9a113e4904878131a8e712e) - `2026-12-13T23:10:32Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3604)
- [Merge pull request #17814 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/1332e134c91f06ce3f2f8d5596f24e04eba55740) - `2026-12-13T23:06:50Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3604)
- [Refresh Eventstream creation guidance and current dialog (AB#5957021)…](https://github.com/MicrosoftDocs/fabric-docs/commit/e79b21820eaf8bdfd64b28482c1f7c3955df0de3) - `2026-12-13T22:58:46Z` - arindamc (@arindamc) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3604)
- [upload-images for md files (#17810)](https://github.com/MicrosoftDocs/fabric-docs/commit/b027400695087c349ea112a0c3f0d82f2a158a22) - `2026-12-13T22:55:05Z` - Preetha Subramanian (@PreethaS1) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3604)

### dotnet/runtime (13 commit(s), signal 53)

Tags: `docs, human-authored`

- [Fix riscv64 W^X and checked write barrier (#139226)](https://github.com/dotnet/runtime/commit/380a23271da7812ac652e0e76300b7141e86066b) - `2026-12-14T01:42:49Z` - Adeel Mujahid (@am11) - PR: [Fix riscv64 W^X and checked write barrier](https://github.com/dotnet/runtime/pull/139226)
- [Restore COM/STA message pumping in Thread.Join on Windows (#139199)](https://github.com/dotnet/runtime/commit/4d6b1f77b21020a53116f6f82397fc94db2905e0) - `2026-12-13T23:41:49Z` - Jeremy Koritzinsky (@jkoritzinsky) - PR: [Restore COM/STA message pumping in Thread.Join on Windows](https://github.com/dotnet/runtime/pull/139199)
- [Avoid unused Swift XPC dependency in Apple crypto shim (#139219)](https://github.com/dotnet/runtime/commit/bab2b34683282b430995c40475ab58c2301d3612) - `2026-12-13T19:05:31Z` - Steve Pfister (@steveisok) - PR: [Avoid unused Swift XPC dependency in Apple crypto shim](https://github.com/dotnet/runtime/pull/139219)
- [Skip Runtime_138442.TestNoAllocation under GC stress (#139220)](https://github.com/dotnet/runtime/commit/e839062efeac48af3be8485d4d2eec6bf54e7bd9) - `2026-12-13T19:04:08Z` - Egor Bogatov (@EgorBo) - PR: [Skip Runtime_138442.TestNoAllocation under GC stress](https://github.com/dotnet/runtime/pull/139220)
- [[wasm] Bump chrome for testing - linux: 159.0.8154.58, windows: 160.0…](https://github.com/dotnet/runtime/commit/5ebb945ffb43d1c142acb24aa39d7e63912e2ed3) - `2026-12-13T17:28:39Z` - github-actions[bot] (@github-actions[bot]) - PR: [[wasm] Bump chrome for testing - linux: 159.0.8154.58, windows: 160.0.8195.19, mac: 160.0.8195.19](https://github.com/dotnet/runtime/pull/139207)

### dotnet/roslynator (7 commit(s), signal 132)

Tags: `docs, human-authored, product:Azure SDK, release, release-language, watchlist`

- Release: [v5.1.0](https://github.com/dotnet/roslynator/releases/tag/v5.1.0) - `2026-12-13T17:55:17Z`
- [Publish VS extension with VsixPublisher from Microsoft.VSSDK.BuildToo…](https://github.com/dotnet/roslynator/commit/0c0a14ff8c61b23fd6d3011b263132f35aecc33b) - `2026-12-13T21:18:15Z` - Josef Pihrt (@josefpihrt) - PR: [Publish VS extension with VsixPublisher from Microsoft.VSSDK.BuildTools](https://github.com/dotnet/roslynator/pull/1880)
- [Bump version to 5.1.0 (#1879)](https://github.com/dotnet/roslynator/commit/bb46975e5ea7660545a7146899cb7ad22c2ec652) - `2026-12-13T17:54:30Z` - Josef Pihrt (@josefpihrt) - PR: [Bump version to 5.1.0](https://github.com/dotnet/roslynator/pull/1879)
- [Fix RCS1169 and RCS1213 reporting on InlineArray instance fields (#1870)](https://github.com/dotnet/roslynator/commit/71309f6d2f1e3a33bd77cd15bb318381c05d9694) - `2026-12-13T17:50:12Z` - Enes Kartal (@EnesKartal) - PR: [Fix RCS1169 and RCS1213 reporting on InlineArray instance fields](https://github.com/dotnet/roslynator/pull/1870)
- [Fix RCS1141 firing on unnamed extension block parameters (#1868)](https://github.com/dotnet/roslynator/commit/5f78ea48d97acf48197a20fd37b58fb1bde8d774) - `2026-12-13T17:49:28Z` - Enes Kartal (@EnesKartal) - PR: [Fix RCS1141 firing on unnamed extension block parameters](https://github.com/dotnet/roslynator/pull/1868)
- [chore(deps-dev): bump serialize-javascript from 7.1.2 to 7.1.5 in /sr…](https://github.com/dotnet/roslynator/commit/3ddf1e8b8bcd3f20a76153fc953f7be4ccfa3dd1) - `2026-12-13T17:34:55Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump serialize-javascript from 7.1.2 to 7.1.5 in /src/VisualStudioCode/package](https://github.com/dotnet/roslynator/pull/1875)

### Azure/azure-dev (3 commit(s), signal 78)

Tags: `human-authored, product:Azure AI, samples, watchlist`

- [refactor(extensions): migrate to shared Foundry telemetry (#11163)](https://github.com/Azure/azure-dev/commit/9961dff838fa8891cf59b9411f6adfb49a50115b) - `2026-12-14T03:54:38Z` - JerryYang (@JerryYangKai) - PR: [refactor(extensions): migrate to shared Foundry telemetry](https://github.com/Azure/azure-dev/pull/11163)
- [fix(projects): detect locally resolved BYO AKS hosting from compiled …](https://github.com/Azure/azure-dev/commit/8b73176640e784c58833a357152d471d10517b4c) - `2026-12-14T02:33:22Z` - jessie zhu (@jessiezhu-m) - PR: [fix(projects): detect locally resolved BYO AKS hosting from compiled template](https://github.com/Azure/azure-dev/pull/11048)
- [feat(telemetry): validate direct shared Foundry event forwarding (#11…](https://github.com/Azure/azure-dev/commit/982a38b0d50cba57da24e3c9283ac483960b8bf9) - `2026-12-14T01:32:33Z` - JerryYang (@JerryYangKai) - PR: [feat(telemetry): validate direct shared Foundry event forwarding](https://github.com/Azure/azure-dev/pull/11144)

### dotnet/roslyn (3 commit(s), signal 78)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [Add regression tests for Razor script and style end tags that share a…](https://github.com/dotnet/roslyn/commit/6f6afc7f47bee1ccee853a08504dbda122f0ad6a) - `2026-12-14T00:32:53Z` - David Wengier (@davidwengier) - PR: [Add regression tests for Razor script and style end tags that share a body line](https://github.com/dotnet/roslyn/pull/86428)
- [Keep the contents of multiline Razor attribute values (#86309)](https://github.com/dotnet/roslyn/commit/821022d5c8bfeb58c29e9979072c53dc1f2b0386) - `2026-12-14T00:30:14Z` - David Wengier (@davidwengier) - PR: [Keep the contents of multiline Razor attribute values](https://github.com/dotnet/roslyn/pull/86309)
- [Support relative paths in globalconfig section names (#86632)](https://github.com/dotnet/roslyn/commit/244bb3e494d376a6e79b555a87354ef3a4ed1138) - `2026-12-13T15:23:05Z` - Jan Jones (@jjonescz) - PR: [Support relative paths in globalconfig section names](https://github.com/dotnet/roslyn/pull/86632)

### dotnet/AspNetCore.Docs (3 commit(s), signal 43)

Tags: `docs, human-authored`

- [Fix dynamic port binding sample to resolve IServerAddressesFeature fr…](https://github.com/dotnet/AspNetCore.Docs/commit/5007b26495bec6d447d7d154f4d59f44af9f3f6e) - `2026-12-13T15:17:18Z` - surya pratap singh (@SkyDevLab) - PR: [Fix dynamic port binding sample to resolve IServerAddressesFeature from IServer](https://github.com/dotnet/AspNetCore.Docs/pull/38040)
- [Document Tag Helper Component architecture and execution order (#37948)](https://github.com/dotnet/AspNetCore.Docs/commit/70a56b23ef3e7a20a11e8d4cefbf40ee5244b9a8) - `2026-12-13T14:57:37Z` - surya pratap singh (@SkyDevLab) - PR: [Document Tag Helper Component architecture and execution order](https://github.com/dotnet/AspNetCore.Docs/pull/37948)
- [Document HubConnection disposal and IAsyncDisposable best practices (…](https://github.com/dotnet/AspNetCore.Docs/commit/3c4b354d418a770538b63857dc74718f502561ad) - `2026-12-13T12:40:15Z` - surya pratap singh (@SkyDevLab) - PR: [Document HubConnection disposal and IAsyncDisposable best practices](https://github.com/dotnet/AspNetCore.Docs/pull/37950)

### microsoft/MCP-Server-and-PostgreSQL-Sample-Retail (3 commit(s), signal 68)

Tags: `human-authored, samples, security`

- [Add CodeQL analysis workflow configuration](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/13977b69195e3b6f9d118bc97aa13e7f80564d06) - `2026-12-13T03:52:43Z` - Lee Stott (@leestott)
- [Merge pull request #47 from microsoft/public-hardening/2026-12-13](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/6d3e942833ae989f0fdb9f60e6314dc5d93218d0) - `2026-12-13T03:32:58Z` - Lee Stott (@leestott) - PR: [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47)
- [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/commit/32ad115c5eb95a1d620dc47370e9ed2068babcc2) - `2026-12-13T03:22:27Z` - Lee Stott (@leestott) - PR: [Select explicit outbound Azure credentials](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail/pull/47)

### Azure-Samples/msdocs-python-fastapi-webapp-quickstart (2 commit(s), signal 42)

Tags: `human-authored, samples`

- [fix: update TemplateResponse calls to new Starlette keyword argument …](https://github.com/Azure-Samples/msdocs-python-fastapi-webapp-quickstart/commit/ffd732fe81b3907570ed1322efc70d760adc601f) - `2026-12-14T01:49:11Z` - 1ntr0d3v (@1ntr0d3v) - PR: [fix: update TemplateResponse calls to new Starlette keyword argument](https://github.com/Azure-Samples/msdocs-python-fastapi-webapp-quickstart/pull/12)
- [Use P0v3 App Service plan SKU instead of B1 (#13)](https://github.com/Azure-Samples/msdocs-python-fastapi-webapp-quickstart/commit/ef8e536151252bcafb76b861f94f928153d05d44) - `2026-12-14T01:48:18Z` - Byron Tardif (@btardif) - PR: [Use P0v3 App Service plan SKU instead of B1](https://github.com/Azure-Samples/msdocs-python-fastapi-webapp-quickstart/pull/13)

### Azure/AI-Landing-Zones (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/d00ed46a2c98f13f72894ff847e92f2ea1762ceb) - `2026-12-14T00:40:11Z` - github-actions[bot] (@github-actions[bot])
- [docs: clarify board review status](https://github.com/Azure/AI-Landing-Zones/commit/34598b527aa514f8990753507fd91485e08a8e30) - `2026-12-13T21:50:54Z` - Paulo Lacerda (@placerda)

### Azure/template-reference-generator (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, reference, watchlist`

- [Bump System.IO.Abstractions from 23.1.0 to 23.1.1 (#238)](https://github.com/Azure/template-reference-generator/commit/6cf79e7afe01fe8fbd10acf1d165aacebccfb057) - `2026-12-13T23:55:24Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump System.IO.Abstractions from 23.1.0 to 23.1.1](https://github.com/Azure/template-reference-generator/pull/238)
- [Bump Microsoft.SourceLink.GitHub from 11.0.100 to 11.0.101 (#237)](https://github.com/Azure/template-reference-generator/commit/8b3b0ed999594ddfb407ea0482294594253e4641) - `2026-12-13T23:54:39Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump Microsoft.SourceLink.GitHub from 11.0.100 to 11.0.101](https://github.com/Azure/template-reference-generator/pull/237)

### Azure-Samples/pizza-mcp-agents (2 commit(s), signal 17)

Tags: `bot-only, dependency-noise, product:Azure AI, samples, watchlist`

- [chore(deps-dev): bump mysql2 in /src/registration-api (#190)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/e4b405c04918eb8a6b7a605d4dc321588c5c09ff) - `2026-12-13T08:05:03Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump mysql2 from 3.14.3 to 3.26.6 in /src/registration-api](https://github.com/Azure-Samples/pizza-mcp-agents/pull/190)
- [chore(deps-dev): bump nanoid in /src/registration-webapp (#189)](https://github.com/Azure-Samples/pizza-mcp-agents/commit/7df555f0cc34912f7245f4383e915008820e6ff3) - `2026-12-13T08:04:45Z` - dependabot[bot] (@dependabot[bot]) - PR: [chore(deps-dev): bump nanoid from 3.3.11 to 3.3.20 in /src/registration-webapp](https://github.com/Azure-Samples/pizza-mcp-agents/pull/189)

### microsoft/finops-toolkit (2 commit(s), signal 77)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [fix(finops-hub): Fail hub initialization when a command fails and ret…](https://github.com/microsoft/finops-toolkit/commit/3c8ece5800d1634ddb9fc6ceab463f160417822c) - `2026-12-13T07:55:08Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [fix(finops-hub): Fail hub initialization when a command fails and retry open data loads](https://github.com/microsoft/finops-toolkit/pull/2481)
- [fix(finops-hub): Stop joining open data to every price row in the pri…](https://github.com/microsoft/finops-toolkit/commit/701f57240e8531faa66a1178727c7db142aaad20) - `2026-12-13T07:54:44Z` - Roland Krummenacher (@RolandKrummenacher) - PR: [fix(finops-hub): Stop joining open data to every price row in the price transform](https://github.com/microsoft/finops-toolkit/pull/2478)

### Azure/homebrew-azd (1 commit(s), signal 86)

Tags: `human-authored, product:Azure SDK, release-language, samples, watchlist`

- [Update for azd release 1.40.2-daily.7177162](https://github.com/Azure/homebrew-azd/commit/fb368990841b7afa9140b34c6ec25913bfdda1ae) - `2026-12-14T03:30:23Z` - azure-sdk (@azure-sdk)

### microsoft/amplifier-module-loop-streaming (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix(media): preserve non-media tool results when tool:post hooks inje…](https://github.com/microsoft/amplifier-module-loop-streaming/commit/30a9b1bdf2a9e930624600f2e9fd5d33994ed01e) - `2026-12-14T03:11:29Z` - Brian Krabach (@bkrabach) - PR: [fix(media): preserve non-media tool results when tool:post hooks inject context](https://github.com/microsoft/amplifier-module-loop-streaming/pull/88)

### Azure/azure-sdk-for-js (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure SDK, watchlist`

- [[mgmt] add ignoreQueryParameter for deviceregistry testing files (#41…](https://github.com/Azure/azure-sdk-for-js/commit/05672766142b9f886ca54aa1d120dad70695414d) - `2026-12-14T02:00:17Z` - ZiWei Chen (@kazrael2119) - PR: [[mgmt] add ignoreQueryParameter for deviceregistry testing files](https://github.com/Azure/azure-sdk-for-js/pull/41016)

### Azure-Samples/java-docs-spring-hello-world (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update sample to Spring Boot 4.2 and Java 21 (#78)](https://github.com/Azure-Samples/java-docs-spring-hello-world/commit/a8ca319fb37805b2987e3929b2f816718bd5e5f9) - `2026-12-14T01:43:39Z` - Byron Tardif (@btardif) - PR: [Update sample to Spring Boot 4.2 and Java 21](https://github.com/Azure-Samples/java-docs-spring-hello-world/pull/78)

### microsoft/mcp-dotnet-samples (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Update metadata.json](https://github.com/microsoft/mcp-dotnet-samples/commit/c5a35a123466ef344fe7b2f3685c806b81e5ed10) - `2026-12-14T00:30:55Z` - GitHub Actions (@actions-user)

### Azure/azure-cli-extensions (1 commit(s), signal 116)

Tags: `docs, human-authored, release, watchlist`

- Release: [azure-sphere 1.0.5](https://github.com/Azure/azure-cli-extensions/releases/tag/azure-sphere-1.0.5) - `2026-12-13T22:59:08Z`
- [Update index.json for azure-sphere extension v.1.0.5 (#10648)](https://github.com/Azure/azure-cli-extensions/commit/83a21a07ba526e41cb1ff68ba1494a0fa3977834) - `2026-12-13T22:58:06Z` - Lydie Toure (@lydietoure) - PR: [Update index.json for azure-sphere extension v.1.0.5](https://github.com/Azure/azure-cli-extensions/pull/10648)

### microsoft/amplifier-app-cli (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [Clarify skills refresh arguments and redact known transcript export f…](https://github.com/microsoft/amplifier-app-cli/commit/ae9d4bb6530ea861dfea8ea454154eb768e76614) - `2026-12-13T19:22:20Z` - Brian Krabach (@bkrabach) - PR: [Clarify skills refresh arguments and transcript export handling](https://github.com/microsoft/amplifier-app-cli/pull/401)

### microsoft/enterprise-copilot-solutions (1 commit(s), signal 76)

Tags: `docs, human-authored, watchlist`

- [Migrate documentation site to Astro (#2)](https://github.com/microsoft/enterprise-copilot-solutions/commit/f185104c534b7dd85151fbac002887ede712514a) - `2026-12-13T18:51:56Z` - adilei (@adilei) - PR: [Migrate documentation site to Astro](https://github.com/microsoft/enterprise-copilot-solutions/pull/2)

### dotnet/msbuild (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, docs`

- [[main] Update dependencies from dotnet/arcade (#15854)](https://github.com/dotnet/msbuild/commit/1688ed9c8be1c92e66455108e3fdab7997459b3d) - `2026-12-13T16:49:25Z` - dotnet-maestro[bot] (@dotnet-maestro[bot]) - PR: [[main] Update dependencies from dotnet/arcade](https://github.com/dotnet/msbuild/pull/15854)

### microsoft/dbt-fabricspark (1 commit(s), signal 41)

Tags: `docs, human-authored`

- [fix: retry proven pre-write catalog failures and reduce catalog load …](https://github.com/microsoft/dbt-fabricspark/commit/ea1c8cc142db53d3a9a8f7a6bd7eb96e11d75658) - `2026-12-13T12:51:30Z` - Raki (@mdrakiburrahman) - PR: [fix: retry proven pre-write catalog failures and reduce catalog load](https://github.com/microsoft/dbt-fabricspark/pull/347)

### MicrosoftDocs/CommunityToolkit (1 commit(s), signal 86)

Tags: `docs, human-authored, release-language, watchlist`

- [Document the CommunityToolkit.Maui v18.0.0, Camera v9.0.0 and MediaEl…](https://github.com/MicrosoftDocs/CommunityToolkit/commit/899fcfdff4e2ca9f8c57c9790d1ae46b4e0023e5) - `2026-12-13T09:46:06Z` - Brandon Minnick (@TheCodeTraveler) - PR: [Document the CommunityToolkit.Maui v18.0.0, Camera v9.0.0 and MediaElement v13.0.0 Releases](https://github.com/MicrosoftDocs/CommunityToolkit/pull/697)

### microsoft/onnxruntime (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [fix: make k_quant fit the integer zero point it stores (#34563)](https://github.com/microsoft/onnxruntime/commit/b416cef17b4ee8f43ecc933c69fbd001a74a6ac1) - `2026-12-13T09:39:01Z` - Yuri Khrustalev (@ykhrustalev) - PR: [fix: make k_quant fit the integer zero point it stores](https://github.com/microsoft/onnxruntime/pull/34563)

</details>
