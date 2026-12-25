---
name: "Kimodo Qwen3-0.6B Text Encoder Adapter"
genre: "3d-motion"
url: "https://huggingface.co/ubaada/kimodo-qwen3-0.6b-adapter"
model: "ubaada/kimodo-qwen3-0.6b-adapter"
license: "apache-2.0"
downloads: 0
likes: 16
created: "2026-12-18"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "VRAM 2.43 GB、64件の評価結果、一般的な人型リグへの自動リターゲット対応はいずれも配布者の記述。こちらで実行・独立検証していない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136329573746786745"]
fetched_at: "2026-12-25T13:50:29.551182+00:00"
---

# Kimodo Qwen3-0.6B Text Encoder Adapter

## 出来ること

- NVIDIA KimodoのテキストエンコーダーをQwen3-Embedding-0.6Bとこのアダプターに置き換え、英語の動作指示から人型3Dキャラクターのモーションを生成する。READMEには、リグ付きGLBに生成モーションを適用してアニメーション付きGLBを書き出す例がある。モーションを一度生成してファイルに保存し、複数キャラクターへ適用する手順も記載されている。これらは配布者の説明・手順で、動作や品質の独立確認はしていない。

## 目的・背景

- 配布者は、Kimodo標準のLlama-3-8BテキストエンコーダーをQwen3-Embedding-0.6Bベースのエンコーダーに置換し、Kimodoのモーションモデルを再学習せずに使用する目的と説明している。配布者の64プロンプト評価では合計VRAMを約17.2 GBから2.43 GBへ減らしたとしている。数値と品質評価は配布者による報告。

## 収録ファイル

- Hugging Faceモデルカードでは、アダプターの配布ページとして案内されている。関連する作者公式GitHub READMEには、`adapter.safetensors`、`config.json`を含むアダプターの利用方法と、推論・リターゲット用スクリプト`kimodo_glb.py`が記載されている。

## 実行条件

- READMEの手順はNVIDIA CUDA GPUを使う構成で、Qwenのベースモデル、Kimodo、Python依存パッケージを別途取得・導入する。入力キャラクターには動かせるスケルトンを持つGLBが必要。スケルトン認識が合わない場合はbone mapを指定できるとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README記載例: `python kimodo_glb.py animate --glb my_character.glb --prompt "A person waves hello." --out waving.glb --quant q4`。モーションの再利用は、`python kimodo_glb.py generate --prompt "A person walks forward confidently." --out walk.npz --quant q4`で保存し、`python kimodo_glb.py bake --glb my_character.glb --clip walk.npz --out my_character_walking.glb`でキャラクターへ適用する。複数の`--clip`指定や、認識されない骨向けの`--bone-map map.json`もREADMEに案内されている。

## 変更履歴

- 2026-12-25: 初回登録
