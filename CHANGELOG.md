# Changelog

## [0.24.6] - 2026-12-16

> MiMo 平台域名迁移导致余额断显的急救修复：`platform.xiaomimimo.com` 迁到 `mimo.mi.com`，Cookie 改名、API 路径失效。修复类，升 patch。

### 修复（MiMo 断显）
- **余额接口 404/302 断显**：平台迁域后旧 `platform.xiaomimimo.com/api/v1/balance` 已不可用（返回 404 或 302 登录页 → 解析失败缓存 `error: parse`）。`providers.json` 的 `api.url` / `consoleUrl`、菜单「打开 MiMo 平台重新登录」链接统一切到 `mimo.mi.com`
- **Cookie 刷新永远失败**：新平台 Cookie 名由 `api-platform_*` 改为 `mimo-mi-st_ph` / `mimo-mi-st_serviceToken` / `mimo-mi-st_slh`，且 `userId` 挂在 `.mi.com` 域下（只按 `xiaomimimo` 查库一行都取不到，且不报错，表现为「均无效」）。`scripts/refresh-mimo-cookie.py` 与 `linux/scripts/refresh-mimo-cookie.py` 的 `HOST_FILTER` / `REQUIRED` / `COOKIE_QUERY` / `BALANCE_URL` 同步更新（查询放宽到 `%mimo.mi.com%` + `.mi.com`，并优先取 `mimo.mi.com` 主域 Cookie）
- 同步 README、`linux/README.md`、`linux/setup-keys.py` 文档引用

## [0.24.5] - 2026-11-30

> 单位机（麒麟 ARM）周一实报的两个回归：千问授权页在 waiting 态反复弹出、余额菜单狂闪。修复类，升 patch。

### 修复（单位机 / Linux 托盘）
- **千问登录授权页反复弹出**：`scripts/qwen-login.py` 在 waiting 态每 2 分钟重跑，pending 过期就重新 init 新设备码并开页，周末挂机会堆出几十个标签。新增 `TOKEN_EYE_QWEN_LOGIN_COOLDOWN`（默认 6 小时）单独管「开授权页/起新会话」冷却，菜单「🔑 重新登录」的 `--force` 不受影响。
- **余额菜单狂闪**：Linux 托盘新增 flock 单实例锁，阻止 systemd 实例之外再手动启动第二个托盘共用 APP_ID；同时菜单内容指纹不变时不再 destroy/rebuild，避免展开菜单时被定时刷新打断。

## [0.24.4] - 2026-11-23

> 单位机（麒麟 ARM）挂机数日不关机的资源泄漏修复：token-eye 自动打开登录页/授权页时每次新建 Chromium 窗口且冷却过短，周五下班到周一能堆出几十个窗口吃满内存。修复类，升 patch。

### 修复（单位机 / Linux 托盘）
- **挂机数日不关机会堆出几十个 Chromium 窗口、吃满内存**：`linux/token-eye-tray.py` 的 `open_in_browser()` 与 `scripts/qwen-login.py` 的 `open_url()` 一律把 `--new-window` 改为 `--new-tab`（已有实例复用窗口开标签，无实例仍新建窗口）；MiMo 登录页自动打开冷却由 30 分钟、command 型自愈 fail 冷却由 15 分钟统一拉长到 6 小时，分别可用 `TOKEN_EYE_LOGIN_OPEN_COOLDOWN` / `TOKEN_EYE_RECOVERY_FAIL_COOLDOWN` 覆盖（秒，≥60）。菜单「🔄 刷新 Cookie」/「🔑 重新登录」的 force 路径不受冷却影响。仅 Linux 托盘与共用登录脚本改动，Mac 版核心逻辑与配置不动。
- 测试：新增 5 例（`test_linux_keyring.TestTrayWindowReuse` 4 例、`test_qwen_recovery.TestOpenUrlWindowReuse` 1 例），全量 321 例通过；`linux/README.md` 补两个环境变量与窗口治理说明。

## [0.24.3] - 2026-11-16

> 合入单位机（麒麟 ARM）回流的 Linux 托盘补丁：托盘此前没有 command 型平台的「🔑 重新登录」入口。新增功能 + 文档纠错，升 patch。
> 补丁来源：妮妮在单位机 v0.24.0 → v0.24.2 升级后回吐，格式为基于 v0.24.2 的 unified diff（`git apply -p1` 实测通过，应用后与单位机文件逐字节一致）。

### 新增（Linux 托盘）
- **`linux/token-eye-tray.py` 补出 command 型（CLI 型）provider 的「🔑 重新登录」入口**（新增 `_recovery_script()` / `start_login()` / `_notify_msg()` 三个函数，纯新增 85 行、零删除）：此前只有 Mac 版菜单有这个入口，Linux 版没有——只要 CLI 登录态过期（千问约 2 天），托盘只能显示错误行、无任何恢复手段。现在按 `parser.recovery` 定位 `scripts/<name>.py`，后台跑该脚本（脚本自身快速返回，device flow 轮询在它自己起的 detached 子进程里），退出码 0/3/其它分别对应「已登录」「已发起登录，请在浏览器完成授权」「发起登录失败」，结果经 `GLib.idle_add` 回主线程发通知并触发刷新
- **`_recovery_script()` 走 0.24.2 新增的 `recovery_script_path(RUNTIME_DIR, name)`**：本项目 `PROJECT_DIR` 是仓库根、但 `RUNTIME_DIR` 是 `linux/`，照「Linux 传 linux/」字面理解会拼出 `linux/scripts/qwen-login.py`——那正是 0.24.2 修掉的 bug。上游返回值仍为空时再回退 `PROJECT_DIR/scripts/`，且自带 `[A-Za-z0-9_-]` 预检
- `collect()` 把 provider 原对象挂到结果字典的 `_provider`：菜单错误分支要读 `parser.recovery` 才能决定是否出「重新登录」入口，而结果字典本身不带配置。**不污染缓存**——`save_cache` 在 `process_provider` 内部就已写完，`_provider` 是之后才附加的
- 菜单 `status == "error"` 分支展开 `lines[1:]` 后续行（如「↻ 自动刷新未生效: 原因」），与 Mac 版一致，不再只看到泛泛的一行错误

### 文档纠错
- **修正 0.24.2「未改动（约束）」里那句与仓库实际不符的描述**：原文写 `linux/token-eye-tray.py` 及其中 `[本机补丁 2026-11-12]` 菜单入口「保持不动」，但官方 `v0.24.2` 的 tray 里 `grep -c 本机补丁` = 0——该补丁从未进过上游，那句话会让人误以为 Linux 端已有重登录入口。现补丁已正式合入，该约束作废
- `linux/README.md`：第 14 行的「Linux 端登录自愈脚本缺失」改为已支持；「已知限制」的千问段同步更新——错误分支现在会展开后续行并给「🔑 重新登录」入口，`QIANWEN_CLI` 等详细提示不必再靠 `TOKEN_EYE_DEBUG=1` 才看得到

### 测试
- `tests/test_linux_keyring.py` 增 `TestTrayRecoveryEntry`（4 例，复用既有假 secretstorage 加载器）：根 `scripts/` 命中、`RUNTIME_DIR` 传 `linux/` 时不误拼 `linux/scripts/`、未配置/不存在返回空串、路径穿越（`../evil`、`a/b`）被拒。全量 316 例

### 未改动（约束）
- 无配置变更，`providers.json` / Android assets 副本不动；`swiftbar/token_eye.py` 的核心逻辑未改（只 bump VERSION）

## [0.24.2] - 2026-11-16

> 复核 v0.24.1 时发现的真实断点：**Linux 端自动自愈根本没被调用**（v0.24.1 在单位机等于没修）。修复类，升 patch。

### 正确性（P0）
- **`swiftbar/token_eye.py` 新增 `recovery_script_path(project_dir, recovery)`**：先找 `project_dir/scripts/<name>.py`，不存在时按 `__file__` 回退到仓库根 `scripts/`。Linux 端 `linux/token-eye-tray.py` 把 `project_dir` 传成 `linux/`（refresh 脚本在 `linux/scripts/`），而登录自愈脚本按「三端复用同一份」只在根 `scripts/` 有一份 → 旧实现拼出的 `linux/scripts/qwen-login.py` 永远不存在，`os.path.exists` 为假直接跳过自愈。现 Linux 端自动自愈真能调到根脚本；带 `^[A-Za-z0-9_-]+$` 防路径穿越，与 schema_validate / token-eye.sh 同口径
- 到期预警补 `line_params` 占位：`lines` / `colors` / `line_params` 三数组保持等长，避免后续行 href 错一位（parse_provider 的峰谷行即此约定）
- `_recovery_state` 加 300 秒新鲜度：重启后残留的旧 waiting 标记不再让菜单一直显示「等待授权」

### 加固
- `scripts/qwen-login.py` `notify()` 的 AppleScript 转义补 `\n` / `\r`（消息含换行不再破坏语句结构）
- `tests/test_qwen_recovery.py` 增 6 例：Linux 路径回退（含 process_provider 端到端接线验证）、flag 新鲜度；find_cli 候选测试改为 mock `os.path.isfile` / `os.access` / `shutil.which`，不再依赖本机是否装过真实 CLI（本机与 CI 口径一致）；test_3 收掉后台 poller 消除 clear_pending 竞态。全量 312 例
- `linux/README.md` 已知限制更新：原文「Linux 端缺 qwen-login.py、静默不可用」已失效；补记 UKUI 无 emoji 字形（等待态显示为橙色文字）与 Linux 错误菜单只显示首行时详细提示的查看路径

### 未改动（约束）
- ~~`linux/token-eye-tray.py` 及其中 `[本机补丁 2026-11-12]` 菜单「🔑 重新登录」入口段保持不动；Linux 端接线修复全部收敛在上游 `token_eye.py`~~
  **（2026-11-16 更正，v0.24.3）此描述与仓库实际不符**：官方 `v0.24.2` 的 `linux/token-eye-tray.py` 里 `grep -c 本机补丁` = 0，该补丁从未进过上游，Linux 端当时并没有重登录入口。补丁已于 v0.24.3 正式合入
- 无配置变更，`providers.json` / Android assets 副本不动

## [0.24.1] - 2026-11-16

> 千问登录自愈跨平台修复（Linux 版实测反馈：自愈从未真正跑通过）。属修复类，升 patch。

### 千问自愈三处硬缺陷（Linux 版妮妮实测）
- **`scripts/qwen-login.py` open_url 只调 macOS `open`**：Linux 上抛 FileNotFoundError 被吞掉返回 False，main() 不检查返回值，照样打印「已打开授权页」——用户根本看不到授权页。改为跨平台实现（darwin `open` / linux 优先 Chromium 系兜底 xdg-open，与 linux/token-eye-tray.py 的 open_in_browser 同口径，TOKEN_EYE_BROWSER 可覆盖）；返回值被调用方检查，失败时明确提示「请手动打开：<url>」不再谎报成功
- **notify() 只调 osascript**：Linux 无通知。改平台分支（Linux 走 notify-send，与 linux tray 同通道）
- **find_cli() 候选不全**：Mac 上 npm 全局在 /opt/homebrew/bin（Apple Silicon）或 /usr/local/bin，SwiftBar 窄 PATH 下 shutil.which 找不到 → 自愈直接 fail 并冷却 900 秒，表现为「永远不恢复」。候选补齐 /opt/homebrew/bin、/usr/local/bin、~/.npm-global/bin、volta、asdf；QIANWEN_CLI 显式设置但无效时不再静默回落（直接报错），找不到时错误信息含「请设置 QIANWEN_CLI=<绝对路径>」
- **CACHE_DIR Linux 化**：Linux 上改走 XDG_CACHE_HOME（默认 ~/.cache/token-eye），与 linux tray 同口径；pending/日志不再写到不存在的 ~/Library

### 主流程可见态
- **「授权中」可见态**：run_recovery 返回 waiting 时，菜单错误行由泛泛的 🔴「配置/鉴权错误」换成 🟡「等待浏览器确认授权（已打开授权页）」，并保留「🔑 重新登录 千问」入口；命中错误缓存时同样生效
- **到期预警**：千问 CLI token 约 2 天过期且无 refresh token。距到期 <24h 时明细行挂灰色「⏳ 登录将于 X 到期（自动续期需重新授权）」，<2h 升级告警色；`auth status` 结果缓存 30 分钟不阻塞渲染，取不到 expires_at 静默跳过

