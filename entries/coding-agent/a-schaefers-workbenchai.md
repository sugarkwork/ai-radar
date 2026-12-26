---
name: "WorkbenchAI"
genre: "coding-agent"
url: "https://github.com/a-schaefers/WorkbenchAI"
repo: "a-schaefers/WorkbenchAI"
license: "MIT"
language: "Python"
created: "2026-11-16"
updated: "2026-12-18"
forks: 1
open_issues: 0
commit_cadence: "daily"
size_kb: 62587
archived: false
flags: ["unverified"]
risk_notes: "READMEのコスト比較と性能に関する記述は作者による報告。記載された条件での独立検証は確認していない。サブエージェントのネットワークアクセスは既定で有効とREADMEに記載されている。"
stars: 20
commits_30d: 100
commits_90d: 100
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124065871156957515"]
fetched_at: "2026-12-26T11:10:17.364717+00:00"
---

# WorkbenchAI

## 出来ること

- オーケストレーターが作業を分割し、サブエージェントへ割り当てて、各作業のテスト、再試行、差分レビューを行う構成。サブエージェントはローカルGPU上のモデル、APIモデル、またはその併用に対応するとREADMEに記載されている。画像・音声・動画の制作機能もREADMEで案内されている。

## 目的・背景

- 大きなコーディング作業を複数のサブタスクに分け、モデルの役割や実行先に応じて処理することを目的とする。トークンやGPU電力の比較値はREADME中の作者報告で、独立測定ではない。

## 依存関係

- README記載の要件はOpenCode 2.3以降、Git 2.34、Python 3.11以降。サブエージェントにはツール呼び出しと32K（最低16K）のコンテキストウィンドウを持つモデルが必要とされる。

## 実行条件

- READMEではLinux、macOS、WSL2を対象としている。Claude Codeで使う場合はClaudeのサブスクリプションまたはAPIキーが必要と記載。ローカルモデルを使う場合はGPU上のモデルを利用できる。サンドボックスが有効でない環境ではサブエージェントが制限なしで動く場合があり、READMEは`wb doctor`で状態を確認するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OpenCodeでは`opencode plugin add 'github:a-schaefers/WorkbenchAI#main'`を実行し、対象プロジェクトでOpenCodeを開いて`/workbench`を入力する。Claude Codeでは`claude plugin marketplace add a-schaefers/WorkbenchAI`、続けて`claude plugin install workbench@workbench`を実行し、`/workbench`を入力する。

## 変更履歴

- 2026-12-26: 初回登録
