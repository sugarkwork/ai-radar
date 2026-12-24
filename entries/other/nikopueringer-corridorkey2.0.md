---
name: "CorridorKey 2.0"
genre: "other"
url: "https://github.com/nikopueringer/CorridorKey2.0"
repo: "nikopueringer/CorridorKey2.0"
license: "unknown"
stars: 2422
language: "Python"
created: "2026-07-15"
updated: "2026-10-15"
forks: 276
open_issues: 20
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 204
archived: false
flags: ["unverified"]
risk_notes: "READMEは商用・個人利用可と述べていますが、添付情報ではライセンスを確認できません。利用条件の詳細は不明です。README記載の性能・品質上の傾向は独立実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cryptowluha/status/2136067669941960841"]
fetched_at: "2026-12-24T18:05:15.104006+00:00"
---

# CorridorKey 2.0

## 出来ること

- 動画からalphaマットと前景RGBを推定する。ヒントなし、初 frame のマット画像、または全 frame のヒント動画を指定できる。READMEによると、既定では重複するHann windowの予測を後続windowの補助ヒントとして使う。

## 目的・背景

- READMEでは、CorridorKey 2.0をZachary HarrisがNikoおよびCorridor Digitalと協力して設計・学習したモデルとして説明している。

## 依存関係

- README記載のセットアップにはCUDA対応PyTorch、torchvision、ffmpegが必要。依存パッケージはrequirements.txtからインストールする。重み約5 GBと、C-RADIOv4-SO400M、MoGe-2 ViT-B、RVM smallの基盤モデルをダウンロードする手順がある。

## 実行条件

- READMEではNVIDIA GPU（RTX 30シリーズ以降）、1440pまで最低4 GB VRAM、4Kでは6 GB VRAM、PATH上のffmpeg、CUDA対応PyTorch環境を必要条件としている。テスト済み構成としてtorch 2.9.1、torchvision 0.24.1を記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで仮想環境を作り、README記載のCUDA対応PyTorchとrequirements.txtをインストールし、`python scripts/download_weights.py`で重みを取得する。基本実行例は `python infer.py --input /path/to/input.mp4 --output_dir /path/to/output`。初 frame ヒントは `--hint_first_frame`、ヒント動画は `--hint_video` で指定できる。VRAMに応じて `--hann_chunk` と `--hann_stride` を調整する手順もREADMEにある。

## 変更履歴

- 2026-12-24: 初回登録
