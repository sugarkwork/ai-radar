---
name: "gzh-design-skill"
genre: "agent-framework"
url: "https://github.com/isjiamu/gzh-design-skill"
repo: "isjiamu/gzh-design-skill"
license: "unknown"
stars: 4603
language: "HTML"
created: "2026-07-01"
updated: "2026-10-21"
forks: 512
open_issues: 15
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 233
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者側の説明で、実用性や再現性は独立確認していない。ライセンスはREADMEのAGPL-3.0バッジに基づく。取得済みメタデータではunknownのため、LICENSE本文との照合は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/bkdgiffug/status/2121126413432439045"]
fetched_at: "2026-12-10T04:28:08.096653+00:00"
---

# gzh-design-skill

## 出来ること

- READMEは、Markdownを公众号編集器に貼り付ける用途のHTMLへ整形するAgent Skillと説明しています。6種類のテーマ、テーマ生成、コードブロック・画像・GIFへの対応、章番号やキーワードの装飾、HTML検証スクリプトを挙げています。これらはREADMEに記載された機能・効果です。

## 目的・背景

- 公众号向け長文の排版作業を支援し、テーマと部品ライブラリ、検証スクリプトを使ってHTMLを組み立てることを目的とする、とREADMEは説明しています。文章の執筆自体ではなく、既存原稿の排版を対象としています。

## 依存関係

- READMEに記載された導入方法はnpx skills addまたはgit cloneです。手順にはPython 3を使う検証スクリプトの例があります。その他の依存関係はREADME記載範囲からは確認できません。

## 実行条件

- READMEはClaude Code、Codex、Cursorなど、Skillディレクトリを読み取れるAgentでの利用を案内しています。手動導入例では~/.claude/skills/gzh-designへのcloneを示しています。対応OSや必要なAgentのバージョンは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `npx skills add https://github.com/isjiamu/gzh-design-skill` です。導入後、Agentに「用摸鱼绿把这篇文章排成公众号 HTML：article.md」のように依頼します。READMEは、出力HTMLを含むプレビューをブラウザーで開き、コピーして公众号編集器に貼り付ける流れを案内しています。

## 変更履歴

- 2026-12-10: 初回登録
