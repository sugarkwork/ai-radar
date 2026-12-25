---
name: "harbor-hf-jobs"
genre: "eval"
url: "https://github.com/NielsRogge/harbor-hf-jobs"
repo: "NielsRogge/harbor-hf-jobs"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEの実行例にはHugging Faceのトークン権限や課金設定が必要と記載されています。ライセンスは確認できていません。入力されたX投稿の説明（llama.cppのチャットテンプレート）と、このリポジトリの内容との関連は、添付READMEから確認できません。 GitHub APIでライセンスを確認できていません。"
stars: 39
forks: 7
open_issues: 9
size_kb: 4197
language: "Python"
created: "2026-11-17"
updated: "2026-12-25"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136309467289473371"]
fetched_at: "2026-12-25T21:27:49.225826+00:00"
---

# harbor-hf-jobs

## 出来ること

- Hugging Face Jobsをタスク用サンドボックスに、Inference Providersをモデル接続に使い、CPU Job上でHarborオーケストレーターを動かしてベンチマークを実行します。READMEではPLE、Long-Horizon Terminal-Bench 2.0、Terminal-Bench、Terminal-Bench-Science、DeepSWEのプロファイルを挙げています。

## 目的・背景

- ベンチマークのタスク実行、モデル呼び出し、結果・トレース保存をHugging Face上の構成にまとめるリポジトリです。READMEには、完了した試行のトレースと結果をprivate datasetへ逐次保存する機能や、保存済み成果物から採点に失敗した試行を再採点する機能も記載されています。

## 依存関係

- READMEは実行環境としてHugging Face Jobs、Inference Providers、Harbor、huggingface_hubのSandboxを挙げています。ローカルでテストを再現する手順にはuvとPython 3.12を指定しています。

## 実行条件

- 実行にはHF_TOKENが必要で、READMEによると公開ゲート付きリポジトリ（PLEへのアクセスを含む）のread、Inference Providers、Jobs namespaceのjob.write権限が必要です。TRACES_REPOを設定する場合は、そのリポジトリへのwrite権限も必要です。実行例ではHF_BILL_TOなどの設定も示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、HF_BILL_TOとTRACES_REPOを設定し、BENCHMARK、MODEL_ID、PROVIDER、TASKSなどを指定してscripts/launch_job.shを実行します。例としてPLEを起動するコマンドが掲載されています。ローカルテストの再現例はuv sync --locked --python 3.12に続けてHF_HUB_OFFLINE=1 uv run --no-sync python -m pytest -q testsです。

## 変更履歴

- 2026-12-25: 初回登録
