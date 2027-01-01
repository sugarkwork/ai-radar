---
name: "All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI"
genre: "article"
url: "https://www.youtube.com/watch?v=O_zcc6Xl12g"
published: "2026-11-11"
flags: ["unverified"]
risk_notes: "PR数、revert率、性能改善などは講演者・チームの報告として紹介されており、独立検証された測定結果ではない。revert率は後続PRで修正された不具合を数えないとページに注記されている。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/stretchcloud/status/2138744755559583805"]
fetched_at: "2027-01-01T05:49:11.914848+00:00"
---

# All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI

## テーマ

- コーディングエージェントが同じミスを繰り返す環境を、コード設計・静的解析・検証で改善し、その後に自動化を広げる考え方。

## 著者の主張

- Lauren Tanは、繰り返しのレビュー指摘を文章の注意書きだけにせず、誤りを表現しにくいAPIやlintルールなどの実行可能な制約に移すことを勧める。講演では、Electronのmain/renderer間のimport制約、アプリを実行して操作する検証、機能マップや再利用可能なCLI、TLA+・Lean・property-based UI testsの利用例を説明している。自動化を広げる前に、通常の編集・検証ループを整えるという順序も示す。PR数や性能に関する数値は講演者側の報告。

## 裏取り・注意点

- AI Engineerの公式講演ページは2026年11月11日の講演として掲載し、講演内容、具体例、検証手順を記載している。これは講演および手順の一次資料だが、報告された成果数値の独立実測を示すものではない。ページはrevert率について、後続PRで直された不具合を数えない限界を明記している。手順の他環境での有効性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AI Engineer公式講演ページ「All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI」https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine （講演内容と手順）。日付は公式イベントページ https://ai.engineer/code/2026/talks/lauren-tan で確認。

## 変更履歴

- 2027-01-01: 初回登録
