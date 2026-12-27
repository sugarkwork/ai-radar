---
name: "Hermes HUD — Web UI"
genre: "agent-framework"
url: "https://github.com/joeynyc/hermes-hudui"
repo: "joeynyc/hermes-hudui"
license: "MIT"
stars: 1879
language: "Python"
created: "2026-04-09"
updated: "2026-12-27"
forks: 230
open_issues: 26
commits_30d: 33
commit_cadence: "daily"
commits_90d: 47
size_kb: 5593
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131962346880770110"]
fetched_at: "2026-12-27T07:11:21.517206+00:00"
---

# Hermes HUD — Web UI

## 出来ること

- Hermes Agentのメモリー、セッション、スキル、cronジョブ、コスト、モデル分析、接続プロバイダー、ゲートウェイ、プラグインなどをブラウザーから確認・管理するWeb UIです。READMEには19のタブ、WebSocketによるリアルタイム更新、ライブチャットが記載されています。Replayでは実行記録の確認と、redacted JSON・Markdown・HTML・PNGなどのローカル出力に対応すると説明されています。

## 目的・背景

- Hermes Agentのデータを読むブラウザー用ダッシュボードとして公開されています。TUI版と同じ `~/.hermes/` データをそれぞれ独立して読むとREADMEにあります。

## 依存関係

- READMEに記載された要件はPython 3.11以上、Node.js 22.12以上、起動中のHermes Agent、および `~/.hermes/` 内のデータです。

## 実行条件

- README記載の対応環境はmacOS、Linux、WSLです。Hermes Agent v0.20.3（state.db schema v26）で検証したとREADMEにあり、schema v16とv23との互換性も維持すると説明されています。サーバーは既定でローカル限定です。

対応言語: READMEがUI言語として明記するのは英語（既定）と中国語。チャット応答については、中国語設定時にエージェントが中国語で応答すると説明。その他の自然言語対応は記載なし。（出典: https://github.com/joeynyc/hermes-hudui）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/joeynyc/hermes-hudui.git`、`cd hermes-hudui`、`./install.sh`、`hermes-hudui` の順に実行します。その後、README記載のローカルURLをブラウザーで開きます。

## 変更履歴

- 2026-12-27: 初回登録
