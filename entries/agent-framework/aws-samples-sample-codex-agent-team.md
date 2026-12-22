---
name: "Codex Agent Team Sample"
genre: "agent-framework"
url: "https://github.com/aws-samples/sample-codex-agent-team"
repo: "aws-samples/sample-codex-agent-team"
flags: ["unverified"]
risk_notes: "公開版にはプロバイダー設定、認証情報、リージョン、プロファイル、プロジェクトの信頼設定が含まれない。記載モデルIDへのアクセスとフックの信頼設定は利用環境で確認が必要。"
stars: 97
forks: 12
open_issues: 0
size_kb: 6049
language: "Python"
created: "2026-06-16"
updated: "2026-12-18"
archived: false
license: "MIT-0"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134529480597073951"]
fetched_at: "2026-12-21T08:10:57.716356+00:00"
---

# Codex Agent Team Sample

## 出来ること

- Codexのメインスレッドを調整役に、実装、DevOps、レビュー、AWS設計などの役割を割り当てるサンプル。プロジェクト固有のエージェント、ローカルプラグイン、フック、コマンドルール、仕様テンプレートを収録。ファイルの担当範囲が独立している場合に並列作業を割り当てる構成。

## 目的・背景

- 仕様策定から実装、レビューまでの作業をリポジトリ内の成果物で管理する。共有タスクDBは提供せず、明示的なプロンプトと仕様ファイルを使い、結果をメインスレッドに集約する。各タスク群のレビューは最大3サイクルで、上限到達時は証拠を残して停止する。

## 依存関係

- Codexと、設定にあるモデルIDを提供するプロバイダーが必要。Bedrockでは役割モデルに推論プロファイルが必要な場合がある。AWS IaC支援、Context7、DeepWiki向けのプロジェクト固有MCP設定を含む。各連携の利用条件は添付READMEでは確認できない。

## 実行条件

- 公開設定は最大14スレッド、深さ2。モデルIDを提供するプロバイダーを設定し、処理地域に適した推論プロファイルを選ぶ。READMEは本番用制御基盤ではないと明記し、エージェント指示、フック、ルール、プラグイン、安全上の注意の事前確認を求める。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロバイダーとモデルアクセスを設定し、役割エージェントの呼び出しを確認する。2. ローカルプラグイン導入後、Codexスレッドを再起動する。3. `.codex/specs/<slug>/` に要件、設計、タスクを記録する。4. 独立したファイル範囲ごとに役割、仕様パス、期待出力、検証コマンドを指定して委任する。5. 結果を集約し、リスクに応じたレビューと統合確認を行う。

## 変更履歴

- 2026-12-22: 初回登録
