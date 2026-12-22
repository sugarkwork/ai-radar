---
name: "U²-Net (U Square Net)"
genre: "image-gen"
url: "https://github.com/xuebinqin/U-2-Net"
repo: "xuebinqin/U-2-Net"
license: "Apache-2.0"
stars: 9914
language: "Python"
created: "2020-05-04"
updated: "2024-06-26"
forks: 1611
open_issues: 253
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 68541
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:44:41.800612+00:00"
---

# U²-Net (U Square Net)

## 出来ること

- 公式READMEでは、U²-Netを顕著物体検出の研究実装として紹介し、背景除去の例を掲載している。READMEはアプリやウェブサービスへの統合事例も挙げているが、各事例の現在の稼働状況や性能はここでは確認していない。

## 目的・背景

- 2020年のPattern Recognition掲載論文「U²-Net: Going Deeper with Nested U-Structure for Salient Object Detection」の公式リポジトリ。READMEには背景除去やポートレート生成などの応用例が記載されている。

## 依存関係

- 提示されたREADME本文からは、依存パッケージの一覧を確認できない。

## 実行条件

- READMEにはPlayTorch経由でAndroid/iOS端末上のデモを作成・実行できるとの記載がある。ローカル実行に必要なOS、Python版、依存パッケージは提示されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のポートレート合成例では、リポジトリをcloneし、`u2net_portrait.pth`を`./saved_models/u2net_portrait/`に置いてから、`python u2net_portrait_composite.py -s 20 -a 0.5`を実行する。`-s`はGaussian関数のぼかしsigma、`-a`は合成時の元画像のalpha weightと説明されている。この例は背景除去そのものの手順ではない。

## 変更履歴

- 2026-12-22: 初回登録
