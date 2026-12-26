---
name: "MemoPPT"
genre: "coding-agent"
url: "https://github.com/LameGz/MemoPPT"
repo: "LameGz/MemoPPT"
license: "MIT"
stars: 31
language: "Python"
created: "2026-12-07"
updated: "2026-12-24"
forks: 4
open_issues: 0
commits_30d: 69
commit_cadence: "daily"
commits_90d: 69
size_kb: 83114
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2133049553909629281"]
fetched_at: "2026-12-26T07:03:49.295839+00:00"
---

# MemoPPT

## 出来ること

- READMEによると、参考画像や旧PPTXからレイアウト・スタイルを学習してテンプレート庫を作り、内容に応じた選型・計画を経て、編集可能なPPTXを生成するローカルツールです。HTML、SVG、ネイティブ図表・表などを使う生成経路や、生成物の検査機能も説明されています。これらの機能・効果の説明はリポジトリ作者による記載で、独立した実機検証ではありません。

## 目的・背景

- 作者は、画像一枚のPPTXになって編集できないこと、過去に調整したレイアウトが再利用されにくいこと、学習したテンプレートを把握・活用しにくいことを課題として挙げています。MemoPPTはモデルの微調整や内蔵モデルAPIを使わず、既存のAgentが内容理解などを担い、MemoPPTがローカルでレイアウト学習・編成・PPTX生成を担う設計と説明されています。

## 依存関係

- READMEに明記された構成要素はPython、SQLite、Pillow、NumPy、Playwright Chromiumです。画像の理解・ブループリント整理にはホスト側のAgentが必要とされ、内蔵VLMはないと説明されています。依存関係の完全な一覧はこのREADME抜粋では確認できません。

## 実行条件

- READMEのバッジにはPython 3.10+とあります。PPTX生成のHTML経路ではPlaywright Chromiumを使うと記載されています。Microsoft PowerPointがない場合は草稿として明示的に受け入れられる一方、正式なPowerPoint検査とは区別されます。OS別の対応条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本的な流れは、参考画像または旧PPTXを`learn-image`／`learn`などで学習し、`memoppt catalog`でテンプレートを確認、`prepare`→`plan`→`recommend`で計画し、HTML経路でビルドする手順です。例として`memoppt catalog --library "$MEMOPPT_HOME/layouts.sqlite" --html catalog.html`が掲載されています。具体的な入力・生成コマンドはREADMEの「快速开始」節を参照してください。

## 変更履歴

- 2026-12-26: 初回登録
