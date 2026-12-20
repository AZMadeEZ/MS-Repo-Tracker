# Microsoft Ecosystem Daily Brief - 2026-12-20

> Status: Fresh at generation. Current freshness is tracked in `reports/status.json`.
> Generated: 2026-12-20 17:51 UTC - Window: 26.1h from 2026-12-19 15:43 UTC to 2026-12-20 17:51 UTC.
> 12 repo(s) moved - 45 commit(s) - 0 release item(s) - 9 high-signal repo(s).

## Plain-English Summary

- Azure, Windows led the visible product-area activity in this window.
- Start with human-authored changes in microsoft/onnxruntime, MicrosoftDocs/entra-docs, MicrosoftDocs/WSL, microsoft/DirectX-Graphics-Samples.
- 8 event(s) look automated, bot-heavy, dependency, or generated; review the curated sections before raw volume.

## Headline Metrics

| Metric | Value |
| --- | ---: |
| Inventory repositories | 16788 |
| Repositories after filters | 2440 |
| `pushed_at` candidates | 38 |
| Enrichment candidates | 38 |
| Repositories with movement | 12 |
| Default-branch commits | 45 |

## What Changed That Matters

| Repository | Score | Change | Actor | Noise | Headline | Time |
| --- | ---: | --- | --- | --- | --- | --- |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | feature | human | low | [[WebGPU] Add a MatMulNBits program for two to eight rows](https://github.com/microsoft/onnxruntime/pull/34719) | `2026-12-20T12:15:07Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 90 | feature | human | low | [Add MCP server discovery concept article and AI discovery and insight…](https://github.com/MicrosoftDocs/entra-docs/commit/ec057a9946d350f2d7eccd3e2c5670350c14af09) | `2026-12-20T10:02:28Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | bug_fix | human | low | [[Web] Rebind external GPU tensors under graph capture and fix IO-binding lifecycle](https://github.com/microsoft/onnxruntime/pull/34672) | `2026-12-20T08:19:06Z` |
| [MicrosoftDocs/WSL](https://github.com/MicrosoftDocs/WSL) | 90 | bug_fix | human | low | [WSL2 RAM fix issue tracking followup](https://github.com/MicrosoftDocs/WSL/commit/205392b9813482b32282bcb93e7c0f3442124dff) | `2026-12-19T23:39:16Z` |
| [microsoft/DirectX-Graphics-Samples](https://github.com/microsoft/DirectX-Graphics-Samples) | 90 | bug_fix | human | low | [D3D12nBodyGravity: fix render/compute fence race that deadlocks both …](https://github.com/microsoft/DirectX-Graphics-Samples/pull/983) | `2026-12-19T18:20:40Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [webgpu: Optimize QLoRA prefill projections](https://github.com/microsoft/onnxruntime/pull/34692) | `2026-12-20T16:42:49Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs_update | human | low | [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/f7b00714dc559976c34e092517f43fa29f577669) | `2026-12-20T12:43:02Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 90 | docs_update | human | low | [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3622) | `2026-12-20T12:10:11Z` |
| [SharePoint/sp-dev-docs](https://github.com/SharePoint/sp-dev-docs) | 90 | docs_update | human | low | [Spfx1.24.2 update](https://github.com/SharePoint/sp-dev-docs/pull/11113) | `2026-12-20T12:08:21Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs_update | human | low | [Standardize service catalog deploy guides and prereqs (#323598)](https://github.com/MicrosoftDocs/azure-docs/commit/50c3e798dab5331d4e67b4818ce04f4f15b364bb) | `2026-12-20T09:40:39Z` |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 90 | docs_update | human | low | [Clarify agent harness concepts](https://github.com/microsoft/vscode-docs/pull/10960) | `2026-12-20T08:38:27Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs_update | human | low | [Update built-in connectors and BizTalk/Migration Agent docs (#323858)](https://github.com/MicrosoftDocs/azure-docs/commit/533c82ceae03db363de09722c086b934d195e8c7) | `2026-12-20T08:25:25Z` |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 90 | docs_update | human | low | [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/1daaf02d9bdc3728203842822a38a2b65f1c1d72) | `2026-12-20T06:15:03Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 90 | sample_update | human | low | [[WebGPU] Speed up chunked GatedDeltaNet prefill on Apple GPUs](https://github.com/microsoft/onnxruntime/pull/34687) | `2026-12-20T03:32:13Z` |
| [MicrosoftDocs/WSL](https://github.com/MicrosoftDocs/WSL) | 90 | docs_update | human | low | [Clarify whether the "Windows Subsystem for Linux" optional component …](https://github.com/MicrosoftDocs/WSL/commit/b9df216a615c9d9951453b775125488956e1e55f) | `2026-12-19T23:39:16Z` |

## Product Areas

| Product area | Signal | Repos | Events | Releases | Security | Top links |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Unmapped Activity | 9 | 2 | 9 | 0 | 0 | [[WebGPU] Add a MatMulNBits program for two to eight rows](https://github.com/microsoft/onnxruntime/pull/34719); [[Web] Rebind external GPU tensors under graph capture and fix IO-binding lifecycle](https://github.com/microsoft/onnxruntime/pull/34672); [webgpu: Optimize QLoRA prefill projections](https://github.com/microsoft/onnxruntime/pull/34692) |
| Azure | 5 | 4 | 8 | 0 | 0 | [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/f7b00714dc559976c34e092517f43fa29f577669); [Standardize service catalog deploy guides and prereqs (#323598)](https://github.com/MicrosoftDocs/azure-docs/commit/50c3e798dab5331d4e67b4818ce04f4f15b364bb); [Update built-in connectors and BizTalk/Migration Agent docs (#323858)](https://github.com/MicrosoftDocs/azure-docs/commit/533c82ceae03db363de09722c086b934d195e8c7) |
| Windows | 3 | 1 | 3 | 0 | 0 | [WSL2 RAM fix issue tracking followup](https://github.com/MicrosoftDocs/WSL/commit/205392b9813482b32282bcb93e7c0f3442124dff); [Clarify whether the "Windows Subsystem for Linux" optional component …](https://github.com/MicrosoftDocs/WSL/commit/b9df216a615c9d9951453b775125488956e1e55f); [The "IPv6 access" section in "Networking considerations" seems irrele…](https://github.com/MicrosoftDocs/WSL/commit/95d0037cf581993b2fc713826993f752e5c80deb) |
| Identity | 2 | 1 | 2 | 0 | 0 | [Add MCP server discovery concept article and AI discovery and insight…](https://github.com/MicrosoftDocs/entra-docs/commit/ec057a9946d350f2d7eccd3e2c5670350c14af09); [Merge pull request #15362 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/b38714994adddaa78114e6550c2adaa5c6c340df) |
| PowerShell | 1 | 1 | 1 | 0 | 0 | [Spfx1.24.2 update](https://github.com/SharePoint/sp-dev-docs/pull/11113) |
| Developer Tools | 1 | 1 | 1 | 0 | 0 | [Clarify agent harness concepts](https://github.com/microsoft/vscode-docs/pull/10960) |
| Microsoft Graph | 1 | 1 | 1 | 0 | 0 | [D3D12nBodyGravity: fix render/compute fence race that deadlocks both …](https://github.com/microsoft/DirectX-Graphics-Samples/pull/983) |
| .NET | 0 | 1 | 5 | 0 | 0 |  |

## Today's Top Links

| Priority | Repository | Why read it |
| ---: | --- | --- |
| 1 | [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | [Feature or capability signal: [WebGPU] Add a MatMulNBits program for two to eight rows](https://github.com/microsoft/onnxruntime/pull/34719) |
| 2 | [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | [Feature or capability signal: Add MCP server discovery concept article and AI discovery and insight…](https://github.com/MicrosoftDocs/entra-docs/commit/ec057a9946d350f2d7eccd3e2c5670350c14af09) |
| 3 | [MicrosoftDocs/WSL](https://github.com/MicrosoftDocs/WSL) | [Fix signal: WSL2 RAM fix issue tracking followup](https://github.com/MicrosoftDocs/WSL/commit/205392b9813482b32282bcb93e7c0f3442124dff) |
| 4 | [microsoft/DirectX-Graphics-Samples](https://github.com/microsoft/DirectX-Graphics-Samples) | [Fix signal: D3D12nBodyGravity: fix render/compute fence race that deadlocks both …](https://github.com/microsoft/DirectX-Graphics-Samples/pull/983) |
| 5 | [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | [Docs update: Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/f7b00714dc559976c34e092517f43fa29f577669) |
| 6 | [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | [Docs update: Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3622) |
| 7 | [SharePoint/sp-dev-docs](https://github.com/SharePoint/sp-dev-docs) | [Docs update: Spfx1.24.2 update](https://github.com/SharePoint/sp-dev-docs/pull/11113) |
| 8 | [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | [Docs update: Clarify agent harness concepts](https://github.com/microsoft/vscode-docs/pull/10960) |

## Noise and Automation

- 8 event(s) look automated, bot-heavy, dependency, generated, or medium/high noise.
- Top noisy repositories: MicrosoftDocs/fabric-docs, Azure-Samples/iot-edge-opc-plc, MicrosoftDocs/entra-docs, MicrosoftDocs/azure-docs, Azure/AI-Landing-Zones.
- Noise mix: Docs: 6, Dependency: 2.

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
| Repos counted | 38 |
| Repos enriched | 12 |

</details>

<details>
<summary>Show supporting signal, release, and lifecycle tables</summary>

## High-Signal Items

| Repository | Score | Tags |
| --- | ---: | --- |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 85 | docs, human-authored, product:Azure AI, watchlist |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 81 | docs, human-authored, watchlist |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 79 | human-authored, product:Microsoft Graph, samples, watchlist |
| [MicrosoftDocs/WSL](https://github.com/MicrosoftDocs/WSL) | 78 | docs, human-authored, watchlist |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 77 | docs, human-authored, watchlist |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 76 | docs, human-authored, product:Azure AI, watchlist |
| [microsoft/DirectX-Graphics-Samples](https://github.com/microsoft/DirectX-Graphics-Samples) | 76 | human-authored, product:Microsoft Graph, samples, watchlist |
| [SharePoint/sp-dev-docs](https://github.com/SharePoint/sp-dev-docs) | 76 | docs, human-authored, product:PowerShell, watchlist |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 54 | docs, human-authored |

## Watchlist Hits

| Repository | Score | Matches |
| --- | ---: | --- |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 85 | products: Azure AI; repos: MicrosoftDocs/azure-docs; orgs: MicrosoftDocs; keywords: agent, migration |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 81 | orgs: MicrosoftDocs |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 79 | products: Microsoft Graph; keywords: graph |
| [MicrosoftDocs/WSL](https://github.com/MicrosoftDocs/WSL) | 78 | orgs: MicrosoftDocs |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 77 | orgs: MicrosoftDocs; keywords: entra |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 76 | products: Azure AI; repos: microsoft/vscode-docs; keywords: agent |
| [microsoft/DirectX-Graphics-Samples](https://github.com/microsoft/DirectX-Graphics-Samples) | 76 | products: Microsoft Graph; keywords: graph |
| [SharePoint/sp-dev-docs](https://github.com/SharePoint/sp-dev-docs) | 76 | products: PowerShell; keywords: powershell |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 26 | orgs: Azure |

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
| docs | 8 |
| samples | 4 |

## Organization Summary

| Org | Repositories |
| --- | ---: |
| MicrosoftDocs | 4 |
| microsoft | 3 |
| Azure-Samples | 2 |
| Azure | 1 |
| SharePoint | 1 |
| dotnet | 1 |

</details>

<details>
<summary>Show raw repository activity</summary>

## Busiest Repositories

| Repository | Signal | Category | Commits | Releases | Newest commit |
| --- | ---: | --- | ---: | ---: | --- |
| [MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs) | 85 | docs | 10 | 0 | `2026-12-20T12:43:02Z` |
| [MicrosoftDocs/fabric-docs](https://github.com/MicrosoftDocs/fabric-docs) | 81 | docs | 6 | 0 | `2026-12-20T12:10:29Z` |
| [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | 79 | samples | 4 | 0 | `2026-12-20T16:42:49Z` |
| [MicrosoftDocs/WSL](https://github.com/MicrosoftDocs/WSL) | 78 | docs | 3 | 0 | `2026-12-19T23:39:16Z` |
| [MicrosoftDocs/entra-docs](https://github.com/MicrosoftDocs/entra-docs) | 77 | docs | 2 | 0 | `2026-12-20T13:40:16Z` |
| [SharePoint/sp-dev-docs](https://github.com/SharePoint/sp-dev-docs) | 76 | docs | 1 | 0 | `2026-12-20T12:08:21Z` |
| [microsoft/vscode-docs](https://github.com/microsoft/vscode-docs) | 76 | docs | 1 | 0 | `2026-12-20T08:38:27Z` |
| [microsoft/DirectX-Graphics-Samples](https://github.com/microsoft/DirectX-Graphics-Samples) | 76 | samples | 1 | 0 | `2026-12-19T18:20:40Z` |
| [dotnet/runtime](https://github.com/dotnet/runtime) | 54 | docs | 14 | 0 | `2026-12-20T15:08:27Z` |
| [Azure-Samples/semantic-kernel-customer-assistant-demo-java](https://github.com/Azure-Samples/semantic-kernel-customer-assistant-demo-java) | 41 | samples | 1 | 0 | `2026-12-19T22:13:44Z` |
| [Azure/AI-Landing-Zones](https://github.com/Azure/AI-Landing-Zones) | 26 | docs | 1 | 0 | `2026-12-20T00:20:51Z` |
| [Azure-Samples/iot-edge-opc-plc](https://github.com/Azure-Samples/iot-edge-opc-plc) | 0 | samples | 1 | 0 | `2026-12-20T17:23:50Z` |

## Repository Details

### dotnet/runtime (14 commit(s), signal 54)

Tags: `docs, human-authored`

- [Use libc inotify on FreeBSD 15+ instead of libinotify (#139647)](https://github.com/dotnet/runtime/commit/e5b08ac13dd7eb3331d60c3d603547980f4ab67d) - `2026-12-20T15:08:27Z` - Olivier Cochard-Labbé (@ocochard) - PR: [Use libc inotify on FreeBSD 15+ instead of libinotify](https://github.com/dotnet/runtime/pull/139647)
- [Remove unused file. (#139634)](https://github.com/dotnet/runtime/commit/4f100e6164ab14c53ca01d398cbfa174200e8e2b) - `2026-12-20T04:04:53Z` - Theodore Tsirpanis (@teo-tsirpanis) - PR: [Remove unused file.](https://github.com/dotnet/runtime/pull/139634)
- [JIT: stop loop cloning for inner jagged array indices (#134153)](https://github.com/dotnet/runtime/commit/33fd695440c7f79eae76d1eac7071aa5f93b4fad) - `2026-12-20T02:15:45Z` - Andy Ayers (@AndyAyersMS) - PR: [JIT: stop loop cloning for inner jagged array indices](https://github.com/dotnet/runtime/pull/134153)
- [Fix NativeAOT WASM signatures for async instantiating thunks (#139490)](https://github.com/dotnet/runtime/commit/0da201ec38c64be6e9089bd839d23bbe44f1c61f) - `2026-12-20T02:15:42Z` - Michal Strehovský (@MichalStrehovsky) - PR: [Fix NativeAOT WASM signatures for async instantiating thunks](https://github.com/dotnet/runtime/pull/139490)
- [JIT: Propagate IsNeverNegative to CSE temps (#139521)](https://github.com/dotnet/runtime/commit/cf18522a2cf51d324baccc840e9e38655644ca83) - `2026-12-20T00:16:49Z` - Egor Bogatov (@EgorBo) - PR: [JIT: Propagate IsNeverNegative to CSE temps](https://github.com/dotnet/runtime/pull/139521)

### MicrosoftDocs/azure-docs (10 commit(s), signal 85)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/f7b00714dc559976c34e092517f43fa29f577669) - `2026-12-20T12:43:02Z` - Learn Build Service GitHub App
- [Merge pull request #323863 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/azure-docs/commit/859bf6923b1c6ef9571c93b337028b8564109703) - `2026-12-20T12:39:49Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Standardize service catalog deploy guides and prereqs (#323598)](https://github.com/MicrosoftDocs/azure-docs/commit/50c3e798dab5331d4e67b4818ce04f4f15b364bb) - `2026-12-20T09:40:39Z` - Andy Serfass (@aserfass-msft)
- [Update built-in connectors and BizTalk/Migration Agent docs (#323858)](https://github.com/MicrosoftDocs/azure-docs/commit/533c82ceae03db363de09722c086b934d195e8c7) - `2026-12-20T08:25:25Z` - Harold Campos (@haroldcampos)
- [Merging changes synced from https://github.com/MicrosoftDocs/azure-do…](https://github.com/MicrosoftDocs/azure-docs/commit/1daaf02d9bdc3728203842822a38a2b65f1c1d72) - `2026-12-20T06:15:03Z` - Learn Build Service GitHub App

### MicrosoftDocs/fabric-docs (6 commit(s), signal 81)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #3622 from MicrosoftDocs/main639333654141255105syn…](https://github.com/MicrosoftDocs/fabric-docs/commit/14e1a8eb6abaf794b0bdd9bb7806344b1f9e9a9a) - `2026-12-20T12:10:29Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3622)
- [Merging changes synced from https://github.com/MicrosoftDocs/fabric-d…](https://github.com/MicrosoftDocs/fabric-docs/commit/6516c63cc784e05bde0555480ebc58869068465d) - `2026-12-20T12:10:11Z` - Learn Build Service GitHub App - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3622)
- [Merge pull request #17918 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/fabric-docs/commit/9d21459e01840b9e6d8ba3d59e52bd7bd6b91b06) - `2026-12-20T12:07:03Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3622)
- [Eventstream: Align Cribl source docs with current UI (#17907)](https://github.com/MicrosoftDocs/fabric-docs/commit/6a26b9973890b04b34f94276978caf229f4e243f) - `2026-12-20T08:34:28Z` - Xu JIANG (@xujxu) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3622)
- [Merge pull request #17916 from xujxu/sap-datasphere-source-settings](https://github.com/MicrosoftDocs/fabric-docs/commit/f3b9dac7d2a86848353229c19a9a540e8f6e25f2) - `2026-12-20T07:13:45Z` - prmerger-automator[bot] (@prmerger-automator[bot]) - PR: [Repo sync for protected branch](https://github.com/MicrosoftDocs/fabric-docs/pull/3622)

### microsoft/onnxruntime (4 commit(s), signal 79)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [webgpu: Optimize QLoRA prefill projections (#34692)](https://github.com/microsoft/onnxruntime/commit/09a12c73848b969f551ce741c1f718cb3f2a424b) - `2026-12-20T16:42:49Z` - Jiajia Qin (@qjia7) - PR: [webgpu: Optimize QLoRA prefill projections](https://github.com/microsoft/onnxruntime/pull/34692)
- [[WebGPU] Add a MatMulNBits program for two to eight rows (#34719)](https://github.com/microsoft/onnxruntime/commit/175530440e9a0dd52424419c09aa697a7a25e278) - `2026-12-20T12:15:07Z` - Rithik Sharma (@SharmaRithik) - PR: [[WebGPU] Add a MatMulNBits program for two to eight rows](https://github.com/microsoft/onnxruntime/pull/34719)
- [[Web] Rebind external GPU tensors under graph capture and fix IO-bind…](https://github.com/microsoft/onnxruntime/commit/71f18a1d7e9d8f1bd1a785e83f8bc5b7c2730f27) - `2026-12-20T08:19:06Z` - Silu Panda (@SiluPanda) - PR: [[Web] Rebind external GPU tensors under graph capture and fix IO-binding lifecycle](https://github.com/microsoft/onnxruntime/pull/34672)
- [[WebGPU] Speed up chunked GatedDeltaNet prefill on Apple GPUs (#34687)](https://github.com/microsoft/onnxruntime/commit/c1e201d0438b410391d68ca4a42a118f0a3e47e3) - `2026-12-20T03:32:13Z` - Rithik Sharma (@SharmaRithik) - PR: [[WebGPU] Speed up chunked GatedDeltaNet prefill on Apple GPUs](https://github.com/microsoft/onnxruntime/pull/34687)

### MicrosoftDocs/WSL (3 commit(s), signal 78)

Tags: `docs, human-authored, watchlist`

- [The "IPv6 access" section in "Networking considerations" seems irrele…](https://github.com/MicrosoftDocs/WSL/commit/95d0037cf581993b2fc713826993f752e5c80deb) - `2026-12-19T23:39:16Z` - Craig Loewen (@craigloewen-msft)
- [Clarify whether the "Windows Subsystem for Linux" optional component …](https://github.com/MicrosoftDocs/WSL/commit/b9df216a615c9d9951453b775125488956e1e55f) - `2026-12-19T23:39:16Z` - Craig Loewen (@craigloewen-msft)
- [WSL2 RAM fix issue tracking followup](https://github.com/MicrosoftDocs/WSL/commit/205392b9813482b32282bcb93e7c0f3442124dff) - `2026-12-19T23:39:16Z` - Craig Loewen (@craigloewen-msft)

### MicrosoftDocs/entra-docs (2 commit(s), signal 77)

Tags: `docs, human-authored, watchlist`

- [Merge pull request #15362 from MicrosoftDocs/main](https://github.com/MicrosoftDocs/entra-docs/commit/b38714994adddaa78114e6550c2adaa5c6c340df) - `2026-12-20T13:40:16Z` - learn-build-service-prod[bot] (@learn-build-service-prod[bot])
- [Add MCP server discovery concept article and AI discovery and insight…](https://github.com/MicrosoftDocs/entra-docs/commit/ec057a9946d350f2d7eccd3e2c5670350c14af09) - `2026-12-20T10:02:28Z` - kerenSemel (@kerenSemel)

### Azure-Samples/iot-edge-opc-plc (1 commit(s), signal 0)

Tags: `bot-only, dependency-noise, samples`

- [Bump the github-actions group with 2 updates (#634)](https://github.com/Azure-Samples/iot-edge-opc-plc/commit/80c0d570a339469d21eefd5011ac31ac22494af4) - `2026-12-20T17:23:50Z` - dependabot[bot] (@dependabot[bot]) - PR: [Bump the github-actions group with 2 updates](https://github.com/Azure-Samples/iot-edge-opc-plc/pull/634)

### SharePoint/sp-dev-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, product:PowerShell, watchlist`

- [Spfx1.24.2 update (#11113)](https://github.com/SharePoint/sp-dev-docs/commit/c086d84c9938496d63eee8fc947413ba5306ad8b) - `2026-12-20T12:08:21Z` - Harminder Singh (@HarminderSethi) - PR: [Spfx1.24.2 update](https://github.com/SharePoint/sp-dev-docs/pull/11113)

### microsoft/vscode-docs (1 commit(s), signal 76)

Tags: `docs, human-authored, product:Azure AI, watchlist`

- [Merge pull request #10960 from microsoft/docs/clarify-agent-harnesses](https://github.com/microsoft/vscode-docs/commit/625eb6c838d963fe8e080e6119e39fd2aab766d1) - `2026-12-20T08:38:27Z` - Nick Trogh (@ntrogh) - PR: [Clarify agent harness concepts](https://github.com/microsoft/vscode-docs/pull/10960)

### Azure/AI-Landing-Zones (1 commit(s), signal 26)

Tags: `bot-only, docs, watchlist`

- [docs: refresh validated planner prices](https://github.com/Azure/AI-Landing-Zones/commit/5457cafe0579260a8e5263f023528715cdcd7363) - `2026-12-20T00:20:51Z` - github-actions[bot] (@github-actions[bot])

### Azure-Samples/semantic-kernel-customer-assistant-demo-java (1 commit(s), signal 41)

Tags: `human-authored, samples`

- [Merge pull request #106 from Azure-Samples/dependabot/npm_and_yarn/sr…](https://github.com/Azure-Samples/semantic-kernel-customer-assistant-demo-java/commit/04beac532423243feb351f0ff6b0e523b8b4cfe4) - `2026-12-19T22:13:44Z` - Martijn Verburg (@karianna) - PR: [Bump semver in /src/main/webapp](https://github.com/Azure-Samples/semantic-kernel-customer-assistant-demo-java/pull/106)

### microsoft/DirectX-Graphics-Samples (1 commit(s), signal 76)

Tags: `human-authored, product:Microsoft Graph, samples, watchlist`

- [Merge pull request #983 from YSL93/patch-1](https://github.com/microsoft/DirectX-Graphics-Samples/commit/6cbc15a09be3cfda26a02791e9f9321ba5e62b4e) - `2026-12-19T18:20:40Z` - Jesse Natalie (@jenatali) - PR: [D3D12nBodyGravity: fix render/compute fence race that deadlocks both …](https://github.com/microsoft/DirectX-Graphics-Samples/pull/983)

</details>
