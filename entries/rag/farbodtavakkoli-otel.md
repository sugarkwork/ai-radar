---
name: "Open Telco (OTel) AI"
genre: "rag"
url: "https://github.com/farbodtavakkoli/OTel"
repo: "farbodtavakkoli/OTel"
license: "Apache-2.0"
stars: 1869
language: "Python"
created: "2026-02-16"
updated: "2026-12-17"
forks: 946
open_issues: 11
commits_30d: 22
commit_cadence: "daily"
commits_90d: 99
size_kb: 5535
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるOTel 1.0の評価値、2.0の評価状況、データセットとモデルのライセンス条件は、確認したREADME範囲では裏付けられない。リポジトリのApache-2.0表示を、個別のデータセットやモデルの利用条件に適用しないこと。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TiagerBao/status/2133841454292168850"]
fetched_at: "2026-12-24T05:53:39.931310+00:00"
---

# Open Telco (OTel) AI

## 出来ること

- 通信分野向けのデータセット、ベンチマーク、オープンウェイトモデルと、LLMの追加学習・埋め込み・再ランキング・分類の学習レシピを提供する。推論スタックは複数あり、LLM生成・埋め込み・再ランキングの対応はスタックごとに異なる。READMEではSFT、CPT、DPO、GRPO、PPO、OSFT、LoRA、QLoRA、DoRAの例を挙げている。

## 目的・背景

- READMEは、通信事業者がモデル、ソフトウェア、ハードウェア、インフラを選んでAIを構築・適応・展開できるようにすることをプロジェクトの目的として説明している。単一の統合フレームワークではなく、レシピごとに環境を分ける構成。

## 依存関係

- レシピごとに依存関係が異なる。READMEはUnsloth、PyLate、DeepSpeed、vLLM、SGLangなどで依存バージョンが競合しうるため、環境を分離すると説明している。選択したレシピのREADMEとrequirementsファイルを確認する。

## 実行条件

- READMEの共通手順では、リポジトリ直下にdev.envを作成し、ゲート付きモデルやデータセットに必要なHF_TOKENを設定して、レシピごとの仮想環境と依存関係を用意する。AMDではレシピREADMEに示されたROCm PyTorch wheelを他の依存関係より先に導入する。ハードウェアとフレームワークの対応は組み合わせごとに異なるため、個別レシピの条件確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの共通例では、目的に合うレシピを選び、そのディレクトリで仮想環境を作成・有効化してrequirementsファイルをインストールし、選択したレシピのREADMEに記載された起動コマンドとスモークテストを実行する。例としてDeepSpeedのLLM学習レシピでは、training/llm/deepspeedで仮想環境を作り、requirements_*.txtをインストールする。

## 変更履歴

- 2026-12-24: 初回登録
