---
name: "Regional Boxes for Forge Neo"
genre: "image-gen"
url: "https://github.com/eduardoabreu81/sd-regional-boxes-neo"
repo: "eduardoabreu81/sd-regional-boxes-neo"
license: "AGPL-3.0"
stars: 11
language: "JavaScript"
created: "2026-10-15"
updated: "2026-12-21"
forks: 2
open_issues: 0
commits_30d: 37
commit_cadence: "daily"
commits_90d: 75
size_kb: 2206
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123313582259499190"]
fetched_at: "2026-12-24T22:47:25.196553+00:00"
---

# Regional Boxes for Forge Neo

## 出来ること

- Forge Neo／reForge上で、画像モデル向けに領域ボックスを描き、モデルごとの形式に合わせたプロンプトを作成する。READMEでは、FLUX 3向け座標、Qwen-Image 2.1向け画像上のマーク、MOSS-Image向けレイアウト、Ming-Image向けレイヤー、Ideogram向けJSON captionを説明している。PAN 2では動画内の出来事やカメラ移動、被写体の動きを並べるタイムライン、MiniMax H3ではショットのタイムラインを作るとしている。

## 目的・背景

- 領域や配置をマウスまたはタッチ操作で指定し、座標を手入力したり画像編集ソフトを使ったりせずに、各モデルが読む形式へ変換する拡張として紹介されている。READMEの説明に基づく機能紹介で、独立した性能評価ではない。

## 依存関係

- READMEでは、最新のForge Neo（neoブランチ）またはreForge向けと説明。モデル別機能には対応する拡張が必要な場合があり、例としてFLUX 3 Image Klein、Qwen-Image 2.1、MOSS-Imageの各拡張を挙げている。

## 実行条件

- READMEの記載ではForge NeoのneoブランチまたはreForgeで使用する。Qwen-Image 2.1のreForge利用には、Qwen-Image 2.1拡張0.4.0以降とReference imagesの設定が必要。MOSS-Image機能にはMOSS-Image拡張0.1.2以降、ボックス内LoRAには同拡張0.1.8以降（または記載された代替機能）が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallation節に従ってForge Neo／reForgeへ拡張を導入し、対応モデルと必要なモデル別拡張を用意する。パネルでボックスまたはタイムラインを作り、各項目の内容を記入してWrite to promptを使う。モデル別の設定や画像編集時の手順はREADMEのHow to Use節を参照。

## 変更履歴

- 2026-12-24: 初回登録
