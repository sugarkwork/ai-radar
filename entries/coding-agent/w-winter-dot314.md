---
name: "dot314"
genre: "coding-agent"
url: "https://github.com/w-winter/dot314"
repo: "w-winter/dot314"
license: "MIT"
stars: 147
language: "JavaScript"
created: "2026-01-19"
updated: "2026-12-26"
forks: 20
open_issues: 0
commits_30d: 89
commit_cadence: "daily"
commits_90d: 100
size_kb: 43402
archived: false
flags: ["unverified"]
risk_notes: "READMEはVersion 0.5.16でSandbox extensionが削除されたと記載し、ファイルシステムやネットワーク制限を使っていた場合は更新前に同等の隔離を設定するよう案内している。各拡張の実用性や記載された効果は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124397500186374306"]
fetched_at: "2026-12-26T22:40:27.351285+00:00"
---

# dot314

## 出来ること

- Pi coding agent向けの拡張、スキル、スクリプトを収録。READMEでは、モデル別の圧縮しきい値、セッションの分岐や移動、セッション内容のMarkdown出力、MCPツールの呼び出しごとの承認、モデル切り替えの通知などを紹介している。

## 目的・背景

- Piのセッション管理、コンテキスト管理、TUI操作、プロバイダー連携、ガードレールなどを拡張するためのツール群。個別拡張はバンドル、npm、別リポジトリ、または手動読み込みで提供される。

## 依存関係

- README記載のGitパッケージ要件はPi 1.5.0以降とNode.js 22.19.0以降。

## 実行条件

- 基本導入は `pi install git:github.com/w-winter/dot314`、拡張の選択は `pi config`。バンドルの一部だけを読み込む方法、npm版の導入、個別拡張の手動読み込みもREADMEで案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Pi 1.5.0以降とNode.js 22.19.0以降を用意する。 2. `pi install git:github.com/w-winter/dot314` を実行する。 3. `pi config` で使う拡張やテーマを選ぶ。

## 変更履歴

- 2026-12-26: 初回登録
