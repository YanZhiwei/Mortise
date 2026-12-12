<p align="center">
  <img src="logo.png" alt="Mortise logo" width="140" />
</p>

<h1 align="center">Mortise</h1>

<p align="center">
  A .NET UI automation framework built on the accessibility tree
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/Mortise.UiaAccessibility"><img src="https://img.shields.io/nuget/vpre/Mortise.UiaAccessibility?label=nuget&color=004880" alt="NuGet" /></a>
  <a href="https://github.com/YanZhiwei/Mortise/actions/workflows/dotnet.yml"><img src="https://github.com/YanZhiwei/Mortise/actions/workflows/dotnet.yml/badge.svg?branch=dev" alt="Build" /></a>
  <img src="https://img.shields.io/github/license/YanZhiwei/Mortise" alt="License" />
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4" alt=".NET 8" />
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <b>English</b>
</p>

> **Status: early preview (0.0.1-alpha).** Windows desktop UIA support is usable today. Browser and cross-platform modules are still under construction, and public APIs may change between releases.

## Overview

Mortise (榫卯, a traditional Chinese joinery technique) connects automation to applications through **structure**, not coordinates.

Most UI automation scripts rely on screen positions, screenshot matching, or hard-coded control paths, so they break as soon as the interface changes. Mortise takes a different route: it reads the **accessibility tree** exposed by the operating system, records a control together with its ancestor chain as a readable, persistable locator file (`.locator`), and resolves the same control by structure on the next run.

The repository currently covers two layers:

- **Desktop applications**: control recording, stable identity generation, JSON persistence, and re-location on top of Windows UI Automation (UIA3 / FlaUI).
- **Browsers**: a unified abstraction for browser instances, pages, and coordinate conversion, preparing for deeper Chromium integration (the current implementation is a preview skeleton).

## Features

- **Element recording**: hit-test a UIA element from a screen point and collect its full ancestor chain up to the top-level window.
- **Stable identity**: generate `UniqueId` in the order `AutomationId` → `Name` → `ClassName` (for unknown control types) → `ControlType`.
- **Structural re-location**: find a control again by combining `Id`, `ClassName`, `Name`, `IsDialog`, `IsPassword`, and `ControlType`, without relying on coordinates.
- **JSON persistence**: one readable `.locator` file per process, suitable for version control and manual review.
- **Pluggable detectors**: adapt applications with unusual accessibility trees through `IUiaAccessibleDetector`, `IAccessibleDescriptor`, and `AccessiblePriority`; a dedicated WeChat adapter package is available.
- **Dependency-injection first**: `AddUiaAccessible`, `AddJsonLocator`, and `AddChromiumAccessible` plug into `Microsoft.Extensions.DependencyInjection`.
- **Visual feedback**: a Windows overlay highlighter for debugging location results.
- **Browser abstraction (preview)**: page navigation, back/forward, reload, script injection, DOM lookup by point, and screen ↔ web coordinate conversion.

## Architecture

```mermaid
flowchart LR
    subgraph Desktop["Desktop (Windows)"]
        UIA["Mortise.UiaAccessibility<br/>FlaUI / UIA3"]
        WeChat["Mortise.UiaAccessibility.WeChat"]
    end

    subgraph Browser["Browser (preview)"]
        BA["Mortise.BrowserAccessibility"]
        CA["Mortise.ChromiumAccessibility"]
        PW["Mortise.Browser.Platform.Windows"]
    end

    ABS["Mortise.Accessibility.Abstractions"]
    LOC["Mortise.Accessibility.Locator.Json"]
    HL["Mortise.Accessibility.Highlighter.Windows"]

    UIA --> ABS
    WeChat --> UIA
    BA --> ABS
    CA --> BA
    CA --> PW
    LOC --> ABS
    HL --> ABS
```

## Packages

