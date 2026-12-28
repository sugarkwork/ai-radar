---
name: "Bonker"
genre: "coding-agent"
url: "https://github.com/andreaskruszakin/Bonker"
repo: "andreaskruszakin/Bonker"
license: "Apache-2.0"
stars: 101
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-27"
forks: 2
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16336
archived: false
flags: ["unverified"]
risk_notes: "README benchmark and performance figures are author-reported and were not independently verified. The supplied README text ends partway through the benchmark section, so later README content and the complete limitations section could not be compared with the source post. The post's reported Playwright method coverage, unsupported features, and browser-context behavior therefore remain unconfirmed."
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137231265120317518"]
fetched_at: "2026-12-28T02:34:41.665160+00:00"
---

# Bonker

## 出来ること

- 公式READMEによると、BonkerはChromium、WebKit、Firefoxで動くブラウザドライバーで、既存のPlaywrightテストを実行できる。CLIでページを操作し、操作セッションをテストとして保存できるほか、MCPサーバーとして10個のツールを提供すると記載されている。また、ページの時計を制御して動きをフレーム単位で記録・計測する機能がある。これらの機能説明と性能値はREADME上の作者の記述。

## 目的・背景

- 作者は、テストの待ち時間や失敗時のタイムアウトを減らし、AIエージェントのブラウザー操作を再利用可能なテストに変換する目的を説明している。速度や記録精度の比較値は作者が掲載したベンチマーク結果で、独立した実測結果としては確認していない。

## 依存関係

- READMEのインストール手順は`npm install -D bonker-browser`と`npx playwright install`。すでにPlaywrightを使っている場合はブラウザーの再インストールを省略できると記載されている。動画出力にはFFmpegが必要。pnpm利用時はREADME指定のbuild許可オプションを付ける。

## 実行条件

- READMEにはNode.js 22.15以上、Linux・macOS・Windows対応とある。Chromium、WebKit、Firefoxを対象とし、ブラウザーはPlaywrightがダウンロードしたものを利用すると説明されている。WindowsでのCLI起動時間など、README記載の性能値は作者の主張で未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`npm install -D bonker-browser`、`npx playwright install`、`npx bonker doctor`の順に実行し、既存のテストを`npx bonker test`で動かす。MCPを使う場合は、設定に`command: "npx"`、`args: ["bonker", "mcp"]`を指定する。

## 変更履歴

- 2026-12-28: 初回登録
