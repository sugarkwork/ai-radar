---
name: "拍片哥EasyGame"
genre: "coding-agent"
url: "https://github.com/paipiange2/easygame"
repo: "paipiange2/easygame"
flags: ["unverified"]
risk_notes: "元投稿は公開先を13件、授权後に自動提审できる入口を7件と説明する一方、READMEは18プラットフォーム、Tier Aの8件でCLI/APIによる自動処理を説明している。対象範囲や版の違いはREADMEだけでは確定できないため、本文ではREADMEの記載として区別する。READMEの機能説明は作者による記述であり、独立した動作確認ではない。"
stars: 558
forks: 86
open_issues: 3
size_kb: 3221
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-31"
archived: false
license: "MIT"
commits_30d: 25
commits_90d: 25
commit_cadence: "daily"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/0xGky/status/2137951705899954444"]
fetched_at: "2026-12-31T11:36:03.416786+00:00"
---

# 拍片哥EasyGame

## 出来ること

- 公式READMEは、AIエージェントからゲームプロジェクトを検査し、対象プラットフォーム向けにパッケージを作成するSkillとして説明している。README記載では18プラットフォームを対象とし、CLI/API経由の処理、標準ZIPと公開用資料の作成、ローカル可視化ワーク台を提供する。公開前に確認を求めるフローも説明されている。これらはREADME上の説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEは、AIで作成した小規模ゲームを複数の配信先へ公開する作業をまとめるプロジェクトとして紹介している。プロジェクトはv2.2.0以降、旧名 ai-minigame-publisher から拍片哥EasyGame（easygame）へ改称したと記載されている。

## 依存関係

- READMEの環境説明ではNode.js 18以上が必要で、第三者npm実行時依存はないとされる。プラットフォーム別の公式CLIや認証情報などは、利用する公開先に応じて必要になる場合があるとREADMEに記載されている。

## 実行条件

- README記載の基本要件はNode.js 18以上。Skillの導入方法としてWindowsのPowerShell用スクリプトとmacOS/Linux用シェルスクリプトが案内されている。公開先の認証やツール要件はプラットフォームごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内では、AIエージェントにリポジトリ内のinstall.ps1またはinstall.shを実行してSkillを導入するよう依頼する。導入後、ゲームプロジェクトのディレクトリで公開先を指定して検査・パッケージ作成を行い、プレビューを確認する。正式な提审・公開には明示的な確認を行うコマンド例が掲載されている。

## 変更履歴

- 2026-12-31: 初回登録
