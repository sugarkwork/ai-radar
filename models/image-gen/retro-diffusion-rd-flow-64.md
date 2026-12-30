---
name: "RD Flow 64"
genre: "image-gen"
url: "https://huggingface.co/Retro-Diffusion/rd-flow-64"
model: "Retro-Diffusion/rd-flow-64"
license: "other"
downloads: 16992
likes: 86
created: "2026-11-24"
updated: "2026-11-25"
flags: []
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2125831791009509574"]
fetched_at: "2026-12-30T15:46:29Z"
---

# RD Flow 64

## 出来ること

- テキストの説明から64×64ピクセルの画像を生成する。公式資料によると、パレットと透明部分を含むRGBA出力に対応し、透過スプライトまたは不透明画像を作れる。公式READMEは、アイテム、キャラクター、クリーチャー、小物、建物、アイコン、小さな風景などを用途例として挙げる一方、文字表現や混み合った場面には限界があるとしている。

## 目的・背景

- Retro Diffusionが、小規模でピクセルアート向けに設計した画像モデルとして公開。公式の技術説明では、画像を縮小して作るのではなく64×64のグリッド上で生成し、生成したパレットの色を各ピクセルに割り当てる方式としている。

## 収録ファイル

- 公式モデルページのファイル一覧では、描画モデル`rd-flow-64.safetensors`（約542 MB）、構成・既定値を含む`config.json`、prompt readerを含む`text_encoder/`、作例の`samples/`を確認。モデルリポジトリ全体は約6.78 GBと表示されている。

## 実行条件

- 公式GitHub READMEはPython 3.10〜3.13と約8 GBの空きディスク容量を案内。Windows、Linux、Apple Silicon搭載macOS向け手順があり、PyTorchとrequirementsの導入が必要。GPUがなくてもCPUのみで実行できると作者は説明している。prompt readerはQwen3-VL-4B-Instructの一部を使い、公式資料では約6.2 GB。低VRAM時はprompt readerをCPUに置き、描画モデルをGPUで動かす構成が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式GitHubリポジトリを取得してOS別手順で依存関係を導入し、`python generate.py "説明文"`を実行する。初回に重みをダウンロードし、`outputs/`へ64×64 PNG、拡大プレビュー、入力文のテキストを保存する。`--n`、`--seed`、`--opaque`、`--palette`、`--steps`、`--text-device`、`--model-device`などのオプションがある。ComfyUI用カスタムノードとワークフローも公式READMEに記載。作者が示す速度・メモリ値はREADME記載の測定値であり、ここでは独立に実測していない。

## 変更履歴

- 2026-12-30: 初回登録
