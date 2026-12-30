---
name: "Kaiju Engine"
genre: "other"
url: "https://github.com/KaijuEngine/kaiju"
repo: "KaijuEngine/kaiju"
license: "unknown"
stars: 4790
language: "Go"
created: "2023-11-17"
updated: "2026-12-30"
forks: 220
open_issues: 27
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 602401
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138175761228198321"]
fetched_at: "2026-12-30T12:30:51.634926+00:00"
---

# Kaiju Engine

## 出来ること

- Vulkanレンダラーとビジュアルゲームエディタを備えた2D/3Dゲームエンジン。ゲームプレイはGoまたはLuaで記述できる。組み込みMCPサーバーを介してコーディングエージェントを接続し、エディタ内または保存済みプロジェクトへのヘッドレス実行でLuaスクリプトを使ったレベル編集ができる。READMEには、開いたシーンの未保存編集をエージェントが参照する例、成功したLuaスクリプトの変更を1回のundoにまとめる説明、ゲームプレイの入力再生・一時停止・ステップ実行が記載されている。Lua拡張の階段生成例では段数、高さ、奥行き、幅、マテリアルを設定してプレビューできる。

## 目的・背景

- 作者は、アート制作者が操作しやすく、開発者がAI支援を利用できるゲームエンジンを目指すと説明している。エディタは開発中で、既存プロジェクトには互換性を壊す変更がある場合がある。

## 依存関係

- READMEのソースビルド手順では、リポジトリをサブモジュール付きでcloneする。サブモジュールなしで取得した場合は、content toolsの取得に `git submodule update --init --recursive` を実行するよう記載されている。

## 実行条件

- READMEでは、開発環境とデスクトップ実行対象としてWindows、Linux、macOS、さらにAndroidを対象に挙げている。デスクトップのソースビルドにはGo 1.27以降と実行時のVulkanドライバーが必要。Cコンパイラーなしでビルドする場合は `CGO_ENABLED=0` を指定でき、Androidのパッケージ化にはNDKが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/macOSでは `git clone --recurse-submodules https://github.com/KaijuEngine/kaiju.git`、`cd kaiju/src`、`CGO_ENABLED=0 go build -tags="debug,editor,filedrop" -o ../ ./` の順に実行し、リポジトリ直下で `./kaijuengine.com guide` を起動する。Windows PowerShellでは同様にclone後、`$env:CGO_ENABLED = "0"` を設定して `go build -tags="debug,editor,filedrop" -o ../ ./` を実行し、` .\kaijuengine.com.exe guide` を起動する。

## 変更履歴

- 2026-12-30: 初回登録
