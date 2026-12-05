---
name: "ScriptFlow"
genre: "other"
url: "https://github.com/taruma/ScriptFlow"
repo: "taruma/ScriptFlow"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-11-19"
updated: "2026-11-23"
forks: 2
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2352
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/tarumainfo/status/2124749146372587924"]
fetched_at: "2026-11-24T06:31:01.818380+00:00"
---

# ScriptFlow

> 出典の確認日時: 2026-11-24 06:30 UTC ～ 2026-11-24 06:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Auteur Scriptのプレーンテキスト脚本を編集・可視化・監査・書き出しできる。READMEでは、ライブ編集とソース編集、シーンの読み取り専用グラフ表示、決定的なScript Supervisor診断、ローカルの脚本ライブラリと版履歴、JSON IRの操作を説明している。任意のブラウザ内AIアシスタントも備え、BYOK方式でGeminiモデルを利用する。

## 目的・背景

- READMEによると、単一の正規プレーンテキストバッファを真実のソースとして扱い、編集画面・グラフ・診断・エクスポート・JSON IRを同期的に導出する設計。Auteur Scriptはプラットフォームやモデルに依存しない脚本記法として説明されている。

## 依存関係

- READMEに記載の主な技術はTypeScript、React、React Flow（`@xyflow/react`）、Zod。任意のAIアシスタントは`@google/genai`とGeminiを利用する。

## 実行条件

- デスクトップ向け編集・グラフ表示は幅640px以上を前提とし、幅640px未満では読み取り専用リーダーモードに切り替わるとREADMEにある。AIアシスタントは任意機能で、BYOKのAPIキーをブラウザのlocalStorageまたはsessionStorageに保存できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、プロジェクト内の`docs/AI_ASSISTANT_WALKTHROUGH.md`にAIアシスタントの操作案内、`docs/GRAMMAR_CONTRACT.md`にAuteur Script文法仕様、`docs/GRAPH_VIEW.md`にグラフ表示の説明があると案内している。実行・インストール手順の詳細は提示されたREADME抜粋から確認できない。

## 変更履歴

- 2026-12-05: 初回登録
