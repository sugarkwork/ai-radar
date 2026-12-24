---
name: "Usage Harbor"
genre: "coding-agent"
url: "https://github.com/Arittra-Bag/UsageHarbor"
repo: "Arittra-Bag/UsageHarbor"
license: "MIT"
stars: 4
language: "JavaScript"
created: "2026-11-29"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17386
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「35のソース」、既存ファイルを上書きしないこと、復帰コマンドの提示、未署名インストーラーおよびmacOSでの初回許可手順は、添付READMEの確認範囲では確認できません。READMEは45のAIコーディングツールのログを読むと記載していますが、35ソースという内訳は示していません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135745879793619173"]
fetched_at: "2026-12-24T04:14:36.796430+00:00"
---

# Usage Harbor

## 出来ること

- Claude Code、Codex、Copilot CLIなどのプラン制限をアカウント別に表示し、制限のリセット時刻や現在の消費ペースで上限に達する見込みを確認できます。Claude Code、Codex、Gemini CLIの最新セッションを別アカウントのフォルダへコピーして続行する機能、通知、利用費の内訳、Resource Plannerによる実行コスト見積もりもREADMEに記載されています。Resource Plannerは利用者の履歴と公開API価格を使って推定し、モデル呼び出しやトークン消費を行わないと説明されています。

## 目的・背景

- 複数のAIコーディングツールやアカウントの利用状況、費用、プラン残量をまとめて確認するためのデスクトップアプリです。READMEによると、利用ログを読み取り、ログインファイルは開きません。

## 依存関係

- 添付READMEにはアプリの依存関係の一覧や必要なランタイムの記載がありません。

## 実行条件

- READMEが対象OSとして挙げるのはmacOS、Windows、Linuxです。macOSとWindowsではウィンドウを閉じてもメニューバーまたはトレイで動作し、Linuxではウィンドウを閉じると終了すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesまたはREADME記載のダウンロードページからインストーラーを選ぶ方法があります。READMEには、macOS・Ubuntu・Debian向けの `curl -fsSL https://usage-harbor.vercel.app/install.sh | sh` と、Windows PowerShell向けの `irm https://usage-harbor.vercel.app/install.ps1 | iex` も記載されています。インストールスクリプトはGitHubの最新リリースをダウンロードし、リリースの `SHA256SUMS.txt` と照合すると説明されています。

## 変更履歴

- 2026-12-24: 初回登録
