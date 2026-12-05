---
name: "歸藏设计 · dsh-guizang-design"
genre: "other"
url: "https://github.com/op7418/dsh-guizang-design"
repo: "op7418/dsh-guizang-design"
license: "AGPL-3.0"
stars: 1024
language: "HTML"
created: "2026-10-30"
updated: "2026-11-05"
forks: 57
open_issues: 8
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 6286
archived: false
flags: ["unverified"]
risk_notes: "READMEでは利用者が入力・出力に使える自然言語の範囲や、日本語での対応を明記していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/NFT_Chen/status/2119436949002109200"]
fetched_at: "2026-11-22T13:14:41.500964+00:00"
---

# 歸藏设计 · dsh-guizang-design

> 出典の確認日時: 2026-11-22 13:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- dshに5つのskillを追加し、Webプレゼンテーション、SNS向け画像カード、記事のWebページ化、文章の整文、利用者の文体档案の作成を支援する。作品ライブラリ、公式サンプル、複数skillを組み合わせる制作ワークフローも備える。READMEによると、PPT・カード・Webページの3つは共通のデザインシステムを使う。

## 目的・背景

- READMEでは、歸藏のコンテンツ制作skillをdshプラグインとして利用可能にし、作品の再利用や、同じ内容を統一したテーマで複数形式に展開することを説明している。

## 依存関係

- dsh 0.2.1-rc.2以上、0.3.0未満が必要。カード画像の生成にはPlaywrightのChromiumを使い、初回にブラウザーが見つからない場合は `npx playwright install chromium` を実行する。WebページのPDF・長画像出力にはローカルのChromeが必要で、`CHROME_PATH` で指定できる。コマンドラインでWeb版へ導入する場合はNode.js 22.19以上とpnpmが必要。

## 実行条件

- デスクトップ版・Web版はプラグインページから導入できる。コマンドライン導入は自分で `dsh web` を実行するWeb版向けで、デスクトップ版では利用できない。導入後はプラグインを有効化する。

対応言語: プラグインページ、ワークフロードラフト、公式例はdshクライアントの言語設定に追従し、READMEは英語設定時に英語へ切り替わると説明。コンテンツ制作skillは中国語と英語のワークフロー例を掲載している。各機能の対応言語全体は明記されていない。（出典: https://github.com/op7418/dsh-guizang-design）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- dshのサイドバーで「プラグイン」→「添加插件」を開き、`dsh-guizang-design` をインストールして「立即启用」を選ぶ。Web版をコマンドラインで導入する場合は `dsh plugin --profile web add dsh-guizang-design` を実行し、導入後にdsh webを再起動してページを更新する。

## 変更履歴

- 2026-12-05: 初回登録
