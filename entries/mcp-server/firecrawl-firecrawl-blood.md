---
name: "Firecrawl Blood (fcb)"
genre: "mcp-server"
url: "https://github.com/firecrawl/firecrawl-blood"
repo: "firecrawl/firecrawl-blood"
license: "AGPL-3.0"
stars: 254
language: "Python"
created: "2026-12-28"
updated: "2026-12-30"
forks: 13
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3383
archived: false
flags: ["unverified"]
risk_notes: "個人による実験で、公式リリースではない。README記載の速度比較は作者による比較結果で、独立実測ではない。Bloodはpre-alphaでTLSスタックは未監査。Firecrawl CloudへのURL送信や機能ごとのアカウント要件など、利用条件を確認して使用すること。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/stretchcloud/status/2138363996533412331"]
fetched_at: "2026-12-31T09:43:09.758420+00:00"
---

# Firecrawl Blood (fcb)

## 出来ること

- READMEでは、fcbがscrape、crawl、map、Firecrawl v2 APIを提供するserve、AIエージェント向けのmcpを含むと説明されている。Web検索、ブロックされたページ等の再試行、Alexandriaデータプロバイダーなど一部機能はFirecrawl Cloudを利用する。

## 目的・背景

- 作者はFirecrawl LocalのBloodによる個人実験として本プロジェクトを説明している。README記載のベンチマークは保存済みページ等を使った実装間比較であり、作者が提示した結果として扱う。

## 依存関係

- 配布バイナリにはBlood標準ライブラリとhttp、html、regexパッケージ等が含まれる。READMEによると、配布バイナリを使ってスクレイピングや検索を始めるのにBloodコンパイラやAPIキーは不要。Alexandriaデータプロバイダーの利用には無料Firecrawlアカウントが必要。

## 実行条件

- README記載のv0.6.0配布対象はmacOS 15以降のApple Silicon、glibc 2.34以上のLinux x86-64（Haswell以降、x86-64-v3）およびLinux arm64。Windowsではビルド・実行可能とされるが配布バイナリはない。Firecrawl Cloudは既定で有効で、FIRECRAWL_CLOUD=offにより無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従って自身のプラットフォーム用バイナリとSHA256SUMSをリリースページから取得し、SHA-256を検証して実行権限を設定する。macOSの例：`grep ' fcb-macos-arm64$' SHA256SUMS | shasum -a 256 -c - && install -m 755 fcb-macos-arm64 ./fcb`。続けて`./fcb --version`、`./fcb scrape https://blood-lang.org --markdown`を実行する。

## 変更履歴

- 2026-12-31: 初回登録
