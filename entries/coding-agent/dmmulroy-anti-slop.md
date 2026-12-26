---
name: "anti-slop"
genre: "coding-agent"
url: "https://github.com/dmmulroy/anti-slop"
repo: "dmmulroy/anti-slop"
license: "MIT"
stars: 6822
language: "TypeScript"
created: "2026-08-12"
updated: "2026-11-20"
forks: 196
open_issues: 38
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 88
archived: false
flags: ["unverified"]
risk_notes: "READMEはこのプロジェクトよりcloudflare/oxlint-configを優先するよう案内しています。また、作者はルールを自身の好みやチーム方針に基づくものと説明しています。導入後の運用やルールの有効性は独立検証されていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136439818020077639"]
fetched_at: "2026-12-26T04:16:56.724479+00:00"
---

# anti-slop

## 出来ること

- READMEによると、Oxlint向けにTypeScript/JavaScriptの低根拠・低シグナルなパターンを拒否するルールセットを提供します。配列のfilter/map連続処理、型アサーション、unknownを使った型や値の扱い、モジュールモックなどを対象にした汎用ルールがあり、Effect専用ルールは別プラグインです。

## 目的・背景

- 作者は、anti-slopを自身の仕事やプロジェクト、チームで使うルールセットと説明し、普遍的なコーディング標準ではなく好みや判断を反映するとしています。READMEでは、ルールの多くを採用したcloudflare/oxlint-configを優先するよう案内しています。

## 依存関係

- 手動導入では、Oxlintを利用中なら解決済みOxlintと同じバージョンの@oxlint/pluginsを用意し、未利用なら両パッケージを同じ現行バージョンに揃える手順が示されています。エージェントスキル導入では、既存のOxlintバージョンに合わせて互換性のある依存関係をインストールするとREADMEに記載されています。

## 実行条件

- READMEにあるエージェントスキルの導入コマンドは「npx skills add dmmulroy/anti-slop --skill install-anti-slop」です。手動導入ではsrc/を対象リポジトリへコピーし、oxlint.config.tsにプラグインとルールを登録します。Vite+ではlint設定にも同じignorePatterns、jsPlugins、rulesを設定する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象リポジトリで「npx skills add dmmulroy/anti-slop --skill install-anti-slop」を実行します。
2. コーディングエージェントに、現在のリポジトリへのanti-slop導入または設定を依頼します。
3. READMEでは、スキルがルール一式のコピー、Oxlint依存関係の導入、既存設定への統合、汎用ルールの有効化、設定の検証を行うと説明されています。Effectを直接利用するリポジトリでは、オプトインのEffectルール群も有効化するとしています。

## 変更履歴

- 2026-12-26: 初回登録
