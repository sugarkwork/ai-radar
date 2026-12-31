---
name: "WebShop"
genre: "agent-framework"
url: "https://github.com/princeton-nlp/WebShop"
repo: "princeton-nlp/WebShop"
license: "MIT"
stars: 626
language: "Python"
created: "2022-07-17"
updated: "2024-09-06"
forks: 110
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 47810
archived: false
flags: ["unverified"]
risk_notes: "READMEではPython 3.8.13とJavaをセットアップ条件として案内し、setup.shが依存関係・商品データ・spaCy en_core_web_lgモデル等を取得すると説明している。README記載の環境・手順の現在の再現性は未確認。READMEはライセンス詳細をLICENSE.mdに委ねており、添付内容だけではMITという測定値とライセンス条件を照合できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2138266198903279884"]
fetched_at: "2026-12-31T10:50:13.208807+00:00"
---

# WebShop

## 出来ること

- 模擬ECサイト環境で、自然言語の指示に基づいて商品を探し、複数種のウェブページを操作するエージェントを研究・評価する。HTML形式のWebShop環境と、余分なメタデータを除いたテキスト形式の環境がある。テキスト環境はGymインターフェースで利用する例がREADMEに掲載されている。

## 目的・背景

- 論文「WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents」の結果を再現するための実装。READMEは、環境に118万件の商品と12,087件のクラウドソーシング指示が含まれると説明し、指示理解、検索語の再構成、ページ上のノイズへの対処、探索戦略を課題として挙げている。

## 依存関係

- README記載のセットアップではPython 3.8.13、Java、Anaconda環境、requirements.txtのPython依存関係、spaCy en_core_web_lgモデルを使う。HTML環境のサイト起動にはChromeと互換性のあるChromeDriverが必要。画像特徴を使うモデルではResNet特徴ファイルが任意で必要とされる。

## 実行条件

- READMEはPython 3.8.13とJavaのインストール後、Anaconda環境を作成してsetup.shを実行する手順を案内している。setup.shには商品・指示データ等のダウンロードが含まれ、データ量はsmall（ランダムな1,000商品）またはallから選択できる。HTML環境はrun_dev.shで起動し、テキスト環境はWebAgentTextEnv-v0の例または付属スクリプトで利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、README記載のPython 3.8.13とJavaを用意する。Anaconda環境を作成・有効化して ./setup.sh -d small を実行し、HTML環境は ./run_dev.sh、テキスト環境はREADMEの gym.make('WebAgentTextEnv-v0', observation_mode='text', num_products=...) の例を使う。READMEはこれらの手順を示しているが、現在の環境での実行結果は未確認。

## 変更履歴

- 2026-12-31: 初回登録
