---
name: "SANA-Video 2.5"
genre: "video-gen"
url: "https://huggingface.co/Efficient-Large-Model/SANA-Video_2.5"
model: "Efficient-Large-Model/SANA-Video_2.5"
license: "apache-2.0"
downloads: 153303
likes: 66
created: "2026-11-30"
updated: "2026-12-24"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2131296564375392284"]
fetched_at: "2026-12-27T20:18:24Z"
---

# SANA-Video 2.5

## 出来ること

- 公式モデルカードによると、テキストから5・10・15秒、1344×768・24 FPSの動画と32 kHzステレオ音声を生成する。映像と音声を一度に生成し、台詞、効果音、環境音、音楽を含められる。複数ショットの指示にも対応する。これらはモデル提供者の説明であり、独立した実機検証ではない。

## 目的・背景

- SANA-Video 2.5は16Bパラメータの音声付き動画生成モデル。公式カードでは研究・評価・創作向けとし、事実の証拠作成、実在人物の特定・なりすまし、高影響の自動判断などを用途として想定していないと説明している。

## 収録ファイル

- 公式モデルカードにはBF16の基礎モデルとfew-stepモデル、Qwen3-VL-4B-Instructテキストエンコーダー、設定ファイル、few-step蒸留用のLTX→MiniMax-H3アダプターが記載されている。通常の動画生成にアダプターは不要。推論コードは初回利用時にLTX-2.5動画VAEとMiniMax-H3音声VAEを各リポジトリから取得する。各コンポーネントのライセンスは個別条件を確認すること。

## 実行条件

- 公式の推論手順はNVlabs/Sanaのリポジトリを利用し、環境セットアップ後にPythonスクリプトを実行する。モデルカードの速度例はGB200上の計測として記載されており、他のGPUで同じ速度になるとは限らない。

対応言語: 音声台詞について公式カードに英語・中国語と記載。入力プロンプト全般の自然言語対応範囲は明確に限定されていない。（出典: https://huggingface.co/Efficient-Large-Model/SANA-Video_2.5）
日本語対応: 音声台詞の日本語対応は公式カードに記載がなく不明。入力プロンプト自体の日本語対応も確認できない。（出典: https://huggingface.co/Efficient-Large-Model/SANA-Video_2.5）

## 使い方

- 公式例ではNVlabs/Sanaを取得して`environment_setup.sh sana`を実行し、`inference_video_scripts/inference_sana_video25.py`を設定ファイルとともに起動する。few-stepモデルは`--fewstep`を指定し、`--steps 8`または`4`、`--duration 5|10|15`で設定する。プロンプトはショット説明、`overall_soundscape`、`non_diegetic_music`の順で記述する。短い未構造化プロンプトは既定でQwen LLMが書き換える。

## 変更履歴

- 2026-12-27: 初回登録
