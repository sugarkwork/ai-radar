---
name: "video-prompt-director"
genre: "prompt-design"
url: "https://github.com/dichenxiang/video-prompt-director"
repo: "dichenxiang/video-prompt-director"
license: "unknown"
stars: 89
language: "Python"
created: "2026-11-02"
updated: "2026-12-28"
forks: 16
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 11
size_kb: 252
archived: false
flags: ["unverified"]
risk_notes: "READMEは生成動画が対応ツール側で別途必要と説明している。各モデル系列の機能・適合内容はREADMEの記述であり、独立した動作検証は未確認。利用可能な機能は各ツールの入口によって異なる。LICENSEはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138123915989815597"]
fetched_at: "2027-01-01T00:10:30.527985+00:00"
---

# video-prompt-director

## 出来ること

- READMEによると、短い発想から複数の撮り方を提示して選択後に動画用プロンプトを作成できる。既存脚本のショット分割、ショット単位の修正、選択済みの人物・ストーリー・台詞を保ったモデル別プロンプト作成、参考画像・動画の役割指定にも対応する。動画生成そのものは別の対応ツールで行う。

## 目的・背景

- 動画プロンプト作成を選択式で進め、各案の画面上の違いを説明してから詳細化することを目的としている。

## 依存関係

- 通常の質問応答や原稿作成ではスクリプト実行不要。任意のショット検査はPython 3.10以上の標準ライブラリを使用し、動画のフレーム取得にはFFmpegとFFprobeが別途必要とREADMEに記載。

## 実行条件

- GitHubリポジトリを読めてSkillのインストールに対応するAIアシスタント、またはアシスタントのskillsディレクトリへの配置を想定。生成動画の作成には別途対応ツールが必要で、利用可能な機能は入口ごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AIアシスタントに「帮我安装这个 Skill：https://github.com/dichenxiang/video-prompt-director」などと依頼するか、アシスタントのskillsディレクトリで `git clone https://github.com/dichenxiang/video-prompt-director.git` を実行する。初回例として、赤い風船が海辺の鐘楼を通過する場面について3種類の撮り方を提示し、選択を待つよう依頼する。

## 変更履歴

- 2027-01-01: 初回登録
