#  Intel Iris Xe 核显运行《影之刃零》

> 让 **Intel Iris Xe 核显**也能运行《影之刃零》（Phantom Blade Zero）的兼容补丁

> 不修改游戏原有文件，只在软件层做特性伪装与 64 位原子指令改写；**手动安装时只需把 4 个 DLL 放进游戏目录。**

> README的主要内容都是deepseek写的（因为我也不懂技术原理，都是大肥鱼做的，上传仓库的唯一目的是帮助大家节约token），直接用就直接看底下的**使用方法**部分

## 补丁演示

- 演示视频：<https://www.bilibili.com/video/BV17P2azXECf/>

## 项目声明与维护状态

- **AI 生成说明**：本项目的补丁程序（`dxgi_a64.c` / `dxgi_a64.dll`、`d3d12.dll` 特性伪装 cave、单文件部署工具 `PBZ_A64_Deploy.exe`、免 EXE 脚本 `deploy_gui.ps1` 及构建脚本）与本文档由 **AI 编码代理（DeepSeek）** 根据需求、参考资料和测试反馈生成；人类作者提供了测试机器、安装并实际运行游戏、反馈问题和测试结果。
- **维护可能较少**：作者精力与条件有限，后续更新可能较少或停止，不保证及时适配新的游戏版本、Steam 更新或新显卡驱动，也不承诺及时回复 Issue / PR。欢迎自行 fork、修改和提交改进。
- **验证范围**：本补丁仅在 **HP ProBook 440 14 inch G10 Notebook PC**（i7-1360P / Intel Iris Xe Graphics / 驱动 `32.0.101.7092` / Windows 11 家庭中文版 23H2 Build `22631.6199`）上验证。其他 Iris Xe 型号、驱动版本、Windows 版本和游戏版本均未测试。
- **使用风险**：仅供学习、研究与个人使用，按“现状”提供，不附带任何明示或暗示的担保。请自行评估风险并提前备份；因使用本补丁造成的任何损失由使用者自行承担。请支持正版游戏。
- **非官方**：本项目与 Intel、Microsoft、S-Game /《影之刃零》官方无关；相关商标归各自权利人所有。
- **远离反作弊/在线环境**：如游戏未来加入反作弊或在线完整性校验，本补丁可能失效或被判定异常；请不要在涉及在线服务或反作弊的环境中使用。
- **二进制与再分发**：`payload` 中的 `d3d12.dll` 是在 Windows 系统 `d3d12.dll` 基础上修改的 cave 版本；`dxcompiler.dll`、`dxil.dll` 来自 Microsoft DXC（本机 Vulkan SDK 自带）与 Edge WebView 自带组件。这些文件受各自原始许可证约束，公开再分发前请自行确认许可；如不适合再分发，建议只公开源码与生成/构建脚本，由用户在本机自行生成。

## 问题在哪

在本机 Intel Iris Xe（i7-1360P 核显）上实测得到：

- 原生只暴露 **D3D12 Feature Level 12_1**（请求 FL 12_2 创建设备会失败）；
- 驱动报告 **Shader Model 6.6**；
- `D3D12_OPTIONS9` 中 **`AtomicInt64OnTypedResourceSupported = 0`、`AtomicInt64OnGroupSharedSupported = 0`**；
- **structured / raw buffer 的 64 位原子是可以原生正确执行的**（实测 init 0 → 42、init 100 → 100）；
- `D3D12_OPTIONS5` 中 **`RaytracingTier = 0`**（不支持硬件光追）。

《影之刃零》的部分着色器使用了 64 位原子，例如 `HWRasterizePS` 对 `RWTexture2D` 可见性缓冲执行的 64 位原子 max。这类 **typed resource 的 64 位原子**在 Xe 核显上会被驱动拒绝（PSO 创建返回 `E_INVALIDARG`），进而导致启动阶段的着色器编译失败。

> 外部背景（非本仓库独立验证）：据参考视频作者与公开讨论，Intel 对 11–14 代酷睿 Iris Xe 核显的功能更新已大幅减少，而同期 Arc 独显支持更多 DX12 新特性。具体驱动支持策略请以 Intel 官方为准。

## 解决思路

在驱动之上加一层软件“翻译”：

