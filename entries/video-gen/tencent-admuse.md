---
name: "AdMuse Video"
genre: "video-gen"
url: "https://github.com/Tencent/Admuse"
flags: ["unverified"]
risk_notes: "READMEはコードをApache 2.0と表示しているが、LICENSE本文は未確認。62.3%の比較投票結果は作者の報告であり、独立検証は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "Tencent/Admuse"
stars: 8
forks: 2
open_issues: 0
size_kb: 121136
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/crazyMLguy/status/2134756654252188121"]
fetched_at: "2026-12-20T23:32:03.024407+00:00"
---

# AdMuse Video

## 出来ること

- READMEによると、商品画像や参考広告を使い、広告動画と編集可能なプロジェクトを生成する。既存の広告を参考に商品、字幕、カット構成を変更する使い方を掲載。

## 目的・背景

- 広告制作の事例を再利用可能なエージェント用スキルとサンプルにまとめ、商品広告の制作を支援する。

## 依存関係

- Codex、WorkBuddy、Claude Codeなどのエージェントを利用する。新規映像素材の生成にはエージェントの生成ツールまたは接続したプロバイダーを使用する。

## 実行条件

- READMEは商品画像とCodexによるモーショングラフィックス広告制作を案内している。OSや必要バージョンの詳細は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. エージェントに tencent/admuse の導入を依頼するか、README記載の `npx skills add tencent/admuse` を実行する。
2. 商品写真を添付する。
3. 作りたい広告を指示する。参考広告を使う場合は、維持する構図や変更する商品を指定する。

## 変更履歴

- 2026-12-20: 初回登録
