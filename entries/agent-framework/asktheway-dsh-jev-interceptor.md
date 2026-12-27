---
name: "dsh-jev-interceptor"
genre: "agent-framework"
url: "https://github.com/AskTheWay/dsh-jev-interceptor"
repo: "AskTheWay/dsh-jev-interceptor"
license: "MIT"
stars: 22
language: "TypeScript"
created: "2026-09-22"
updated: "2026-12-23"
forks: 4
open_issues: 2
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 38
size_kb: 3417
archived: false
flags: ["unverified"]
risk_notes: "レイテンシ、費用、判定精度、運用実績に関する数値はREADME上の作者またはTypeSafeの報告で、独立検証は確認できていません。提供されたREADME本文は途中で切れているため、末尾部分の仕様は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131743515868610744"]
fetched_at: "2026-12-27T09:19:02.956593+00:00"
---

# dsh-jev-interceptor

## 出来ること

- READMEによると、DeepSeek Harness（dsh）向けプラグインとして、ツール実行前にJevでリスク、不可逆性、タスク適合性、プロンプトインジェクション疑いを判定します。READMEは、shadow modeでは判定を記録し、enforce modeでは高リスクを拒否、中程度のリスクを人に確認し、許可済みの可逆操作では確認を省くと説明しています。また、セッション参照時にメッセージの価値を採点して、古い順に削除する代わりに価値の低いものから削る機能を説明しています。これらの機能・効果はREADME記載であり、独立検証済みではありません。

## 目的・背景

- READMEは、dshの既定のツール実行前処理には呼び出しごとのリスク分類がなく、セッション参照の容量超過時には古いメッセージから削除されると説明しています。作者は、生成AIへの都度問い合わせやFIFO削除の課題に対し、Jevを判定点に組み込む目的を述べています。

## 依存関係

- READMEの記載ではNode.js 20.3以上が必要です。dshプラグインとして導入し、Jev接続先のproviderはtypesafe、openrouter、local、customを選べます。接続に必要な認証情報などの詳細は、提供されたREADME本文の範囲では確認できません。

## 実行条件

- READMEに示された導入コマンドは `dsh plugin --profile <name> add dsh-jev-interceptor` です。profileの `cordis.patch.yml` でプラグインを有効化し、初期modeをshadowに設定する例があります。READMEはshadow modeでは記録のみで強制動作せず、確認後にenforceへ切り替える流れを案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `dsh plugin --profile <name> add dsh-jev-interceptor` で導入します。
2. profileの `cordis.patch.yml` に `enabled: true`、`mode: shadow`、`provider: typesafe` を設定します。
3. `/jev-test` で接続を確認し、通常利用しながら `/jev-stats` や `/jev-log` で判定を確認します。
4. 運用結果を確認したうえで `/jev-mode enforce` に切り替えます。

## 変更履歴

- 2026-12-27: 初回登録
