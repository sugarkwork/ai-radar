---
name: "Skymere"
genre: "other"
url: "https://github.com/biplov13b/Skymere"
repo: "biplov13b/Skymere"
license: "unknown"
flags: ["unverified"]
risk_notes: "アプリ独自のコードとアートワークはApache License 2.0ですが、chatcn由来の部分には別の非オープンソースライセンスが適用されます。再配布や利用条件は対象ファイルごとに確認してください。 GitHub APIでライセンスを確認できていません。"
stars: 76
forks: 8
open_issues: 21
size_kb: 50056
language: "Kotlin"
created: "2026-12-24"
updated: "2026-12-27"
archived: false
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138334304010899792"]
fetched_at: "2026-12-31T03:55:08.244029+00:00"
---

# Skymere

## 出来ること

- 都市・天候・時刻に応じたピクセルアートの天気シーンを表示する。24時間チャートやシーンをドラッグして時間帯を変えられ、指を離すと現在時刻に戻る。週間予報、天気の詳細、都市切替、2種類のウィジェット、ライブ壁紙、降水通知なども備える。これらはREADMEに記載された機能で、独立した実機検証は行っていない。

## 目的・背景

- 天気を小さなピクセルアートのシーンとして表示し、選んだ都市・天候・時刻に合わせて変化させるAndroidアプリ。READMEには無料、広告・サインアップ・トラッカーなしと記載されている。

## 依存関係

- ビルドにはJDK 17とAndroid SDK platform 36が必要。READMEではAPIキー不要とされている。天気表示のため、選択した都市の位置情報をOpen-Meteoへ送信する。

## 実行条件

- Android 13以降。READMEではアプリの表示言語は英語と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEではアプリの言語を英語としている。日本語UI対応はREADME上で確認できない。（出典: https://github.com/biplov13b/Skymere）

## 最短手順

- GitHub Releasesから最新のSkymere-<version>.apkを取得し、Android 13以降の端末で開いてインストールを承認する。任意で同じリリースにある.sha256ファイルと照合できる。ビルドする場合はJDK 17とAndroid SDK platform 36を用意し、Windowsではgradlew.bat :app:assembleDebugを実行する。

## 変更履歴

- 2026-12-31: 初回登録
