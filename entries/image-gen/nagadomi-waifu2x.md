---
name: "waifu2x"
genre: "image-gen"
url: "https://github.com/nagadomi/waifu2x"
repo: "nagadomi/waifu2x"
license: "MIT"
stars: 28253
language: "Lua"
created: "2015-05-17"
updated: "2023-05-04"
forks: 2642
open_issues: 154
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 709513
archived: false
flags: ["unverified"]
risk_notes: "README記載の開発環境・インストール手順はUbuntu 16.04、Torch7、CUDAを前提とする旧来の内容。現在の環境での実用性・再現性は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134052336356229311"]
fetched_at: "2026-12-23T04:30:16.952543+00:00"
---

# waifu2x

## 出来ること

- 公式READMEはwaifu2xを、畳み込みニューラルネットワークによるアニメ調画像の超解像ツールと説明し、写真にも対応すると記載。CLIではノイズ除去、2倍拡大、ノイズ除去と2倍拡大の組み合わせを指定できる。これらはREADMEの機能説明であり、画質や速度の独立評価ではない。

## 目的・背景

- READMEによると、waifu2xはSRCNNに着想を得ており、開発はnunifリポジトリへ移行済み。

## 依存関係

- README記載の依存先はNVIDIA GPU、Torch7、NVIDIA CUDA、およびlua-csnappy、md5、uuid、csvigo、turbo。

## 実行条件

- READMEのCLI環境構築例はUbuntu 16.04で、CUDAとTorch7を導入し、Luaモジュールをインストールする手順。現行OS・依存バージョンとの適合性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Luaモジュールを導入後、2倍拡大は `th waifu2x.lua -m scale -i input_image.png -o output_image.png`、ノイズ除去は `th waifu2x.lua -m noise -noise_level 1 -i input_image.png -o output_image.png`。写真モデルを使う例は `-model_dir models/photo` を追加する。手順は公式READMEに記載されているが、実行検証はしていない。

## 変更履歴

- 2026-12-23: 初回登録