### 测试
- 新增 `tests/test_qwen_recovery.py`（16 例）：假 qianwen 脚本（按参数回固定 JSON、记录调用）覆盖退出码契约 ①已登录→0 不重复 init ②pending 未过期→3 复用 ③pending 过期→重新 init ④CLI 不存在→1 含 QIANWEN_CLI 提示，外加 find_cli 候选序、open_url 失败不谎报、run_recovery 集成（ok/fail 映射）、到期解析（秒/毫秒/ISO）与 waiting 可见态；不联网、不依赖真实 CLI、不真拉起浏览器

### CI
- `android-test` job 去掉 `android-actions/setup-android@v3`：其内部执行 `sdkmanager tools`，runner 新版 cmdline-tools（16.0）已移除 legacy `tools` 包，导致 `Failed to find package 'tools'` 直接失败（v0.24.0 首推实测）。改为直接用 runner 预装 SDK（`ANDROID_HOME`）生成 `local.properties`，并校验 `platforms` 目录存在。同时把 job 名里硬编码的测试数（「51 例」）去掉，避免与真实用例数脱节

## [0.24.0] - 2026-11-10

> 全项目审查整改批次（覆盖代码质量、架构、安全、性能、错误处理、测试覆盖与文档）。三端 P0 全部闭环 + 护栏/文档校准 + 死配置清理。
> 属行为分界且手机端需重装 APK，按 AGENTS.md「两种必须升版本的情形」升 minor，不再攒在 Unreleased。

### 正确性：三端假绿闭环（P0-1）
- **Mac/Linux `swiftbar/token_eye.py`**：`parse_provider` 的 balance/关键字段缺失或不可解析 → error 态并清成功缓存（旧实现固定 `✅ ¥?` 假绿）；新增 `default_business_code_check` 对**未配 `api.envelope`** 的平台也做保守业务码校验（`code`/`errcode`/`error_code`/`retcode`）；成功缓存改存完整 `fetch_result`，命中时重跑校验；`plan_usage` 百分比支持浮点字符串（`"85.5"` 不再被 `int()` 吞成 0 → 假红）
- **Android `ApiClient.kt`**：补 `defaultBusinessCodeCheck`（if/else 分流，避免 Elvis 在 envelope 通过时误跑）；畸形 code / 空 msg / 非 JsonObject 响应判失败；URL 非法归新增 `ErrorKind.CONFIG`；对外文案脱敏。`ResultParser.kt` balance 缺失保持 ERR、plan_usage 取全部模型最差、阈值链抽 `resolveMinBalance` 并补 `parser.fields.alertThreshold` 级
- **两份 `refresh-mimo-cookie.py`**：统一「HTTP 200 + body 无业务错误码 + `data.balance` 存在」才写凭证并打成功标记；失败结论走 stdout（含重新登录指引）

### 安全：凭证与缓存（P0-2）
- `fetch_api` 与两份刷新脚本改 `curl --config -` 从 stdin 传 header，API Key / MiMo 会话 Cookie **不再进 argv**；`security -w` 残留已在代码注明（CLI 不支持 stdin，低频路径）
- 缓存迁 `~/Library/Caches/token-eye`（Linux `~/.cache/token-eye`）：0700 目录 + 0600 `mkstemp` + `os.replace` 原子写 + 脏值当 miss；`load_cache` 校验结构
- 新增 `sanitize_menu_text` / `sanitize_param_value` / `safe_href` 拦截菜单参数注入；`_as_applescript_literal` 与启动器 `notify()` 完整转义；`recover` 脚本名过 `^[A-Za-z0-9_-]+$`；Linux `setup-keys.py` 密钥输入改 `getpass`

### Linux / Android 平台修复（P0-3 / P0-7 / P0-8）
- 新建 `linux/keyring_common.py`：`unlock_and_verify()` 一律用 `is_locked()` 复核、刻意忽略 `unlock()` 返回值，消除三个脚本对返回值语义的相反解读（不再依赖真机版本）
- `linux/install.sh`：备份带时分秒 + `cp -n`、删除前打印清单、只删两个已知 autostart 模板、systemctl 失败逐条告警；新建 `token-eye.service.in` 由 sed 注入 `@PYTHON@`/`@TRAY@`，删 DISPLAY/WAYLAND 硬编码、DBUS 改 `%t/bus`；补依赖检查与 `linux/requirements.txt`
- Android：`MainActivity` 初始加载全切 IO、`RefreshEngine` 真并发 + 密钥失效可见错误行、`RefreshWorker` 异常轮也刷小部件 + 连续失败 1→2→4→8→15 分钟递增退避、`SecretStore` 单例 + 失效重建、`SnapshotStore`/`EnabledStore` 原子写；proguard 收窄并保留 Signature、dataExtractionRules、`updatePeriodMillis=0`

### 性能与渲染（P0-9 / P1 / P2）
- `run()` 加 `fcntl.flock` 单实例锁（force 跳过）、`as_completed(timeout=25)` 总上限；`check_latest_version()` 改只读 24h 缓存，网络刷新走后台线程 + 版本号正则白名单（Mac/Linux 菜单主线程零网络阻塞）
- 命中成功缓存不再写历史；`days_left`/`minBalance`/`ttl` 脏值容错；curl 退出码 28/6/7/35/60 分类；`parse_provider` 改传 aware datetime（修非北京时间系统峰谷判定错位）
- 修既存 flaky：`test_days_left` / `test_days_left_alert` 历史首点写死 `-86400`，内部重取时间跨 1 秒即排除边界点，改 `-86000`

### 配置清理（推翻 2026-10-05「死配置不动」拍板）
- 从 `providers.json`、Android assets 副本、`provider-templates.json`、`add-provider.py` 向导、README 示例与测试 fixture 中移除 `display.unit` / `parser.statusMap` / `fields.*Status` / `fields.*Total` 六类死键，以及空转的 `cache.status` 与永不生效的根 `alerts` 段
- Schema 仅把这些键标 `deprecated` 保留定义以兼容旧配置；**`barLength` 保留**（`token_eye.py` 仍在读）

### 护栏：跨端配置同步（P0-6）
- **`scripts/check-config-sync.py` 白名单改显式常量 `ANDROID_EXCLUDED = {"mimo","qwen"}`**：旧实现按 `refreshParam` / `parser.type=command` 字段动态剔除，任何新增的这两类平台（或既有平台被误改成这两类）会被静默视为「Android 理应没有」而绕过比对、CI 全绿。现在白名单外一律逐字段比对；白名单内平台误入 assets 也会报错
- **成功信息改用真实计数**：打印「已同步 M / 剔除 K」并断言 `根 N - 剔除 K == 已同步 M`（旧版取根目录全量计数，实测打印「5 个 provider」但 assets 只有 3 个）。`check()` 之外新增 `sync_counts()` 供 `main()` 取数
- `tests/test_config_sync.py` 把原「动态豁免」两个用例改为覆盖显式白名单，补「白名单外新增 provider 未同步必须报错」「白名单内平台误入 assets / 根节点误删报错」「计数不变式」等用例（17 例）
- **新增 2027 节假日表**：`holidays/2027.json` 与 `android/app/src/main/assets/holidays/2027.json` 逐字节一致（上游已公告，34 条 / 放假 29 / 调休 5，未伪造数据）

### 节假日护栏（P0-5）
- **`scripts/update-holidays.py` 不再「失败也 exit 0」**：区分「上游尚未公告（`days` 为空，打印 `未生成 <年>.json（未公告）` 警告、可 exit 0）」与「下载全部失败 / 数据校验失败（必须非 0）」；必需年份既无上游数据又无本地文件也返回非 0
- `validate()` 补 `data["year"] == year` 与所有 `date` 前缀属于该年，拒绝错年份 / 投毒数据写入；`main()` 结束打印 `holidays/` 实际生成 / 已存在文件清单
- `tests/test_peak_window.py` 补「当年节假日表存在且 `days` 非空」断言（不硬断言次年，可能尚未公告）

### CI / Makefile 覆盖（P0-4）
- **`.github/workflows/ci.yml` 新增独立 `android-test` job**：`setup-java@v4`（temurin 21）+ `setup-android@v3` + `setup-gradle@v4`，运行前生成 `android/local.properties`（`sdk.dir=$ANDROID_HOME`），跑 `./gradlew :app:testDebugUnitTest --no-daemon`——Android 51 例 Kotlin 单测从此进 CI
- 现有 job 扩到 `python3 -m py_compile swiftbar/*.py scripts/*.py linux/*.py linux/scripts/*.py`、`bash -n linux/install.sh`；ShellCheck 覆盖 `swiftbar/token-eye.sh` 与 `linux/install.sh`（后者 `-S error` 容忍历史风格问题，避免 CI 必红）
- 新增「版本号一致性 / CHANGELOG / Android 派生」与「节假日表覆盖当年」两步校验

### Makefile 与 CI 对齐
- `PY_FILES` 改 `$(wildcard swiftbar/*.py scripts/*.py linux/*.py linux/scripts/*.py)`（补齐 `linux/*.py`、`linux/scripts/*.py`、`scripts/add-provider.py`）
- `make lint` 增加 `linux/install.sh` / `scripts/check-version.sh` 的 `bash -n` 与可用时 ShellCheck（缺失则跳过）
- **新增 `scripts/check-version.sh`**：校验 `token_eye.py` VERSION ↔ `token-eye.sh` bitbar.version ↔ `CHANGELOG.md` 条目，并静态确认 Android `build.gradle.kts` 仍从 `token_eye.py` 读取 VERSION；挂到 `make lint` 与 CI
- `make check` 现在覆盖当年节假日表；`make -n check` 与 CI 主要步骤对齐

### Schema 收紧 / 计数修复（P1-3）
- `schema/providers.schema.json` 全部 13 处 `additionalProperties: true` 收紧为 `false`（含 `provider` / `api` / `parser` / `alert`），拼错字段不再静默进生产；`provider` 用 `if/then/else` 表达「`parser.type == "command"` 必填 `parser.command`，否则必填 `api.url` 与 `keychainService`」
- `scripts/validate-schema.py` 补最小 `if/then/else` 条件必填支持（if 子模式只用于选分支、不上报错误），现有 5 个 provider 仍全部通过
- `scripts/check-colors.py` 旧字符串 `nameColor` 分支补齐明细打印，与「共检查 N 处」计数口径一致

### 文档
- `README.md` 支持平台表补智谱 GLM / 千问（共 5 个），Android 范围改为 3 个并说明 mimo / qwen 剔除原因；模板名「阿里云百炼」→「千问（qianwen CLI）」；「三端读同一份 `providers.json`」改为根目录 / assets 手工副本 + `check-config-sync.py` 保证一致；CI 描述补跨端配置同步与 ShellCheck
- `DESIGN.md` CI 清单补跨端配置同步；`AGENTS.md` 补跨端口径铁律（字段缺失＝错误态 / envelope 校验 / 取最差状态，以共享契约测试为准）与显式白名单口径；`docs/provider-research-20261007.md` 文首标注 0.23.16 已落实

### 护栏：跨端共享契约与构建期同步（P1-1 / 推翻「手工副本」拍板）
- 新增 `tests/fixtures/cross_platform_cases.json` 作为三端口径**唯一真源**（14 组用例：业务码放行/拦截、balance 字段缺失、不可解析值）；Mac/Linux 由 `tests/test_contract.py`、Android 由 `ContractTest.kt` 消费同一份并进 CI。AGENTS 铁律从「必须有共享契约」改为「已落地」
- 新增 `scripts/sync-android-assets.py`：Gradle `preBuild` 自动从根配置按显式白名单生成 Android assets 副本（内容无变化不写文件，不弄脏工作区）；`--check` 只读校验进 `make validate` / CI；`tests/test_android_assets_sync.py` 钉住生成脚本与 `check-config-sync.py` 的 `ANDROID_EXCLUDED` 同值。**手工拷贝不再是必需动作**，改完根配置仍要重打 APK 重装
- `days_left()` 改为仅在配了 `alert.daysLeft` 时计算（当前 5 个 provider 均未配，省每轮全量读盘）；修 `ContractTest.kt` 的 nullable 编译告警
- README 支持平台表次序对齐 `providers.json` 数组（MiMo 第三、智谱 GLM 第四）；用例数校准
- 测试规模：Python **290 例**、Android **73 例**，全绿

