---
name: "Duo"
genre: "video-gen"
url: "https://github.com/inclusionAI/Duo"
repo: "inclusionAI/Duo"
license: "Apache-2.0"
stars: 276
language: "Python"
created: "2026-11-06"
updated: "2026-12-03"
forks: 26
open_issues: 2
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 23804
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能について独立した実機検証は未実施。README自身を手順の出典とする未検証のナレッジ記事。実用性・再現性は未確認。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/Machinedelusion/status/2121327991569420697"]
fetched_at: "2026-12-12T09:54:14.682585+00:00"
---

# Duo

## 出来ること

- Duo v1は、音声・映像の会話を扱う研究者向けプレビュー版。READMEによると、オフラインパイプラインではユーザーの録画映像とASRテキストをIntentに入力し、その状態をRealizationに渡して応答メディアを生成する。READMEは、リアルタイムのオンライン配信には別途vLLM-OmniまたはSGLang-Omniのブランチを案内している。X投稿はライブ通話や発話への割り込みに言及しているが、READMEのオフライン手順でその体験を確認したものではない。

## 目的・背景

- READMEはDuoを、知能と物理的現実を同等に扱うReciprocal World Modelとして説明する。連続的な相互作用の推論と参加判断、IntentとRealization間の時間軸に沿った同期、両モジュールのdual rollout distillationを技術設計として挙げる。これらはREADMEの説明であり、独立評価ではない。

## 依存関係

- README記載: Linux、Python 3.10以上、PATH上のFFmpeg/FFprobe、CUDA GPU 2基、選択したチェックポイントに十分なGPUメモリ。参照オフライン環境では、qwen-asrのTransformers依存バージョンに合わせてモデル用と音声用のPython環境を分ける。

## 実行条件

- README記載のオフライン推論では、CUDAドライバーに合うPyTorch/TorchAudio/TorchVisionを導入し、モデル環境に`pip install -e '.[realization]'`、音声環境に`pip install -e '.[speech]'`を実行する。既定設定はIntent/codec用とRealization用にGPUを1基ずつ割り当てる。モデル一式はローカルに置き、READMEでは起動時にモデルをダウンロードしないとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載手順: 1) リポジトリをcloneし、Python 3.10以上で`.venv-model`を作成。CUDAドライバーに合うPyTorch系wheelを先に入れ、`pip install -e '.[realization]'`を実行。2) `.venv-speech`を作成し、対応するPyTorch wheelと`pip install -e '.[speech]'`を導入。3) Duo-1.2-causal-base一式を`hf download inclusionAI/Duo-1.2-causal-base --local-dir weights`で取得。4) `configs/inference.json`のモデルパスを確認して実行環境を設定する。手順は公式READMEを出典とするもので、実機での再現は未確認。

## 変更履歴

- 2026-12-12: 初回登録
