---
name: "NO SPEAKER"
genre: "tts-audio"
url: "https://github.com/os6/nospeaker"
repo: "os6/nospeaker"
license: "MIT"
stars: 2608
language: "Swift"
created: "2026-11-22"
updated: "2026-11-24"
forks: 161
open_issues: 27
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 9
archived: false
flags: ["unverified"]
risk_notes: "MultitouchSupportは非公開・非文書化のmacOSフレームワークで、macOS更新後に動作しなくなる可能性がある。音量はトラックパッドごとに異なる。READMEにある動作確認は作者の報告で、独立検証ではない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RyannnnYang/status/2130133169907130685"]
fetched_at: "2027-01-02T11:43:18.416451+00:00"
---

# NO SPEAKER

## 出来ること

- macOSの音声合成を取り込み、声の共鳴周波数などを触覚モーターの振動へ変換して、Force Touchトラックパッドのガラス面から聞こえる音を出す。発話、歌唱、ラップ、周波数スイープに対応するとREADMEに記載。音声はロボット風で、画面に表示される文章を読みながら聞く構成。

## 目的・背景

- トラックパッドにスピーカーがなくても、触覚モーターでガラス面を高速に振動させれば音を出せるという仕組みを示すプロジェクト。作者は、モーターが音響再生向けではないため音量が小さいと説明している。

## 依存関係

- READMEでは依存関係なしと記載。実装はSwift 1ファイルで、トラックパッド制御にmacOSの非公開フレームワークMultitouchSupportを使用する。ソースからビルドする場合はXcodeまたはCommand Line Toolsが必要。

## 実行条件

- Force TouchトラックパッドとmacOS 12以降が必要。対象は2015年以降のMacBook内蔵トラックパッド、またはMagic Trackpad 2以降。作者はApple Silicon搭載MacBook ProでmacOS 27.2.1、Intel MacBook ProでmacOS 15.7.4の動作を報告。Magic Trackpadでは未テストと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに掲載されたコマンドは `curl -fsSL a90.com/nospeaker | sh`。スクリプトの内容を先に確認する方法と、GitHubの最新Releaseから署名・公証済みのZIPを取得してTerminalで実行する方法も案内されている。ソースからは `git clone https://github.com/os6/nospeaker`、`cd nospeaker`、`./build.sh`、`./nospeaker` の順。

## 変更履歴

- 2027-01-02: 初回登録
