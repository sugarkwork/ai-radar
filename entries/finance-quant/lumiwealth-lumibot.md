---
name: "LumiBot"
genre: "finance-quant"
url: "https://github.com/Lumiwealth/lumibot"
repo: "Lumiwealth/lumibot"
flags: ["unverified"]
risk_notes: "READMEの機能説明は作者による記述です。掲載された例の実行結果や収益性は独立確認されていません。READMEも単一エージェント例について「not a claim that this trading rule is profitable」と明記しています。"
stars: 2347
forks: 456
open_issues: 26
size_kb: 523788
language: "Python"
created: "2020-09-10"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135867295469629848"]
fetched_at: "2026-12-24T05:18:46.942127+00:00"
---

# LumiBot

## 出来ること

- 公式READMEによると、Pythonで取引戦略を作り、AIエージェントにプロンプトで判断させる方法、Pythonの決定的ルールを使う方法、両者を組み合わせる方法があります。同じ戦略クラスを過去データのバックテストや、対応ブローカーでのペーパー取引・ライブ取引に使えると説明されています。株式、オプション、先物、FX、暗号資産などの資産クラスも挙げられています。これらはREADMEに記載された機能説明で、独立した実機確認ではありません。

## 目的・背景

- AIによる市場調査・判断とPythonの戦略ルールを使い、バックテストからブローカー取引まで扱うためのオープンソースPythonフレームワークとして紹介されています。バックテスト例はAPIの使い方を示すもので、READMEは例のルールの収益性を主張していません。

## 依存関係

- READMEの最初のAIバックテスト例では `pip install lumibot` と `OPENAI_API_KEY` の設定を示し、Yahooの日次価格データとOpenAIモデルを使用すると説明しています。モデル呼び出しには料金がかかるとの記載があります。ほかの利用方法の依存関係は選ぶデータソース、モデル、ブローカー等によって異なります。

## 実行条件

- 最初のAIバックテスト例はPython 3.10以上と記載されています。READMEの例では `python my_ai_strategy.py` で実行し、バックテスト期間を2026-04-06から2026-04-11に設定しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上の環境で `pip install lumibot` を実行します。2. AI例を使う場合は `OPENAI_API_KEY` を設定します。3. READMEの例を `my_ai_strategy.py` として保存し、必要に応じて `system_prompt`、期間、戦略を編集します。4. `python my_ai_strategy.py` を実行し、判断記録、注文、バックテストチャートを確認します。例の実行や収益性は独立確認されていません。

## 変更履歴

- 2026-12-24: 初回登録
