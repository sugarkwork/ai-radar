---
name: "Ideogram 4.6 dev"
genre: "image-gen"
url: "https://github.com/ideogram-oss/ideogram4.6"
repo: "ideogram-oss/ideogram4.6"
license: "Apache-2.0"
stars: 380
forks: 32
open_issues: 18
size_kb: 9573
language: "Python"
created: "2026-12-02"
updated: "2026-12-09"
archived: false
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134905101546606943"]
fetched_at: "2026-12-21T14:47:20.697972+00:00"
---

# Ideogram 4.6 dev

## 出来ること

- テキストからの画像生成と、参照画像を使った編集。複数の参照画像から被写体・製品・画風を組み合わせることもできる。作者は逐次編集で指定箇所以外の保持を目指すと説明している。

## 目的・背景

- 同じ画像を繰り返し編集する用途向け。READMEによるとRapidataの複数ステップ画像編集ランキングで2026年12月9日時点の首位。Precise Edit・High Qualityで評価された結果。独立した実測は行っていない。

## 依存関係

- PyTorchとtorchvisionを機材に合わせて先に導入する。配布容量にはテキストエンコーダー、VAE、2.9 GBのmagic-prompt LoRAを含む。

## 実行条件

- READMEではbf16は38 GB、fp8は21 GB、nf4は14 GB。作者によるとfp8/nf4は24 GB GPU 1枚に収まる。nf4の対応機材はCUDA・ROCm。Diffusers対応はbf16のみ。重みはHugging Faceで利用条件への同意と認証が必要。コードはApache-2.0、重みは別ライセンスで、年商100万米ドル未満の企業には商用利用も許可される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://pytorch.org/get-started/locally/ の手順でPyTorchとtorchvisionを導入する。
2. リポジトリのディレクトリで `pip install .` を実行する。開発時は `pip install -e .` を使う。
3. 使用するHugging Faceモデルページで Agree and access repository を選び、認証する。未認証では404 / GatedRepoErrorになるとREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
