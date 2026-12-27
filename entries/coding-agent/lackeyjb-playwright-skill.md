---
name: "Playwright Skill"
genre: "coding-agent"
url: "https://github.com/lackeyjb/playwright-skill"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はテストの実行ログも自動保存すると述べるが、READMEが明記するのはコンソール出力とスクリーンショットの返却であり、実行ログの自動保存は確認できない。 投稿にある実行ログの自動保存はREADMEで確認できない。スクリーンショットはヘルパー利用時にOSの一時ディレクトリへ保存され、保存先はPW_ARTIFACT_DIRで指定可能とREADMEにある。"
repo: "lackeyjb/playwright-skill"
stars: 3384
forks: 267
open_issues: 12
size_kb: 49
language: "JavaScript"
created: "2025-10-19"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124718331751985193"]
fetched_at: "2026-12-27T07:48:00.662553+00:00"
---

# Playwright Skill

## 出来ること

- コーディングエージェントが依頼に応じてPlaywrightのコードを作成・実行する。READMEはページ検査、フォーム操作、レスポンシブ表示確認、スクリーンショット取得などを利用例に挙げている。ブラウザーは既定で可視表示（headless: false）。

## 目的・背景

- READMEは、単純なページ操作から複数ステップのフローまで、依頼ごとのPlaywrightプログラムを作成するAgent Skillと説明している。スクリプトを保存して再実行する場合や、ループ、アサーション、複数コンテキスト、ネットワーク介入などを使う場合を用途として挙げる。

## 依存関係

- README記載の依存関係はNode.js、Playwright、Chromium。PlaywrightとChromiumはスキルディレクトリでnpm run setupを実行して導入する手順が記載されている。

## 実行条件

- READMEでは、対応するAgent Skillsクライアントにスキルを導入して利用する。例としてClaude Code、Cursor、GitHub Copilot、Codex、Gemini CLI、OpenCodeを挙げている。実行にはNode.jsとPlaywright、Chromiumが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README推奨の導入例は `npx skills add lackeyjb/playwright-skill --skill playwright-skill --global --yes`。導入後、インストール先のスキルディレクトリで `npm run setup` を実行し、エージェントにテストまたはブラウザー自動化の依頼をする。

## 変更履歴

- 2026-12-27: 初回登録
