---
name: "Wingmode"
genre: "coding-agent"
url: "https://github.com/fursonek/wingmode"
repo: "fursonek/wingmode"
license: "Apache-2.0"
stars: 11
language: "Rust"
created: "2026-12-19"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5663
archived: false
flags: ["unverified"]
risk_notes: "安全機能、性能値、対応モデル等はREADMEに記載された作者側の説明。独立した実機検証は確認していない。README自身も、保護ルールは一度に1ステップを判断し、モデルが誤ることがあるとしている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136069291174994120"]
fetched_at: "2026-12-24T19:13:28.324230+00:00"
---

# Wingmode

## 出来ること

- READMEによると、WingmodeはWindowsデスクトップの画面を読み、マウスとキーボードを操作するエージェント。選択したモデルサービスまたはローカルモデルを利用でき、既存エージェント向けのMCPサーバー・クライアント機能も説明されている。送信、支払い、完全削除、コマンド実行、パスワード欄への入力は、実ユーザーのクリックまたはキー入力を待つ設計。パスワードマネージャーとユーザー指定アプリは読み取り・操作対象から除外し、スクリーンショット送信前に黒塗りするとREADMEに記載。

## 目的・背景

- READMEでは、Windows向けの無料・オープンソースなデスクトップエージェントで、OpenAI Skydiveのオープンな代替として位置づけている。アカウント不要、テレメトリーなし、Rust製のネイティブアプリでブラウザーエンジンを内蔵しないと説明。これらはリポジトリ作者の記載であり、独立検証結果ではない。

## 依存関係

- 外部モデルサービスを使う場合は利用者が選んだサービスのキーを設定する。ローカル接続先としてOllama、LM Studio、その他OpenAI互換サーバーをREADMEが挙げる。音声機能は別途466 MBのダウンロードで、READMEによると音声認識にNVIDIA Parakeet TDT 0.6B v3、音声合成にSupertone Supertonic 3またはWindows音声を利用する。

## 実行条件

- 64-bit Windows 10または11が必要。READMEによるとインストーラーはユーザー単位で導入し、管理者権限不要。初期リリースは署名されておらず、Windows SmartScreenの警告が表示される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: GitHubの最新リリースからインストーラーを取得して実行し、モデルとキーを設定するか、OllamaまたはLM Studioのローカル接続を選ぶ。アプリ上でCtrl+Spaceを押して指示する。Claude Code、Codex、CursorなどへのMCP接続例は `wingmode mcp setup claude-code`（対象に応じて `codex`、`cursor` 等）として掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
