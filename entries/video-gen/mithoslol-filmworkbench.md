---
name: "Filmworkbench"
genre: "video-gen"
url: "https://github.com/Mithoslol/Filmworkbench"
repo: "Mithoslol/Filmworkbench"
stars: 40
forks: 9
open_issues: 1
size_kb: 83955
language: "Python"
created: "2026-11-07"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 48
commits_90d: 51
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2134533803297390652"]
fetched_at: "2026-12-21T08:03:21.556441+00:00"
---

# Filmworkbench

## 出来ること

- Claude Code、Codex、ローカルLLMを使い、ショット設計、プロンプト作成、クリップの接続確認を進める。ComfyUI上のMiniMax H3で映像・台詞・音声を生成し、1080pへの高精細化や任意の4K処理に対応すると作者は説明している。

## 目的・背景

- 短い生成クリップをつなぎ、人物や場面の連続性を確認しながら映画を制作する。作者は演技の硬さや格闘場面の生成に課題が残ると述べている。

## 依存関係

- 映像生成にはComfyUIとMiniMax H3のモデルが必要。操作にはClaude Code、Codex、またはローカルLLMを使う。エージェントや画像ツールはクラウドサービスを利用する場合がある。

## 実行条件

- 新規セットアップにはモデルのライセンス確認と約55 GBのモデル容量が必要。ダウンロード中は110 GBと出力用の追加領域を確保する。READMEの実測例は作者によるRTX 5090での結果。AMD、Mac、Intel Arc、Linuxについては実験的とされる。

対応言語: 対話言語は指定可能。作者はドイツ語映画と短い英語シーンを試したと報告。（出典: https://github.com/Mithoslol/Filmworkbench）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- v0.4.6のZIPを取得して展開し、エージェントでフォルダーを開く。AGENTS.mdを読むよう指示し、インストールやダウンロード前に確認を求める。READMEの短い試行用プロンプトを使い、Quick HD付きの試行と最初のクリップの提示、3分のstage 1処理時間の見積もりを依頼する。

## 変更履歴

- 2026-12-22: 初回登録
