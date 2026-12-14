---
name: "x64dbg"
genre: "other"
url: "https://github.com/x64dbg/x64dbg"
repo: "x64dbg/x64dbg"
license: "unknown"
stars: 50590
language: "C++"
created: "2015-04-11"
updated: "2026-12-06"
forks: 3002
open_issues: 581
commits_30d: 59
commit_cadence: "daily"
commits_90d: 100
size_kb: 65966
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIの取得値でunknown。READMEから利用条件の詳細は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/0xluffy_eth/status/2131728291124179002"]
fetched_at: "2026-12-14T10:46:57.203225+00:00"
---

# x64dbg

## 出来ること

- READMEは、x64dbgをソースコードのない実行ファイルのマルウェア解析やリバースエンジニアリングを目的とするWindows用バイナリデバッガーと説明している。プラグインシステムも備えると記載されている。

## 目的・背景

- ソースコードを持たない実行ファイルの解析・デバッグを行うためのツールとして紹介されている。マルウェア解析にも言及があるが、READMEは特定の解析結果や有効性を保証していない。

## 依存関係

- READMEに実行時の依存関係の記載はない。クレジットにはデバッガーコアや逆アセンブルなどに利用するプロジェクトが列挙されている。

## 実行条件

- Windows向け。READMEの手順はスナップショットをダウンロードして書き込み可能な場所に展開し、32ビット対象にはx32\\x32dbg.exe、64ビット対象にはx64\\x64dbg.exeを実行するというもの。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesまたはSourceForgeのsnapshotsからスナップショットを取得する。
2. ユーザーが書き込み可能な場所に展開する。
3. 32ビット実行ファイルを解析する場合はx32\\x32dbg.exe、64ビット実行ファイルの場合はx64\\x64dbg.exeを起動する。アーキテクチャが不明ならx96dbg.exeから選択できる。

## 変更履歴

- 2026-12-14: 初回登録
