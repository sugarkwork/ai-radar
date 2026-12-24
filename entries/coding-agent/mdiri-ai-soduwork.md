---
name: "SoduWork"
genre: "coding-agent"
url: "https://github.com/mdiri-ai/SoduWork"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿抜粋はSoduWorkをMITライセンスと説明しているが、READMEはMITNC-1.0のライセンスバッジを表示している。ライセンス条件の主張が食い違う。 投稿抜粋は末尾が途中で切れており、そこで述べられた内容は確認できない。READMEは public beta とし、本番利用前の評価を勧めている。ライセンスは投稿のMITという説明とREADMEのMITNC-1.0表示が食い違うため、利用条件をREADMEおよびLICENSEで確認すること。 GitHub APIでライセンスを確認できていません。"
repo: "mdiri-ai/SoduWork"
stars: 10356
forks: 1054
open_issues: 94
size_kb: 128652
language: "JavaScript"
created: "2026-10-29"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123159319000809563"]
fetched_at: "2026-12-24T07:45:16.234423+00:00"
---

# SoduWork

## 出来ること

- READMEによると、依頼ごとに受け入れ基準を設定し、作業エージェントと別のレビューエージェントを選び、レビュー不合格時には理由を添えて差し戻せる。依頼者が最終承認するワークフローを提供する。Pi、OpenCode、DeepSeek Harness、Qwen Code、Kimi Code、Codex Harness、Codexとの連携をREADMEに記載。

## 目的・背景

- READMEは、チャットの回答で終わらず、依頼者が成果物を承認した時点を依頼完了とする仕組みとして説明している。チームでエージェントを使う際の依頼、レビュー、権限管理、監査を扱う。

## 依存関係

- ソースからのセットアップではGit、Python 3.12.x、Node.js 22.x（同系列の22.19.0以降）を推奨。初回起動時に依存関係をインストールするとREADMEに記載。

## 実行条件

- README記載の対応OSはmacOS、Linux、Windows。ソースからはリポジトリのルートで、macOS/Linuxは `sh start.sh --desktop`、Windows PowerShellは `.\start.cmd --desktop`、Windowsコマンドプロンプトは `start.cmd --desktop` を実行する。READMEはpublic betaとし、本番利用前の評価を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitでリポジトリを取得し、ルートディレクトリでOSに応じた起動コマンドを実行する。初回起動時にadminアカウントのパスワードを設定し、管理コンソールのModel catalogでモデルプロバイダーとモデルを追加する。デスクトップクライアントから同じHubにサインインして小さなタスクを試す。依頼の割り当てと受け入れ確認には、目標・入力・受け入れ基準を記述してArrange executionからAgentとモデルを選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
