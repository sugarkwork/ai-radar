---
name: "VibeFilming 2.0"
genre: "video-gen"
url: "https://github.com/chanlyccc/VibeFilming"
repo: "chanlyccc/VibeFilming"
license: "MIT"
stars: 125
language: "Python"
created: "2026-12-06"
updated: "2026-12-15"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 150910
archived: false
flags: ["unverified"]
risk_notes: "機能説明と手順はリポジトリREADMEの記載に基づく。実際の動作と再現性は未確認。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2130301381886333380"]
fetched_at: "2026-12-29T02:28:00.181155+00:00"
---

# VibeFilming 2.0

## 出来ること

- READMEによると、音楽・素材・briefから音声と画面の分析をまとめて脚本を作成し、Director Planで各ショットの素材、動画モデル、コード描画器などを選ぶ。画布で選定理由を確認し、音楽を再生しながら変更箇所を見直せるとしている。READMEには、Seedance生成映像、Canvasの重ね描画、ピクセルアート、3Dシーン、WebGLシーンを組み合わせた作例も掲載されている。これらの機能・作例はREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEでは、曲のビートや歌詞に合わせたショット計画と、各ショットの制作手段を同一の制作フローで扱う用途として紹介されている。歌詞のタイミングや切点を確認し、フィードバックに沿って映像を修正する作例が示されている。

## 依存関係

- READMEは、設定ファイルの `ark.api_key` を、開通済みの方舟テキスト・視覚・Seedream・Seedanceモデルで共用すると説明している。どのモデルが必須か、各モデルの個別の利用条件はREADMEの記載だけでは確定できない。

## 実行条件

- README記載のローカル導入条件は macOS または Linux と Python 3.10–3.13。`setup.sh` を実行して環境を準備し、`vibefilming.config.json` に `ark.api_key` を設定した後、`.venv/bin/python agentmain.py --open-studio` でStudioを開く手順が示されている。READMEは、免クラウドキーの例も案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：
```sh
git clone https://github.com/chanlyccc/VibeFilming.git
cd VibeFilming
bash setup.sh
```
生成された `vibefilming.config.json` に `ark.api_key` を設定し、次を実行する。
```sh
.venv/bin/python agentmain.py --open-studio
```
Studioで音楽をアップロードしてbriefを入力し、分鏡と予定切点を確認する。

## 変更履歴

- 2026-12-29: 初回登録
