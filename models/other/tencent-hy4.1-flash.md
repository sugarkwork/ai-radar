---
name: "Tencent Hy4.1 flash"
genre: "other"
url: "https://huggingface.co/tencent/Hy4.1-flash"
model: "tencent/Hy4.1-flash"
license: "other"
flags: ["unverified"]
risk_notes: "公式READMEのvLLM/SGLang起動例はINT4版に8 GPU並列を指定しているが、対象環境での必要VRAMや実行可否は未確認。Tencent Hy Licenseの具体的な利用条件はLICENSE本文の確認が必要。"
downloads: 6
likes: 188
created: "2026-12-22"
updated: "2026-12-24"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/_ryu15_/status/2135952956583456828"]
fetched_at: "2026-12-24T11:13:16.636624+00:00"
---

# Tencent Hy4.1 flash

## 出来ること

- Tencentの説明では、テキストと画像を入力してテキストを生成する指示追従モデル。総パラメータ数220B、トークンあたりの有効パラメータ数は約12B、コンテキスト長は最大1,048,576トークン。Tencentは日常業務、フロントエンド開発、PC操作の改善を主張している。

## 目的・背景

- Tencentは日常的な知識業務、フロントエンド開発、PC操作の性能向上を目的として説明している。OSWorld 2.1の成功率74.9%などの数値は提供元による報告で、独立検証ではない。READMEには、複数アプリ間の連携や専門的な業務ワークフローは改善途上とある。

## 収録ファイル

- Hugging Face上の`tencent/Hy4.1-flash`モデル配布。公式GitHub READMEは通常版とINT4版の配布先を案内している。

## 実行条件

- 公式READMEのローカル例はTransformers、PyTorch、Vision依存を含む指定ブランチ版Transformersを使用し、`device_map="auto"`で読み込む。公式READMEのvLLMおよびSGLang配備例はINT4モデルに8 GPU並列を指定する。必要VRAMや一般的な単体GPUでの実行可否は記載から確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEにはTransformersで`AutoProcessor`と`AutoModelForImageTextToText`を使って画像・テキスト入力から生成する例がある。API利用はvLLM等でサーバーを起動し、OpenAI互換エンドポイントへ接続する手順が掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
