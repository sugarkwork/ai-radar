---
name: "LSE Terminal"
genre: "finance-quant"
url: "https://github.com/londonstrategicedge/lse-terminal"
flags: ["unverified"]
risk_notes: "市場データの対象範囲や500TB超という規模はREADMEの記述で、独立確認していない。データやAIモデルの料金・利用上限、対応ブローカーの詳細は不明。予測モデルやバックテストの精度・収益性を示す検証条件や実績は確認できない。"
repo: "londonstrategicedge/lse-terminal"
stars: 146
forks: 40
open_issues: 10
size_kb: 58992
language: "Python"
created: "2026-08-26"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/_zheergen/status/2137925696991506495"]
fetched_at: "2026-12-29T23:31:11.797155+00:00"
---

# LSE Terminal

## 出来ること

- Pythonで書いた戦略を過去データで検証し、取引一覧、損益曲線、ドローダウン、Sharpe、Sortino、VaRなどを表示できるとREADMEは説明している。期間指定、ウォークフォワード、モンテカルロ再標本化、手数料・スリッページの設定にも対応する。AIアシスタントによるチャート確認やPine指標の生成・編集、GARCHやLSTMなどのモデル、ブローカーへの注文連携も記載されている。予測、過去データでのシミュレーション、実際の注文は別の機能であり、収益性は確認されていない。

## 目的・背景

- システマティック取引向けのIDE。READMEによれば、バックテストとライブ実行で同じPython戦略ファイルを使い、ローカルのPythonエンジンで処理する。ホスト型アシスタントを接続すると、会話と共有対象として選んだワークスペースのコンテキストが送信される。

## 依存関係

- ソースからの実行にはPython 3.10以降が必要。フロントエンドおよびデスクトップのビルドにはNode 22.12以降が必要。注文連携にはリポジトリ内のBrue Connectを利用する。

## 実行条件

- READMEはWindowsとMacに対応すると記載している。市場データやAI機能の一部は接続先のアカウント、APIキー、契約または残高に依存する。先物価格にはキーが必要で、有料の取引所データもある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEが案内するインストーラーを入手して起動し、チャットまたは「Toolbox → Tools」で「Create a tool」を選ぶ。計算内容を指定し、保存前に生成コードを確認する。手元で試せる例として「Ready-made from LSE」から「Position size」を追加できる。

## 変更履歴

- 2026-12-29: 初回登録
