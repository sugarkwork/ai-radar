---
name: "Robotic"
genre: "other"
url: "https://github.com/LEXUGE/robotic"
flags: ["unverified"]
risk_notes: "ライセンスは確認できず。既知の送信元のみが対象で、全通信の遮断は保証されない。 GitHub APIでライセンスを確認できていません。"
repo: "LEXUGE/robotic"
stars: 593
forks: 41
open_issues: 3
size_kb: 0
language: "unknown"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/NFT_Chen/status/2134731939605336418"]
fetched_at: "2026-12-20T23:33:02Z"
---

# Robotic

## 出来ること

- 公開ASNとクローラー・サービスのアドレスを基にしたnftablesルールとCloudflare WAF用ルールを提供する。nftablesではホスト宛ての通信が対象で、転送通信は対象外。

## 目的・背景

- 作者はAnthropicのAI研究制限への抗議を目的としている。送信元一覧に基づくアクセス制御の設定例として利用できる。

## 依存関係

- nftables方式にはnftが必要。Cloudflare方式にはWAFカスタムルールの設定権限が必要。ローカル更新にはPython 3.10以上とcurlが必要。

## 実行条件

- nftablesでは既存設定との競合を確認し、復旧手段を確保する。Cloudflareではプロキシ対象ホスト名とプラン別の一覧上限に注意する。CSV更新時は撤回済みIPを明示的に削除する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから用途に合う方式を選ぶ。nftablesではanthropic.nftを確認し、`sudo nft --check --file anthropic.nft`で構文を検査してから`sudo nft --file anthropic.nft`で適用する。Cloudflareではrule-inline.txtをExpression Editorに貼り付け、Blockを選択する。サイズ上限に達する場合はanthropic_sources一覧にsources.csvをヘッダーなしで取り込み、rule.txtを使用する。更新時は`python3 data/update.py`を実行し、差分を確認する。

## 変更履歴

- 2026-12-20: 初回登録
