---
name: "Apex-Qwen4-35B-A3B"
genre: "coding-agent"
url: "https://huggingface.co/unreal36/Apex-Qwen4-35B-A3B"
model: "unreal36/Apex-Qwen4-35B-A3B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "RTX 5090での最大776.9 tok/s、ベンチマーク結果、学習・再現性に関する記述は作者が公開した報告であり、独立した実測ではありません。モデルカードは評価スクリプトの誤りやベンチマーク選定との重複を訂正・開示しており、更新後の比較でも一部の信頼区間はゼロ差をまたぎます。実用環境での性能は未確認です。"
downloads: 117
likes: 2
created: "2026-12-16"
updated: "2026-12-16"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133325742935277987"]
fetched_at: "2026-12-25T14:12:02Z"
---

# Apex-Qwen4-35B-A3B

## 出来ること

- Qwen4-35B-A3Bをベースに作者が追加学習した、画像入力対応のモデル。モデルカードにはBF16重みのほか、RTX 50系向けBasalt MXFP8/NVFP4、FP8、GGUF、Apple Silicon向けMLX形式が案内されています。作者はカスタムDFlash 2推測デコーダーと各種評価結果も公開しています。

## 目的・背景

- 作者は、Qwen4の視覚と言語の学習後に生じた評価性能の変化を調整し、モデルに合わせたDFlash 2を用意する目的で開発したと説明しています。モデルカードには評価スクリプトの不備やベンチマーク選定との重複を見つけて訂正した経緯も記載されています。効果や速度は作者の報告で、独立検証済みではありません。

## 収録ファイル

- Hugging Faceの対象モデルリポジトリにBF16 safetensorsがあり、モデルカードから量子化モデルや補助ファイルの配布先へ案内されています。作者のGitHubリポジトリには学習・評価・マージ・DFlash 2関連のスクリプト、評価JSON、依存パッケージ一覧があるとREADMEに記載されています。

## 実行条件

- 形式により必要環境が異なります。作者の案内ではBasalt MXFP8版はRTX 5090 32GB、NVFP4版は対応する24～32GBのBlackwell GPU、FP8/BF16版は大容量GPU環境、MLX版はApple Siliconを想定しています。モデルカードにはTransformers、vLLM、SGLang等の利用例があります。VRAMや速度はコンテキスト長・設定などにも依存し、作者記載の目安が他環境で再現するかは未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例ではTransformersでAutoProcessorとAutoModelForMultimodalLMを読み込みます。Basalt版では、配布された.basaltファイルを指定して `basalt serve --model Apex-Qwen4-35B-A3B-MXFP8.basalt` を実行する例があります。形式ごとの追加手順やコマンドはモデルカードを参照してください。

## 変更履歴

- 2026-12-25: 初回登録
