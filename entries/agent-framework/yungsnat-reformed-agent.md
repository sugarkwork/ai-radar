---
name: "Reformed Agent"
genre: "agent-framework"
url: "https://github.com/yungSNAT/reformed-agent"
flags: ["unverified"]
risk_notes: "Hermes Agent との機能互換性は作者の目標として記載されている。完全な互換性や速度・省リソースの効果は添付READMEから確認できない。外部ツールを利用する機能には個別の依存関係がある。"
repo: "yungSNAT/reformed-agent"
stars: 1147
forks: 133
open_issues: 122
size_kb: 78576
language: "Rust"
created: "2026-11-09"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134136723554570685"]
fetched_at: "2026-12-22T14:09:50.019789+00:00"
---

# Reformed Agent

## 出来ること

- 作者によると、CLI またはチャットプラットフォームから利用できる Rust 製の自律エージェントランタイム。Python・Node.js のランタイムを必要とせずに本体を導入できる。動画処理の FFmpeg や一部の MCP サーバーの npx など、外部プログラムを呼ぶ機能では別途インストールが必要。

## 目的・背景

- NousResearch/hermes-agent を基に、機能面の同等性を目指す実装。README は信頼性、セキュリティ、運用者による監督のための制御を備えると説明している。

## 依存関係

- 本体は Rust バイナリとして配布される。FFmpeg や npx などは利用する外部ツールに応じて必要。Linux・macOS のバイナリ更新には cosign 3.1.3 以降、または 2 系の 2.6.5 以降が必要。

## 実行条件

- README は Linux、macOS、Windows 向けの導入方法を掲載。配布形式と CPU アーキテクチャには版ごとの差がある。armv7 と riscv64 は QEMU でテストしたと作者が述べており、実機の結果はない。Windows とパッケージ管理経由のインストールでは reformed update --apply を利用できない。MIT ライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README の Linux・macOS 向け手順は install.sh を取得し、bash install.sh で実行する。Windows は scripts/install.ps1 を取得し PowerShell で実行する。実行前にスクリプトの内容と対象アーキテクチャを確認する。README によるとインストーラーは SHA256SUMS で配布物を検証し、cosign が PATH にある場合は署名も検証する。署名検証できない導入を拒否するには HERMES_REQUIRE_SIGNATURE=true を設定する。

## 変更履歴

- 2026-12-22: 初回登録
