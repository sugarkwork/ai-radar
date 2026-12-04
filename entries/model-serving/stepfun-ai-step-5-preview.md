---
name: "Step 5 Preview"
genre: "model-serving"
url: "https://github.com/stepfun-ai/Step-5-Preview"
repo: "stepfun-ai/Step-5-Preview"
license: "unknown"
stars: 101
language: "unknown"
created: "2026-10-12"
updated: "2026-11-09"
forks: 1
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 25
size_kb: 703
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが明記されておらず、measuredでもunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2120509429976379594"]
fetched_at: "2026-12-03T08:18:21.746464+00:00"
---

# Step 5 Preview

## 出来ること

- Step 5 Preview は、テキストと画像を入力し、テキストを出力するモデルとして記載されている。長いコンテキストを使った推論やツール利用、コードベースをまたぐソフトウェア開発、文書・図表・画像・動画の分析などがREADMEで説明されている。動画入力は紹介文に記載がある一方、仕様表の入力欄にはテキストと画像のみ記載されている。

## 目的・背景

- StepFunは、ソフトウェア開発、長時間のエージェント実行、専門的な知識作業、金融分析を対象にしたモデルとして紹介している。README記載の性能評価は作者側の説明であり、ここでは独立検証を示すものではない。

## 依存関係

- 配備例ではvLLMまたはSGLangによるOpenAI互換API提供、もしくはTransformersによるオフライン生成を案内している。記載の配備構成はFP8またはBF16チェックポイントと、B300またはH200 GPUノードを使う。

## 実行条件

- READMEの配備構成例は、vLLMのFP8で4基のB300または8基のH200、BF16で8基のB300または16基のH200を指定している。Transformersの例はFP8で8基のH200、BF16で16基のH200、SGLangの例はFP8で4基のB300または8基のH200。実際のメモリ要件、利用可能なコンテキスト長、同時実行数はチェックポイント、推論フレームワーク、KVキャッシュ割当てにより変わるとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのvLLM例では、`vllm/vllm-openai:step-5-preview` イメージを取得してGPU有効のコンテナを起動し、コンテナ内で `vllm serve stepfun-ai/Step-5-Preview` を実行する。例ではAPIポート18000、モデル名 `step5` を設定する。チェックポイントに認証が必要な場合は、サーバー起動前に `hf auth login` を行う手順が示されている。

## 変更履歴

- 2026-12-04: 初回登録
