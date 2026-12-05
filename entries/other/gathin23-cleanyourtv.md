---
name: "CleanYourTV"
genre: "other"
url: "https://github.com/Gathin23/cleanyourtv"
repo: "Gathin23/cleanyourtv"
license: "unknown"
stars: 60226
language: "Python"
created: "2026-10-17"
updated: "2026-11-20"
forks: 7908
open_issues: 201
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 98549
archived: false
flags: ["unverified"]
risk_notes: "READMEは「約15分」などの所要時間と、無効化・復元に関する効果を説明しているが、独立した実機検証は提示資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119516555692130560"]
fetched_at: "2026-11-22T14:24:40.815380+00:00"
---

# CleanYourTV

> 出典の確認日時: 2026-11-22 14:23 UTC ～ 2026-11-22 14:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Android TV／Google TVのADB経由で、メーカーのテレメトリー、広告サービス、コンテンツ行、プリインストールアプリ等を無効化し、独自ランチャーをホーム画面に設定する。READMEによると、アプリはアンインストールせず、無効化を戻す復元スクリプトを用意する。独自ランチャーはドック、アプリ一覧、テーマなどを備える。

## 目的・背景

- 広告やおすすめ行などを含む標準ホーム画面を置き換え、TVのホーム画面を整理することを目的としている。READMEではAndroid TV／Google TV向けと説明し、Samsung、LG、Roku、Vizio、Hisense VIDAAなどは対象外としている。

## 依存関係

- README記載のクイックスタートでは、コンピューターにPython 3、JDK 17〜22、Android SDK platform 34とbuild-tools 34が必要。TVとコンピューターは同じWi-Fiに接続し、TV側でUSB debuggingを有効化する。

## 実行条件

- Android TVまたはGoogle TVと、同じWi-Fi上のシェルを使えるコンピューターが必要。TVで開発者向けオプションとUSB debuggingを有効にし、接続時にTV上でデバッグ許可を承認する。

対応言語: README上でランチャーの利用言語や音声等の対応言語範囲は確認できない。（出典: https://github.com/Gathin23/cleanyourtv）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、(1) TVの設定で開発者向けオプションを有効化してUSB debuggingをオンにする、(2) リポジトリをcloneしてコーディングアシスタントで開き、PROMPT.mdにTVの型番を入力する、(3) TVのデバッグ許可を承認し、アプリやドックなどの確認項目に回答する。手動実行向けにはREADMEの「Doing it by hand」節を案内している。

## 変更履歴

- 2026-12-05: 初回登録
