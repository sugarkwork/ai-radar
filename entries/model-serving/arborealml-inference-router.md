---
name: "Arboreal Inference Router (AIR)"
genre: "model-serving"
url: "https://github.com/ArborealML/Inference-Router"
repo: "ArborealML/Inference-Router"
license: "MIT"
stars: 7
language: "C#"
created: "2026-11-16"
updated: "2026-12-12"
forks: 0
open_issues: 2
commits_30d: 84
commit_cadence: "daily"
commits_90d: 100
size_kb: 7504
archived: false
flags: ["unverified"]
risk_notes: "元投稿が言及する検証実測値とスレッド内の起動コマンドは、提供されたREADME本文では確認できないため掲載していない。提供されたREADME本文は末尾が途中で切れている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130136553154363841"]
fetched_at: "2027-01-02T07:53:39.533686+00:00"
---

# Arboreal Inference Router (AIR)

## 出来ること

- OpenAI互換クライアントから単一のHTTPエンドポイントを通じて、ローカルおよびリモートの推論バックエンドを利用できる。READMEは、モデル別キュー、優先度、エンジンの稼働状態と空きスロットに基づく実行判断、バッファ応答とSSEストリーミング、モデル検出、設定可能なコンテキストウィンドウやサービングプロファイルを説明している。Dockerでのローカルモデル管理、運用監視、任意の計測ベースのグループスケジューリングなども記載されている。これらはREADMEが説明する機能であり、ここでは独立実測していない。

## 目的・背景

- OpenAI互換クライアントが、ローカル・リモートの複数バックエンドを共通のHTTPエンドポイント経由で利用し、リクエストのキューイングや実行先の容量管理を行えるようにする。

## 依存関係

- README記載のGPUなしスモーク実行では、リポジトリが指定する.NET SDK、Bash、Python 3、curlを使用する。モデル接続例は、別途起動済みのOpenAI互換バックエンドを前提としている。

## 実行条件

- READMEのGPUなしスモーク手順は、ポート18123と18321が空いていることを条件とする。WindowsではGit Bashを使用し、実行ファイルのパスにair.exeを指定する。実行環境が.NETを見つけられない場合、インストール済みランタイムのディレクトリをDOTNET_ROOTに設定するようREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- チェックアウト後、READMEの手順に従って `dotnet build src/Arboreal.InferenceRouter.Cli -c Release` を実行し、続けて `bash tools/ci/smoke.sh ./src/Arboreal.InferenceRouter.Cli/bin/Release/net11.0/air` を実行する。スモークスクリプトはAIRとフィクスチャバックエンドをループバック上で起動・終了し、成功時は `SMOKE OK` を表示する。モデルを接続する場合は、設定例をコピーし、実際のバックエンドのモデルIDとURLに置き換えてから、README記載のconfigおよびserveコマンドを実行する。

## 変更履歴

- 2027-01-02: 初回登録
