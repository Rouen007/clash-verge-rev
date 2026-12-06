---
name: clash-verge-upgrade
description: 检查、合并、编译并升级本地定制版 Clash Verge Rev（保留 GUI 分流设计与自定义 macOS 图标）。当用户询问 Clash 官方是否升级、要求更新或编译 Clash Verge 客户端时使用。
---

# Clash Verge Rev 定制版升级工作流

本机使用的 **Clash Verge Rev** 是基于官方仓库深度定制的本地构建版本（非纯官方二进制直接覆盖），包含两项必须保留的核心私有特性：
1. **GUI 分流设计 (`SplitRoutingDialog`)**：支持在代理页面可视化配置主订阅与从属订阅（如 YToo / EqualVPN）的按域名分流。
2. **macOS 自定义图标 (`icon-custom.icns`)**：使用自定义 App 图标而非官方默认图标与 `Assets.car`。

---

## 目录与仓库结构

- **当前定制构建工作区**：`/Users/rouen/Documents/coding/clash-verge-rev-v2.5.10-custom`（分支：`codex/clash-verge-v2.5.10-custom`）
- **后续版本工作区**：按版本新建 `/Users/rouen/Documents/coding/clash-verge-rev-v<TARGET>-custom`，从官方正式版 Tag 开始；不要假定旧 `latest-build` 是当前源码。
- **旧工作区**：`/Users/rouen/Documents/coding/clash-verge-rev-latest-build`（上次检查仍为 `dev` / v2.5.8，仅作历史工作区）
- **主仓库目录**：`/Users/rouen/Documents/coding/clash-verge-rev`
- **Git 远端**：
  - `origin`：`git@github.com:Rouen007/clash-verge-rev.git`（个人定制仓库）
  - `upstream`：`git@github.com:clash-verge-rev/clash-verge-rev.git`（官方上游仓库）
- **本地安装路径**：`/Applications/Clash Verge.app`
- **关联分流技能**：`~/.codex/skills/tradingview-ytoo-routing/SKILL.md`（升级后用于校验 TradingView / IBKR 分流）

Clash Verge 客户端版本与 Mihomo 内核版本是两套版本号。分别核对 app 的 `CFBundleShortVersionString` 和运行中 controller 的 `/version`；不能把客户端版本当作内核版本。

---

## 标准升级流程

### 第一步：检查本地与官方最新版本

运行自带检查脚本：
```bash
bash /Users/rouen/.agents/skills/clash-verge-upgrade/scripts/check_clash_update.sh
```
该脚本会输出：
- 当前 `/Applications/Clash Verge.app` 已安装版本；
- 本地源码库 `package.json` 版本与当前 commit；
- GitHub 官方最新 Release tag 与发布时间。

如果官方已有新正式版 Tag，继续构建。默认使用**官方正式版 Release Tag**，除非用户明确要求追最新 `dev`。检查脚本中的“本地源码版本”可能指向旧 `latest-build`；另行检查准备升级的 worktree 的 Tag、`package.json` 和状态。

---

### 第二步：拉取并合并上游版本

使用独立版本化 worktree，避免覆盖当前源码或丢失暂存/未暂存改动。先从当前定制 worktree 保存已跟踪改动；另外盘点并保留未跟踪资源（例如 `src/assets/image/killua.png`）：

```bash
git status --short --branch
git diff --binary HEAD > /private/tmp/clash-verge-<TARGET>-custom.patch
git fetch upstream --tags
git worktree add --detach /Users/rouen/Documents/coding/clash-verge-rev-v<TARGET>-custom v<TARGET>
cd /Users/rouen/Documents/coding/clash-verge-rev-v<TARGET>-custom
git apply --3way --index /private/tmp/clash-verge-<TARGET>-custom.patch
```

手动合并冲突，保留上游修复和本地定制两边需要的代码；复制必要的未跟踪资源并检查冲突标记。确认后可建本地分支 `codex/clash-verge-v<TARGET>-custom`。不要对旧工作区执行 `reset`、`clean` 或覆盖操作。

#### 必须核验的定制项（Invariants）
每次升级后，必须确认以下定制内容未被上游覆盖：
1. **自定义图标配置 (`src-tauri/tauri.conf.json`)**：
   - `bundle.icon` 数组中必须保留 `"icons/icon-custom.icns"`，且**不能**包含 `"icons/icon.icns"` 或 `"icons/Assets.car"`（否则 macOS Tahoe / Sequoia 会优先读取 `Assets.car` 导致自定义图标失效）。
   - 确认 `src-tauri/icons/icon-custom.icns` 文件存在。
2. **GUI 分流设计组件**：
   - `src/components/proxy/split-routing-dialog.tsx` 存在；
   - `src/pages/proxies.tsx` 中仍引用并渲染 `<SplitRoutingDialog />`；
   - `src/services/cmds.ts` 中包含 `saveSplitRoutingConfig`；
   - `src-tauri/src/cmd/save_profile.rs` 与 `src-tauri/src/lib.rs` 中注册了 `save_split_routing_config` 命令。
3. **DNS 覆写默认开启**：
   - `src-tauri/src/config/verge.rs` 中 `enable_dns_settings: Some(true)`；
   - `src-tauri/src/config/dns.rs` 中 `self.enable_dns_settings.unwrap_or(true)`；
   - `src-tauri/src/enhance/mod.rs` 与 `src-tauri/src/feat/dns.rs` 中开启 `enable_dns_settings` 时自动确认 `dns_source`，防止订阅自带 DNS 更新时被自动关闭覆写；
   - `src/components/setting/setting-clash.tsx` 与 `src/components/setting/mods/dns-viewer.tsx` 默认回退 `true`。

