---
name: "DeepSeek-V3"
genre: "other"
url: "https://huggingface.co/deepseek-ai/DeepSeek-V3"
model: "deepseek-ai/DeepSeek-V3"
license: "DeepSeek Model License。公式READMEはDeepSeek-V3系列（Base/Chat）の商用利用を認めています。コードリポジトリのMIT Licenseとは別です。"
flags: ["unverified"]
risk_notes: "投稿の「未公開リーク」は公式の公開配布ページと整合しません。「SWE-bench上位1%」は公式READMEで確認できず、READMEのSWE Verified欄は42.0です。投稿の14.8Mダウンロード、GGUF配布、一般消費者向けワークステーションでの実行可能性も指定ページ・公式READMEでは確認できません。公式のベンチマーク値は作成者による報告で、独立実測ではありません。"
downloads: 1064279
likes: 4090
created: "2024-12-25"
updated: "2025-03-27"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Forhanix/status/2124873516948353213"]
fetched_at: "2026-12-27T13:47:18Z"
---

# DeepSeek-V3

## 出来ること

- DeepSeek-V3はテキスト生成モデルです。公式READMEはローカル推論の方法としてDeepSeek-Infer Demo、SGLang、LMDeploy、TensorRT-LLM、vLLM、LightLLMを案内しています。公式評価表には複数のベンチマーク結果が掲載されています。

## 目的・背景

- DeepSeek-AIはMixture-of-Experts構成、Multi-head Latent Attention、DeepSeekMoE、補助損失なしの負荷分散、Multi-Token Predictionを採用したモデルと説明しています。性能・効率に関する評価は公式資料に記載された作成者の報告です。

## 収録ファイル

- Hugging Faceの指定ページでモデル重みを配布しています。公式READMEはモデルの総パラメータ数を671B、活性化パラメータ数を37Bとし、Hugging Face上のモデル総サイズにはMTPモジュールの重みも含まれると説明しています。重み資料はFP8形式とMTPモジュールを扱っています。

## 実行条件

- 公式READMEのDeepSeek-Infer DemoはLinuxとPython 3.10を指定し、MacとWindowsは非対応と記載しています。デモの依存関係にはPyTorch 2.4.1、Triton 3.0.0、Transformers 4.46.3、safetensors 0.4.5が記載されています。vLLMなど別の推論環境も案内されています。必要なGPUメモリ量は資料の記載から一律には確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging FaceページにはTransformersのpipelineを使う例があります。公式READMEのデモ手順は、重みを取得し、inferenceの依存関係を導入し、重みを変換してからtorchrunで実行する流れです。READMEの分散実行例は2ノード、各8プロセスです。

## 変更履歴

- 2026-12-27: 初回登録
