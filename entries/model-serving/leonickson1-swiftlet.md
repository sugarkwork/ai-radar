---
name: "Swiftlet"
genre: "model-serving"
url: "https://github.com/leonickson1/Swiftlet"
repo: "leonickson1/Swiftlet"
license: "Apache-2.0"
stars: 690
language: "Swift"
created: "2026-08-03"
updated: "2026-12-22"
forks: 45
open_issues: 11
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 31
size_kb: 8357
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・メモリ値は作者の測定報告であり、独立した実機検証や第三者による再現性は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/crazyMLguy/status/2135484749259141132"]
fetched_at: "2026-12-22T23:52:13.481447+00:00"
---

# Swiftlet

## 出来ること

- Swift + Metalのランタイム。Qwen3-Next、Qwen3.5/3.6、Qwen4のMoEハイブリッドモデル群を対象とし、密なコアをメモリに常駐させ、ルーティングされたMoEエキスパートの重みをストレージからオンデマンドで読み込む。READMEでは、24 GBのM5 MacBook AirでQwen3-Next-80B（4-bit、ディスク上42 GB）をエキスパートキャッシュ2 GB、ピークRAM 3.6 GiB、生成速度10.7 tok/sで実行したと報告している。数値はREADME著者の測定報告で、独立検証は未確認。

## 目的・背景

- モデル全体をメモリに読み込まず、密なコアとエキスパートキャッシュを使って、搭載RAMより大きいモデルをAppleデバイスで動かす設計。READMEによると、密なコアにはattention、DeltaNet、router、shared expert、embeddingが含まれ、ルーティングされたエキスパートはSSD上に置かれる。

## 依存関係

- README記載のソースビルドにはSwift 6.2が必要で、Xcode 26に含まれる。ランタイムはSwiftとMetalを使用する。

## 実行条件

- READMEの説明では、プラットフォームはmacOS 14以降およびiOS 17以降。ビルド済みバイナリはApple Silicon向けで、MacではXcodeなしで試せる。Qwen3-Next-80Bの例ではモデルコンテナがディスク上42 GBで、エキスパートキャッシュ2 GB時に約3.6 GiBのRAMと報告されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースからビルドする場合、READMEの例は次の通り。

```bash
git clone https://github.com/leonickson1/Swiftlet.git && cd Swiftlet
swift build -c release
.build/release/swiftlet-repack \
  --from-url https://pub-c0cfece2dbc340dbb2cd9d94310a7d68.r2.dev/qwen3-next-80b-qpack \
  --output ~/models/qwen3-next-80b.qpack
```

READMEには、取得後に `swiftlet chat` でモデルを実行する例もある。手順はREADME記載内容の要約で、実行確認はしていない。

## 変更履歴

- 2026-12-23: 初回登録
