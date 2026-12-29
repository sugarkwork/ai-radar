---
name: "not-just-x"
genre: "prompt-design"
url: "https://github.com/farrashaykar/not-just-x"
repo: "farrashaykar/not-just-x"
stars: 657
forks: 55
open_issues: 2
size_kb: 7254
language: "JavaScript"
created: "2026-12-28"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 79
commits_90d: 79
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/TheArthiAI/status/2137923143490756991"]
fetched_at: "2026-12-29T19:14:15.152454+00:00"
---

# not-just-x

## 出来ること

- AI生成文に見られる言い回しを検出し、理由の説明と書き換えを支援するスキル。READMEは、文章、製品ページ、コードコメント、UI文言などを対象に挙げている。書き換え時には事実を維持する設計と説明しているが、結果の正確さは利用者が原文と照合する必要がある。

## 目的・背景

- 「It's not just X, it's Y」のような定型表現を減らし、自然な文章への編集を支援する。ルールや書き換えの指針をMarkdownと小さなスクリプトにまとめ、利用中のモデルと組み合わせる構成。

## 依存関係

- READMEはスクリプトの依存関係をゼロとしている。Markdownの指示をチャットに貼り付ける方法では、NodeやCLI、プラグインは不要としている。

## 実行条件

- READMEのバッジはNode.js 20以降を示している。Markdownを受け付けるチャットにスキルの内容を貼り付けて使う方法も案内されている。

対応言語: 文章のチェック・書き換え対象として英語、インドネシア語、中国語（マンダリン）が明記されている。日本語への対応は不明。（出典: https://github.com/farrashaykar/not-just-x）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのskills/not-just-x/SKILL.mdを開き、内容をMarkdownの指示を受け付けるチャットに貼り付ける。続けて原稿と、数字・名前・日付などを維持して書き換えるよう求める依頼を入力する。Claude CodeではREADMEにプラグインのインストール手順も掲載されている。

## 変更履歴

- 2026-12-29: 初回登録
