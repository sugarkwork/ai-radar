---
name: "Late"
genre: "coding-agent"
url: "https://github.com/mlhher/late-cli"
repo: "mlhher/late-cli"
license: "unknown"
stars: 469
language: "Go"
created: "2026-02-22"
updated: "2026-12-23"
forks: 50
open_issues: 5
commits_30d: 31
commit_cadence: "daily"
commits_90d: 75
size_kb: 4970
archived: false
flags: ["unverified"]
risk_notes: "READMEからライセンス条件を確認できず、APIキー等の利用条件もREADME抜粋では不明。コンテキスト維持や他エージェントとの性能比較などの効果はREADME上の作者の説明で、独立検証は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130635166024450287"]
fetched_at: "2026-12-28T13:47:31.561810+00:00"
---

# Late

## 出来ること

- READMEでは、ローカルまたはクラウドのモデルを使うコーディングエージェントとして説明されている。オーケストレーターが計画と検証を担い、調査・編集をサブエージェントに割り当てる構成、モデル切り替え、プラグイン、rootless Podmanでの実行などを記載。これらの効果や比較性能はREADMEにある作者の説明であり、独立実測は確認していない。

## 目的・背景

- READMEは、調査ログや失敗した編集の蓄積で長い会話のコンテキストが圧迫される問題を挙げ、使い捨てのワーカーに作業を分けて要点をオーケストレーターへ返す設計を説明している。

## 依存関係

- READMEは「One statically compiled Go binary. Zero dependencies.」と説明している。モデル接続にはローカルのllama-server、またはクラウドプロバイダーを利用できるとしている。

## 実行条件

- README記載の導入手順はLinux/macOSのHomebrew、Linux/macOS/Windows WSL向けインストールスクリプト、およびLinux・macOS・ネイティブWindows向け手動バイナリ。ローカルモデルはllama-serverをポート9931で起動して接続する例がある。クラウド接続ではOPENAI_BASE_URL、OPENAI_API_KEY、OPENAI_MODELの設定例を示す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのHomebrew手順は `brew tap mlhher/late && brew install late`。任意のプロジェクトで `late` を起動する例がある。設定、Podman実行、MCP、Skills、Git worktreeなどの追加手順はREADMEからQuickstart Guideへ案内されている。

## 変更履歴

- 2026-12-28: 初回登録
