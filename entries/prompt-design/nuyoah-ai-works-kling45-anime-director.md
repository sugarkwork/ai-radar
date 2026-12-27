---
name: "可灵 4.5 Preview 动漫导演"
genre: "prompt-design"
url: "https://github.com/nuyoah-ai-works/kling45-anime-director"
repo: "nuyoah-ai-works/kling45-anime-director"
license: "unknown"
stars: 134
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 27
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 476
archived: false
flags: ["unverified"]
risk_notes: "READMEは個人学習・非商用利用に限定し、商用利用や再配布などには作者の事前書面許可が必要と説明している。APIのlicense値はunknownで、添付資料にLICENSE本文はないため、ライセンスの詳細条件は未確認。対応言語は中文プロンプト出力の記載のみ確認でき、日本語対応は不明。実用性や生成結果は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2137049333522428196"]
fetched_at: "2026-12-27T09:38:25.125176+00:00"
---

# 可灵 4.5 Preview 动漫导演

## 出来ること

- 可灵 4.5 Preview向けに、短いアイデア、分鏡の概要、先頭・末尾フレーム素材から中文のアニメ動画プロンプトを組み立てるAgent Skill。READMEでは3～45秒の二维・2.5Dアニメを対象とし、複数の分鏡・脚本形式を選べるとしている。

## 目的・背景

- 動作の見え方、受け手側の動作、借力の余勢、カメラ位置や開示タイミングなどを考慮したプロンプト作成を支援する。READMEには、専門分野別の参照資料44件を同梱するとある。これらの機能・効果はREADME上の説明であり、独立した生成結果の検証はない。

## 依存関係

- READMEによると、付属するローカル検査スクリプトはPython 3.10以降の標準ライブラリのみを使い、オフラインで実行可能。Agent Skill全体の利用には、ローカルファイル読み取りと端末実行に対応するAgent環境が必要とされる。

## 実行条件

- 対象は可灵 4.5 Preview（Kling 4.5 Preview / kling-4.5-preview-cn）。READMEは時長や入力条件を2026年12月時点のPreviewでの実測記録に基づくものとし、将来の恒久仕様を保証しないと説明している。端末を使えない対話環境では、文書ルールによるテキスト確認のみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをAgent Skills対応環境のskillsディレクトリに配置し、references/とscripts/を含む全体をインストールする。Agentに「使用 $kling45-anime-director」と依頼し、動画の内容、秒数、入力画像の有無、希望する書式を伝える。READMEにはSkills CLI、Codexでの導入依頼、手動cloneの例がある。

## 変更履歴

- 2026-12-27: 初回登録
