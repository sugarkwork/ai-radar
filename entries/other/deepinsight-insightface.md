---
name: "InsightFace"
genre: "other"
url: "https://github.com/deepinsight/insightface"
flags: ["unverified"]
risk_notes: "コードはMIT。学習データとそれを用いたモデルは非商用研究目的に限定されるとREADMEに記載。個別モデルの商用利用は別途ライセンス確認が必要。サーバーの検索性能は作者の報告で、独立実測は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "deepinsight/insightface"
stars: 30474
forks: 6146
open_issues: 1281
size_kb: 64200
language: "Python"
created: "2017-09-01"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 8
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134044282961231970"]
fetched_at: "2026-12-23T12:48:40.617512+00:00"
---

# InsightFace

## 出来ること

- 2D・3D顔解析、顔検出、顔認識、顔位置合わせを提供。PrivateFrameは動画の顔ぼかし・モザイク、参照写真による選択的な処理、解析JSONの編集に対応。PersonAnalysisは人物検出・顔認識・身体の再識別を組み合わせる。

## 目的・背景

- 画像や動画の顔解析を学習・配備するためのツール。元投稿は2D/3D顔解析・認識を紹介しており、公式READMEでも確認できる。

## 依存関係

- READMEでは主にPyTorchとMXNetを使用すると説明。masterブランチの記載はPyTorch 1.6+またはMXNet 1.6–1.8、Python 3.x。Python SDKの各機能に必要な追加依存関係は添付READMEでは不明。

## 実行条件

- READMEによるとPythonパッケージはCoreML・CUDA・CPUのプロバイダー自動選択に対応。ServerはLinux x86_64のCPUまたはNVIDIA GPUコンテナを使用し、運用者がモデルを用意する。コードはMIT、対象モデルには非商用研究限定の条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式の[Python SDK・GUIドキュメント](https://github.com/deepinsight/insightface/blob/master/python-package/README.md)を開く。2. 利用するモデルのライセンスを確認する。3. Pythonパッケージの手順に従い、入力画像で検出・認識・位置合わせを試す。添付READMEには具体的なインストールコマンドの記載がない。

## 変更履歴

- 2026-12-23: 初回登録