1. 把系统报告的能力补齐：`d3d12.dll`（cave）伪装 FL 12_2 / SM 6.6 及相关能力位；`dxgi.dll` 进一步补充 `CheckFeatureSupport` 中缺失的 atomic64 能力位。
2. 在游戏创建 PSO、把 DXIL 交给驱动之前，`dxgi.dll` 用进程内 DXC 反汇编着色器，把驱动不支持的 64 位原子改写为可执行形式，再回汇编、校验并签名。
3. 游戏本体文件与系统驱动都无需修改。

```mermaid
flowchart LR
  A["游戏提交 PSO 的 DXIL"] --> B["dxgi.dll 拦截 PSO 创建"]
  B --> C["DXC 反汇编<br/>→ 改写 64 位原子<br/>→ 回汇编 → 校验签名"]
  C --> D["原 PSO 创建调用<br/>交给 Intel 驱动"]
  E["d3d12.dll（cave）<br/>伪装 FL12_2 / SM6.6 / 特性位"] --> D
  D --> F["驱动接受 → 正常编译 / 游玩"]
```

> 说明：属性伪装与原子转译是配套实现的；我们**没有**分别验证“只做特性伪装”或“只做原子转译”是否足以让游戏启动。

## 四个 DLL 各自做什么

| 文件（部署名） | 实际作用 |
|---|---|
| `dxgi.dll`（由 `dxgi_a64.dll` 改名） | 主逻辑：代理真实 DXGI；通过 cave 的 hook 槽接管 `D3D12CreateDevice`，修改设备 vtable（`CheckFeatureSupport`、各类 PSO 创建、`QueryInterface`、PipelineLibrary）；对传入 PSO 的 DXIL 做 64 位原子改写，再校验签名 |
| `d3d12.dll` | 基于系统真实 `d3d12.dll` 的修改版（cave）：伪装 FL 12_2 / SM 6.6 及相关特性位，并提供 hook 槽；仍承担真实的 D3D12 运行时加载 |
| `dxcompiler.dll` | 进程内 DXC：把 DXIL 反汇编成 LLVM IR、再回汇编，供 `dxgi.dll` 改写 shader 使用 |
| `dxil.dll` | DXIL 校验 / 签名库，供 `dxgi.dll` 对改写后的 shader 做校验和重签名 |

需要特别说明：

- 游戏着色器是**预编译 DXIL**；`dxcompiler.dll` / `dxil.dll` 并不是接管游戏的 “HLSL → DXIL 编译”，而是 `dxgi.dll` 在改写 shader 时显式加载使用的工具库。
- `dxgi.dll` / `d3d12.dll` **没有挂钩命令队列创建或提交**；它们介入的是设备创建、能力查询与 PSO 创建（以及 PipelineLibrary 加载）。
- Windows 查找同名 DLL 时，**exe 所在目录（应用目录）优先于 System32**；因此放在 `PBZ.exe` 同目录的 `dxgi.dll`、`d3d12.dll` 会先于系统版本被加载。`dxcompiler.dll`、`dxil.dll` 则由 `dxgi.dll` 从游戏目录显式加载。
- 游戏原有的 `PBZ.exe`、pak 等文件一个字节都不会被修改。

## 代价与已知限制

- **首次启动需要重新编译着色器**：约 30–60 分钟（本机实测从首次启动到编译完成约 50 分钟，中途重启会接着已保存的进度继续）；PSO 缓存共 52 个 blob、约 4.85GB。请保证游戏所在磁盘有足够剩余空间、期间不要强退游戏。
- **不是完整的 atomic64 实现**：目前只改写 64 位单调 min/max（`InterlockedMin/Max` 的 UMax / UMin / SMax / SMin），不处理 Add / And / Or / Xor / Exchange / CompareExchange 等其它 64 位原子操作。
- **弱原子语义**：typed buffer / typed texture 与 groupshared 上的 64 位原子被改写为 “load → compare → select → store” 的非原子读改写。高竞争下可能丢更新，不是严格等价实现。structured / raw buffer 的 64 位原子由驱动原生支持，通常保持原样；本机实测原生结果正确。
- 本次游戏实际改写落盘的 **4682 个唯一 shader 全部属于 typed resource 的 64 位原子**（SFI0 bit22），没有发现 groupshared（bit23）的 64 位原子；因此游戏内最可能受弱语义影响的是 `HWRasterizePS` 等可见性缓冲的 64 位 max。
- **硬件光追不可用**：本机原生 `RaytracingTier = 0`。游戏仍会创建少量 Lumen 硬件光追 PSO；本次运行日志记录了 **132 次 `E_INVALIDARG`**，但未阻塞着色器编译和进入游戏。若启动或特定场景出现 `Shader compilation failures are Fatal`，可参考 `ENGINE_INI_HWRT_OFF.txt` 关闭 `r.RayTracing` / `r.Lumen.HardwareRayTracing` 后重试。
- **仅本机验证**：其他 Iris Xe 型号、驱动版本、Windows 版本或游戏版本可能成功也可能失败；本补丁只针对本次实测环境进行了验证。
- **游戏更新后可能失效**：游戏更新若引入了新的 64 位原子形式或改变着色器逻辑，补丁可能无法处理；本仓库没有做 Steam 完整性校验的实测（因只新增文件、不改游戏原有文件，理论上不受影响）。
- **性能数据仅作参考**：演示视频作者在 720p + XeSS 性能档、关闭阴影与全局光照下约 40 帧；**这不是本仓库的实测数据**，本仓库只验证了“本机通过着色器编译并进入游戏画面”，没有正式测量帧率。
- 本项目没有在非 Iris Xe 显卡、独显或其它游戏上做适配。

