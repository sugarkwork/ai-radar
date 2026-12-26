---
name: "Raspberry Pi Pico SDK"
genre: "other"
url: "https://github.com/raspberrypi/pico-sdk"
repo: "raspberrypi/pico-sdk"
license: "BSD-3-Clause"
stars: 5074
language: "C"
created: "2021-01-20"
updated: "2026-12-26"
forks: 1333
open_issues: 321
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7316
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136678119956201602"]
fetched_at: "2026-12-26T23:12:52.455691+00:00"
---

# Raspberry Pi Pico SDK

## 出来ること

- RPシリーズのマイクロコントローラー向けに、C・C++・アセンブリ言語の開発環境、ハードウェアAPI、タイマー・同期・Wi-Fi・Bluetooth・USB・マルチコア向けライブラリを提供する。

## 目的・背景

- READMEによると、組み込みCの経験者と非組み込みC開発者の双方に馴染みやすいAPIと開発環境を目指している。

## 依存関係

- READMEのUnixコマンドライン手順では、CMake 3.13以上、Python 3、ネイティブコンパイラ、GCC ARMクロスコンパイラをインストールする。例としてaptパッケージ名も記載されている。

## 実行条件

- READMEはRPシリーズのデバイス向けSDKとして説明している。Unixコマンドラインの手順はLinuxベースと明記され、他プラットフォーム向けには公式C/C++ SDKガイドを参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SDKを取得してプロジェクトから参照し、CMakeLists.txtでpico_sdk_init()を呼び出す。ソースとターゲットを定義した後、cmake -S . -B build、cmake --build build --target hello_world の順に実行する。Pico以外のボードでは構成時に-DPICO_BOARD=board_nameを指定する。

## 変更履歴

- 2026-12-26: 初回登録
