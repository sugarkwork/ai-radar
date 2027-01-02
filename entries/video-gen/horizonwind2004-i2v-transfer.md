---
name: "I2VT: Improving and Expanding Video Editing Capabilities Without Videos"
genre: "video-gen"
url: "https://github.com/HorizonWind2004/i2v-transfer"
repo: "HorizonWind2004/i2v-transfer"
license: "Apache-2.0"
language: "Python"
created: "2026-11-24"
updated: "2026-12-19"
archived: false
flags: ["unverified"]
risk_notes: "READMEは提供された範囲のみ確認。実機での動作、必要なGPU・VRAM、各基盤モデルと重みの利用条件はこの範囲では確認できない。"
stars: 63
forks: 2
open_issues: 0
size_kb: 18570
commits_30d: 1
commits_90d: 15
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Machinedelusion/status/2126460309661524361"]
fetched_at: "2027-01-02T03:17:29.082851+00:00"
---

# I2VT: Improving and Expanding Video Editing Capabilities Without Videos

## 出来ること

- READMEによると、I2VTは動画編集モデルにテキスト指示による人物の動作・表情編集と動画のリライティング機能を追加する。公開モデルはI2VT-1.3B、I2VT-14B、I2VT-CoFの3種。これらは凍結した動画編集モデル上のLoRAとして提供される。

## 目的・背景

- 画像編集モデルを教師として、動画を使わず単一画像だけで動画編集モデルを追加学習し、新しい編集タスクへ拡張する手法として説明されている。READMEにはOpenVE++ベンチマークとI2VT-17K学習セットの公開も記載されている。

## 依存関係

- READMEの導入例はPython 3.10以上で、`pip install -e '.[training,evaluation]'`を実行する。推論には各モデルの基盤動画編集モデルとLoRA重みが必要。I2VT-CoFの例ではVideoCoFとFusionX LoRAも取得する。

## 実行条件

- READMEには必要なGPU、VRAM、OSの要件が明記されていない。基盤モデルの重みは各作者のライセンスで公開され、本リポジトリでは再配布しないと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、Python 3.10以上の環境で`pip install -e '.[training,evaluation]'`を実行する。README記載の基盤モデルとI2VT LoRAを`$I2V_ASSET_ROOT/checkpoints`以下へ取得し、`python scripts/infer_video.py --config <設定YAML> --checkpoint <LoRA重み> --video <入力動画> --prompt <編集指示> --output-dir <出力先>`で推論する。I2VT-14Bは高ノイズ側のチェックポイントを指定し、低ノイズ側の重みも同じディレクトリに置く。

## 変更履歴

- 2027-01-02: 初回登録
