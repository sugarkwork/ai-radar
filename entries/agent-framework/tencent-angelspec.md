---
name: "AngelSpec"
genre: "agent-framework"
url: "https://github.com/Tencent/AngelSpec"
repo: "Tencent/AngelSpec"
license: "unknown"
stars: 303
language: "Python"
created: "2026-07-23"
updated: "2026-11-26"
forks: 31
open_issues: 6
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 4722
archived: false
flags: ["unverified"]
risk_notes: "ライセンスのAPI上の値はunknown。READMEにはAngelSpec Licenseの表示とLICENSEへのリンクがあるが、ライセンス条件の詳細はこの資料だけでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/NFT_Chen/status/2125888633454608800"]
fetched_at: "2026-11-26T12:16:33.537820+00:00"
---

# AngelSpec

> 出典の確認日時: 2026-11-26 12:15 UTC ～ 2026-11-26 12:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- MTP、DFly2、DFly、DFlash、DFlare、Eagle3、DSparkのドラフトモデルを共通の学習パイプラインで訓練する。READMEでは、構成可能な損失関数、文書境界を保つ系列パッキング、学習中のオンライン評価などを機能として挙げている。DFly2については、対象モデルの疎なKVキャッシュとtop-k選択を共有する方式と、その設計上の特徴を説明している。

## 目的・背景

- 投機的デコード用ドラフトモデルの学習を統合するTorchネイティブのフレームワーク。READMEによると、AngelSpecおよびDFly2の技術レポートに掲載されたドラフターの訓練に使われ、学習時の推論と最適化を別々のGPUワーカー群で実行する。

## 依存関係

- Quick Startでは、vLLMバックエンド付きのAngelSpecと `mooncake-transfer-engine` のインストールを案内している。conda環境構築スクリプトはMooncakeもインストールすると説明されている。バックエンドとしてvLLMまたはSGLangを選ぶ例がある。

## 実行条件

- READMEの単一ノード例は8 GPU（推論4、学習4）を使用する。CUDA 12.xホストでは、PyPI既定のtorch/vLLMホイールがCUDA 13向けでCUDA 12ドライバーではロードできないため、CUDAに合ったホイールを先にインストールするよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`pip install -e ".[vllm]"`、`pip install mooncake-transfer-engine` を実行し、`./examples/qwen3-8b-dfly/run.sh` を起動する。設定は `./examples/qwen3-8b-dfly/run.sh training.learning_rate=5e-5 training.num_train_steps=500` のようにCLI引数で上書きできる。

## 変更履歴

- 2026-12-05: 初回登録
