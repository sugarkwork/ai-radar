---
name: "ASu-skills"
genre: "coding-agent"
url: "https://github.com/Hisn00w/ASu-skills"
repo: "Hisn00w/ASu-skills"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・対応環境・実行条件に基づく紹介です。各Skillの実用性や再現性は独立検証していません。"
stars: 7262
forks: 367
open_issues: 8
size_kb: 17526
language: "HTML"
created: "2026-08-12"
updated: "2026-12-30"
archived: false
commits_30d: 9
commits_90d: 36
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138236307578957960"]
fetched_at: "2026-12-31T19:11:46.500819+00:00"
---

# ASu-skills

## 出来ること

- 中文求職工作流プラグインとして、開源贡献、AIコーディング対話の証拠整理、プロジェクト学習、履歴書の改善・制作、求人との照合、応募フォーム入力、面接準備、校招進捗管理を行う九つの独立した入口を提供するとREADMEに記載されています。

## 目的・背景

- 求職活動の各段階で、実際の経験や証拠に基づく整理・準備を支援するためのSkill群です。READMEでは、たとえば未マージのPRは「提出済み」または「協業中」と表現し、GitHub上でマージ済みと確認できた場合に限って、より強い成果表現を使う方針を説明しています。

## 依存関係

- npm CLIでインストールする場合、Node.js 22.19.0以上の22.x系、または24.0.0以上が必要とREADMEに記載されています。プラットフォーム別の追加依存関係は、確認したREADME本文には明記されていません。

## 実行条件

- READMEにはCodex、Claude Code、DeepSeek Harness Desktop、TraeWork、Qoderへの対応と、Cursor、OpenCode、WorkBuddy向けの軽量ブリッジが記載されています。インストール後はプラットフォームの入口からSkillを選んで使用します。応募フォーム入力の`/job-apply`は、ログイン済みブラウザーへの接続を前提とする説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsの必要バージョンを用意し、README記載のコマンド `npx github:Hisn00w/ASu-skills install --codex` を実行してCodex向けにインストールします。READMEには、Claude Codeでは `/plugin marketplace add Hisn00w/ASu-skills` に続けて `/plugin install asu-skills@asu` を実行する手順も記載されています。

## 変更履歴

- 2026-12-31: 初回登録
