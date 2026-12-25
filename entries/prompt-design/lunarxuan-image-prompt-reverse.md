---
name: "Image Prompt Reverse"
genre: "prompt-design"
url: "https://github.com/LunarXuan/image-prompt-reverse"
flags: ["unverified"]
risk_notes: "生成画像の比較結果は作者の報告。再現度は利用する画像生成モデルにも依存する。依存パッケージやOS別の実行要件は取得済みREADMEでは確認できない。"
repo: "LunarXuan/image-prompt-reverse"
stars: 1592
forks: 160
open_issues: 2
size_kb: 61291
language: "unknown"
created: "2026-09-01"
updated: "2026-11-27"
archived: false
license: "GPL-3.0"
commits_30d: 3
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123395364502097977"]
fetched_at: "2026-12-25T02:24:07.232583+00:00"
---

# Image Prompt Reverse

## 出来ること

- 参照画像の全体再現、画風の転用、構図の転用、生成結果に合わせたプロンプト修正に対応するSkill。構図、光、色、材質などを分析し、原則として中国語と英語の正向きプロンプトを出力する。対象モデルが独立した負面プロンプトに対応し、除外すべき具体的な偏差がある場合に負面プロンプトを付ける。複数画像から配色と配置を分けて参照する使い方も記載されている。

## 目的・背景

- 画像の視覚的特徴を言語化し、画像生成用の指示に変換する。READMEでは、相似度に影響する3～5個の視覚的特徴を優先し、内容と画風を分離する分析方法を説明している。作者はカップの皿が切れる例で、占有率と余白の記述を修正した後に2回とも改善したと報告している。

## 依存関係

- 取得済みREADMEでは外部パッケージや追加APIの必須要件は確認できない。Skill本体と分析用の参照文書を必要に応じて読み込む構成が説明されている。

## 実行条件

- READMEはCodexとClaude Code向けのAgent Skillとして紹介している。画像を参照できる環境で利用する。負面プロンプトの出力は対象画像生成ツールの対応状況と具体的な偏差に依存する。OS別要件は不明。

対応言語: 正向きプロンプトは中国語・英語の意味を揃えて出力する仕様。単一言語の指定も可能と記載されている。（出典: https://github.com/LunarXuan/image-prompt-reverse）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 画像を提示して `$image-prompt-reverse` を呼び出し、残したい特徴を指定する。READMEの例は `用 $image-prompt-reverse 反推这张风景照，保留河道走向、山脊位置和明暗关系。`。修正時は原画像と生成結果を提示し、修正箇所を指定する。

## 変更履歴

- 2026-12-25: 初回登録
