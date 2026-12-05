---
name: "F3K Fashion Atelier"
genre: "image-gen"
url: "https://github.com/Rimor-dev/F3K_Fashion_Atelier"
repo: "Rimor-dev/F3K_Fashion_Atelier"
license: "MIT"
stars: 4
language: "JavaScript"
created: "2026-11-17"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 20393
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/wildmindai/status/2124957406979379666"]
fetched_at: "2026-11-24T02:37:54.655738+00:00"
---

# F3K Fashion Atelier

> 出典の確認日時: 2026-11-24 02:37 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Flux 3 Klein向けのComfyUIノードです。モデル、衣類、靴、頭部装飾、眼鏡、ピアス・イヤリング、装着するジュエリー、アクセサリー、ポーズの参照画像用に計10スロットを備え、画像群をひとつのconditioningにまとめます。`library_studio.json`のブロックや色指定、手動指示からプロンプトを構成し、JSONまたはLinear形式で出力できます。4・8・16ステップのカスタムsigmasプロファイル、サンプリング中のライブプレビュー、画像と`.txt`プロンプトの自動保存も記載されています。

## 目的・背景

- ファッション制作で、モデルや衣類などの参照画像を組み合わせた画像生成をComfyUI上で扱うためのノードとして紹介されています。

## 依存関係

- READMEは、ComfyUIが提供するtorch、numpy、Pillow、aiohttp以外に追加のPython依存関係はないとしています。短いプロンプトを拡張する任意機能のVLM Upsamplerは`clip_upsampler`（Qwen3.5-9B）を使うと記載されています。

## 実行条件

- ComfyUI用カスタムノードです。作者のREADMEにはComfyUI master（v0.45.0 + 22 commits）でテストしたとあります。ノードの表示場所は`F3K/atelier → 👗 F3K Fashion Atelier`と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従ってリポジトリをComfyUIのカスタムノードとして導入し、ComfyUIで`F3K/atelier → 👗 F3K Fashion Atelier`を開きます。参照画像スロットとプロンプトブロックを設定してワークフローに組み込みます。READMEはAKA ComfyUI Shellとの併用を推奨していますが、必須とは記していません。

## 変更履歴

- 2026-12-05: 初回登録
