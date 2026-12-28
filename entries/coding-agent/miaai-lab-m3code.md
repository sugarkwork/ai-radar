---
name: "M3 Code"
genre: "coding-agent"
url: "https://github.com/MiaAI-Lab/m3code"
repo: "MiaAI-Lab/m3code"
license: "MIT"
stars: 542
language: "TypeScript"
created: "2026-11-06"
updated: "2026-12-18"
forks: 42
open_issues: 26
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 100
size_kb: 632764
archived: false
flags: ["unverified"]
risk_notes: "READMEの添付本文が途中で切れているため、投稿にあるNode 26・pnpm・Rustの要件、Linux向けビルドコマンド、SSH配備、モバイルアプリ互換性は照合できていない。READMEはテレメトリが削除済みと説明する一方、ユーザーが設定したモデル提供者へのプロンプト・ファイル送信、T3 Connect通信、モデルカタログ・価格取得、更新確認などのネットワーク通信を明記している。ローカルモデル利用時も、通信範囲はREADME記載の条件に依存する。各機能の独立した実機検証は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2125295579819610559"]
fetched_at: "2026-12-28T05:37:27.480237+00:00"
---

# M3 Code

## 出来ること

- ローカル推論サーバー（Ollama、LM Studio、llama.cpp、vLLM、SGLang、TensorFoldなど）を登録し、Pi、OpenCode、Codex（experimental）から利用できるとREADMEは説明しています。ローカルモデルを新規スレッドの既定に設定でき、推論ゲートウェイはサーバーごとの同時リクエスト数を制御します。反復応答や応答開始前の長時間停止などを検知するwatchdogも記載されています。READMEは、テレメトリ、分析、クラッシュ報告、OpenTelemetry、端末・アカウント識別子の収集パイプラインを削除したと説明しています。

## 目的・背景

- READMEによると、M3 CodeはT3 Codeのforkで、ローカルモデルを優先し、クラウドプロバイダーも利用可能にする構成です。READMEは変更点と機能を述べた一次資料ですが、独立した動作・性能検証は確認できていません。

## 依存関係

- 添付READMEの確認できる範囲に、依存パッケージの完全な一覧はありません。

## 実行条件

- README本文の確認できる範囲では、必要なNode・pnpm・Rustのバージョンや対応OSを確認できません。投稿に記載された条件・手順はREADMEと照合できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の範囲では、Settings → Inferenceで推論サーバーを登録し、モデルを選択してエージェントにリンクします。ローカルモデルは新規スレッドの既定にできます。サーバーごとの同時実行数はMax concurrent requestsで設定し、watchdogはサーバー設定の`"watchdog": { "enabled": false }`で無効化できます。

## 変更履歴

- 2026-12-28: 初回登録
