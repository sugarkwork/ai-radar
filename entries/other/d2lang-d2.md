---
name: "D2"
genre: "other"
url: "https://github.com/d2lang/d2"
repo: "d2lang/d2"
license: "MPL-2.0"
language: "Go"
created: "2022-09-05"
updated: "2026-11-22"
forks: 784
open_issues: 526
commit_cadence: "daily"
archived: false
stars: 25889
size_kb: 757542
commits_30d: 100
commits_90d: 100
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lumenxbt/status/2123898750494019842"]
fetched_at: "2026-11-22T14:31:21.943458+00:00"
---

# D2

> 出典の確認日時: 2026-11-22 14:30 UTC ～ 2026-11-22 14:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- テキストで図を記述し、SVG、PNG、GIF、PDF、PPTXへ出力できる。D2はテーマ、複数のレイアウトエンジン、エラー箇所を複数検出するパーサー、自動整形機能を備えるとREADMEに記載されている。

## 目的・背景

- 大規模な図の作成・保守に役立つ言語ツールを備えた、テキストベースの図表スクリプト言語として開発されている。

## 依存関係

- READMEではDagro、elk-go、TALAの3つのレイアウトエンジンを同梱と説明している。TALAは任意選択。

## 実行条件

- CLIとして利用できる。Goがインストールされていれば `go install github.com/d2lang/d2@latest` で導入できる。Goプログラムからライブラリとして図を生成する方法もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `echo 'x -> y -> z' > in.d2` の後、`d2 --watch in.d2 out.svg` を実行すると、変更をライブ反映するSVGを生成する。インストール例は `curl -fsSL https://d2lang.com/install.sh | sh -s --`。スクリプトには `--dry-run` があり、実行せずに導入コマンドを確認できる。READMEはセキュリティ向上のためOSのパッケージマネージャーを直接使うことも推奨している。

## 変更履歴

- 2026-12-05: 初回登録
