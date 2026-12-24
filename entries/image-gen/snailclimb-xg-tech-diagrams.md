---
name: "xg-tech-diagrams"
genre: "image-gen"
url: "https://github.com/Snailclimb/xg-tech-diagrams"
repo: "Snailclimb/xg-tech-diagrams"
license: "MIT"
language: "HTML"
created: "2026-12-13"
updated: "2026-12-21"
forks: 10
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 123710
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は技術記事配图Skillの画風数を19種類と述べる一方、公式READMEはローカル図鑑に21種類と記載。 投稿ではxg-tech-diagramsの画風を19種類としているが、READMEはローカル図鑑に21種類と記載している。READMEに基づき21種類と記載し、投稿との不一致を記録した。"
stars: 148
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133887702944670149"]
fetched_at: "2026-12-24T05:21:04.386689+00:00"
---

# xg-tech-diagrams

## 出来ること

- 技術記事向けの図を作る3つのSkillを収録。xg-tech-diagramsは生图モデルを使う技術イラスト、xg-drawioは編集可能な.drawio図、xg-svgは数字や線を細かく制御するSVG図を作る用途。READMEのローカル図鑑には21種類の画風があると記載されている。

## 目的・背景

- 作者は、技術記事を書く際によく使う3種類の作図方法を、個別に導入できるSkillとして整理したと説明している。

## 依存関係

- xg-tech-diagramsは画像生成モデルの対応が必要で、READMEではGPT ImageまたはNano Bananaを推奨。xg-drawioの生成・構造検査・単ページ編集・エクスポート用ツールはPython 3.9以上の標準ライブラリのみを使うとREADMEに記載。

## 実行条件

- READMEではCodex、DeepSeek Harness、Claude Code、WorkBuddyなどAgent Skills対応ツールで利用できるとしている。各Skillはnpx skills addで個別導入するか、リポジトリを展開してskills/以下の対象フォルダーを利用ツールのSkill配置先へコピーする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例：xg-tech-diagramsは `npx skills add Snailclimb/xg-tech-diagrams --skill xg-tech-diagrams`、xg-drawioは `npx skills add Snailclimb/xg-tech-diagrams --skill xg-drawio`、xg-svgは `npx skills add Snailclimb/xg-tech-diagrams --skill xg-svg`。記事本文をAgentに渡し、作りたい図や画風を指定して使う例もREADMEに掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
