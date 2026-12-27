---
name: "Lumo Code"
genre: "coding-agent"
url: "https://github.com/ProtonLumo/lumo-code"
repo: "ProtonLumo/lumo-code"
license: "GPL-3.0"
stars: 304
language: "Rust"
created: "2026-12-10"
updated: "2026-12-15"
forks: 23
open_issues: 13
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 12931
archived: false
flags: ["unverified"]
risk_notes: "READMEではProtonの内部Rustレジストリ由来クレートが必要で、現時点ではこのリポジトリからビルドできないと説明されています。README記載の機能・プライバシー特性は独立検証していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131661038135255298"]
fetched_at: "2026-12-27T12:12:00.611776+00:00"
---

# Lumo Code

## 出来ること

- READMEによると、ターミナルからコードを読み取り、ファイルを編集し、コマンドを実行します。リスクのある操作の前に確認を求め、ctrl+rで変更差分を確認し、コメントをエージェントへ返せます。セッションの署名付きハッシュチェーントレースを `lumo verify` で検証できます。MCPサーバー、skills、hooks、pluginsに対応し、OpenAI互換エンドポイントも利用できます。

## 目的・背景

- プライバシーを重視したターミナル向けコーディングエージェントとして説明されています。READMEは、Lumoへのリクエストが推論サーバー向けに端末上で暗号化され、推論サーバーがログを保持しないと述べています。これはREADME上の説明で、独立した検証結果ではありません。

## 依存関係

- ソースビルドにはProton内部Rustレジストリの `spedri`、`proton-foundation-search`、Protonの暗号関連クレートが必要とREADMEに記載されています。READMEは外部からこれらにアクセスできず、現時点でこのリポジトリからビルドできないとしています。

## 実行条件

- README記載のインストーラー対応環境はmacOS（Apple siliconまたはIntel）、Linux（x86_64またはarm64）、Windows（x64、Armはエミュレーション経由）です。Linuxビルドは静的リンクで任意のディストリビューション上で動くと説明されています。初回起動時はProtonアカウントでブラウザーからサインインします。CIなどのワンショット利用では `lumo keys create` で作成したAPIキーを `LUMO_API_KEY` に設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、対象プロジェクトのルートで `lumo` を実行してサインインします。単発実行では `LUMO_API_KEY` を設定して `lumo -p "summarise src/"` を実行します。対象ディレクトリを指定する場合は `-C <dir>` を使います。READMEはエージェントがそのディレクトリ内だけを読み書きできると説明しています。

## 変更履歴

- 2026-12-27: 初回登録
