---
name: "foreman"
genre: "agent-framework"
url: "https://github.com/Archive228/foreman"
repo: "Archive228/foreman"
license: "MIT"
stars: 72
language: "TypeScript"
created: "2026-08-26"
updated: "2026-09-01"
forks: 17
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2227
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:17:42.499524+00:00"
---

# foreman

## 出来ること

- READMEによると、Gitで宣言したクルーをgbot --jsonの状態と照合し、各Botの作業状況を根拠付きで表示するboard、仕様への合格判定を独立したgraderのverdictに結び付けるspec機能、宣言した権限と共有VM上のアクセスとの差を表示するexposure機能を提供する。READMEは、Grok Botの全Botがアカウント単位の共有VMを使い、分離はBot単位ではなくユーザー単位と説明している。

## 目的・背景

- READMEは、ホスト型Grok Botの作業を観測し、宣言した完了条件や権限と実際の状態との差を記録するためのハーネスとして説明している。Botが利用できる費用情報は公開されていないためforemanも費用を表示しない、と記載している。

## 依存関係

- README記載：実行時依存関係はゼロ。TypeScriptは開発時のみ使用。PNG出力にはChromium系ブラウザーが任意で必要。

## 実行条件

- README記載：Node.js 18以上が必要。ライブ状態の収集には、認証済みのgbotがPATH上に必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順：git clone https://github.com/Archive228/foreman && cd foreman、./init.sh、npm link、foreman doctor --declared。続けてforeman.config.example.jsonをforeman.config.jsonへコピーする。

## 変更履歴

- 2026-12-19: 初回登録
