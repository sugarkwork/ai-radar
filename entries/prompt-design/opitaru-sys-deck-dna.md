---
name: "deck-dna"
genre: "prompt-design"
url: "https://github.com/opitaru-sys/deck-dna"
repo: "opitaru-sys/deck-dna"
license: "MIT"
stars: 49
language: "unknown"
created: "2026-07-10"
updated: "2026-07-11"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1106
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:48:47.785363+00:00"
---

# deck-dna

## 出来ること

- 承認済みのデザイナー作成スライド2〜3点を分析し、画像とテキストの配置、実際の色、統計値の見せ方、区切りスライドの使い方などをデザインDNAとして抽出する。参照スライドの文字数を数えて上限の目安とし、白紙からPPTXを作成する。作成後はPDFとスライド画像に変換して確認・修正する手順を説明している。

## 目的・背景

- READMEは、ブランド要素を合わせてもテンプレートらしさが残る問題に対し、固定テンプレートではなく実際の承認済みスライドからデザイン上の特徴を測る方法を提示している。

## 依存関係

- PPTX作成にはPython、python-pptx、Pillowが必要。自動レンダリングによる確認にはLibreOfficeとPopplerが任意で必要で、ない場合はスライドごとの手動確認に切り替える。

## 実行条件

- 参照用に、デザイナーが作成し承認されたスライドを2〜3点用意する。README記載のインストール方法はClaude Codeのスキル用で、他のエージェントではSKILL.mdを会話に貼るかプロジェクトフォルダに置いて利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeではREADME記載のcurlコマンドでSKILL.mdを ~/.claude/skills/deck-dna/SKILL.md に配置する。参照スライドを ./references に用意し、「Use the deck-dna skill. My reference decks are in ./references. Build a 10-slide deck about <topic> from the attached content.」のように依頼する。

## 変更履歴

- 2026-12-04: 初回登録
