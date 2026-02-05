# WebView DevTools 自动启动补丁

本仓库提供一个针对 Android WebView 的小型补丁，用于在 WebView 浏览器进程初始化阶段自动启动 DevTools Server，便于调试。

## 变更概览

- 在 WebView 进程启动流程中引入 DevTools Server 头文件。
- 在 `PreMainMessageLoopRun()` 中调用 `StartAwDevToolsServer()`。

## 文件结构

- `start_devtools.patch`：补丁文件。

## 适用场景

- 需要在 Android WebView 上快速启用 DevTools 进行调试。

## 使用方式

1. 在你的 Chromium/Android WebView 源码目录下应用补丁。
2. 重新编译并部署。

> 注意：具体编译与部署流程请以你本地工程为准。