## [0.23.17] - 2026-11-05

### 新增（千问登录自动恢复）
- **`parser.recovery`：command 型平台的登录自愈**。命令执行失败（如千问 `TOKEN_EXPIRED`）时自动运行 `scripts/<recovery>.py`，按**退出码**判定：`0`=已恢复（当轮直接重跑命令，余额立刻回来）、`3`=已发起登录、等待浏览器授权、其他=失败。冷却分状态（ok 5 分钟 / waiting 2 分钟 / fail 15 分钟），菜单「刷新」与「🔑 重新登录 X」都跳过冷却
- **`scripts/qwen-login.py`：千问 device flow 自愈**。千问 token 约 2 天过期且**没有 refresh token**，过期只能重走设备码授权。脚本自动 `login --init-only` 取授权 URL → 打开浏览器 → **detached 后台进程**跑 `login --complete` 轮询（不阻塞 30 秒一轮的菜单渲染）→ 授权完成写入钥匙串，下一轮渲染自动出余额。浏览器仍登录着千问账号时授权页直接确认（实测 7 秒全自动），账号掉登录才需手动点一次。待授权会话存 `qwen-login-pending.json`，未过期时复用而非重复申请
- 菜单错误分支新增「🔑 重新登录 千问」兜底入口（`param1=recover param2=qwen-login` → `token-eye.sh` 的 `recover` 分支，带 `--force`）

### 修复
- **千问「显示不出余额」实为错误文案被吞**：CLI 把错误 JSON 打在 stderr，旧实现取「最后一行」只拿到收尾的 `}`，菜单显示一个花括号，看不出是登录过期 → 新增 `_cli_error_detail()`，先解 `error.message` / `error.code`，取不到才退回末行（现在显示 `配置/鉴权错误: Token expired. Run: qianwen login`）
- 错误菜单里自愈失败原因的前缀（「↻ 自动刷新未生效:」）改由追加方给出，避免把「🔑 等待浏览器授权」这类**非失败**提示也套上「未生效」字样

## [0.23.16] - 2026-10-29

### 新增
- **`command` 型 parser**：执行外部 CLI 并解析其 stdout JSON，字段映射复用 `balance` 的 `fields.balance` / `fields.currency`，渲染 / 告警 / 历史 / 缓存全部沿用。用于**没有 HTTP 余额接口、只有官方 CLI** 的平台。不需要 `api` / `keychainService`（凭证由 CLI 自己管）；不走 shell（列表传参，无注入面）；`command` / `args` 支持 `~` 展开；`timeout` 默认 10 秒。错误分类：命令不存在 / 非零退出（取 stderr 末行）/ 非 JSON / 超时
- **千问余额**（`qwen` provider）：千问 AI 平台（`platform.qianwenai.com`）在百炼之外独立存在，**没有可用的 HTTP 余额接口**（`api/v1/usage`、`account/quota` 等 6 个候选全 404；网关 `platform-api.qianwenai.com/data/api.json?action=BroadScopeAspnGateway` 缺签名，6 种请求体全 `AccessDenied`）。改用官方 CLI `@qianwenai/qianwen-cli`：`qianwen billing balance summary --format json` → `availableAmount` / `currency`

### 说明
- **Android 不支持 `command` 型**：手机无法执行外部 CLI，`check-config-sync.py` 已把该类型加入「允许在 assets 侧剔除」的白名单（与 `refreshParam` 同处理）
- 千问 CLI 安装：`npm install --prefix ~/.local @qianwenai/qianwen-cli`，再 `ln -sf ~/.local/node_modules/.bin/qianwen ~/.local/bin/qianwen`；登录 `qianwen auth login`（设备码授权，凭证存系统钥匙串）
- **千问 CLI 的登录态约 2 天过期**（`expires_at`），到期后需重新 `qianwen auth login`；过期时菜单会显示 CLI 返回的错误原文
- 单次 CLI 调用约 2.8 秒（Node 启动），缓存沿用 `balance` 的 300 秒
- 模板库 `qwen` 由 `status` 改为 `command`；`add-provider.py` 向导支持 command 型

### 文档（更正「Linux 端仍保留近 7 天柱状 / 预计可用」的错误说法 + 发版节奏约定）
- **发版节奏（2026-10-19 Jimmy 认可，详规见 AGENTS.md）**：纯 cosmetic 配置改动默认不单独打 tag，攒进 `[Unreleased]` 随下一个真改动发版；只有「手机要拿到该改动（APK 版本由 VERSION 派生）」或「需要独立回滚锚点」才升版本发版
- `linux/` 不是独立实现的渲染层，而是零改动 `import swiftbar/token_eye.py` 的注入层（托盘只把核心产出的 `lines` 渲染成菜单）→ v0.23.14 移除这两项后 **Linux 一并生效**，原文「Linux 版未动/仍保留」有误
- 同步更正 `linux/README.md` 的能力描述、AGENTS.md 与 DESIGN.md 的相关条目

## [0.23.15] - 2026-10-19

### 变更（平台显示次序：MiniMax 置顶）
- `providers.json` 的 providers 数组次序改为 **MiniMax → DeepSeek → MiMo → 智谱 GLM**（2026-10-19 用户要求：MiniMax 放最上面，DeepSeek 紧随其后）
- 菜单次序 = 配置数组次序（`run()` 按 providers 顺序分发、`render()` 按同序输出），改配置即可，无需动代码
- Android `assets/providers.json` 同步同一次序（跨端校验按 `id` 比对、与顺序无关，但两端保持一致更好；手机端要看到新次序需重装 APK）
- Linux 读同一份 `providers.json`，次序一并跟随

## [0.23.14] - 2026-10-19

### 变更（mac 版菜单精简：去掉「近 7 天」柱状图与「预计可用 ~N 天」）
- 余额类详情的「近7天: ▁▁▁▁▁▁█」一行删除。实测该图信息量很低：DeepSeek 近 7 天只有今天有值，MiMo 只有 10-18 掉的 0.06，GLM 全 0 —— 24 字符宽换来的是一排空柱
- 连带删除只为它服务的 `daily_spend_series()` / `sparkline()` 及 7 例单测（229 → 222）
- 「预计可用 ~N 天」从菜单移除（24h 速率外推，一次大请求就能把它拉得很短）。`days_left()` **保留**，继续服务 `alert.daysLeft`，只是不再展示
- 余额类详情现在只剩一行「今日消耗 ¥x.xx」，且**当天余额没下降就不显示**（零消耗日不占高度）
- **MiMo 打开派生统计**（去掉 `display.showDerived:false`）：今日消耗对 DeepSeek / MiMo / GLM 一视同仁。留意 MiMo 余额一个月只掉 0.38、GLM 38 条快照全是 9.97131273 —— 短期内这行很可能一直不出现，那是「今天真没扣余额」的意思，不是坏了
- 快照历史 / `dailySpendMax` / `daysLeft` 告警**都不受影响**（仍照常累积/计算）
- **Linux 版一并生效**（`linux/` 是零改动 import 同一份 `swiftbar/token_eye.py` 的注入层，托盘只负责把 `lines` 渲染成菜单）；原文「Linux 版未动（仍保留）」有误，2026-10-19 更正

## [0.23.13] - 2026-10-19

### 修复（MiMo 刷新失败的真实原因被隐藏，误导向「重新登录」）
- **区分「权限不足」与「会话过期」**：macOS 27 起浏览器数据目录受系统策略保护（`kTCCServiceSystemPolicyAllFiles`），未获「完全磁盘访问权限」的进程连 `open()` 都是 `EPERM`，读到的只是 `no such table: cookies`。刷新脚本现在识别这一情形，结论行明说「需给 SwiftBar（或运行本脚本的程序）开完全磁盘访问权限」，不再一律让人去浏览器重新登录
- **错误结论改走 stdout 末行**：`token_eye.py` 从脚本 stdout 挑「错误:」行写 flag/菜单，`sys.exit(str)` 只写 stderr 会让菜单只剩「警告: …」过程噪音
- **菜单补齐失败原因**：错误分支原先只渲染 `lines[0]`，把「↻ 自动刷新未生效: …」整行吞掉；现在逐行展示，自愈/主动续期两条路径去重后各自一行
- **刷新动作的通知与菜单**：失败通知优先取「错误:」结论行；权限不足时额外给「🔧 打开完全磁盘访问权限设置」入口（不再只给「重新登录」）
- 自愈返回值与 flag 统一用同一个结论行（旧实现返回 stdout 末 150 字符，菜单里显示成半截 `1] Operation not permitted…`）

## [0.23.12] - 2026-10-19

### 修复（Linux 托盘钥匙环解锁体验）
- **解锁超时 10s → 60s**：`gcr-prompter` 首次经 D-Bus 激活本身要几秒，加上用户输密码的时间，10s 常在密码框刚出现时就被放弃，表现为「点了没反应」（2026-10-19 单位机实报）
- **点击即有反馈**：点「解锁钥匙环并刷新」后立即 `notify-send`「正在请求解锁…」，不再静默等待
- **解锁防重入**：进行中重复点击直接忽略，避免堆出多个等待线程；超时提示改为「解锁超时（密码框可能未弹出），请重试」

## [0.23.11] - 2026-10-19

### 修复（Linux 托盘钥匙环路径——单位机实战反馈）
- **B1 解锁语义修正**：secretstorage 2.3.x 的 `Collection.unlock()` 返回「是否被用户取消」（True=取消，False=成功），旧代码把 False 当失败——锁定态下输对密码也会静默返回空、全平台误报「未配置 Key」。现按正确语义处理，密码不对另有明确提示
- **B2-b 读路径只读不解锁**：`linux_get_key` 不再在读取路径触发解锁（旧实现嵌套跑 GLib 主循环且无超时，提示框不关闭就永久卡死刷新线程）。新增 `probe_keyring_state()` 只读探测 + `ensure_keyring_unlocked(timeout)` 带超时解锁（用户点击触发，超时 10 秒）
- **B3 锁定态 UI 出口**：锁定时菜单显示「🔒 钥匙环未解锁 → 点击解锁并刷新」（与真未配置 Key 区分），`notify-send` 限频提醒（标记文件 1 小时一次）；`--check` 自检同步提示锁定态
- **B4 刷新重入锁**：30 秒定时器无条件触发的 daemon 线程加非阻塞重入锁，某轮卡住不再逐轮堆积

### 改进（自启动去重，upstream 单位机补丁）
- `install.sh` 自启去重重写：覆盖 `token-eye.desktop`（旧模板，Exec 直跑 python3 → 真双实例）与 `token-eye-start.desktop`（Exec=systemctl start → GUI 开关失真）两个历史命名，先备份（`~/.workbuddy/tmp/token-eye-autostart-<日期>/`）再删，删完 `compgen` 自检
- **删除仓库内旧模板 `linux/token-eye.desktop`**（双实例地雷）
- 开机自启唯一来源 = systemd user service；README 补「开机自启」小节，说明桌面自启列表不出现 Token Eye 是预期行为
- 新增 `tests/test_linux_keyring.py`（12 用例）：假 secretstorage 模拟解锁/取消/超时/重入，锁死 B1 语义与 B2-b 只读约束

## [0.23.10] - 2026-10-19

### 修复
- **Linux 侧补全 GLM 支持**：`setup-keys.py` / `diag-keyring.py` 的 SERVICES 列表漏了 `GLM_API_KEY`（v0.23.8 新增的 zhipu provider 用的就是这个名字），导致脚本写入智谱 key 报「未知 service」——补齐后 Linux 用户可用 `setup-keys.py GLM_API_KEY` 写入；diag-keyring 三处硬编码「3 个」同步改「4 个」
- 文档同步：`linux/README.md`「密钥管理」补智谱行；根 README Keychain 命令补 `GLM_API_KEY`，并修正 MiMo 服务名笔误（`MIMO_API_KEY` → `MIMO_PLATFORM_TOKEN`，与 providers.json 对齐）；`install.sh` 结尾提示加入智谱

