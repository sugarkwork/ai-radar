---
name: "PAPify"
genre: "image-gen"
url: "https://github.com/TuTuS0/PAPify"
repo: "TuTuS0/PAPify"
license: "MIT"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "READMEが示す品質比較・VRAM・実行時間などの数値はREADME記載の主張で、独立検証はしていません。"
stars: 0
forks: 0
open_issues: 0
size_kb: 750
created: "2026-12-20"
updated: "2026-12-21"
commits_30d: 17
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137171646243049912"]
fetched_at: "2026-12-27T13:11:48.404394+00:00"
---

# PAPify

## 出来ること

- READMEによると、拡散サンプリング中に画像を指定グリッドと色パレットへ投影し、テキストからピクセルアートを生成します。グリッド、内蔵・カスタムパレット、色数を指定でき、ネイティブサイズPNGと最近傍拡大PNGを保存できます。ComfyUI用に「PAPify Palette」と「PAPify Sampler (Text-to-Pixel-Art)」ノードも提供すると記載されています。機能・品質・性能の記載はREADMEの説明であり、独立検証済みではありません。

## 目的・背景

- READMEは、通常のテキスト画像生成ではピクセルがグリッドからずれやすく、後処理だけでは細部が損なわれる場合があるとして、サンプリング中にグリッドとパレットを適用する手法を説明しています。README記載の背景説明です。

## 依存関係

- READMEのフロントマターではGradio 5.0.0を指定し、既定モデルとして black-forest-labs/FLUX.2-klein-base-4B を事前読み込み対象にしています。ローカル導入手順はPythonパッケージを editable install して `papify` を実行する方法を掲載しています。READMEに依存関係の全一覧はありません。

## 実行条件

- READMEはWindows、Linux、macOSでの起動手順と、Google ColabおよびHugging Face Spacesでの利用方法を案内しています。ローカル起動ではCUDA / MPS / CPUの検出に触れています。必要なハードウェアや各環境での動作条件はREADMEの記載範囲に限られます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIでは、リポジトリを `ComfyUI/custom_nodes/` にcloneし、`pip install -e ./PAPify` を実行します。READMEによると、`PAPify Palette` と `PAPify Sampler (Text-to-Pixel-Art)` ノードが使えます。ノード個別の設定手順はREADMEからリンクされた `comfyui_node/README.md` に案内されています。

## 変更履歴

- 2026-12-27: 初回登録
