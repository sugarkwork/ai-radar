---
name: "pine-of-glass"
genre: "coding-agent"
url: "https://github.com/tmustier/pine-of-glass"
repo: "tmustier/pine-of-glass"
license: "MIT"
stars: 68
language: "TypeScript"
created: "2026-06-02"
updated: "2026-12-26"
forks: 15
open_issues: 5
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 94
size_kb: 12413
archived: false
flags: ["unverified"]
risk_notes: "Meantimeは開発中で、機能フラグが有効な場合に限り動作する。Pi 1.1の完全な互換性は確認中で、TracelineのDrill viewerではkitty-protocol端末上の非PNGプレビューに制限がある。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132370351682179426"]
fetched_at: "2026-12-26T22:08:14.170051+00:00"
---

# pine-of-glass

## 出来ること

- Piのコンテキストを構成するシステムプロンプト、AGENTS.md、スキルのfrontmatter、ツール定義、セッション内容を表示するcontextimate、ツール呼び出しや推論ブロックを1行にまとめて表示するtraceline、キャッシュ状態と警告を表示するcachemire、待ち時間を推論開始待ち・思考・出力・ツール処理に分けて表示するMeantimeを提供する。Meantimeは開発中で、機能フラグ付き。

## 目的・背景

- Piを対話的にターミナルで使う人が、ツールとエージェントの挙動を把握しやすくすることを目指す。READMEでは、その後に過去のセッションやトレースの分析を支援する構想も述べている。

## 依存関係

- Piが必要。リポジトリから導入する場合は`pi install git:github.com/tmustier/pine-of-glass`、npmから導入する場合は`pi install npm:pine-of-glass`。npm導入ではcontextimate、traceline、実験的なcachemireとmeantimeがインストールされる。

## 実行条件

- Pi 0.86.0以降が必要。ロックされたテスト実行環境はPi 0.87.1。起動とテーマ切替はPi 1.1でもテスト済みだが、Pi 1.1の完全互換性は確認中。Meantimeは設定で`"enabled": true`にするまで動作しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi 0.86.0以降の環境で`pi install git:github.com/tmustier/pine-of-glass`または`pi install npm:pine-of-glass`を実行する。contextimateの表示切替は`ctrl+o`、tracelineは`ctrl+t`。Meantimeを使うには、その設定で`"enabled": true`を指定する。

## 変更履歴

- 2026-12-26: 初回登録
