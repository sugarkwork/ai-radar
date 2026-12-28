---
name: "LLM Wiki Agent"
genre: "rag"
url: "https://github.com/SamurAIGPT/llm-wiki-agent"
repo: "SamurAIGPT/llm-wiki-agent"
license: "MIT"
stars: 3815
language: "Python"
created: "2023-04-21"
updated: "2026-12-28"
forks: 440
open_issues: 3
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 16
size_kb: 482
archived: false
flags: ["unverified"]
risk_notes: "機能・対応形式・利用条件は公式READMEの記載に基づく。独立した動作確認は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RoundtableSpace/status/2130554286132404559"]
fetched_at: "2026-12-28T23:19:41.226150+00:00"
---

# LLM Wiki Agent

## 出来ること

- READMEによると、ソース文書を取り込んで、ソース別ページ、人物・組織・概念のページ、全体のoverview、操作ログ、相互リンク、知識グラフを維持するcoding agent skill。取り込み時の矛盾フラグ、孤立ページやリンク切れ等を調べるlint、質問への回答をWikiページとして保存する機能も説明されている。対応形式としてMarkdown、PDF、DOCX、PPTX、XLSX、HTML、TXT、CSV、JSON、XML、RST、EPUBなどを挙げ、Markdown以外は取り込み時にmarkitdownで変換するとしている。

## 目的・背景

- 収集した資料を都度検索する代わりに、取り込みごとに構造化Wikiを蓄積し、資料間の参照や統合を行う用途としてREADMEが紹介している。

## 依存関係

- READMEでは、Claude Code、Codex、Gemini CLI、または設定ファイルを読むagentが必要とされる。Markdown以外の資料変換にはmarkitdownを使うと記載。個別の依存パッケージ一覧は提供されたREADME本文では確認できない。

## 実行条件

- README記載の手順は、リポジトリをcloneしてagentで開き、自然言語または例示されたコマンドで資料を取り込む。READMEはAPIキーやPythonのセットアップは不要としている。各agent固有の環境要件は本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`git clone https://github.com/SamurAIGPT/llm-wiki-agent.git` で取得してディレクトリをagentで開く。`ingest report.pdf` のように資料を指定して取り込み、`query: what are the main themes?`、`lint`、`build graph` などで質問・検査・グラフ生成を依頼する。

## 変更履歴

- 2026-12-28: 初回登録
