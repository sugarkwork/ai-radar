---
name: "青简 Qingjian"
genre: "other"
url: "https://github.com/qingjian-team/qingjian"
flags: ["unverified"]
risk_notes: "候補横の訳語表示は作者の説明に基づく。学習効果は確認されていない。AIサービスを有効にすると入力内容と周辺テキストが指定サービスへ送信される。"
repo: "qingjian-team/qingjian"
stars: 8561
forks: 765
open_issues: 258
size_kb: 52169
language: "Rust"
created: "2026-09-07"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2123391564789764527"]
fetched_at: "2026-12-25T02:29:53.261042+00:00"
---

# 青简 Qingjian

## 出来ること

- 中国語のピンイン入力、文単位の変換、入力補正、五筆などに対応すると作者は説明している。候補の右側に英語・日本語・スペイン語・ベトナム語・ドイツ語の訳語を表示でき、非表示にもできる。

## 目的・背景

- 中国語入力中に訳語を参照できる入力法。作者によれば、変換や入力習慣の学習は端末内で行われる。任意のAIサービスは初期状態で無効。

## 依存関係

- Linuxでは候補表示にFcitx5、IBus、Fcitx4を使用する。その他のビルド依存関係は添付READMEでは確認できない。

## 実行条件

- macOS 13以降、Windows 10/11、Linux。Android 8.0以降向けのarm64 APKはプレビュー版。ローカル文モデルは設定の実験機能から追加取得する。

対応言語: 中国語ピンイン入力。候補の訳語表示は英語、日本語、スペイン語、ベトナム語、ドイツ語。（出典: https://github.com/qingjian-team/qingjian）
日本語対応: 日本語は候補横の訳語表示先として明記。日本語入力への対応はREADMEでは確認できない。（出典: https://github.com/qingjian-team/qingjian）

## 最短手順

- 1. 公式ダウンロードページまたはGitHub Releasesから対象OS向けの配布物を取得してインストールする。2. OSの入力法設定で青简を選択する。3. 訳語が不要なら設定で非表示にする。Linuxの導入方法はdeb/rpm、AppImage、ソースから選べる。

## 変更履歴

- 2026-12-25: 初回登録
