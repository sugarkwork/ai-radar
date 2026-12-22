---
name: "Perplexity Hydra 1 Flash"
genre: "coding-agent"
url: "https://huggingface.co/perplexity-ai/hydra-1-flash"
model: "perplexity-ai/hydra-1-flash"
license: "mit"
flags: ["unverified"]
risk_notes: "WANDRとVals AIのスコア・順位・費用比較はモデルカードに記載された提供者側の説明です。この確認では評価条件や独立した結果を照合していません。モデルカードのMIT表記はモデルに関するもの、HydraリポジトリのREADMEのApache-2.0表記はCLIに関するもので、対象が異なります。"
downloads: 1348
likes: 284
created: "2026-12-15"
updated: "2026-12-16"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134213275793473706"]
fetched_at: "2026-12-22T10:06:07.505272+00:00"
---

# Perplexity Hydra 1 Flash

## 出来ること

- モデルカードは、Hydra 1 Flashを単一エージェントおよび複数エージェントによるウェブ調査向けのモデルと説明しています。HydraのCLIと組み合わせ、複数のpeerがメッセージボードを共有して非同期に協調する構成が記載されています。WANDRなどの評価値は提供者の報告です。

## 目的・背景

- モデルカードによると、GLM-5.3-Flashを基に大規模な非同期強化学習で後学習したモデルです。カードには321BパラメータのMoE、288 expert中8 active、merged FP8-GPTQ weightsと記載されています。

## 収録ファイル

- モデルカードの配布形式はmerged FP8-GPTQ量子化重みとされています。

## 実行条件

- 公式READMEはHydra CLIの導入要件としてmacOSまたはLinux上のRust 1.95+を記載しています。推論にはPerplexity APIキーを使う例があり、API呼び出しに料金が発生する場合があります。公式READMEは、対応するOpenAI互換Chat Completions推論先の利用や、ローカル推論エンジンとしてvLLMまたはSGLangを使う方法にも言及しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順例：`cargo install --locked --git https://github.com/perplexityai/hydra.git hydra-harness`でCLIを導入し、`PERPLEXITY_API_KEY`を設定してから、`hydra chat --model perplexity/hydra-1-flash --peers 4 --allow-shell`を実行します。READMEは`--allow-shell`でエージェントに実行者の権限でコマンド実行を許すと説明し、隔離環境の利用を推奨しています。

## 変更履歴

- 2026-12-22: 初回登録
