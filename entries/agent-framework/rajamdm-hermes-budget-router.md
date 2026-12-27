---
name: "hermes-budget-router"
genre: "agent-framework"
url: "https://github.com/RajaMDM/hermes-budget-router"
repo: "RajaMDM/hermes-budget-router"
license: "MIT"
language: "Python"
created: "2026-11-21"
updated: "2026-11-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 27
size_kb: 16957
archived: false
flags: ["unverified"]
risk_notes: "README自身が、Claudeクレジット経路以外のプリセットはエンドツーエンド未検証と説明している。掲載された料金・価格例・各プロバイダーのモデルIDはREADME記載時点の説明であり、現在の条件は未確認。"
stars: 2
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124714583269015935"]
fetched_at: "2026-12-27T08:40:01.279734+00:00"
---

# hermes-budget-router

## 出来ること

- Hermes Agentの新しいセッションを始める前に、タスクをquick／standard／strongに振り分け、設定されたプロバイダーとモデルでHermesを起動する。予算状況に応じてstrong tierの選び方を調整し、各判断を記録する。キーワードルールによる振り分け、設定プリセット、モデルとキーの確認、予算・ルーティング統計の表示、タスクラベルとの照合評価用コマンドもREADMEに記載されている。READMEは、判断に迷う場合は安価なtierを選び、ルーター呼び出しに失敗した場合はキーワードルールへフォールバックすると説明している。

## 目的・背景

- Hermesのセッション開始時にモデルを選び、タスクの内容や予算に応じて利用モデルを切り替えるための追加ツール。READMEは、Hermesのモデル選択がセッション単位であることと、モデル別の費用差を開発の背景として挙げている。費用削減や回答品質に関する効果はREADME上の説明であり、独立した実測結果としては扱わない。

## 依存関係

- Python 3.9以上、Hermes Agent、および利用するモデルプロバイダーの設定が必要。APIキーは環境変数または`~/.hermes/.env`から読むとREADMEにある。

## 実行条件

- README記載の対応環境は、HermesをPATHから実行できる環境。導入例はgit cloneと`h`コマンドへのシンボリックリンク作成。macOS、Linux、WSL2などの個別OS対応範囲は、このリポジトリの提示されたREADME本文だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリを`~/.local/share/hermes-budget-router`へcloneし、`bin/h`へのリンクを`~/bin/h`に作成してPATHへ追加する。続けて`h --presets`で選択肢を確認し、`h --init claude-credits`などで設定、`h --check`でキーとモデルの利用可否を確認する。タスク実行は`h "タスク"`。READMEは、Claudeクレジット経路のみエンドツーエンドでテスト済みと記載している。

## 変更履歴

- 2026-12-27: 初回登録
