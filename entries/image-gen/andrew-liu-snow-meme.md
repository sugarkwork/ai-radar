---
name: "Snow Meme"
genre: "image-gen"
url: "https://github.com/Andrew-liu/snow-meme"
repo: "Andrew-liu/snow-meme"
license: "MIT"
stars: 6
language: "Python"
created: "2026-11-05"
updated: "2026-11-27"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 5095
archived: false
flags: ["unverified"]
risk_notes: "生画像の生成はホストツールまたは設定した提供元に依存する。提供元やモデルにより利用できる機能が異なる。READMEの説明に基づく登録で、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/xueyu1125/status/2120454206473609461"]
fetched_at: "2026-12-02T10:21:17.292048+00:00"
---

# Snow Meme

## 出来ること

- 参考画像を使い、人物・ペット・キャラクターの特徴を保ちながら、独立した動きと文言の動く表情スタンプを作成する。既定は16枚で、3枚のプレビュー後に残りを進める。中国語テキストは生成時に描かず、付属フォントでローカル配置でき、文字なしにも対応する。8フレーム画像の合成、4つのキーポーズからの補間、提供元が対応する場合のGIF生成という3つの経路が記載されている。

## 目的・背景

- 同じキャラクターの特徴を各スタンプで保ちつつ、表情や動きを個別に調整できるスタンプ一式の作成を支援する。READMEは、生成モデルがキャラクターを描き間違える可能性があり、プレビューと各画像の確認で問題を見つけるとしている。

## 依存関係

- ローカル処理器にはPython 3.10以降、Pillow、NumPyが必要。生画像生成はホストの画像生成ツール、または設定済みの提供元に依存する。スクリプトのAPI経路では提供元のURL、キー、モデルの設定が必要とされる。

## 実行条件

- Claude CodeまたはCodex向けのSkillとしてインストールできる。ローカル処理は初期化、素材取り込み、字幕配置、GIF合成を行う。画像生成ツールまたはAPIを呼び出す場合は参考画像とプロンプトを提供元へ送る。READMEは、WeChat向けの出力物があっても投稿前に現在のプラットフォーム要件を確認し、正式公開には権利資料と審査が必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skills CLIで `npx skills add Andrew-liu/snow-meme -s snow-meme -g` を実行して導入し、Python 3.10以降の環境に `requirements.txt` の依存関係をインストールする。Codexでは参考画像を添付し、`使用 $snow-meme，用这张参考图做默认 16 张中文动态表情包。先给我 3 张预览，确认后再继续。` のように依頼する。手動で進める場合は `init` で計画を作成し、素材を `accept` で登録、3枚分の素材をそろえて `build --preview` を実行する。

## 変更履歴

- 2026-12-04: 初回登録
