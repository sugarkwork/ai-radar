---
name: "SGLang"
genre: "model-serving"
url: "https://github.com/sgl-project/sglang"
repo: "sgl-project/sglang"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の「ほぼゼロコストで始められる」という主張はREADMEでは確認できません。実際の費用や環境ごとの実用性は未確認です。"
stars: 40091
forks: 11831
open_issues: 9506
size_kb: 671982
language: "Python"
created: "2024-01-08"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wkh_ai/status/2135198953545347394"]
fetched_at: "2026-12-22T04:00:55.746469+00:00"
---

# SGLang

## 出来ること

- 公式READMEでは、SGLangを大規模言語モデル、視覚言語モデル、拡散モデル向けの推論フレームワークと説明しています。エージェント向けワークロード、大規模サービング、RLロールアウト向けに最適化されているとの説明もあります。

## 目的・背景

- 投稿者は、SGLangをAI Agent向け基盤に使うオープンソースプロジェクトの一つとして紹介し、「複雑なAgentタスク向けの高性能推論フレームワーク」と述べています。これは投稿者の説明です。

## 依存関係

- READMEには、Python環境での導入方法とDockerイメージを使う方法が記載されています。uvでの導入例はPyPIからPyTorchのCUDA 13.2ビルドを取得する一方、SGLangはCUDA 13.4でビルド・テストされていると説明されています。環境に合った導入条件は公式インストールガイドで確認してください。

## 実行条件

- READMEはNVIDIA、AMD、Google TPU、Intel GPU/CPU、Apple Silicon、Huawei Ascend、Moore Threadsのハードウェア対応を列挙しています。個別のモデルとハードウェアの互換性、必要な環境条件はCookbookやプラットフォーム別ガイドを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEにあるDockerでの導入例は `docker pull lmsysorg/sglang:latest` です。Python環境でuvを使う例は `uv pip install --prerelease=allow sglang` です。導入後は公式QuickstartまたはCookbookでモデルと起動コマンドを確認します。

## 変更履歴

- 2026-12-22: 初回登録
