---
name: "StemDeck"
genre: "other"
url: "https://github.com/stemdeckapp/stemdeck"
repo: "stemdeckapp/stemdeck"
license: "AGPL-3.0"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・挙動と導入手順は、独立した実機検証や再現確認をしていません。READMEの説明を出典付きで掲載します。"
stars: 4860
forks: 419
open_issues: 20
size_kb: 34527
language: "JavaScript"
created: "2026-05-03"
updated: "2026-12-21"
archived: false
commits_30d: 18
commits_90d: 64
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134300974026223635"]
fetched_at: "2026-12-21T18:47:02.619726+00:00"
---

# StemDeck

## 出来ること

- 公式READMEによると、音源を最大6つ（ボーカル、ドラム、ベース、ギター、ピアノ、その他）のステムに分離し、各トラックのミュート・ソロ・速度変更・ループ・キー変更などを行えます。音声ファイルを読み込めます。設定の「Experimental」でオンライン検索を有効にすると、曲の検索やリンクの貼り付けもできます。READMEは分離処理がローカルで行われ、音声をアップロードしないと説明しています。

## 目的・背景

- 楽曲の各パートを分け、練習や演奏に使うためのデスクトップアプリとしてREADMEで紹介されています。READMEは、StemDeckをダウンローダーではなく、利用権のある音声を処理するためのツールと説明しています。

## 依存関係

- READMEの導入説明では、初回起動時にFFmpegと分離モデルをダウンロードします。NVIDIA GPU（Linuxでは対応するAMD GPUも含む）ではGPUサポートもセットアップすると記載されています。

## 実行条件

- README記載の配布対象はWindows、macOS、Linux、Docker/Unraidです。macOSはApple Silicon（M1以降）とIntel Mac向けの配布物があります。Windows/Linuxでは書き込み可能な場所に展開して実行し、macOSではDMGからApplicationsへアプリを移して起動します。初回起動時にはランタイムやモデル等の取得が行われます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows/Linux：公式READMEのプラットフォームに合う配布物を取得し、書き込み可能な場所へ展開します。WindowsはStemDeck.exe、LinuxはStemDeckを起動します。macOS：対応するDMGを開き、StemDeckをApplicationsへドラッグして起動します。初回起動時にランタイムと分離モデルがダウンロードされます。音声ファイルを読み込みます。オンライン検索またはリンク取り込みを使う場合は、SettingsのExperimentalでオンライン検索を有効にします。

## 変更履歴

- 2026-12-22: 初回登録
