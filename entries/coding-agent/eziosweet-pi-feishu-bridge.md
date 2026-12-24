---
name: "pi-feishu-bridge"
genre: "coding-agent"
url: "https://github.com/EzioSweet/pi-feishu-bridge"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、ライセンスは不明です。依存パッケージや必要なバージョンもREADMEからは確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "EzioSweet/pi-feishu-bridge"
stars: 1
forks: 0
open_issues: 0
size_kb: 491
language: "JavaScript"
created: "2026-12-05"
updated: "2026-12-07"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133819573686145429"]
fetched_at: "2026-12-24T13:30:08.844973+00:00"
---

# pi-feishu-bridge

## 出来ること

- READMEでは、Piを飛書/Larkのボットに接続し、個別チャット・グループ・話題ごとにPiのセッションを扱えると説明しています。メッセージやカードの内容をPiに渡す機能、モデル・作業場所・履歴・思考強度の切り替え、返信のストリーミング表示なども挙げています。グループで@なしに返信させるには、グループ方針をopenにしたうえで、飛書の開発者画面から所定のメッセージ取得権限を有効にする必要があるとREADMEに記載されています。

## 目的・背景

- 飛書/LarkのチャットからローカルのPiと継続して作業するためのメッセージ橋渡し拡張です。READMEによると、イベントとカードのコールバックにはWebSocket長接続を使い、公開アドレスやポート転送を必要としません。

## 依存関係

- 導入にはPiが必要です。READMEはnpmまたはGit経由でのPi拡張インストールを案内しています。依存パッケージやバージョン要件は、提示されたREADMEからは確認できません。

## 実行条件

- README記載の基本手順は、Piで拡張をインストールし、`/feishu setup`で飛書/Larkの設定を行い、`/feishu start`で接続を開始する流れです。飛書側ではボットの作成とイベント・コールバックの長接続設定が必要です。Windows向けにはGit for WindowsのBashをPiの`settings.json`で指定し、Git Bashの`bin`をユーザーPATHに追加する手順も掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Piで`pi install npm:@eziosweet/pi-feishu-bridge`を実行します（READMEにはGit経由の導入方法もあります）。
2. Piで`/feishu setup`を実行し、QRコードでの設定または既存アプリのApp ID・App Secret入力を行います。
3. 飛書開発者画面のイベント・コールバックを長接続に設定します。
4. Piで`/feishu start`を実行し、飛書/Larkのボットにメッセージを送ります。

## 変更履歴

- 2026-12-24: 初回登録
