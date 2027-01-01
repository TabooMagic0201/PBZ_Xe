# 构建与测试说明（开发者）

本仓库只提交源代码、测试与文档。以下第三方/生成文件**不在仓库里**，构建前需要自行准备：

| 文件 | 用途 | 获取方式 |
|---|---|---|
| `src/a64shim/dxcompiler.dll` | DXC：反汇编/回汇编 DXIL | 从 Vulkan SDK 的 `Bin\dxcompiler.dll` 复制（或从 DirectXShaderCompiler 构建） |
| `src/a64shim/dxil.dll` | DXIL 校验与签名 | 从 Edge WebView 目录中的 `dxil.dll`（或 Windows SDK / DXC 官方发行包）复制；需与 `dxcompiler.dll` 匹配 |
| `src/d3d12_self_hook.dll` | 伪装 FL12_2/SM6.6 等的 cave 版 d3d12 | 运行 `src/build_cave_self_hook.py` 从本机 `C:\Windows\System32\d3d12.dll` 生成（见下） |
| `src/deployer/PBZ_A64_免EXE脚本版` 的 payload | 免 EXE 脚本版 / 手动复制用 | 由 `build_release.ps1` 从构建产物自动生成 |

另需安装：

- **Windows 10/11 x64**
- **Zig 0.17.x**（本仓库使用 `zig-x86_64-windows-0.17.0` 测试；把 `zig.exe` 加入 PATH，或设置 `ZIG` 环境变量 / 传入 `-ZigPath`）
- **Python 3**（用于 `build_cave_self_hook.py`、`selfcheck.py`、`a64rewrite.py`）

> 免责声明：`dxcompiler.dll`、`dxil.dll` 以及基于系统 `d3d12.dll` 生成的 cave 都是第三方/系统组件的衍生文件，受各自许可证约束。公开分发前请确认许可；如不适合再分发，请只发布源码与构建脚本，由使用者在本机生成。
>
> `build_cave_self_hook.py` 生成的 cave 依赖系统 `d3d12.dll` 的版本（本仓库在 Windows 11 23H2 Build 22631.6199 上测试）。其他 Windows 版本未验证。

## 1. 生成 cave（d3d12_self_hook.dll）

在仓库根目录运行：

```powershell
python .\src\build_cave_self_hook.py
```

默认读取 `C:\Windows\System32\d3d12.dll`，输出到 `src\d3d12_self_hook.dll`。可用环境变量覆盖：

```powershell
$env:D3D12_SRC = 'C:\Windows\System32\d3d12.dll'
$env:D3D12_DST = 'C:\path\to\d3d12_self_hook.dll'
```

脚本会打印 `HOOK_INFO cave_create_normal=... g_hook=... cave=...`；`dxgi_a64.c` 中使用的 `CAVE_NORMAL_RVA=0x26012`、`HOOK_SLOT_RVA=0x26200` 应与输出一致（本机测试环境已验证）。

## 2. 构建 dxgi_a64.dll（补丁主逻辑）

把准备好的 `dxcompiler.dll`、`dxil.dll` 放进 `src\a64shim\`，然后：

```powershell
Set-Location .\src\a64shim
zig cc -target x86_64-windows-gnu -O2 -shared -o dxgi_a64.dll dxgi_a64.c
```

产物：`src\a64shim\dxgi_a64.dll`（部署时改名为 `dxgi.dll`）。

## 3. 构建测试程序并运行离线自检

```powershell
Set-Location .\src\a64shim
zig c++ -target x86_64-windows-gnu -O2 -o d3d12_compute_test.exe d3d12_compute_test.cpp -ld3d12 -ldxgi
python .\selfcheck.py
```

期望输出结尾：`== 30 checks, 0 failed ==`。

`selfcheck.py` 会自动用 scratch TEMP 目录承载日志，不影响正在运行的游戏；它覆盖：

- SFI0 预筛（structured/raw 跳过，groupshared/typed 命中）；
- 7 个测试 shader 的 DXIL 改写 + DXC 校验/签名；
- 原生 D3D12 执行改写后的 `max42.dxil` 并回读 `0x2A`（若 `d3d12_compute_test.exe` 不存在会跳过这步）。

其他测试/探针源码：`probe_opts.cpp` 可编译用来查询 D3D12 的 FL / OPTIONS 能力（`zig c++ -target x86_64-windows-gnu -O2 -o probe_opts.exe probe_opts.cpp -ld3d12 -ldxgi`）。

## 4. 构建部署工具 PBZ_A64_Deploy.exe

```powershell
Set-Location .\src\deployer
powershell -NoProfile -ExecutionPolicy Bypass -File .\build_deployer.ps1 -ZigPath "C:\path\to\zig.exe"
```

（如果 `zig` 已在 PATH 中，可省略 `-ZigPath`。）

脚本会用 C23 `#embed` 把以下文件内嵌进单文件 EXE：

