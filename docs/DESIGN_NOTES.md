# 移动平台设计笔记

记录 `AMovingPlatform` 的运动模型、当前实现的问题，以及建议的改法。文中的代码片段是**改进方案**，尚未合入主线。

---

## 1. 目标

一个平台只要给三个参数，就应该表现出可预期的往复运动：

| 参数 | 类型 | 含义 |
| --- | --- | --- |
| `PlatformVelocity` | `FVector` | 移动速度（cm/s），方向即移动方向 |
| `MoveDistance` | `float` | 单程移动距离（cm） |
| `RotationVelocity` | `FRotator` | 自转速度（度/秒） |

约束：

- 运动与帧率无关。30 FPS 和 144 FPS 下，平台在一个周期内走过的路径必须一致。
- 端点不丢时间。折返处的速度方向改变，但平均速度不能因此变慢。
- 参数可在蓝图里实时调整，不需要重启关卡。

## 2. 当前实现

`Source/ObstacleAssault/MovingPlatform.cpp`：

```cpp
void AMovingPlatform::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    RotatePlatform(DeltaTime);
    DistanceMoved = GetDistanceMoved();

    if (DistanceMoved >= MoveDistance)
    {
        const FVector MoveDirection = PlatformVelocity.GetSafeNormal();
        const FVector NewStartLocation = StartLocation + MoveDirection * MoveDistance;

        SetActorLocation(NewStartLocation);   // 吸附到端点
        StartLocation = NewStartLocation;
        PlatformVelocity *= -1;               // 反向
        // 此处还有一行 UE_LOG(LogTemp, ...)，为便于阅读省略
    }
    else
    {
        SetActorLocation(GetActorLocation() + PlatformVelocity * DeltaTime);
    }
}
```

思路是「走满 `MoveDistance` 就掉头」，逻辑上能闭环，但折返那一步是**瞬移**而不是**反射**。

## 3. 端点为什么会抖

设速度为 `v`，单帧时间为 `Δt`。平台在某一帧越过端点时，实际位移是 `v · Δt`，超出端点的部分为：

```text
ε = |v| · Δt
```

代码把平台直接拉回 `StartLocation + MoveDirection · MoveDistance`，也就是**倒退 ε 再反向**。ε 随帧率变化：

| 帧率 | `Δt` | ε（v = 200 cm/s） |
| --- | --- | --- |
| 30 FPS | 33.3 ms | 6.67 cm |
| 60 FPS | 16.7 ms | 3.33 cm |
| 144 FPS | 6.9 ms | 1.39 cm |

两个后果：

1. **视觉回弹**：每到一个端点，平台会往回跳一小段，低帧率下非常明显。
2. **时间丢失**：被抹掉的 ε 不会补回来，平台的实际平均速度比设定值慢，一个来回累计的误差与折返次数成正比。

另外，`Tick()` 里每帧调用的 `GetDistanceMoved()` 依赖「当前位置到 `StartLocation` 的直线距离」。一旦平台同时自转、或运动方向与 `PlatformVelocity` 不共线，这个距离就不再等于真实路程。

## 4. 三角波方案

把「已走路程」当成一个只增不减的标量，让它对 `2 × MoveDistance` 取模，再把结果折叠成 0 → D → 0 的三角波：

```cpp
// MovingPlatform.h
UPROPERTY(VisibleAnywhere, Category = "Moving Platform")
float TraveledDistance = 0.0f;

FVector MoveDirection = FVector::ZeroVector;
```

```cpp
// MovingPlatform.cpp
void AMovingPlatform::BeginPlay()
{
    Super::BeginPlay();

    StartLocation = GetActorLocation();
    MoveDirection = PlatformVelocity.GetSafeNormal();
}

void AMovingPlatform::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    RotatePlatform(DeltaTime);

    const float Speed = PlatformVelocity.Size();
    if (Speed <= KINDA_SMALL_NUMBER || MoveDistance <= KINDA_SMALL_NUMBER)
    {
        return;   // 零速度 / 零距离：不移动，也不刷日志
    }

    TraveledDistance += Speed * DeltaTime;
    TraveledDistance = FMath::Fmod(TraveledDistance, 2.0f * MoveDistance);

    // 前半程正向，后半程反向
    const float Offset = (TraveledDistance <= MoveDistance)
        ? TraveledDistance
        : (2.0f * MoveDistance - TraveledDistance);

    SetActorLocation(StartLocation + MoveDirection * Offset);
}
```

特点：

- 折返点是**连续**的：`TraveledDistance` 越过 `MoveDistance` 时，`Offset` 从 `D - δ` 平滑过渡到 `D - δ`，没有跳变。
- 不丢时间：速度恒定，`TraveledDistance` 单调递增，平均速度严格等于 `Speed`。
- 与帧率无关：位置只由累计路程决定，`Δt` 的抖动不会累积成相位误差。
- 不需要每帧做距离测量，`GetDistanceMoved()` 可以删掉或只留作调试。

代价是需要一个额外的 `TraveledDistance` 成员，并且 `MoveDirection` 要在 `BeginPlay()` 时缓存——运行中改 `PlatformVelocity` 的方向不会立刻生效，需要同步更新 `MoveDirection`（或提供 `SetPlatformVelocity()` 接口统一处理）。

## 5. 边界条件

| 情况 | 当前行为 | 建议 |
| --- | --- | --- |
| `MoveDistance = 0` | `0 >= 0` 恒成立，每帧吸附 + 打日志 + 速度取反 | Tick 开头卫语句直接返回 |
| `PlatformVelocity = 0` | 每帧 `SetActorLocation` 到原地，无实际位移但仍在 Tick | 同上，`Speed <= KINDA_SMALL_NUMBER` 时返回 |
| `MoveDistance` 为负 | `2 * MoveDistance` 为负，取模结果异常 | `UPROPERTY(meta = (ClampMin = "0.0"))` |
| 运行时改 `PlatformVelocity` | 方向立即变化，但 `StartLocation` 未重置，位置会跳变 | 用 setter 重置 `StartLocation` 与 `TraveledDistance` |

## 6. 与角色的交互

平台本身只是位移，角色能不能「站得住」取决于 `UCharacterMovementComponent::UpdateBasedMovement`：

- **水平移动**：角色作为平台的 base，水平位移会被继承，表现正常。
- **垂直上升**：`SetActorLocation` 默认 `bSweep = false`，平台会直接穿过角色胶囊体。需要改成 `SetActorLocation(NewLocation, /*bSweep=*/true)`，或把垂直平台做成「电梯」，让角色显式 `AttachToActor`。
- **自转**：`AddActorLocalRotation` 会改变 base 的旋转，角色的朝向跟着转，视角发飘。要么禁止可站立平台自转，要么在角色站上去时把 `bIgnoreBaseRotation` 置为 `true`（需要自己写重叠检测）。
- **世界坐标 vs 局部坐标**：`PlatformVelocity` 目前是世界空间方向，把平台旋转 90° 摆放后它仍然沿世界 X 轴移动。若希望「沿自身朝向移动」，需要在 Tick 里做 `GetActorRotation().RotateVector(PlatformVelocity)`——但如果平台同时自转，方向每帧都在变，通常会让人晕，建议二选一。

## 7. 后续

- 把三角波方案合入 `MovingPlatform.cpp`，并补一个简单的自动化测试（`FAutomationTestBase`，固定 `Δt` 跑一个周期，断言终点位置与相位）。
- 平台到达端点时广播一个委托，供音效和特效使用。
- 关卡侧补检查点与死亡重生，形成完整的玩法闭环。
