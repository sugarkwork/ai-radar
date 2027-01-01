---
name: "pi-signoff"
genre: "coding-agent"
url: "https://github.com/TomLiTao/pi-signoff"
flags: ["unverified"]
risk_notes: "作者の説明では、Pi 1.6.0とOpenAI Codex providerを使ったLinuxワークステーション1台で開発・テストされています。他の環境での動作やセキュリティは独立確認されていません。READMEは「read the code before relying on it」と注意しています。"
repo: "TomLiTao/pi-signoff"
stars: 2
forks: 0
open_issues: 0
size_kb: 473
language: "TypeScript"
created: "2026-11-24"
updated: "2026-11-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2126209433537593848"]
fetched_at: "2027-01-01T22:20:27.059164+00:00"
---

# pi-signoff

## 出来ること

- Pi coding agentに計画承認ゲートを加えます。workflow modeでは読み取り専用の調査後、必要な権限を列挙した計画を提示し、承認・修正・却下を選んでから実行します。計画にない権限要求は既定で拒否され、レビュー待ちになります。各ツール呼び出しをBubblewrap sandbox内で実行し、Git checkpoint、取り消し、権限判断の監査ログなども備えるとREADMEは説明しています。

## 目的・背景

- 作業開始前に必要な権限をまとめて確認し、承認済み作業中の追加プロンプトを減らすPi向けのワークフロー・保護レイヤーです。READMEでは個人用設定として公開されており、作者は依存先の組織・製品との提携を否定しています。

## 依存関係

- READMEが対象としているのはPi coding agent（`@earendil-works/pi-coding-agent`）です。ツール呼び出しのsandboxにBubblewrapを使用します。READMEに完全な依存パッケージ一覧はありません。

## 実行条件

- 作者の記載では、Pi 1.6.0とOpenAI Codex providerを使うLinuxワークステーション1台で開発・テストされています。ほかのOS、provider、構成での実行条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのInstall節に従って導入します。workflow modeは`pi-signoff --workflow`、Pi内の`/mode workflow`、または`Ctrl+Alt+Y`で選択できます。workflow modeでは読み取り専用の調査を行い、`pi_safe_plan`で手順と必要権限を提出してレビューを受け、承認後に実行します。READMEに記載された範囲の手順です。

## 変更履歴

- 2027-01-01: 初回登録
