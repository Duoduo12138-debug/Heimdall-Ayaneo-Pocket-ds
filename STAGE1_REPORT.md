# Heimdall PocketDS - 阶段 1 施工与自检报告

- **工作目录**：`D:\heimdall-dev\Heimdall-Ayaneo-Pocket-ds`
- **基线提交**：`74af046`
- **目标设备**：AYANEO Pocket DS（`01118BHB01000803`，`ro.product.model = Pocket DS`，Android 13 / API 33，无 Root）
- **变更统计**：15 files changed, 507 insertions(+), 168 deletions(-)

---

## 一、5 大核心任务完成清单

### 1. 独立包名共存隔离
- **`assistant/build.gradle`**：将 `defaultConfig.applicationId` 修改为 `com.duoduo.heimdall.pocketds`（保留 `namespace "com.mastercook777.heimdall"` 与 `debug` 后缀 `.debug`），完整兼容官方 `.heimdall-profile` 备份包导入。
- **`strings.xml` / `values-zh-rCN/strings.xml`**：
  - `app_name` 更新为 `Heimdall PocketDS`；
  - `accessibility_service_name` 更新为 `Heimdall PocketDS Basic Touch` / `Heimdall PocketDS 基础触控服务`。
- **`AndroidManifest.xml`**：核验所有 `taskAffinity` 与 `FileProvider` / `ShizukuProvider` 均已使用 `${applicationId}`，无权限或 Provider 冲突。

### 2. 拆除 AYN Thor 专属耦合 + 温控加固
- **摇杆 LED 与双屏亮度联动剥离**：
  - `ThorJoystickLedAdapter.java` 与 `ThemeJoystickLighting.java` 安全短路 `/sys/class/sn3112l/led/*` 节点写入；
  - `AssistantActivity.java` 在非 Thor 机型上隐藏外观设置页的摇杆灯开关与亮度条，并在 Quick Actions 编辑器与组件渲染层隐藏/屏蔽强依赖 `ThorDirectController` 的双屏联动亮度条；
  - `QuickLinkedBrightnessController.java` 短路 `available()` 为 `false`。
- **隐藏 `Thor Direct` + 恢复受限设置直达引导**：
  - `FirstSetupChecklistView.java` 与 `AssistantActivity.java`（Connections 设置页）在 `!ThorDirectController.isSupported()` 时隐藏 `Thor Direct` 入口；
  - `AssistantActivity.java`（`showQuickMediaPermissionDialog`）新增 `openAppDetailsSettings()`（`Settings.ACTION_APPLICATION_DETAILS_SETTINGS`），受限设置弹窗提供「打开应用信息 / Open App info」直达按钮并同步更新中英文文案。
- **骁龙 CPU 温控优先级匹配**：
  - `HardwareMonitorSampler.java` 新增优先级列表 `{"cpu-1-0", "cpuss-0", "cpu-0-1", "cpu-0-0"}`，真机实测 `thermal_zone31`（`cpuss-0`）与 `thermal_zone35`（`cpu-1-0`）等节点均返回正常毫摄氏度读数。

### 3. 根治方形界门（Rectangular Portal）4:3 下屏拉伸变形
- **裁切比例动态对齐视口**：`UpperScreenMagnifierView.applyCropTransform()` 在方形界门默认 `fill` 模式下动态采用 `sourceViewport` 真实像素宽高比 `(float) width / (float) height`（仅在 `fit` 模式下保留自定义裁切框比例），并在 `onSizeChanged` 中异步二次刷新以确保拖拽缩放后即时生效。
- **渲染层强制等比（`scaleX == scaleY`）**：`SourceSurfaceViewport.dispatchDraw()` 废弃非等比 `FIT_XY` 拉伸，正式接入 `magnifierScaleMode`（`fill` 取 `Math.max` 等比铺满居中裁切，`fit` 取 `Math.min` 等比完整适应居中且严格裁剪内容区防止黑边渗出）。
- **交互触摸反算坐标校准**：同步更新 `mapRenderedPointToSource(...)` 加入统一 `scale` 与居中偏移 `offsetX` / `offsetY` 反算，并保留原 11 参重载兼容单测。

