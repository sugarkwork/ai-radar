---
name: "pipecat-gmicloud-image"
genre: "image-gen"
url: "https://github.com/Jayanng/pipecat-gmicloud-image"
repo: "Jayanng/pipecat-gmicloud-image"
license: "BSD-2-Clause"
stars: 0
language: "Python"
created: "2026-12-17"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 6817
archived: false
flags: ["unverified"]
risk_notes: "コミュニティ保守の非公式プロジェクトです。READMEのライブ検証・料金記載は作者による報告で、この審査では独立確認していません。価格は変更される可能性があります。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/JohnsonEnyenih2/status/2135100726691156306"]
fetched_at: "2026-12-22T04:17:45.511728+00:00"
---

# pipecat-gmicloud-image

## 出来ること

- PipecatパイプラインでGMI Cloudの画像モデルを使う画像生成サービスです。READMEでは、モデルに応じてメディアURLまたはbase64画像を取得し、キュー処理ではリクエスト状態をポーリングすると説明されています。返却画像は個別のURLImageRawFrameとして出力されます。

## 目的・背景

- GMI Cloudのrequest-queue APIをPipecatの画像生成サービスとして利用するための、コミュニティ保守パッケージです。READMEはGMI CloudおよびPipecatの公式プロジェクトではないと明記しています。

## 依存関係

- README記載の実行要件はPython 3.11以上、Pipecatパイプライン、共有aiohttpセッション、およびGMI Cloud APIキーです。

## 実行条件

- APIキーをGMI_CLOUD_API_KEY環境変数に設定します。画像生成はモデルとリクエストに応じて同期応答またはキューのポーリングで処理されます。READMEの標準設定ではポーリング間隔10秒、最大60回です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv add pipecat-gmicloud-image` または `pip install pipecat-gmicloud-image` で導入し、GMI Cloud APIキーをGMI_CLOUD_API_KEYに設定します。Pythonコードから `GmicloudImageGenService` を読み込み、`api_key`、共有 `aiohttp_session`、`Settings(model="seedream-5.0-pro")` を渡して作成し、Pipecatパイプラインに追加します。別モデルは `Settings` の `model` を変更します。モデル固有の追加項目は `extra_payload` に渡すとREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
