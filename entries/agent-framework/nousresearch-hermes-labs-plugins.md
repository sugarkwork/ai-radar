---
name: "Hermes Labs Plugins"
genre: "agent-framework"
url: "https://github.com/NousResearch/hermes-labs-plugins"
flags: ["unverified"]
risk_notes: "実用・再現性は未確認。Nous Researchによるサポート対象外。元投稿はanti-defensive-writingを紹介しており、固定対象のREADMEと内容が一致しない。掲載内容は固定対象のREADMEに限定した。"
repo: "NousResearch/hermes-labs-plugins"
stars: 203
forks: 66
open_issues: 44
size_kb: 14718
language: "JavaScript"
created: "2026-10-21"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 52
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/blueskylh1/status/2121543662790410521"]
fetched_at: "2026-12-21T07:33:21.277171+00:00"
---

# Hermes Labs Plugins

## 出来ること

- Hermes Agent向けの実験的プラグイン集。Inboxは進行中の作業を読み取り専用で表示する。Workflow Recordはブラウザー操作を記録し、スキルとして再実行する仕組みを提供するとREADMEは説明する。

## 目的・背景

- Hermes本体に採用されなかった機能をコミュニティ向けに公開する。修正の保証はなく、本体の変更で動作が壊れる可能性がある。

## 依存関係

- Hermes Agent向け。ByteRoverには別途brv CLIが必要。PatsnapにはPATSNAP_API_KEYが必要で、呼び出しにはクレジットを消費する。

## 実行条件

- プラグインごとに条件が異なる。DispatchはLinuxとmacOSを対象とする。Spend Reserveの制限強制にはplugins.isolation: in_processが必要で、プロバイダーの請求額は制限できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のInboxを導入する場合は `hermes plugins install inbox` を実行し、`hermes inbox` で表示する。

## 変更履歴

- 2026-12-22: 初回登録
