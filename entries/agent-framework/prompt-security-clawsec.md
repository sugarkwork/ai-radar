---
name: "ClawSec"
genre: "agent-framework"
url: "https://github.com/prompt-security/clawsec"
repo: "prompt-security/clawsec"
license: "AGPL-3.0"
stars: 1149
language: "JavaScript"
created: "2026-02-05"
updated: "2026-12-27"
forks: 113
open_issues: 36
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 23
size_kb: 25382
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明と手順に基づく登録。機能の実機動作や有効性は独立検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137035770028236807"]
fetched_at: "2026-12-27T17:05:12.784922+00:00"
---

# ClawSec

## 出来ること

- READMEによると、OpenClaw、NanoClaw、Hermes、Picoclaw向けのセキュリティスキルと署名済みアドバイザリ情報を提供する。フィードとチェックサムマニフェストの検証、インストール済みスキルとのリスク照合、リスク一致時のインストール停止と明示的な再確認、重要ファイルや設定の整合性・ドリフト確認、監査・レポート用パッケージを案内している。すべての保護機能が各プラットフォームで同じ範囲を持つわけではなく、READMEは機能マトリクスを参照している。

## 目的・背景

- AIエージェント環境におけるスキルの検証、設定ドリフト検出、環境監査、リスクのあるインストールの承認制御を目的とする。READMEでは、削除やインストール上書きのような破壊的操作は承認制御の対象としている。

## 依存関係

- OpenClawスイートの手順では`npx`と`node`を使用する。READMEにはPOSIXの`.sh`ワークフローはWindowsではWSLまたはGit Bashが必要との記載がある。各スキルの全依存関係はREADMEだけでは確認できない。

## 実行条件

- READMEに記載されたOpenClaw向け手順は、`npx skills add prompt-security/clawsec --skill clawsec-suite -a openclaw --global -y`でスイートを追加し、インストール先の`scripts/setup_advisory_hook.mjs`を`node`で実行してアドバイザリフックを設定する。設定前にスクリプトが事前確認を表示し、成功後はOpenClawゲートウェイを再起動して`/new`を一度実行するよう案内している。これはREADME記載手順であり、実行確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OpenClawではREADME記載の追加コマンドを実行し、表示されるフックの事前確認をレビューしてから設定スクリプトを実行する。任意の保護パッケージは別途公開カタログから検出する構成。Hermes、NanoClaw、PicoclawではREADMEに記載された各プラットフォーム用のエントリースキルを確認する。

## 変更履歴

- 2026-12-27: 初回登録
