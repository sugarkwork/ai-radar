---
name: "ohmyrust"
genre: "coding-agent"
url: "https://github.com/agnogad/ohmyrust"
repo: "agnogad/ohmyrust"
license: "MIT"
stars: 581
language: "Rust"
created: "2026-12-05"
updated: "2026-12-18"
forks: 45
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1034
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明・ベンチマーク等は作者による記述で、独立した実機検証ではない。READMEに列挙された言語はREADMEの翻訳言語であり、ツールの入力・出力言語対応を示すものではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130988487167865211"]
fetched_at: "2026-12-28T02:49:09.603517+00:00"
---

# ohmyrust

## 出来ること

- READMEによると、ohmyrustはRustプロジェクト向けの監査・雛形作成・ビルドゲートを行うCLIで、コーディングエージェントに導入するスキルも含む。`doctor`はRustツールチェーン、任意のエコシステムツール、RUSTC_WRAPPERの競合、edition、設定ファイルを確認する。`new`は複数種類のRustプロジェクト雛形を作成し、`init`はlint設定やdeny.toml、justfile、任意のCI・リンカー設定を追加する。`gate`はゲートを実行し、不足ツールを`degraded`として表示するとREADMEに記載されている。

## 目的・背景

- 作者は、AIコーディングエージェントがRustコードを生成する際のビルドキャッシュやRUSTC_WRAPPERの競合、lint・テストの実行漏れなどに対し、監査からビルドゲートまでの一連の手順を提供する目的を説明している。問題の解消効果や速度に関する説明はREADME上の作者の主張。

## 依存関係

- READMEはPure Rust、Rust edition 2024、外部crate依存なしと記載している。

## 実行条件

- README記載の導入方法は`cargo binstall ohmyrust`、`cargo install ohmyrust`、GitHub Action、またはGitHub/ローカルソースからのインストール。スキル導入には対応エージェントのローカル環境が必要。READMEには6種類のエージェント導入先が列挙されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`cargo binstall ohmyrust`または`cargo install ohmyrust`で導入し、`ohmyrust install --mcp`を実行する。プロジェクトの監査例は`ohmyrust doctor --json --cwd /path/to/rust-project`。lint等の設定追加は`ohmyrust init --cwd /path/to/rust-project --apply --linker mold --ci github`。

## 変更履歴

- 2026-12-28: 初回登録
