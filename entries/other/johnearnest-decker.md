---
name: "Decker"
genre: "other"
url: "https://github.com/JohnEarnest/Decker"
repo: "JohnEarnest/Decker"
license: "MIT"
stars: 1699
language: "C"
created: "2022-10-28"
updated: "2026-12-05"
forks: 102
open_issues: 18
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 73
size_kb: 7727
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/dextune/status/2121219023811534853"]
fetched_at: "2026-12-11T06:02:22.512895+00:00"
---

# Decker

## 出来ること

- 音声、画像、ハイパーテキスト、スクリプトによる動作を含むインタラクティブ文書を作成・共有できる。Web版は単体のHTMLファイルとして配布される。Liltはデッキの作成・検査・変更や、Web-Deckerで実行できるHTML文書へのパッケージ化に使える。

## 目的・背景

- マルチメディア文書を作成して共有するためのプラットフォーム。READMEは、デッキ内のスクリプトを通常サンドボックス化し、ホストコンピューターへの低レベルアクセスを制限してWeb版とネイティブ版の機能差を抑えると説明している。

## 依存関係

- Web-Deckerのビルドにはmakeスクリプトを使用する。Node.jsはテスト実行専用とREADMEに記載。Native-DeckerのソースビルドにはCコンパイラー、libc、SDL2、SDL2_imageが必要。Liltのソースビルドに必要なのはlibc。

## 実行条件

- Web版はブラウザーで利用でき、単体HTMLとして配布される。ネイティブ版はCで実装。READMEはmacOS、BSD、Linuxでのビルド手順を示し、WSLでもビルド・実行できたとの報告があるとしている。SDL1.2を使う縮小機能ビルドはOLPC XO-4とFedora 18を想定し、他環境ではmakefileの調整が必要な場合がある。実機での動作はこの確認では検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web版のビルドは `make testjs`、`make web-decker`。任意で `make runweb` を実行する。macOS/Linux等でネイティブ版をビルドする場合は、環境に応じてSDL2とSDL2_imageを導入し、`make decker` を実行する。Liltは `make lilt` でビルドできる。

## 変更履歴

- 2026-12-11: 初回登録
