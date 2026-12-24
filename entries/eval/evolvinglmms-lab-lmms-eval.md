---
name: "LMMs-Eval"
genre: "eval"
url: "https://github.com/EvolvingLMMs-Lab/lmms-eval"
repo: "EvolvingLMMs-Lab/lmms-eval"
license: "unknown"
stars: 4537
language: "Python"
created: "2024-03-07"
updated: "2026-12-16"
forks: 763
open_issues: 124
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22306
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みのリポジトリ情報でunknownです。利用条件は確認できていません。READMEの性能・再現性に関する記述は作者側の説明で、独立実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/JialuoLi1007/status/2133826440701620252"]
fetched_at: "2026-12-24T08:29:22.228790+00:00"
---

# LMMs-Eval

## 出来ること

- 公式READMEでは、マルチモーダルモデルの評価ツールキットとして紹介されています。導入後、モデル・タスク・バッチサイズ・サンプル数を指定して評価を実行するQuickstartが掲載されています。

## 目的・背景

- READMEは、データセットや後処理の分散、同じモデルとベンチマークでも評価結果が異なる問題を挙げ、評価パイプラインの統一を目的として説明しています。再現性・効率・信頼性に関する記述はプロジェクト作者の説明です。

## 依存関係

- READMEのQuickstartはGit、uv、Python環境を使います。キャプション系データセット（coco、refcoco、nocaps）の評価にはjava==1.8.0が必要と記載されています。

## 実行条件

- READMEの開発環境手順はuv syncを案内し、QuickstartではQwen2.5-VL-3B-InstructとMME、batch_size 1、limit 8を指定しています。OS別の要件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の例：`git clone https://github.com/EvolvingLMMs-Lab/lmms-eval.git`、`cd lmms-eval`、`uv sync`の後、`uv run python -m lmms_eval --model qwen2_5_vl --model_args pretrained=Qwen/Qwen2.5-VL-3B-Instruct --tasks mme --batch_size 1 --limit 8`を実行します。

## 変更履歴

- 2026-12-24: 初回登録
