---
name: "Subtitle Edit"
genre: "other"
url: "https://github.com/SubtitleEdit/subtitleedit"
repo: "SubtitleEdit/subtitleedit"
license: "MIT"
stars: 15102
language: "C#"
created: "2014-02-03"
updated: "2026-11-22"
forks: 1394
open_issues: 206
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 295167
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ViceCityAI/status/2124639061365444762"]
fetched_at: "2026-11-23T01:49:43.376123+00:00"
---

# Subtitle Edit

> 出典の確認日時: 2026-11-23 01:49 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 字幕ファイルの編集・変換や動画再生ができます。ローカル自動バックアップにも対応するとREADMEに記載されています。翻訳、音声認識、音声合成、OCR、辞書・検索は任意のオンラインサービスを利用する機能として説明されています。

## 目的・背景

- 字幕編集用のアプリケーションとして公開されています。READMEでは、字幕・メディアファイルの内容や関連メタデータを収集・保存・送信・分析しないと説明しています。任意のオンラインサービスを使う場合は、要求処理に必要な最小限のデータが選択した提供元へ送られ、そのデータの扱いは提供元のプライバシーポリシーに従うとしています。

## 依存関係

- macOS用dmgにはlibmpvとffmpegが同梱され、LinuxのFlatpak版にはmpvとffmpegが含まれるとREADMEに記載されています。Linuxのネイティブ版では動画機能にmpvとffmpegが必要です。提供ビルドは別途.NETのインストールを必要としないと説明されています。

## 実行条件

- WindowsはWindows 10 version 22H2（build 19045）以降が最低要件です。macOSはバージョン12以降が最低要件で、14以降が推奨されています。LinuxはFlatpak版またはネイティブ版が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsとLinuxはGitHub Releasesから該当するビルドを入手します。macOSはdmgを開き、Subtitle Edit.appをApplicationsフォルダへドラッグして起動します。LinuxのFlatpak版は、配布済みファイルに対して `flatpak install SubtitleEdit-linux-x64.flatpak`、続けて `flatpak run dk.nikse.subtitleedit` を実行します。

## 変更履歴

- 2026-12-05: 初回登録
