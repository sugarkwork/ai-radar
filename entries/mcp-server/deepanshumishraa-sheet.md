---
name: "Sheet"
genre: "mcp-server"
url: "https://github.com/DeepanshuMishraa/sheet"
repo: "DeepanshuMishraa/sheet"
license: "MIT"
stars: 487
language: "Rust"
created: "2026-09-25"
updated: "2026-12-23"
forks: 44
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 50159
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135600557234753636"]
fetched_at: "2026-12-23T17:26:29.486427+00:00"
---

# Sheet

## 出来ること

- Rust製のネイティブデスクトップデザインアプリで、無限キャンバス上にCSSを使ったフレーム、ページ、テキスト、ベクターパスなどを配置できます。Figmaのレイヤー貼り付けやローカルの`.fig`ファイル、HTMLの取り込みに対応し、PNG、JPG、WebP、SVG、PDF、HTML、React（TSX/JSX）、JSONへ書き出せます。MCPサーバーを介して対応エージェントが同じドキュメントを読み書きでき、操作は取り消し可能なトランザクションとして扱われます。

## 目的・背景

- 手作業またはAIエージェントと編集できる、ローカル優先のデザインツールとして説明されています。デザインはSQLiteにローカル保存され、クラウドバックエンドやアカウントを必要としないとREADMEに記載されています。

## 依存関係

- ソースから実行する場合、Rustup経由のRustが必要で、`apps/native/rust-toolchain.toml`はRust 1.99.1（edition 2024）を指定しています。GPUは`wgpu`対応のものが必要です。LinuxではREADME記載の開発ライブラリ群、WindowsではC++ workloadを含むVisual Studio Build Toolsが必要です。

## 実行条件

- 配布版はmacOS、Windows、Linux向けのアーカイブが案内されています。macOSは13.0以降が必要です。Apple Silicon向けアプリはAppleの公証を受けておらず、READMEはHomebrew caskがDMGチェックサムとアプリ署名を検証した後、Sheet.appの隔離属性を解除すると説明しています。アプリ内更新はApple Siliconのみ対応です。

対応言語: 対応する自然言語の範囲は公式READMEに記載が見当たらない。（出典: https://github.com/DeepanshuMishraa/sheet）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Apple SiliconのmacOSでは`brew install --cask deepanshumishraa/tap/sheet`で導入できます。ソースから起動する場合は、公式リポジトリをcloneし、`cd sheet/apps/native`の後に`cargo run -p sheet`を実行します。エージェント連携はアプリのSettings → Agentsから対応クライアントを設定します。

## 変更履歴

- 2026-12-23: 初回登録
