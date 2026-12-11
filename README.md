# Obstacle Assault · 障碍突击

> 一个基于 **Unreal Engine 5.6 + C++** 的第三人称平台跳跃项目：踩着往返移动、原地自转的悬空平台，从起点一路跳到终点。

[![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-5.6-0E1128?logo=unrealengine&logoColor=white)](https://www.unrealengine.com/)
[![C++](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)](#技术栈)
[![Platform](https://img.shields.io/badge/Platform-Windows_x64-0078D6?logo=windows&logoColor=white)](#环境要求)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> [!NOTE]
> 本仓库只保存 `Source/`、`Config/` 与工程文件。`Content/`（关卡、蓝图、材质，体积在 GB 级）未纳入版本管理，
> 克隆后请先看 [准备关卡资源](#准备关卡资源)，否则打开编辑器只会看到一堆 C++ 类，没有可玩的关卡。

---

## 目录

- [玩法与操作](#玩法与操作)
- [技术栈](#技术栈)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [核心实现：移动平台](#核心实现移动平台)
- [已知问题](#已知问题)
- [Roadmap](#roadmap)
- [开发约定](#开发约定)
- [致谢与许可](#致谢与许可)

---

## 玩法与操作

关卡由若干悬空平台组成，平台按预设速度在两点之间往返，部分平台同时自转。玩家需要在平台靠岸的瞬间起跳，一路推进到终点。

| 操作 | 按键 |
| --- | --- |
| 前后左右移动 | `W` `A` `S` `D` |
| 跳跃 | `Space` |
| 转动视角 | 鼠标移动 |
| 退出游戏 | `Alt + F4` |

输入系统使用 **Enhanced Input**：移动、跳跃、视角各自对应一个 Input Action，由角色蓝图引用；`AObstacleAssaultPlayerController` 在 `SetupInputComponent()` 中把 Mapping Context 注入本地玩家，手柄与触屏共用同一套 Action。

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 引擎 | Unreal Engine 5.6 |
| 语言 | C++20（`BuildSettingsVersion.V5`）+ 蓝图 |
| 输入 | Enhanced Input（Action 绑定见 `ObstacleAssaultCharacter.cpp`） |
| 渲染 | Lumen 全局光照、虚拟阴影贴图，DX12 |
| 模块依赖 | `EnhancedInput`、`AIModule`、`StateTreeModule`、`GameplayStateTreeModule`、`UMG`、`Slate` |
| 目标平台 | Windows 10 / 11 x64 |

## 快速开始

### 环境要求

| 依赖 | 版本 / 说明 |
| --- | --- |
| Unreal Engine | 5.6，通过 Epic Games Launcher 安装 |
| Visual Studio | 2022，勾选「使用 C++ 的游戏开发」工作负载 |
| Windows SDK | 10.0.19041 或更高 |
| 磁盘空间 | 引擎之外预留约 15 GB（`Intermediate/`、`DerivedDataCache/` 比较占地方） |

### 编译

```bash
git clone https://github.com/green3987/unreal-learn.git
cd unreal-learn
```

1. 右键 `ObstacleAssault.uproject` → **Generate Visual Studio project files**
2. 打开生成的 `ObstacleAssault.sln`
3. 配置选择 **Development Editor | Win64**，生成解决方案（`Ctrl + Shift + B`）
4. 按 `F5` 启动编辑器，默认加载 `/Game/MyStuff/MainLevel`

> 首次生成需要编译引擎相关模块，10～30 分钟属正常现象；之后的增量编译通常在 1 分钟内完成。

### 准备关卡资源

`Content/` 未入库，二选一：

**A. 复用已有工程**

把本地工程的 `Content/` 整个拷贝到仓库根目录，保持 `/Game/MyStuff/MainLevel` 的路径不变，直接打开工程即可。

**B. 从模板重建**

1. 用 UE 5.6 新建 **Third Person → C++** 工程
2. 用本仓库的 `Source/`、`Config/`、`ObstacleAssault.uproject` 覆盖新工程
3. 在 `Content/MyStuff` 下新建关卡 `MainLevel`
4. 新建 `AMovingPlatform` 的蓝图子类，挂一个 Static Mesh 作为平台，摆进关卡
5. 在 `Project Settings → Maps & Modes` 里把默认地图指向 `MainLevel`

> `Config/DefaultEngine.ini` 中的 `GameDefaultMap` 与 `EditorStartupMap` 写死了 `/Game/MyStuff/MainLevel`。关卡改名或换路径后记得同步修改，否则启动时会提示地图不存在。

### 打包

```bat
"C:\Program Files\Epic Games\UE_5.6\Engine\Build\BatchFiles\RunUAT.bat" BuildCookRun ^
  -project="D:\Projects\unreal-learn\ObstacleAssault.uproject" ^
  -noP4 -platform=Win64 -clientconfig=Shipping ^
  -cook -build -stage -pak -archive ^
  -archivedirectory="D:\Build"
```

打包前在 `Project Settings → Packaging` 取消勾选 **Include Debug Files**，可以显著减小包体。

## 项目结构

```text
unreal-learn/
├─ Config/
│  ├─ DefaultEngine.ini                      # 默认地图、GameMode、渲染设置
│  ├─ DefaultGame.ini                        # ProjectID / ProjectName
│  ├─ DefaultInput.ini                       # 轴映射与默认输入参数
│  ├─ DefaultEditor.ini
│  └─ DefaultEditorPerProjectUserSettings.ini
├─ Source/
│  ├─ ObstacleAssault.Target.cs
│  ├─ ObstacleAssaultEditor.Target.cs
│  └─ ObstacleAssault/
│     ├─ MovingPlatform.h / .cpp             # ★ 玩法核心：往返移动 + 自转平台
│     ├─ ObstacleAssaultCharacter.h / .cpp   # 第三人称角色（模板派生）
│     ├─ ObstacleAssaultPlayerController.h / .cpp
│     ├─ ObstacleAssaultGameMode.h / .cpp
│     ├─ ObstacleAssault.Build.cs
│     ├─ ObstacleAssault.h / .cpp            # 模块入口与日志分类
│     ├─ Variant_Combat/                     # 模板自带示例，本项目未使用
│     ├─ Variant_Platforming/                # 同上
│     └─ Variant_SideScrolling/              # 同上
├─ ObstacleAssault.uproject
├─ Construction_VOL1.png                     # 关卡搭建时的素材参考图
└─ docs/
   └─ DESIGN_NOTES.md                        # 移动平台的运动模型与改进记录
```

`Variant_*` 三个目录来自 UE 的 Third Person 模板（战斗、平台、横版三套示例），当前关卡没有引用它们，保留下来作为后续扩展的参考。

## 核心实现：移动平台

平台的全部行为都在 `Source/ObstacleAssault/MovingPlatform.cpp`，对外只暴露三个参数：

| 参数 | 类型 | 含义 |
| --- | --- | --- |
| `PlatformVelocity` | `FVector` | 移动速度（cm/s），方向即移动方向 |
| `MoveDistance` | `float` | 单程移动距离（cm） |
| `RotationVelocity` | `FRotator` | 自转速度（度/秒） |

当前的运动逻辑是「走满距离就吸附到端点再反向」：

```cpp
void AMovingPlatform::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    RotatePlatform(DeltaTime);

    DistanceMoved = GetDistanceMoved();

    if (DistanceMoved >= MoveDistance)
    {
        // 到点：吸附回端点，速度取反
        const FVector MoveDirection = PlatformVelocity.GetSafeNormal();
        const FVector NewStartLocation = StartLocation + MoveDirection * MoveDistance;

        SetActorLocation(NewStartLocation);
        StartLocation = NewStartLocation;
        PlatformVelocity *= -1;
    }
    else
    {
        SetActorLocation(GetActorLocation() + PlatformVelocity * DeltaTime);
    }
}
```

这套写法能跑通，但端点处会把「超出的那一小段」直接抹掉：平台先走到 `MoveDistance + ε`，再被瞬间拉回 `MoveDistance`，表现为每趟一次轻微回弹。60 FPS、速度 200 cm/s 时 ε 约 3.3 cm，30 FPS 时约 6.7 cm，肉眼可见。

改进思路、数学推导与三角波版本的完整实现记录在 [docs/DESIGN_NOTES.md](docs/DESIGN_NOTES.md)。

## 已知问题

| 问题 | 现象 | 位置 |
| --- | --- | --- |
| 端点吸附回弹 | 每到一个端点就回退约一帧的位移，伴随轻微顿挫 | `MovingPlatform.cpp` `Tick()` |
| 掉出地图无重生 | 角色低于 `KillZ` 被销毁后没有重新生成逻辑，只能重启 | `ObstacleAssaultGameMode` / `ObstacleAssaultCharacter` |
| 垂直平台穿模 | `SetActorLocation` 未开启 sweep，平台上升时会穿过角色胶囊体 | `MovingPlatform.cpp` `Tick()` |
| 自转平台带转角色 | 角色的 base 变换跟随平台旋转，站在上面视角会发飘 | `MovingPlatform.cpp` `RotatePlatform()` |
| 零参数退化 | `MoveDistance = 0` 时每帧都判定到点，平台原地抖动并刷日志 | `MovingPlatform.cpp` `Tick()` |

## Roadmap

- [ ] 用三角波运动模型替换端点吸附，消除回弹与时间丢失
- [ ] 为 `PlatformVelocity` / `MoveDistance` 增加零值卫语句
- [ ] 检查点与死亡重生（`PlayerStart` + 触发盒）
- [ ] 终点触发器与通关 UI
- [ ] 计时器与最佳成绩
- [ ] 跳跃、落地与平台音效
- [ ] 主菜单与暂停菜单
- [ ] 用 Git LFS 托管 `Content/`，让仓库开箱可运行

## 开发约定

- C++ 源文件统一 **UTF-8 with BOM**，避免 MSVC 在中文注释上抛 `C4819`
- 提交信息使用 `<type>: <subject>`，`type` 取 `feat` / `fix` / `docs` / `refactor` / `chore`
- 玩法参数尽量用 `UPROPERTY(EditAnywhere)` 暴露，方便在蓝图里调，不必反复编译
- 新增的类放在 `Source/ObstacleAssault/` 下，按功能分子目录，并在 `ObstacleAssault.Build.cs` 的 `PublicIncludePaths` 中登记

## 致谢与许可

- 角色、动画与关卡基础素材来自 **Epic Games** 的 Third Person 模板，版权归 Epic Games，遵循 [Unreal Engine EULA](https://www.unrealengine.com/eula)
- 玩法参考 **GameDev.tv**《Unreal Engine 5 C++ Developer》课程中的 Obstacle Assault 章节
- 本项目自写的代码以 [MIT](LICENSE) 协议开源
