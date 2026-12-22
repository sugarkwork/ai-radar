---
name: "Clarity-Upscaler"
genre: "image-gen"
url: "https://github.com/philz1337x/clarity-upscaler"
repo: "philz1337x/clarity-upscaler"
license: "AGPL-3.0"
stars: 5194
language: "Python"
created: "2024-03-15"
updated: "2025-03-06"
forks: 536
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 32232
archived: false
flags: ["unverified"]
risk_notes: "READMEはFluxアップスケーリングがClarityAI.coのアプリとAPI限定で、オープンソースではないと説明している。公開リポジトリのコードで利用できる機能との境界に注意。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:49:02.994248+00:00"
---

# Clarity-Upscaler

## 出来ること

- 画像のアップスケーリングと補正を行うAI画像ツール。READMEはCog実装として説明し、ComfyUIやA1111から使う方法も案内している。READMEの更新欄には出力形式としてJPG、PNG、WebPの対応が記載されている。

## 目的・背景

- 作者は、オープンソース版に加えて有料版も開発しているとREADMEで説明している。FluxアップスケーリングはアプリとAPIのみで、オープンソースではないと明記されている。

## 依存関係

- Cogを使う実装。READMEはCogに不慣れな利用者にはComfyUIやA1111などの利用を勧めている。追加の依存関係はREADMEの提示内容から確認できない。

## 実行条件

- Cogで実行する場合、READMEは先に`download_weights.py`を実行し、その後`cog predict -i image="link-to-image"`を使う手順を示している。画像URLの指定が必要。実機での動作と必要な計算資源は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Cogの案内に従って`download_weights.py`を実行する。
2. `cog predict -i image="link-to-image"`を実行し、`link-to-image`を入力画像のURLに置き換える。

この手順と機能説明は公式READMEに基づく。実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
