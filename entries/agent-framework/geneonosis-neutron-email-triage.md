---
name: "Neutron Email Triage"
genre: "agent-framework"
url: "https://github.com/Geneonosis/neutron-email-triage"
repo: "Geneonosis/neutron-email-triage"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-10-17"
updated: "2026-10-29"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 271
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135005221445091352"]
fetched_at: "2026-12-21T16:40:44.812859+00:00"
---

# Neutron Email Triage

## 出来ること

- READMEによると、Proton Mail Bridge経由でメールを分類する非公式のReact + TypeScript + Electronアプリで、CLIも提供します。CLIは既定でdry-runの分類を行い、履歴・設定・ヘルスチェックを表示できます。READMEは、分類や移動の実機での効果を独立に証明するものではありません。

## 目的・背景

- READMEは、受信箱のメールをJevで分類する用途として説明しています。Proton AGおよびTypeSafe AIとは提携・承認関係にない独立プロジェクトです。

## 依存関係

- README記載の構成はReact、TypeScript、Electron、Viteです。Bridge接続には同じPC上で稼働するProton Mail Bridgeが必要で、分類にはTypeSafe AIのAPIキーが必要です。ソースCLIはNode.js 20以上とnpmを使います。

## 実行条件

- READMEではWindows x64のスタンドアロンGUIをサポート対象としています。macOS/LinuxのGUIは未対応で、ソースCLIも公式サポート対象外です。CLI利用時はソースを取得し、プロジェクトディレクトリで `npm ci` を実行して環境変数を設定します。Bridge利用には対応するProtonプランが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセットアップ手順: 1) Proton Mail Bridgeをインストールしてサインインし、対象アカウントのIMAPホスト名・ポート・ユーザー名・Bridge生成パスワードを確認してBridgeを起動する。2) TypeSafe AIでAPIキーを作成する。3) アプリ起動前に `PROTON_MAIL_BRIDGE_USERNAME`、`PROTON_MAIL_BRIDGE_PASSWORD`、分類用の `TYPESAFE_AI_API_KEY` を環境変数に設定する。ホスト名とポートは任意で、既定値は `127.0.0.1` と `1143`。Windowsのインストーラー版ではユーザー環境変数を設定する。ソースCLIはNode.js 20以上を用意し、プロジェクトディレクトリで `npm ci` 後に設定する。分類は既定でdry-run。実行モードには `--execute --trash-threshold <0.9..1.0>` があり、GUIでのゴミ箱・アーカイブ操作はメッセージごとに確認する。

## 変更履歴

- 2026-12-22: 初回登録
