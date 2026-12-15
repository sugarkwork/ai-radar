---
name: "TE-PK-Minimax-H3（MiniMax H3向けテキストエンコーダー投影・LoRA群）"
genre: "video-gen"
url: "https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3"
model: "Alissonerdx/TE-PK-Minimax-H3"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "重みの実用性・再現性は独立に確認していない。類似度・R²・検証結果は配布者の報告。投稿にあるQwen/Gemma各モデルの対応範囲は、配布ページの現行一覧と版・重みごとに照合が必要。"
downloads: 40795
likes: 181
created: "2026-11-26"
updated: "2026-12-07"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/SD_Tutorial/status/2126239954049413246"]
fetched_at: "2026-12-15T08:26:15Z"
---

# TE-PK-Minimax-H3（MiniMax H3向けテキストエンコーダー投影・LoRA群）

## 出来ること

- 配布ページは、Qwen系などのテキストエンコーダー出力をMiniMax H3向けに利用する投影・LoRA重みを掲載している。重みの種類や対象エンコーダーによって構成が異なり、テキスト専用とVision LoRA付きの別がある。類似度やR²などの値、および検証結果は配布者による報告で、独立に確認した性能ではない。

## 目的・背景

- 配布者は、異なるテキストエンコーダーをMiniMax H3のComfyUIワークフローで使うための事前作成済み重みとして説明している。個々の重みの学習・校正方法は配布ページの項目ごとに異なる。

## 収録ファイル

- 配布ページには、エンコーダー別の `.safetensors` 投影・LoRA重みが複数掲載されている。READMEのセットアップ例はQwen 3.5 9BとGemma 4のテキストエンコーダーファイル、および対応する `clip_projections` ファイルを例示する。対象の重みと組み合わせるエンコーダーは配布ページの表で確認する。

## 実行条件

- ComfyUIと作者の `ComfyUI-H3-Text-Encoders` カスタムノードが必要。作者READMEは導入時に依存関係を `pip install -r requirements.txt` で導入する手順を記載し、対応するモデルファイルをComfyUIの `models/text_encoders/` と `models/clip_projections/` に置く例を示している。必要なVRAM、全重みの実行条件は一律には記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者READMEの手順: (1) `ComfyUI/custom_nodes` で `git clone https://github.com/alisson-anjos/ComfyUI-H3-Text-Encoders.git` を実行し、リポジトリ内で `pip install -r requirements.txt` を実行する。(2) 対象エンコーダーと投影・LoRAファイルを指定ディレクトリに配置し、ComfyUIを再起動するか `R` キーで一覧を更新する。(3) ネイティブ形式のエンコーダーでは `Load CLIP` → `Plato's Key Patch CLIP (H3 Plug & Play)` → MiniMax H3の動画ノードに接続する。README例では `strength = 1.00`、`apply_to_pooled = False`。手順は作者の公開READMEに基づくもので、ここでは実機で再現していない。

## 変更履歴

- 2026-12-15: 初回登録