4. **奇犽品牌图标**：保留 `src/assets/image/killua.png`、侧边栏头像和 `icon-custom.icns`；确认通用、系统代理与 TUN 托盘图标偏好仍开启，并保留自定义彩色托盘图标逻辑。

---

### 第三步：环境自检与 Prebuild（已知坑位修复）

#### 坑位 1：上游升级 `packageManager` 导致 `pnpm ENOEXEC`
当上游 `package.json` 更新 `"packageManager": "pnpm@X.Y.Z"` 时，本机 pnpm 自动下载新版本到 `/Users/rouen/Library/pnpm/.tools/pnpm/X.Y.Z/` 后可能因未执行 `install.js` 报 `spawnSync .../bin/pnpm ENOEXEC`。
- **修复命令**：
  ```bash
  PNPM_VER=$(node -p "require('./package.json').packageManager.split('@')[1]")
  if [ -f "/Users/rouen/Library/pnpm/.tools/pnpm/${PNPM_VER}/node_modules/pnpm/install.js" ]; then
    node "/Users/rouen/Library/pnpm/.tools/pnpm/${PNPM_VER}/node_modules/pnpm/install.js"
  fi
  pnpm --version
  ```

#### 坑位 2：Cargo 拉取 Git 依赖 SSH 认证失败
本机 `.gitconfig` 配置了 `url."git@github.com:".insteadOf "https://github.com/"`，Cargo 内置 libgit2 拉取 `clash-verge-service-ipc` 时会报错。
- **修复方案**：确保 `.cargo/config.toml` 顶部包含：
  ```toml
  [net]
  git-fetch-with-cli = true
  ```
  并在构建时传入 `CARGO_NET_GIT_FETCH_WITH_CLI=true`。

#### 执行 Prebuild
按目标 worktree 的锁文件安装依赖，并更新 Mihomo、服务端二进制及 GEO 资源：
```bash
pnpm install --frozen-lockfile
pnpm run prebuild
```

记录 prebuild 输出中的 Mihomo 稳定版、alpha 版和 `clash-verge-service-ipc` 版本；构建后再运行包内 `verge-mihomo -v` 确认实际内核版本。

---

### 第四步：编译 macOS 应用包

仅构建 `.app` Bundle（跳过 `.dmg` 镜像与在线更新签名包以节省时间并避免报错）：
```bash
CARGO_NET_GIT_FETCH_WITH_CLI=true NODE_OPTIONS='--max-old-space-size=4096' pnpm tauri build --bundles app -c '{"bundle":{"createUpdaterArtifacts":false}}'
```

构建产物位于当前 worktree：`target/release/bundle/macos/Clash Verge.app`。

验证构建产物版本号与自定义图标：
```bash
/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' "target/release/bundle/macos/Clash Verge.app/Contents/Info.plist"
/usr/libexec/PlistBuddy -c 'Print :CFBundleIconFile' "target/release/bundle/macos/Clash Verge.app/Contents/Info.plist"
"target/release/bundle/macos/Clash Verge.app/Contents/MacOS/verge-mihomo" -v
```

---

### 第五步：平滑替换安装与验证

1. **暂存并核验新包**。先复制到独立路径，确认版本、内核和图标后再换装：
   ```bash
   ditto "target/release/bundle/macos/Clash Verge.app" "/Applications/Clash Verge.app.v<TARGET>"
   ```
2. **保留旧 app 并安装**：平滑退出旧 app，把 `/Applications/Clash Verge.app` 改名存为带版本和日期的备份，再把暂存的新 app 移到原路径。不要使用 `rsync --delete` 或删除旧包。
3. **系统服务与运行状态**：启动新 app。若界面提示系统服务版本不匹配，在 app 内选择「重新安装服务」；如 macOS 要求管理员认证，由用户亲自确认。核对已安装服务二进制与新 app 包内服务文件一致。
4. **核验 app 和 Mihomo 版本**：从 `verge-mihomo` 进程命令行读取 `-ext-ctl-unix` 后面的真实 socket 路径，再查询运行中的核心版本：
   ```bash
   curl --unix-socket '<OBSERVED_SOCKET_PATH>' -sS http://localhost/version
   ```
   确认 TUN 状态、当前订阅/节点和实时流量恢复。路由校验前动态读取实际 `mixed-port`，并把真实 socket 作为 `verify_tv_route.sh` 的参数，例如 `CLASH_PROXY_URL="http://127.0.0.1:<MIXED_PORT>" zsh .../verify_tv_route.sh '<SOCKET>'`；不要假定端口为 7897 或 socket 一定在 `/tmp/verge/`。当前环境曾使用 `mixed-port: 7900` 和 service socket `/var/run/clash-verge-service/users/501/verge-mihomo.sock`，后续以运行时为准。若 TradingView 探测失败，先报告 group/连接链与端点结果；未经用户要求不切换节点或改分流。

## Git 提交与推送

遵循 `/Users/rouen/.agents/WORKFLOW.md`：只做本地修改和构建；除非用户当前明确要求，否则不 commit、不 push、不创建 PR 或 release。
