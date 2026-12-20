---
name: "Marked"
genre: "other"
url: "https://github.com/markedjs/marked"
repo: "markedjs/marked"
license: "unknown"
stars: 37375
language: "JavaScript"
created: "2011-07-24"
updated: "2026-12-20"
forks: 3961
open_issues: 84
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11745
archived: false
flags: ["unverified"]
risk_notes: "投稿で述べられたローカル文書検索エンジンへの組み込みや、その効果はこのリポジトリのREADMEから確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:36:44.735245+00:00"
---

# Marked

## 出来ること

- 公式READMEによると、MarkedはMarkdownを解析する低レベルのコンパイラーで、ブラウザー、サーバー、CLIで利用できます。READMEは速度と軽量さを特徴として挙げ、カスタム拡張に対応すると説明しています。

## 目的・背景

- READMEは、キャッシュを使わず、長時間ブロックしないMarkdown解析を目的として説明しています。投稿者は別途、複数のGitHubリポジトリを組み合わせたローカル文書検索エンジンを作ったと述べていますが、Markedがその構成で担う役割は確認できません。

## 依存関係

- READMEに記載された依存関係は確認できません。

## 実行条件

- READMEでは、Node.jsは現行版とLTS版のみをサポートし、ブラウザーはBaseline Widely Availableを対象としています。CLIは `npm install -g marked`、Node.jsやブラウザーで使う場合は `npm install marked` の手順が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでは `import { marked } from 'marked';` として読み込み、`marked.parse('# Marked in Node.js')` でMarkdownを解析できます。CLIは `npm install -g marked` 後、標準入力を `marked -o hello.html` に渡す例がREADMEにあります。ブラウザー向けのUMDおよびESM読み込み例も掲載されています。生成HTMLを使用する場合、READMEはMarkedが出力をサニタイズしないと警告し、DOMPurifyなどでのサニタイズを推奨しています。

## 変更履歴

- 2026-12-20: 初回登録
