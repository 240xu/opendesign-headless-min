> **已合并（2026-12-13）**：本仓库的最小 headless 流水线已并入
> [`240xu/opendesign-linux`](https://github.com/240xu/opendesign-linux)（`build-headless.yml`
> + `scripts/`，来源 commit `261662b`）。本仓库归档为只读；后续构建与发布请在
> opendesign-linux 进行。归档保留历史 release（`v0.27.4` 的产物仍可下载）。

# OpenDesign Headless — minimal Linux build

用一个仓库、一条工作流，把官方 OpenDesign（`nexu-io/open-design`）打成**可用的 Linux headless 包**。
不重写构建系统：所有编译与打包都走上游自带的工具链。

```
upstream tag
  → pnpm install --frozen-lockfile
  → 两处源码补丁（见下）
  → pnpm --filter @open-design/web build          # 官方 web 静态导出
  → pnpm exec tools-pack linux build --to dir      # 官方打包器
  → 版本对齐 + manifest.json + launcher
  → OpenDesign-Headless-linux-x64.tar.gz
```

产物：`OpenDesign-Headless-linux-x64.tar.gz`（daemon + web，无 Electron，随包携带 node）。

---

## 只用官方工具链

| 环节 | 用的东西 | 是否上游 |
| --- | --- | --- |
| web 构建 | `pnpm --filter @open-design/web build` | ✅ 上游脚本 |
| 打包器 | `tools-pack linux build --to dir` | ✅ 上游 `tools/pack` |
| 目录结构 | `out/linux/namespaces/<ns>/{assembled,resources}` | ✅ 上游产物结构 |
| 组装/清单 | `scripts/build.py`（版本对齐、manifest、tar） | ⚠️ 本仓库，纯元数据 |
| launcher | `scripts/make-launcher.py` | ⚠️ 本仓库（官方主进程会自己 return，需要外层拉起） |

**没有**：桌面 AppImage、macOS/Windows 变体、镜像站、自研打包格式。

---

## 两处源码补丁（唯一的上游修改）

`scripts/prepare-upstream.py` 依次应用，且**幂等**（已打过则跳过）、**锚点变了就报错**：

### 1. `patch-cms-fingerprint.py` — CMS 指纹探测

- 上游 PR：[#8538](https://github.com/nexu-io/open-design/pull/8538)（`fix(web): probe CMS fingerprint inputs, not the web package's own src`）**仍未合并**。
- 症状：打包布局下 web sidecar 用 `existsSync(WEB_ROOT/src/components/touchpoint-component.ts)` 判定"有工作区源码"，随后去读不存在的 `apps/web/app/layout.tsx` → `ENOENT` → sidecar exit 1 → headless 起不来。
- 修法：改探 `WORKSPACE_ROOT` 的真实输入清单。

### 2. `patch-terminal.py` — 终端生命周期

- 缺陷 A：项目记录已存在但托管目录尚未落盘时开终端，`chdir(cwd)` 失败 → 终端报 running 后立刻 exit 1。
- 缺陷 B：`DELETE`/kill 发 SIGTERM，交互式 bash 忽略它 → 记录删了进程还在；显式 HTTP 关闭改用 SIGKILL。
- 两处都打在 `apps/daemon/src/routes/terminal.ts`，带 `OD_HEADLESS_*` 标记。

> 其余"看起来像修补"的东西都不是补丁：
> - **版本对齐**：上游各包 semver 不齐（tag 是 0.27.4，daemon/web 可能还写 0.27.3），daemon 的 `/api/health` 读最近的 package.json 会报错版本。`build.py` 在打包后把 `@open-design/*` 统一写成 release 版本，**不改任何代码**。
> - **manifest.json**：记录 `version` / `upstream_ref` / `node` / `namespace`，供运行时与排障读取。

---

## 为什么必须 `ubuntu-22.04`

`node-pty` 的 install script 在 runner 上**现场编译**原生 addon。用 `ubuntu-latest`（24.04）时，
编译器与 glibc 组合会把 `pty.node` 的符号需求拉到 `GLIBC_2.42`，结果连 24.04 自己都加载不了
（终端接口 500 / `TERMINAL_SPAWN_FAILED`）。22.04 的 glibc 2.35 是当前可用的最低公开 runner 基线，
产物在该基线上编译，Ubuntu 22.04 / 24.04 均可加载。

工作流最后一步会打印 pty 的**最高 GLIBC 符号**做回归检查。

---

## 用法

### 手动构建

Actions → **Build OpenDesign Headless (linux x64, minimal)** → Run workflow

| 输入 | 说明 |
| --- | --- |
| `upstream_ref` | 留空=上游最新 release tag；可填分支/tag/commit |
| `namespace` | 产物目录名，默认 `stable` |
| `force` | 已有同版本 release 时仍重建 |

### 自动跟随上游

`schedule` 每 6 小时巡检一次上游 `releases/latest`；有新 tag 就构建并发布 `v<version>`。
外部调度器也可投 `repository_dispatch: upstream-release`（`client_payload.tag`）。

### 本地跑

```bash
git clone --depth 1 https://github.com/nexu-io/open-design up && cd up
git clone --depth 1 <this repo> .ci
pnpm install --frozen-lockfile
python3 .ci/scripts/prepare-upstream.py
pnpm --filter @open-design/web build
python3 .ci/scripts/build.py --platform linux --arch x64 \
  --namespace stable --version 0.27.4 --upstream-ref open-design-v0.27.4 \
  --out /tmp/od-out --dist dist --skip-smoke
```

---

## 部署（本机形态）

解包后目录即 headless 载荷；`runtime/` 下是数据（项目、runs、技能、配置），升级时**只替换 `out/`**：

```bash
systemctl stop od-headless od-headless-portal
mv /srv/od-stable/out /srv/od-stable/out.bak-$(date +%Y%m%dT%H%M%S)
tar -xzf OpenDesign-Headless-linux-x64.tar.gz -C /tmp/od-new
cp -a /tmp/od-new/OpenDesign-Headless-linux-x64/out/. /srv/od-stable/out/
chown -R ova:ova /srv/od-stable/out
systemctl start od-headless od-headless-portal
```

> 0.27.4 起 `/api/*` 需要 `Authorization: Bearer $(cat /srv/od-stable/.od-api-token)`；
> 浏览器走 cookie，不受影响。

---

## 可选（默认不启用）

`scripts/patch-web-overlay.py`：窄屏（≤1080px）导航栏浮层修复，属于**UI 定制**而非上游修复。
需要时给 `build.py` 加 `--web-overlay`：

```bash
python3 .ci/scripts/build.py ... --web-overlay
```

不启用时产物与上游 UI 完全一致。