## [0.23.9] - 2026-10-19

### 改进
- **Android 小部件排版自适应**（用户反馈：2 格高时内容挤在顶部、下方大片空白，行距又太大）：
  - 修复富余高度分配：`spare` 原本除以 `n+1`，但实际只用了 n 个间距（标题后 1 + 行间 n-1）→ 改为 `/ n`，2 格高不再有底部空洞
  - 改为垂直居中（原 `Top` 对齐把所有余量堆在底部），上下留白对称
  - 行距上限 30 → **12dp**：行距只做呼吸感，多余空间交给居中，不再把三行拉散
  - 字号按高度分档：2 格数据行 13 → **15sp**，靠字号而不是空隙填充空间；1 格保持 13sp 紧凑
  - 标题从固定 10sp 改为跟随尺寸（2 格 15sp / 1 格 11sp），更新时间 9 → 11sp
  - 标题行改为「装得下才显示」（原固定 `h >= 72dp` 判定），1 格多行时自动让位给数据
  - 状态点由方块改圆点（`cornerRadius(size/2)`）

### 说明
- 1 格高可完整显示「标题 + 3 行数据」；4 行以上时自动隐藏标题优先保数据
- 仅 Android 侧改动，Mac / Linux 不受影响
- **MiMo 只显示余额**（`display.showDerived=false`，v0.23.8 引入，本版延续）：不再显示「今日消耗 + 预计可用」与「近 7 天」两行派生统计，MiMo 用量稀疏、柱状长期平坦，这两行信息价值低。快照历史仍照常累积，关掉再开回来不断档；`alert.dailySpendMax` / `alert.daysLeft` 告警不受影响

## [0.23.8] - 2026-10-19

### 变更
- **新增 `display.showDerived`（默认 `true`）**：`balance` 类 provider 设 `false` 时只显示余额，隐藏「今日消耗 + 预计可用」「近 7 天」两行派生统计。MiMo 按此配置（用量稀疏，柱状长期平坦，两行信息价值低）。快照历史与每日消耗仍照常累积/计算 —— 关掉再开回来历史不断档，`alert.dailySpendMax` / `alert.daysLeft` 告警不受影响

### 新增
- **智谱 GLM 余额**（`zhipu` provider，`balance` 型）：`GET www.bigmodel.cn/api/biz/account/query-customer-account-report`，字段 `data.availableBalance`。鉴权用 `authPrefix: ""`（裸 API Key，实测带 `Bearer ` 也能通，与官方前端一致用裸 Key）。**不需要 Cookie**，与 MiMo 的会话 Cookie 机制无关
- **`api.envelope` 业务码校验**：国内平台常用 `HTTP 200 + body.code` 表达错误，只按 HTTP 码判定会把无效 Key 渲染成 `✅ ¥?` 假绿。配置后非 `okCodes` 的响应走鉴权错误分支并显示平台原文（如智谱「令牌已过期或验证不正确」）。Mac `apply_envelope` / Android `envelopeError` 同口径，未配置时行为不变；响应缺该字段时一律放行

### 说明
- 智谱余额接口是官网前端在用的内部接口（官方文档未收录），只认 API Key、无 Cookie、无会话过期问题
- 智谱 Coding Plan 额度接口（`/api/monitor/usage/quota/limit`）同样只认 API Key，但未订阅套餐时返回 `code:500 当前用户不存在coding plan`，本期未接入
- 千问（阿里云百炼）**按量计费查不到余额**：`api/v1/usage`、`api/v1/account/quota`、`compatible-mode/v1/models/quota` 等 6 个候选路径实测全 404；余额在阿里云账号层面，需 BSS AccessKey 签名接口。模板库保留 `status` 型（仅验 Key 有效）
- 模板库 `glm` 由 `status` 升级为 `balance`；`qwen` 保持 `status`
- 测试：Python 217 例（新增 envelope 9 例，含「无效 Key 不许假绿」端到端）、Kotlin 51 例（新增 7 例）

### 修复
- **Android 单测在周末必挂**：`peakWindow_empty_holiday_table_degrades_to_weekdays` 只匹配「空闲/节假日/高峰」，周六日文案是「周末」→ 抛 `NoSuchElementException`。补齐匹配集合，测试不再依赖运行当天是星期几

## [0.23.7] - 2026-10-18

### 修复
- **重新登录 MiMo 后点刷新仍 401 / 刷新 Cookie 失败**（用户实报）：刷新脚本按 Edge → Chrome → Brave → Arc 顺序提取，**只要某浏览器凑齐 4 个 Cookie 就直接写 Keychain，不校验有效性**。于是「在一个浏览器重新登录 MiMo、另一个浏览器还留着过期的完整 Cookie」时，脚本拿旧 Cookie 去验 → API 401 → 报刷新失败，**永远试不到刚登录那个浏览器**。改为每个浏览器提取后先调 balance API 校验，`200` 才写 Keychain，否则继续试下一个；全部无效时明确提示「请在浏览器重新登录，登录完成后等 5 秒再重试」。Mac / Linux 两端同修

### 改进
- **刷新失败后的引导**：失败菜单新增「🌐 打开 MiMo 平台重新登录」和「🔄 登录后重试（提取新 Cookie）」两项；会话真失效时系统通知直接说「MiMo 登录已失效：请在登录页重新登录，完成后点菜单『🔄 登录后重试』」，不让用户从长句里自己找
- 逐浏览器校验会累加耗时：单次校验 curl 超时 8 → 5 秒，自愈/主动续期子进程超时 30 → 60 秒

### 说明
- 典型使用路径：离开几天回来 → 点菜单「刷新」（自动刷 Cookie + 重拉）→ 出余额；Cookie 彻底失效时按提示重新登录，再点「🔄 登录后重试」即恢复
- Mac/Linux 侧改动，Android 不受影响

## [0.23.6] - 2026-10-14

### 修复
- **MiMo 余额断显（第三次，根因确认）**：Chromium 系（Edge/Chrome）Cookie 库用 rollback journal 模式，浏览器写事务进行中时**文件级拷贝会拷出不一致副本** → SQLite 打开报 `no such table: cookies` → 刷 Cookie 失败（10-09 / 10-12 / 10-14 三次同一报错）。改为**优先 SQLite 只读直连原库**（引擎级一致读，不再依赖文件拷贝），直连失败才退化为拷贝快照并重试 3 次；Mac / Linux 两端同修
- **点「刷新」失败后菜单仍显示旧错误**：`--force-refresh` 那轮若仍失败，会把错误写进 10s 短缓存，紧随的 `refresh=true` 重渲（普通渲染）随即命中该缓存 —— 菜单照旧显示错误、也看不到失败原因（`self_heal_err` 不进缓存），用户以为「点了没反应」。现在主动刷新失败不落该缓存，重渲会真实重试：成功直接出余额，仍失败则显示带原因的完整错误菜单

### 说明
- 另查明「断显数天」的放大因素：**Mac 睡眠期间插件不运行**（同期 DeepSeek 历史同样大段空白，非 MiMo 独有），唤醒后 MiMo 会话 Cookie 已过期才触发刷新
- Mac/Linux 侧改动，Android 不受影响
- 测试 204 → 205（新增「主动刷新失败不留错误缓存」）

## [0.23.5] - 2026-10-12

### 修复
- **MiMo 余额断显根因修复**（10-09 / 10-12 两次实报，模式一致）：刷 Cookie 脚本拷贝浏览器 Cookie 库时用**固定临时路径**（Mac `/tmp/edge_cookies_tmp.db`、Linux `/tmp/te_cookies_tmp.db`），自愈与主动续期 / 多浏览器 / 手动刷新并发时两个进程互相覆盖同一个临时文件，拷出混拼库 → SQLite 报 `no such table: cookies` → 刷新失败、菜单只剩错误状态；下轮无并发时重试又自愈。现改为按「进程号 + 库路径哈希」派生唯一临时文件，Mac/Linux 两端同修

### 改进
- **自愈触发放宽：凡请求失败都先刷一次 Cookie 再重拉**（用户提议）：原先仅在 client 鉴权错误（4xx）时触发，但断显时段的失败类型无法回溯——不细分失败种类，失败即试刷。代价可控：失败 60s 冷却、成功 30min 防抖、手动点「刷新」照旧跳过冷却；网络错误时多读一次浏览器 Cookie 库（毫秒级）+ 多打一次 API

### 说明
- 两案均为 Mac/Linux 侧，Android 不受影响
- 测试 204 例通过

## [0.23.4] - 2026-10-06

### 修复
- **MiMo 主动续期成功后菜单仍显示旧错误**（用户实报）：`refreshInterval` 到点触发主动续期时，脚本自己已验过新 Cookie 有效（HTTP 200）、keychain 里已是新的，但代码**只写了条debug 日志、没重新拉取** —— 本轮 `fetch_result` 仍是「续期前」那次的结果（旧的 401），菜单要一直红到下个渲染周期。自愈路径（401 → 刷新 → 重拉）本来就有这个「刷新后重试」，主动续期这条漏了。现已补上：续期成功后立刻用新 Cookie 重拉一次
- **失败原因不留痕**（用户建议，排障效率）：Cookie 刷新失败时标记只写 `<时间戳> fail`，原因被丢掉，排障只能靠时间线反推。现在
  - 自愈失败：标记写 `<ts> fail <原因末行>`，冷却判定仍只看前两段（向后兼容）
  - 主动续期失败：原因写进**独立标记** `token-eye-proactive-fail-{id}.flag`（不写 `lastrefresh` —— 推进它会触发 interval 冷却、让失败后 6 小时内不再重试，与「失败不推进标记、下轮继续试」的原语义冲突）；续期成功时清掉该标记
  - 两者原因都会累积显示在错误菜单里（`↻ 自动刷新未生效: ...`），用户能直接看到「钥匙串未解锁」之类的话
- `self_heal_err` 初始化从 fetch 分支移到函数开头：命中缓存的早退分支不经过 fetch 段，原先读它会 `NameError`（既存隐患，本次一并修）

### 说明
- 测试：200 → 204（新增续期后重拉、续期失败原因入菜单、失败标记带原因、冷却解析兼容 4 例；已验证把「续期后重拉」代码删掉后测试会红）
- Mac/Linux 侧改动，Android 不受影响

## [0.23.3] - 2026-10-06

### 修复
- **网络恢复后小部件仍不自动刷新**（v0.23.2 的漏网之鱼，真机复测发现）：v0.23.2 只让 `RefreshWorker` 在失败时返 `Result.retry()`，但 **WorkManager 周期任务不支持 retry**（会被忽略），周期下限又是 15 分钟、MIUI 省电还会往后压。实测断网恢复后静置 3 分钟，周期任务根本没被调起。改为任何一轮失败都主动排一个「失败接力」任务（延时 1 分钟、`REPLACE` 避免自我阻塞），由它重试并在再失败时续排
- **在 App 内点「立即刷新」失败后不自愈**：该路径直调 `RefreshEngine`、不经过 Worker，因此没有接上自愈。现已与 Worker 共用同一套 `enqueueRecovery`
- **陈旧态卡住不重拉**：失败时 `successAt` 保持「上次成功」不变，而 balance 的 TTL 有 300 秒 —— 网络刚恢复的那一轮若距上次成功不足 TTL 就会复用旧结果、压根不发请求，`anyFailed=false` → 不重试 → 永远停在陈旧态。缓存判定新增条件：上次结果为陈旧时**必须重新拉取**（`RefreshEngine.canReuse()`，纯函数可单测）

### 验证
- 真机（小米 14 / Android 16）完整链路实测：飞行模式断网 → 点刷新 → 余额保留 + 标「数据陈旧」+ 黄点 → 关闭飞行模式后**完全不碰手机**，50 秒内自动回绿（`21:24:10` 断网 → `21:25:10` 接力成功）
- 测试：43 → 44（Kotlin，新增 `staleResult_mustNotBeCacheValid` 锁住陈旧项必须重拉）

