---
name: "Alloy-161M-Base-Preview"
genre: "other"
url: "https://huggingface.co/Lantern-Field/Alloy-161M-Base-Preview"
model: "Lantern-Field/Alloy-161M-Base-Preview"
license: "apache-2.0"
downloads: 159
likes: 0
created: "2026-12-26"
updated: "2026-12-28"
flags: ["unverified"]
risk_notes: "対象のHugging Faceモデルカードは取得できず、配布重みの内容やモデル固有の推論例・評価結果は確認できていない。GitHub READMEは、公開スコアや学習コストとの一致を保証しないと説明している。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138252271599112390"]
fetched_at: "2026-12-31T12:30:20Z"
---

# Alloy-161M-Base-Preview

## 出来ること

- 公式READMEによると、Alloyの構成を使った言語モデルの学習、構成の変更、Hugging Face Transformers向けのエクスポートと推論ができる。READMEには161M構成の学習例と、エクスポート済みモデルをTransformersから読み込んで生成する例がある。

## 目的・背景

- 作者は、再帰メモリ、ゲート付き畳み込み、注意機構を組み合わせた実験的な言語モデル構成として紹介している。READMEでは、リポジトリで行える独立した学習と、元のプレビュー作成時に使われた学習パイプラインを区別している。

## 収録ファイル

- 公式READMEに記載されたリポジトリには、モデル実装、67M・161Mの設定、学習・データ準備・エクスポート・サンプリング用スクリプト、portable推論コード、依存パッケージ一覧、テストが含まれる。

## 実行条件

- READMEの記載ではPython 3.11以降とPyTorchが必要。NVIDIA GPUではLinux、CUDA対応PyTorch、および対応するTritonパッケージを使う。CPU経路は標準PyTorch演算を使う。READMEのTransformers推論例はバージョン4.57.6を示し、カスタムコードを有効にする前にportable内のPythonファイルを確認するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEでは、仮想環境で依存関係を導入し、設定ファイルを指定して学習する流れを案内している。学習データはUTF-8テキストまたはJSON Linesで準備できる。エクスポート後はAutoTokenizerとAutoModelForCausalLMで読み込み、generateで推論する例がある。README記載の例であり、このモデル固有の実機動作は確認していない。

## 変更履歴

- 2026-12-31: 初回登録
