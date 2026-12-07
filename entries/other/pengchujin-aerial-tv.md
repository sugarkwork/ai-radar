---
name: "Aerial"
genre: "other"
url: "https://github.com/pengchujin/aerial-tv"
repo: "pengchujin/aerial-tv"
license: "MIT"
language: "Kotlin"
created: "2026-10-20"
updated: "2026-12-06"
forks: 1243
open_issues: 415
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16491
archived: false
flags: ["unverified"]
risk_notes: "投稿の「4K航拍视频支持」はREADMEではテレビが対応する場合の機能とされています。Android 4.0–4.4向けLiteはテスト版で、実機の4.xテレビでは未検証とREADMEに記載されています。"
stars: 14248
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/bkdgiffug/status/2120910994507452516"]
fetched_at: "2026-12-07T22:30:39.167328+00:00"
---

# Aerial

## 出来ること

- 公式READMEによると、Android TV向けのホーム画面としてアプリ一覧、壁紙、航拍スクリーンセーバーを提供します。アプリの並べ替えやフォルダー分け、HDMIなどの信号源の登録、スマートフォンからの整理にも対応すると説明されています。テレビが対応する場合は4Kまたは4K Dolby Visionの航拍動画を再生できます。

## 目的・背景

- READMEは、広告やおすすめ表示のない、Apple TVを参考にしたAndroid TV用デスクトップとして紹介しています。小米、TCL、創維、ソニーなどのテレビのほか、Android TV搭載のボックスやプロジェクターも対象として挙げています。

## 依存関係

- READMEに記載された手動セットアップではADBを使います。インストール後の設定にWRITE_SECURE_SETTINGS権限の付与などが含まれます。その他の依存関係はREADMEから確認できません。

## 実行条件

- 標準版はAndroid TV 5.0以上が対象です。Android 4.0–4.4向けには別パッケージのAerial Liteがありますが、READMEではテスト版とされ、Android 4.0.4／4.4.4仮想マシンおよび新しい小米・TCLテレビでのテストに限られ、実際の4.xテレビでは未使用と説明されています。ADBの利用可否や手順はテレビの機種・Android版によって異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動インストール手順：1) テレビでADBデバッグを有効にし、テレビのIPアドレスを確認します。2) PCとテレビを同じネットワークに接続します。Android 11以降でワイヤレスデバッグのみの場合は、テレビの「使用配对码配对设备」に表示される情報で `adb pair <IP:端口>` を実行し、続けてワイヤレスデバッグ画面のIPとポートへ `adb connect <IP:端口>` します。3) APKを取得し、接続後に `adb install -r aerial-standard.apk` を実行します。4) README記載の権限設定コマンドを実行し、`adb shell am start -n app.orchard.tv/.MainActivity` で起動します。ホームキーの設定や還元方法もREADMEに記載されています。テレビ別のADB設定やファームウェアによる制限はREADMEの案内を確認してください。

## 変更履歴

- 2026-12-07: 初回登録
