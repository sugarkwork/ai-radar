---
name: "imozuru"
genre: "coding-agent"
url: "https://github.com/MaryCache/imozuru"
repo: "MaryCache/imozuru"
license: "MIT"
stars: 2118
language: "Python"
created: "2026-10-13"
updated: "2026-12-25"
forks: 106
open_issues: 1
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 100
size_kb: 2178
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2132183790738960847"]
fetched_at: "2026-12-26T22:58:41.331077+00:00"
---

# imozuru

## 出来ること

- READMEでは、用語・人物・媒体を調べて引用やリンクをたどり、原文を保存する調査フローを説明している。3.1の学術検索コアはOpenAlex、Crossref、PubMed、Semantic Scholar、arXiv、J-STAGE、CiNii Researchを横断検索し、BibTeX/RIS出力とPRISMA-S準拠の探索記録作成に対応すると記載。本人契約に基づく論文取得は別の明示的なオプトイン層として説明されている。

## 目的・背景

- READMEによると、検索上位の要約だけに頼らず、専門用語や媒体を押さえて一次資料へたどり、保存した原文を判断材料にすることを目的としている。

## 依存関係

- READMEは学術検索・書誌記録コアをPython標準ライブラリだけで動くと説明している。オプトインのブラウザー取得経路はPlaywrightを使用すると記載。

## 実行条件

- READMEにはClaude Codeプラグインまたはskills CLIでの導入、Codex CLIではスキルを`~/.agents/skills/`またはリポジトリ内`.agents/skills/`へ置く方法が記載されている。学術DB検索と書誌出力の例は`python3`で実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIでは`skills/imozuru/`と`skills/imogui/`を`~/.agents/skills/`へコピーするかリンクする。Claude Codeのプラグイン導入例は`/plugin marketplace add MaryCache/imozuru`、続けて`/plugin install imozuru@imozuru`。

## 変更履歴

- 2026-12-26: 初回登録
