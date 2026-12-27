---
name: "STDev / Steppe generative latent upscaler development codebase"
genre: "image-gen"
url: "https://github.com/tensorforger/STDev"
repo: "tensorforger/STDev"
license: "Unlicense"
stars: 5
language: "Python"
created: "2026-10-28"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 35
commit_cadence: "daily"
commits_90d: 97
size_kb: 12274
archived: false
flags: ["unverified"]
risk_notes: "元投稿が説明するComfyUIノードと配布モデルは、このリポジトリとは別の本番配布先としてREADMEに記載されている。本リポジトリ自体は開発・研究用コードベース。READMEの手順や性能の独立した再現確認はしていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124910861286326780"]
fetched_at: "2026-12-27T15:47:16.152324+00:00"
---

# STDev / Steppe generative latent upscaler development codebase

## 出来ること

- VAE潜在表現を拡大する生成モデル「Steppe」の研究・学習コードを提供する。READMEでは、生成型アップスケーラーと決定論的な潜在アップスケーラーの中間的な方式として説明されている。VAE間の潜在表現変換にも同じ方式を使うと記載されている。

## 目的・背景

- モデル／VAE／課題ごとの固定ベンチマークで短い学習実験を行い、研究段階で有効な構成を探索する。READMEによると、研究で推奨されたレシピをもとに、8 GPU環境で事前学習、1ステップ蒸留、小型studentの学習を行う構成も用意されている。

## 依存関係

- READMEのQuick startは `scripts/setup/bootstrap.sh flux2` を実行し、仮想環境、PyTorch、stdev、FLUX.2の重みをセットアップする。`.env` にHugging Face tokenとR2用の認証情報を置く説明がある。詳細な依存バージョンはここに添付されたREADMEだけでは確認できない。

## 実行条件

- READMEの例では、リポジトリのルートで `scripts/setup/bootstrap.sh flux2`、続いてモデル一覧確認とFLUX.2向けベンチマークのsmoke実行を行う。ComfyUIで開発用チェックポイントを試す場合は、リポジトリを `custom_nodes/` に置き、書き出したチェックポイントを `models/latent_upscale_models/` にコピーすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：
```bash
scripts/setup/bootstrap.sh flux2
python scripts/setup/download_models.py --list
python scripts/benchmarks/latent_upscale.py --suite flux2 --reference oracle --smoke
```
これはREADMEに記載された手順であり、実行結果は独立確認していない。

## 変更履歴

- 2026-12-27: 初回登録
