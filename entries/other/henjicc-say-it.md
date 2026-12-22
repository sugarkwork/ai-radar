---
name: "说吧！ (SayIt)"
genre: "other"
url: "https://github.com/henjicc/say-it"
repo: "henjicc/say-it"
stars: 559
forks: 34
open_issues: 24
size_kb: 92837
language: "Rust"
created: "2026-07-01"
updated: "2026-12-21"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/xiaoanlab/status/2135207446969045367"]
fetched_at: "2026-12-22T03:41:20.377562+00:00"
---

# 说吧！ (SayIt)

## 出来ること

- 公式READMEによると、快捷键またはマウス操作からの音声入力、音声認識と文章の整形、選択範囲の音声による書き換え、字幕生成・校正・SRT/VTT出力、リアルタイム字幕などを備えるデスクトップツールです。ローカルモデルとオンラインサービスの利用に対応するとREADMEは説明しています。READMEにはローカル润色利用時の日常的な短文が「< 0.5 秒」で出字するとの記載がありますが、これはプロジェクト側の説明で、独立した性能測定ではありません。

## 目的・背景

- 音声の聞き取り・入力や文章整理をデスクトップ上で行い、入力欄への反映や字幕作成を支援するツールです。

## 依存関係

- ソースからビルドする場合、READMEはNode.js 22+（最低18+）、npm、Rust stable toolchain（2021 edition）を挙げています。Windowsの完全ビルドにはVulkan SDK、macOSの完全ビルドにはXcode Command Line Toolsとopusが必要とされています。

## 実行条件

- README記載の対象は64-bit Windows 10 21H2以降と、Apple silicon搭載のmacOS 15.5以降です。ローカルモデルの利用にはモデルのダウンロードが必要と説明されています。オンラインサービス利用時の個別アカウント・料金条件はREADMEに記載された範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタート: 1) アプリを起動し、案内に従ってローカルモデルまたはオンラインサービスを選び、マイクと音声入力ショートカットを設定する。2) 対象アプリの入力欄でショートカットを押すかマウスを振って、話して入力する。3) 選択範囲の書き換えや字幕作成を使う場合は、それぞれ対象文字列を選択して話す、または字幕ツールへ音声・動画を読み込む。

## 変更履歴

- 2026-12-22: 初回登録
