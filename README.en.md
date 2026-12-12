<p align="center">
  <img src="logo.png" width="128" height="128" alt="Mortise logo" />
</p>

<h1 align="center">Mortise</h1>

<p align="center">
  <strong>Accessibility-first UI automation for .NET</strong><br />
  Record an element once, resolve it again — across desktop apps and browsers.
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/Mortise.UiaAccessibility"><img src="https://img.shields.io/nuget/v/Mortise.UiaAccessibility?label=Mortise.UiaAccessibility&logo=nuget" alt="NuGet" /></a>
  <a href="https://www.nuget.org/packages/Mortise.Accessibility.Locator.Json"><img src="https://img.shields.io/nuget/v/Mortise.Accessibility.Locator.Json?label=Mortise.Accessibility.Locator.Json&logo=nuget" alt="NuGet" /></a>
  <a href="https://github.com/YanZhiwei/Mortise.Automation.Framework/actions/workflows/dotnet.yml"><img src="https://github.com/YanZhiwei/Mortise.Automation.Framework/actions/workflows/dotnet.yml/badge.svg?branch=dev" alt="Build" /></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4" alt=".NET 8" />
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

> **Status: alpha (0.0.1).** The UIA, locator and highlighter paths are usable today. The Chromium
> provider and Linux support are still under construction. Public APIs may change between alpha
> builds.

## Why Mortise

Most UI automation starts with fixed coordinates or browser DOM selectors. Both break easily: the
window moves, the DPI scale changes, a component is re-rendered, or the page is wrapped in another
iframe.

Mortise takes the accessibility tree as the source of truth. It can:

1. **Detect** an element under a screen point through a platform accessibility provider.
2. **Record** the element together with its ancestor component chain (name, control type, automation
   id, class name, dialog/password flags).
3. **Store** that chain as a portable locator in JSON.
4. **Resolve** the locator against the live application to get the element back.
5. **Highlight or act on** the element — draw an overlay or invoke a component action.

The name comes from *榫卯* (sǔnmǎo), the traditional Chinese joinery that holds parts together without
nails. The framework follows the same idea: small, well-defined pieces that fit together.

## Features

- **Provider-based architecture** — a provider-agnostic core (`Accessible`, `AccessibleComponent`,
  `AccessibleDetector`) with UIA and browser implementations.
