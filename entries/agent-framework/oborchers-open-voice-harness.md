---
name: "Open Voice Harness (OVH)"
genre: "agent-framework"
url: "https://github.com/oborchers/open-voice-harness"
repo: "oborchers/open-voice-harness"
license: "MIT"
stars: 14
language: "TypeScript"
created: "2026-12-13"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 23686
archived: false
flags: ["unverified"]
risk_notes: "READMEはEarly alphaと明記し、設定・API・保存データの変更や不具合の可能性を案内しています。投稿ではWindows対応をうたっていますが、READMEの対応OS表示はmacOSとLinuxです。Windows対応はこの資料から確認できません。READMEによれば音声通話や委任作業で料金が発生する場合があります。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133819573686145429"]
fetched_at: "2026-12-24T13:30:05.689458+00:00"
---

# Open Voice Harness (OVH)

## 出来ること

- READMEによると、OVHはローカルで会話状態を管理し、音声モデル、ローカルツール、MCP接続、ACPエージェントをつなぐ音声ハーネスです。音声でエージェントへ作業を委任し、進捗報告や質問を受け取れます。Claude Code、Codex、PiはACP経由で接続でき、組み込みのタスクループも利用できます。

## 目的・背景

- READMEは、端末上のコーディングエージェントを使う際に状況確認や許可要求のたびに画面へ戻る問題と、一般的な音声アシスタントがローカルツールやエージェント管理に向かない点を課題として挙げています。OVHは会話状態、ツール、エージェント接続をローカル側で管理する設計です。

## 依存関係

- READMEにはBun 1.4.5とTypeScript strictの表示があります。既定のWebRTC構成ではブラウザータブがクラウドの音声モデルと直接音声をやり取りし、OVHプロセスは制御・ツール用のsidebandで同じセッションに接続します。WebSocket構成ではOVHが音声を中継します。

## 実行条件

- READMEが対応OSとして表示しているのはmacOSとLinuxです。プロジェクトフォルダーでOVHを起動し、表示されたローカルアドレスをブラウザーで開く手順です。スマートフォンから使う場合は、サインインを設定した公開HTTPSアドレスが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクトフォルダーで `ovh` を起動します。
2. 表示されたローカルアドレスをブラウザーで開きます。
3. マイクを使って音声で指示します。ツールが必要な場合、モデルがOVHに要求し、OVHがローカルで実行します。

## 変更履歴

- 2026-12-24: 初回登録
