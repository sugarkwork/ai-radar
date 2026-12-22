---
name: "Block-Anthropic-IPs"
genre: "other"
url: "https://github.com/DomGrieco/Block-Anthropic-IPs"
repo: "DomGrieco/Block-Anthropic-IPs"
license: "unknown"
stars: 4
language: "unknown"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 9
archived: false
flags: ["unverified"]
risk_notes: "READMEは、nftables設定がホスト宛て通信を対象とし転送通信は対象外であること、Cloudflareルールがゾーン内のプロキシ対象ホスト名に適用されることを説明している。実際の環境での遮断範囲・効果は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2135147254990491764"]
fetched_at: "2026-12-22T12:14:45.545899+00:00"
---

# Block-Anthropic-IPs

## 出来ること

- READMEによると、既知のAnthropic関連ネットワークをnftablesまたはCloudflare WAFで遮断する設定を提供する。プレーンテキストのIP一覧、nftables設定、Cloudflare向けルールとIPリスト用CSVが含まれる。READMEはnftables設定について、ホスト宛ての全ポート・プロトコルを対象にし、転送通信は対象外と説明している。

## 目的・背景

- READMEは、Anthropicが公開利用者のAI研究を制限する方針を示したことへの対応として、このリポジトリを作成したと説明している。これはREADMEの著者による背景説明であり、独立に確認した事実として扱わない。

## 依存関係

- IPデータを更新するにはPython 3.10以上とcurlが必要とREADMEに記載されている。

## 実行条件

- nftables手順はLinuxホスト上でsudo権限を使って実行する。Cloudflare手順は対象ゾーンでWAFカスタムルールを作成・デプロイする。READMEによると、IPリストの利用枠はプランに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- nftablesは、まずanthropic.nftを確認し、`sudo nft --check --file anthropic.nft`で検査してから、`sudo nft --file anthropic.nft`で読み込む。永続化する場合はファイルを`/etc/nftables.d/anthropic.nft`へコピーし、既存のnftables設定にincludeを追加する。CloudflareはWAFカスタムルールのExpression Editorに`cloudflare/rule-inline.txt`の内容を貼り、アクションをBlockにしてデプロイする。IPデータの更新は`python3 data/update.py`で行う。更新スクリプトはファイアウォール設定を適用しないため、READMEはデプロイ前に差分を確認するよう案内している。

## 変更履歴

- 2026-12-22: 初回登録
