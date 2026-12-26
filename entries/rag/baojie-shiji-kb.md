---
name: "史记知识库"
genre: "rag"
url: "https://github.com/baojie/shiji-kb"
repo: "baojie/shiji-kb"
license: "unknown"
stars: 3991
language: "HTML"
created: "2025-03-12"
updated: "2026-12-24"
forks: 640
open_issues: 57
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 799227
archived: false
flags: ["unverified"]
risk_notes: "データ規模、品質、分析結果、AIによる効果に関する記述はREADME上の作者説明で、独立確認していない。README記載のライセンスはCC BY-NC-SA 4.0。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ruyi3699/status/2123843567579988455"]
fetched_at: "2026-12-26T04:45:04.811847+00:00"
---

# 史记知识库

## 出来ること

- READMEによると、《史記》本文のエンティティを色分けして読み、知識索引から人物・地名などの項目へ移動できる。人物関係図、段落番号、検索・ズーム・ドラッグ対応の「史記地铁图」も案内されている。オンライン閲覧先としてGitHub Pagesと予備サイトが記載されている。

## 目的・背景

- READMEは、約57万字の《史記》をAIで構造化し、知識ネットワークとして探索できるようにするプロジェクトと説明している。方法論資料として、パイプライン手順書、メタスキル資料、技術記事へのリンクも掲載されている。

## 依存関係

- READMEで確認できるローカル起動例はPython 3を使う。ほかの依存関係は、提示されたREADME範囲では確認できない。

## 実行条件

- READMEにはWikiサーバーの起動例として `python3 wiki/server/serve.py wiki/public 8000` が記載されている。ブラウザーで開くURLは提示されたREADMEでは伏せられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- オンライン利用はREADME記載のGitHub Pagesまたは予備サイトを開く。ローカル利用はリポジトリのルートで `python3 wiki/server/serve.py wiki/public 8000` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
