---
name: "mcpfs"
genre: "mcp-server"
url: "https://github.com/openai/mcpfs"
repo: "openai/mcpfs"
license: "Apache-2.0"
stars: 1770
language: "Rust"
created: "2026-12-01"
updated: "2026-12-01"
forks: 88
open_issues: 24
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 121
archived: false
flags: ["unverified"]
risk_notes: "READMEはmcpfsを開発者向けデモとし、本番利用向けではないと明記している。また、信頼できるMCPサーバーのみを使うよう注意している。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/mathieu_brglt/status/2128986533965525300"]
fetched_at: "2026-12-06T02:44:34.351869+00:00"
---

# mcpfs

## 出来ること

- 公式READMEによると、MCPサーバーを読み取り専用ファイルシステムとして公開する。リソースやスキルを通常のUnixツールで読み、マウントしたツールを名前付きオプションまたはJSON入力でシェルコマンドとして実行できる。Linux FUSEでローカルにマウントする方式と、vhost-user virtio-fs経由でLinuxゲストに提供する方式が記載されている。

## 目的・背景

- READMEは、MCPサーバーのカタログをファイルシステムの名前空間として扱い、既存のUnixツールで参照・実行する設計を説明している。具体例ではtools、resources、skillsの各ディレクトリを利用する。

## 依存関係

- READMEのビルド手順ではLinux上でRustとCargoを使う。TLSバックエンドにはCコンパイラ、pkg-config、OpenSSL開発ヘッダーが必要。FUSEの非特権マウントには/dev/fuseへのアクセスとFUSE 3のfusermount3が必要で、マウントされたツールスクリプトはBashを使う。virtio-fs構成ではゲスト内にmcpfsバイナリとBashを用意する。

## 実行条件

- README記載の手順はLinux向け。FUSEの例ではリポジトリルートからビルドし、target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs のように実行する。マウントはフォアグラウンドで動作し、別端末からツールを参照・実行してfusermount3 -u -- /tmp/openai-docs でアンマウントする。READMEは、起動時にサーバーのカタログを処理するため、遅い、または不調なサーバーが同じマウント上の起動を遅らせる可能性も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのFUSE手順に従い、Linux上でcargo build --workspace --locked --releaseを実行する。次にmkdir -p /tmp/openai-docsを実行し、target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docsでマウントする。別端末でls /tmp/openai-docs/toolsを実行し、ツールを確認する。例として/tmp/openai-docs/tools/list_api_endpoints --helpや、検索ツールの実行方法がREADMEに掲載されている。終了時はfusermount3 -u -- /tmp/openai-docsでアンマウントする。

## 変更履歴

- 2026-12-06: 初回登録
