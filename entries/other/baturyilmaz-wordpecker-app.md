---
name: "WordPecker App"
genre: "other"
url: "https://github.com/baturyilmaz/wordpecker-app"
repo: "baturyilmaz/wordpecker-app"
license: "MIT"
stars: 2294
language: "TypeScript"
created: "2025-01-20"
updated: "2025-08-08"
forks: 235
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4504
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119944877815300407"]
fetched_at: "2026-11-26T09:22:23.614427+00:00"
---

# WordPecker App

> 出典の確認日時: 2026-11-26 09:21 UTC ～ 2026-11-26 09:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 自分で集めた語彙リストを使い、選択式や穴埋めなど5種類の問題、クイズ、語彙を含む読解文の生成に取り組める。テーマと難易度を指定して新しい語彙を提案させたり、画像の説明から文脈に合う語彙を提案させたりする機能もREADMEに記載されている。単語の例文・翻訳・用法メモの生成や、LLM音声エージェントとの会話練習にも対応すると作者は説明している。

## 目的・背景

- 日常で見つけた単語をリストにして後から学習する方法に、テーマからの語彙発見や画像を使った学習を加え、語彙を文脈とともに学べるようにすることを目的としている。

## 依存関係

- READMEはDocker利用を推奨し、MongoDBのセットアップ手順も案内している。音声会話ではOpenAIの音声エージェントを使うと記載。その他の依存関係や各機能で必要となる外部サービスの詳細は、確認できたREADMEの記載範囲では特定できない。

## 実行条件

- READMEにはDockerを使うクイックスタート、MongoDBのみをDockerで動かす方法、ローカル開発のインストール手順への案内がある。必要な環境変数やAPIキーなど、起動に必要な詳細条件は確認できた記載範囲では特定できない。

対応言語: 作者は任意の言語を学習対象・説明言語として設定できると説明している。設定では母語（base）と学習対象言語を指定する。（出典: https://github.com/baturyilmaz/wordpecker-app）
日本語対応: 作者の説明では、日本語を学習対象言語に設定できる。説明言語との組み合わせ例としてトルコ語が挙げられている。対応範囲はREADME上の作者説明であり、個別機能や外部モデルごとの対応は確認できていない。（出典: https://github.com/baturyilmaz/wordpecker-app）

## 最短手順

- READMEのQuick Startから「Quick Start with Docker」を参照してDockerで起動する。ローカル開発の場合は「Installation」、MongoDBだけDockerで動かす場合は「Running Only MongoDB with Docker」の手順を参照する。

## 変更履歴

- 2026-12-05: 初回登録
