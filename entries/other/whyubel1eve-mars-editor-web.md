---
name: "Mars Editor（火星编辑器）"
genre: "other"
url: "https://github.com/whyubel1eve/Mars-Editor-Web"
repo: "whyubel1eve/Mars-Editor-Web"
license: "unknown"
stars: 263
language: "TypeScript"
created: "2026-08-19"
updated: "2026-09-10"
forks: 48
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 132
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できていない。日本語を含む対応言語はREADMEから確認できない。公众号への画像貼り付け時に原状が保たれるという記述は作者の実測報告で、独立検証は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/ruyi3699/status/2122064091841786211"]
fetched_at: "2026-12-19T20:15:20.018659+00:00"
---

# Mars Editor（火星编辑器）

## 出来ること

- 公式READMEでは、Markdownのリアルタイムプレビュー、複数テーマと排版密度の切り替え、微信公众号向けリッチテキストのコピー、画像の貼り付け・ドラッグ、コードハイライトや脚注などの拡張構文を説明している。草稿のMarkdown形式および全草稿・画像を含むZIP形式でのエクスポート、本文のPNG長画像出力にも対応すると記載。READMEには、画像を微信公众号の編集画面に貼り付けても原状を保ったという作者の実測報告がある。

## 目的・背景

- READMEによると、微信公众号の編集画面はclassとstyle要素を破棄し、インラインstyleを保持するため、テーマのスタイルをインライン形式で生成する設計。プレビューと貼り付け結果を一致させることを目的としている。画像はdata URIとして埋め込み、画像を外部の画像ホスティングへ事前アップロードせずに記事へ貼り付ける使い方を提示している。貼り付け時の保持に関する効果はREADME上の作者報告であり、独立確認ではない。

## 依存関係

- README記載の技術スタックはReact 19、TypeScript、Vite 7、CodeMirror 6、markdown-it、highlight.js。ZIPの圧縮にはブラウザー標準のCompressionStreamを使い、第三者ライブラリを導入しないと説明している。

## 実行条件

- READMEの開発手順は、依存関係をnpm installで導入し、npm run devで開発サーバーを起動する。npm run buildで型チェックと本番ビルドを行い、npm run previewでビルド結果をプレビューできる。Cloudflare Pagesへのデプロイにはnpm run deployを使うと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してnpm installを実行し、npm run devで起動する。Markdownを書いてプレビューし、微信公众号向けのリッチテキストをコピーして編集画面に貼り付ける。画像は貼り付けまたはドラッグで追加できる。

## 変更履歴

- 2026-12-19: 初回登録
