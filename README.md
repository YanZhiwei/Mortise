<p align="center">
  <img src="logo.png" alt="Mortise logo" width="140" />
</p>

<h1 align="center">Mortise</h1>

<p align="center">
  基于无障碍树（Accessibility Tree）的 .NET UI 自动化框架
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/Mortise.UiaAccessibility"><img src="https://img.shields.io/nuget/vpre/Mortise.UiaAccessibility?label=nuget&color=004880" alt="NuGet" /></a>
  <a href="https://github.com/YanZhiwei/Mortise/actions/workflows/dotnet.yml"><img src="https://github.com/YanZhiwei/Mortise/actions/workflows/dotnet.yml/badge.svg?branch=dev" alt="Build" /></a>
  <img src="https://img.shields.io/github/license/YanZhiwei/Mortise" alt="License" />
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4" alt=".NET 8" />
</p>

<p align="center">
  <b>简体中文</b> · <a href="README.en.md">English</a>
</p>

> **项目状态：早期预览（0.0.1-alpha）**。Windows 桌面 UIA 能力已经可用；浏览器与跨平台模块仍在建设中，公开 API 可能随版本调整。

## 简介

Mortise（榫卯）用**结构**而不是坐标把自动化与应用程序连接起来。

大多数 UI 自动化脚本依赖屏幕坐标、截图比对或固定的控件路径，界面一变就容易失效。Mortise 走的是另一条路：读取操作系统暴露的**无障碍树**，把「一个控件及其祖先链」记录成可读、可持久化的定位文件（`.locator`），下次运行再按结构把同一个控件找回来。

它提供两层能力：

- **桌面应用**：基于 Windows UI Automation（UIA3 / FlaUI）的控件录制、标识生成、JSON 持久化与重新定位；
- **浏览器**：统一的浏览器 / 页面 / 坐标转换抽象，为后续 Chromium 深度集成预留接口（当前为预览骨架）。

## 特性

- **元素录制**：从屏幕坐标命中 UIA 元素，并自动向上采集到顶层窗口的完整父链。
- **稳定标识**：按 `AutomationId` → `Name` → `ClassName`（未知控件类型时）→ `ControlType` 的优先级生成 `UniqueId`。
- **结构化重定位**：用 `Id`、`ClassName`、`Name`、`IsDialog`、`IsPassword`、`ControlType` 组合条件重新查找控件，不依赖坐标。
- **JSON 持久化**：每个进程一个 `.locator` 文件，可读、可版本管理、可人工审查。
- **可插拔检测器**：通过 `IUiaAccessibleDetector`、`IAccessibleDescriptor` 和 `AccessiblePriority` 适配有特殊无障碍结构的应用，并提供独立的微信适配包。
- **依赖注入优先**：`AddUiaAccessible`、`AddJsonLocator`、`AddChromiumAccessible` 一行接入 `Microsoft.Extensions.DependencyInjection`。
- **高亮反馈**：Windows 下的矩形高亮层，便于调试定位结果。
- **浏览器抽象（预览）**：页面导航、前进后退、刷新、脚本注入、按坐标取 DOM，以及屏幕坐标与 Web 坐标的转换。

## 架构

