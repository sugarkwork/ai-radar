---
name: "Denoising Predictive Coding (DPC)"
genre: "other"
url: "https://github.com/kdwonn/DPC"
repo: "kdwonn/DPC"
license: "unknown"
stars: 13
language: "Python"
created: "2026-12-01"
updated: "2026-12-07"
forks: 0
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 69661
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能比較は作者側の報告で、ここでは独立実測していない。GPU・ドライバーによってFlashAttention-4が動作しない場合があり、READMEはFlexAttentionへの切替手順を案内している。README記載の外部データ、重み、チェックポイントやGPU環境を用いた実行確認はしていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2130308922057929120"]
fetched_at: "2026-12-29T02:28:06.946910+00:00"
---

# Denoising Predictive Coding (DPC)

## 出来ること

- 動画から学習した潜在表現を使い、過去の観測と行動をもとに未来を予測する世界モデルのコードと学習レシピを提供する。READMEではWaymoの予測、RECONの計画、ロボットデータで学習したDPC-WAMを扱い、チェックポイントの取得とPythonでのモデル読み込み例も掲載している。性能の比較値はREADMEに記載された作者側の報告。

## 目的・背景

- READMEの説明では、DPCはデノイジング損失を使って将来の潜在表現を過去の表現から予測し、予測タスクと一緒に表現を学習する方式。ノイズを加えたターゲット側の潜在表現はdetachし、損失勾配がクリーンな過去フレーム側を通ってエンコーダへ戻る構成としている。

## 依存関係

- README記載のセットアップはPython 3.12とuvを使用。uvの`ada`グループはTorch 2.7（CUDA 12.6）、robosuite、robocasaを含み、`b200`グループはTorch 2.13とtorchcodecを含む。DINOv3重みが全用途で必要とされ、タスクに応じてデータセット、チェックポイント、umT5-XXL埋め込み等も必要。

## 実行条件

- READMEではリポジトリのルートから実行し、`.env`に絶対パスを設定する手順を案内している。チェックポイントはHugging Faceの`kdwon/DPC`から取得し、フォルダ名を維持して`CKPT_DIR`配下に置く。FlashAttention-4がGPUまたはドライバーで動作しない場合は、学習時に`model.use_fa4=false`、評価時に`DPC_USE_FA4=0`を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのモデル読み込み例では、まずPython 3.12とuvで環境を用意し、`.env`に`CKPT_DIR`と`DINOV3_DIR`等の必要パスを設定する。次にHugging Face CLIで必要なチェックポイントを取得し、README掲載のPython例で設定を読み込み、`instantiate`、`load_state_dict`、`eval()`を実行する。Waymoの学習・評価では、README掲載のデータ変換および` scripts/launch/waymo.sh`、`scripts/launch/eval_waymo.sh`を使う。

## 変更履歴

- 2026-12-29: 初回登録
