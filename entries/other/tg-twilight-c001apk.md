---
name: "c001apk"
genre: "other"
url: "https://github.com/TG-Twilight/c001apk"
repo: "TG-Twilight/c001apk"
license: "AGPL-3.0"
stars: 1333
language: "Dart"
created: "2026-10-14"
updated: "2026-12-17"
forks: 42
open_issues: 3
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 67
size_kb: 6838
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応環境はプロジェクト側の説明であり、独立した実機検証は確認していません。LinuxとiOSは配布物の記載がありますが、README自身が動作体験は未検収としています。一部機能はログイン、認証コード、サーバー側APIの制約を受けると記載されています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/bkdgiffug/status/2123081294477435384"]
fetched_at: "2026-12-24T06:30:58.916122+00:00"
---

# c001apk

## 出来ること

- 酷安の投稿・記事・コメント閲覧、検索、複数アカウントやゲスト利用、ローカルのお気に入りと閲覧履歴に対応するとREADMEに記載されています。追加機能として、HDR画像とLive実況画像の表示・保存、ローカルでの内容フィルタ、投稿や記事のMarkdown／オフラインHTML保存、画面幅に応じたデスクトップ表示があります。

## 目的・背景

- プロジェクトは、c001apk-flutterを基に継続保守する非公式酷安クライアントと説明されています。軽量な簡体字中国語での閲覧を掲げ、AndroidとWindowsを重点対象としています。酷安公式との提携はなく、READMEでは非公式と明記されています。

## 依存関係

- READMEにはFlutter 3.47.7のバッジがあります。その他の依存関係はこのREADME抜粋では確認できません。

## 実行条件

- README記載では、Android版はarm64-v8a、armeabi-v7a、x86_64向けで最低Android 7.0。Windows版はx86_64圧縮パッケージを展開し、同じディレクトリのDLLとdataフォルダを保持してc001apk.exeを実行します。Linuxはx86_64ビルド、iOSはarm64未署名IPAの配布記載がありますが、両者の動作体験は未検収とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのREADMEにある「ダウンロード最新版」またはReleasesから対象OSの公式配布物を入手します。Windowsでは圧縮パッケージを展開し、DLLとdataフォルダを残したままc001apk.exeを起動します。Androidは端末に合うABIのパッケージを選びます。

## 変更履歴

- 2026-12-24: 初回登録
