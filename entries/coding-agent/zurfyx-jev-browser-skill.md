---
name: "Jev Browser Skill"
genre: "coding-agent"
url: "https://github.com/zurfyx/jev-browser-skill"
repo: "zurfyx/jev-browser-skill"
stars: 4
forks: 2
open_issues: 3
size_kb: 15836
language: "JavaScript"
created: "2026-09-19"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 11
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134642645376893284"]
fetched_at: "2026-12-20T21:54:32.542927+00:00"
---

# Jev Browser Skill

## 出来ること

- Claude CodeとCodex向けのブラウザ操作スキル。ページの操作候補を作り、Jevの選択結果を検証してクリック、入力、選択などを実行する。Jevは文章を生成せず、指定された候補から選ぶ。

## 目的・背景

- ブラウザ操作を多肢選択の判断と実行に分ける参照実装。著者はHacker Newsなどの操作記録と所要時間を掲載している。速度・費用は著者の報告であり、環境やページによって変わる。

## 依存関係

- Node 22以上、Chrome・Edge・Brave・Chromiumのいずれか、TypeSafe APIキーが必要。READMEではnpm install、Playwright、ブラウザの追加ダウンロードは不要としている。

## 実行条件

- APIキーを環境変数またはスキルフォルダ内の.envに設定する。入力文字列は事前指定が必要。ページから提示する操作対象は先頭250件まで。API料金の現行条件は添付資料から独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは git clone https://github.com/zurfyx/jev-browser-skill ~/.claude/skills/jev-browser、Codexでは git clone https://github.com/zurfyx/jev-browser-skill ~/.codex/skills/jev-browser を実行。TYPESAFE_API_KEYを設定し、サイトと目標を指定する。

## 変更履歴

- 2026-12-20: 初回登録
