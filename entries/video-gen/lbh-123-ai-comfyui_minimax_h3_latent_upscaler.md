---
name: "ComfyUI Minimax H3 Latent Upscaler"
genre: "video-gen"
url: "https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler"
repo: "LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler"
license: "MIT"
stars: 873
language: "Python"
created: "2026-08-17"
updated: "2026-11-10"
forks: 66
open_issues: 54
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 5
size_kb: 8770
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120481665344839849"]
fetched_at: "2026-12-02T20:27:49.011481+00:00"
---

# ComfyUI Minimax H3 Latent Upscaler

## 出来ること

- Minimax H3の24チャンネルVAE潜在表現を、ニューラルネットワークで空間方向に拡大するComfyUIノードを提供。2D畳み込み版と3D畳み込み版があり、時間方向の扱いや計算量が異なる。別の3ノード構成「MMH3 Split Upscale」は、H3の音声・映像潜在表現を時間分割・空間タイルに分け、拡大解像度でサンプリングして結合する。READMEの比較数値は作者による報告で、独立検証ではない。

## 目的・背景

- 低解像度で生成した後に潜在表現を拡大し、目標解像度でリファインする動画生成手順を想定。READMEによると、潜在空間での処理により、VAEのデコード・ピクセル拡大・再エンコードの往復を避けられる。時間の節約を目的とし、目標解像度でのリファイン処理は残るため、ピークVRAMは高解像度で直接生成する場合と同程度と説明されている。

## 依存関係

- ComfyUI用カスタムノード。アップスケーラのノードとチェックポイントは2D同士または3D同士で対応させる必要がある。Split Upscaleはmodel、conditioning、sampler/sigmasを使って高解像度でサンプリングを再実行する。

## 実行条件

- アップスケーラは拡大のみ対応し、有効倍率1.0未満ではエラー、1.0では入力をそのまま返す。倍率指定は1.0〜4.0。2D版は空間方向のみ拡大し、時間軸を維持する。2Dチェックポイントの一部はSharpness段階1〜6に対応し、3D版にはこの調整機能がない。2D・3Dのノードと重みを混用すると構造不一致になるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIにカスタムノードを追加し、利用する2Dまたは3Dノードに対応するチェックポイントを指定する。scale by multiplier、target dimensions、megapixelsのいずれかで拡大サイズを設定する。長い動画ではtemporal chunkingを利用できる。Split Upscaleを使う場合は、model・conditioning・sampler/sigmasを接続し、必要に応じて時間分割・空間分割の設定ノードを追加する。

## 変更履歴

- 2026-12-04: 初回登録