### 4. 交互式界门无障碍直连回退 + 解除 `/dev/rstouch` 锁死
- **无障碍直连回退**：
  - `ThorAccessibilityService.java` 新增独立完整的 `startPortalTouch` / `movePortalTouch` / `endPortalTouch` / `cancelPortalTouch`，基于 `Display.DEFAULT_DISPLAY`（上屏 `displayId 0`）与 `StrokeDescription.continueStroke(...)` 同时支持单指轻点、长按与连续拖动，取消时安全抬手不粘连；
  - `InputBridge.java` 的 `MappedTouchRoute` 新增 `ACCESSIBILITY` 路由放行，同步打通 `InputBridge.portalInteractiveReady`、`UpperScreenMagnifierView.isInteractiveReady()` 与 `AssistantActivity` 界门设置状态卡片 3 处门禁；
  - `InputBridge.dispatch(...)` 对无手柄步骤的纯触控宏（即使勾选了 `enhancedTouchMode = true`）在 Shizuku 未启动时自动平滑回退到 `AccessibilityInputBackend` 执行。
- **解除 `/dev/rstouch` 锁死**：
  - `ShizukuNativeUserService.java` 取消 `injectMappedTouchEvent` / `injectPortalTouchEvent` 的 `requireThorMappedDevice = true` 强制校验，无 `/dev/rstouch` 时平滑回退至 `injectLegacyTouchEvent`；
  - `assistant/src/main/cpp/uinput_probe.cpp` 在 `ACTION_DOWN` 入口增加 `access("/dev/rstouch", R_OK | W_OK)` 快速判断，非 Thor 设备跳过无意义的 `/dev/input` 扫描直接返回由 Java 层平滑回退。

### 5. 消除 Shizuku 连接摩擦
- **修复持久化死锁**：`InputBridge.advancedControlsEnabled()` 严禁将 `false` 持久化写入 `SharedPreferences`，且检测到 `ShizukuNativeController.isPermissionGranted()` 为 `true` 时自动覆写解锁为 `true`。
- **粘性监听 + 前台静默秒连**：`ShizukuNativeController.java` 注册 `Shizuku.addBinderReceivedListenerSticky(...)`，`AssistantActivity.onResume()` 全局静默检测已授权状态并触发 `requestServiceBinding(this)`。
- **按需一键拉起**：启动无弹窗打扰；在 Connections 设置页或用户主动触发虚拟鼠标 / PC 键盘且 Shizuku 未启动/未授权时，提供一键跳转 Shizuku 或授权的快捷面板（复用 `ShizukuNativeController.openManager`）。

---

## 二、构建与真机部署自检结果

| 检查项 | 结果 | 详情 |
| --- | --- | --- |
| NDK C++17 编译 | ✅ 通过 | `buildCMakeDebug[arm64-v8a]` 与 `buildCMakeDebug[armeabi-v7a]` 均重新编译 `libthor_uinput_probe.so` |
| Gradle Debug 构建 | ✅ 通过 | `.\gradlew.bat assembleDebug` 一次通过（21s），产物 `assistant/build/outputs/apk/debug/heimdall-debug.apk`（28.04 MB） |
| ADB 真机安装 | ✅ 通过 | `adb install -r` 返回 `Success` |
| 双包共存验证 | ✅ 通过 | `pm list packages` 确认 `com.duoduo.heimdall.pocketds.debug` 与 `com.mastercook777.heimdall` 共存，未覆盖官方版数据 |
| 骁龙温控节点实测 | ✅ 通过 | 真机存在 `cpuss-0`（47.5°C）、`cpu-1-0`（47.5°C）、`cpu-0-0`、`cpu-0-1` 有效节点 |

---

## 三、建议真机验收重点（Boss 实测清单）

1. **双包共存与导入**：桌面确认 `Heimdall PocketDS` 独立图标与官方版共存，系统无障碍列表可见 `Heimdall PocketDS 基础触控服务`。
2. **拆毛坯与温控**：外观设置无摇杆灯选项、Connections 设置无 `Thor Direct` 入口、Quick Actions 无双屏亮度联动；硬件监控卡片正常显示 CPU 温度。
3. **方形界门 1:1 零变形**：在 `1024×768` 下屏任意拖拽缩放方形界门（长条/方框/竖框），画面保持上屏 1:1 比例不拉扁；交互模式下单指点击/拖动落点精准。
4. **零 Shizuku 交互式界门**：关闭 Shizuku、仅开启「基础触控服务」时，界门设置页显示已就绪，且交互式界门单指点击与拖动上屏生效。
5. **Shizuku 无感重连与增强触摸**：启动并授权 Shizuku 后切回 Heimdall PocketDS，确认无弹窗自动绑定就绪，且开启 Shizuku 后交互式界门与增强触摸不再报 `THOR_TOUCH_UNSUPPORTED`。
