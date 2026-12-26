---
name: "OmO (oh-my-openagent)"
genre: "coding-agent"
url: "https://github.com/code-yeongyu/oh-my-openagent"
repo: "code-yeongyu/oh-my-openagent"
license: "unknown"
stars: 71645
language: "TypeScript"
created: "2025-12-03"
updated: "2026-12-26"
forks: 5858
open_issues: 2531
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1242383
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136465917773254883"]
fetched_at: "2026-12-26T03:37:44.321308+00:00"
---

# OmO (oh-my-openagent)

## 出来ること

- READMEによると、`ultrawork` または `ulw` をプロンプトに加えると、エージェントがコードベースを調べ、計画を立て、各段階を確認しながら作業し、実際の対象上で結果をチェックして完了する。`mass ulw` は作業をエージェントのグラフに分け、適したモデルで並列処理し、各部分を確認すると説明されている。これらは作者の機能説明であり、独立した実測結果ではない。

## 目的・背景

- READMEでは、OmOを開発・調査などの作業を行うエージェントとして紹介している。作業の記憶はGitリポジトリ内のMarkdownファイルに保存されると記載されている。

## 依存関係

- README上で、OmOはpiのforkであるsenpi上で動作すると説明されている。モデル利用やプロバイダー設定の詳細な依存条件は、README本文だけでは確定できない。

## 実行条件

- README記載の導入方法は、シェルでインストールスクリプトを実行する方法、Windows PowerShellでの導入、またはBun/npmによるグローバルインストール。ネイティブバイナリはOS・CPUに対応するものを導入すると説明されている。プロジェクトを開いて `omo` を実行し、タスクを記述する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `curl -fsSL https://get.omo.dev/install.sh | bash` を実行し、プロジェクトディレクトリで `omo` を起動して依頼を入力する。難しいタスクではプロンプトに `ultrawork` または `ulw` を加える。複数エージェントへの分割を求める場合は `mass ulw` を加える。

## 変更履歴

- 2026-12-26: 初回登録
