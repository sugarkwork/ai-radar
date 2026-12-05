---
name: "Aurora Farm"
genre: "other"
url: "https://github.com/ArtTemiiss/aurora-farm-watchface"
repo: "ArtTemiiss/aurora-farm-watchface"
license: "MIT"
stars: 5
language: "unknown"
created: "2026-11-11"
updated: "2026-11-11"
forks: 2
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 5662
archived: false
flags: ["unverified"]
risk_notes: "作者が動作確認した機種はGalaxy Watch4 Classic（SM-R895F）のみ。ほかのWear OS機種はWFF v2対応なら動作する可能性があるとREADMEにあるが、未確認。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2120739614528815437"]
fetched_at: "2026-12-05T15:17:52.130859+00:00"
---

# Aurora Farm

## 出来ること

- 作者のREADMEによると、45秒周期で昼夜が切り替わるアニメーションを表示する。昼は小屋から出た少年が木を切り、夜はオーロラや星、羊と狼の場面が描かれる。時刻・日付、歩数と目標に応じた表示、Samsung Healthの睡眠表示設定、目標達成時の花火、低バッテリー時の表示変化、羊や小屋をタップした際の反応も説明されている。常時表示では黒背景に時刻と日付のみを表示するという。

## 目的・背景

- 作者はGalaxy Watch4 Classic向けに作った小さなアニメーション物語として紹介している。READMEでは、Claude（Opus、Claudeアプリ）を使い、会話で機能ごとに制作したと説明。作者によると、画像作成、Google Watch Face FormatのXML作成、APKのパッケージ化・署名、テスト中のログ確認にClaudeを使った。これらは作者の制作報告であり、独立した検証結果ではない。

## 依存関係

- インストールにはコンピューター上のAndroid platform-tools（adb）が必要。ソースはAndroidManifest.xml、Watch Face FormatのXML、画像で構成されるとREADMEに記載されている。

## 実行条件

- 作者がテストした機種はGalaxy Watch4 Classic（SM-R895F）。Watch Face Format v2を使用し、ほかのWFF v2対応Wear OS機種でも動作する可能性があるが、作者は未確認としている。インストール時は時計とコンピューターを同じWi-Fiに接続し、時計でADB debuggingとWireless debuggingを有効にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) 時計の「設定 → 時計について → ソフトウェア情報」で「ソフトウェアバージョン」を約7回タップし、開発者向けオプションを有効にする。2) 開発者向けオプションでADB debuggingとWireless debuggingを有効にし、時計とコンピューターを同じWi-Fiに接続する。3) 時計に表示される番号を使って `adb pair <pairing-ip:port>` を実行し、6桁コードを入力する。続けて `adb connect <ip:port>` を実行する。4) `adb install AuroraFarm-v7.apk` でインストールする。5) 時計の文字盤を長押しし、「+」からDownloaded内のAurora Farmを選ぶ。6) 終了後、Wireless debuggingを無効にする。

## 変更履歴

- 2026-12-05: 初回登録
