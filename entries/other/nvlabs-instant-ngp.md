---
name: "Instant Neural Graphics Primitives (instant-ngp)"
genre: "other"
url: "https://github.com/NVlabs/instant-ngp"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済み情報では不明。利用条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
repo: "NVlabs/instant-ngp"
stars: 17640
forks: 2067
open_issues: 507
size_kb: 191628
language: "Cuda"
created: "2022-01-05"
updated: "2026-02-02"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135227328095559882"]
fetched_at: "2026-12-22T05:16:08.376962+00:00"
---

# Instant Neural Graphics Primitives (instant-ngp)

## 出来ること

- NeRF、符号付き距離関数（SDF）、ニューラル画像、ニューラルボリュームを学習・描画する実装。対話型GUI、VR表示、スナップショット保存・読み込み、カメラパスからの動画作成、NeRFやSDFからのメッシュ変換、カメラ姿勢・レンズ最適化などをREADMEが説明している。

## 目的・背景

- マルチ解像度ハッシュ入力エンコーディングを用いてMLPを学習・描画する。READMEはtiny-cuda-nnフレームワークを使用すると説明している。

## 依存関係

- READMEで明示されている関連フレームワークはtiny-cuda-nn。Linuxで使う場合、Pythonバインディングを使う場合、またはREADME掲載のGPU世代に該当しない場合は、自分でビルドする必要があると記載されている。

## 実行条件

- WindowsではGPUに対応する配布物を展開してinstant-ngp.exeを起動する手順が示されている。READMEはBlackwell、Ampere/Ada、Turing、Pascal向けの配布物を案内している。Linuxや一部のGPU世代では自前ビルドが必要。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはGPU世代に合うREADME記載のリリースを展開し、instant-ngp.exeを起動する。NeRFの例ではdata/nerf/foxフォルダーをGUIへドラッグするか、`./instant-ngp data/nerf/fox`を実行する。READMEにはSDFのOBJファイルやEXR画像を引数に渡す例もある。

## 変更履歴

- 2026-12-22: 初回登録
