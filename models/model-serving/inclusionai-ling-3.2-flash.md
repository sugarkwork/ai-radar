---
name: "Ling-3.2-flash"
genre: "model-serving"
url: "https://huggingface.co/inclusionAI/Ling-3.2-flash"
model: "inclusionAI/Ling-3.2-flash"
license: "mit"
flags: ["unverified"]
risk_notes: "ベンチマーク値と性能評価は配布者のモデルカード記載。独立した再現性・実用性能は未確認。1Mトークン構成の推奨環境として大容量GPU複数枚が示されている。"
downloads: 4777
likes: 337
created: "2026-12-07"
updated: "2026-12-08"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:19:55Z"
---

# Ling-3.2-flash

## 出来ること

- 配布者によると、テキスト・画像・動画を入力できるネイティブマルチモーダルMoEモデルで、総パラメータ数560B、トークンあたりの有効パラメータ数25B、コンテキスト長は最大1Mトークン。配布者はコーディング、科学ワークフロー、文書処理のベンチマーク結果も報告しているが、独立実測としては確認していない。

## 目的・背景

- inclusionAIが公開したマルチモーダルモデル。モデルカードは既存コードベースの複数段階のエンジニアリング作業、科学ワークフロー、長文書処理などの評価結果を紹介している。

## 収録ファイル

- Hugging Faceの公式リポジトリにモデルカードとモデルファイルがあり、ページにはSafetensors、BF16・F32・F8_E4M3のテンソル形式が記載されている。

## 実行条件

- 公式手順はSGLangまたはvLLMを使用し、trust-remote-codeを指定する。1MコンテキストのSGLang推奨構成は、H20-3e/H200級141GB GPU 8基、またはB300/GB300の4GPUノード。80GBカードの場合もtensor parallelism 8が案内されている。モデルの実動作は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードにはSGLangとvLLMによるサーバー起動例、OpenAI互換のchat completionsリクエスト例がある。SGLangでは公式Dockerイメージを取得し、model-pathにinclusionAI/Ling-3.2-flashを指定して起動する。画像入力はimage_url、動画入力はvideo_url形式のメッセージとして送る例が記載されている。1MコンテキストにはYaRN設定を含む起動例が示されている。

## 変更履歴

- 2026-12-15: 初回登録
