---
name: "Chronos"
genre: "other"
url: "https://github.com/Toolbloxindex/Chronos-OSINT"
flags: ["unverified"]
risk_notes: "READMEではmacOSでのテストが記載されていますが、他OSでの実行条件は確認できません。評価結果はREADME記載の各データセット・条件に限られ、通常のスマートフォン動画では判定を保留した例が多いとされています。ライセンスは確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "Toolbloxindex/Chronos-OSINT"
stars: 244
forks: 26
open_issues: 1
size_kb: 36314
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 19
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2135816459976901024"]
fetched_at: "2026-12-24T08:29:06.513372+00:00"
---

# Chronos

## 出来ること

- 電力網の周波数の微細な変化を過去の測定値と照合し、録音・録画ファイルの開始時刻を推定するツールです。READMEによると、音声の電気的なハム音に加えて、音声トラックを除いた動画の光変化も解析できます。結果はファイルの真正性を証明せず、候補が不適切な場合は動画の日時特定に使えないと説明されています。

## 目的・背景

- 録音・録画に含まれる電力網由来の信号を、地域・時期ごとの公開測定値と照合して時刻の手がかりを得ることを目的としています。READMEの評価では、録音時間や信号の強さ、雑音、参照データの範囲によって結果が変わり、一般的なスマートフォン動画は難しい例として示されています。

## 依存関係

- README記載の実行条件はPython 3.11以降、FFmpeg、ffprobeです。セットアップ時に依存関係を`.venv`へ導入し、利用可能な場合は任意のネイティブ補助機能をビルドするとされています。

## 実行条件

- READMEではmacOSでテスト済みとされています。Homebrewを使う場合の主なツールの導入例は`brew install python ffmpeg pkg-config`です。配布ZIPを展開して`./setup.sh`、続いて`./chronos start`を実行する方法と、リポジトリをcloneして同じセットアップを行う方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの配布リンクからChronos.zipを取得して展開します。
2. 展開した`Chronos`フォルダで`./setup.sh`を実行します。
3. `./chronos start`を実行し、アナライザーでCoverageを開いて地域と月の参照データを確認します。
4. 元ファイルを読み込み、AutoまたはCustom excerptを選んでAnalyze recordingを実行します。

READMEは、元の音声と安定した電灯の下で途切れのない2〜3分程度を試すこと、参照データがない場合にはもっともらしい誤った日付が出る可能性があることを説明しています。

## 変更履歴

- 2026-12-24: 初回登録
