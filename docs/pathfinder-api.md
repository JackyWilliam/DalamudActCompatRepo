# 探路者接口文档

让你的插件叫探路者把角色带到某个地方。走、骑、飞、潜水、换图、传送、进住宅区、换服务器都由它自己决定，你只要说去哪。

接口版本：`1`（探路者 0.2.0.0 起）。

## 先看个例子

用的是卫月的插件互通（IPC）。不用引用探路者的程序，参数和结果都是普通类型。

```csharp
using System.Numerics;
using Dalamud.Plugin;

public static class Example
{
    public static string Go(IDalamudPluginInterface pluginInterface)
    {
        // 去红玉海（区域 613）的这个位置
        var goTo = pluginInterface.GetIpcSubscriber<uint, Vector3, string>("Pathfinder.GoTo");
        return goTo.InvokeFunc(613, new Vector3(350, -119, -231)); // 返回空字符串就是出发了，不然是走不了的原因
    }
}
```

所有名字前面都有 `Pathfinder.`，下面的表里省略了。

## 用之前要知道的

- **在游戏主线程里调用**。`Framework.Update`、界面绘制、命令里都可以；自己开的线程里不行，要用 `framework.RunOnFrameworkThread` 转过去。
- **玩家没装探路者时，调用会抛 `IpcNotReadyError`**，要接住。最下面有一份写好的封装，可以直接拿去用。
- **返回空只代表出发了，不代表到得了**。算路在后台做，到没到要等 `Finished`。
- 副本里不走。
- 玩家可以在探路者的设置里关掉「允许其他插件使用探路者」，关掉后都会被拒绝。
- 玩家设了传送费上限的话，你叫的这一趟也照样受限。

## 叫它走

结果都是 `string`：空的是出发了，不然是走不了的原因。

| 名字 | 参数 | 做什么 |
|---|---|---|
| `GoToFlag` | 无 | 去玩家在地图上插的旗 |
| `GoTo` | `uint` 区域，`Vector3` 位置 | 去这个位置。有高度，桥上桥下分得清 |
| `GoToPoint` | `uint` 区域，`Vector2` 平面位置 | 只知道平面位置时用，`X` 是世界坐标的 X，`Y` 是世界坐标的 Z。上下有好几层时，去最好走的那层 |
| `GoToPlot` | `uint` 住宅区，`int` 第几区，`int` 几号，`uint` 服务器 | 去住宅区。区是 1 到 30，号是 1 到 60，号填 0 就只到那一区；服务器填 0 就是不换 |
| `GoToWorld` | `uint` 服务器 | 只换服务器。要和现在在同一个大区 |
| `Stop` | 无 | 停下。只停得了你自己叫的那一趟 |

正在走的时候可以再叫一次，它会改去新的地方。

## 问它

| 名字 | 结果 | 意思 |
|---|---|---|
| `Version` | `int` | 接口版本，现在是 1 |
| `Ready` | `bool` | 现在能不能叫：进了游戏、不在副本里、玩家允许其他插件使用。不包括“有没有别人正在用” |
| `Travelling` | `bool` | 是不是正在赶路，不管谁叫的 |
| `Asker` | `string` | 这一趟是哪个插件叫的；玩家自己点的，或者没在赶路，是空的 |
| `Status` | `string` | 正在做什么，或者上一趟怎么结束的。给人看的中文 |
| `Steps` | `string[]` | 这一趟分哪几步，例如“飞 345 米”。还在算路、或者没在赶路时是空的 |
| `Step` | `int` | 正在做第几步，从 0 数起；没在赶路是 -1。全部做完的那一刻会等于 `Steps` 的长度 |
| `Seconds` | `float` | 大约还要几秒；还不知道、或者没在赶路是 -1 |

## 它会告诉你

| 名字 | 参数 | 什么时候 |
|---|---|---|
| `Finished` | `bool` 到没到，`string` 怎么结束的 | 每一趟结束时，包括玩家自己点的，和中途改去别处的 |

要注意三点：

- **怎么认出是自己那一趟**：叫它走、返回空以后，下一次 `Finished` 就是你的。别的插件和你抢不了，见下面“谁说了算”。
- 你在路上又叫了一次时，前一趟会先结束，`Finished(false, "改去别处了")` 在你那次调用**返回之前**就会来。
- 收到 `Finished` 想接着去下一处，**等下一帧再叫**，不要在回调里直接叫。

探路者自己被关掉时不会发 `Finished`，再调用会抛 `IpcNotReadyError`。

## 谁说了算

- 玩家自己点的那一趟，插件改不了，也停不了。
- 一个插件叫的那一趟，别的插件改不了，也停不了。
- 玩家随时可以停下，或者自己改去别处。

被拒绝时返回的是“玩家自己正在用”或者“某某插件 正在用”。

