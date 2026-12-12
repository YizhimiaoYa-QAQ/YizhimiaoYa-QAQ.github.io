---
title: Coopanion 扩展：完成提醒（completion-watch）
date: 2026-12-12 18:00:00
tags:
  - Coopanion
  - 扩展
  - 下载
  - 开源
categories:
  - 技术
description: Coopanion 扩展 completion-watch（完成提醒）：盯下载目录和进程，文件落盘或进程退出时立刻推送事件，让模型不用 Start-Sleep 猜时间。
---

**completion-watch**（中文名「完成提醒」）是一个 Coopanion 扩展。它在「你等的那个东西结束」的那一秒推一条 `trigger: 'flush'` 事件，把模型直接叫醒，不用再 `Start-Sleep` 猜时间。

写它的起因很具体：让 AI 帮忙起后台下载、跑长任务时，等的这一段只能靠 `Start-Sleep` 估、或者设个闹钟过几分钟回来问一遍，估早了没下完，估晚了白等。

仓库：<https://github.com/YizhimiaoYa-QAQ/cortico-world-completion-watch>

## 它干两件事

**一、盯文件落盘。** 监视几个目录，文件大小和修改时间连续 2 秒不变（面板里能调），或者临时文件改名成了正式文件，立刻推 `download.completed`，正文里带文件名、完整路径、大小、耗时。临时文件 5 分钟没变化还会推一条 `download.stalled` 告诉你「这个疑似卡住了」，别干等。

**二、盯进程退出。** 把 `Start-Process` 拿到的 PID 登记进去（`watch_process(pid, label?)`），进程一退出立刻推 `process.exited`，带退出码和跑了多久。

所有事件都是 `flush`，不排队不等下一拍，这一下就是叫醒。

举几个我实际用到的：

- `curl` 下一个 20 MB 的东西，下完 6 秒内收到事件；
- DSH 跑一轮构建，进程退出时收到退出码，不用 `Start-Sleep` 估时间；
- 浏览器下载、Ghost Downloader 也都能捕获——它只认文件系统，不绑下载器。

## 推什么事件

| type | 什么时候推 | text 里有什么 |
|---|---|---|
| `download.completed` | 文件稳定 2 秒；或 `.part` 这类临时文件消失、正式文件出现 | 文件名、路径、人类可读大小、耗时、目录 |
| `download.stalled` | 临时文件 5 分钟无变化 | 文件名、路径、已下大小、卡住多久 |
| `process.exited` | 登记的进程退出 | 进程名、PID、退出码、从登记到退出的时长 |

同一批完成的文件会合并成一条，单条正文上限 2000 字，超出列前 20 个。

## 判定细节

- **稳定判定**：`size` 和 `mtime` 连续 2 秒不变，且同目录没有「伴生临时文件」。
- **改名判定**：出现过的临时文件消失、同名正式文件出现，立即判完成。
- **临时后缀**：`.crdownload` `.part` `.partial` `.download` `.opdownload` `.tmp` `.!qb` `.aria2`。
- **伴生临时文件**：同目录里以正式文件名开头的文件。比如 `movie.zip.crdownload` 会挡住 `movie.zip` 提前判完成。
- **扫描**：`fs.watch(dir, {recursive:true})` 触发 + 每 2 秒全量扫描兜底，最多 3 层，跳过隐藏目录、`.git`、`node_modules`。只读 `size/mtime`，不读文件内容。
- **去重**：已上报的按 `路径|大小|mtime` 记在 `delivered.json`，重启不重报；同一路径 30 秒最多一条；扫描和 HTTP 上报并发时也只推一次。
- **启动基线**：启动时已经在目录里的旧文件只建基线不补报，免得一开就刷屏。

## 装法

npm 上已经发了：`cortico-world-completion-watch@0.2.0`。

```powershell
& 'G:\coopanion\resources\app\app\shims\corepack.cmd' pnpm -C 'G:\coopanion\data\extensions' add cortico-world-completion-watch@0.2.0
```

然后两处配置：

`extensions\world-owners.json`

```json
"completion-watch": "cortico-world-completion-watch"
```

`companion\config.json` 的 `worlds` 里

```json
"completion-watch": { "enabled": true }
```

重启 Core。日志里出现 World 启动记录就说明挂上了，再对模型说一句「用 download_watch_dirs 列出当前监视目录」验证工具在。

本机开发可以直接 `link:` 指向项目目录，改完重启就生效。

## 0.2.0 加了设置面板

World 页的「设置」里能看状态、改五个参数（`stableMs`、`scanIntervalMs`、`batchWindowMs`、`stalledAfterMs`、`maxTrackedFiles`，全部热更新，不用重启）、加删监视目录、看最近事件。5 秒自动刷新，中英文跟着界面语言走。

## 踩过的坑

**默认监视目录里有 `G:\coopanion\data\tmp`，这个是坑。** Coopanion 自己会往那里写 1～2 MB 的 `.tmp`（重启、截图的时候），那些文件被锁着删不掉、也不变化，于是扩展一遍一遍报「下载卡住」。我用 `download_watch_dirs action=remove` 把它摘掉了。别人装估计也会踩，下个版本准备默认去掉，或者加个最小体积阈值。

另外两件小事：

- `node --test` 在这台机器上会 EPERM，所以自测用的是 `node selftest.ts`，**28/28** 通过。
- 面板已经写了，但真机 World 页里的挂载渲染、`setConfig` 往返、目录选择对话框、中英文切换这几项还没逐个验过，属于「还没验」不是「还没做」。

## 状态

- npm：`0.2.0` 已上线
- GitHub Release：`v0.2.0`
- 在扩展市场的收录 issue 已开（`Pal-AI-Lab/cortico-extensions#1358`），等收录

代码在 <https://github.com/YizhimiaoYa-QAQ/cortico-world-completion-watch>，有需要直接拿去改。
