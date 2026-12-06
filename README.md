# ATS 5.0 — Automotive EOL Test Platform (WinForms → WPF)

[![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.6.1-512BD4)](https://dotnet.microsoft.com/)
[![UI](https://img.shields.io/badge/UI-WPF%20%2B%20Prism%208-0C54C2)](https://prismlibrary.com/)
[![Tests](https://img.shields.io/badge/tests-xUnit%202.9-2E8555)](https://xunit.net/)
[![Platform](https://img.shields.io/badge/platform-Windows-0078D4)](#build)

An end-of-line (EOL) test platform for automotive electronics, being rebuilt from a legacy
WinForms system into a layered WPF/Prism architecture **without changing production behavior**.

> The original WinForms behavior is the acceptance criterion.
> WPF, MVVM, Prism and HandyControl are only the delivery mechanism.

---

## Why this repository exists

The original ATS system has driven production test stations for years and is tightly coupled to
hardware DLLs, MES reporting and operator workflows. A "big bang" rewrite would put live lines at
risk, so the migration is executed in **guarded waves** with explicit gates, per-screen parity
checklists and two reviews (spec compliance + code quality) before any wave is closed.

This repository contains the WPF target solution and the migration documentation that drives it.

## Architecture

```text
ATS5.Wpf                             WPF shell, module registration, navigation
ATS5.Wpf.Core                        shared UI primitives, MVVM base, view infrastructure
ATS5.Application                     use-case services, DTOs, repository interfaces   (no UI, no legacy refs)
ATS5.Modules.Authority               roles / permissions / per-operation checks
ATS5.Modules.DataQuery               test-record query, filters, manual MES upload
ATS5.Modules.Device                  device configuration library and validation
ATS5.Modules.Flow                    test-flow authoring, script validation, save modes
ATS5.Modules.ProductTest             test execution shell, barcode scan dialog, test records
ATS5.Infrastructure.LegacyAdapters    adapters over legacy DLLs (ATSCommon/ATSCore/ATSModel/MES/AutoTest)
ATS5.Tests                           xUnit tests over application and module boundaries
```

Dependency direction: `Wpf → Modules → Application ← LegacyAdapters`.
Legacy types never leak into `Application`, so the domain stays testable without hardware.

| Project | Responsibility | Notable dependencies |
| --- | --- | --- |
| `ATS5.Application` | Use cases, DTOs, ports | none |
| `ATS5.Wpf.Core` | Shared WPF infrastructure | Prism.Wpf |
| `ATS5.Modules.*` | Feature modules (MVVM) | Prism.Wpf, HandyControl |
| `ATS5.Infrastructure.LegacyAdapters` | Adapters for legacy assemblies | SQLite, Dapper, log4net, Newtonsoft.Json |
| `ATS5.Wpf` | Composition root / shell | Prism.DryIoc, HandyControl |

## Tech stack

- **.NET Framework 4.6.1**, C# with `Nullable` enabled, `LangVersion=latest`
- **WPF + Prism 8.1 (DryIoc)** for modularity, regions and navigation
- **HandyControl 3.5** for controls and theming
- **xUnit 2.9** for tests (`net472`)
- **SQLite + Dapper**, **log4net**, **Newtonsoft.Json** (behind `LegacyAdapters`)

## Build

Prerequisites: Windows 10/11, Visual Studio 2022 or MSBuild 17, .NET Framework 4.6.1 Developer Pack.

```powershell
git clone https://github.com/qq344341396/ATS5.0.git
cd ATS5.0
msbuild ATS5.Wpf.sln /restore /p:Configuration=Debug
```

> **Legacy binaries are required for the full build.** `ATS5.Infrastructure.LegacyAdapters` and the
> WPF shell consume legacy assemblies (`ATSCommon.dll`, `ATSCore.dll`, `ATSModel.dll`, `ATSMes.dll`,
> `ATSAutoTest.dll`, `DeviceHelper.dll`, `AppDll/*`) from the legacy build output. They are not
> included in this repository: `ATS5.Application` and `ATS5.Wpf.Core` build on their own, the full
> solution needs the legacy artifacts in place.

## Tests

```powershell
# after building the solution, run the xUnit suite
vstest.console.exe ATS5.Tests\bin\Debug\net472\ATS5.Tests.dll
```

The suite targets application services and module boundaries (flow open/save validation, device
configuration, authority, manual MES upload result mapping) — deliberately hardware-free.

## Migration methodology

Everything in `docs/winform-to-wpf-migration/` is part of the deliverable, not an afterthought:

- **25 documents** — inventory, Prism architecture, flow-editor extension design, sample selection,
  full migration roadmap, wave execution plans and per-wave verification reports.
- **Waves with gates** — a wave closes only with automated evidence *and* a manual UI sign-off.
  Unclosed gates block the next wave instead of being silently waived.
- **Parallel inventory, centralized design** — UI / Core / Data / Logging / MES+Device+AutoTest /
  Process Editor are inventoried in parallel; architecture decisions are made in one place.
- **Parity over modernization** — every migrated screen carries a page-level parity checklist
  against the original WinForms behavior.

## Status

| Phase | Scope | State |
| --- | --- | --- |
| Wave 0–1 | build/test/logging baseline | done |
| Wave 2 | sample parity: data query, flow editor, manual MES upload | automated gates done, manual sign-off pending |
| Wave 3 | WP-06 authority, WP-07 device config, WP-08 product-test shell | code-complete and reviewed, manual sign-off pending |
| Wave 4 | full migration | not started (blocked by gates above) |

High-risk modules — `ProductTest`, `ATS_Mes`, `ATSAutoTest`, `ATSDevice` — are migrated one wave at a
time and are explicitly *not* part of the current scope.

## Repository layout

```text
docs/winform-to-wpf-migration/   migration roadmap, wave plans, verification reports
ATS5.Application/                use-case layer
ATS5.Modules.*/                  feature modules
ATS5.Infrastructure.LegacyAdapters/  legacy integration
ATS5.Wpf/  ATS5.Wpf.Core/        WPF shell and shared UI
ATS5.Tests/                      xUnit test suite
```

## License and reuse

No license file is provided yet. The code is published for demonstration and portfolio purposes;
please contact the author before reusing it commercially.

## 中文简介

ATS 5.0 是面向汽车电子产线 EOL（下线）测试的平台，正在把原有 WinForms 系统按 Wave 分批迁移到
WPF + Prism 分层架构，验收标准是原系统行为而不是"现代化"效果。仓库包含 WPF 目标工程与 25 篇迁移文档
（盘点、架构、全量路线图、逐 Wave 验证报告）。
