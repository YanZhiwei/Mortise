<p align="center">
  <img src="logo.png" width="128" height="128" alt="Mortise logo" />
</p>

<h1 align="center">Mortise</h1>

<p align="center">
  <strong>面向无障碍树的 .NET UI 自动化框架</strong><br />
  录制一次元素，随时重新定位 — 同时覆盖桌面应用与浏览器。
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/Mortise.UiaAccessibility"><img src="https://img.shields.io/nuget/v/Mortise.UiaAccessibility?label=Mortise.UiaAccessibility&logo=nuget" alt="NuGet" /></a>
  <a href="https://www.nuget.org/packages/Mortise.Accessibility.Locator.Json"><img src="https://img.shields.io/nuget/v/Mortise.Accessibility.Locator.Json?label=Mortise.Accessibility.Locator.Json&logo=nuget" alt="NuGet" /></a>
  <a href="https://github.com/YanZhiwei/Mortise.Automation.Framework/actions/workflows/dotnet.yml"><img src="https://github.com/YanZhiwei/Mortise.Automation.Framework/actions/workflows/dotnet.yml/badge.svg?branch=dev" alt="Build" /></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4" alt=".NET 8" />
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

> **状态：Alpha（0.0.1）。** UIA、定位器与高亮链路目前已经可用；Chromium Provider 与 Linux 支持仍在开发中。公开 API 可能在不同 Alpha 版本之间发生变化。

## 为什么选择 Mortise

大多数 UI 自动化从固定坐标或浏览器 DOM 选择器开始。这两者都很容易失效：窗口移动、DPI 缩放变化、组件重新渲染，或者页面被多套了一层 iframe。

Mortise 以无障碍树（accessibility tree）为准绳，整个过程分为五步：

1. **探测** — 通过平台无障碍 Provider 获取屏幕坐标下的元素。
2. **录制** — 保存目标元素及其祖先组件链（名称、控件类型、AutomationId、类名、对话框/密码标记）。
3. **存储** — 将组件链序列化为可移植的 JSON 定位器。
4. **解析** — 在运行中的应用里按同一条路径重新找到元素。
5. **高亮或操作** — 在元素周围绘制高亮框，或调用组件动作。

框架名称来自 **榫卯** —— 不用钉子也能把构件严丝合缝地连接起来。Mortise 也遵循同样的思路：用一组小而明确的构件，把不同平台的自动化能力拼装在一起。

## 特性

