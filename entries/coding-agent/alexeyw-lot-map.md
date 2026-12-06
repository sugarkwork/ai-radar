---
name: "lot-map"
genre: "coding-agent"
url: "https://github.com/alexeyw/lot-map"
repo: "alexeyw/lot-map"
license: "MIT"
stars: 1256
language: "TypeScript"
created: "2026-11-09"
updated: "2026-12-05"
forks: 137
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 40549
archived: false
flags: ["unverified"]
risk_notes: "実機での動作や再現性は独立確認していない。READMEによるとmacOS上のClaude Code 2.1.321で構築・テストされ、WindowsとLinuxは利用者から動作報告がある。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/awe0_io/status/2120789038450036797"]
fetched_at: "2026-12-06T00:23:00.517262+00:00"
---

# lot-map

## 出来ること

- READMEによると、Claude Codeのツール呼び出し、モデル処理、フック、スキルなどを、チャット横のリアルタイム地図として表示するプラグイン。ファイル、シェル、ネットワーク、ブラウザー、エージェント等の操作が対応するステーションに表示され、エラーや拒否は赤く示される。READMEはローカルで動作し、情報を外部送信しないと説明している。

## 目的・背景

- READMEは、コマンド一覧を追う代わりに、作業の経路や各ステーションの利用状況を視覚的に把握する目的を説明している。地図と表示内容の説明には、実作業ではなくプラグイン自身の描画コードで再生した架空のセッションが使われている。

## 依存関係

- Claude Codeのプラグインとして導入する。追加の依存関係は、添付READMEで確認できる範囲には記載がない。

## 実行条件

- READMEによると、macOS上のClaude Code 2.1.321で構築・テスト。WindowsとLinuxは利用者から動作報告があるとの記載。ターミナルでは幅144列以上で地図を表示し、それ未満の場合は`/lot-map`を入力する。TeamまたはEnterpriseログインではclassic.PreToolUseフックがスキップされる通知が出ることがあり、`guardedHooks`を無効にする回避策が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeのターミナルで`/plugin install lot-map --marketplace alexeyw/lot-map`を実行し、マーケットプレイス追加に`y`で応答してスコープを選ぶ。シェルからは`claude plugin install lot-map --marketplace alexeyw/lot-map`を実行する。マーケットプレイスでプラグインが見つからない場合は、`claude plugin marketplace add alexeyw/lot-map`の後に`claude plugin install lot-map@lot-map`を実行する。

## 変更履歴

- 2026-12-06: 初回登録
