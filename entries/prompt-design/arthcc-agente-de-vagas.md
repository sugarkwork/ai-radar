---
name: "Agente de vagas"
genre: "prompt-design"
url: "https://github.com/arthcc/agente-de-vagas"
flags: ["unverified"]
risk_notes: "作者によればLinkedInは自動化を制限しており、1回15件の応募制限でもアカウント制限のリスクは残る。実際の応募成功率や面接獲得実績はREADMEから確認できない。"
repo: "arthcc/agente-de-vagas"
stars: 78
forks: 6
open_issues: 0
size_kb: 11
language: "unknown"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/yttySs/status/2135555464293486987"]
fetched_at: "2026-12-25T01:31:23.696603+00:00"
---

# Agente de vagas

## 出来ること

- 履歴書に合う求人の検索・応募と、終了時のレポート作成を支援する。情報不足の応募は保留し、テストや動画は利用者が対応すると作者は説明している。

## 目的・背景

- ポルトガル語のプロンプトを使い、求人応募の作業を支援する独立プロジェクト。Meta、Anthropic、LinkedIn、求人プラットフォームとの提携はない。

## 依存関係

- MuseではChrome拡張とPROMPT.md、Claudeでは配布ZIPとClaude in Chrome、Claude Code等ではSKILL.mdを読めるエージェントを使用する。

## 実行条件

- ブラウザー操作が可能なAIが必要。既存のChromeを使う場合、ログイン済みの全サービスにアクセスできるとREADMEは注意している。求人専用のChromeプロファイルを推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claudeではagente-de-vagas.zipをSkillsに追加して有効化し、Claude in Chromeを接続する。履歴書を添付して「rodar vagas」と入力する。MuseではPROMPT.mdを貼り付け、履歴書PDFを添付し、Calibragemで最初の5件を承認する。

## 変更履歴

- 2026-12-25: 初回登録
