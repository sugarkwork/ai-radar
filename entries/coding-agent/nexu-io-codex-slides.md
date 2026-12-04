---
name: "Codex Slides"
genre: "coding-agent"
url: "https://github.com/nexu-io/codex-slides"
repo: "nexu-io/codex-slides"
license: "MIT"
stars: 1001
language: "TypeScript"
created: "2026-07-10"
updated: "2026-07-21"
forks: 88
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 25627
archived: false
flags: ["unverified"]
risk_notes: "README記載の「10枚以上を約4〜5分で生成」は配布者の主張で、独立した実測は確認していません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:51:30.972008+00:00"
---

# Codex Slides

## 出来ること

- Codex内のプロジェクトで、プロンプトやリポジトリ、ファイルをもとにスライドを作成し、アウトラインやデザインを確認・編集してPPTX/PDFに書き出すとREADMEは説明しています。スライドは全画面画像として構成され、READMEによれば、書き出したPPTXは個々のPowerPoint図形として編集できません。

## 目的・背景

- READMEは、生成過程を確認・操作でき、同じ保存プロジェクトで修正を続けられるスライド制作環境として紹介しています。

## 依存関係

- README記載のCodexプラグインとして利用します。追加APIキー不要で既存のcodex loginを使うと説明されています。

## 実行条件

- READMEの導入手順はCodexのプラグインマーケットプレイスへの追加とプラグインのインストールです。利用時はCodex BrowserでCodex Slidesを開くよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドを実行します。

```bash
codex plugin marketplace add nexu-io/codex-slides
codex plugin add codex-slides@codex-slides
```

次に新しいCodexタスクで、Codex Slidesを開いて作りたいスライドを依頼します。

## 変更履歴

- 2026-12-04: 初回登録
