---
name: "FinGPT"
genre: "finance-quant"
url: "https://github.com/AI4Finance-Foundation/FinGPT"
flags: ["unverified"]
risk_notes: "Forecasterは米国DOW 30のデータで学習したとされる。他市場への適用にはデータ収集や追加学習などが必要とREADMEに記載されている。予測精度や収益性は未確認。"
repo: "AI4Finance-Foundation/FinGPT"
stars: 21846
forks: 3089
open_issues: 51
size_kb: 13253
language: "Jupyter Notebook"
created: "2023-02-11"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135623689852883350"]
fetched_at: "2026-12-23T11:06:15.387488+00:00"
---

# FinGPT

## 出来ること

- 金融向けLLMの研究用プロジェクト。READMEでは金融センチメント分析やFinGPT-Forecasterによる企業分析・予測を紹介している。デモでは銘柄、予測開始日、過去ニュースの参照週数、最新の財務情報を加えるかどうかを指定する。

## 目的・背景

- 開発元は、金融データの更新に合わせて既存のLLMを軽量に調整し、研究者や開発者が金融AIを研究できるようにすることを目的としている。

## 依存関係

- READMEはrequirements.txtからの依存関係のインストールと編集可能モードでのパッケージ導入を案内する。ローカルモデルの例ではtransformersとpeftを使用する。

## 実行条件

- READMEによるとクラウドAPI利用例はGPU不要、ローカルモデル利用例はGPUが必要。ForecasterのデモはHugging Face Spacesで提供される。具体的なGPU要件やOS対応は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/AI4Finance-Foundation/FinGPT.git
cd FinGPT
pip install -r requirements.txt
pip install -e .

インストールを省く場合はREADME記載のFinGPT-Forecasterデモを開き、銘柄と日付などを入力してSubmitを押す。

## 変更履歴

- 2026-12-23: 初回登録
