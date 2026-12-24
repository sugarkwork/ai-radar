---
name: "obsidian-wiki"
genre: "agent-framework"
url: "https://github.com/Ar9av/obsidian-wiki"
repo: "Ar9av/obsidian-wiki"
license: "MIT"
stars: 4086
language: "Python"
created: "2026-04-06"
updated: "2026-12-23"
forks: 406
open_issues: 14
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 23408
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は作者の説明であり、独立した実機検証は未確認です。CLI本体のPython実行条件は、添付README内で確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135836844306866335"]
fetched_at: "2026-12-24T05:31:26.093876+00:00"
---

# obsidian-wiki

## 出来ること

- READMEによると、AIエージェントがMarkdown形式の知識ページを作成・整理し、リンクで相互接続するためのスキルを提供します。資料や会話、URLなどの取り込み、引用付きの質問応答、セッション記録、リンク切れや矛盾の検査などを案内しています。Obsidianのグラフ表示や、ローカルWebビューアも説明されています。これらはREADMEに記載された機能で、独立した動作検証は未確認です。

## 目的・背景

- READMEでは、過去に解決した問題や知識がチャットログなどに埋もれて再利用しにくい問題に対し、学んだ内容を相互リンクしたMarkdownページにまとめ、継続的に更新する仕組みとして説明しています。作者はAndrej Karpathyの「LLM Wiki」パターンを着想元として挙げています。

## 依存関係

- READMEでは、スキルはMarkdownファイルで、エージェントが読み込んで実行すると説明されています。基本セットアップはpipでインストールする手順です。Webビューアには `obsidian-wiki[server]` の追加インストールが案内されています。Webビューアの質問応答ではClaude Codeのサブスクリプションまたは設定画面に保存するAnthropic APIキーを使うと記載されています。

## 実行条件

- README記載の最短手順は `pip install obsidian-wiki` と `obsidian-wiki setup --vault ~/brain` です。Webビューアを使う場合は `pip install 'obsidian-wiki[server]'` とし、Python 3.10以降と記載されています。CLI本体の必要Pythonバージョンや、各エージェント・OSの詳細な対応条件は添付READMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install obsidian-wiki` を実行します。
2. `obsidian-wiki setup --vault ~/brain` でVaultをセットアップします。セッションフックを登録したくない場合は `--no-hooks` を指定します。
3. 利用するエージェントで「set up my wiki」と指示し、READMEにある `/wiki-capture`、`/wiki-query` などのスキルを使います。

## 変更履歴

- 2026-12-24: 初回登録
