---
name: "SkillRanker"
genre: "coding-agent"
url: "https://github.com/Dicklesworthstone/skillranker"
flags: ["unverified"]
risk_notes: "READMEのライセンス表示はMITにOpenAI/Anthropic riderを加えたもの。riderの具体的な条件は添付範囲では確認できない。ランキングには選択したプロバイダーのアカウントと認証情報が必要で、料金は不明。 GitHub APIでライセンスを確認できていません。"
repo: "Dicklesworthstone/skillranker"
stars: 154
forks: 13
open_issues: 0
size_kb: 30714
language: "Rust"
created: "2026-09-17"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123408550374355106"]
fetched_at: "2026-12-25T04:13:52.216074+00:00"
---

# SkillRanker

## 出来ること

- 直近の会話、現在の依頼、ワークスペースの情報、エージェントから見えるスキル一覧を使い、Jev互換プロバイダーが次の手順に適したスキルを評価する。広い候補比較と詳細な再評価の両段階で「該当なし」を選べる。254件を超える場合はQuillがローカルで候補を絞る。結果は助言であり、最終的に何を読むかはエージェントが判断する。JSON、フック、端末UIに対応するとREADMEは説明している。

## 目的・背景

- 似た説明のスキルが多数あると、現在の作業に適さない手順を読み込み、コンテキストを消費しうる。作者はセッション情報とスキルの可視性を考慮した推薦、除外理由の確認、オフライン再生を組み合わせている。READMEは比較表をベンチマーク順位として扱っていない。

## 依存関係

- Rust製の独立したCLI。ランキングにはTypeSafe.aiが既定で、Cloudflare上のTypeSafe Jevにも対応するとREADMEにある。254件を超える候補一覧の絞り込みにはFrankenSearchのQuillを使用する。ローカルモデルは同梱されない。

## 実行条件

- 新しいランキングには選択したプロバイダーのアカウントと認証情報が必要。ネットワーク利用は `--allow-network` で明示する。READMEでは `sr demo --case useful` はキー、ネットワーク、私的なセッションなしで利用できるとしている。OSの対応範囲と自然言語の対応範囲は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `sr capabilities --json` でビルドの実装済みコマンドを確認する。
2. `sr demo --case useful` でオフラインの例を見る。
3. `sr doctor --json` と `sr roster --json` で設定とスキル一覧を確認する。
4. `sr rank --context scratch/context.json --dry-run` で送信予定のリクエストを確認する。
5. 認証情報を用意し、`sr rank --context scratch/context.json --allow-network --json` で指定した会話を評価する。

## 変更履歴

- 2026-12-25: 初回登録
