---
name: "绘本英语短动画 Skill"
genre: "video-gen"
url: "https://github.com/10291124jcjc-dotcom/guiji-storybook-english"
repo: "10291124jcjc-dotcom/guiji-storybook-english"
license: "unknown"
stars: 48
language: "Python"
created: "2026-11-28"
updated: "2026-11-28"
forks: 11
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 20758
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。動画生成は複数の外部サービスや個別API設定に依存し、READMEでは使用者自身のインターフェースと認可で有料生成すると説明されている。日本語対応は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/shenghouxuyao/status/2127350720299254006"]
fetched_at: "2026-12-01T00:36:51.199402+00:00"
---

# 绘本英语短动画 Skill

## 出来ること

- 英語の一文または生活場面から、15〜20秒程度の二次元絵本風短編アニメーションを作るCodex Skill。劇本作成、参考画像の生成、動画生成、台詞・動作・数量・キャラクターの確認、実際の音声に合わせた字幕追加の手順を含む。

## 目的・背景

- 英語を目に見える動作として描き、登場人物が実際に何かをする短い映像にする。角色、天候、場所は各話の脚本に合わせ、線や色面、絵本風の質感を揃える方針。

## 依存関係

- Codexのskillsディレクトリに配置して利用する。画像生成には内蔵ImageGen、動画生成にはRenoise MCPまたはOpenRouter、MiniMax、Kie.aiなどの第三者REST APIを利用できるとREADMEに記載。各モデルの時間、参考画像、音声パラメータは個別に確認する。

## 実行条件

- Windows向けのgit cloneによるインストール例がある。新しい会話を開始し、Skill名と作りたい短編の内容を指定する。第三者APIを使う場合は、利用するサービスの設定・認可・料金条件に従う。

対応言語: 動画内の英語表現と中英字幕の例が記載されている。自由入力や生成内容として他の自然言語を扱えるか、また音声認識・音声合成の対応言語はREADMEから確認できない。（出典: https://github.com/10291124jcjc-dotcom/guiji-storybook-english）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをCodexのskillsディレクトリへ配置する。2. 新しい会話で「$guiji-storybook-english」と依頼し、場面や英語表現を指定する。3. 脚本と独立した参考画像を作る。4. 対応する動画生成手段で生成し、台詞・動作・数量・角色の一貫性を確認して字幕を加える。

## 変更履歴

- 2026-12-04: 初回登録
