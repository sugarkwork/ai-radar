---
name: "Reanimate"
genre: "3d-motion"
url: "https://github.com/reanimate/reanimate"
flags: ["unverified"]
risk_notes: "動画出力や3D連携には用途に応じた外部ツールが必要。READMEのライブ再読み込み手順はREPLでの実行を前提とする。"
repo: "reanimate/reanimate"
stars: 1530
forks: 105
open_issues: 31
size_kb: 7972
language: "Haskell"
created: "2019-02-13"
updated: "2025-02-06"
archived: false
license: "Unlicense"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:40:13.036377+00:00"
---

# Reanimate

## 出来ること

- Haskellで2Dベクターアニメーションを記述できる。READMEでは数学的図形、GeoJSONの地図投影、物体のトレース、音声原稿に合わせたタイミング調整、Blender・POV-Rayとの3D連携を紹介している。

## 目的・背景

- 数学や2Dベクター描画を中心に、SVG、LaTeX、動画エンコーダーなどをHaskellから組み合わせるライブラリ。Manimから着想を得ている。

## 依存関係

- ビルドにはHaskell Tool Stackを使用する。追加機能にはffmpeg（動画出力）、LaTeX（数式組版）、InkscapeまたはImageMagick（SVG→PNG）、potrace（PNG→SVG）、POV-Ray（レイトレーシング）、Blender（3D）が挙げられている。

## 実行条件

- READMEはLinux、macOS、Windowsを公式対応としている。Stackのほか、CabalやNixを使う手順も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Stackを用意し、以下を実行する。ブラウザーで表示を確認し、ソースを編集すると更新を確認できるとREADMEは説明している。
```console
stack new animate github:reanimate/plain
cd animate/
cabal repl
```
REPL内で `:cmd reanimateLive` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
