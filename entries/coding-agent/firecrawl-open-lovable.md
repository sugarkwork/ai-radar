---
name: "Open Lovable"
genre: "coding-agent"
url: "https://github.com/firecrawl/open-lovable"
repo: "firecrawl/open-lovable"
license: "MIT"
stars: 29083
language: "TypeScript"
created: "2025-08-08"
updated: "2026-10-09"
forks: 5531
open_issues: 152
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 718
archived: false
flags: ["unverified"]
risk_notes: "投稿者の「任意のWebサイトを再構築できる」という説明は、READMEで範囲・精度を確認できない。実用性や再現性は未確認。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/thegreatest_sv/status/2122038423082963328"]
fetched_at: "2026-12-19T18:10:02.050410+00:00"
---

# Open Lovable

## 出来ること

- READMEは「AIと対話してReactアプリを作る」例示アプリと説明している。投稿者はWebサイトのURLを貼ってReactアプリとして再構築できると述べているが、この機能の範囲や結果はREADMEから確認できない。

## 目的・背景

- Firecrawlチームによる例示アプリ。READMEは完全なクラウドソリューションとしてLovable.devを案内している。

## 依存関係

- pnpm、npm、yarnのいずれかで依存パッケージをインストールする。必須のFirecrawl APIキーと、Gemini、Anthropic、OpenAI、GroqのいずれかのLLMプロバイダー用キーを設定する。サンドボックスは既定でVercel、またはE2Bを選択する。高速編集用のMorph APIキーは任意。

## 実行条件

- README記載の手順では、Firecrawl APIキー、LLMプロバイダーのAPIキー、サンドボックスの認証情報が必要。VercelはOIDCトークンまたはチームID・プロジェクトID・アクセストークン、E2BはAPIキーを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/firecrawl/open-lovable.git`、`cd open-lovable`、`pnpm install`（または`npm install` / `yarn install`）。`.env.local`に必須の`FIRECRAWL_API_KEY`とLLMプロバイダーのキーを設定し、サンドボックスとしてVercelまたはE2Bを構成する。続けて`pnpm dev`（または`npm run dev` / `yarn dev`）を実行する。

## 変更履歴

- 2026-12-19: 初回登録
