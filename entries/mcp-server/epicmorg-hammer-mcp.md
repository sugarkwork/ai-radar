---
name: "Hammer-MCP"
genre: "mcp-server"
url: "https://github.com/EpicMorg/Hammer-MCP"
repo: "EpicMorg/Hammer-MCP"
license: "MIT"
stars: 59
language: "C#"
created: "2026-11-10"
updated: "2026-12-23"
forks: 3
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 100
size_kb: 4590
archived: false
flags: ["unverified"]
risk_notes: "ベータ版。READMEではHammer++ 8873でライブ動作を確認したと作者が記載する一方、対応表の一部は静的解析に基づき、メモリレイアウト由来の項目にはライブ確認待ちとある。全対応エディターでの実用性・再現性は未確認。README添付内容が途中で切れているため、依存関係や実行条件の詳細は不明。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2129878585133465617"]
fetched_at: "2027-01-02T12:01:35.126286+00:00"
---

# Hammer-MCP

## 出来ること

- MCP経由でValve Hammer Editor系エディターのマップを参照・編集する。README記載の機能には、point entityの作成とkeyvalue設定、回転・削除、保存・undo・redo・Run Map・Check for Problems、保存済みVMFの要約とentity/I/O確認、FGDに対する検証、アセット参照確認、コンパイルログ解析、leak trace、コンパイル済みBSPのentity確認が含まれる。Source 2はREADME上では.vmap・FGDの読み取り等に限定された記載。

## 目的・背景

- エージェントからHammerのマップ編集・確認を行えるようにするMCPサーバー。READMEによると、Hammerの既存shell channelとメニューコマンドを利用し、エディターへのプラグイン追加や改変を必要としない。

## 依存関係

- READMEはMCPクライアントとの接続を説明し、trayアプリまたはstdio用CLIを記載。個別の依存パッケージ一覧は添付READMEの範囲では確認できない。

## 実行条件

- READMEのバッジにはWindows 10/11 x64と.NET 10の記載がある。Hammer自体はWindowsが必要とDockerfileの説明にある。対応エディターやビルドによって利用可能な機能が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: hammer-mcp.exeを起動し、設定でモード・アドレス・ポートを指定する（既定はlocalhost、47800）。必要に応じてLAN用tokenを設定してApplyし、Main画面でHammerプロセスを選択してAttach、Startする。トレイメニューからクライアント設定をコピーしてMCPクライアントに登録する。Hammerでマップを開いて保存してから利用する。

## 変更履歴

- 2027-01-02: 初回登録
