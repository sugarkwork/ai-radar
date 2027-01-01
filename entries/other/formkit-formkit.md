---
name: "FormKit"
genre: "other"
url: "https://github.com/formkit/formkit"
repo: "formkit/formkit"
stars: 4799
forks: 215
open_issues: 25
size_kb: 9611
language: "TypeScript"
created: "2021-06-02"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 59
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2137633432729751688"]
fetched_at: "2027-01-01T22:33:18.786591+00:00"
---

# FormKit

## 出来ること

- フォーム入力、検証、送信処理、フォームデータの構造化をReactおよびVueのコンポーネントで扱える。JSON schemaからフォームを生成でき、条件付き表示、ループ、式、動的データを利用できるとREADMEに記載されている。組み込み検証ルールは30以上、i18nは30以上の言語を含むとREADMEが説明している。

## 目的・背景

- フォームの状態とデータ構造をコンポーネントのツリーに沿って扱い、フォーム実装の定型コードを減らすことを目的とする。READMEでは、FormKit Nodeがコンポーネント間のデータを自動的に構造化すると説明されている。

## 依存関係

- 公式READMEに記載されたフレームワーク連携はReact 18/19およびVue 3。各連携は共通のFormKit coreを利用する構成として説明されている。その他の依存関係はREADMEに記載がない。

## 実行条件

- React 18/19またはVue 3向けのバインディングがREADMEに記載されている。詳細なOS要件、Node.js等の実行環境バージョン、導入に必要な条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に従い、`<FormKit type="form" onSubmit={handleSubmit}>`の中に`<FormKit type="text" name="email" label="Email" validation="required|email" />`などの入力を置く。READMEは、この例でラベル、検証、エラーメッセージ、ローディング状態、送信処理を扱えると説明している。

## 変更履歴

- 2027-01-01: 初回登録
