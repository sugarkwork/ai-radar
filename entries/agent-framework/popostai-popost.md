---
name: "Popost"
genre: "agent-framework"
url: "https://github.com/PopostAI/popost"
flags: ["unverified"]
risk_notes: "作者は対応エージェントや投稿元プラットフォームを列挙しているが、個別の互換性は未確認。動画生成モデルを使う例では外部APIキーまたはPopost提供モデルが必要とされる。料金条件の詳細は不明。 GitHub APIでライセンスを確認できていません。"
repo: "PopostAI/popost"
stars: 7178
forks: 504
open_issues: 2
size_kb: 15905
language: "TypeScript"
created: "2026-11-19"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134607494043324784"]
fetched_at: "2026-12-21T00:32:57.998771+00:00"
---

# Popost

## 出来ること

- 参照投稿のリンクと制作内容をエージェントに渡し、動画や画像投稿を再制作する。READMEによれば、完成メディアと編集可能なプロジェクトを生成し、エディターでテキスト・レイヤー・タイムラインを調整できる。投稿リンクをMy Inspirationsに保存する機能もある。

## 目的・背景

- SNS投稿の構成や動きを参考に、自分の題材や素材を使ったコンテンツを制作するためのSkill。作者はCodex、Claude Codeなど20以上のエージェントへの対応を説明している。

## 依存関係

- npmでpopostを導入する。READMEのAIプレゼンター動画例では、動画モデルのAPIキーまたはPopost提供モデルを使用する。

## 実行条件

- README記載のNode.js条件は ^20.19 または >=22.12。Skillsとコマンドラインツールを利用できるエージェントを使用する。標準のnpm導入ではパッチ・マイナー更新がバックグラウンドで行われると作者は説明している。POPOST_NO_AUTO_UPDATE=1で無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. エージェントに `npm install -g popost && popost install` を渡して導入する。
2. 参照投稿のURLと自分の題材・素材を渡す。
3. `Use Popost to remake this viral video, following its style, structure, and hook. My content: YOUR_IDEA` のように指示する。
4. 必要に応じてエージェントに修正を指示するか、編集画面で調整する。

## 変更履歴

- 2026-12-21: 初回登録
