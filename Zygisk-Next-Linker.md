# 中文

ZN Linker 是一个独立于系统 linker 的动态加载器，自 1.3.0 起推出，其设计以提升隐蔽性为目的，避免产生更多扰动和痕迹。

目前 1.3.0-RC1 版本的 ZN Linker 处于实验性阶段，实现了系统 linker 的部分功能，可以加载绝大多数常见 Zygisk 模块。

## 未实现的功能

1. TLS (Thread Local Storage) reolcation
2. ~~Android packed relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
3. ~~RELR relative relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
4. GNU Symbol Versioning

如果 zygisk 模块使用了上述特性，则可能无法加载。

目前 ZN Linker 只会从 zygisk 模块的动态库中的直接依赖查找符号并进行链接，且所有依赖必须已经由系统加载到内存中，大部分情况下这可以满足需求。

你仍然可以在 zygisk 模块中使用 dlopen 等动态链接库函数，但是目前 ZN Linker 未实现这些函数，因此调用这些函数实际上是调用系统 linker ，通过 dlopen 打开的动态库也将由系统 linker 加载。

我们将在未来逐步开发上述未实现的特性。

## 特色功能

1. 模块将预加载在 zygote，提升应用启动性能；
2. 为模块提供本地 cxa_atexit 实现，避免某些检测。

---

# English

Zygisk Next Linker is an builtin dynamic loader designed to operate separately from the system linker. It has been released since version 1.3.0. Its primary goal is to enhance stealth and minimize runtime disturbances or detectable traces.

It is in an experimental stage in the current version, 1.3.0-RC1. It implements part of the functionality of the system linker and is capable of loading most common Zygisk modules.

## Unimplemented features:

1. TLS (Thread Local Storage) relocation
2. ~~Android packed relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
3. ~~RELR relative relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
4. GNU Symbol Versioning

If a Zygisk module relies on any of the above features, it may fail to load.

At present, ZN Linker only resolves symbols and performs linking from the direct dependencies of a Zygisk module’s shared library. All dependencies must already be loaded into memory by the system. In most cases, this is sufficient for normal operation.

You can still use dynamic linking functions such as dlopen within Zygisk modules. However, since ZN Linker has not yet implemented these functions, such calls are actually handled by the system linker, and any libraries opened through dlopen will also be loaded by the system linker.

We plan to gradually implement the above missing features in future versions.

## Key features

1. Modules are preloaded into the zygote process to improve application startup performance.
2. Provides a local implementation of cxa_atexit for modules to help avoid certain detections.
