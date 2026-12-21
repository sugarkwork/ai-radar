---
name: "M3E Canvas"
genre: "other"
url: "https://github.com/lnkiai/m3e-canvas"
repo: "lnkiai/m3e-canvas"
stars: 11244
forks: 1260
open_issues: 9
size_kb: 41699
language: "TypeScript"
created: "2026-09-02"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 41
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134622845435088966"]
fetched_at: "2026-12-21T00:00:59.998076+00:00"
---

# M3E Canvas

## 出来ること

- ブラウザで Material 3 Expressive の部品を配置し、画面間のタップ・スワイプ遷移を設定できる。設計をプロンプトとしてコピーでき、任意の AI 支援や MCP 連携も用意されている。README によれば、画面はブラウザ内で編集・保存できる。

## 目的・背景

- アプリの画面構成と操作フローを視覚的に設計し、AI コーディングツールに実装指示を渡すためのスケッチツール。README は Claude Code、Codex、Gemini CLI、Cursor を利用例として挙げている。

## 依存関係

- README はブラウザ利用時のインストール、サーバー、アカウントを不要としている。技術構成として Next.js 16 と React 19 を表示している。MCP 連携のセットアップには npx を使用する。任意の AI 支援では利用者自身のキーを使用する方式が記載されている。

## 実行条件

- 公開アプリ https://lnkiai.github.io/m3e-canvas/ をブラウザで開く。README の説明ではプロジェクトをブラウザ内に保持し、ファイルやリンクで開くこともできる。ブラウザの最低バージョンと OS 別の要件は添付 README では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公開アプリを開き、部品をスマートフォンまたはデスクトップ画面へドラッグする。
2. 部品に遷移先を設定し、Preview で操作フローを確認する。
3. 設計のプロンプトをコピーして AI コーディングツールに渡す。
4. MCP を使う場合は README に記載された `npx -y m3e-canvas@latest setup` を参照する。

## 変更履歴

- 2026-12-21: 初回登録
