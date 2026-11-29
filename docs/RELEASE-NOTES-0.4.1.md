# KuroWhale 黑色系鲸鱼娘桌宠 v0.4.1 修复说明 / Patch notes

> **状态：v0.4.1 补丁修复。** 修复 `v0.4.0` 在真实 Windows x64（150% 缩放混合 DPI）与 DSH Desktop `0.2.3-alpha.2` 实机验证中发现的两处兼容问题。

## 修复内容 / Fixes

1. **修复 `/kurowhale diag` 在 DSH 严格 Cordis 代理下报错**：
   - 将 `plugin/index.js` 中 `diagnostics` 分支对 `ctx?.app?.version` / `ctx?.config?.version` 的直接访问改为通过 `ctx.get?.(...)` 安全读取（并包裹 `try/catch`），消除 `"cannot get property \"app\" without inject"` 异常，确保一键复制脱敏诊断报告在 DSH `0.2.3-alpha.2` 上正常执行。
2. **修复 150% DPI 屏幕下冷启动坐标误判越界与跨源显示器 ID 漂移**：
   - 将 `plugin/display.js` 中 `queryWindowsDisplays()` 升级为 Per-Monitor-V2 DPI 感知查询（`SetProcessDpiAwarenessContext(-4)` + `EnumDisplayMonitors` + `GetMonitorInfoW` + `GetDpiForMonitor`），返回真实物理像素分辨率与扣除任务栏后的准确工作区（例如 `2560×1600` / `2560×1528`, `dpiScale: 1.5`），不再受逻辑 DPI 虚拟化误导。
   - 在 `resolveSafePosition()` 与 `healDisplayPosition()` 中增加几何等价屏幕匹配，平滑衔接 Win32 `\\.\DISPLAY1` 与 Neutralino `0` 两种显示器 ID 命名，避免历史右下角坐标在启动与 `ready` 阶段被误触发 `out-of-bounds` 或 `display-unplugged`。
