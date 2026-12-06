---
name: "Skill Engineering + Hooks: Why Claude Ignores Your CLAUDE.md and the Fix It Can't Skip"
genre: "article"
url: "https://x.com/i/article/2126345494188171264"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "記事URLは閲覧ツールで直接取得できず、検索で確認できた作者記事のミラーを参照した。記事内のコードおよび作者が報告する21日間の集計値は独立検証していない。"
type: "article"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/stretchcloud/status/2129362181443801503"]
fetched_at: "2026-12-06T01:42:03.218268+00:00"
---

# Skill Engineering + Hooks: Why Claude Ignores Your CLAUDE.md and the Fix It Can't Skip

## テーマ

- Claude Codeのスキルに書かれた手順の抜けを、フックと契約ファイルで検出・抑制する方法。

## 著者の主張

- 作者は、CLAUDE.mdには全タスクに共通するルールを置き、個別作業の手順はスキルに分け、必ず実行させたいルールをフックで検査する構成を提案する。gates.jsonに各スキルの必読ファイル・実行コマンド・チェック項目を定義し、UserPromptSubmit、PreToolUse、PostToolUse、Stopの4種類のフックから参照する。最初はobserveモードでログを見て誤検出を直し、その後enforceに移す手順も掲載。作者は自身の環境で21日間に422件の手順抜けを記録し、Stopフックが126回作業完了を止めたと報告している。

## 裏取り・注意点

- 手順と数値は作者の記事に記載された内容として整理した。作者報告の集計値や掲載コードの実用性・再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者 Arcos（@0xarcos）の記事「Skill Engineering + Hooks: Why Claude Ignores Your CLAUDE.md and the Fix It Can't Skip」。記事のミラーで手順、集計、2026-11-27の公開日を確認。https://nitter.gq/0xarcos/article/2126356728316895387

## 変更履歴

- 2026-12-06: 初回登録
