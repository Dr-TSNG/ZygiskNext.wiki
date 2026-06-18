# 中文

ZN Linker 是一个独立于系统 linker 的动态加载器，自 1.3.0 起推出，其设计以提升隐蔽性为目的，避免产生更多扰动和痕迹。

## 1.4.0

1. 增加 TLS 重定位支持，编译模块无需打开 `-femulated-tls` 选项（Android SDK 29+ 默认不打开）

## 1.3.1

1. 该版本中，使用 ZN Linker 的情况下，如果有模块保留在进程中（即，存在模块未使用 `zygiskApi->setOption(DLCLOSE_MODULE_LIBRARY)` 请求卸载自身），则 ZN 加载器也会保留在内存中。如果开启了匿名内存，则 ZN 加载器相关内存也会被隐藏（该选项对于 ZN 加载器无法实时撤销）。
2. 使用 ZN Linker 的情况下，模块的外部引用 `__cxa_atexit`, `__cxa_finalize`, `__cxa_thread_atexit_impl` 和 `dl_iterate_phdr` 会被链接到 ZN Linker 内部实现。  `dl_iterate_phdr` 的内部实现允许模块访问自身和其他模块的 dl_phdr_info ，这允许 libunwind 和 C++ 异常正常工作。

## 1.3.0

目前 ZN Linker 处于实验性阶段，实现了系统 linker 的部分功能，可以加载绝大多数常见 Zygisk 模块。

### 未实现的功能

1. ~~TLS (Thread Local Storage) reolcation~~ ([1.4.0](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.4.0))
2. ~~Android packed relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
3. ~~RELR relative relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
4. GNU Symbol Versioning

如果 zygisk 模块使用了上述特性，则可能无法加载。

目前 ZN Linker 只会从 zygisk 模块的动态库中的直接依赖查找符号并进行链接，且所有依赖必须已经由系统加载到内存中，大部分情况下这可以满足需求。

你仍然可以在 zygisk 模块中使用 dlopen 等动态链接库函数，但是目前 ZN Linker 未实现这些函数，因此调用这些函数实际上是调用系统 linker ，通过 dlopen 打开的动态库也将由系统 linker 加载。

我们将在未来逐步开发上述未实现的特性。

### 特色功能

1. 模块将预加载在 zygote，提升应用启动性能；
2. 为模块提供本地 cxa_atexit 实现，避免某些检测。

---

# English


Zygisk Next Linker is an builtin dynamic loader designed to operate separately from the system linker. It has been released since version 1.3.0. Its primary goal is to enhance stealth and minimize runtime disturbances or detectable traces.

## 1.4.0

1. Added TLS relocation support; the compiled module does not need to enable the `-femulated-tls` option (Android SDK 29+ does not enable it by default).

## 1.3.1

1. In this version, when using the ZN Linker, if any module remains in the process (i.e., a module does not request to unload itself using `zygiskApi->setOption(DLCLOSE_MODULE_LIBRARY)`), the ZN loader will also remain in memory. If anonymous memory is enabled, the memory associated with the ZN loader will also be hidden (this option cannot be revoked in real time for the ZN loader).

2. When using the ZN Linker, external references to modules `__cxa_atexit`, `__cxa_finalize`, `__cxa_thread_atexit_impl`, and `dl_iterate_phdr` will be linked into the ZN Linker's internal implementation. The internal implementation of `dl_iterate_phdr` allows modules to access their own and other modules' `dl_phdr_info`, which allows libunwind and C++ exceptions to function correctly.

## 1.3.0

It is in an experimental stage in the current version, 1.3.0. It implements part of the functionality of the system linker and is capable of loading most common Zygisk modules.

### Unimplemented features:

1. ~~TLS (Thread Local Storage) reolcation~~ ([1.4.0](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.4.0))
2. ~~Android packed relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
3. ~~RELR relative relocation~~ ([1.3.0-RC4](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
4. GNU Symbol Versioning

If a Zygisk module relies on any of the above features, it may fail to load.

At present, ZN Linker only resolves symbols and performs linking from the direct dependencies of a Zygisk module’s shared library. All dependencies must already be loaded into memory by the system. In most cases, this is sufficient for normal operation.

You can still use dynamic linking functions such as dlopen within Zygisk modules. However, since ZN Linker has not yet implemented these functions, such calls are actually handled by the system linker, and any libraries opened through dlopen will also be loaded by the system linker.

We plan to gradually implement the above missing features in future versions.

### Key features

1. Modules are preloaded into the zygote process to improve application startup performance.
2. Provides a local implementation of cxa_atexit for modules to help avoid certain detections.
