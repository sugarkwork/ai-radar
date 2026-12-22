---
name: "ToonComposer"
genre: "video-gen"
url: "https://github.com/TencentARC/ToonComposer"
repo: "TencentARC/ToonComposer"
license: "unknown"
stars: 608
language: "Python"
created: "2025-08-12"
updated: "2026-11-02"
forks: 66
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2950
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはREADMEでLICENSEファイル参照のみで、添付資料から条件を確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:49:42.291933+00:00"
---

# ToonComposer

## 出来ること

- 公式READMEでは、色付きキーフレーム画像と選択したフレームのスケッチを入力し、動画を生成するツールとして説明されています。黒いブラシ領域をモーションマスクとして指定できるとも記載されています。これはREADMEの機能説明で、出力品質や効果は独立検証していません。

## 目的・背景

- READMEは、従来のアニメーション制作で時間を要する中割りや着色を、生成AIでまとめて行うことを目的として掲げています。効果についてはプロジェクト側の説明です。

## 依存関係

- READMEの手順ではPython 3.10のconda環境を作り、requirements.txtから依存関係をインストールします。Gradioは5.25.2の特定バージョンが必要と記載されています。Linuxではflash-attn==2.8.2の導入を推奨しています。Wan2.1 I2V 14B 480PとToonComposerの重みを利用します。

## 実行条件

- 公式READMEには、`python app.py`で起動し、既定ではポート7860でGradio UIを立ち上げる手順があります。480p・61フレーム生成には約57GBのVRAMが必要との記載があります。これは作者側の説明で、実機での確認はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEに従い、リポジトリをcloneして`cd ToonComposer`を実行します。次に`conda create -n tooncomposer python=3.10 -y`、`conda activate tooncomposer`、`pip install -r requirements.txt`を実行し、`python app.py`で起動します。UIでテキストプロンプト、出力フレーム数、解像度を設定し、少なくとも1枚の色付きキーフレーム画像と、必要に応じてスケッチやモーションマスクを指定してGenerateを実行します。重みがローカルキャッシュにない場合はHugging Face Hubから取得するとREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