| Package | Target | Description |
| --- | --- | --- |
| [Mortise.Accessibility.Abstractions](https://www.nuget.org/packages/Mortise.Accessibility.Abstractions) | `net8.0` | Core abstractions: `Accessible`, `AccessibleComponent`, `AccessibleDetector` |
| [Mortise.UiaAccessibility](https://www.nuget.org/packages/Mortise.UiaAccessibility) | `net8.0-windows` | Windows UIA3 implementation (FlaUI-based) and JSON converters |
| [Mortise.UiaAccessibility.WeChat](https://www.nuget.org/packages/Mortise.UiaAccessibility.WeChat) | `net8.0-windows` | Element detector specialized for WeChat |
| [Mortise.Accessibility.Locator.Abstractions](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Abstractions) | `net8.0` | Locator storage contract |
| [Mortise.Accessibility.Locator.Json](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Json) | `net8.0` | JSON `.locator` storage |
| [Mortise.Accessibility.Highlighter.Abstractions](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Abstractions) | `net8.0` | Highlight rectangle contract |
| [Mortise.Accessibility.Highlighter.Windows](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Windows) | `net8.0-windows` | Windows highlight overlay (WinForms) |
| [Mortise.BrowserAccessibility](https://www.nuget.org/packages/Mortise.BrowserAccessibility) | `net8.0` | Browser and page operation abstractions |
| [Mortise.ChromiumAccessibility](https://www.nuget.org/packages/Mortise.ChromiumAccessibility) | `net8.0` | Chromium implementation (preview) |
| [Mortise.Browser.Platform](https://www.nuget.org/packages/Mortise.Browser.Platform) | `net8.0` | Platform interop contract |
| [Mortise.Browser.Platform.Windows](https://www.nuget.org/packages/Mortise.Browser.Platform.Windows) | `net8.0-windows` | Windows implementation (windows, DPI, coordinates) |
| [Mortise.Browser.Platform.Linux](https://www.nuget.org/packages/Mortise.Browser.Platform.Linux) | `net8.0` | Linux placeholder |

## Requirements

- .NET SDK 8.0 or later (build)
- Windows 10 / 11 (UIA, WinForms highlighter, and the WeChat adapter)
- The browser module currently targets Windows; the Linux project is a placeholder

## Quick start

### 1. Install

```bash
dotnet add package Mortise.UiaAccessibility --prerelease
dotnet add package Mortise.Accessibility.Locator.Json --prerelease
```

### 2. Record and persist a control

```csharp
using System.Drawing;
using Microsoft.Extensions.DependencyInjection;
using Mortise.Accessibility.Abstractions;
using Mortise.Accessibility.Locator.Abstractions;
using Mortise.Accessibility.Locator.Json.Extensions;
using Mortise.UiaAccessibility;
using Mortise.UiaAccessibility.Converters;
using Mortise.UiaAccessibility.Extensions;

var services = new ServiceCollection();
services.AddUiaAccessible(_ => { /* register app-specific detectors here (optional) */ });
services.AddJsonLocator(
    options => options.UseLocalStorage(),
    [new UiaAccessibleConverter(), new UiaAccessibleComponentConverter()]);

await using var provider = services.BuildServiceProvider();
var accessible = provider.GetRequiredService<Accessible>();
var locators = provider.GetRequiredService<IAccessibleLocatorStorage>();

// 1. Capture the control under the cursor (for example, Calculator's "1" button).
var component = accessible.Detector.FromPoint(new Point(120, 640));
if (component is null) return;

accessible.Record(component.NativeElement);      // collect the ancestor chain
Console.WriteLine(accessible.UniqueId);          // e.g. num1Button

// 2. Persist it to .locators/{FileName}.locator.
locators.Add(accessible);
locators.Save();

// 3. Later, reload it and resolve the live element with the current detector.
locators.Load();
var template = locators.AccessibleDict.Values.SelectMany(c => c).First();
var live = accessible.FindComponent(template);   // the target app must be running

if (live is UiaAccessibleComponent button)
    button.Click();
```

> `AddJsonLocator` registers `IAccessibleLocatorStorage` only when `options.UseLocalStorage()` is called inside the callback. The default directory is `AppContext.BaseDirectory/.locators`; override it with `options.AppData`.
>
> `UiaAccessibleConverter` and `UiaAccessibleComponentConverter` preserve the concrete `UiaAccessible` types during serialization. Use the `Accessible` instance created by DI (the `accessible` variable above) as the resolver when locating elements.

### 3. The generated locator file

```json
{
  "uniqueId": "num1Button",
  "fileName": "CalculatorApp",
  "provider": "Uia",
  "platform": "Win32NT",
  "version": "3.0.0",
  "components": [
    {
      "className": "ApplicationFrameWindow",
      "name": "计算器",
      "controlType": "Window",
      "isDialog": false,
      "id": null,
      "isPassword": false
    },
    {
      "className": "Button",
      "name": "一",
      "controlType": "Button",
      "isDialog": false,
      "id": "num1Button",
      "isPassword": false
    }
  ]
}
```

> The UI strings above come from a Chinese Windows locale. Use the names your target application actually exposes.

Locators are grouped by process name, with one `.locator` file per process. The `components` array stores the chain from the top-level window down to the target control, so location is a structural match rather than a screenshot or a fixed screen position.

## Core concepts

| Type | Purpose |
| --- | --- |
| `Accessible` | Aggregate root of one recording: process name, provider, platform, version, and component chain |
| `AccessibleComponent` | Control snapshot: name, control type, automation id, bounds, password/dialog flags, and more |
| `AccessibleComponentStack` | De-duplicated ancestor chain that prevents cycles |
| `AccessibleDetector` | Hit-tests an element by point and converts it into an `AccessibleComponent` |
| `AccessiblePriority` | Priority between detectors (`Lowest` to `Highest`) |
| `IAccessibleDescriptor` | Declares the process names a detector supports, so lookups can be routed by application |
| `IAccessibleLocatorStorage` | CRUD plus load/save contract for locators |
| `IHighlightRectangle` | Show, hide, and close a highlight rectangle |

## How it works

1. **Hit test**: `AccessibleDetector.FromPoint` calls UIA `FromPoint` to obtain the `AutomationElement` at a screen position.
2. **Record**: `UiaAccessible.Record` walks parent elements up to the desktop, producing a de-duplicated `Components` chain and a `UniqueId`.
3. **Persist**: `JsonAccessibleLocatorStorage` serializes the record into `{FileName}.locator`.
4. **Re-locate**: `Accessible.FindComponent` builds an `AndCondition` from the recorded properties and searches the target application window again.
5. **Act**: `UiaAccessibleComponent.Click` performs interaction through the captured native `AutomationElement`.

## Adapting a custom application

Some applications do not expose their business controls directly in the accessibility tree (WeChat, for example). A custom detector can correct the UIA hit-test result into the element you actually want to operate.

```csharp
using System.Drawing;
using FlaUI.Core;
using FlaUI.Core.AutomationElements;
using Microsoft.Extensions.DependencyInjection;
using Mortise.Accessibility.Abstractions;
using Mortise.UiaAccessibility;

public sealed class MyAppDescriptor : IAccessibleDescriptor
{
    public string[] SupportedProcessNames { get; } = ["MyApp"];
    public string IdentityString => string.Join(",", SupportedProcessNames);
}

public sealed class MyAppDetector : IUiaAccessibleDetector
{
    public IAccessibleDescriptor Descriptor { get; } = new MyAppDescriptor();

    public AutomationElement? FromHoveredElement(
        Point location, AutomationElement hoveredElement, ITreeWalker treeWalker)
    {
        // Map the hit element to the element that makes sense for your app.
        return hoveredElement;
    }
}

public sealed class MyAppOptionsExtension : IUiaAccessibleOptionsExtension
{
    public void AddAccessible(IServiceCollection services)
        => services.AddSingleton<IUiaAccessibleDetector, MyAppDetector>();
}

// Registration:
services.AddUiaAccessible(options =>
{
    options.RegisterAccessible(new MyAppOptionsExtension());
});
```

Or use the built-in WeChat adapter directly:

```bash
dotnet add package Mortise.UiaAccessibility.WeChat --prerelease
```

```csharp
services.AddUiaAccessible(options => options.AddWeChatAccessible());
```

## Browser automation (preview)

The browser module models "browser instance → page → DOM element" consistently with the desktop side and provides bidirectional conversion between screen and web coordinates. The API surface exists today; the Chromium implementation is still being built.

| Interface | Responsibility |
| --- | --- |
| `BrowserAccessible` | `AttachTo(location, process)` attaches to a running browser page |
| `IBrowserAccessibleAction` | Browser instance: enumerate / create / activate pages, close the browser |
| `IPageAccessibleAction` | Page operations: navigation, forward/back, reload, script injection, DOM lookup by point |
| `ISystemInteraction` | Window handle / process lookup and screen ↔ web coordinate conversion |
| `WindowsSystemInteraction` | Windows implementation with DPI scaling and multi-monitor handling |

> **Current limitations**: `ChromiumAccessible.Record`, `FindComponent`, `LaunchAsync`, and `AttachTo` are not implemented yet, and `Mortise.Browser.Platform.Linux` is an empty shell. Do not depend on these APIs in production.

## Build and test

```bash
git clone https://github.com/YanZhiwei/Mortise.git
cd Mortise
dotnet restore
dotnet build Mortise.sln
```

The UIA tests require a Windows desktop and the Calculator app; CI currently runs the build only.

## Roadmap

- Complete the Chromium module: launch/attach, page lifecycle, script injection, and `elementFromPoint`
- Record browser elements and reuse `.locator` persistence and re-location
- Asynchronous UIA detection (`FromPointAsync`)
- More providers (for example Java or cross-platform accessibility bridges)
- Broader automated test coverage and documentation samples

## Contributing

Issues and pull requests are welcome. Development happens on the `dev` branch. Before submitting, please make sure that:

1. `dotnet build Mortise.sln` succeeds;
2. new code follows the existing layering (Abstractions / Provider / Platform / Storage) and naming style;
3. public API changes come with an explanation or an example.

## License

Mortise is released under the [MIT License](LICENSE.txt).

## Acknowledgements

- [FlaUI](https://github.com/FlaUI/FlaUI) for a dependable .NET wrapper over UIA.
- [Tenon](https://github.com/YanZhiwei/Tenon) for serialization, object mapping, and Windows platform utilities.
- Everyone who uses, reports issues against, and contributes to Mortise.