- `..\a64shim\dxgi_a64.dll`
- `..\d3d12_self_hook.dll`
- `..\a64shim\dxcompiler.dll`
- `..\a64shim\dxil.dll`

产物：`src\deployer\PBZ_A64_Deploy.exe`。免 EXE 脚本版 `src\deployer\noexe\deploy_gui.ps1` 不需要构建（需保持 UTF-8 with BOM 保存；脚本内中文引号使用 `「」`，不能使用全角弯引号 `“ ”`）。

## 5. 组装 Release 包

确认已生成 `PBZ_A64_Deploy.exe` 后：

```powershell
Set-Location .\src\deployer
powershell -NoProfile -ExecutionPolicy Bypass -File .\build_release.ps1
```

输出：

```
dist\PBZ_Xe_release\
  README.md
  使用说明.txt
  ENGINE_INI_HWRT_OFF.txt
  PBZ_A64_Deploy.exe
  PBZ_A64_免EXE脚本版\
    一键部署.cmd / 还原游戏.cmd / 打开游戏目录.cmd
    deploy_gui.ps1
    payload\dxgi.dll / d3d12.dll / dxcompiler.dll / dxil.dll
    使用说明.txt
    ENGINE_INI_HWRT_OFF.txt
dist\PBZ_Xe_release.zip
```

把 `dist\PBZ_Xe_release.zip` 作为 **GitHub Release** 的附件上传；`dist/` 与所有 DLL/EXE 已被 `.gitignore` 忽略，不要提交进源码仓库。

## 6. 开发者最小部署脚本（可选）

完成第 1、2 步后，可直接把 4 个文件复制到游戏目录测试：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\src\a64shim\deploy_a64.ps1 -GameDir "<Steam库>\steamapps\common\PBZ"
```

注意：这是开发者脚本，不做完整的游戏进程关闭/备份/还原；普通玩家请用 Release 里的 `PBZ_A64_Deploy.exe` 或 `PBZ_A64_免EXE脚本版\`。

## 7. 测试记录（本机）

- 系统：Windows 11 家庭中文版 23H2（Build 22631.6199）
- 机器：HP ProBook 440 14 inch G10（i7-1360P / Intel Iris Xe / 驱动 32.0.101.7092）
- `selfcheck.py`：30/30 通过
- 实机：通过着色器编译并进入游戏场景/过场；日志 `rewrite OK=5929`、`FAIL=0`、`unsupported=0`、`NOTREWRITTEN=0`；`CreatePipelineState` 132 次 `E_INVALIDARG`（抽样 dump 均为 Lumen 硬件光追 shader，非阻塞）
- 未验证：其他 Iris Xe 型号/驱动、Windows 版本、游戏版本、帧率、Steam 完整性校验、联机/反作弊环境

## 8. 已知限制（摘要，详见 README）

- 只改写 64 位单调 min/max；typed/groupshared 路径为弱 RMW（非原子），不是完整 atomic64 实现。
- 硬件光追不可用；Lumen HWRT PSO 会报 `E_INVALIDARG`，通常不阻塞启动；如出现致命错误，可用 `ENGINE_INI_HWRT_OFF.txt` 关闭相关 CVar。
- 首次编译约 30–60 分钟（本机约 50 分钟）；PSO 缓存约 4.85GB。
- 本项目程序与文档主要由 AI 编码代理生成，后续维护可能较少；请自行审阅与验证。
