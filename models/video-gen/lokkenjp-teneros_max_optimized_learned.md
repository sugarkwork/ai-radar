---
name: "ErosMax v1 Ref2VA Orthfix · Learned v2d"
genre: "video-gen"
url: "https://huggingface.co/LokkenJP/TenEros_Max_optimized_learned"
model: "LokkenJP/TenEros_Max_optimized_learned"
license: "other"
downloads: 314001
likes: 207
created: "2026-08-29"
updated: "2026-12-30"
flags: ["unverified"]
risk_notes: "投稿が案内するGitHubワークフローと、この配布元READMEのサンプルワークフローは別資料です。モデル差し替えだけでそのまま利用できることは資料から確認できません。配布元は、このモデルが成人向けの明示的コンテンツを生成できると記載しています。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/sep_is_heim/status/2125868424111042660"]
fetched_at: "2026-12-31T03:08:28Z"
---

# ErosMax v1 Ref2VA Orthfix · Learned v2d

## 出来ること

- モデルカードによると、TenStripのErosMax v1 Ref2VA Orthfixを元に量子化したtransformerで、テキスト、開始画像、参照メディアを使った動画・音声生成に対応する。HQ、Ultra、Compact、Microの4種類が掲載されている。

## 目的・背景

- 作者は、BF16 transformerのレイヤー出力を再現するよう4種類の重みを調整したと説明している。ComfyUI向けの量子化モデルとして配布されている。

## 収録ファイル

- README記載のチェックポイントはHQ（17.92 GB）、Ultra（22.89 GB）、Compact（13.99 GB）、Micro（9.995 GB）。推論にはtransformerを1つ選ぶ。テキストエンコーダー、VAE、アップスケーラーなどは別途必要。

## 実行条件

- 配布元の手順ではComfyUIへの配置とサンプルワークフローの読み込み、Lokken VideoTools 2.0.1以降、グラフに記載されたノードとコンパニオンファイルが案内されている。ComfyUIとComfy Kitchenの互換性条件はワークフロー別に確認が必要で、MicroにはW3A8/W5A8対応も必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元READMEの手順では、transformerを `ComfyUI/models/diffusion_models/`、H3テキストエンコーダーを `ComfyUI/models/text_encoders/` に置き、配布元のサンプルワークフローJSONをComfyUIに読み込む。異なるtierやローカルファイル名を使う場合はローダーを変更する。

## 変更履歴

- 2026-12-31: 初回登録
