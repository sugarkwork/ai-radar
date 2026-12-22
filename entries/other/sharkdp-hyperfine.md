---
name: "hyperfine"
genre: "other"
url: "https://github.com/sharkdp/hyperfine"
repo: "sharkdp/hyperfine"
license: "Apache-2.0"
stars: 29541
language: "Rust"
created: "2018-01-13"
updated: "2026-11-01"
forks: 617
open_issues: 107
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 2314
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるMuseとの連携、およびMuseが最適化の価値を自動判定できるという説明は、公式READMEでは確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135399966239604831"]
fetched_at: "2026-12-22T20:41:23.897401+00:00"
---

# hyperfine

## 出来ること

- 任意のシェルコマンドを複数回ベンチマークし、実行時間などの指標を統計的に表示・比較する。ウォームアップ、各実行前の準備コマンド、パラメーターを変えた測定、CSV・JSON・Markdown・AsciiDocへの結果出力に対応する。

## 目的・背景

- コマンドの実行速度や指標を複数回の測定で比較するためのCLIツール。投稿者は、Museでの最適化前後の比較に使えると説明しているが、Museとの連携や自動判定は公式READMEで確認できない。

## 依存関係

- 公式READMEに記載された依存関係の情報は確認できない。

## 実行条件

- 公式READMEではクロスプラットフォーム対応と説明されている。シェル構文を使う場合、UnixではPATH上のsh、Windowsではcmd.exeが既定のシェルとして選ばれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `hyperfine 'sleep 0.3'` のようにコマンドを指定して測定する。実行回数を固定する場合は `hyperfine --runs 5 'sleep 0.3'` とする。複数コマンドを比較する場合は `hyperfine 'hexdump file' 'xxd file'` のように並べ、最初のコマンドを比較基準にする。

## 変更履歴

- 2026-12-22: 初回登録
