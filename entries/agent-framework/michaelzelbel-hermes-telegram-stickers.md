---
name: "Hermes Telegram Stickers"
genre: "agent-framework"
url: "https://github.com/MichaelZelbel/hermes-telegram-stickers"
repo: "MichaelZelbel/hermes-telegram-stickers"
license: "CC0-1.0"
stars: 0
language: "Python"
created: "2026-10-16"
updated: "2026-12-16"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 28
size_kb: 7504
archived: false
flags: ["unverified"]
risk_notes: "プラグインにはHermes 0.21.7以降が必要。実機での動作は独立確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130875176963199444"]
fetched_at: "2026-12-28T06:19:22.571503+00:00"
---

# Hermes Telegram Stickers

## 出来ること

- Hermes Agent向けに、Speedy・Bit・Mochiの3種類のTelegramステッカーセットと、指定タグに応じてBotからステッカーを送るプラグインを提供する。各セットは同じ15種類の状況タグを含む。

## 目的・背景

- Botごとに同じTelegramステッカーでも異なるIDが割り当てられるため、リポジトリにはIDを固定せず、プラグインが利用するBot経由でステッカーセットを検索する設計とREADMEは説明している。

## 依存関係

- プラグインの利用にはHermes 0.21.7以降が必要。READMEは、テスト実行時にはHermesをimportできるPython環境が必要と記載している。

## 実行条件

- Hermesプラグインストアから名前でインストールし、gatewayを再起動する。ステッカーセットは既定のSpeedyからBitまたはMochiに設定変更できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `hermes plugins install hermes-telegram-stickers --enable` を実行し、続けて `hermes gateway restart`。エージェントへの指示例として、完了時に `[[sticker:done]]`、確認が必要なときに `[[sticker:copy]]` を返信末尾に付ける方法がREADMEに示されている。

## 変更履歴

- 2026-12-28: 初回登録
