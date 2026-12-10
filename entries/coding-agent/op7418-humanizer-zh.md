---
name: "Humanizer-zh"
genre: "coding-agent"
url: "https://github.com/op7418/Humanizer-zh"
repo: "op7418/Humanizer-zh"
license: "MIT"
stars: 24711
language: "Python"
created: "2026-01-19"
updated: "2026-09-23"
forks: 1516
open_issues: 34
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 27
archived: false
flags: ["unverified"]
risk_notes: "これはAgent向けの編集指針で、独立した検出プログラムではない。作者自身も、著者の特定やAI検出器の通過を保証しないと説明している。記載された例・検証は限定的で、実用上の効果や再現性は未確認。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/wuyi_ai/status/2130932528609722378"]
fetched_at: "2026-12-10T08:34:01.145281+00:00"
---

# Humanizer-zh

## 出来ること

- 既存の文章・コメント・文書にある空話、重複、定型的な表現を編集し、事実、確実性、作者の文体を保つことを目的とするAgent向け編集指針。入力は文章またはファイルで、既定では最終稿を出力し、問題のない文は変更しなくてもよい。著者の特定やAI検出器の通過は保証しない。

## 目的・背景

- 文章を一律の口調に変えたり、表現パターンを機械的に削ったりせず、情報と確実性、利用者が指定した範囲・文体、作者の声を優先して編集する。

## 依存関係

- READMEに記載なし。

## 実行条件

- READMEのインストール手順はClaude Codeのskillsディレクトリへの配置を案内している。npx skills add、Git clone、ZIPの手動配置の方法が記載されている。対応OSとして手動配置のmacOS/LinuxとWindowsが示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推奨手順は `npx skills add https://github.com/op7418/Humanizer-zh.git`。インストール後、Claude Codeを再起動またはskillsを再読み込みし、会話で `/humanizer-zh` を入力して有効化を確認する。使用時は、文章を貼って「请用 humanizer-zh 润色下面的文章」と依頼するか、ファイル名を指定して編集を依頼する。提案だけが必要な場合は「给出建议，不修改文件」と指定する。

## 変更履歴

- 2026-12-10: 初回登録
