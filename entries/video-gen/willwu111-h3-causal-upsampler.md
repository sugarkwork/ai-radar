---
name: "H3-Causal-Upsampler"
genre: "video-gen"
url: "https://github.com/WillWu111/H3-Causal-Upsampler"
repo: "WillWu111/H3-Causal-Upsampler"
license: "MIT"
stars: 35
language: "Python"
created: "2026-12-21"
updated: "2026-12-24"
forks: 3
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 346409
archived: false
flags: ["unverified"]
risk_notes: "画質やリファイナー負荷低減の効果はREADME内の作者の説明・比較例によるもので、独立した実測は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2135905043635208318"]
fetched_at: "2026-12-24T16:19:34.258031+00:00"
---

# H3-Causal-Upsampler

## 出来ること

- MiniMax H3の正規化済みlatentフレームをストリーミング処理し、各フレームの幅と高さを2倍にして細部を生成する。現在フレームと過去の文脈を使い、フレーム単位または1回最大5フレームのチャンク単位で処理できる。READMEでは、生成器からVAEデコードとピクセル拡大を経ずlatent空間で接続し、軽量リファイナーの処理を生成中に始める用途を説明している。

## 目的・背景

- 低解像度で生成したH3動画のlatentを逐次アップサンプルし、動画生成とリファインを並行させる目的で公開されている。リファイナーの再構成負荷が減るという説明は作者の実験報告であり、独立検証済みの性能値ではない。

## 依存関係

- ComfyUIカスタムノードとして使う場合はComfyUIと本リポジトリが必要。モデル重みはHugging Faceのmodel.safetensorsとして別途配置する。READMEのDiffusersデコード例はDiffusers 0.43.0でテストしたとの記載がある。

## 実行条件

- ComfyUIではリポジトリをComfyUI/custom_nodes/H3-Causal-Upsampler/に配置し、重みをComfyUI/models/latent_upscale_models/H3-Causal-Upsampler/model.safetensorsに保存して再起動する。MiniMax H3 samplerのLATENT出力をノードのsamplesへ接続する。チャンク数は5がスループット向け、1がピークメモリ低減向けとREADMEに記載。1回の実行で1クリップを処理し、実行間で時間キャッシュをリセットする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/H3-Causal-Upsampler/へ配置する。2. Hugging Faceからmodel.safetensorsを取得し、指定のlatent_upscale_models/H3-Causal-Upsampler/フォルダへ置く。3. ComfyUIを再起動して「H3 Causal Upsampler (2x)」ノードを追加し、重みを選択する。4. MiniMax H3 samplerのLATENTをsamplesへ接続し、出力をリファイナーまたはH3 VAE decoderへ接続する。READMEは内蔵の「Load Latent Upscale Model」ノードを併用しないよう案内している。

## 変更履歴

- 2026-12-24: 初回登録
