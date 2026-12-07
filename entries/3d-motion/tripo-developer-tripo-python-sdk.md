---
name: "Tripo3D Python SDK"
genre: "3d-motion"
url: "https://github.com/Tripo-Developer/tripo-python-sdk"
repo: "Tripo-Developer/tripo-python-sdk"
license: "MIT"
stars: 75
language: "Python"
created: "2025-03-31"
updated: "2026-11-30"
forks: 22
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 261
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:35:17.862264+00:00"
---

# Tripo3D Python SDK

## 出来ること

- 公式READMEでは、Tripo 3D Generation APIのPythonクライアントとして、テキスト・画像・複数視点からの3Dモデル生成、リギング、モデル変換などを機能として列挙している。画像からのモデル生成例では、画像ファイルを指定してタスクを作成し、完了を待ってモデルファイルをダウンロードする。

## 目的・背景

- 公式READMEは、Tripo 3D Generation APIをPythonから利用するためのSDKと説明している。

## 依存関係

- READMEに記載された導入方法は `pip install "tripo3d>=1.0.0,<2.0.0"`。その他の依存関係はREADMEから確認できない。

## 実行条件

- READMEの例はPythonのasyncioとTripoClientを使う。APIキーをクライアント引数で渡すか、`TRIPO_API_KEY` 環境変数から読む方法が記載されている。アカウント、料金、利用上限などは添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの画像から3Dモデルを生成する例では、`TripoClient` を非同期コンテキストとして開き、`image_to_model(image="path/to/your/image.jpg")` でタスクを作成する。`wait_for_task(task_id, verbose=True)` で完了を待ち、成功時に `download_task_models(task, "./output")` でモデルファイルを取得する。これはREADME掲載の手順であり、実行・再現性は未確認。

## 変更履歴

- 2026-12-07: 初回登録
