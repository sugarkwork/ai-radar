---
name: "Shadowrocket Config（小火箭分流规则配置）"
genre: "other"
url: "https://github.com/LingJingMaster/Shadowrocket-Rules"
repo: "LingJingMaster/Shadowrocket-Rules"
license: "MIT"
stars: 1604
language: "unknown"
created: "2026-02-26"
updated: "2026-11-18"
forks: 180
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 24
size_kb: 47
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・振り分け内容は作者の説明であり、実機での動作や接続先ごとの実用性は確認していない。利用にはShadowrocketと利用者自身のノードまたはサブスクリプションが必要とREADMEに記載。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/ruyi3699/status/2121107539215732771"]
fetched_at: "2026-12-10T00:34:19.592373+00:00"
---

# Shadowrocket Config（小火箭分流规则配置）

## 出来ること

- 作者のREADMEによると、Shadowrocket用の設定ファイルで、DNS漏えい防止ルールやメール、Google、AI、YouTube、銀行・証券、Apple、国内外の通信などをサービス別に振り分ける。既定ポリシーの変更も可能と説明されている。動作や各サービスへの接続結果は未確認。

## 目的・背景

- READMEは「開箱即用」のShadowrocketルール設定として紹介し、Apple Intelligenceや香港証券会社へのアクセスを想定例に挙げている。これらの効果・利用可否は作者の説明であり、独立には確認していない。

## 依存関係

- Shadowrocket、および利用者自身のノードまたはサブスクリプション。READMEは主なルールセットの出典としてblackmatrix7/ios_rule_scriptとiab0x00/ProxyRulesを挙げている。

## 実行条件

- READMEはShadowrocketで設定をダウンロードし、使用中に設定した後、自分のノードまたはサブスクリプションを追加して、接続テストで利用可能なノードを選ぶ手順を記載している。対応OSやアプリのバージョン条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のRaw設定URL（https://raw.githubusercontent.com/LingJingMaster/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf）をコピーする。
2. Shadowrocketで「配置」→右上の「+」を開き、URLを貼り付けてダウンロードする。
3. ダウンロードした設定を選び、使用中にする。
4. 自分のノードまたはサブスクリプションを追加し、接続テストで利用可能なノードを選ぶ。
この手順は公式READMEの記載。実機での再現性は未確認。

## 変更履歴

- 2026-12-10: 初回登録