## [0.23.2] - 2026-10-06

### 修复
- **桌面小部件断网后卡在「网络错误」不再自愈**（三处叠加）：
  1. 单平台拉取失败时 `RefreshEngine` 内是 `continue`（不抛异常），而 `RefreshWorker` 无条件 `Result.success()` → WorkManager 认为任务正常完成，**既不重试也不退避**，断网一次后就永久停在错误态
  2. 失败结果整条覆盖快照，把小部件本该显示余额的位置换成了错误文案
  3. 失败时 `successAt` 留空导致缓存判定恒过期，反复打 API

  现在：失败时保留上次成功的数据（余额照常显示，只标「数据陈旧」+ 黄点），并返回 `Result.retry()` 让 WorkManager 按退避策略尽快自愈。

### 变更
- 小部件/App 内新增「数据陈旧」状态：圆点变黄、状态标签显示「正常（数据陈旧）」，详情末尾追加失败原因。**余额/百分比照常显示**——旧数字比「网络错误」有用得多
- 陈旧数据用独立的 `ProviderResult.stale` 标记而非改 `status`：混成 WARN 会与「余额真的低于阈值」的告警混淆，连续多轮失败还会叠加放大
- 连续多轮失败时只保留最后一条失败说明，不堆成一长串

### 说明
- 测试：38 → 43（Kotlin，新增 `StaleResultTest` 覆盖兜底显示/首轮失败/上次也是错误/未配置密钥/连续失败不叠加）
- Android 侧改动，不影响 Mac/Linux 插件

## [0.23.1] - 2026-10-06

### 修复
- **配置写错时菜单不再全白**：`schema_validate` 校验 `peakWindow.hours` / `weekdays` 时直接 `int()` 转换，非数字值（如 `[["oops",12]]`）抛 ValueError 穿透整个渲染流程 → SwiftBar 只拿到空输出、菜单栏空白且没有任何提示。现在统一转为「配置错误」菜单逐条列出问题项。
- **Android 恢复通知永久失联**：余额告警阈值来自 `parser.defaultMinBalance`（provider 未配 `alert` 段）时，告警能正常发出，但余额回升后的「已恢复」通知条件写死了 `alert.minBalance`，永远发不出来。改用已解析的完整阈值链结果。
- **Android 用量状态取反了**：「取最差状态」误用 `minBy`，而 `Status` 枚举序是 OK<WARN<ERR，实际取到的是最好值 —— 5h 周窗正常、7d 周窗无数据时整体判为正常并显示绿色。改为 `maxBy`。
- **Android 小组件首装崩溃**：`rows` 为空（刚装 App、密钥未填）时排版计算访问空列表越界，小组件打不开、连「点按刷新（未配置密钥）」的提示都显示不出来。
- **Linux 托盘历史文件无限增长**：漏掉了 Mac 版每日一次的历史保留期清理。

### 变更
- **Android 用量分档与 Mac 侧对齐**：统一按「已用%」判定（<80 正常 / 80-99 临近 / ≥100 耗尽），耗尽（剩余 ≤0）判错误而非仅警告；`parser.pctDirection` 不再被忽略，`"used"` 口径的 provider 不会被算反。
- 清理死代码：Android 侧 `barLength` / `display.unit` / `nameColor` 三个零使用字段与已废弃的 `intervalStatus` / `weeklyStatus` 读取路径（配置里的键保留，不影响旧配置校验）；Linux 侧三个定义即废的函数与变量；插件启动器里一个永远走不到的模块探测分支。

## [0.23.0] - 2026-10-05

### Removed

- **删除 Android「剪贴板导入配置」入口与整个 `filesDir` 配置覆盖层**（`MainActivity.kt` 按钮 + `ConfigRepository` 的 userConfig 系列方法 + 仅服务该功能的 `validateConfigJson`，净 -85 行）：旧实现里 `filesDir/providers.json` 优先级高于 `assets/providers.json`，一旦存在就**永久遮蔽**内置版且永不过期 —— 也就是「重装 APK 但手机端配置不更新」。更隐蔽的是**启用/停用开关的 `toggleProvider` 同样往 filesDir 写整份配置**，所以「点一次开关」就足以触发冻结，v0.22.1 修的那个节假日倒计时 bug 正是这么来的。该功能对实际使用零价值（配置改动本来就走 git 改根目录 → 拷 assets → 重打 APK，另有 `check-config-sync.py` 在 CI 兜底），纯负债

### Added

- 新增 `EnabledStore` 承接启用/停用：只持久化 `{"providerId": false}` 这样的极简映射，**不存配置本体**，覆盖统一在 `ConfigRepository.load` 叠加（UI 与 `RefreshEngine` 自动一致，不给「显示是关的、实际还在刷」留机会）
- `ConfigRepositoryTest`（5 例）：钉住「覆盖只动 `enabled`、不丢平台、不改配置本体字段、空覆盖表原样返回」，覆盖逻辑抽成纯函数 `applyEnabledOverrides` 以便无 Android 环境单测

## [0.22.1] - 2026-10-05

### Fixed

- **Android 法定节假日期间峰谷倒计时误判为工作日**（手机显示「空闲 距高峰 1h15m」，Mac 端同期为「节假日 距高峰 2d20h」）：`ConfigRepository.load` 的优先级是 `filesDir/providers.json`（用户点「剪贴板导入配置」写入）> `assets/providers.json` 内置版，而本机那份导入配置是 9 月的旧版、缺 `parser.peakWindow.holidays` → 开关按默认值读到 `false` → `ResultParser` 里 `if (spec.holidays) holidays else emptyMap()` 把已加载的 72 条节假日表整个丢弃，退化为纯「周一至周五」判定，国庆/春节等长假期间倒计时会指向一个并不存在的高峰。**注意重装 APK 不会更新 `filesDir` 里的用户配置**，此类配置类问题第一步应查 `adb shell run-as com.coffeelab.tokeneye cat files/providers.json`
- **`HolidayTable.load` 增强健壮性**：`assets.list("holidays")` 返回空时，回退按年份硬探测 `holidays/<年>.json`（当前年 ±1），避免打包/压缩配置差异导致节假日表整份读空
- 删除 `ResultParser.parse(p, data)` 这个带默认值的旧重载：它与 `parse(p, data, alerts, holidays)` 并存，误用时 `holidays` 静默变空表、节日判定整个失效且无任何报错。带上下文参数（alerts / holidays / 密钥）的方法一律不给默认值，让编译期强制调用方显式传入

### Added

- **端到端回归测试**（`ParserTest`，2 例）：此前 `PeakWindowTest` 只覆盖纯函数，测不到「配置开关 → 传入节假日表 → 详情行文案」这条实际出错的链。新增用例钉住该链路，并反向守住「空表时退化为 weekdays 而非误判为节假日」；节假日表按当天动态构造（今天起连续放假、其中一个工作日置为调休上班），不受真实日历影响，任意日期运行结论都成立

### Changed

- **Android app 版本号改为跟随项目版本**（`app/build.gradle.kts`）：`versionName` / `versionCode` 在构建时从 `swiftbar/token_eye.py` 的 `VERSION` 自动读取派生（0.22.0 → versionCode 2200），不再手工维护第三处。app 版本号此前长期停在 `0.19.1`（项目已到 0.22.0），`adb shell dumpsys package` 看到的会是旧版本号；现在唯一真源就是 `VERSION`，发版时无需再动 Android 工程

## [0.22.0] - 2026-10-05

### Added

- **跨端配置同步校验**（`scripts/check-config-sync.py`，已进 `make validate` 与 CI）：比对项目根 `providers.json` / `holidays/` 与 Android 的手工副本 `android/app/src/main/assets/`，防止「改了根配置忘了拷 → 手机 App 一直跑旧规则」（峰谷时段、配色、告警阈值都靠它）。报错精确到字段路径（如 `provider「deepseek」的 parser.peakWindow.hours 与根目录不一致`）；**允许的唯一差异**是带 `refreshParam` 的平台在 Android 侧被剔除（Cookie 刷新无法移植）。新增 `tests/test_config_sync.py` 10 个用例（含「真实仓库必须同步」护栏）

### Removed

- **移除菜单「一键升级」**（`swiftbar/token-eye.sh` 的 `param1=upgrade` 分支，-118 行）：插件自己 `git fetch + merge --ff-only` 自己、串 3 个国内镜像兜底、非 git 仓库再下 tarball 解压替换。同一份镜像地址在仓库里抄了三遍，且无代理环境下 git fetch 常年失败，用户只看到「升级失败」。**版本自检保留**：有新版本时菜单顶部提示「⬆ 新版本 vX.Y.Z 可用」并给 release 链接，升级方式回到 `make install`
- 删除 `docs/providers-config.html`（353 行）：从未被 README / AGENTS.md / DESIGN.md 链接，内容与 README + schema 三方重复、各自过时。其中独有的「配置字段速查」「配置→界面位置映射」「配色说明」已并入 README，其余与 README 重复的内容直接丢弃
- 死代码：`start_of_week` / `start_of_month`（生产零调用，仅测试引用）、常量 `HISTORY_LEN`（趋势窗口下线后无生产引用）

### Fixed

- **倒计时整点不再显示多余的 `0m`**：MiniMax 重置剩整 2 小时时，Mac 显示 `2h0m`、Android 显示 `0m`——同一段逻辑在 Mac 写了 2 份、Android 写了 2 份，注释还都声称「与另一处同口径」。现在 4 份收敛为 2 份（各语言一份）：`token_eye.format_ms` 委托 `parsers.peak_window.format_countdown`，Android `ResultParser` 委托 `PeakWindow.formatCountdown`，两端一致显示 `2h`；`format_ms(0)` 由 `0m` 改为空串

### Changed

- plan_usage 不再写历史文件（`history-minimax.jsonl`）：菜单里的趋势展示早已下线，写入的数据无人读取
- 死配置字段在文档里标注废弃：`display.unit` / `parser.statusMap` / `parser.fields.intervalTotal` / `weeklyTotal` / `intervalStatus` / `weeklyStatus` 代码里零引用（v0.13 统一百分比口径后断掉的旧路径），配置键与 JSON Schema 保留仅为兼容旧配置；AGENTS.md 补「配置字段必须代码真的读了才算数」铁律
- 文档同步：README 去掉已不存在的「用量趋势线」与「一键升级」描述、新增「配置字段速查」；DESIGN.md 重写历史/趋势章节与升级路径说明；AGENTS.md 明确「历史只服务 balance 类平台」
- 测试 197 例（-2 死函数用例，+1 防漂移用例，+10 跨端同步用例）

## [0.21.1] - 2026-10-05

### 修复

- **点「刷新」不再需要等一分钟**：菜单底部「刷新」原先是裸 `refresh=true`，SwiftBar 以**零参数**重跑插件（`param1` 根本传不进来），于是 MiMo Cookie 过期时这轮自愈会撞上 1 分钟失败冷却直接跳过——**点击看着毫无反应，必须等冷却过完再点一次才出余额**。现改为显式动作 `param1=refresh-now` → 以 `--force-refresh` 跑一轮核心逻辑：忽略 10s 错误短缓存 + 跳过自愈冷却，在同一轮内完成「刷 Cookie → 重拉余额 → 直接显示新余额」。成功缓存（300s）照常复用不额外打 API，登录页弹窗的 30 分钟限频也不受影响

## [0.21.0] - 2026-10-01

