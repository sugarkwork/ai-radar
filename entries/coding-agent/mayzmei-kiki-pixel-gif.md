---
name: "Kiki Pixel GIF"
genre: "coding-agent"
url: "https://github.com/Mayzmei/kiki-pixel-gif"
repo: "Mayzmei/kiki-pixel-gif"
license: "MIT"
stars: 44
language: "Python"
created: "2026-11-06"
updated: "2026-11-06"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 41396
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131675440330748119"]
fetched_at: "2026-12-27T10:51:34.107184+00:00"
---

# Kiki Pixel GIF

## 出来ること

- READMEによると、GPT Image 2.6でキャラクター等の画像から4×4・16フレームのスプライトシートを生成し、`scripts/sprite2gif.py`でGIF等に変換する。スクリプトはグリッド分割、背景処理、フレーム位置合わせ、ループ境界の比較、フレームごとの表示時間設定に対応すると説明されている。白背景GIF・透過GIF・スプライトシート・フレームPNG・任意でMP4を出力する。READMEの例と数値は作者が掲載したもので、独立した実測ではない。

## 目的・背景

- 作者は、同じ結果を得やすくするため、エージェント向けスキルとしてプロンプトをまとめたとしている。画像生成からGIF作成までをエージェントに依頼する方法と、画像生成・変換を手動で行う方法の両方を案内している。

## 依存関係

- 手動実行の例では `pillow`、`numpy`、`scipy` を `pip install` する。画像生成にはGPT Image 2.6を使う説明があり、OpenAI API経由の手順ではAPI利用が必要。

## 実行条件

- READMEは `python3 scripts/sprite2gif.py` の実行例を掲載している。エージェント利用では `SKILL.md` を読めるClaude Code、Codex等を想定。ブラウザ版は `docs/index.html` とGitHub Pagesについて記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手動の場合、README記載のユニバーサルプロンプトに動作を指定し、参照画像とともにGPT Image 2.6でスプライトシートを生成する。次に `pip install pillow numpy scipy` を実行し、例として `python3 scripts/sprite2gif.py sheet.png -o out/mychar_walk --fps 12 --anchor-x mass --mp4` を使う。コマンドや生成画像の動作確認はここでは行っていない。

## 変更履歴

- 2026-12-27: 初回登録
