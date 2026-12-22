---
name: "DegenView"
genre: "finance-quant"
url: "https://github.com/degenview/degenview"
flags: ["unverified"]
risk_notes: "元投稿の「pine-scripts」、SMC・Wyckoffの検出、0–100のトレンド採点、Claude Code Skillsは添付READMEで確認できない。対象はDegenViewとして記載。Windows版インストーラーは未署名とREADMEに記載されている。"
repo: "degenview/degenview"
stars: 625
forks: 149
open_issues: 232
size_kb: 77612
language: "Rust"
created: "2026-10-10"
updated: "2026-12-21"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/_zheergen/status/2121926677861446034"]
fetched_at: "2026-12-21T11:00:35.684508+00:00"
---

# DegenView

## 出来ること

- Pine Script v6のローカル実行、Pine Studioのデバッガーとプロファイラー、複数市場のチャート表示、価格・Pineアラート、ペーパートレード、ポートフォリオ管理。MCPは初期状態で無効で、削除や注文にはアプリ内の承認が必要とREADMEは説明する。

## 目的・背景

- 市場チャートとPine Scriptをローカルで扱うための独立したアプリ。TradingViewとの提携はない。

## 依存関係

- 配布版は対象OSに応じて選ぶ。Linuxの通常配布版はglibc 2.35以上が必要。データ提供元によってAPIキーやトークンが必要。AIによるコード生成には利用者自身のAPIキーを使う。

## 実行条件

- macOSはApple Silicon、Windowsはx64・ARM64、Linuxはx64・arm64。README記載のライセンスはGPL-3.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからOSに合う配布版を取得する。macOSではdmgを開いてApplicationsへ移動、Windowsではsetup.exeを起動するかportable zipを展開、Linuxではtar.gzまたはFlatpakを選ぶ。READMEによればアカウントなしでチャートを開始できる。

## 変更履歴

- 2026-12-22: 初回登録
