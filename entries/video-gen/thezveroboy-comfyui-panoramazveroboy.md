---
name: "ComfyUI-PanoramaZveroboy"
genre: "video-gen"
url: "https://github.com/thezveroboy/ComfyUI-PanoramaZveroboy"
repo: "thezveroboy/ComfyUI-PanoramaZveroboy"
license: "MIT"
stars: 11
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 4213
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたGPUでの高速性、バッチ処理、アーティファクト抑制、seedによる再現性は作者の説明であり、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124980308412113168"]
fetched_at: "2026-12-27T17:59:39.209052+00:00"
---

# ComfyUI-PanoramaZveroboy

## 出来ること

- 360度エクイレクタングラー形式のパノラマ画像から、指定サイズの平面透視画像を切り出すComfyUIカスタムノード。出力幅・高さ、FOV範囲、pitch範囲、seedを設定できる。READMEは固定seedで結果を再現できると説明している。

## 目的・背景

- 作者は、単一の360度パノラマから異なる視点の画像を用意し、動画生成などで使うロケーション参照画像の準備を効率化する目的で作成したと説明している。

## 依存関係

- READMEによると、追加依存関係は不要で、ComfyUI環境に含まれるPyTorch（torch）とNumPy（numpy）を使用する。

## 実行条件

- ComfyUIのcustom_nodesディレクトリに配置して再起動する。READMEにはPython 3.10以上のバッジ表記がある。入力はエクイレクタングラー形式の360度画像（通常2:1）。README記載の実行条件での独立確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/thezveroboy/ComfyUI-PanoramaZveroboy.git` を実行し、ComfyUIを再起動する。ワークフローはLoad Image → 360 Panorama Random Crop (Zveroboy) → Save Image。必要に応じて出力幅・高さ、FOV、pitch、seedを設定する。

## 変更履歴

- 2026-12-27: 初回登録
