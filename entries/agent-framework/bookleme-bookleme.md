---
name: "BookLeme"
genre: "agent-framework"
url: "https://github.com/bookleme/bookleme"
repo: "bookleme/bookleme"
license: "MIT"
stars: 816
language: "Python"
created: "2026-11-09"
updated: "2026-11-28"
forks: 5
open_issues: 0
commits_30d: 32
commit_cadence: "daily"
commits_90d: 44
size_kb: 3050
archived: false
flags: ["unverified"]
risk_notes: "実用性や再現性は独立確認していません。README記載の273ページ中国語書籍の指標・対話回帰結果はプロジェクト側の報告であり、独立実測とは確認していません。書籍の公開配布には権利確認と追加指定が必要とREADMEに記載されています。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/Ryrenz/status/2121938516296740996"]
fetched_at: "2026-12-18T22:16:05.055281+00:00"
---

# BookLeme

## 出来ること

- READMEでは、書籍等を「knowledge_pack」（構造化知識）または「behavior_skill」（手順・状態機械などを含むAgent Skill）に変換すると説明しています。PDF、EPUB、DOCX、MD、HTML、RTF、MOBIを入力形式として列挙し、Python標準ライブラリのみを使用するとしています。

## 目的・背景

- 書籍中の知識や作業方法をAgentから再利用しやすい形式にすることを目的として掲げています。READMEは設計上の主張や品質指標を説明していますが、記載された評価結果はプロジェクトの報告です。

## 依存関係

- README記載では、コア処理はPython標準ライブラリのみで、第三者依存はありません。

## 実行条件

- README記載の要件はPython 3.9以上です。外部サービスのAPIキー設定は不要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart: `git clone https://github.com/bookleme/bookleme.git`、`cd bookleme`、`python3 -m bookleme --version`、`python3 -m bookleme doctor`。例として `python3 -m bookleme run --input evals/cases/synthetic/coach_book.md --title "我的第一本书"` で変換し、`python3 -m bookleme check` と `python3 -m bookleme validate examples/coach` で確認する手順が掲載されています。

## 変更履歴

- 2026-12-18: 初回登録
