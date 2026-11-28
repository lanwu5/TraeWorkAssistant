# TraeWorkAssistant 本机定制与编译记录（2026-11-28）

1. **Trae 签到 `device_id` 撞车（`9095`）**：`src-tauri/src/tasks/trae_checkin.rs` 的 `get_device_for` 优先读 `device_map` 导致同机多号撞车；改为直接调用 `derive_device(uid)`（与 `device_map` 解耦，不影响 7864 网关）。
2. **Trae 迁移号 OAuth 拒绝（`NewUID` vs `OldUID`）**：`PlatformMigrated: true` 账号的回调 `UserID` 为 `NewUID`，但 JWT 内仍为 `OldUID`；在 `src-tauri/src/commands/oauth.rs` 放行 `PlatformMigrated` 且含 `jwt_uid` 的回调。
3. **Windows 本地 Tauri 编译**：
   - `esbuild` 报 `Access is denied`：纯 ASCII 目录 + `icacls /reset /T /C /Q` + 重定向 `$env:TEMP`/`$env:TMP` 到工作目录子文件夹。
   - `libsodium-sys-stable` 报 `os error 5`：在**管理员 PowerShell** 先加载 VS 2022 `vcvars64.bat`，再执行 `npm run tauri build`。
4. **7864 网关与运行边界**：Trae 池默认 `ExpireFirst`（先到期先消耗）；`8899` 代理仅抓包时开启，日常只开 `7864` 网关。
