---
name: "Antigravity 社区中文本地化工具"
genre: "other"
url: "https://github.com/yiheng8023/antigravity-chinese"
repo: "yiheng8023/antigravity-chinese"
license: "MIT"
stars: 360
language: "JavaScript"
created: "2026-08-15"
updated: "2026-12-18"
forks: 21
open_issues: 2
commits_30d: 80
commit_cadence: "daily"
commits_90d: 100
size_kb: 1829
archived: false
flags: ["unverified"]
risk_notes: "READMEの現行記載では、Antigravity AppはWindows x64 2.42.0、VS Code拡張はWindows 1.14.0などに検証範囲が限られ、独立IDEには未適応とされています。macOSでは一時署名がアプリ内更新の検証に影響する可能性があり、READMEは公式DMGからの再インストールを案内しています。ほかのOS・版での適合性や実用性は記載された検証範囲を超えて確認できません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/tetumemo/status/2121892049985425851"]
fetched_at: "2026-12-18T09:17:58.836103+00:00"
---

# Antigravity 社区中文本地化工具

## 出来ること

- READMEによると、このコミュニティプロジェクトはAntigravity AppとVS Code拡張にローカル中文パッチを適用し、バックアップと復元を行います。任意で中文の交互ルールと診断スキルを含むコミュニティプラグインも導入できます。デスクトップ版ではASAR内の界面スクリプト、VS Code拡張では清单・入口やWebview用スクリプトを変更すると説明されています。README記載の対応範囲では、独立IDEなどへの適応は宣言されていません。

## 目的・背景

- Antigravityの画面やメニューを中文化するコミュニティ製ツールです。READMEは、画面の文脈に応じて人手で訳語を校正し、ファイル名・デバイス名・プラグイン名・パラメーター値・会話本文などは原文を保つと説明しています。Google公式機能ではなく、クライアントのローカルファイルを変更する方式です。

## 依存関係

- Node.js 18以上とnpmまたはnpxが必要です。初回の開発依存関係またはASARツールの導入にはネットワーク接続が必要な場合があります。

## 実行条件

- 関連クライアントを正常終了し、作業を保存してから実行します。READMEが示す現行対象はAntigravity App 2.42.0、VS Code拡張1.14.0です。検証表ではWindows x64のApp 2.42.0とWindowsの拡張1.14.0のインストール・再インストール・復元などを記載し、Linux x64 App 2.33.0や拡張1.13.0は別の保守記録を参照しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してそのディレクトリで `npm install`、続けて `node cli.js install` を実行します。インストーラーはデスクトップアプリとVS Code拡張を検出して処理します。Windowsでは `install.bat`、macOS/Linuxでは `bash install.sh` も使え、これらのスクリプトは任意のコミュニティ中文プラグインも導入します。インストール前に作業を保存してクライアントを終了してください。インストール後は対象画面で確認し、公式アップデート後は再度適合性を確認してください。

## 変更履歴

- 2026-12-18: 初回登録
