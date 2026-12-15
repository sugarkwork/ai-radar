---
name: "Summarize"
genre: "article"
url: "https://github.com/steipete/summarize"
repo: "steipete/summarize"
license: "MIT"
stars: 6907
language: "TypeScript"
created: "2025-12-17"
updated: "2026-12-12"
forks: 477
open_issues: 9
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 74
size_kb: 58785
archived: false
flags: ["unverified"]
risk_notes: "投稿者はOpenRouterキーと summarize refresh-free による無料モデル利用を説明しているが、添付READMEではこの手順や無料利用の条件を確認できない。無料枠・上限・キー等の条件は未確認。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/RoundtableSpace/status/2121585186932674930"]
fetched_at: "2026-12-15T06:49:41.026909+00:00"
---

# Summarize

## 出来ること

- READMEによると、Webページ、PDF・画像・テキストファイル、YouTube、ポッドキャスト、その他の音声・動画から本文を抽出し、モデルによる要約を作成するNode.js CLI。Chrome Side PanelとFirefox Sidebarも提供され、Chrome拡張ではアクティブなタブの要約や内容への質問、動画の文字起こし・スライドを扱える。投稿者は、記事、YouTube動画、ポッドキャスト、音声・動画ファイル、PDFを要約し、追加質問できると述べている。

## 目的・背景

- 長いポッドキャスト、動画、PDFの内容を要約し、内容に対する追加質問を行う用途として投稿者が紹介。READMEはリンクや各種コンテンツから要点を得るCLI・ブラウザー拡張として説明している。

## 依存関係

- npm版CLIにはNode.js 24以降が必要。READMEはHomebrewとGitHub ReleasesのmacOSアーカイブにスタンドアロンビルドがあると記載。モデル生成の要約には対応プロバイダーの設定または認証済みコーディングCLIが必要。メディア形式や処理経路によってffmpeg、yt-dlp、tesseract等が対応範囲を広げる。

## 実行条件

- READMEには、モデル要約は設定済みプロバイダーまたは認証済みCLIで実行でき、OpenRouterの無料モデルも対応するとある。投稿者はOpenRouterキーを用意して summarize refresh-free を実行する手順を示している。無料利用の上限やアカウント・キー等の詳細条件は添付READMEから確認できない。

対応言語: CLIおよびChrome/Firefox拡張のUIは英語、ドイツ語、フランス語、スペイン語、イタリア語、ブラジルポルトガル語、オランダ語、ポーランド語、ロシア語、日本語、簡体字中国語、繁体字中国語、韓国語、トルコ語。要約言語はUI言語と独立して指定できる。（出典: https://github.com/steipete/summarize）
日本語対応: CLI・Chrome/Firefox拡張のUIは日本語に対応。要約言語はUI言語とは独立して指定できる。（出典: https://github.com/steipete/summarize）

## 最短手順

- 投稿者の記載手順：1) brew install summarize、または npm install -g @steipete/summarize で導入。2) 投稿者の説明では、無料モデルを使う場合はOpenRouterキーを用意して summarize refresh-free を実行。3) summarize "リンク" で対象を指定。投稿者はChromeサイドパネル版も紹介している。READMEはnpm/Homebrewでの導入、要約には対応モデルプロバイダーの設定が必要なこと、Chrome拡張でアクティブなタブを扱えることを確認している。実用上の再現性は未確認。

## 変更履歴

- 2026-12-15: 初回登録