- **UIA on Windows** — built on [FlaUI](https://github.com/FlaUI/FlaUI) UIA3, including hit-testing
  from a screen point, control-type mapping, recording and replaying element paths.
- **Application-specific detectors** — plug in strategies such as the bundled WeChat detector, or
  write your own `IUiaAccessibleDetector`.
- **Locator storage** — save, load, query and update `.locator` JSON files with
  `IAccessibleLocatorStorage`.
- **Element highlighter** — draw a border and label around the matched element on Windows.
- **Browser abstractions** — model browsers, pages, iframes and DOM points; map screen coordinates
  to CSS pixels on multi-monitor, mixed-DPI desktops.
- **Dependency-injection first** — register everything through `IServiceCollection`.
- **Modern .NET** — .NET 8, nullable enabled, source-linked NuGet packages.

## How it works

```mermaid
flowchart LR
    App["Automation code"] --> Core["Accessibility abstractions"]
    Core --> UIA["UIA provider<br/>(FlaUI UIA3)"]
    UIA --> WeChat["WeChat detector"]
    Core --> Chromium["Chromium provider<br/>(preview)"]
    Chromium --> Browser["Browser abstractions"]
    Browser --> Platform["Browser.Platform.Windows"]
    Core --> Locator["Locator.Json"]
    Core --> Highlighter["Highlighter.Windows"]
```

A recorded element is a **stack of components**, from the top-level window down to the target. When
the locator is resolved, Mortise walks the same path and matches each level by automation id, class
name, name, control type and dialog/password state.

## Packages

| Package | Target | Purpose | State |
| --- | --- | --- | --- |
| [`Mortise.Accessibility.Abstractions`](https://www.nuget.org/packages/Mortise.Accessibility.Abstractions) | `net8.0` | Core accessibility model and detector contracts | Alpha |
| [`Mortise.UiaAccessibility`](https://www.nuget.org/packages/Mortise.UiaAccessibility) | `net8.0-windows` | UIA3 provider built on FlaUI | Alpha |
| [`Mortise.UiaAccessibility.WeChat`](https://www.nuget.org/packages/Mortise.UiaAccessibility.WeChat) | `net8.0-windows` | WeChat-specific element detector | Preview |
| [`Mortise.Accessibility.Locator.Abstractions`](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Abstractions) | `net8.0` | Locator storage contracts | Alpha |
| [`Mortise.Accessibility.Locator.Json`](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Json) | `net8.0` | JSON `.locator` file storage | Alpha |
| [`Mortise.Accessibility.Highlighter.Abstractions`](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Abstractions) | `net8.0` | Highlight overlay contracts | Alpha |
| [`Mortise.Accessibility.Highlighter.Windows`](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Windows) | `net8.0-windows` | Windows border/label overlay | Alpha |
| [`Mortise.BrowserAccessibility`](https://www.nuget.org/packages/Mortise.BrowserAccessibility) | `net8.0` | Browser, page and DOM abstractions | Preview |
| [`Mortise.ChromiumAccessibility`](https://www.nuget.org/packages/Mortise.ChromiumAccessibility) | `net8.0` | Chrome/Edge provider | Scaffold |
| [`Mortise.Browser.Platform.Windows`](https://www.nuget.org/packages/Mortise.Browser.Platform.Windows) | `net8.0-windows` | Screen ↔ CSS pixel mapping | Preview |
| [`Mortise.Browser.Platform.Linux`](https://www.nuget.org/packages/Mortise.Browser.Platform.Linux) | `net8.0` | Linux system interaction | Scaffold |

*Alpha* means usable and evolving. *Preview* means the API surface exists but behavior is
incomplete. *Scaffold* means placeholders only.

## Requirements

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Windows 10/11 for the UIA and highlighter packages
- An interactive desktop session for UI tests (some tests drive Calculator or WeChat)

## Getting started

### Install

```bash
dotnet add package Mortise.UiaAccessibility --prerelease
dotnet add package Mortise.UiaAccessibility.WeChat --prerelease
dotnet add package Mortise.Accessibility.Locator.Json --prerelease
dotnet add package Mortise.Accessibility.Highlighter.Windows --prerelease
```

### Record and resolve a UIA element

```csharp
using Microsoft.Extensions.DependencyInjection;
using Mortise.Accessibility.Abstractions;
using Mortise.UiaAccessibility;
using Mortise.UiaAccessibility.Extensions;
using Mortise.UiaAccessibility.WeChat.Configurations;

var services = new ServiceCollection();
services.AddUiaAccessible(options => options.AddWeChatAccessible());
using var provider = services.BuildServiceProvider();

var accessible = provider.GetRequiredService<Accessible>();
var detector = (UiaAccessibleDetector)accessible.Detector;

// Pick an element from the desktop and record its ancestor chain.
var element = detector.DesktopElement.FindFirstDescendant(cf => cf.ByName("1"))
    ?? throw new InvalidOperationException("Element not found.");

accessible.Record(element);
Console.WriteLine(accessible.UniqueId); // e.g. "num1Button"

// Later, resolve the recorded path and interact with it.
var found = accessible.FindComponent(accessible) as UiaAccessibleComponent;
found?.Click();
```

### Persist locators as JSON

```csharp
using Mortise.Accessibility.Locator.Abstractions;
using Mortise.Accessibility.Locator.Json.Extensions;
using Mortise.UiaAccessibility.Converters;

services.AddJsonLocator(
    options => options.UseLocalStorage(),
    [new UiaAccessibleConverter(), new UiaAccessibleComponentConverter()]);

var storage = provider.GetRequiredService<IAccessibleLocatorStorage>();

storage.Add(accessible);
storage.Save(); // writes <FileName>.locator files

// In another run:
storage.Load();
var saved = storage.AccessibleDict["CalculatorApp"].First();
```

By default, locator files are written to `.locators` next to the application. Override `AppData` and
`Encoding` through `JsonLocatorStorageOptions`.

### Highlight an element

```csharp
using Mortise.Accessibility.Highlighter.Abstractions;
using Mortise.Accessibility.Highlighter.Windows;

IHighlightRectangle highlight = new WindowsHighlightRectangle();
highlight.SetLocation(found!.BoundingRectangle, found.Name);
highlight.Hide();
highlight.Close();
```

### Browser support (preview)

`Mortise.BrowserAccessibility` defines the browser-facing contracts:

- `IBrowserAccessibleContext` — running browser processes, window/page rectangles, maximize/minimize.
- `IBrowserAccessibleAction` — pages, active page, lookup by title/URL, close.
- `IPageAccessibleAction` — activate, navigate, go back/forward, reload, inject script,
  `ElementFromPointAsync`.
- `Mortise.Browser.Platform.Windows` — convert screen points to CSS pixels and back, including DPI
  scaling and multi-monitor offsets.

The Chromium implementation (`Mortise.ChromiumAccessibility`) currently contains the detector and
option plumbing; launch/attach and DOM actions are still being implemented. Follow the repository for
progress.

## Roadmap

- Complete the Chromium provider (Chrome and Edge) with real page and DOM actions.
- Implement `Mortise.Browser.Platform.Linux`.
- Add more application-specific detectors.
- Implement the reserved Java accessibility provider.
- Add an inspector/recorder tool for building locators interactively.

## Building from source

```bash
git clone https://github.com/YanZhiwei/Mortise.Automation.Framework.git
cd Mortise.Automation.Framework
dotnet restore Mortise.sln
dotnet build Mortise.sln -c Release
dotnet test Mortise.sln -c Release
```

The default branch is `dev`. Builds are validated by the
[Build workflow](https://github.com/YanZhiwei/Mortise.Automation.Framework/actions/workflows/dotnet.yml).

### Repository layout

```text
src/
  Mortise.Accessibility.Abstractions/          Core model, detectors, control types
  Mortise.Accessibility.Locator.Abstractions/  Locator storage contracts
  Mortise.Accessibility.Locator.Json/          JSON locator storage
  Mortise.Accessibility.Highlighter.*/         Highlight overlay contracts and Windows overlay
  UIA/
    Mortise.UIAAccessibility/                  FlaUI UIA3 provider
    Mortise.UiaAccessibility.WeChat/           WeChat detector
  Browser/
    Mortise.BrowserAccessibility/              Browser, page, frame and DOM abstractions
    Mortise.ChromiumAccessibility/             Chrome/Edge provider
    Mortise.Browser.Platform.*/                OS interop for coordinate mapping
test/
  Mortise.UiaAccessibilityTests/               UIA integration tests
  Mortise.Accessibility.Locator.JsonTests/     Locator storage tests
```

## Contributing

Issues and pull requests are welcome. Please target the `dev` branch and make sure the solution still
builds. For larger changes, open an issue first so the design can be discussed.

## License

[MIT](LICENSE.txt)

## Acknowledgements

- [FlaUI](https://github.com/FlaUI/FlaUI) — the UIA3 interop that powers the Windows provider.
- The Tenon libraries — shared utilities used across the packages.
