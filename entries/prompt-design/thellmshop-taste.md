---
name: "Taste"
genre: "prompt-design"
url: "https://github.com/TheLLMshop/taste"
repo: "TheLLMshop/taste"
language: "JavaScript"
license: "MIT"
stars: 8
created: "2026-12-27"
updated: "2026-12-29"
forks: 2
open_issues: 7
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 1262
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/CY160909/status/2137775561632006568"]
fetched_at: "2027-01-01T03:50:52.817010+00:00"
---

# Taste

## 出来ること

- 絵画、印刷、テキスタイル、工芸、デザイン、建築、映像、写真、文章、住まいなどの美的指針を、AIが制作前に読める短いテキストとして提供する。各指針には、何に注目するか、何を避けるか、作品の仕上がりをどう判断するかが含まれる。

## 目的・背景

- AI生成物が平均的で似通いやすいという問題意識から、多様な文化や職能の人が持つ審美眼を整理し、AIが参照できる形にすることを目的としている。READMEは、指針が創作の注意点や判断基準を伝えると説明している。効果の独立検証はREADMEに示されていない。

## 依存関係

- READMEに記載なし。

## 実行条件

- READMEには、スキル対応エージェント向けに `npx skills add TheLLMshop/taste` を実行する方法と、Claude Code向けにリポジトリを `~/.claude/skills/taste` へcloneする方法が記載されている。その他のツールでは、tasteの索引から指針ファイルを選び、内容をコピーしてリクエストと一緒に貼り付ける。READMEにOSや必要バージョンの指定はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキル対応エージェントでは `npx skills add TheLLMshop/taste` を実行し、エージェントに「Use taste.」などと依頼する。ほかのツールではREADMEのtaste索引から指針ファイルを選んで内容を貼り付け、制作依頼と合わせて使う。指針の追加は、README記載の「five questions」に回答する手順で案内されている。

## 変更履歴

- 2027-01-01: 初回登録
