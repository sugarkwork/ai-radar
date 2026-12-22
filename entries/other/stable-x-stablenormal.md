---
name: "StableNormal"
genre: "other"
url: "https://github.com/Stable-X/StableNormal"
repo: "Stable-X/StableNormal"
license: "Apache-2.0"
stars: 791
forks: 40
open_issues: 15
size_kb: 1372
language: "Python"
created: "2024-06-13"
updated: "2025-08-02"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135284212433600621"]
fetched_at: "2026-12-22T17:05:07.635596+00:00"
---

# StableNormal

## 出来ること

- READMEによると、1枚の画像から各画素の表面法線を推定し、法線マップを出力します。通常版とStableNormal_turboが案内されています。

## 目的・背景

- READMEでは、拡散モデルによる単眼法線推定の確率的なばらつきを抑え、安定性と細部の鮮明さを高めることを目的として説明しています。精度比較表も掲載されていますが、ここではREADME記載の作者側の報告として扱います。

## 依存関係

- READMEのインストール手順は、リポジトリをcloneして `pip install -r requirements.txt` を実行する方法、またはGit URLから直接pip installする方法です。依存パッケージの個別一覧はREADME本文に記載されていません。

## 実行条件

- READMEのPython例ではPyTorch Hubでモデルを読み込み、PILで画像を開いて推論し、法線マップを保存します。OS、ハードウェア、必要なPython・PyTorchのバージョンはREADME本文に記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/Stable-X/StableNormal.git`、`cd StableNormal`、`pip install -r requirements.txt`。Pythonから `torch.hub.load("Stable-X/StableNormal", "StableNormal", trust_repo=True)` でpredictorを作成し、開いた入力画像を渡して得た法線画像を保存します。READMEには、Hugging Faceへ端末からアクセスできない場合に重みをローカルキャッシュへ置く `local_cache_dir='./weights'` の例と、DIODEデータセット用の評価スクリプト実行例もあります。

## 変更履歴

- 2026-12-22: 初回登録
