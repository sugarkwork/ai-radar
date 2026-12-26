---
name: "LLM-for-Zotero"
genre: "rag"
url: "https://github.com/yilewang/llm-for-zotero"
repo: "yilewang/llm-for-zotero"
license: "AGPL-3.0"
flags: ["unverified"]
risk_notes: "投稿文にあるAgent Modeの「undo」は、確認したREADMEでは根拠を確認できないため未確認。READMEの機能説明は作者による記述で、独立した実機検証ではない。"
stars: 3819
forks: 234
open_issues: 231
size_kb: 429174
language: "TypeScript"
created: "2026-01-29"
updated: "2026-12-24"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132857389477142694"]
fetched_at: "2026-12-26T08:25:30.238346+00:00"
---

# LLM-for-Zotero

## 出来ること

- 公式READMEによると、ZoteroのPDFリーダー内で現在の論文、選択テキスト、図、スクリーンショット、追加ファイルについて質問・要約でき、回答の引用から元の箇所へ移動できる。回答や会話、研究ノートをZoteroのノートやローカルのMarkdownフォルダーへ保存できる。Agent Modeには、ライブラリ内の検索、タグ付け、メタデータ編集、取り込み、ノート編集、整理の機能が説明されている。

## 目的・背景

- Zoteroのライブラリ内で論文を読みながらLLMを利用するための研究エージェントシステムとしてREADMEで紹介されている。

## 依存関係

- READMEには、標準APIプロバイダー、ローカルのOpenAI互換モデル、WebChat、Codex App Server、Claude Codeをバックエンドとして使えるとある。個別の実行条件や依存パッケージの詳細は、確認したREADMEの範囲では特定できない。

## 実行条件

- READMEのQuick Startでは、Releasesページから.xpiを取得してZoteroのアドオンとしてインストールし、再起動後にPreferencesでプロバイダー、Base URL、キー、モデルを設定する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから最新の.xpiを取得する。2. ZoteroのTools → Add-ons → 歯車アイコン → Install Add-on From Fileから選択する。3. Zoteroを再起動する。4. Preferences → llm-for-zoteroでプロバイダーを選び、Base URL、キー、モデルを設定してTest Connectionを実行する。5. ZoteroでPDFを開き、右側ツールバーのLLM Assistantアイコンを選ぶ。

## 変更履歴

- 2026-12-26: 初回登録
