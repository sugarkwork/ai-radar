---
name: "Paper Demo Agent"
genre: "agent-framework"
url: "https://github.com/wshuai190/PaperDemoAgent"
repo: "wshuai190/PaperDemoAgent"
license: "MIT"
stars: 18
language: "Python"
created: "2026-03-01"
updated: "2026-03-21"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8694
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・品質に関する説明は作者の記述であり、独立した動作・実用性の確認はない。API利用料金、利用上限、アカウントやカードの要件はREADMEから確認できない。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/awe0_io/status/2120876951300940035"]
fetched_at: "2026-12-07T14:30:18.988390+00:00"
---

# Paper Demo Agent

## 出来ること

- 公式READMEでは、論文を解析し、Gradio／Streamlitアプリ、HTMLスライド・PowerPoint・LaTeX、プロジェクトページ・README・ブログ、Mermaid・Cytoscape.js・Graphviz図などを生成すると説明されています。arXiv、URL、ローカルPDF、テキストを入力として受け付けると記載されています。これらはREADMEに記載された機能説明です。

## 目的・背景

- 科学論文の内容を、操作できるデモや図、プレゼンテーション、ページなどの形式にすることを目的とするツールです。

## 依存関係

- Pythonパッケージとしてインストールします。READMEではGraphviz形式の図にシステムの`dot`バイナリ、LaTeX／Beamer出力にTeXディストリビューションが必要とされています。

## 実行条件

- READMEのバッジにはPython 3.9+とあります。プロバイダーとしてAnthropic、OpenAI、Gemini、DeepSeek、Qwen、MiniMaxが記載されています。利用するプロバイダーの認証情報が必要で、Claude CodeやGemini CLI等の認証情報を使う方法もREADMEに示されています。料金や利用上限などの条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`pip install paper-demo-agent`でインストールし、`paper-demo-agent demo 1706.03762`でarXiv論文からデモを生成します。UIを使う場合は`paper-demo-agent ui`を実行します。Anthropicを指定する例は`paper-demo-agent demo 1706.03762 --provider anthropic`です。

## 変更履歴

- 2026-12-07: 初回登録
