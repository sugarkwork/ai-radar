---
name: "vpngate-home：日韩家宽技能包"
genre: "coding-agent"
url: "https://github.com/erick-hj010/vpngate-auto-sub"
repo: "erick-hj010/vpngate-auto-sub"
license: "MIT"
stars: 869
language: "Python"
created: "2026-12-09"
updated: "2026-12-14"
forks: 123
open_issues: 1
commits_30d: 31
commit_cadence: "daily"
commits_90d: 31
size_kb: 199
archived: false
flags: ["unverified"]
risk_notes: "出口を志願者ノード経由にするため、READMEは重要アカウント・パスワード・決済情報を通さないよう案内している。各形態の実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Lann330/status/2132629209172660430"]
fetched_at: "2026-12-15T00:42:58.908951+00:00"
---

# vpngate-home：日韩家宽技能包

## 出来ること

- VPN Gateの公開ボランティアノードから日本・韓国の出口候補を選別し、ノードの実測生存確認、定期的な入れ替え、国別の入口管理を行うためのスクリプトとテンプレートを提供する。READMEは、空港サブスクリプションとの統合、小型サーバーを使うゲートウェイ、海外からの直結、Cloudflare Worker前置き、Dockerゲートウェイの5形態を説明している。これはREADMEの機能説明であり、実動作は独立確認していない。

## 目的・背景

- 作者は、VPN Gateの公開ボランティアノードを長期利用向けに扱い、日本・韓国の家庭用ブロードバンド出口を構成する技能包として説明している。リポジトリにはスクリプトとテンプレートのみが含まれ、ノードデータや完成済みサブスクリプションは含まれない。

## 依存関係

- READMEによると、Python標準ライブラリで動く任意のローカルWebコンソールを利用できる。Cloudflare Worker前置き形態はCloudflareアカウントを使い、ゲートウェイ形態は国外の小型サーバーを使う。クライアントのカーネル要件としてMihomo 1.19.34以上を挙げている。

## 実行条件

- READMEに記載された取得方法は `git clone https://github.com/erick-hj010/vpngate-auto-sub.git` と `npx skills add erick-hj010/vpngate-auto-sub`。エージェント利用時はリポジトリを渡し、「照 SKILL.md 给我搭日韩家宽」と依頼する手順を例示している。手動の場合はSKILL.mdの第0段階で形態を選び、形態別手順を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例では、まずリポジトリを取得するかskills CLIで導入し、利用環境に合う5形態の一つを選択してSKILL.mdに従う。空港統合・直結形態では `scripts/build_clash.py`、小型サーバーのゲートウェイ形態では `scripts/harvest.py`、Worker前置き形態では `scripts/deploy_worker.py` を使う。クライアントはMihomo 1.19.34以上が必要とREADMEに記載されている。

## 変更履歴

- 2026-12-15: 初回登録
