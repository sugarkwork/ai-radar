---
name: "Hermes Composer Predictions"
genre: "coding-agent"
url: "https://github.com/xuhuawork/hermes-composer-predictions"
repo: "xuhuawork/hermes-composer-predictions"
license: "MIT"
language: "JavaScript"
created: "2026-11-18"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 23
size_kb: 9696
archived: false
stars: 12
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132687212470804569"]
fetched_at: "2026-12-26T14:00:05.522769+00:00"
---

# Hermes Composer Predictions

## 出来ること

- Hermes DesktopのPortal Composerに、会話の次に使える入力候補カードを表示するプラグイン。候補をクリックまたはEnterで編集可能な草稿に反映し、自動送信はしないとREADMEに記載。候補数、表示レイアウト、表示行数、起動方法、草稿への反映方法、言語設定などを変更できる。これらはREADMEの説明で、独立した動作確認はしていない。

## 目的・背景

- READMEでは、返信後に次のプロンプトを考える間の流れを保つ目的を掲げ、会話文脈に沿った候補を提示すると説明している。効果の記述は作者による説明で、独立した効果測定は確認していない。

## 依存関係

- Hermes Desktopのプラグインとして提供される。READMEはHermes 1.0向けのv0.4.0と説明し、1.0より前の環境にはv0.3.1を案内している。その他の依存関係は、確認したREADME抜粋では不明。

## 実行条件

- README記載の通常の導入方法はHermes Desktopの「Skills & Tools → Plugins」から検索・インストール、またはCLIで `hermes plugins install composer-predictions`。v0.4.0はHermes 1.0向け。GitHub ReleasesからZIPを使う場合は展開後に `node scripts/install.mjs` を実行する手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hermes Desktopの「Skills & Tools → Plugins」で `composer-predictions` を検索してInstallを選ぶ。CLIでは `hermes plugins install composer-predictions`。導入後、アシスタントの返信後に出る候補をクリックまたはEnterで編集可能な草稿へ入れる。自動送信はしないとREADMEに記載。

## 変更履歴

- 2026-12-26: 初回登録