- **Provider 架构** — 与平台无关的核心模型（`Accessible`、`AccessibleComponent`、`AccessibleDetector`），可挂接 UIA、浏览器等实现。
- **Windows UIA** — 基于 [FlaUI](https://github.com/FlaUI/FlaUI) UIA3，支持屏幕取点、控件类型映射、元素路径录制与回放。
- **应用级探测器** — 可接入内置的微信探测器，也可以实现自己的 `IUiaAccessibleDetector`。
- **定位器存储** — 通过 `IAccessibleLocatorStorage` 对 `.locator` JSON 文件进行增删改查与保存/加载。
- **元素高亮** — 在 Windows 上为目标元素绘制边框与标签。
- **浏览器抽象** — 对浏览器、页面、iframe、DOM 坐标建模，支持多显示器、混合 DPI 下的屏幕坐标与 CSS 像素互转。
- **依赖注入优先** — 所有服务通过 `IServiceCollection` 注册。
- **现代 .NET** — .NET 8、启用 nullable、NuGet 包带 SourceLink。

## 工作原理

```mermaid
flowchart LR
    App["自动化代码"] --> Core["无障碍抽象层"]
    Core --> UIA["UIA Provider<br/>(FlaUI UIA3)"]
    UIA --> WeChat["微信探测器"]
    Core --> Chromium["Chromium Provider<br/>(预览)"]
    Chromium --> Browser["浏览器抽象"]
    Browser --> Platform["Browser.Platform.Windows"]
    Core --> Locator["Locator.Json"]
    Core --> Highlighter["Highlighter.Windows"]
```

一次录制得到的是**组件栈**：从顶层窗口一直到目标元素。解析定位器时，Mortise 会沿同一路径逐级匹配 AutomationId、类名、名称、控件类型以及对话框/密码状态。

## NuGet 包

| 包 | 目标框架 | 用途 | 状态 |
| --- | --- | --- | --- |
| [`Mortise.Accessibility.Abstractions`](https://www.nuget.org/packages/Mortise.Accessibility.Abstractions) | `net8.0` | 核心无障碍模型与探测器契约 | Alpha |
| [`Mortise.UiaAccessibility`](https://www.nuget.org/packages/Mortise.UiaAccessibility) | `net8.0-windows` | 基于 FlaUI 的 UIA3 Provider | Alpha |
| [`Mortise.UiaAccessibility.WeChat`](https://www.nuget.org/packages/Mortise.UiaAccessibility.WeChat) | `net8.0-windows` | 微信专用元素探测器 | Preview |
| [`Mortise.Accessibility.Locator.Abstractions`](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Abstractions) | `net8.0` | 定位器存储契约 | Alpha |
| [`Mortise.Accessibility.Locator.Json`](https://www.nuget.org/packages/Mortise.Accessibility.Locator.Json) | `net8.0` | JSON `.locator` 文件存储 | Alpha |
| [`Mortise.Accessibility.Highlighter.Abstractions`](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Abstractions) | `net8.0` | 高亮覆盖层契约 | Alpha |
| [`Mortise.Accessibility.Highlighter.Windows`](https://www.nuget.org/packages/Mortise.Accessibility.Highlighter.Windows) | `net8.0-windows` | Windows 边框/标签高亮 | Alpha |
| [`Mortise.BrowserAccessibility`](https://www.nuget.org/packages/Mortise.BrowserAccessibility) | `net8.0` | 浏览器、页面与 DOM 抽象 | Preview |
| [`Mortise.ChromiumAccessibility`](https://www.nuget.org/packages/Mortise.ChromiumAccessibility) | `net8.0` | Chrome/Edge Provider | Scaffold |
| [`Mortise.Browser.Platform.Windows`](https://www.nuget.org/packages/Mortise.Browser.Platform.Windows) | `net8.0-windows` | 屏幕坐标 ↔ CSS 像素映射 | Preview |
| [`Mortise.Browser.Platform.Linux`](https://www.nuget.org/packages/Mortise.Browser.Platform.Linux) | `net8.0` | Linux 系统交互 | Scaffold |

*Alpha*：可用并持续演进；*Preview*：接口已定义但实现尚不完整；*Scaffold*：目前只有脚手架。

## 环境要求

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- UIA 与高亮相关的包需要 Windows 10/11
- UI 测试需要可交互的桌面会话（部分测试会操作计算器或微信）

## 快速开始

### 安装

```bash
dotnet add package Mortise.UiaAccessibility --prerelease
dotnet add package Mortise.UiaAccessibility.WeChat --prerelease
dotnet add package Mortise.Accessibility.Locator.Json --prerelease
dotnet add package Mortise.Accessibility.Highlighter.Windows --prerelease
```

### 录制并重新定位 UIA 元素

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

// 从桌面取一个元素，并录制它的祖先组件链。
var element = detector.DesktopElement.FindFirstDescendant(cf => cf.ByName("1"))
    ?? throw new InvalidOperationException("未找到元素。");

accessible.Record(element);
Console.WriteLine(accessible.UniqueId); // 例如 "num1Button"

// 后续运行时，按录制的路径重新定位并操作元素。
var found = accessible.FindComponent(accessible) as UiaAccessibleComponent;
found?.Click();
```

### 将定位器持久化为 JSON

```csharp
using Mortise.Accessibility.Locator.Abstractions;
using Mortise.Accessibility.Locator.Json.Extensions;
using Mortise.UiaAccessibility.Converters;

services.AddJsonLocator(
    options => options.UseLocalStorage(),
    [new UiaAccessibleConverter(), new UiaAccessibleComponentConverter()]);

var storage = provider.GetRequiredService<IAccessibleLocatorStorage>();

storage.Add(accessible);
storage.Save(); // 写出 <FileName>.locator 文件

// 下一次运行时：
storage.Load();
var saved = storage.AccessibleDict["CalculatorApp"].First();
```

默认情况下，定位器文件写入应用目录下的 `.locators` 文件夹。可以通过 `JsonLocatorStorageOptions` 覆盖 `AppData` 与 `Encoding`。

### 高亮元素

```csharp
using Mortise.Accessibility.Highlighter.Abstractions;
using Mortise.Accessibility.Highlighter.Windows;

IHighlightRectangle highlight = new WindowsHighlightRectangle();
highlight.SetLocation(found!.BoundingRectangle, found.Name);
highlight.Hide();
highlight.Close();
```

### 浏览器支持（预览）

`Mortise.BrowserAccessibility` 定义了面向浏览器的契约：

- `IBrowserAccessibleContext` — 浏览器进程、窗口/页面矩形、最大化/最小化。
- `IBrowserAccessibleAction` — 页面集合、活动页面、按标题/URL 查找、关闭。
- `IPageAccessibleAction` — 激活、导航、前进/后退、刷新、注入脚本、`ElementFromPointAsync`。
- `Mortise.Browser.Platform.Windows` — 屏幕坐标与 CSS 像素互转，包含 DPI 缩放与多显示器偏移处理。

`Mortise.ChromiumAccessibility` 目前包含探测器与配置管线；启动/附加浏览器以及 DOM 操作仍在实现中，请关注仓库进展。

## 路线图

- 完成 Chromium Provider（Chrome 与 Edge）的真实页面与 DOM 操作。
- 实现 `Mortise.Browser.Platform.Linux`。
- 增加更多应用级探测器。
- 实现预留的 Java 无障碍 Provider。
- 提供交互式定位器录制/检查工具。

## 从源码构建

```bash
git clone https://github.com/YanZhiwei/Mortise.Automation.Framework.git
cd Mortise.Automation.Framework
dotnet restore Mortise.sln
dotnet build Mortise.sln -c Release
dotnet test Mortise.sln -c Release
```

默认分支为 `dev`，构建状态由 [Build workflow](https://github.com/YanZhiwei/Mortise.Automation.Framework/actions/workflows/dotnet.yml) 校验。

### 仓库结构

```text
src/
  Mortise.Accessibility.Abstractions/          核心模型、探测器、控件类型
  Mortise.Accessibility.Locator.Abstractions/  定位器存储契约
  Mortise.Accessibility.Locator.Json/          JSON 定位器存储
  Mortise.Accessibility.Highlighter.*/         高亮契约与 Windows 覆盖层
  UIA/
    Mortise.UIAAccessibility/                  FlaUI UIA3 Provider
    Mortise.UiaAccessibility.WeChat/           微信探测器
  Browser/
    Mortise.BrowserAccessibility/              浏览器、页面、Frame 与 DOM 抽象
    Mortise.ChromiumAccessibility/             Chrome/Edge Provider
    Mortise.Browser.Platform.*/                坐标映射所需的系统交互
test/
  Mortise.UiaAccessibilityTests/               UIA 集成测试
  Mortise.Accessibility.Locator.JsonTests/     定位器存储测试
```

## 参与贡献

欢迎提交 Issue 与 Pull Request。请将改动提交到 `dev` 分支，并确保解决方案可以正常构建。较大的改动建议先开 Issue 讨论设计。

## 许可证

[MIT](LICENSE.txt)

## 致谢

- [FlaUI](https://github.com/FlaUI/FlaUI) — Windows Provider 背后的 UIA3 互操作库。
- Tenon 系列库 — 各包共用的基础工具。
