---
name: "slop-filter"
genre: "other"
url: "https://github.com/adamnroman/slop-filter"
flags: ["unverified"]
risk_notes: "判定精度や誤検出率の独立評価はREADMEに記載されていない。料金はREADME記載時点の作者説明で、現行料金は未確認。"
repo: "adamnroman/slop-filter"
stars: 29
forks: 1
open_issues: 1
size_kb: 9574
language: "JavaScript"
created: "2026-09-20"
updated: "2026-10-08"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 19
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136092259921571958"]
fetched_at: "2026-12-25T01:00:46.951045+00:00"
---

# slop-filter

## 出来ること

- Chrome・FirefoxでX、LinkedIn、Redditの投稿やコメント、YouTubeのコメントや動画を対象に、AI生成らしさを採点して閾値を超えた項目を折りたたむ。クリックで再表示できる。動画は台本を基に判定すると作者は説明している。AI／Humanラベルによる重み調整とアカウント単位のブロックにも対応する。

## 目的・背景

- フィード上のAI生成らしい文章を選別する。TypeSafe Jevに文章の書き方に関する30の質問を行い、回答確率とコードによる記号・語彙の集計を重み付きスコアにまとめる。5語未満の投稿は判定しない。

## 依存関係

- 採点にはTypeSafe、OpenRouter、または作者の提供するサーバーを利用する。Firefox用アーカイブの作成にはNode.jsを使用する。

## 実行条件

- ChromeまたはFirefox。自前のTypeSafe／OpenRouter APIキーを拡張の設定画面で指定する方式と、作者のサービスにサインインしてブラウザをペアリングする方式がある。自前キー利用時、作者によれば投稿本文は選択したプロバイダーにのみ送信される。OSの指定はREADMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneする。Chromeではchrome://extensionsでデベロッパーモードを有効にし、Load unpackedからリポジトリのフォルダーを選ぶ。Firefoxではnode scripts/zip.mjs firefoxを実行し、生成されたアーカイブを展開する。about:debugging#/runtime/this-firefoxでLoad Temporary Add-onを選び、展開先のmanifest.jsonを指定する。拡張の設定画面で採点サービスを設定する。

## 変更履歴

- 2026-12-25: 初回登録