### Added
- **峰谷判定支持中国法定节假日与调休**（`parser.peakWindow.holidays: true`）：原先只按「周一至周五 + 09:00-12:00 / 14:00-18:00」判定，国庆当天照旧显示 `⚡高峰`。现叠加 `holidays/<年>.json` 查表：**法定节假日（含调休放假）全天空闲**，详情行显示「节假日 距高峰 X」；**调休上班的周末按工作日算**（时段内 → 高峰，非时段 → 空闲而非「周末」）。DeepSeek 已默认开启
- 内置节假日数据 `holidays/2025.json`、`holidays/2026.json`（源自 [NateScarlet/holiday-cn](https://github.com/NateScarlet/holiday-cn)，逐条对照 gov.cn 公告，含调休上班日），零网络开销、纯本地查表；缺表/表损坏自动退化为原「周一至周五」规则，不影响余额显示
- `scripts/update-holidays.py`（`make holidays`）：每年国务院公告后一键更新下一年数据（直连 GitHub + 3 个国内镜像兜底；本地已有数据时断网只提示不改动、不误报失败）
- 测试新增 16 例（46 例全过）：国庆全天空闲、调休周六/周日算高峰、跨整段假期的倒计时（10-01 10:30 → 10-08 09:00 = 6d22h）、春节 9 连休的 9d13h 长空窗（超出旧版 7 天搜索窗口）、数据文件缺失/损坏降级等

### Changed
- **倒计时 ≥ 1 天改用 `d+h` 两级**：跨整段假期时 `距高峰 153h18m` 这种读不出来，现显示 `6d9h`（整点省略小时 → `6d`）；< 1 天口径不变（`1h30m` / `2h` / `45m`）。峰谷倒计时与 MiniMax 重置倒计时（`format_ms`，周窗最长 7 天）统一为同一口径
- `parsers/peak_window.py`：`classify()` / `next_switch()` 新增可选 `holidays` 参数（`{ISO 日期: 是否放假}`），新增 `load_holidays()` / `holiday_path()` / `load_holiday_file()` / `is_workday()` / `is_holiday()`；`classify()` 返回值新增 `is_holiday` 字段。倒计时搜索窗口由 7 天放宽到 21 天（覆盖春节 9 连休 + 前后周末）
- `schema/providers.schema.json` 与运行时 `schema_validate` 补 `peakWindow.holidays`（布尔）校验

> 说明：法定节假日的放假/调休安排由国务院逐年公告，**没有算法规律**，只能查表——这也是必须内置数据文件、并每年跑一次 `make holidays` 的原因。

## [0.20.2] - 2026-09-20

### Changed
- **Linux 版 MiMo Cookie 采集浏览器由 Edge 改为 Chromium**：`linux/token-eye-tray.py` 的浏览器偏好由 `microsoft-edge-*` 换成 `chromium-browser` / `chromium` / `chromium-browser-stable`，托盘打开的登录页与菜单控制台跳转统一走 Chromium（无 Chromium 才回退 `xdg-open`），通知文案同步改为「Chromium（…）」。避免本机系统默认的 360 安全浏览器抢走登录页；`TOKEN_EYE_BROWSER` 覆盖机制不变
- `linux/scripts/refresh-mimo-cookie.py` 浏览器扫描顺序改为 **Chromium → Edge → Chrome**（后两者保留作兜底）；`try_extract()` 新增诊断输出——Cookie 库缺失或 gnome-keyring 中无安全存储密码时打印「跳过 [X]: …」说明原因，不再静默跳过；报错文案改为引导在 Chromium 登录
- 文档同步：`README.md`、`linux/README.md`、`AGENTS.md` 的浏览器说明改为 Chromium（macOS 版仍支持 Edge / Chrome / Brave / Arc）

## [0.20.1] - 2026-09-18

### Fixed
- **Linux 版打开链接改用 Edge（不再走系统默认浏览器）**：本机系统默认是 360 安全浏览器，而 MiMo 的 Cookie 只能从 Chromium 系（Edge）解密提取——原先用 `xdg-open` 打开登录页会让用户在 360 里登录，刷新脚本读不到新 Cookie，陷入「登录了却一直 401」。新增 `linux/token-eye-tray.py` 的 `open_in_browser()`：探测 `microsoft-edge-stable` / `microsoft-edge`（等候选）优先调用（`--new-window`），无 Edge 才回退 `xdg-open`；`_open_login_page` 与菜单控制台跳转（`open_url`）统一走该函数，通知文案会说明实际所用浏览器。可用环境变量 `TOKEN_EYE_BROWSER=<可执行名|绝对路径>` 覆盖，`=default` 强制系统默认浏览器

## [0.20.0] - 2026-09-11

### Fixed
- **菜单里所有可点击项点了都没反应**（自 v0.15 系列起一直存在）：SwiftBar 的 `param1=`/`param2=` **不会传给插件本身**，只作为 `bash=` 所指定脚本的入参（上游 `MenuLineParameters.bashParams` 仅在 `params.bash` 存在时被消费）；本项目全部交互项只写了 `param1=… refresh=true`，SwiftBar 会用**零参数**重跑插件（`plugin.refresh(reason: .MenuAction)`），于是「刷新 Cookie」「一键升级」「自检」「点余额行复制」四个动作全部静默失效，观感就是点击无反应。现统一改为 `bash=<插件脚本> param1=… terminal=false refresh=true`：`terminal` 默认为 true（不写会弹出 Terminal.app），必须显式关闭；带 `refresh=true` 时 SwiftBar 会在脚本跑完自动重渲主菜单，刷新成功后余额立即恢复；路径由新增的 `action_script_path()` 解析（`SWIFTBAR_PLUGIN_PATH` → `SCRIPT_DIR` → 模块同级，取不到时退回旧写法保证菜单不空）
- **点击动作在后台执行看不到反馈**（`terminal=false` 会丢弃 stdout）：刷新 Cookie / 升级 / 复制余额 改用 `osascript` 系统通知回显结果（刷新失败附脚本关键错误行，成功不打扰）；新增 `param1=self-check` 分支，自检结果发通知摘要并把完整输出落到 `~/Library/Caches/token-eye/self-check.log`
- **同一次渲染里刷新脚本被跑两遍**：自愈成功只写 `autorefresh` 标记，紧接着的主动续期（`refreshInterval`）又跑一遍脚本；现自愈成功同时写 `lastrefresh` 标记

### Added
- 菜单项参数单测：`action_script_path()` 三级回退、`bash_action()` 格式与 `terminal=false` 强制、含空格值加引号、报错态刷新项携带 `bash=`、自愈成功写 `lastrefresh`（测试数 158 → 166）

## [0.19.3] - 2026-09-09

### Fixed
- **macOS 一键升级在无代理环境不可用**：SwiftBar 点击菜单项时是干净环境（无 `HTTP(S)_PROXY`），GitHub 直连国内常不通 → `git fetch` 挂死/失败，升级从未成功。改为：① 直连 fetch 加低速超时（约 8s 快速失败，不再无限挂起）；② 直连失败后依次尝试国内镜像 fetch（gh-proxy.com / ghfast.top / ghproxy.net，main + tags）；③ 非 git 仓库的 tarball 下载同样加镜像兜底；④ 版本自检 `check_latest_version` 在 API 直连失败时经镜像读 main 分支插件头部版本号兜底（此前无代理时连升级提示都不会出现）；⑤ 修复从项目目录直接运行时 cp 自拷贝报错退出的边界
## [0.19.2] - 2026-09-09

### Fixed
- **麒麟 Linux（Py3.8）峰谷时段不显示**：`parsers/peak_window.py` 顶层 `from zoneinfo import ZoneInfo` 在 Python 3.8（麒麟 `/usr/bin/python3`）抛 ImportError，导致 `_HAS_PEAK_WINDOW=False` 静默禁用峰谷渲染；`token_eye.py` 的 `parse_provider` 内另有一处局部 zoneinfo 硬依赖同样在 Py3.8 被吞。改为：`peak_window.py` 用 `try/except ImportError` 兜底，Py3.8 下以 `datetime.timezone(timedelta(hours=8))` 固定 +8 等价（中国无 DST）；`parse_provider` 不再直接依赖 zoneinfo，改传 naive 时间交给 `classify` 统一处理时区（含 tz 名非法回退）。测试 `tests/test_peak_window.py` 同步做 Py3.8 固定偏移兼容
- **Linux 托盘重启后误报「未配置 API key」**：默认钥匙环重启后常处于锁定态，`linux_get_key` 见锁即返回空导致全显未配置。改为先尝试 `coll.unlock()` 再读（自动解锁则无感成功，需密码则弹桌面密钥框，失败如实返回空）
- 新增 `linux/diag-keyring.py` 桌面诊断脚本：解锁 + 列出 3 个 key 是否就位 + 修复指引

## [0.19.1] - 2026-09-09

### Fixed
- **峰谷倒计时感知星期**：`next_switch` / `secondsToNextSwitch` 原先只看小时边界不看 weekdays，周五 20:00 误显示「距高峰 13h」（指向周六 09:00，实际应 ~61h 到下周一）、周六 09:30 误显示 2h30m；且 Mac 与 Android 口径不一致（Python 取下一边界、Kotlin 取下一区间起点）。统一为：高峰中（当天是高峰日）→ 当前区间结束（end=24 视为次日 00:00）；空闲/周末 → 下一个高峰日的第一个区间起点（最多向后找 7 天）
- **配置校验补齐**：`schema/providers.schema.json` 与运行时 `schema_validate` 补上 `parser.peakWindow` 定义与轻量校验（补齐项目约定）
- 清理未实现的 `unknownLabel` / `warnWithinMinutes` 死配置与文档承诺
- 测试补强：新增周末/跨零点倒计时用例（Python +5 / Kotlin +4）

## [0.19.0] - 2026-09-08

### Added
- **峰/谷时段标记（`parser.peakWindow`）**：DeepSeek 等采用峰谷定价的平台，API 不返回当前时段字段，由 `parsers/peak_window.py` 客户端按公示的本地时区规则自行判定。菜单栏余额后追加 `⚡高峰`/`🌙空闲`，详情菜单追加一行「状态 + 距下次切换」（如「高峰 距空闲 1h30m」「空闲 距高峰 10h30m」「周末 距高峰 10h30m」）。默认配置（DeepSeek）：北京时间 周一至周五 09:00-12:00、14:00-18:00 高峰，其余空闲；支持任意 IANA 时区 / 自定义工作日 / 多区间，零网络开销，parsers 模块不可用时静默降级

## [0.18.1] - 2026-09-03

### Changed
- **README 重构为分平台结构**：新增 `## 🐧 Linux 版` 使用章节（安装/管理命令/平台差异）、`## 🍎 macOS 版` 合并功能+使用方法为清晰章节、三平台（🍎/🐧/🤖）统一速览，消除「Linux 无说明、macOS 只提 SwiftBar」的割裂

## [0.18.0] - 2026-09-03

### Added
- **🤖 Android 版**（`android/` 目录，详见 [android/README.md](android/README.md)）：
  - Kotlin + Jetpack Compose + Glance 桌面小部件，Gradle 工程（AGP 8.10 / Kotlin 2.1.20），核心逻辑从 `token_eye.py` 移植（配置解析 / balance·plan_usage 解析 / 阈值链 / 刷新引擎 / 告警去重）
  - Glance 小部件：尺寸自适应（默认 3×1、最小只占 1 格高）、固定 13sp 单行自上而下排列、宽度不足时摘要降级（不换行/不放大字号）、点按立即刷新；仅显示已配置密钥的平台，错误行压缩为关键词
  - WorkManager 15 分钟周期刷新（系统下限）+ 打开 App 即时刷新
  - 密钥存 Android Keystore（EncryptedSharedPreferences），支持剪贴板导入 `providers.json`
  - 告警：NotificationChannel + 去重/恢复通知，逻辑照搬 Mac 版
  - 单元测试（ParserTest）覆盖点路径 / 余额 / 阈值 / 用量状态
  - **刻意不做**：MiMo Cookie 自动刷新（依赖本机浏览器解密，Android 无法移植），加载时剔除所有带 `refreshParam` 的平台
- **🐧 Linux (UKUI/银河麒麟) 系统托盘版**（`linux/` 目录，详见 [linux/README.md](linux/README.md)）：
  - `token-eye-tray.py`：AppIndicator3 常驻进程，复用上游核心（fetch/缓存/解析/告警/历史全部 import，零改动），GLib 定时器 30s 刷新，状态三图标（ok/warn/err），菜单行点击复制余额/打开控制台
  - `setup-keys.py`：gnome-keyring (secretstorage) 密钥管理，替代 macOS Keychain
  - `scripts/refresh-mimo-cookie.py`：MiMo Cookie 自动提取的 Linux 版（Edge/Chrome/Chromium v10/v11 AES-CBC 解密，密钥读 gnome-keyring）
  - `install.sh` + `token-eye.service`：systemd user service 一键安装（崩溃自动重启）
  - 平台适配细节：`send_notify`→notify-send、`open`→xdg-open、无 emoji 字体时菜单图标自动降级为纯文本（`fix_glyphs`）

## [0.17.1] - 2026-08-27

### Fixed
- **Cookie 刷新失败后的「锁死感」**：自愈失败冷却从 5 分钟缩短到 **1 分钟**（重新登录浏览器后最多等 1 分钟即自动拾取新 cookie）；冷却提示现在会引导「点菜单 🔄 刷新 Cookie 立即重试」（该菜单项本就不受冷却限制）；刷新脚本成功时清掉错误短缓存（`/tmp/token-eye-cache-mimo.json`），菜单点击恢复后立即重拉余额，不再闪 10 秒旧错误

## [0.17.0] - 2026-08-26

### Changed
- **详情菜单简约化（统一跨 provider 视觉）**：
  - **MiniMax（plan_usage）**：详情从 4 行收敛为 2 行（5h / 7d 各一行 label + 进度条 + %），重置时间融入 5h 行末；移除括号内「可用/耗尽临近」文字（由图标 + 颜色传达）；窗口名默认 `5h / 7d`（可由 `parser.windowLabels` 覆盖）；移除 trend 趋势行（历史继续写入以便恢复）
  - **DeepSeek / MiMo（balance）**：详情从 5–6 行收敛到 1–2 行（余额 + 今日消耗/预计可用合并行 + 近 7 天柱状）；移除 2.4h 趋势、本周/本月、「可用/不可用」副行；无消耗数据时详情退化到 1 行
  - **菜单栏图标统一**：所有 provider menu_bar 前缀加 `✅ / ⚠️ / 🔴`（余额阈值 / 用量阈值 / 不可用），跨 provider 健康度一眼可见
- **进度条口径切到「已用%」**（与 dsh-cost-meter coding plan 卡片一致）：阈值翻向 `>=80 warn / >=100 over`；源字段为剩余%的 provider（如 MiniMax）由 `parser.pctDirection: "remaining"`（默认）自动翻转；`alert.minPct` 阈值语义同步翻向（MiniMax 20 → 80）

### Added
- **告警阈值优先级链**（余额型）：API 字段（`parser.fields.alertThreshold`，预留接口）> `provider.alert.minBalance` > `parser.defaultMinBalance` > 不告警；优先级链解析集中在 `resolve_alert_threshold()`，menu_bar 图标与 `alert_check` 共用同一阈值（避免两处各算各的不一致）
- **`parser.windowLabels`**（plan_usage）：自定义窗口显示名，默认 `{"interval":"5h","weekly":"7d"}`
- **`parser.pctDirection`**（plan_usage）：`remaining | used`，默认 `remaining`（兼容 MiniMax 等历史 provider）；未来直接返回已用%的 provider 配 `"used"` 跳过翻转
- **`parser.defaultMinBalance`**（balance）：按 parser 类型兜底的余额告警阈值
- **`parser.fields.alertThreshold`**（balance）：指向 API 返回的告警阈值字段路径，平台有则自动读

## [0.16.0] - 2026-08-24

### Added
- **MiMo Cookie 半自动刷新**：新增 provider 配置 `refreshInterval`（秒），即使 cookie 仍有效也会按周期从浏览器复制最新 cookie（主动续期），保持 keychain 与浏览器会话同步、显著减少 401 触发面；当会话真正过期导致刷新失败时，自动在默认浏览器打开控制台登录页并发送系统通知（30 分钟限频防弹窗），登录后下个重试周期自动拾取新 cookie，无需再手动跑刷新脚本

### Fixed
- **401 自愈失败后冷却过久**：失败的自愈尝试原来也冷却 30 分钟，导致会话恢复（如 Edge 重新打开）后仍需手动刷新；现改为**失败后 5 分钟即可重试**，成功后才 30 分钟防抖；自愈失败原因（如「冷却中」）现在会显示在错误菜单里

## [0.15.0] - 2026-08-14

### Added
- **自检菜单项**：菜单底部「🔧 自检」一键检查 Keychain Key / 网络连通 / 插件版本一致性（`--self-check`）
- **菜单交互**：点余额行复制到剪贴板（`param1=copy-balance`）、点「今日消耗」行打开控制台（充值/账单）

### Changed
- **趋势窗口加长**：24 → 288 条快照（30s 采样 ≈ 2.4 小时），sparkline 均匀降采样保持 24 字符宽

## [0.14.0] - 2026-08-14

### Added
- **平台模板库**：`scripts/provider-templates.json` 内置 8 个平台模板（OpenAI / DeepSeek / Anthropic / Kimi / 智谱 GLM / 阿里云百炼 / 硅基流动 / MiniMax），添加向导可选模板一键生成配置
- **历史自动清理**：`history-*.jsonl` 保留 30 天，每天自动清理一次（`cleanup_history` / `last-cleanup.ts` 标记），防无限增长
- **通知提示音**：告警通知默认带系统声音（Glass），`TOKEN_EYE_SOUND` 可换声音名或设 `0` 静音

## [0.13.0] - 2026-08-14

### Fixed
- **MiniMax 状态误报「无套餐」**：新接口中 `total_count` 字段已废弃、对真实套餐也恒为 0，旧逻辑据此误判；现改为 **percent 字段优先**推导状态（≥20% 可用 / 10–20% 耗尽临近 / <10% 耗尽，与图标阈值一致），`statusMap` 仅在无百分比字段的旧接口兜底（`total=0` 才显示「无套餐」）。Starter 套餐的「5小时窗口 90%（可用）/ 周窗口 100%（可用）」恢复正确显示

## [0.12.0] - 2026-08-14

### Added
- **余额耗尽预测**：按最近 24h 消耗速率外推「预计可用 ~N 天」（`days_left`，余额类平台）
- **新告警维度**：`alert.dailySpendMax`（当日消耗上限告警）、`alert.daysLeft`（预计可用天数低于阈值预警）
- **周/月消耗统计**：详情菜单显示「本周 ¥x · 本月 ¥y」（`consumption_since` 任意窗口复用）
- **近 7 天消耗柱状图**：详情菜单显示每日消耗迷你柱状（右 = 今天）

### Changed
- **趋势行可读性优化**：括号差值改为窗口首尾差值，并显示绝对值范围（如 `¥8.17→7.39 (-0.78)`），与走势图形状一致；不再显示几乎恒为 0.00 的相邻快照差值
- 消耗统计重构为通用窗口函数 `consumption_since`（今日/本周/本月/滚动 24h 共用同一套下降量算法）

## [0.11.0] - 2026-08-14

### Added
- **当日消耗估算**：余额类平台（DeepSeek / MiMo）基于当天余额快照差值统计「今日消耗 ¥x.xx」，充值不会干扰统计（`daily_spend`，仅消耗 > 0 时显示在详情菜单）
- **plan_usage 趋势线**：MiniMax 等用量类平台记录剩余百分比历史，详情菜单显示趋势线（与余额趋势同款 sparkline）
- **告警恢复通知**：余额/用量回升到阈值以上时推送「已恢复」通知（去重，不刷屏）
- **菜单栏状态着色**：👁 标题按所有平台最差状态整体变色（任一错误→红，任一告警/缺 Key→橙）
- **一键升级**：版本自检发现新版本时，菜单出现「一键升级」（git 仓库自动 fetch+ff 合并并同步插件；非 git 仓库下载 release 包替换）
- **调试日志**：`TOKEN_EYE_DEBUG=1` 时请求的缓存命中/状态码/耗时/自愈结果写入 `~/Library/Caches/token-eye/debug.log`
- **货币符号可配置**：`display.currencySymbols` 自定义映射（如 `{"USD":"$","EUR":"€"}`），默认 USD→$ 其余→¥
- **多浏览器 Cookie 支持**：`refresh-mimo-cookie.py` 支持 Edge / Chrome / Brave / Arc 任一已登录浏览器（多配置档探测）
- **新平台添加向导**：`scripts/add-provider.py` 交互式生成配置，自动 schema 校验并提示 Keychain 命令

### Changed
- 历史记录（`~/Library/Caches/token-eye/history-{id}.jsonl`）现在同时服务于余额趋势、今日消耗估算与用量趋势三处
- **告警/自愈标记持久化**：从 `/tmp` 移至 `~/Library/Caches/token-eye/`，重启后不再重复告警
- **DESIGN.md 重写**：移除早期 Tauri 方案残留，改为描述当前 SwiftBar 架构（设计决策、模块设计、权衡与演进史）
- HTTP 状态码解析加固：curl 输出改用唯一分隔符 `__TE_HTTP__`，正文以数字结尾不再误判

## [0.10.0] - 2026-08-14

### Added
- **单元测试**：`swiftbar/token_eye.py` 核心逻辑（字段解析 / parser 渲染 / 告警去重 / HTTP 错误分类 / 缓存 / Schema 校验 / 401 自愈）拆为可测试的纯函数，`tests/test_token_eye.py` 覆盖 70 个用例（`make test`）
- **JSON Schema**：新增 `schema/providers.schema.json` + 零依赖校验器 `scripts/validate-schema.py`；编辑器打开 `providers.json` 自动补全，`make validate` / `--validate` 模式可离线校验
- **CI**：新增 GitHub Actions（`.github/workflows/ci.yml`），push/PR 自动检查 bash 语法 + ShellCheck、Python 编译、单元测试、Schema 校验、配色对比度、版本一致性
- **Makefile**：`make install / test / lint / validate / check` 收拢常用命令

### Changed
- **架构拆分**：Python 核心逻辑从 bash heredoc（约 650 行）拆出为 `swiftbar/token_eye.py`，`token-eye.sh` 变为薄启动器（环境检测 + 参数动作转发）。部署模型不变——仍只需复制 `token-eye.sh`，核心逻辑与 `providers.json` 一样从项目目录自动读取
- 版本号双处维护由 CI 校验一致性（`bitbar.version` vs `VERSION`）

### Fixed
- **一键刷新 Cookie 失败时菜单空白**：刷新脚本失败退出码非零时，`set -euo pipefail` 会中断 bash，导致「❌ 刷新失败」菜单永远不显示；现以 `|| true` 捕获退出码，由分支正常展示成功/失败
- **MiMo Cookie 刷新误报「缺少 Cookie」**：Edge 运行中时最新 Cookie 写入在 `Cookies-wal/-shm/-journal` 里，旧脚本只拷贝主库拿到过期快照而误报缺失；现一并拷贝伴生文件，关键 Cookie 缺失时自动重试一次（`scripts/refresh-mimo-cookie.py`），失败菜单显示更多诊断输出（`tail -4`）

## [0.9.0] - 2026-08-10

### Added
- **MiMo 401 自动自愈**：鉴权错误时自动刷新 Cookie 并重试一次，无感恢复（30 分钟防抖，失败才显示手动刷新入口）
- **MiniMax 用量阈值告警**：plan_usage 支持 `alert.minPct`，剩余低于阈值推送系统通知（默认 20）
- **余额历史趋势**：记录余额快照（`~/Library/Caches/token-eye/`），详情菜单显示迷你趋势线（▁▂▃▄▅▆▇█）+ 变化量
- **菜单栏汇总可定制**：`menuBar.showSummary` 支持平台 id 数组（如 `["deepseek","mimo"]` 只显示指定平台）
- **配置 schema 校验**：providers 必填字段检查，配置错误给出明确中文提示
- **配色对比度回归检查**：`scripts/check-colors.py`（WCAG AA ≥4.5:1，当前 20 处全达标）
- **版本自检**：菜单底部显示版本号，GitHub 有新 release 时提示跳转（24h 缓存）

### Changed
- **MiniMax 状态语义修正**：total_count=0（无套餐配额）时显示「无套餐」而非「耗尽」（原「周窗口 100%（耗尽）」误导）
- 版本升至 v0.9.0

## [0.8.3] - 2026-08-10

### Added
- 菜单栏「一键刷新 Cookie」：provider 配置 `refreshParam` 后，鉴权错误时详情菜单出现「🔄 刷新 X Cookie」可点击项，点击自动执行刷新脚本并显示成功/失败反馈，无需打开终端（MiMo 401 时一键恢复）
- token-eye.sh 支持 SwiftBar 点击动作（`param1` 触发）

### Changed
- MiMo 配置新增 `refreshParam: "refresh-mimo-cookie"`

## [0.8.2] - 2026-08-10

### Added
- `display.nameColor` 支持深浅双套：字符串（旧版兼容）或 `{"dark":..., "light":...}` 对象，随系统外观自动切换

### Changed（配色审计，红绿色弱友好）
- 全配色按 WCAG AA（≥4.5:1）审计，修正浅色模式 3 处不达标：
  - warn `#B86E00`（3.99:1）→ `#8A5A00`（5.93:1）
  - DeepSeek `#FF375F`（3.52:1）→ 浅色 `#B3154A`（6.72:1），深色保持 `#FF375F`
  - MiniMax `#AC8E68`（3.08:1）→ 青绿 `#1D9E75`（深）/ `#0F6E56`（浅）
- 三平台名色相角拉开：DeepSeek 粉红 348° / MiniMax 青绿 165° / MiMo 橙 35°，红绿色弱可清晰区分
- 状态色沿用 Wong 色盲安全色板（ok 蓝 / warn 橙 / err 紫红），深浅两套全部 ≥4.5:1

### Fixed
- `scripts/refresh-mimo-cookie.py` 防御 PYTHONPATH 污染（WorkBuddy/Hermes 注入路径导致 cryptography ImportError）；shebang 改 `/usr/bin/python3`

## [0.8.1] - 2026-08-04

### Added
- MiMo 余额监控：从「验证 Key 有效性」升级为真实余额查询（`/api/v1/balance`），显示 ¥ 余额
- MiMo 余额阈值告警：`alert.minBalance` 默认 5.0
- 新增 `scripts/refresh-mimo-cookie.py`：一键刷新 MiMo Cookie（从 Edge Cookie 数据库提取解密 → 更新 Keychain → 验证）

### Changed
- MiMo 鉴权方式：从 Bearer Token（API Key）改为完整 Cookie 组合（`authHeader: "Cookie"` + `authPrefix: ""`，Keychain 存 `MIMO_PLATFORM_TOKEN`）
- 新增「Cookie 鉴权（多 Cookie 组合）」配置模式说明（README 高级配置段）

### Notes
- MiMo platform API 要求**完整 4 Cookie 组合**（api-platform_ph + serviceToken + slh + userId），仅 serviceToken 会返回 401
- Cookie 为会话级，Edge 关闭/过期后需运行刷新脚本；tokenPlan/usage 接口当前返回空数据，待账户有套餐后接入

## [0.8.0] - 2026-07-28

### Added
- 缓存机制：按 parser 类型设置默认 TTL（balance 300s / plan_usage 30s / status 60s），`providers.json` 的 `cache` 段可全局覆盖，单个 provider 可用 `cacheTtl` 字段覆盖；失败请求 10s 内不重试，避免连续打 API
- 余额阈值告警：balance parser 支持 `alert.minBalance` 配置，余额低于阈值时用 `osascript` 推送 macOS 系统通知；告警去重（余额恢复前不重复）
- 菜单栏汇总显示：`menuBar.showSummary` 开启后菜单栏显示关键数字（余额/百分比/状态），不再只显示 👁
- 各平台控制台跳转：provider 配置 `consoleUrl`，详情菜单末尾出现「→ 打开 X 控制台」可点击跳转
- HTTP 错误分类：5xx 服务端异常 / 4xx 配置鉴权错误 / 网络失败 / 超时 各自独立文案与颜色；临时故障用 warn 色（橙），配置错误用 err 色（红紫），不再一律显示「API 错误」
- 自定义请求头：`api.headers` 支持额外 header（如 OpenAI Organization）
- `plan_usage` 状态映射可配置：`parser.statusMap` 自定义状态码到文案的映射，默认 `{1: 可用, 2: 耗尽临近, 3: 耗尽}`
- 进度条长度可配置：`parser.barLength`，默认 20

### Changed
- 合并两段 Python 为一段：渲染逻辑内联，减少一次进程启动和 JSON 序列化，冷启动开销下降约 50%
- 颜色变量统一由 Python 输出，bash 不再二次解析
- 未配置 Key 时提示命令直接使用配置里的 `keychainService`，不再推测

### Fixed
- `color=$C_MUTED` 在 Python heredoc 内未展开的 bug：未配置 Key 时提示命令的颜色显示为字面量 `$C_MUTED`，SwiftBar 解析失败回退默认色，现改为 `color={C_MUTED}` 由 Python 填值
- 渲染失败时菜单整体空白：原第二段 Python 异常被 `|| true` 吞掉无 fallback，现加 try-except 兜底输出占位菜单

## [0.7.6] - 2026-06-07

### Fixed
- providers.json 里的 `colors.light.header` / `colors.dark.header` 实际从未被读取，现已修复
- 状态色 C_OK/C_WARN/C_ERR 此前硬编码在脚本中，无法通过 providers.json 自定义

### Changed
- providers.json colors 段新增 `ok` / `warn` / `err` 三个字段，支持自定义状态色
- 脚本 fallback 颜色（C_OK/C_WARN/C_ERR）也按浅色/深色分别导出，env 链路打通
- "Token Eye" 标题改由 Python 输出，colors.header 现在真正生效
- 第一个 Python 脚本输出结构化 JSON `{colors, providers}`，第二个脚本从 JSON 读色
- 任意颜色字段缺失时自动 fallback 到 env 值，向后兼容旧 providers.json

## [0.7.5] - 2026-06-07

### Changed
- 浅色模式配色优化（红绿色弱友好）：
  - `colors.light.header`: `#DAA520` → `#0066CC`（深蓝替代金色，浅色菜单栏上更醒目）
  - `colors.light.secondary`: `#3a3a3c` → `#2c2c2e`（更深，次要文字更清晰）
  - 脚本浅色 fallback 同步更新（C_HEADER / C_SECONDARY / C_MUTED / C_DEFAULT）
- 状态色改为色弱安全调色板（蓝/橙/紫，Wong 2011）：
  - `C_OK`: `#2ecc71`（绿）→ `#0072B2`（蓝）
  - `C_WARN`: `#f39c12`（亮橙）→ `#B86E00`（深橙）
  - `C_ERR`: `#e74c3c`（红）→ `#8E1A4A`（深紫红）
  - 红绿色弱用户可清晰区分三种状态，不再混淆红/绿

## [0.7.4] - 2026-06-07

### Fixed
- 进度条 pct < 5% 时不显示填充字符，现至少显示 1 格
- HTTP 响应解析：body 中含换行时状态码提取失败
- 余额浮点精度：`round(balance, 2)` 避免显示多余小数
- `int()` 转换未加 try-except，非数字值导致崩溃
- `ThreadPoolExecutor(max_workers=0)` 当所有 provider 被禁用时崩溃
- providers.json JSON 格式错误时无友好提示，现展示具体错误信息

### Changed
- 新增 `"enabled": false` 支持，可临时禁用 provider 而不删除配置
- 新增颜色常量 `C_OK`/`C_WARN`/`C_ERR`，消除散落的硬编码色值
- 统一 refreshTime 文档（30s），README/AGENTS.md 与脚本保持一致
- .gitignore 清理 Electron 时代残留条目
- DESIGN.md 标注为早期方案参考

## [0.7.3] - 2026-06-06

### Added
- 自适应配色：脚本检测 macOS 浅色/深色模式，自动切换全局文字色和标题色
- providers.json 新增 colors 段：colors.dark / colors.light 分别定义深浅模式下的 default、secondary、muted、header 四色
- docs/providers-config.html：providers.json 完整配置参考文档，含 23 色色板速查

### Changed
- 浅色模式下默认文字改为纯黑 #000000，解决白字在浅色菜单栏不可见的问题
- 浅色模式次要文字调深为 #3a3a3c，弱化文字调深为 #48484a
- DeepSeek nameColor #5AC8FA -> #0A84FF（iOS 系统蓝），深浅模式均清晰
- 配色从脚本硬编码移至 providers.json，修改 colors 无需改脚本

### Fixed
- set -o pipefail + set -e 导致 inline Python pipe 异常时脚本提前退出，加 || true 兜底
- ThreadPoolExecutor(max_workers=0) 当 providers 数组为空时抛 ValueError，改为 max(1, len(...))
- display.nameColor 未设置时使用自适应 default 色而非固定 #ffffff
## [0.7.2] - 2026-06-05

### Fixed
- DeepSeek 余额 API URL 移除多余的 /v1/ 前缀，适配官方文档 GET /user/balance 端点

### Changed
- 移除未使用的 spent 配置字段
- fetch_api: 去掉 curl -sf 中的 -f 标志，改为通过 -w %{http_code} 捕获 HTTP 状态码，出错时展示具体错误信息
- except: 裸捕获改为 except Exception:，避免吞掉 KeyboardInterrupt 等系统异常
- 余额解析增加 None 防护：余额缺失时显示 ? 而非 ¥None
- 并发化：ThreadPoolExecutor 并行获取所有 provider
- refreshTime 从 60s 调整至 30s，curl --max-time 从 10s 降至 5s

## [0.7.1] - 2026-06-05

### Added
- `display.nameColor` 字段：每个 provider 可在下拉菜单名称行使用独立强调色（默认 `#ffffff`）
- 下拉菜单标题 `Token Eye` 配色从灰 `#aaaaaa` 改为亮黄 `#FFD60A`

### Changed
- `balance` / `plan_usage` parser 渲染时优先读取 `display.nameColor`，缺失时回退到白

### Fixed
- `plan_usage` parser 的首行（`{name}:` 标题行）原本硬编码为白色，会忽略 `display.nameColor`；现在统一读取 `display.nameColor`，与 `balance` parser 行为一致

## [0.7.0] - 2026-06-04

### Changed
- MiniMax `token_plan/remains` 接口改为百分比制（`current_interval_remaining_percent` / `current_weekly_remaining_percent`），适配 M3 上线后的新字段
- 替换已废弃的 `current_interval_total_count` / `current_interval_usage_count` 字段
- `showModels` 从通配符匹配改为精确匹配

### Added
- 5 小时窗口与周窗口分别显示剩余百分比 + 状态语义（可用 / 耗尽临近 / 耗尽）
- 限时加成标识 `🔥x2.0`（`interval_boost_permille` / `weekly_boost_permille` > 1000 时显示）
- README 同步更新 API URL 与展示示例

## [0.6.0] - 2026-05-30

### Changed
- 脚本自动探测项目目录读取 `providers.json`，无需复制到 `~/SwiftBar/`
- 安装流程精简：只需复制 `token-eye.sh` 一个文件

### Added
- README 增加完整 parser 配置示例和"工作原理"图解
- GitHub About 设置项目简介和 topics 标签

## [0.5.0] - 2026-05-30

### Changed
- `providers.json` 移出 swiftbar 目录，放在项目根目录
- 项目结构调整为 `swiftbar/` + `providers.json`

### Added
- 完善 README：项目介绍、支持平台表格、parser 类型说明

## [0.4.0] - 2026-05-30

### Added
- MiMo provider：通过 `/v1/models` 验证 Key 有效性，显示"免费"状态
- 支持 `status` parser 类型（验证 API 可用性，无用量数据的平台）
- 菜单栏只显示 👁 图标，详情全部在下拉菜单

## [0.3.0] - 2026-05-30

### Changed
- 重构为配置驱动：`providers.json` 定义所有平台，脚本自动读取并调用
- 添加新平台只需编辑 JSON，无需改脚本代码
- 修复 `resolve_field` 对数组数字索引的支持

## [0.2.0] - 2026-05-30

### Changed
- 迁移到 SwiftBar 方案，去掉 Electron + menubar
- 纯 Shell + Python 脚本实现，零依赖、零后台进程

## [0.1.0] - 2026-05-30

### Added
- macOS 菜单栏常驻应用（Electron + menubar）
- DeepSeek 余额监控 + MiniMax 用量监控
- macOS Keychain 统一管理 API Key
