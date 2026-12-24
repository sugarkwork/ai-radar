---
name: "Tools for building a golden library for all of mathematics"
genre: "article"
url: "https://www.anthropic.com/research/tools-for-a-golden-library"
published: "2026-12-23"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2136065612187353272"]
fetched_at: "2026-12-24T22:02:26.135871+00:00"
---

# Tools for building a golden library for all of mathematics

## テーマ

- Leanによる数学の形式化では、証明がカーネルで検査されても、定義や定理文が意図した数学を表しているとは限らない。この記事は量子トポロジーの形式化プロジェクトを例に、定義の忠実性を検査する仕組みを構築・運用する方法を解説する。

## 著者の主張

- 著者は、カタログ作成者・Lean執筆者・照合役・監査役を分け、定理文や定義を証明開始後に固定する設計を説明している。カタログ作成者は文献の出典箇所、テスト事実、保留テスト、十分に豊かな例、誤った定義候補を記録する。照合役はソースとの意味上の比較とテストを行い、意図的な誤りを注入してテストの検出力も確認する。監査役は失敗テスト、見逃された誤り、既知のLean上の問題を調べ、確認された問題は執筆者への修正指示と、見逃しテストを作った担当への作業指示につなげる。記事はこの仕組みを用いて421件の主要定理・予想を含むライブラリを作ったと報告する。

## 裏取り・注意点

- 手順と規模の数値はDavid JordanのAnthropic掲載記事に記された著者・プロジェクト側の説明であり、この登録では独立した再現や実機検証を行っていない。記事は、別のAI生成ライブラリ6件の抜き取り検査で重大または致命的な誤りが平均約1%だったと報告する一方、監査で疑義として挙がった箇所には人間の確認前のものがあると明記している。Leanカーネルによる証明検査と、定義・定理文が文献の意図に忠実かの監査は別の確認事項として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [David Jordan, “Tools for building a golden library for all of mathematics”](https://www.anthropic.com/research/tools-for-a-golden-library)（Anthropic、2026-12-23）。

## 変更履歴

- 2026-12-24: 初回登録
