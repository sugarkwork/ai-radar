---
name: "extract-design-system"
genre: "coding-agent"
url: "https://github.com/arvindrk/extract-design-system"
repo: "arvindrk/extract-design-system"
stars: 435
forks: 43
open_issues: 5
size_kb: 284
language: "TypeScript"
created: "2026-03-22"
updated: "2026-09-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RoundtableSpace/status/2125767746881486920"]
fetched_at: "2026-12-30T01:33:33.726044+00:00"
---

# extract-design-system

## 出来ること

- 公開Webページの色、文字組み、余白、角丸、影を分析し、スターター用のデザイントークンをJSONとCSSカスタムプロパティとして生成する。Claude、Cursor、Codex向けのエージェントスキルとCLIを備え、MCPサーバーも提供する。READMEによると、対象は単一ページで、完全なコンポーネントライブラリやピクセル単位での再現を目的としない。動的・保護されたサイトなどでは出力が不完全になる場合がある。

## 目的・背景

- 公開サイトの視覚的な要素を調べ、既存プロジェクト用の初期トークンを作るためのワークフロー。READMEは、抽出対象のWebサイトを信頼できない第三者入力として扱い、生成トークンを採用前に確認するよう求めている。

## 依存関係

- READMEはNode.js 20以上を要求している。Chromiumがなく抽出に失敗する場合は、PlaywrightのChromiumをインストールするよう案内している。

## 実行条件

- 取得可能な公開Webサイトが対象。抽出品質は対象サイトのDOMとCSSの公開状況に依存する。既存アプリのコード、スタイル、設定を変更する前に確認を求める設計と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境で `npx skills add arvindrk/extract-design-system` を実行し、対応するコーディングエージェントに公開サイトのURLを指定してデザインシステムの抽出を依頼する。READMEに記載された出力先は `.extract-design-system/raw.json`、`.extract-design-system/normalized.json`、`design-system/tokens.json`、`design-system/tokens.css`。生成結果を確認してから利用する。

## 変更履歴

- 2026-12-30: 初回登録