## 我的配置

| 项目 | 配置 |
|---|---|
| 机型 | HP ProBook 440 14 inch G10 Notebook PC |
| CPU | 13th Gen Intel Core i7-1360P（12 核 16 线程，4 性能核 + 8 能效核，最高 5.0 GHz，18MB 缓存，基础 28W） |
| 内存 | 32GB DDR4-3200（2×16GB Samsung M471A2K43EB1-CWE，双通道） |
| 显卡 | Intel Iris Xe Graphics（核显，无独立显卡；驱动 32.0.101.7092） |
| 系统 | Windows 11 家庭中文版 23H2（Build 22631.6199，64 位） |

> 测试时 D盘（游戏和 PSO 缓存所在盘）仅剩约 4.6GB。运行/更新前请确认磁盘空间；空间不足可能导致编译缓存写入失败。

## 使用方法

从 GitHub 的 Release 下载最新压缩包并解压。解压后**至少会用到**以下内容（其它源码、测试文件可忽略）：

```
PBZ_A64_Deploy.exe                         ← 方法 B：单文件部署工具
PBZ_A64_免EXE脚本版\
  ├─ 一键部署.cmd / 还原游戏.cmd / 打开游戏目录.cmd
  ├─ deploy_gui.ps1                        ← 脚本版图形界面
  ├─ payload\                              ← 方法 A 用的 4 个最终 DLL
  │  ├─ dxgi.dll
  │  ├─ d3d12.dll
  │  ├─ dxcompiler.dll
  │  └─ dxil.dll
  ├─ ENGINE_INI_HWRT_OFF.txt
  └─ 使用说明.txt
使用说明.txt
ENGINE_INI_HWRT_OFF.txt
```

### 方法 A：完全手动复制

