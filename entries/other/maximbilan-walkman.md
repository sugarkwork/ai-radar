---
name: "walkman.c"
genre: "other"
url: "https://github.com/maximbilan/walkman"
repo: "maximbilan/walkman"
stars: 5
forks: 1
open_issues: 0
size_kb: 16061
language: "C"
created: "2026-11-11"
updated: "2026-11-13"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120501803624051042"]
fetched_at: "2026-12-03T05:30:23.772523+00:00"
---

# walkman.c

## 出来ること

- カセットの街を走り、電池を集めて障害物やボスを避ける、終わりのないターミナル向けプラットフォーマーです。READMEによると、開発用ボットは2回先までのジャンプを探索し、レベル生成のテストにも使われます。

## 目的・背景

- Cのソースコードをウォークマンの形に整形した作品です。作者はアルファ版と説明しており、レベルの種類は1つで、調整中としています。

## 依存関係

- ビルドにはCコンパイラと数学ライブラリを使います。音楽は起動時にWAVとして生成され、macOSではafplay、Linuxではalsa-utilsのaplayで再生されます。どちらも利用できない場合、READMEによると無音で動作します。開発用ボットのテストにはPython 3とunifdefが関係します。

## 実行条件

- READMEはmacOSとLinuxで同じビルド・実行コマンドが使えるとしています。24ビットカラー対応で、最低64×24文字のターミナルが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内で `cc walkman.c -o walkman -lm && ./walkman` を実行します。スペース、↑、W、K、Enterでジャンプし、Qで終了します。

## 変更履歴

- 2026-12-04: 初回登録
