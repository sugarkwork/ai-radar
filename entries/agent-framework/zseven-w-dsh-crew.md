---
name: "DSH Crew"
genre: "agent-framework"
url: "https://github.com/ZSeven-W/dsh-crew"
repo: "ZSeven-W/dsh-crew"
license: "MIT"
stars: 220
language: "JavaScript"
created: "2026-08-16"
updated: "2026-11-10"
forks: 21
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 29
size_kb: 8803
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく機能説明。独立した動作検証はしていない。README記載の現行プラグイン版は0.1.0-rc.11、テスト対象DSH版は0.1.1-rc.1。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:20:57.796665+00:00"
---

# DSH Crew

> 出典の確認日時: 2026-11-22 13:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Code、Codex、Antigravity、GrokからDSHエージェントへ作業を振り分け、ホスト側ではネイティブなサブエージェントとして進捗を表示する。MCPツールでワーカーを起動し、`flash`/`pro` tier、effort、tier policy、失敗時の昇格再試行を設定できる。DSHハブ経由またはスタンドアロン実行に対応。ジョブ一覧、ワークスペース競合時の拒否、画像説明・画像生成の連携もREADMEに記載されている。

## 目的・背景

- DeepSeek Harness（DSH）のエージェントを複数のコーディングホストから利用し、各ホストのサブエージェントUIを保ちながら、DSH側のツール、sandbox、preset、session historyを使うためのプラグイン。

## 依存関係

- DeepSeek Harness（README記載のテスト対象は0.1.1-rc.1）。プラグイン導入にはnpmパッケージ`@zseven-w/dsh-crew`を使用する。スタンドアロン実行時はDeepSeek APIキーが必要。画像説明にはDeepSeek VL、対応CLI、または設定したOpenAI互換APIを利用できるとREADMEに記載。

## 実行条件

- DSHプロファイルへインストールしてDSHハブを利用する方法と、DSHが起動していない場合に別プロセスのスタンドアロンruntimeへフォールバックする方法がある。スタンドアロン時は`~/.config/dsh-crew/.env`に`DEEPSEEK_API_KEY`を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは`dsh plugin --profile web add @zseven-w/dsh-crew@latest`に続けて`dsh web`。起動後、Settings → DSH Crewからホスト統合をインストールする。

## 変更履歴

- 2026-12-05: 初回登録
