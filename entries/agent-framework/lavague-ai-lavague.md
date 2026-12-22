---
name: "LaVague"
genre: "agent-framework"
url: "https://github.com/lavague-ai/LaVague"
repo: "lavague-ai/LaVague"
license: "Apache-2.0"
stars: 6406
language: "Python"
created: "2024-02-26"
updated: "2025-01-21"
forks: 577
open_issues: 108
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 100444
archived: false
flags: ["unverified"]
risk_notes: "READMEの例はデフォルトのOpenAI API設定を使い、有効なOPENAI_API_KEYが必要と記載されている。API利用料金は選択モデル、目標の複雑さ、対象サイトに依存する。実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135046386479767878"]
fetched_at: "2026-12-22T01:45:55.529428+00:00"
---

# LaVague

## 出来ること

- 公式READMEは、LaVagueを開発者が利用者向けのAI Webエージェントを構築するためのオープンソースフレームワークと説明している。World Modelが目標と現在のWebページ状態から指示を生成し、Action Engineが指示をSeleniumまたはPlaywrightなどの操作コードに変換して実行するとしている。Selenium、Playwright、Chrome拡張の各ドライバーを挙げ、機能対応には差があると記載。

## 目的・背景

- Web操作の目標を与えて必要な操作を生成・実行するエージェントを構築するためのフレームワーク。READMEには、Hugging FaceのDiffusersインストール手順を表示する目標例や、PEFTのquick tourを進める例が掲載されている。

## 依存関係

- READMEの例はデフォルトのOpenAI API設定を使用し、環境変数OPENAI_API_KEYに有効なAPIキーを設定する必要がある。READMEはモデルをカスタマイズ可能と説明している。

## 実行条件

- READMEに掲載された例ではPythonからSeleniumDriver(headless=False)を使い、Hugging Faceのドキュメントを開いてエージェントを実行する。PlaywrightとChrome拡張のドライバーもサポート対象として記載されているが、すべてのドライバーで全機能が使えるわけではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install lavague`。環境変数`OPENAI_API_KEY`に有効なキーを設定し、`from lavague.core import WorldModel, ActionEngine`、`from lavague.core.agents import WebAgent`、`from lavague.drivers.selenium import SeleniumDriver`を読み込む。`SeleniumDriver(headless=False)`、`WorldModel()`、`ActionEngine(selenium_driver)`から`WebAgent`を作り、`agent.get("https://huggingface.co/docs")`の後に`agent.run("Go on the quicktour of PEFT")`を呼ぶ。これはREADME掲載手順であり、実行結果は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
