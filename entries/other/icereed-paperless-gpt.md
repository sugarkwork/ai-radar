---
name: "paperless-gpt"
genre: "other"
url: "https://github.com/icereed/paperless-gpt"
repo: "icereed/paperless-gpt"
license: "MIT"
stars: 2933
language: "Go"
created: "2024-09-23"
updated: "2026-12-26"
forks: 260
open_issues: 233
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 132035
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137520188119462234"]
fetched_at: "2027-01-02T00:26:20.207566+00:00"
---

# paperless-gpt

## 出来ること

- paperless-ngxと連携し、LLM等を使ったOCR、文書タイトル・タグ・作成日の提案、差出人やカスタムフィールドの生成、関連文書のリンク付け、検索可能なPDFの生成、複数文書の選択分析を行う機能がREADMEに記載されている。

## 目的・背景

- 文書の手動整理や、スキャン文書からの情報抽出を支援する目的で紹介されている。機能の効果に関する表現はプロジェクト作者による説明で、独立した実測結果ではない。

## 依存関係

- paperless-ngxとの連携を前提とする。READMEにはOCR手段としてOpenAIまたはOllama、Google Document AI、Azure Document Intelligence、Docling Serverが挙げられている。

## 実行条件

- READMEはセルフホストまたはマネージドホスティングに対応すると説明し、Docker Composeと手動セットアップの案内を掲載している。ここで提供されたREADME抜粋からは、必要なバージョンや詳細なシステム要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGetting StartedからセルフホストのPrerequisitesとInstallationを確認し、Docker Composeまたは手動セットアップを選ぶ。OCR providerや処理モードを選択し、必要に応じてワークフロー、プロンプト、文書処理設定を調整する。

## 変更履歴

- 2027-01-02: 初回登録
