---
name: "Hermes Inlay"
genre: "agent-framework"
url: "https://github.com/taylorsegell/hermes-inlay"
repo: "taylorsegell/hermes-inlay"
license: "MIT"
stars: 71
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-25"
forks: 1
open_issues: 3
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 15882
archived: false
flags: ["unverified"]
risk_notes: "作者はHermes 1.0.8のmacOS（Apple silicon）で各ブロックを手動確認したと記載しています。Windows、Linux、Webapp、リモートHermesサーバーは未試用で、メッセージング画面はテストのみとされています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2137398217482306000"]
fetched_at: "2026-12-28T05:52:50.348453+00:00"
---

# Hermes Inlay

## 出来ること

- Hermes Desktopのチャット返信を、文章の代わりに小さなボードとして表示するプラグイン。READMEによると、数値指標、表、折れ線・棒グラフ、文章、通知、セクション、列、タブ、アクション、選択肢、フォームに対応します。ボードは1〜12ブロックで、表は最大100行、グラフは最大4系列・各60点などの制限があります。クリック操作は回答をチャットに送信し、ツール実行・リンク表示・設定変更は行わないと説明されています。

## 目的・背景

- 長文の返信を読みやすいボード形式で提示する目的で、作者自身の「長い文章だと読めない」という経験を背景としてREADMEに記載しています。ボードを出すか通常の文章にするかはエージェントが判断すると説明されています。

## 依存関係

- Hermes 1.0.4以降が必要です。インストール時に、プラグインが必要とするPythonパッケージ jsonschema の追加確認が一度表示されるとREADMEに記載されています。

## 実行条件

- エージェント側のプラグインを有効にした後、ゲートウェイを再起動し、Hermes DesktopのSettings → PluginsからHermes Inlayも有効にします。README記載の手動確認環境はHermes 1.0.8、macOS、Apple siliconです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `hermes plugins install taylorsegell/hermes-inlay --enable` を実行。2. `hermes gateway restart` を実行。3. Hermes DesktopのSettings → PluginsでHermes Inlayを有効化。続けて、週次注文数などのデータを添えて「Give me a dashboard of the week」のように依頼すると、ボード表示を試せます。

## 変更履歴

- 2026-12-28: 初回登録