```mermaid
flowchart LR
    subgraph Desktop["桌面应用（Windows）"]
        UIA["Mortise.UiaAccessibility<br/>FlaUI / UIA3"]
        WeChat["Mortise.UiaAccessibility.WeChat"]
    end

    subgraph Browser["浏览器（预览）"]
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

## 包一览

| Package | Target | 说明 |
| --- | --- | --- |
| [Mortise.Accessibility.Abstractions](https://www.nuget.org/packages/Mortise.Accessibility.Abstractions) | `net8.0` | 核心抽象：`Accessible`、`AccessibleComponent`、`AccessibleDetector` |
| [Mortise.UiaAccessibility](https://www.nuget.org/packages/Mortise.UiaAccessibility) | `net8.0-windows` | Windows UIA3 实现（基于 FlaUI）及 JSON 转换器 |
| [Mortise.UiaAccessibility.WeChat](https://www.nuget.org/packages/Mortise.UiaAccessibility.WeChat) | `net8.0-windows` | 微信专用元素检测器 |
| [Mortise.Accessibility.Locator.Abstractions](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Abstractions) | `net8.0` | 定位存储契约 |
| [Mortise.Accessibility.Locator.Json](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Json) | `net8.0` | JSON `.locator` 存储实现 |
| [Mortise.Accessibility.Highlighter.Abstractions](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Abstractions) | `net8.0` | 高亮矩形契约 |
| [Mortise.Accessibility.Highlighter.Windows](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Windows) | `net8.0-windows` | Windows 高亮层（WinForms） |
| [Mortise.BrowserAccessibility](https://www.nuget.org/packages/Mortise.BrowserAccessibility) | `net8.0` | 浏览器 / 页面操作抽象 |
| [Mortise.ChromiumAccessibility](https://www.nuget.org/packages/Mortise.ChromiumAccessibility) | `net8.0` | Chromium 实现（预览） |
| [Mortise.Browser.Platform](https://www.nuget.org/packages/Mortise.Browser.Platform) | `net8.0` | 平台交互契约 |
| [Mortise.Browser.Platform.Windows](https://www.nuget.org/packages/Mortise.Browser.Platform.Windows) | `net8.0-windows` | Windows 平台实现（窗口、DPI、坐标转换） |
| [Mortise.Browser.Platform.Linux](https://www.nuget.org/packages/Mortise.Browser.Platform.Linux) | `net8.0` | Linux 平台占位 |

## 环境要求

- .NET SDK 8.0 或更高版本（构建）
- Windows 10 / 11（UIA、WinForms 高亮与微信适配）
- 浏览器模块目前仅面向 Windows 实现，Linux 项目为占位

## 快速开始

### 1. 安装

```bash
dotnet add package Mortise.UiaAccessibility --prerelease
dotnet add package Mortise.Accessibility.Locator.Json --prerelease
```

### 2. 录制并持久化一个控件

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
services.AddUiaAccessible(_ => { /* 在这里注册应用专用检测器（可选） */ });
services.AddJsonLocator(
    options => options.UseLocalStorage(),
    [new UiaAccessibleConverter(), new UiaAccessibleComponentConverter()]);

await using var provider = services.BuildServiceProvider();
var accessible = provider.GetRequiredService<Accessible>();
var locators = provider.GetRequiredService<IAccessibleLocatorStorage>();

// 1. 抓取鼠标位置下的控件（例如计算器的 “1” 按钮）。
var component = accessible.Detector.FromPoint(new Point(120, 640));
if (component is null) return;

accessible.Record(component.NativeElement);      // 采集控件到窗口的父链
Console.WriteLine(accessible.UniqueId);          // 例如 num1Button

// 2. 持久化到 .locators/{FileName}.locator。
locators.Add(accessible);
locators.Save();

// 3. 之后重新加载，并用当前进程中的 Detector 重新定位。
locators.Load();
var template = locators.AccessibleDict.Values.SelectMany(c => c).First();
var live = accessible.FindComponent(template);   // 目标应用需保持运行

if (live is UiaAccessibleComponent button)
    button.Click();
```

> `AddJsonLocator` 只有在回调中调用 `options.UseLocalStorage()` 后才会注册 `IAccessibleLocatorStorage`。默认目录是 `AppContext.BaseDirectory/.locators`，可通过 `options.AppData` 修改。
>
> 录制与反序列化使用 `UiaAccessibleConverter` / `UiaAccessibleComponentConverter` 保留 `UiaAccessible` 的具体类型；定位时请使用由 DI 创建的 `Accessible` 实例（示例中的 `accessible`）作为解析器。

### 3. 生成的定位文件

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

文件按进程名分组保存，一个进程对应一个 `.locator`。`components` 记录从窗口到目标控件的层级链，定位时逐层匹配，不需要截图或固定屏幕坐标。

## 核心概念

| 类型 | 作用 |
| --- | --- |
| `Accessible` | 一次元素录制的聚合根，保存进程名、Provider、平台、版本与组件链 |
| `AccessibleComponent` | 控件快照：名称、控件类型、AutomationId、矩形、密码 / 对话框标记等 |
| `AccessibleComponentStack` | 去重的祖先链容器，避免重复控件造成死循环 |
| `AccessibleDetector` | 按坐标命中元素并将其转换为 `AccessibleComponent` |
| `AccessiblePriority` | 多个检测器之间的优先级（`Lowest` ~ `Highest`） |
| `IAccessibleDescriptor` | 声明检测器支持的进程名，用于按应用路由 |
| `IAccessibleLocatorStorage` | 定位记录的增删改查与加载 / 保存契约 |
| `IHighlightRectangle` | 高亮矩形的显示、隐藏与关闭 |

