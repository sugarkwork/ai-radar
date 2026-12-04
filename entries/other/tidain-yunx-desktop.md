---
name: "云析桌面版 · YunX-Desktop"
genre: "other"
url: "https://github.com/tidain/YunX-Desktop"
flags: ["unverified"]
risk_notes: "README 提醒百度网盘使用可能导致账号被风控。README 中的功能与性能描述为项目方说明，未独立验证。"
repo: "tidain/YunX-Desktop"
stars: 8003
forks: 623
open_issues: 84
size_kb: 7980
language: "Kotlin"
created: "2026-09-05"
updated: "2026-11-13"
archived: false
license: "AGPL-3.0"
commits_30d: 30
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120066429038780730"]
fetched_at: "2026-11-27T23:13:46.922641+00:00"
---

# 云析桌面版 · YunX-Desktop

## 出来ること

- 粘贴网盘分享链接、视频作品链接或 P2P 链接，解析内容并浏览、预览或下载。README 列出的网盘包括夸克、UC、迅雷、百度、139、123、115、光鸭和蓝奏云；视频平台包括抖音、快手、微博、小红书、哔哩哔哩、AcFun 和 Pixiv。还列有 GitHub 浏览与下载、浏览器下载接管、并发分片与断点续传等功能。以上为 README 所述功能，未独立验证。

## 目的・背景

- 项目 README 将 YunX-Desktop 介绍为 YunX 的官方 Windows 桌面版，并说明其与安卓版同属云析项目。

## 依存関係

- README 所列技术栈包括 Kotlin、Compose Multiplatform Desktop、SQLite（sqlite-jdbc）、OkHttp、JCEF、FFmpeg/ffplay（视频预览）、JavaFX Media（预览回退）及 Gopeed 下载引擎。构建使用 Gradle、jlink、jpackage 与 Inno Setup。视频预览引擎和 Gopeed 内核可通过应用的引擎管理功能下载、更新或卸载。

## 実行条件

- 项目面向 Windows。构建说明要求 Windows 10/11 x64；运行 run、package 或 installer 构建任务需要 C++ 编译器。README 称 JDK、Gradle 和 Inno Setup 无需手动安装。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README 给出的构建步骤：克隆 https://github.com/tidain/YunX-Desktop.git，进入仓库目录，运行 .\run.ps1 run 编译并启动；.\run.ps1 build 仅编译 Kotlin；.\run.ps1 package 生成便携版；.\run.ps1 installer 生成安装程序。使用时在「网盘」页登录，在「解析」页粘贴分享或视频链接，再从结果页选择预览或下载。

## 変更履歴

- 2026-12-04: 初回登録
