---
name: "xpixel-flux2"
genre: "image-gen"
url: "https://github.com/rhinoc/xpixel-flux2"
flags: ["unverified"]
risk_notes: "処理速度・画質・メモリ使用量は作者の報告値で、独立検証は未実施。学習データセットは再配布されていない。コードと学習済み重みのライセンスは異なる。 GitHub APIでライセンスを確認できていません。"
repo: "rhinoc/xpixel-flux2"
stars: 123
forks: 10
open_issues: 0
size_kb: 248
language: "Python"
created: "2026-12-07"
updated: "2026-12-07"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TheArthiAI/status/2133438753645744272"]
fetched_at: "2026-12-25T06:43:21.523489+00:00"
---

# xpixel-flux2

## 出来ること

- 写真、3Dレンダー、アニメ調イラスト、ベクター画像をネイティブ解像度のピクセルアートPNGに変換する。透過RGBA出力、輪郭モード、出力サイズ指定、プレビュー拡大に対応するとREADMEに記載されている。CLI、Python API、ローカルHTTPサーバーの使用例がある。

## 目的・背景

- FLUX.2-klein-4B向けLoRAを利用してゲーム用スプライトなどのピクセルアートを生成する。作者はRGBとアルファを共同生成し、硬い透過境界を得る方式を説明している。コードはApache-2.0、学習済み重みはCC BY-SA 4.0と記載されている。

## 依存関係

- CUDA／CPU向けはPyTorch、Apple Silicon向けはMLX 4-bitを使用する。Python APIの例ではPillowのPILを使用し、LoRAと56 MBのプロンプトキャッシュをHugging Faceから自動取得する。

## 実行条件

- READMEにはCUDA／CPU向けとApple Silicon M1〜M4向けの導入例がある。作者の性能表ではRTX 3090 24 GBとMac mini M4 16 GBを比較している。LoRA学習用トレーナーは単一GPU 24 GBを想定する。コードと重みの利用条件はそれぞれのライセンスを確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CUDA／CPUでは `pip install "git+https://github.com/rhinoc/xpixel-flux2.git"` を実行する。Apple Siliconでは `pip install "git+https://github.com/rhinoc/xpixel-flux2.git[mlx]"` を使用する。画像を用意し、`xpixel input.png -o sprite_1x.png --size 64 --outline 2` を実行する。MLXを明示する場合は `--backend mlx --bits 4` を追加する。

## 変更履歴

- 2026-12-25: 初回登録
