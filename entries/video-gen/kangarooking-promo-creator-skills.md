---
name: "Promo Creator Skills"
genre: "video-gen"
url: "https://github.com/kangarooking/promo-creator-skills"
repo: "kangarooking/promo-creator-skills"
license: "MIT"
stars: 135
language: "Python"
created: "2026-05-11"
updated: "2026-05-12"
forks: 19
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23254
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順や依存条件は実行・再現性を独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2131644943139791122"]
fetched_at: "2026-12-27T13:29:53.231082+00:00"
---

# Promo Creator Skills

## 出来ること

- 商品紹介動画の制作を、商品調査と企画 brief、ショット単位の絵コンテ、素材計画、HyperFramesでの編集・レンダリング、BGM設計、納品チェックリストに分けて進めるスキル群です。各段階でMarkdownやソースファイルを残し、後続工程に進む前に修正できる構成とREADMEは説明しています。README記載の機能・制作上の効果は作者による説明で、独立した実行確認はありません。

## 目的・背景

- 作者は、映像の見た目を先に作るのではなく、商品の価値、観客に最初に伝える内容、根拠となる素材、ショットごとの情報展開を先に整理する制作方法として紹介しています。

## 依存関係

- READMEに記載された環境依存はNode.js 22以上、HyperFrames CLI、FFmpeg、Python 3.10以上、Pythonのrequestsパッケージです。Mureka APIを使ったBGM生成は任意で、実生成にはMUREKA_API_KEYが必要とされています。

## 実行条件

- READMEは `npx skills add kangarooking/promo-creator-skills` による導入を案内しています。対応しないskill runnerでは、`promo-*` フォルダをagentのskillsディレクトリへ手動コピーする方法も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、agentに対象のGitHubリポジトリURLを渡してpromo-workflowで60秒の商品紹介動画を依頼します。素材がある場合はpromo-editorとpromo-music-makerを使う例もあります。まずbriefとstoryboardを作る依頼例も掲載されています。

## 変更履歴

- 2026-12-27: 初回登録
