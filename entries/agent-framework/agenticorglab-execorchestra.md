---
name: "ExecOrchestra"
genre: "agent-framework"
url: "https://github.com/AgenticOrgLab/ExecOrchestra"
repo: "AgenticOrgLab/ExecOrchestra"
license: "unknown"
stars: 3203
language: "Python"
created: "2026-11-12"
updated: "2026-12-10"
forks: 14
open_issues: 2
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 20
size_kb: 10120
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、利用条件は確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131158266075906392"]
fetched_at: "2026-12-27T23:19:10.402401+00:00"
---

# ExecOrchestra

## 出来ること

- READMEでは、ツール、モデル、スキル、エージェントを実行可能なワークフローにまとめ、タスクに応じて生成処理と直接実行を割り当てるフレームワークと説明されています。実行モードは、処理内容を計画で固定するDirect、モデルに限定した役割を与えるLocalized、許可されたツールとセッション制限の範囲でモデルまたはエージェントが次の行動を選ぶExtendedの3種類です。

## 目的・背景

- 複雑なタスクで異種リソースをまとめて調整し、処理の進行、途中成果物、結果を追跡・診断・拡張できるようにすることを目的としているとREADMEに記載されています。

## 依存関係

- READMEの前提条件はLinux x86-64、Python 3.11以上、Git、Conda、利用可能なDocker Engine、互換性のあるLLM API、およびEmbeddingモデルサービスです。既定のEmbeddingモデルとしてQwen3-Embedding-4Bが記載されています。

## 実行条件

- README記載の初期設定では、Conda環境を作成し、PyTorch 2.11.0のCPU版とrequirements.txtをインストールしてリリース準備コマンドを実行します。続いてDocker実行環境をビルドし、Embeddingサービスをローカルで用意するか既存サービスを設定します。.envにLLMとEmbeddingの接続先・キーを設定し、リソース準備を行ってからscripts/run.shでタスクを実行します。準備コマンドはAPIやツールへ実リクエストを送り、費用が発生する場合があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、リポジトリをcloneしてexecorchestraディレクトリへ移動します。CondaでPython 3.11環境を作成し、README記載のPyTorchとrequirements.txtをインストールして、python -m scripts.prepare_release initを実行します。Docker環境をビルド・封印し、Embeddingサービスをローカル起動するか既存サービスのURLとモデル名を設定します。.envを読み込んだ後、python -m scripts.prepare_release all --allow-unavailableでリソースを準備します。タスク本文をUTF-8ファイルに置き、bash scripts/run.shに--query-file、--public-input-root、--run-dirを指定して実行します。

## 変更履歴

- 2026-12-27: 初回登録
