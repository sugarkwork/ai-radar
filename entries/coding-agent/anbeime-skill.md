---
name: "Skill Store"
genre: "coding-agent"
url: "https://github.com/anbeime/skill"
license: "unknown"
flags: ["unverified"]
risk_notes: "投稿はStar数による整理を述べる。READMEでは機能・出典・Star数による分類と日次同期を説明するが、更新日時順の並べ替えは確認できない。Codexでの動作条件はREADMEでは明示されていない。第三者技能は個別ライセンスを確認する必要がある。 GitHub APIでライセンスを確認できていません。"
repo: "anbeime/skill"
stars: 10739
forks: 954
open_issues: 72
size_kb: 471739
language: "Python"
created: "2026-02-02"
updated: "2026-12-25"
archived: false
commits_30d: 86
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2133568398541889946"]
fetched_at: "2026-12-25T02:45:57Z"
---

# Skill Store

## 出来ること

- 技能をカテゴリや出典、Star数で探し、JSON・CSVで索引を利用できる。READMEはローカル技能106件、検索索引263件、待筛選を含む索引17,867件と区別している。全索引がインストール可能な技能という意味ではない。

## 目的・背景

- 文書処理、内容制作、開発などの技能を探す際に、skills/の配布物と外部索引を参照するためのリポジトリ。作者によれば索引と人気一覧は日次同期される。

## 依存関係

- requirements.txtにはrequests、beautifulsoup4、schedule、lxmlを記載。APIサーバー例用のFlaskとflask-corsも含まれる。

## 実行条件

- 更新スクリプトにはPythonとGit、依存パッケージの導入環境が必要。Windows用タスク設定もある。各技能の外部APIや実行環境は個別に確認する。独自技能等は署名と非商用条件があり、第三者技能には別条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/anbeime/skill.git で取得し、cd skill、pip install -r requirements.txt の順に進む。python main.py --once で一度更新し、python main.py --stats で統計を確認する。既存の技能を探すだけならskills/または公開索引を参照する。

## 変更履歴

- 2026-12-25: 初回登録
