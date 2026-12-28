---
name: "MOSS-Image"
genre: "image-gen"
url: "https://github.com/OpenMOSS/MOSS-Image"
repo: "OpenMOSS/MOSS-Image"
license: "Apache-2.0"
stars: 3401
language: "Python"
created: "2026-10-16"
updated: "2026-12-01"
forks: 202
open_issues: 42
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 25
size_kb: 85964
archived: false
flags: ["unverified"]
risk_notes: "能力や品質に関する説明は公式READMEの記述であり、独立した実測ではない。ComfyUI利用にはMOSS-Image対応のmaster/nightly版と依存関係が必要。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/LjGFFISRMx15932/status/2131080831821361184"]
fetched_at: "2026-12-28T02:23:56.177669+00:00"
---

# MOSS-Image

## 出来ること

- 公式READMEによると、MOSS-Image-BaseとMOSS-Image-SFTは画像生成モデルで、画像内の文字や視覚要素の配置制御、最大4Kトークンのプロンプト、アニメ・写実系などのスタイルを扱う。READMEは5B backboneと、独自タスク・領域へのfine-tuningにも言及している。これらの能力・品質は公式の説明であり、独立評価ではない。ComfyUIはネイティブ対応しており、対応するmaster/nightly版とComfyUI形式の重みを使う。

## 目的・背景

- 公式READMEは、画像内テキストの明瞭さ、文字や視覚要素のレイアウト制御、長いプロンプトへの対応を主要な特徴として掲げている。

## 依存関係

- READMEのComfyUI手順では、MOSS-Image対応のComfyUI master/nightly版と、その依存関係のインストールが必要。ComfyUI形式のモデル重みを使用する。

## 実行条件

- READMEに記載されたComfyUI利用条件は、MOSS-Image対応のComfyUI master/nightly版、必要な依存関係、ComfyUI形式の重み。README冒頭ではコードとモデル重みが公開されたと案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. MOSS-Image対応のComfyUI master/nightly版へ更新する。
2. ComfyUIの依存関係をインストールする。
3. ComfyUI形式の重みを用意し、内蔵ローダーで読み込む。
4. 公式READMEのUser guideにある推奨推論設定やレイアウト入力例を参照する。
READMEはこのComfyUI利用にMOSS-Image専用プラグインは不要としている。

## 変更履歴

- 2026-12-28: 初回登録
