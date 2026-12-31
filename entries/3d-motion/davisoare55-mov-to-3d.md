---
name: "MOV.3D"
genre: "3d-motion"
url: "https://github.com/davisoare55/mov-to-3d"
repo: "davisoare55/mov-to-3d"
license: "GPL-3.0"
stars: 11
language: "Python"
created: "2026-12-25"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 14510
archived: false
flags: ["unverified"]
risk_notes: "README記載の精度値は合成デモ1件の結果で、実写映像の性能を示すベンチマークではない。Windows版はカメラ等のトラッキングとBlender出力に対応する一方、オブジェクト名指定・全身メッシュ・Gaussian splatsは利用不可。READMEの取得内容は末尾が途中で切れており、記載範囲外の条件は確認できていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Machinedelusion/status/2138441758656860285"]
fetched_at: "2026-12-31T10:17:31.627991+00:00"
---

# MOV.3D

## 出来ること

- 単一の動画からカメラ、物体、平面、顔、手、身体をトラッキングし、Blender用の編集可能な`.blend`シーンを出力する。READMEではカメラ、トラック、身体メッシュ、Gaussian splatsを含む出力を説明している。After EffectsおよびFusion向け出力にも対応する。Windows版ではオブジェクト名指定、全身メッシュ、Gaussian splatsは利用できない。

## 目的・背景

- 動画内のカメラや対象物の動きを3Dとして扱い、Blender等の編集ツールへ渡すためのローカル処理ツール。READMEは、各フレームを測定済み・検出・推定・欠損の状態に分けて示すとしている。

## 依存関係

- ソースからMac版をビルドする場合、Apple silicon、macOS 15以降、Apple Command Line Tools、uv、約10 GBの空き容量が必要。Blender 4.4以降は任意。トラッキング用モデルは別途ダウンロードする手順がある。

## 実行条件

- README記載の配布版はWindows 11 64-bit用EXEとApple silicon Mac用DMG。対応入力形式はMOV、MP4、M4V。Windows版は未署名でSmartScreen警告が出る場合がある。MacのフルエンジンとWindows版は別トラッカーを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース利用では`git clone https://github.com/davisoare55/mov-to-3d.git`、`cd mov-to-3d`、`scripts/setup.sh`を実行する。モデルを使う場合はライセンスを確認して`uv run mov-to-3d models --accept-licenses`、続けて`uv run mov-to-3d doctor`。デモ追跡は`uv run mov-to-3d track examples/demo.mp4 demo.json --names cup`、Blender出力は`uv run mov-to-3d blender examples/demo.mp4 demo.json demo.blend`。

## 変更履歴

- 2026-12-31: 初回登録