## 常见的原因

这些字是给人看的，以后可能会改，**不要拿它来判断**。要判断就看是不是空的，或者 `Finished` 的第一个参数。

| 返回的字 | 意思 |
|---|---|
| 玩家在探路者的设置里没有允许其他插件使用 | 设置里关掉了 |
| 要在游戏主线程里调用 | 在别的线程里叫了 |
| 在副本里，出来再走 | |
| 手上有事（制作、采集、交易或搬东西），做完再走 | |
| 地图上没有插旗…… | 叫了 `GoToFlag`，但没有旗 |
| 旗子在住宅区，先选去第几区 | 改用 `GoToPlot` |
| 没有这一区或这个号 | `GoToPlot` 的参数不对 |
| 去不了这个服务器 | 不在同一个大区，或者没有这个编号 |
| 在队伍里换不了服务器，先退队 | |
| 出错了 | 探路者自己出错，详细的在卫月日志里 |

## 编号从哪来

- **区域**：游戏表 `TerritoryType` 的行号，和 `IClientState.TerritoryType` 一样。
- **位置**：世界坐标，和 `IGameObject.Position` 一样，不是地图上写的 X、Y。
- **服务器**：游戏表 `World` 的行号。
- **住宅区**：

| 编号 | 住宅区 |
|---|---|
| 339 | 海雾村 |
| 340 | 薰衣草苗圃 |
| 341 | 高脚孤丘 |
| 641 | 白银乡 |
| 979 | 穹顶皓天 |

## 可以直接拿去用的封装

```csharp
using System;
using System.Numerics;
using Dalamud.Plugin;
using Dalamud.Plugin.Ipc;
using Dalamud.Plugin.Ipc.Exceptions;

/// <summary>叫探路者赶路。没装探路者时，叫它会返回原因，不会抛异常。</summary>
public sealed class PathfinderClient : IDisposable
{
    private const string Missing = "没有安装探路者，或者没有启用";
    private readonly ICallGateSubscriber<bool> ready;
    private readonly ICallGateSubscriber<uint, Vector3, string> goTo;
    private readonly ICallGateSubscriber<uint, int, int, uint, string> goToPlot;
    private readonly ICallGateSubscriber<string> stop;
    private readonly ICallGateSubscriber<bool, string, object?> finished;
    private bool mine;

    /// <summary>你叫的那一趟结束了：到没到，和怎么结束的。想接着走，等下一帧再叫。</summary>
    public event Action<bool, string>? Finished;

    public PathfinderClient(IDalamudPluginInterface pluginInterface)
    {
        ready = pluginInterface.GetIpcSubscriber<bool>("Pathfinder.Ready");
        goTo = pluginInterface.GetIpcSubscriber<uint, Vector3, string>("Pathfinder.GoTo");
        goToPlot = pluginInterface.GetIpcSubscriber<uint, int, int, uint, string>("Pathfinder.GoToPlot");
        stop = pluginInterface.GetIpcSubscriber<string>("Pathfinder.Stop");
        finished = pluginInterface.GetIpcSubscriber<bool, string, object?>("Pathfinder.Finished");
        finished.Subscribe(OnFinished);
    }

    public bool Ready { get { try { return ready.InvokeFunc(); } catch (IpcNotReadyError) { return false; } } }

    /// <returns>走不了的原因；出发了为 null。下面几个都一样。</returns>
    public string? GoTo(uint territory, Vector3 position) => Start(() => goTo.InvokeFunc(territory, position));
    public string? GoToPlot(uint territory, int ward, int plot, uint world = 0) => Start(() => goToPlot.InvokeFunc(territory, ward, plot, world));
    public string? Stop() => Ask(stop.InvokeFunc);

    private string? Start(Func<string> call)
    {
        var why = Ask(call);
        // 返回以后才算是自己的：改去别处时，前一趟的 Finished 在返回之前就来了。
        if (why is null) mine = true;
        return why;
    }

    private static string? Ask(Func<string> call)
    {
        try { return call() is { Length: > 0 } why ? why : null; }
        catch (IpcNotReadyError) { return Missing; }
    }

    private void OnFinished(bool arrived, string how)
    {
        if (!mine) return; // 玩家自己点的，或者别的插件叫的
        mine = false;
        Finished?.Invoke(arrived, how);
    }

    public void Dispose() => finished.Unsubscribe(OnFinished);
}
```

## 版本约定

- 只是多加接口，`Version` 不变。
- 改了已有接口的名字、参数或结果，`Version` 加一，并写在这里。

## 现在的状况

- 国服可用。国际服只核对过程序能对上，没有在游戏里跑过。
- 这套接口还没有别的插件在游戏里真正用过。遇到不对的地方，请到库链仓库提 issue。
