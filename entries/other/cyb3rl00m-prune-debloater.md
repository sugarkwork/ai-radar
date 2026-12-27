---
name: "Prune"
genre: "other"
url: "https://github.com/cyb3rl00m/prune-debloater"
repo: "cyb3rl00m/prune-debloater"
license: "GPL-3.0"
stars: 498
language: "Kotlin"
created: "2026-11-19"
updated: "2026-11-30"
forks: 16
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 19
size_kb: 16459
archived: false
flags: ["unverified"]
risk_notes: "実機ではなくAndroidエミュレーターで自動テスト済みとREADMEに記載。Samsung GalaxyとPixelは部分テスト、ほかの多くのメーカーは実験的または汎用サポートで、実機での互換性は端末ごとに未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2124816478251741517"]
fetched_at: "2026-12-27T11:17:00.872774+00:00"
---

# Prune

## 出来ること

- 端末内のパッケージを一覧し、説明・削除リスク・推奨操作などを確認できます。4段階のデブロート計画、変更前後の記録、個別または一括の取り消しに対応するとREADMEに記載されています。機能の利用状況を事前に指定でき、関連パッケージを選択対象から外す仕組みも説明されています。

## 目的・背景

- 不要なプリインストールアプリやシステムパッケージをユーザーが管理するためのAndroid向けツールです。READMEでは、変更をプレビュー・記録し、適用後に状態を確認して復元できることを掲げています。

## 依存関係

- 標準のスキャン等はアプリをインストールして利用できます。システムパッケージの無効化・ユーザー単位の削除などにはShizuku経由のADB権限、または任意のroot権限が必要とREADMEに記載されています。Shizukuもrootもない場合、ADBスクリプトを出力してコンピューターから実行できます。

## 実行条件

- Android 9（API 28）以降が要件です。HarmonyOS NEXTではAndroidアプリを実行できないため対象外とREADMEに記載されています。端末メーカーごとにサポート区分が異なり、実機互換性には未確認の範囲があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHubのlatest releaseからPrune-2.1.0.apkを取得し、端末で開いてブラウザーまたはファイルマネージャーからのインストールを許可します。アップグレードでは2.1.0を既存版に重ねてインストールすると、設定や履歴などが保持されると説明されています。

## 変更履歴

- 2026-12-27: 初回登録
