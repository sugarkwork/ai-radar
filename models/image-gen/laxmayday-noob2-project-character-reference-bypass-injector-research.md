---
name: "Anima V7 Native Context 1024 E2"
genre: "image-gen"
url: "https://huggingface.co/LAXMAYDAY/NOOB2-Project-Character-Reference-Bypass-Injector-Research"
model: "LAXMAYDAY/NOOB2-Project-Character-Reference-Bypass-Injector-Research"
license: "other"
flags: ["unverified"]
risk_notes: "投稿では2枚の参照画像の役割をプロンプトで指定すると説明されていますが、READMEは固定役割なし・入力順で扱うと記載しています。配布ファイルは利用条件への同意後にアクセス可能で、ライセンス表示はmixed-licenseです。個別の利用条件・各ファイルへの適用範囲はこの確認では確定できません。"
downloads: 0
likes: 128
created: "2026-07-20"
updated: "2026-09-14"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mapte_fireball/status/2126284640956952763"]
fetched_at: "2027-01-01T10:54:10Z"
---

# Anima V7 Native Context 1024 E2

## 出来ること

- 配布者のREADMEによると、単一のAnima拡散チェックポイントで通常のテキスト画像生成、1枚参照、順序付き2枚参照による生成、マスクレス編集に対応。1024版の案内プリセットは1024×1024、20 steps、CFG 3.5、flow shift 5.0。READMEは参照画像によるキャラクター同一性や複数参照の厳密な役割分け、局所編集に限界があり、マスクレス編集で指定範囲より広く変化する場合があると記載。

## 目的・背景

- NOOB2 Projectの実験的研究リリース。READMEでは、外部LoRA・adapter・IP-Adapter・ControlNet・実行時マスクを使わず、Animaのネイティブ参照経路で画像条件付けを行う構成と説明されています。

## 収録ファイル

- README記載の1024版チェックポイントは `anima-native-context-v7-1024-e2.safetensors`、4,303,082,856 bytes。ComfyUI用ノードの7.0.2パッケージ、ワークフローおよび検証資料への案内もあります。

## 実行条件

- READMEの手順ではComfyUIと、その起動に使うPython環境が必要です。追加の重みとして標準Anima Qwen encoderとVAEを配置する記載があります。1024推論ではチェックポイントを選び、幅・高さ・参照画像の最大面積を更新する必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのComfyUI quick startに従い、V7 7.0.2のカスタムノードを `ComfyUI/custom_nodes/` に展開し、同じPython環境で `requirements.txt` をインストール。1024版チェックポイントを `ComfyUI/models/diffusion_models/` に、Anima Qwen encoderを `ComfyUI/models/text_encoders/` に、VAEを `ComfyUI/models/vae/` に置き、ComfyUIを再起動してV7ワークフローを使用します。既存ワークフローの初期値は512用のため、1024用の幅・高さ・参照最大面積に変更する旨がREADMEにあります。

## 変更履歴

- 2027-01-01: 初回登録
