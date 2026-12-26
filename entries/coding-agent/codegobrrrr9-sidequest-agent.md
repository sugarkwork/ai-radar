---
name: "Sidequest"
genre: "coding-agent"
url: "https://github.com/codegobrrrr9/sidequest-agent"
repo: "codegobrrrr9/sidequest-agent"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-12-22"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 154
archived: false
flags: ["unverified"]
risk_notes: "README記載のWindowsでの計測照合は1台・264ログファイル、処理時間は約1.7 GBを1回測定した結果。クエストが作業を改善するか、クラスが比率以上の意味を持つかは測定されていない。プラグイン導入コマンドはREADMEで未検証とされている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2135950342680428766"]
fetched_at: "2026-12-26T22:54:55.755865+00:00"
---

# Sidequest

## 出来ること

- Claude Codeがローカルに保存するセッションログを読み、習慣を5つの指標（Focus、Economy、Precision、Rigor、Delegation）で集計し、クラス、週単位のクエスト、3Dキャラクター、共有用PNGカードを含むHTMLレポートを生成する。レポートは `~/.sidequest-agent/report.html` に保存され、ブラウザーで開く。Claude Codeプラグインまたはスキルとして `/sidequest` を実行する方法もREADMEに記載されている。READMEではサーバー、アカウント、依存関係、ネットワークコードはないとしている。

## 目的・背景

- Claude Codeの利用傾向から、コンテキスト消費の大きい習慣に対するクエストを1つ提示し、1週間後に指標の変化を確認する。READMEは、クエスト達成がルールによる変化を証明するものではなく、クエストが作業を改善するかどうかも測定していないと明記している。

## 依存関係

- README記載の実行要件はNode.js 22以上、3Dキャラクター表示にはWebGL2対応ブラウザー。npm 12ではGitHubから直接インストールする際に制限されるため、例示コマンドに `--allow-git=all` を付けている。

## 実行条件

- CLIは `npx --allow-git=all github:codegobrrrr9/sidequest-agent`。架空データでの試行には `--demo` を指定できる。README記載のオプションは `--days 90`（既定値30）、`--no-open`、`--json`、`--out file.html`。対象ログはClaude CodeとAntigravityで、Paseo経由のClaude・Antigravityエージェントも数える。他のエージェントは対象外。READMEは、テスト・チェックの検出方法やログが削除される制約も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以上の環境で `npx --allow-git=all github:codegobrrrr9/sidequest-agent` を実行する。初回の挙動を架空データで確認する場合は `--demo` を追加する。出力レポートは `~/.sidequest-agent/report.html`。Claude Code内で使う場合はREADME記載のプラグイン導入手順または `skills/sidequest/` の配置後に `/sidequest` を実行する。READMEではプラグイン導入コマンドのエンドツーエンド動作は未確認としている。

## 変更履歴

- 2026-12-26: 初回登録
