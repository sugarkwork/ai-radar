---
name: "Hermes Canvas"
genre: "coding-agent"
url: "https://github.com/0xbyt4/hermes-canvas"
repo: "0xbyt4/hermes-canvas"
license: "MIT"
stars: 18
language: "Python"
created: "2026-11-06"
updated: "2026-11-08"
forks: 2
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 36
size_kb: 12609
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2125076982295650787"]
fetched_at: "2026-12-27T21:30:15.949356+00:00"
---

# Hermes Canvas

## 出来ること

- Hermes Agentの作業計画をチャット横のキャンバスに手描き風のボックスで表示し、各ボックスに対象ファイルとチェックコマンドを紐付ける。READMEによると、ファイルへの書き込みやチェックコマンドの終了コードをフックで追跡して状態を更新し、サブエージェントの担当状況、計画の編集、依存関係、差分確認、履歴再生、Mermaid形式でのエクスポートにも対応する。削除したボックスに紐付くファイルへの書き込みはブロックされる。

## 目的・背景

- READMEは、モデルの申告ではなく、実際のファイル書き込みやチェックコマンドの結果を計画の状態に結びつけるプラグインとして説明している。説明されている機能や効果はプロジェクトREADMEの記述に基づき、独立した実機検証は行っていない。

## 依存関係

- Hermes Agent 0.22.7以降が必要。READMEは開発時にuvを使用すると記載している。

## 実行条件

- Hermesプラグインとしてインストールし、ゲートウェイを再起動してフックを読み込ませた後、Hermes DesktopのCanvasペインを開く手順がREADMEに記載されている。プラグインはツール呼び出しの引数・結果や、ボックスが書き込んだプロジェクトファイルを読む。READMEは、データをローカルのプラグインデータベースに保存し、ネットワーク呼び出し・認証情報・バックグラウンドプロセス・自己更新はないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `hermes plugins install 0xbyt4/hermes-canvas --enable` を実行する。
2. `hermes gateway stop` を実行してゲートウェイを再起動する。READMEではHermes Desktopがゲートウェイを再起動すると説明している。
3. Hermes DesktopでCanvasペインを開き、計画の作成を依頼する。

## 変更履歴

- 2026-12-27: 初回登録
