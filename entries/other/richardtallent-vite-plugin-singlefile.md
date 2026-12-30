---
name: "vite-plugin-singlefile"
genre: "other"
url: "https://github.com/richardtallent/vite-plugin-singlefile"
repo: "richardtallent/vite-plugin-singlefile"
license: "MIT"
stars: 1262
language: "TypeScript"
created: "2021-01-09"
updated: "2026-10-17"
forks: 71
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 770
archived: false
flags: ["unverified"]
risk_notes: "READMEは通常のWebサーバーでの単一ファイル運用を性能面から推奨していない。複数HTMLエントリーポイントには非対応。file://での動作にはブラウザー差があり、記載機能の一部のみChromium系でテスト済み。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/AKhomssi/status/2138139014435922284"]
fetched_at: "2026-12-30T16:43:21.419845+00:00"
---

# vite-plugin-singlefile

## 出来ること

- ViteビルドでJavaScriptとCSSを最終的なHTMLへインライン化し、Webアプリ全体を単一HTMLファイルとして配布できる。READMEはオフラインWebアプリなどを用途例に挙げている。

## 目的・背景

- 通常のWebサーバーで単一ファイルにまとめる運用は、性能面から多くの場合に推奨されないとREADMEに記載されている。複数のHTMLエントリーポイントを必要とするアプリには対応しない。

## 依存関係

- READMEの設定例はVite、Vue用プラグイン（例）、vite-plugin-singlefileを使用する。プラグインの導入例は `npm install vite-plugin-singlefile --save-dev` または `yarn add vite-plugin-singlefile --dev`。

## 実行条件

- Viteのビルドに組み込む。ローカルHTML実行時はブラウザーによる差があり、README記載の機能の一部のみChromium系でテスト済み。動的import等でインライン化されないチャンクが残ると、file://実行で失敗する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install vite-plugin-singlefile --save-dev` を実行する。2. `vite.config.ts` で `import { viteSingleFile } from "vite-plugin-singlefile"` とし、`plugins` に `viteSingleFile()` を追加する。3. Viteでビルドする。READMEの例ではVueプラグインと併用している。

## 変更履歴

- 2026-12-30: 初回登録
