---
name: "free-vpn-anti-rkn"
genre: "other"
url: "https://github.com/Hidashimora/free-vpn-anti-rkn"
flags: ["unverified"]
risk_notes: "READMEによるとリスト31は更新停止した最終成功コピーで、stale扱い。公開ノードの稼働率・信頼性・安全性は確認できない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "Hidashimora/free-vpn-anti-rkn"
stars: 1580
forks: 181
open_issues: 4
size_kb: 1772095
language: "HTML"
created: "2026-02-11"
updated: "2026-11-09"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2123384543243653228"]
fetched_at: "2026-12-25T02:01:12.870199+00:00"
---

# free-vpn-anti-rkn

## 出来ること

- VLESS、Trojan、VMess、Shadowsocks、Hysteriaの設定を対象に、重複を除き、元リスト全体から均等に選んだ購読リストを提供する。短縮版は最大300件、拡張版は対象ソースで最大500件。GitHub PagesまたはREADMEの一覧から購読URLを取得できる。

## 目的・背景

- 著者は、大規模な設定リストを読み込む際のクライアント負荷を抑える目的で短縮版を用意したと説明している。実際の負荷低減量は未確認。

## 依存関係

- 利用には購読URLを読み込めるVPNクライアントが必要。リポジトリにはPythonの更新・整合性確認スクリプトとGitHub Actionsのワークフローが記載されている。具体的なPythonバージョンや追加パッケージは添付READMEでは不明。

## 実行条件

- 利用時は対象プロトコルに対応するクライアントを使用する。READMEでは旧形式の非更新ファイルを使用しないよう案内している。リスト31は最新の取得に失敗したため最終成功コピーを配信していると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://hidashimora.github.io/free-vpn-anti-rkn/ またはREADMEの購読一覧を開く。2. 必要な購読URLをコピーする。3. VPNクライアントの購読・URLインポート機能に追加する。4. リストを更新し、必要なら遅延を確認して接続先を選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
