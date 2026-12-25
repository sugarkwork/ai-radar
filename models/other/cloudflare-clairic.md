---
name: "Clairic"
genre: "other"
url: "https://huggingface.co/Cloudflare/clairic"
model: "Cloudflare/clairic"
license: "apache-2.0"
downloads: 1941
likes: 251
created: "2026-10-16"
updated: "2026-11-18"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2123378162906357903"]
fetched_at: "2026-12-25T02:46:00Z"
---

# Clairic

## 出来ること

- テキスト・JSONと任意の画像やPDFを入力し、指定した型に従って値、リスト、数値推定、予測系列を返す。抽出の信頼度やnull確率、推定・予測の分位点を取得できる。出力の完全性と入力切り詰めの確認が必要。

## 目的・背景

- Cloudflareの27Bモデル。READMEではQwen3.8-27Bを基盤とし、請求書や領収書などから型付きの項目を取り出す用途を例示している。公式発表では複雑な文書の表・リスト・日付の処理を改善したと説明している。

## 収録ファイル

- Safetensors形式の重み、config、型付き出力用のclair_head、clairic_model.pyと補助モジュール、トークナイザー・画像プロセッサー、requirements.txt、LICENSE。

## 実行条件

- READMEのローカル実行手順はPython 3.11以降、PyTorch、Transformers、xgrammarおよびrequirements.txt記載の依存パッケージを使用。例ではCUDAを指定する。必要なGPUメモリの最低量はREADMEで明示されていない。配布ライセンスはApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 依存パッケージを導入し、snapshot_download("Cloudflare/clairic")で取得したディレクトリからload_release_model(path, device="cuda")でモデルとプロセッサーを読み込む。systemone(model, processor, request)にstateとfieldsを渡し、response["answers"]を参照する。画像はimagesにPIL画像を指定できる。推定にはmin・max、予測にはさらにhorizon・intervalを指定し、options.include_quantilesで分位点を要求する。

## 変更履歴

- 2026-12-25: 初回登録
