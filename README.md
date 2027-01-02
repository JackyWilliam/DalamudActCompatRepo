# DalamudActCompatRepo

Custom Dalamud repository for DACT.

此仓库同时提供独立卫月插件 **DACT 修复工具**。安装了错误编号 4.4.0.0 的用户可在 `/xlplugins` 搜索安装，停用 DACT 主插件后点击修复，完成后重启一次游戏并重新启用 DACT。工具保留配置并备份旧安装；[详细说明](https://github.com/JackyWilliam/DalamudActCompat/tree/main/tools/DACT.Repair)。它是游戏内插件，不需要运行外部软件。

另有独立卫月插件 **FFUI**：把卫月和其他插件的窗口换成 FF14 原版界面的样子，并带一个快捷搜索（默认 Ctrl+Shift+T）。在 `/xlplugins` 搜索 FFUI 安装，输入 `/ffui` 开关。不装 DACT 也能用。国服和国际服通用，自动识别，文字支持卫月的全部 11 种语言；国际服刚开始支持，遇到问题请反馈。[源码](https://github.com/JackyWilliam/EorzeaUi)以 AGPL-3.0 公开。

另有独立卫月插件 **探路者**（内部名 TanLuZhe，以前叫过 Pathfinder 和 Wayfinder）：在地图上插旗，它自己走、骑、飞、潜水、换图、传送过去，也能去住宅区、回自己的房子、换服务器。在 `/xlplugins` 搜索“探路者”安装，输入 `/findaway` 打开。副本里要先登录 DACT 的账号、同意风险说明才能用；别的玩家看得见你在自动跑，有被举报、封号的风险。国际服还没有在游戏里测过，界面只有中文。其他插件的作者看这里：[接口文档](https://github.com/JackyWilliam/findaway-api)。

Users add this raw URL in Dalamud:

```text
https://raw.githubusercontent.com/JackyWilliam/DalamudActCompatRepo/main/pluginmaster.json
```

This repository contains the public repository metadata and its release-sync automation. The plugin source and release ZIP live in:

```text
https://github.com/JackyWilliam/DalamudActCompat
```

The metadata on `main` points to the latest published release ZIP, so existing users keep the same repository URL across updates.

## 账号与激活码 / Account and activation key

DACT 需要登录账号。激活码免费，可以自助领取：加入 [Discord 服务器](https://discord.gg/mZHFwXe7Gk)，在右侧成员列表的 Bot 分组找到 DACT 并私聊，输入 `/dact-code` 领取（也可以输入 `/dact` 后点「获取激活码」）。领码要求 Discord 账号注册满 30 天，每个 Discord 只能用领来的码注册一个账号，而且这个账号之后只能绑定领码的那个 Discord，所以领来的码转给别人也用不了。达不到条件的，可以加入 QQ 群 **1098561701** 找管理员领取，或向已有账号的朋友要邀请码。

第一次在 Discord 绑定账号时，绑定窗口要求照抄口令「本插件完全免费，小店死个妈」，标点和空格不影响。DACT 和激活码都是免费的，有人向你收钱就是骗子。

DACT needs an account. Activation keys are free: join the [Discord server](https://discord.gg/mZHFwXe7Gk), message the DACT bot (listed under Bot on the right) and run `/dact-code` (or run `/dact` and press 获取激活码, Get activation key). Your Discord account must be at least 30 days old. Each Discord can register one account with a claimed key, and that account can only be linked to the Discord that claimed it, so a claimed key is useless to anyone else. When you link Discord for the first time, type the passphrase `DACT is free, resellers go to hell`. Nobody should ever charge you for DACT.

## Automatic synchronization

`.github/workflows/sync-latest-release.yml` checks the source repository's latest
stable GitHub Release every 15 minutes. When it finds a newer numeric release,
it validates the preferred `DalamudActCompat-core.zip` asset (with the legacy
`DalamudActCompat.zip` name retained as a fallback), derives the installer changelog
from the release highlights, preserves other plugin entries, and commits the updated `pluginmaster.json` to this
repository with its own scoped `GITHUB_TOKEN`.

No personal access token or cross-repository secret is required. A manual run is
also available under GitHub Actions; select `force` to rewrite and verify the
current release metadata even when its version has not changed.

For local validation:

```powershell
./tools/sync-latest-release.ps1
```

Then verify:

```text
https://raw.githubusercontent.com/JackyWilliam/DalamudActCompatRepo/main/pluginmaster.json
```
