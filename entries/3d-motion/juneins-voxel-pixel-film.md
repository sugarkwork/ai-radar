---
name: "voxel-pixel-film"
genre: "3d-motion"
url: "https://github.com/juneins/voxel-pixel-film"
flags: ["unverified"]
risk_notes: "ライセンスは不明。コードや同梱素材の利用・再配布条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
repo: "juneins/voxel-pixel-film"
stars: 11
forks: 0
open_issues: 0
size_kb: 1067
language: "C"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2137971920075112500"]
fetched_at: "2026-12-29T18:53:41.144090+00:00"
---

# voxel-pixel-film

## 出来ること

- READMEによると、ゲームエンジン、美術素材、GPUを使わずに、Cコードからピクセル風アニメーションをオフライン描画できる。付属例は、麦畑での機甲の離着陸と歩兵との交戦を描く22.6秒の1080p60映像で、合成音も含む。指定した時刻の静止画や確認用のコンタクトシートも生成できる。

## 目的・背景

- AIエージェントのskillsディレクトリにフォルダーを置き、参考資料の調査からモデル制作、タイムライン、描画、フレーム検査までの流れをSKILL.mdで参照する使い方が案内されている。READMEは、共有深度バッファなどの描画の着想元を示し、実装はゼロから作り直したと説明している。

## 依存関係

- READMEはgcc、ffmpeg、Python 3と、Pythonパッケージのnumpy、scipy、Pillowを必要条件として挙げている。

## 実行条件

- READMEが指定する環境はLinuxまたはWSL。GPUは不要と説明されている。実機での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリ内で `tools/render.sh examples/film.c film.mp4` を実行する。スクリプトは全編の描画、音の合成、エンコード、フレーム検査を行うと説明されている。静止画のみを確認するコンパイル・出力手順もREADMEに掲載されている。

## 変更履歴

- 2026-12-29: 初回登録
