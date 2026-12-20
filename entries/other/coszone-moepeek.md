---
name: "MoePeek"
genre: "other"
url: "https://github.com/cosZone/MoePeek"
flags: ["low-quality", "unverified"]
risk_notes: "公式READMEで、個人のAI vibe-codedプロジェクトであり、本番向けに磨かれたツールとして設計されていないこと、テキスト選択やウィンドウ処理に未対応のケースがある可能性を作者が述べている。 確認結果（公式READMEとの相違）: 元投稿はインストールサイズを約5 MBとするが、公式READMEは約7 MBと記載している。 元投稿はインストールサイズを約5 MBとするが、公式READMEは約7 MBと記載している。バックグラウンドメモリ約50 MBもREADME上の作者の記載で、独立実測値ではない。"
repo: "cosZone/MoePeek"
stars: 899
forks: 77
open_issues: 10
size_kb: 2946
language: "Swift"
created: "2026-02-16"
updated: "2026-12-18"
archived: false
license: "AGPL-3.0"
commits_30d: 22
commits_90d: 54
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/bkdgiffug/status/2122157205600547170"]
fetched_at: "2026-12-20T13:12:50.994802+00:00"
---

# MoePeek

## 出来ること

- 公式READMEによると、選択テキスト翻訳、画面範囲のOCR翻訳、クリップボード翻訳、手入力翻訳に対応する。翻訳サービスとしてGoogle Translate、Bing Translate、Youdao Translate、DeepL、Baidu、OpenAI、Apple Translationなどを列挙している。Apple TranslationはmacOS 15以降でオンデバイス動作と説明されている。

## 目的・背景

- 公式READMEは、ネイティブmacOSメニューバー翻訳アプリとしてMoePeekを紹介し、約7 MBのアプリサイズと約50 MBのバックグラウンドメモリを掲げる。これらの数値はREADME上の作者の記載で、独立測定値ではない。

## 依存関係

- 公式READMEは依存関係が4つと述べ、KeyboardShortcuts、Defaults、Sparkle、Textualを列挙している。

## 実行条件

- READMEの記載ではmacOS 15以降が対象。初回起動時に選択テキスト取得用のアクセシビリティ権限と、OCR翻訳用の画面収録権限を求める。READMEはSwift 6.0のバッジも掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式GitHub Releasesから最新の.dmgまたは.zipをダウンロードし、MoePeek.appを/Applicationsへ移動する。初回起動時の案内に従って必要な権限を設定する。既定のショートカットは選択翻訳が⌥D、OCRスクリーンショットが⌥S、手入力が⌥A、クリップボード翻訳が⌥V。設定のGeneralから変更できる。

## 変更履歴

- 2026-12-20: 初回登録
