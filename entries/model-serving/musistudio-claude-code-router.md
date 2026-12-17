---
name: "Claude Code Router"
genre: "model-serving"
url: "https://github.com/musistudio/claude-code-router"
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立した実機検証や再現性を確認していない。CLI版はNode.js 22以上が必要。"
repo: "musistudio/claude-code-router"
stars: 38622
forks: 3272
open_issues: 1182
size_kb: 49318
language: "TypeScript"
created: "2025-02-25"
updated: "2026-11-21"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 96
commit_cadence: "weekly"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/awe0_io/status/2121844999247786137"]
fetched_at: "2026-12-17T19:09:59.901920+00:00"
---

# Claude Code Router

## 出来ること

- 公式READMEは、Claude Codeなどの対応エージェントや互換APIクライアントをローカルゲートウェイに接続し、プロバイダー、モデル、ルーティング規則を一元管理できると説明している。リトライ、認証情報プール、キーのローテーション、フォールバックモデル、リクエストログなども機能として挙げている。これらはREADMEの説明であり、独立した効果測定ではない。

## 目的・背景

- 公式READMEによると、複数のエージェントごとにモデル設定を個別管理する代わりに、単一のローカル接続先を使い、プロバイダーやモデルをまとめて管理するためのローカルモデルゲートウェイ兼コントロールプレーン。

## 依存関係

- CLI版にはNode.js 22以上が必要。デスクトップ版の依存条件はREADMEの提示内容から確認できない。

## 実行条件

- READMEはmacOS、Windows、Linux向けデスクトップアプリを案内している。CLI版はnpmでインストールし、ブラウザー上の管理UIを起動する。利用するにはプロバイダー設定とAPIキーの入力が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順：1) 対応OS向けデスクトップアプリを入手して起動する。2) Providers → Add Providerでプリセットまたはカスタムエンドポイントを選び、APIキー、プロトコル、モデルを設定して保存する。3) ServerでStartを押す。4) Agent Configで利用するエージェントとモデルを選択し、プロファイルを適用する。5) エージェントを起動し、Logsで接続先や状態を確認する。CLI版はNode.js 22以上の環境で `npm install -g @musistudio/claude-code-router@latest`、続けて `ccr ui` を実行する。手順は公式READMEの記載に基づき、動作と再現性は未確認。

## 変更履歴

- 2026-12-17: 初回登録
