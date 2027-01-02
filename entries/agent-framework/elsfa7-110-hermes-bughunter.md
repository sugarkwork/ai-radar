---
name: "Hermes-BugHunter"
genre: "agent-framework"
url: "https://github.com/Elsfa7-110/Hermes-BugHunter"
repo: "Elsfa7-110/Hermes-BugHunter"
flags: ["unverified"]
risk_notes: "記載された機能や互換性はREADME上の説明で、独立した実機検証は確認していません。"
stars: 11
forks: 1
open_issues: 0
size_kb: 2406
language: "Python"
created: "2026-11-26"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 63
commit_cadence: "weekly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130150500964139141"]
fetched_at: "2027-01-02T07:56:54.123829+00:00"
---

# Hermes-BugHunter

## 出来ること

- Hermes Agent向けに、バグバウンティ調査、Webアプリのセキュリティテスト、外部攻撃面の評価、検証、報告を支援する98個のAgent Skillsを提供します。READMEでは、スコープ整理、偵察、脆弱性クラス別の調査、結果の検証、証拠の記録と報告、作業管理を挙げています。

## 目的・背景

- Hermes Agentで利用できるセキュリティ調査ワークフローをスキルとしてまとめたリポジトリです。READMEは、対象範囲とルールを確認し、許可されたシステムだけで利用するよう求めています。

## 依存関係

- スキルの導入にはHermes Agent、git、Python 3が必要です。スキル自体はPython標準ライブラリのみを使い、pipでのインストールは不要とREADMEに記載されています。任意のCLIとエンジンには別途インストール手順があります。

## 実行条件

- READMEに記載された導入コマンドはbashを使います。導入後に新しいHermesセッションを開始してスキルインデックスを再構築します。共有プロファイルで名前が衝突するスキルは短縮スラッシュコマンドとして登録されない場合がありますが、パス形式で読み込めると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone https://github.com/Elsfa7-110/Hermes-BugHunter.git`、`cd Hermes-BugHunter`、`bash scripts/install.sh` の順です。導入後に新しいHermesセッションを開始し、`/skills` で一覧を確認できます。対象の範囲と利用許可を先に確認してください。

## 変更履歴

- 2027-01-02: 初回登録