## 工作原理

1. **命中**：`AccessibleDetector.FromPoint` 调用 UIA 的 `FromPoint`，拿到屏幕坐标下的 `AutomationElement`。
2. **录制**：`UiaAccessible.Record` 从命中元素向上遍历父链直到桌面，生成去重后的 `Components` 和 `UniqueId`。
3. **持久化**：`JsonAccessibleLocatorStorage` 把记录序列化为 `{FileName}.locator`。
4. **重定位**：`Accessible.FindComponent` 用记录中的属性构造 `AndCondition`，在目标应用窗口中重新查找控件。
5. **操作**：`UiaAccessibleComponent.Click` 通过保存的原生 `AutomationElement` 执行交互。

## 适配自定义应用

有些应用的无障碍树并不直接暴露业务控件（例如微信），需要自定义检测器把 UIA 命中的元素修正为真正想操作的元素。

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
        // 在这里把命中元素修正为业务上有意义的元素。
        return hoveredElement;
    }
}

public sealed class MyAppOptionsExtension : IUiaAccessibleOptionsExtension
{
    public void AddAccessible(IServiceCollection services)
        => services.AddSingleton<IUiaAccessibleDetector, MyAppDetector>();
}

// 注册：
services.AddUiaAccessible(options =>
{
    options.RegisterAccessible(new MyAppOptionsExtension());
});
```

也可以直接使用内置的微信适配：

```bash
dotnet add package Mortise.UiaAccessibility.WeChat --prerelease
```

```csharp
services.AddUiaAccessible(options => options.AddWeChatAccessible());
```

## 浏览器自动化（预览）

浏览器模块把「浏览器实例 → 页面 → DOM 元素」抽象成与桌面一致的模型，并提供屏幕坐标与 Web 坐标的双向转换。当前已定义 API，Chromium 的具体实现仍在建设中。

| 接口 | 职责 |
| --- | --- |
| `BrowserAccessible` | `AttachTo(location, process)` 附着到运行中的浏览器页面 |
| `IBrowserAccessibleAction` | 浏览器实例：枚举 / 新建 / 激活页面、关闭浏览器 |
| `IPageAccessibleAction` | 页面操作：导航、前进、后退、刷新、注入脚本、按坐标取 DOM |
| `ISystemInteraction` | 获取窗口句柄 / 进程，屏幕坐标与 Web 坐标互转 |
| `WindowsSystemInteraction` | Windows 实现，处理 DPI 缩放与多显示器坐标 |

> **当前限制**：`ChromiumAccessible.Record`、`FindComponent`、`LaunchAsync`、`AttachTo` 尚未实现；`Mortise.Browser.Platform.Linux` 为空壳。请勿在生产环境依赖这些接口。

## 构建与测试

```bash
git clone https://github.com/YanZhiwei/Mortise.git
cd Mortise
dotnet restore
dotnet build Mortise.sln
```

UIA 相关测试依赖 Windows 桌面环境与计算器应用；CI 当前只执行构建。

## 路线图

- 完善 Chromium 模块：启动 / 附着、页面生命周期、脚本注入与 `elementFromPoint`
- 浏览器元素录制，并复用 `.locator` 持久化与重定位
- 异步 UIA 检测（`FromPointAsync`）
- 更多 Provider（如 Java / 跨平台无障碍桥）
- 更完整的自动化测试与文档示例

## 贡献

欢迎提交 Issue 和 Pull Request。开发分支为 `dev`，提交前请确保：

1. `dotnet build Mortise.sln` 通过；
2. 新代码遵循现有分层（Abstractions / Provider / Platform / Storage）与命名风格；
3. 涉及公开 API 的改动附带说明或示例。

## 许可证

本项目基于 [MIT License](LICENSE.txt) 开源。

## 致谢

- [FlaUI](https://github.com/FlaUI/FlaUI)：可靠的 .NET UIA 封装。
- [Tenon](https://github.com/YanZhiwei/Tenon)：序列化、对象映射与 Windows 平台工具。
- 以及所有使用、反馈和贡献 Mortise 的开发者。
