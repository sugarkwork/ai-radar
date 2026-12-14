---
name: "FM-Pochi-32B IMO26 proof harness"
genre: "eval"
url: "https://github.com/fieldsmodelorg/pochi-imo26"
repo: "fieldsmodelorg/pochi-imo26"
license: "unknown"
stars: 4
language: "Python"
created: "2026-07-13"
updated: "2026-11-10"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 16742
archived: false
flags: ["unverified"]
risk_notes: "READMEは評価ハーネスの使い方を説明していますが、投稿にあるIMO 2025/2026の得点、人手採点、重み公開時期、学習データや中間チェックポイント等の公開状況を裏付ける資料ではありません。ライセンスは確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/crazyMLguy/status/2131896182184272298"]
fetched_at: "2026-12-14T07:43:56.657334+00:00"
---

# FM-Pochi-32B IMO26 proof harness

## 出来ること

- 公式READMEによると、generate-verify-refine方式の証明探索ハーネスをDockerイメージとして提供し、IMO-2026問題を実行して `submission.csv` を出力します。実行時に外部採点器は呼び出しません。

## 目的・背景

- READMEは、Olmo-3.1-32B-Thinkを基にしたチェックポイント向けの評価・推論ハーネスとして説明しています。投稿にあるモデルの得点や学習・公開状況は、このREADMEでは確認できません。

## 依存関係

- README記載の実行環境はDockerとNVIDIA GPUです。配布DockerイメージにはSGLangランタイムと依存関係が含まれ、モデル重みは実行時に取得します。チェックイン済み設定は8基のH200を4つのTP2レプリカとして使い、BF16、DFlash、FlashAttention 3を指定しています。

## 実行条件

- Quick startには8基のH200またはB200ノード、Docker、NVIDIA GPUアクセスが必要とあります。モデル重み用に約135 GB（既定の全モデル取得時）のディスク容量が目安です。B200用設定ではFA4を使い、DFlashを無効にします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、作業ディレクトリの `data` を `/workspace` にマウントして指定の公開Dockerイメージを起動します。コンテナ内で `./download_models.sh` を実行してモデルを取得し、`./scheduler.sh config-model-step225-budget-xhigh.yaml /workspace/runs/step225-xhigh` を実行します。完了時に `submission.csv`、`artifacts/`、`server.log` が出力されます。中断後は `./scheduler.sh --resume /workspace/runs/step225-xhigh` で再開する手順も記載されています。

## 変更履歴

- 2026-12-14: 初回登録