1. 找到《影之刃零》的游戏目录：一般是 `<Steam库>\steamapps\common\PBZ\`，目标文件夹是其中的 `platform\steam\`（里面有 `PBZ.exe`、`steam_api64.dll`、`tbbmalloc.dll`）。
   - 也可以双击 `PBZ_A64_免EXE脚本版\打开游戏目录.cmd`，让工具自动打开检测到的游戏目录。
2. 把 `PBZ_A64_免EXE脚本版\payload\` 里的 4 个文件复制到 `platform\steam\`（覆盖同名文件）：
   ```
   dxgi.dll
   d3d12.dll
   dxcompiler.dll
   dxil.dll
   ```
3. 从 Steam 启动游戏。首次编译着色器需要约 30–60 分钟，请耐心等待。
4. 卸载：删除 `platform\steam\` 中的这 4 个文件即可。

> 注意：手动复制**不会**自动备份原有的同名文件。如果游戏目录里原本已有 `dxgi.dll` 等文件，请先自行备份。
> 另外，如果你希望通过工具部署（见方法 B / C），需要退出游戏后再运行工具。

### 方法 B：单文件部署工具（EXE）

1. 双击 `PBZ_A64_Deploy.exe`。
   - 默认不需要管理员权限；只有游戏目录不可写时，工具才会提示以管理员身份重新运行。
   - 本程序未做数字签名。如果 Windows 弹出“已保护你的电脑”，点击“更多信息”→“仍要运行”。这是 SmartScreen 对未签名程序的常规提示；如不放心，可使用方法 C 或 A。
2. 工具会自动检测游戏位置（Steam 注册表、`libraryfolders.vdf`、`appmanifest_4115450.acf`、固定盘常见路径，以及工具自身所在目录）。多候选时可在下拉框选择；找不到时点“浏览...”选择 `…\steamapps\common\PBZ` 或 `…\PBZ\platform\steam`，也可以把游戏文件夹拖进窗口。
3. 点击“一键部署（安装补丁）”。
   - 若检测到游戏正在运行，会询问是否自动关闭游戏；选择“是”后工具会关闭该游戏进程并继续。
   - 若游戏目录已有不属于本补丁的同名文件，会先备份到 `PBZ_a64_backup\`；写入后会回读校验，并生成 `PBZ_a64_deploy.txt` 部署记录。
4. 看到“部署成功”即可。默认勾选“部署完成后自动启动游戏”（会通过 Steam 启动）；也可以取消后自行从 Steam 启动。
5. **卸载 / 还原**：再次打开工具，点击“还原游戏（卸载补丁）”。工具会删除本补丁文件，并把 `PBZ_a64_backup\` 里的原文件恢复回去（如果有）。

### 方法 C：免 EXE 脚本版（SmartScreen 拦截或不想运行未签名 EXE 时使用）

1. 打开 `PBZ_A64_免EXE脚本版\`，双击 **`一键部署.cmd`**。
   - 该脚本由 Windows 自带的 `cmd.exe` + PowerShell 运行（均为系统签名程序），不使用未签名的 exe。
   - 如果 Windows 弹出“打开文件 - 安全警告”询问是否运行，点击“运行”。
2. 会出现与 EXE 版功能一致的中文图形界面：自动检测游戏、浏览/拖入目录、一键部署、备份旧文件、还原。
   - 还原：双击 `还原游戏.cmd`，或在界面中点击“还原游戏（卸载补丁）”。
   - 找不到游戏时，可双击 `打开游戏目录.cmd` 让工具打开检测到的目录。
3. 如果系统策略禁止运行脚本，请使用方法 A 手动复制。

### 共同说明

- 手动部署卸载 = 删除 4 个 DLL。通过工具/脚本部署的，请用其“还原游戏”功能：这样才能一并恢复原有文件并清理 `PBZ_a64_backup\`、`PBZ_a64_deploy.txt` / `PBZ_a64_deploy_script.txt` 等记录文件。
- 工具版与脚本版的补丁与备份可以互相识别。

## 排查 / 常见问题

- **首次启动长时间停在“正在编译着色器”**
  正常现象，约 30–60 分钟（本机约 50 分钟）。请保持游戏运行、接通电源，并保证磁盘空间。PSO 缓存会增量保存；中途退出后重新启动会接着编译。若超过 60 分钟仍完全不动，可查看 `%TEMP%\pbz_a64.log` 末尾是否有 `FAIL` 或 `unsupported`。
- **游戏更新后闪退 / 卡顿**
  可尝试清理着色器缓存再重新编译：Steam 库中右键《影之刃零》→“管理”→“浏览本地文件”，进入 `PBZ\ProjectPBZ\Saved\Cache`，删除其中的 `PBZSplitPSO_*.bin`（或整个 Cache 里的文件），重启游戏会自动重新编译（约 30–60 分钟）。
  **清理前请确认磁盘空间足够**；删除后只是重新编译，不会影响存档。
- **提示 `Shader compilation failures are Fatal` 或进入某场景崩溃**
  先确认 `%TEMP%\pbz_a64.log` 是否有新增的 `FAIL` / `unsupported` / `NOTREWRITTEN`；再按 `ENGINE_INI_HWRT_OFF.txt` 在 `Engine.ini` 中加入：
  ```ini
  [SystemSettings]
  r.RayTracing=0
  r.Lumen.HardwareRayTracing=0
  r.Shadow.Virtual.Enable=0
  ```
  然后重启游戏。本机测试中仍有 132 个 Lumen 硬件光追 PSO 创建失败（`E_INVALIDARG`），但未阻塞游戏启动；若这些错误在你机器上导致致命失败，关闭硬件光追是首选规避方式（只是规避，不是根因修复）。
- **无法部署 / 提示文件被占用**
  先完全退出游戏（任务管理器确认没有 `PBZ.exe`），再部署；或让工具自动关闭游戏。
- **SmartScreen / 杀毒软件提示**
  本项目为了修改着色器链路，确实会把 4 个 DLL 放到游戏目录并加载；未签名程序可能被 SmartScreen 或杀软误报。若不放心，使用“方法 A 手动复制”（不运行任何程序）或“方法 C 脚本版”；不要为了运行补丁而关闭杀毒软件。
- **日志位置**
  - 补丁运行日志：`%TEMP%\pbz_a64.log`（启动时是否改写、PSO 错误、是否出现 `FAIL` 等）
  - EXE 部署日志：`%LOCALAPPDATA%\PBZ_A64_Deploy.log`
  - 脚本版部署日志：`%LOCALAPPDATA%\PBZ_A64_Deploy_script.log`
  - 游戏崩溃日志：`%LOCALAPPDATA%\ProjectPBZ\Saved\Crashes\UECC-*\ProjectPBZ.log`（崩溃目录内那份是明文）
- **反馈问题时建议提供**
  显卡型号与驱动版本、Windows 版本、游戏版本、具体现象/截图，以及上面两份日志的末尾。由于维护可能有限，不保证每个问题都能得到修复。

## 已验证的项目（截至 2027-01-01 本机测试）

- **实机运行**：游戏通过着色器编译（进度 100%）并进入可玩场景/过场；测试结束时日志累计 `rewrite OK=5929`、`FAIL=0`、`unsupported=0`、`NOTREWRITTEN=0`；`CreatePipelineState` 非零返回 132 次，抽样 dump 确认均为 Lumen 硬件光追 shader（如 `LumenScreenProbeGatherHardwareRayTracingCS`），未阻塞游戏；游戏进程稳定，无新增崩溃目录。
- **原生驱动对照**：structured/raw buffer 的 64 位原子正确执行；groupshared 64 位原子 PSO 被驱动拒绝；`D3D12_OPTIONS9` 的 typed/groupShared atomic64 位为 0；原生 D3D12 FL 12_1；SM 6.6 支持；RaytracingTier = 0。
- **改写/校验**：离线自检 `selfcheck.py` 30 项全部通过（SFI0 预筛、7 个测试 shader 的改写+校验+签名、日志检查、原生 D3D12 执行改写后的 `max42` 并回读 `0x2A`）。
- **部署工具**：在模拟游戏目录验证了“备份旧文件 → 部署 → 校验 → 重复部署 → 还原 → 再还原提示无需还原”；GUI 按钮自动化测试通过；检测到游戏进程时能返回/提示 `GAME_RUNNING`；自动检测在本机找到 `D:\SteamLibrary\steamapps\common\PBZ\platform\steam`。
- **尚未验证**：帧率、其它 Iris Xe 型号/驱动、长期稳定性、Steam 完整性校验、游戏更新后的兼容性、联机/反作弊环境。

## 源码与构建（供开发者）

- 补丁主逻辑：`dxgi_a64.c`（编译为 `dxgi_a64.dll`，部署时改名为 `dxgi.dll`）
- 特性伪装 cave：`d3d12_self_hook.dll`（部署时改名为 `d3d12.dll`；由 cave 生成脚本制作）
- EXE 部署工具：`deploy_gui.c` + `build_deployer.ps1`（使用 Zig 的 C 编译器，内嵌 payload）
- 免 EXE 脚本版：`deploy_gui.ps1`（Windows PowerShell + WinForms）
- 离线自检：`selfcheck.py`（用 Python ctypes 加载 `dxgi_a64.dll`，验证预筛、改写与原生执行）
- 更详细的技术说明、构建方法与已知问题见仓库内相关 README 文件。

> 上传/维护提示：源码中可能含有作者本机的绝对路径与调试配置，公开前请自行清理；仓库未声明开源许可证时默认保留所有权利，请先补充 LICENSE 或在使用说明中明确授权范围。

## 致谢

- 感谢UP主“沙包残念”找到问题关键——**atomic64 特性**———并修复验证：<https://www.bilibili.com/video/BV1yvS8zeEDC/>
- 感谢deepseek v4.1-flash 1214，只通过简介思路就能做出补丁，我决定今天不说你吃大白饭了


