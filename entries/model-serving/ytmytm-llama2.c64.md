---
name: "Llama2.c64"
genre: "model-serving"
url: "https://github.com/ytmytm/llama2.c64"
flags: ["unverified"]
risk_notes: "READMEはMITと記載する一方、GitHub APIのライセンス測定値はunknown。作者が示す約8分/tokenは推定値で、attentionの計算量により遅くなると説明されている。 GitHub APIでライセンスを確認できていません。"
repo: "ytmytm/llama2.c64"
stars: 98
forks: 7
open_issues: 2
size_kb: 1148
language: "C"
created: "2025-04-27"
updated: "2025-04-29"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123387319902196093"]
fetched_at: "2026-12-25T03:08:45.035900+00:00"
---

# Llama2.c64

## 出来ること

- 作者によると、Commodore 64で260K TinyStoriesモデルを実行し、入力に続く短い物語を生成する。チャット用に学習されたモデルではない。

## 目的・背景

- llama2.cをC64へ移植したプロジェクト。トークナイザーを本体メモリに収め、重みと一部のデータ構造をREUに配置する。作者はllama2.cの決定的生成との比較方法と出力例を掲載している。

## 依存関係

- ビルドにはoscar64を使用。エミュレーターでのテストにはVICEを使用する。モデルファイル生成にはstories260K.binとtok512.binが必要。Exomizerは実機向け圧縮時のみ任意。

## 実行条件

- C64には最低2MBのREUが必要。READMEはVICEとUltimate II+での起動方法を記載。コンパイル最適化は-O0、-O1、-O2に限定するよう作者が指定している。SCPUのターボモードでは結果が誤ったと作者は報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VICEでREUを有効化し、次を実行する。
`x64sc -warp -reu -reusize 2048 -reuimage weights.reu llama2c64.prg`
ソースからビルドして起動する場合は`make test`を使用する。

## 変更履歴

- 2026-12-25: 初回登録
