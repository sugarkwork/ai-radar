---
name: "MiniMax-H3 Singularity V3"
genre: "video-gen"
url: "https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3"
model: "DataifyResearch/Minimax-h3_Singularity_V3"
license: "MiniMax H3 Community License Agreementの地域・用途制限およびAcceptable Use Policyに従う。"
downloads: 120440
likes: 137
created: "2026-12-19"
updated: "2026-12-20"
flags: ["unverified"]
risk_notes: "モデルカードの比較評価は作者が6組の動画をGemini 4 Hydrogenで採点したもの。作者は参照細部の保持と時間的安定性ではベースラインが上回ったと記載している。投稿者が述べる公式 Case 01を2段の5秒生成とExtender 22fでつなぐ手順、および8GB GPUでの動作はモデルカードでは確認できず、実用性・再現性は未確認。利用・再配布にはMiniMax H3 Community License Agreementの地域・用途制限およびAcceptable Use Policyが適用される。"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hiwise_aigc/status/2134595157731492320"]
fetched_at: "2026-12-21T01:59:12Z"
---

# MiniMax-H3 Singularity V3

## 出来ること

- MiniMax-H3を基にした画像条件付き動画生成モデル。モデルカードは、動き、映像の質感、複数参照画像、音声参照との互換性を意図した調整内容として説明している。これらは配布者の説明であり、独立検証済みの性能を意味しない。

## 目的・背景

- 配布者はMiniMax H3 Ref2VAのファインチューニングとFL2VAから選択したウェイトのマージで開発したと説明している。

## 収録ファイル

- モデルカードには比較用の動画、参照画像、プロンプトへのリンクがあり、個別スコアはscores.csv、動画・参照の一覧はcases.csvにあると記載されている。

## 実行条件

- MiniMax-H3 ref2vaに対応するComfyUIワークフローでの利用案内がある。必要VRAM、OS、具体的な依存バージョンはモデルカードで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルを読み込んだ後、タスクに応じてプロンプト、参照画像、参照音声を接続し、プロンプト内の参照番号と対応させる。単一ショットでは連続した動作とカメラ移動を、複数ショットでは時系列のショット説明を記述する。複数人物は識別子、外見、相対位置、動作を分けて書く。パラメータ比較時は参照入力、プロンプト、seed、フレーム数、sampler設定を固定する。以上はモデルカード記載の手順。

## 変更履歴

- 2026-12-21: 初回登録
