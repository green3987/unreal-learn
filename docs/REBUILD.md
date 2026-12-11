# 工程重建指南

记录当前工程的实际状态，以及在 `Content/` 丢失后如何把可编辑工程重新搭起来。

## 一、现状盘点

| 内容 | 状态 | 位置 |
| --- | --- | --- |
| C++ 源码 / Config / `.uproject` | **在** | 本仓库 |
| `Content/`（关卡、蓝图、素材包） | **丢失** | 只剩 cooked 成品 |
| 打包成品（Windows Shipping） | **在** | `D:\mytestgame\obstacleassault`，1.26 GB |
| GitHub Release 资产 | **无** | 两个 release 的 `assets` 都是 0，上传没有成功 |

> **cooked 包不能反编译回工程。** `.ucas` / `.utoc` 里的资产已经是运行时格式：蓝图图被编译成字节码、材质编译成 shader、关卡打包成 cooked `.umap`。编辑器打不开这些文件，也没有工具能把它们还原成可编辑的资产。成品包的唯一用途是**跑起来对照关卡布局**。

## 二、Content 清单

从成品包的 `.utoc` 索引反查，工程共有 **1012 个资产**，按目录分布如下：

| 目录 | 资产数 | 来源 | 处理方式 |
| --- | --- | --- | --- |
| `Content/MyStuff` | 7 | 自己做的 | 手工重建 |
| `Content/Asian_Village` | 735 | Fab 素材包 | 从 Fab 重新下载 |
| `Content/Survival_Character` | 128 | Fab 素材包 | 从 Fab 重新下载 |
| `Content/Construction_VOL1` | 101 | Fab 素材包（Dekogon） | 从 Fab 重新下载 |
| `Content/Characters` | 24 | UE 模板人偶 | 新建工程自带 |
| `Content/Input` | 9 | Enhanced Input 资产 | 新建工程自带 |
| `Content/ThirdPerson` | 3 | UE 模板 | 新建工程自带 |
| `Content/BPI_Interactable` | 1 | 自己做的接口 | 手工重建 |

`Content/MyStuff` 里的 7 个文件：

| 资产 | 类型 | 说明 |
| --- | --- | --- |
| `MainLevel.umap` | 关卡 | 主关卡，`DefaultEngine.ini` 指向它 |
| `MainLevel.ubulk` | 关卡附属 | 关卡的 bulk 数据，随 umap 自动生成 |
| `BP2_MovingPlatform` | 蓝图 | `AMovingPlatform` 子类，水平往返平台 |
| `BP_RotatingPlatform` | 蓝图 | 自转平台 |
| `BP_Rotating2` | 蓝图 | 自转平台变体 |
| `BP_Rotating3` | 蓝图 | 自转平台变体 |
| `BP_InteractivePlatform` | 蓝图 | 交互平台 |

## 三、重建步骤

1. **拉仓库**

   ```bash
   git clone https://github.com/green3987/unreal-learn.git
   ```

2. **用编辑器新建工程**：UE 5.6 → Third Person → C++ → 项目名 `ObstacleAssault`，路径选 `D:\mytestgame`。**必须走编辑器向导**，它会自动拷贝人偶资源、Input 资产并修正蓝图对 C++ 类的引用；手工复制模板目录会留下 `/Script/TP_ThirdPerson` 的悬空引用。

3. **覆盖工程文件**：关掉编辑器，用仓库里的 `Source/`、`Config/`、`ObstacleAssault.uproject` 覆盖新工程的同名文件。

4. **编译**：右键 `.uproject` → Generate Visual Studio project files → 打开 sln → `Development Editor | Win64` 生成。

5. **重建关卡**：新建 `/Game/MyStuff/MainLevel`，把平台蓝图摆进去。平台参数建议：

   | 平台类型 | `PlatformVelocity` | `MoveDistance` | `RotationVelocity` |
   | --- | --- | --- | --- |
   | 水平往返 | `(200, 0, 0)` | `400` | `0` |
   | 垂直升降 | `(0, 0, 100)` | `300` | `0` |
   | 原地自转 | `(0, 0, 0)` | `0` | `(0, 45, 0)` |

   这些是课程里的常用值，实际按关卡需要调整。

6. **导回素材包**：从 Fab 重新下载 `Asian_Village`、`Survival_Character`、`Construction_VOL1`，在各自工程里 **Migrate** 到本项目，保持 `/Game/Asian_Village` 等路径不变。

7. **对照参考**：重建期间可以直接运行 `D:\mytestgame\obstacleassault\ObstacleAssault.exe`，边跑边看原关卡的高低差与平台节奏。

## 四、防止再丢

- **Content 走 Git LFS**

  ```bash
  git lfs install
  git lfs track "Content/**"
  git add .gitattributes
  ```

  然后把 `.gitignore` 里的 `Content/` 一行删掉。素材包体积大，建议只把 `Content/MyStuff`、`Content/Input` 这类自建资产入库，第三方包在 README 里列版本号即可。

- **定期整包备份**：每周把工程目录压成 zip 丢网盘，比指望单一 Git 仓库稳妥。

- **发 Release 用命令行**：网页上传大文件容易中断且没有断点续传，1 GB 以上的包请用

  ```bash
  gh release upload <tag> ObstacleAssault-Windows.zip
  ```

  上传完在页面上确认 `Assets` 里真的有文件——这次的包就是上传失败了但看起来像成功。
