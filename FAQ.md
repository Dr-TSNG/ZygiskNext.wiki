# 基础知识

## ZygiskNext 是什么？

ZygiskNext 的前身是 ZygiskOnKernelSU ，该项目的最初目的是为了以 Magisk 模块的形式在 KernelSU 中实现 Magisk 中的 Zygisk 功能，即向 zygote 进程注入代码的功能。现在的 ZygiskNext 的主要工作方向是探索更好的 zygote 注入方式，以及研究 zygote 之外的进程的注入。

## ZygiskNext 的简称是什么？

ZN.

## ZygiskNext 可以运行在什么环境？

目前 ZygiskNext 可以以 Magisk 模块的形式运行在 KernelSU 、Magisk 和 APatch 上，Magisk 用户需要禁用内置 Zygisk 才能使用 ZygiskNext 。未来可能以 Magisk 模块之外的形式呈现

## ZygiskNext 相比 Zygisk 有什么优势？为什么要在 Magisk 上使用 ZygiskNext ？

作为独立模块的 ZygiskNext 相比 Zygisk 更具灵活性，且 ZygiskNext 的开发者仍在不断探索更好的注入方式和开发新功能（如 [Zygisk Next Module](https://github.com/5ec1cff/ZygiskNextModuleSample)）。此外，ZygiskNext 的隐蔽性相比原版 Zygisk 也更好。

## ZygiskNext 中的 Root 实现有什么用？

为了实现与原版 Zygisk 一致的「排除列表」功能，ZygiskNext 需要知道当前的 Root 实现是 Magisk, KernelSU 还是 APatch ，并根据具体情况获取它们的「排除列表」。

# 常见问题

## 排除列表类

### Magisk 的排除列表在哪？

顾名思义，Magisk 的排除列表在 Magisk 的排除列表中。（在设置中）

虽然 Magisk 的排除列表为 Zygisk 设计，但即使不启用 Zygisk ，Zygisk Next 也能读取这个排除列表。

原版 Magisk 可能需要临时打开 Zygisk 开关以便进入排除列表的配置页面，在完成配置后再关上 Zygisk 开关即可。Magisk Alpha 可以在 Zygisk 未启用的情况下配置排除列表。

由于使用了一些魔法手段更高效地获取排除列表，因此在一些与原版 Magisk 差距较大的改版中 ZN 可能无法正确获取排除列表。

### KernelSU 的排除列表在哪？

在 KernelSU 对 App 的配置中，「卸载模块」开关就是 App 是否处于「排除列表」的开关。

同时，KernelSU 还有一个「默认卸载模块」开关，打开它意味着所有 App ，只要没有 Root 权限，则默认是在排除列表中的；反之，关闭开关则默认不在排除列表中。

### APatch 的排除列表在哪？

与 KernelSU 类似。

## Root 实现类

### Root 实现为 Multiple 是什么意思？

这表示 ZygiskNext 发现你的设备安装了多个 Root 实现，如 Magisk 与 KernelSU 同时安装。

### Root 实现为 Multiple 有什么后果？

由于 ZygiskNext 无法确定你的 Root 实现是哪一个，因此「排除列表」不会生效。

### 我是 Magisk / APatch 用户，我明明没有安装 KernelSU ，为什么还是有多个 Root 实现？

你的内核提供者可能集成了 KernelSU ，这常见于第三方系统，请联系你的内核提供者获取未集成 KernelSU 的内核。

### 我是 Magisk 用户，为什么 Magisk App 首页的 Zygisk 状态显示为「否」？

因为你安装了多个 Root 实现或 ZygiskNext 未检测到你的 Magisk （可能是使用第三方 Magisk）。

### 什么是 magisk compat ？

为了使 ZN 在 Magisk 上正确运行，用户需要关闭 Magisk 的内置 Zygisk 。而由于 Magisk 的内置 Zygisk 关闭后，Zygisk 模块将不再加载，不仅不加载 Zygisk lib ，也不会挂载文件、应用 system.prop 。因此 ZN 使用了一些手段代替 Magisk 处理这些工作，这些手段统称为 magisk compat 。

## 模块信息类

### Failed to inject init 是什么意思？

该问题在较新版本不应该出现。如果你是 Magisk 用户，请检查你的 Magisk 是否环境正常，即打开 Magisk app 是否提示修复环境，如有，请按照提示修复。如果你没有上述问题，请提交 issue 。

### Zygote crashed 是什么意思？

可能是你安装的 zygisk 模块导致了 zygote 崩溃，并触发 ZygiskNext 的安全模式。请逐一禁用以进行排查，如非模块问题请提交 issue 。

### Module Corrupted 是什么意思？

请不要修改 ZygiskNext 模块目录下的文件。
