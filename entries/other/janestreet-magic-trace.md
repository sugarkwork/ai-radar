---
name: "magic-trace"
genre: "other"
url: "https://github.com/janestreet/magic-trace"
repo: "janestreet/magic-trace"
license: "MIT"
stars: 6576
language: "OCaml"
created: "2022-01-26"
updated: "2026-10-19"
forks: 261
open_issues: 79
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37042
archived: false
flags: ["unverified"]
risk_notes: "READMEではLinux限定、Intel Skylake以降が一般的な条件として挙げられ、仮想マシンの多くは未対応とされている。README記載のオーバーヘッドや解像度は作者側の説明で、独立実測ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137029951027290573"]
fetched_at: "2026-12-27T10:55:30.322215+00:00"
---

# magic-trace

## 出来ること

- プロセスの制御フローを記録し、関数呼び出しの履歴をインタラクティブなタイムラインで確認できる。実行中のプロセスにアタッチしてCtrl+Cで記録を取得する方法と、関数呼び出しをトリガーにスナップショットを取る方法がREADMEに記載されている。

## 目的・背景

- サンプリングでコールスタックを集める一般的なperfの使い方と異なり、Intel Processor Traceを使って選択時点までの制御フローを記録し、遅い処理やクラッシュ前の実行状況を調べる用途を想定している。

## 依存関係

- READMEの基本例ではgccとLinuxのperf機能を使用する。トレース対象の対応条件はREADMEからリンクされた対応プラットフォーム資料を確認するよう案内されている。

## 実行条件

- READMEによるとLinux限定で、通常はIntel Skylake以降が必要。仮想マシンの多くは未対応。リリースバイナリまたはDebianパッケージを使う手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、サンプルCプログラムをgccでビルドして起動し、`magic-trace attach -pid $(pidof demo)`でアタッチする。数秒後にCtrl+Cで終了すると`trace.fxt.gz`が生成される。生成ファイルをmagic-trace.orgで開いてタイムラインを確認する。

## 変更履歴

- 2026-12-27: 初回登録
