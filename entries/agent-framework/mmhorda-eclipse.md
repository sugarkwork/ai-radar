---
name: "Eclipse"
genre: "agent-framework"
url: "https://github.com/mmhorda/eclipse"
repo: "mmhorda/eclipse"
license: "Apache-2.0"
stars: 5
language: "Rust"
created: "2026-11-28"
updated: "2026-12-27"
forks: 2
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31577
archived: false
flags: ["unverified"]
risk_notes: "READMEはLinux x86_64をビルド・テスト対象として明記し、Windows/ConPTY経路がないとしている。README記載の機能・制約は作者による説明であり、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131872734116261944"]
fetched_at: "2026-12-27T07:33:58.977037+00:00"
---

# Eclipse

## 出来ること

- READMEによると、Eclipseはローカルで動作する個人用AIエージェントで、REPL、フルスクリーンTUI、ループバック限定ダッシュボード、ゲートウェイを提供する。OpenAI互換エンドポイントに接続し、セッション、メモリ、スキル、作業ファイルを単一ディレクトリに保存する。ツール承認、シェル隔離設定、SQLiteによるセッション検索、プラグイン、MCP、複数エージェントへの委譲、定期実行、Telegramアダプター等を説明している。

## 目的・背景

- 個人が管理するローカル環境とデータディレクトリでAIエージェントを運用する設計。READMEは、仲介サービスやテレメトリーがなく、モデル呼び出し以外の外部リクエストは日次更新確認のみで、設定により無効化できると説明している。ベータ版で、1.0以前はマイナーバージョンで互換性を壊す変更があり得る。

## 依存関係

- README記載のビルドにはRust 1.95以降が必要。OpenAI互換のモデルエンドポイントが必要で、ローカルサーバーまたは有料サービスのエンドポイントを利用できる。

## 実行条件

- READMEではLinux x86_64をビルド・テスト対象とし、配布tarballはx86_64-unknown-linux-gnu向けと記載。Windows/ConPTY経路はない。ダッシュボードはループバック限定で、TLS、複数ユーザー、LANバインドには対応しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのチェックアウトからの手順: `git clone https://github.com/mmhorda/eclipse && cd eclipse`、`./install.sh`、`eclipse setup`、`eclipse`。Rustツールチェーンを使わない場合はReleasesのLinux x86_64 tarballを取得して展開し、内部で`./install.sh`を実行する方法も記載されている。

## 変更履歴

- 2026-12-27: 初回登録
