---
name: "Sculta Rattle"
genre: "mcp-server"
url: "https://github.com/ShuaixinHuang/sculta-rattle"
repo: "ShuaixinHuang/sculta-rattle"
license: "GPL-3.0"
stars: 359
language: "Python"
created: "2026-12-19"
updated: "2026-12-30"
forks: 28
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 171853
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/hsianghui/status/2138276896509153654"]
fetched_at: "2026-12-30T22:16:35.234430+00:00"
---

# Sculta Rattle

## 出来ること

- MCP経由でAIアシスタントに寸法を指定し、パラメトリック部品を作成できます。READMEは、取付板の穴位置・スロット幅・ポケット深さを指定してSTEP実体とPDF三面図を一度に生成する例、歯車の干渉チェック、機構アニメーション、オフラインStudioでのモデル確認と形式変換を説明しています。これらはREADMEの説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEによると、Sculta RattleはRattleで開発されたオープンソースの3Dモデリングツールキットです。

## 依存関係

- READMEにあるPython 3.10以上、NumPy、Pillow 10以上などの条件は、掲載されたショーケースの生成・レンダリング手順に対するものです。MCP本体の依存関係は、確認できたREADME本文からは特定できません。

## 実行条件

- ショーケースの手順はLinuxを前提とし、Python 3.10以上、NumPy、Pillow 10以上を指定しています。レンダリングにはC++17コンパイラ、libx264とAAC対応のFFmpeg、指定のDebianフォントも必要とREADMEにあります。MCPサーバー本体の実行条件は確認できた本文に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたショーケース用コマンドは、リポジトリのルートで `make showcase-test` を実行してOBJ/MTLを生成し、面を確認する手順です。動画生成には `make showcase-video` または `make showcase-video-zh` を使用します。これはMCPサーバーの起動手順ではありません。

## 変更履歴

- 2026-12-30: 初回登録
