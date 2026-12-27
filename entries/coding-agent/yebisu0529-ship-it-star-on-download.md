---
name: "star-on-download"
genre: "coding-agent"
url: "https://github.com/yebisu0529-ship-it/star-on-download"
repo: "yebisu0529-ship-it/star-on-download"
stars: 5
forks: 0
open_issues: 0
size_kb: 3626
language: "unknown"
created: "2026-12-27"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/studio_yebisu/status/2137114332869833169"]
fetched_at: "2026-12-27T15:29:53.119155+00:00"
---

# star-on-download

## 出来ること

- 直接依頼したツールやモデルの導入・ダウンロードが成功した後、配布元ごとに一度、GitHubリポジトリにはStar、Hugging Faceのモデル・データセット・SpacesとModelScopeのモデル・データセット・Studiosには、本人ログイン済みの公式UIにLikeボタンがある場合にLikeを付ける。既存のStarやLikeは変更しない。指定した会話や共有された履歴の抜粋から過去の依頼候補を出し、選んだものだけを記録する。

## 目的・背景

- ダウンロードしたツールやモデルの配布元を後から見つけやすくし、作者への感謝を伝えるためのスキル。インストールだけではアカウント操作に同意したことにならず、利用するサービスを選んで明示的に有効化する。

## 依存関係

- READMEではGitHubのStar操作に認証済みのgh CLIを使用すると説明。Hugging FaceとModelScopeでは、本人ログイン済みの公式UIにLike操作がある場合に限るとしている。

## 実行条件

- README記載の導入コマンドは `npx skills add yebisu0529-ship-it/star-on-download --skill star-on-download`。手動導入ではスキルフォルダーを `.agents/skills/star-on-download/` にコピーする。インストール後、対象サービスを選んで有効化する必要がある。常駐プログラムはないとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add yebisu0529-ship-it/star-on-download --skill star-on-download` で導入する。2. 使いたいサービスを指定してスキルを有効化する。3. 依頼した導入やダウンロードが成功すると、対象サービス上にStarまたはLikeを付ける。過去の依頼分は候補を表示させ、選んだ番号だけを指定する。

## 変更履歴

- 2026-12-27: 初回登録
