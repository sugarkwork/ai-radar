---
name: "GLM-5.3"
genre: "coding-agent"
url: "https://huggingface.co/zai-org/GLM-5.3"
model: "zai-org/GLM-5.3"
license: "other"
flags: ["unverified"]
risk_notes: "投稿記事のRTX 5060 Ti 16GB×2環境での検証対象は、GLM-5.3ではなく別モデルのリストです。記事の速度・VRAM等の実測値をGLM-5.3の結果として扱わないでください。"
downloads: 681150
likes: 2668
created: "2026-08-25"
updated: "2026-10-14"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:13:20Z"
---

# GLM-5.3

## 出来ること

- テキスト生成を行うオープンウェイトモデル。モデルカードでは複雑なコーディングや長期タスク向けの性能を説明し、複数のベンチマーク結果を掲載しています。これらの性能説明・数値は提供者による報告です。

## 目的・背景

- モデルカードによると、GLM-5.3はGLM-5.2と同じベースモデルを使用し、差分はポストトレーニングによるものです。

## 収録ファイル

- Hugging Faceのモデルリポジトリにモデルカードとファイルが公開されています。リポジトリ上のファイル構成・容量はこの記録では詳述していません。

## 実行条件

- モデルカードにTransformers、vLLM、SGLang、Docker Model Runnerの利用例があります。必要なGPUメモリや、投稿者が紹介した別モデル群と同等の機材で動作するかは、ここで確認した資料からは確定できません。

対応言語: モデルカードの表示上、EnglishおよびChinese。これはページ上の言語タグであり、他言語の対応範囲を網羅的に確定する情報ではない。（出典: https://huggingface.co/zai-org/GLM-5.3）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはTransformersのpipelineおよびAutoTokenizer/AutoModelForCausalLMによる生成例、vLLMでのサーバー起動例、Docker Model Runnerでの実行例があります。

## 変更履歴

- 2026-12-27: 初回登録
