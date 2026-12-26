---
name: "Leva"
genre: "other"
url: "https://github.com/pmndrs/leva"
repo: "pmndrs/leva"
license: "MIT"
stars: 6286
language: "TypeScript"
created: "2020-11-07"
updated: "2025-11-09"
forks: 238
open_issues: 129
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10723
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/naka_1717/status/2132407750667702420"]
fetched_at: "2026-12-26T21:14:44.023182+00:00"
---

# Leva

## 出来ること

- Reactアプリにカスタマイズ可能なGUIコントロールを追加できます。READMEは12種類以上の入力、入力型の自動認識、プラグイン作成、キーボード操作への対応を機能として挙げています。

## 目的・背景

- アプリ内の値をGUIから操作するためのライブラリです。READMEには「A GUI you are going to lava.」とあり、カスタマイズ性と初期状態の見た目を特徴として説明しています。

## 依存関係

- READMEの導入例はnpmを使い、`leva`をインストールします。その他の依存関係は添付READMEでは確認できません。

## 実行条件

- READMEの利用例はReactコンポーネント内で`useControls`を呼び出します。React 18では`createRoot`に関するコンソールエラーが出る場合があり、READMEは無視するか案内された方法で対処できると記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm i leva`で導入し、Reactコンポーネントから`useControls`をimportして値の定義と取得を行います。READMEの例では`useControls({ name: 'World', aNumber: 0 })`で定義した値を画面に表示しています。

## 変更履歴

- 2026-12-26: 初回登録
