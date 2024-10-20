# 基础知识

## ZygiskNext 是什么？

ZygiskNext 的前身是 ZygiskOnKernelSU ，该项目的最初目的是为了以 Magisk 模块的形式在 KernelSU 中实现 Magisk 中的 Zygisk 功能，即向 zygote 进程注入代码的功能。现在的 ZygiskNext 的主要工作方向是探索更好的 zygote 注入方式，以及研究 zygote 之外的进程的注入。

## ZygiskNext 可以运行在什么环境？

目前 ZygiskNext 可以以 Magisk 模块的形式运行在 KernelSU 、Magisk 和 APatch 上，Magisk 用户需要禁用内置 Zygisk 才能使用 ZygiskNext 。未来可能以 Magisk 模块之外的形式呈现

## ZygiskNext 相比 Zygisk 有什么优势？为什么要在 Magisk 上使用 ZygiskNext ？

作为独立模块的 ZygiskNext 相比 Zygisk 更具灵活性，且 ZygiskNext 的开发者仍在不断探索更好的注入方式和开发新功能（如 [Zygisk Next Module](https://github.com/5ec1cff/ZygiskNextModuleSample)）。此外，ZygiskNext 的隐蔽性相比原版 Zygisk 也更好。

## ZygiskNext 中的 Root 实现有什么用？

为了实现与原版 Zygisk 一致的「排除列表」功能，ZygiskNext 需要知道当前的 Root 实现是 Magisk, KernelSU 还是 APatch ，并根据具体情况获取它们的「排除列表」。

# 常见问题

## Root 实现类

### Root 实现为 Multiple 是什么意思？

这表示 ZygiskNext 发现你的设备安装了多个 Root 实现，如 Magisk 与 KernelSU 同时安装。

### Root 实现为 Multiple 有什么后果？

由于 ZygiskNext 无法确定你的 Root 实现是哪一个，因此「排除列表」不会生效。

### 我是 Magisk / APatch 用户，我明明没有安装 KernelSU ，为什么还是有多个 Root 实现？

你的内核提供者可能集成了 KernelSU ，这常见于第三方系统，请联系你的内核提供者获取未集成 KernelSU 的内核。

### 我是 Magisk 用户，为什么 Magisk App 首页的 Zygisk 状态显示为「否」？

因为你安装了多个 Root 实现或 ZygiskNext 未检测到你的 Magisk （可能是使用第三方 Magisk）。

## 模块信息类

### Failed to inject init 是什么意思？

该问题在较新版本不应该出现。如果你是 Magisk 用户，请检查你的 Magisk 是否环境正常，即打开 Magisk app 是否提示修复环境，如有，请按照提示修复。如果你没有上述问题，请提交 issue 。

### Zygote crashed 是什么意思？

可能是你安装的 zygisk 模块导致了 zygote 崩溃，并触发 ZygiskNext 的安全模式。请逐一禁用以进行排查，如非模块问题请提交 issue 。

### Module Corrupted 是什么意思？

请不要修改 ZygiskNext 模块目录下的文件。
