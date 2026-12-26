---
name: "oMLX"
genre: "model-serving"
url: "https://github.com/undici77/omlx"
repo: "undici77/omlx"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-04-18"
updated: "2026-12-03"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 106470
archived: false
flags: ["unverified"]
risk_notes: "Directional steering実験用ブランチの内容・手順・動作は、提供されたREADMEから確認できない。READMEの導入手順はREADME記載の対象リポジトリに関する説明として扱い、steering機能の根拠とはしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123975954334613883"]
fetched_at: "2026-12-26T08:46:53.524101+00:00"
---

# oMLX

## 出来ること

- READMEでは、Apple Silicon上でテキストLLM、視覚言語モデル、OCRモデル、埋め込みモデル、rerankerを扱う推論サーバーと説明されている。連続バッチ処理と階層型KVキャッシュを備え、管理画面からモデル管理やチャット等を行えるとしている。

## 目的・背景

- 作者は、メモリ上のモデル固定や必要時のモデル切替、コンテキスト上限の設定をメニューバーから管理したかったとREADMEで説明している。KVキャッシュをメモリとSSDの層に保持し、会話中にコンテキストが変わっても再利用できるとも述べている。これらはREADME上の説明で、独立した実測確認ではない。

## 依存関係

- READMEのソース導入手順ではPython 3.11〜3.13とApple Siliconを要件として挙げている。MCP対応は任意依存として案内されている。

## 実行条件

- README記載の要件はmacOS 15.0以降、Apple Silicon、Python 3.11〜3.13。macOSアプリをソースからビルドする手順では `./build_tahoe.sh` を実行するとしている。

対応言語: README記載の管理画面UI言語は英語、韓国語、日本語、中国語、フランス語、ロシア語、スペイン語、ブラジルポルトガル語。これはUIの言語対応であり、モデルの入出力言語対応を示すものではない。（出典: https://github.com/undici77/omlx）
日本語対応: 管理画面UIは日本語対応とREADMEに記載。モデルの日本語入出力対応はREADMEから確認できない。（出典: https://github.com/undici77/omlx）

## 最短手順

- READMEのソース導入例は `git clone https://github.com/jundot/omlx.git`、`cd omlx`、`pip install -e .`。MCP対応を加える場合は `pip install -e ".[mcp]"` と記載されている。これは提供README記載の手順であり、Directional steeringの導入手順ではない。

## 変更履歴

- 2026-12-26: 初回登録
