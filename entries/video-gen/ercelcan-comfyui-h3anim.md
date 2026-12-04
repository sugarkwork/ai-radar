---
name: "H3Anim for ComfyUI"
genre: "video-gen"
url: "https://github.com/Ercelcan/Comfyui-H3Anim"
repo: "Ercelcan/Comfyui-H3Anim"
license: "Apache-2.0"
stars: 102
language: "JavaScript"
created: "2026-11-29"
updated: "2026-11-29"
forks: 9
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 60910
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/SD_Tutorial/status/2126940964271132742"]
fetched_at: "2026-12-01T05:36:51.723871+00:00"
---

# H3Anim for ComfyUI

## 出来ること

- キャラクター参照画像からの動画生成、または開始・終了フレームを使った動画生成に対応します。背景除去や色キー、フレーム選択・位置調整・安定化を行い、透過フレーム、スプライトシート、アトラスJSON、アニメーションマニフェストを出力できます。

## 目的・背景

- 短いキャラクターアニメーションを生成し、ゲーム向けのスプライト素材にまとめるComfyUIカスタムノードです。READMEにはサンプル動画とMinaのスプライトシートが掲載されています。

## 依存関係

- ComfyUIのネイティブMiniMax H3対応が必要です。参照画像からの生成には`MiniMaxH3ReferenceToVideo`、画像からの生成には`MiniMaxH3ImageToVideo`が必要です。MiniMax H3の拡散モデル、テキストエンコーダー、動画VAEは別途ComfyUIの所定フォルダーに用意します。背景除去モデルは任意で、外部マスクや色キーを使う場合は不要です。

## 実行条件

- ComfyUIの`custom_nodes`にリポジトリをcloneして再起動します。ノード自体の追加Pythonパッケージ導入は不要とREADMEにあります。モデルファイルは同梱されず、別途導入し、配布元のライセンスと利用条件に従う必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `ComfyUI/custom_nodes`で`git clone https://github.com/Ercelcan/Comfyui-H3Anim.git`を実行し、ComfyUIを再起動します。H3モデル・テキストエンコーダー・動画VAEを選択し、参照画像または開始フレームを接続してGenerateを実行します。MatteとStudioで透過やフレームを調整し、Exportから出力します。既定の出力先は`ComfyUI/output/H3Anim/<asset-name>/`です。

## 変更履歴

- 2026-12-04: 初回登録
