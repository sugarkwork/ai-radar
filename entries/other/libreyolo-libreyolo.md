---
name: "LibreYOLO"
genre: "other"
url: "https://github.com/LibreYOLO/libreyolo"
repo: "LibreYOLO/libreyolo"
license: "MIT"
stars: 1205
language: "Python"
created: "2025-11-27"
updated: "2026-12-28"
forks: 88
open_issues: 31
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 33640
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿 excerpt は「GitHub（LibreYOLO26 / Apache 2.0）」と述べていますが、対象リポジトリのREADMEはLibreYOLOをMIT licensedと記載しています。READMEの記載はリポジトリ全体についてで、投稿が指す個別素材の条件までは確定しません。 投稿はLibreYOLO26素材をApache 2.0と説明していますが、公式READMEはLibreYOLOをMIT licensedと記載しています。READMEだけでは投稿が指す個別素材のライセンスを確定できません。READMEにOSやハードウェア要件の明記はありません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/studio_yebisu/status/2138267029929132537"]
fetched_at: "2026-12-31T09:35:55.110895+00:00"
---

# LibreYOLO

## 出来ること

- 公式READMEは、LibreYOLOをコンピュータービジョンモデルの学習・推論・エクスポート用ライブラリと説明しています。対応タスクとして検出、セグメンテーション、分類、姿勢推定、指向性ボックスなどを列挙。推論入力には画像、ウェブカメラ、RTSP、動画、ディレクトリ、YouTube URL、画面キャプチャを挙げています。

## 目的・背景

- タスクやモデルの複数ファミリーをまとめ、学習、推論、モデルエクスポートを行うライブラリとして紹介されています。

## 依存関係

- READMEには基本インストールに加え、エクスポート、配信、モデル、学習、速度向上などの任意extrasが記載されています。個々の環境に必要な依存パッケージ一覧はREADME本文では特定できません。

## 実行条件

- READMEに具体的なOS、ハードウェア要件、最低バージョンの記載はありません。重いモデルファミリーやエクスポート先を使う場合は対応するextrasを追加する旨が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本例は `pip install libreyolo`。推論は `from libreyolo import LibreYOLO, SAMPLE_IMAGE`、`model = LibreYOLO("LibreYOLO9t.pt")`、`result = model(SAMPLE_IMAGE, save=True)`。学習例は `model.train(data="dataset.yaml", epochs=100, imgsz=640)` です。

## 変更履歴

- 2026-12-31: 初回登録
