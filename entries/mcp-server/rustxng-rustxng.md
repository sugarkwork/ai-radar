---
name: "RustXNG"
genre: "mcp-server"
url: "https://github.com/RustXNG/RustXNG"
repo: "RustXNG/RustXNG"
license: "AGPL-3.0"
stars: 1622
language: "Rust"
created: "2026-10-18"
updated: "2026-12-22"
forks: 127
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10081
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるSearXNGとの起動時間・メモリ・サイズ・検索時間の比較、検索結果の92%削減、オフライン索引の中央値42.7 msは、添付READMEでは確認できない。READMEは標準プロファイルに35件のAPI・RSS・JSON検索元を記載しているが、各検索元の利用条件は別途確認が必要。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135263566903030025"]
fetched_at: "2026-12-22T20:37:25.425930+00:00"
---

# RustXNG

## 出来ること

- 公式READMEでは、Rust製のセルフホスト型メタ検索・Web抽出サーバーとして、HTTP API、Web UI、MCPを単一バイナリで提供すると説明されている。検索、ページのMarkdown等への抽出、複数段階の調査に対応。MCPにはsearch、read_page、scrape_page、researchの4つの読み取り専用ツールがある。

## 目的・背景

- READMEは、検索結果の統合とWebページ本文の抽出、MCP経由でのエージェント利用を一つのサーバーで行う用途を示している。投稿者は、検索時の待ち時間や不要なページ内容によるトークン消費を課題として挙げているが、投稿中の性能・削減値はREADMEでは確認できない。

## 依存関係

- Cargoで導入する場合、READMEにRust 1.89以上とCツールチェーンが必要とある。通常の導入例は `cargo install rustxng --locked`。データベース検索エンジンを有効にする場合は `--features db-engines` を追加する。

## 実行条件

- READMEではLinux・macOS・Windows向けのリリースバイナリ、Linux AMD64/ARM64向けDocker、Cargoによる導入を案内している。標準プロファイルは外部検索を行い、README記載の35件のキー不要ソースとローカル索引を使う。cleanプロファイルは外部検索を行わず、ローカル索引のみを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust 1.89以上とCツールチェーンを用意し、`cargo install rustxng --locked` を実行。その後 `rustxng` で起動する。MCPのstdio設定例では、サーバー名を `rustxng`、commandを `rustxng`、argsを `["mcp"]` とする。README掲載の手順であり、この候補の実機での動作確認は行っていない。

## 変更履歴

- 2026-12-22: 初回登録
