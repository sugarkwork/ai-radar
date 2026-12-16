---
name: "TelemetryCleaner"
genre: "other"
url: "https://github.com/Eynnzerr/TelemetryCleaner"
repo: "Eynnzerr/TelemetryCleaner"
license: "MIT"
stars: 10007
language: "Kotlin"
created: "2026-11-11"
updated: "2026-12-16"
forks: 605
open_issues: 10
commits_30d: 53
commit_cadence: "daily"
commits_90d: 73
size_kb: 1243
archived: false
flags: ["unverified"]
risk_notes: "README記載の対応端末、コンポーネントの卸载実績、動作結果は作者または利用者の報告であり、独立検証ではない。機種・OS・コンポーネントによって未検証または制限がある。アンインストールは選択した空間のコンポーネントデータを消去する。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/AKhomssi/status/2132721818696032572"]
fetched_at: "2026-12-16T15:29:52.682039+00:00"
---

# TelemetryCleaner

## 出来ること

- 国行Android端末にプリインストールされた通信事業者関連コンポーネントを検出し、空間ごとのインストール状態や権限を表示する。選択した空間でコンポーネントをアンインストールまたは復元でき、自動清理も設定可能。READMEでは、アンインストールすると選択した空間のコンポーネントデータが消去され、復元にはシステムに保持されたAPKを使うと説明している。

## 目的・背景

- 作者は、一部の国行ファームウェアにSystemHelperやRegServiceなどの通信事業者向け管理コンポーネントがプリインストールされ、通常の方法では権限の無効化やアンインストールが難しいとしている。READMEは、WiSec 2023論文の一部国行端末での通信事業者コンポーネントの通信観測と、作者自身のOPPO端末でのSystemHelper分析を背景資料として挙げている。これらはREADMEに記載された報告であり、本アプリによる独立調査結果ではない。

## 依存関係

- 既定の権限経路はShizuku。Root利用時はShizukuなしで動作できる。Dhizukuは任意で、インストール・Device Ownerとしての有効化、およびアプリ設定での「Dhizuku增强」有効化が必要。Dhizuku経路は主空間（ユーザー0）向けとREADMEに記載されている。

## 実行条件

- Android 9（API 28）以上。ShizukuをADBまたは無線デバッグで起動してアプリに許可する。無線デバッグによる起動はAndroid 11以上に対応。Rootを使う場合はRoot管理アプリでTelemetry Cleanerに許可し、アプリからRootへ接続する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesからアプリを入手してインストールする。
2. Shizukuを使う場合は公式Shizuku起動ガイドに従ってADBまたは無線デバッグでサービスを起動し、アプリに許可する。Rootを使う場合はRoot管理アプリで許可し、アプリのホーム画面から接続する。
3. アプリでスキャンし、対象空間を選んでコンポーネントの状態・権限を確認する。
4. 対象を選択してアンインストールまたは復元する。保護された一部コンポーネントは純Shizukuでは処理できず、主空間でDhizukuを有効化するかRootが必要とREADMEに記載されている。

## 変更履歴

- 2026-12-16: 初回登録
