---
name: "DSH Desktop"
genre: "coding-agent"
url: "https://github.com/dataelement/dsh-desktop"
repo: "dataelement/dsh-desktop"
license: "MIT"
stars: 19197
language: "JavaScript"
created: "2026-08-13"
updated: "2026-12-28"
forks: 683
open_issues: 209
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 100
size_kb: 273882
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2130666035376271381"]
fetched_at: "2026-12-28T11:46:26.818338+00:00"
---

# DSH Desktop

## 出来ること

- DeepSeek Harnessを基盤にしたデスクトップAgentアプリ。モデル提供元の設定補助、Office用テンプレートからのDOCX・XLSX・編集可能なPPTX作成、作業用アプリの導入・利用、Agent Presetの移行、スマートフォンからのセッション接続、プラグイン故障時の安全モードや復旧を提供するとREADMEに記載されています。

## 目的・背景

- DeepSeek HarnessのAgent Runtime、Web UI、基本的なモデル接続を利用し、主流モデルの設定、Officeテンプレート、起動・プラグイン障害からの復旧、作業用アプリ、デスクトップ統合を加えるプロジェクトです。

## 依存関係

- READMEによると、デスクトップ版にはPythonとOffice処理用依存関係が同梱され、別途これらの実行環境を導入する必要はありません。DeepSeek Harnessとその依存物は、それぞれの上流ライセンスおよび商標規則に従います。

## 実行条件

- README記載の対応環境はmacOS Apple Silicon、macOS Intel、Windows x64です。Windows ARM64とLinuxは未対応。配布形式はmacOSが署名・公証済みDMG/ZIP、Windows x64がコード署名済みNSISインストーラーです。

対応言語: READMEは簡体字中国語、英語、日本語、ロシア語、スペイン語、ポルトガル語の各版を案内。PPT生成内容は中国語と英語に対応するとREADMEに明記。その他のAgent入出力機能の対応言語はREADMEからは特定できない。（出典: https://github.com/dataelement/dsh-desktop）
日本語対応: 日本語版READMEが案内されています。PPT生成内容の対応言語としてREADMEが明示するのは中国語と英語で、日本語のPPT生成対応はこのREADMEでは確認できません。その他のAgent機能で日本語を入出力できるかは不明。（出典: https://github.com/dataelement/dsh-desktop）

## 最短手順

- READMEの案内に従い公式サイト（https://www.dshdesktop.com/zh/）からアプリを入手します。Office作成ではモードとテンプレートを選び、材料を渡してAgentに作成させます。安全モードはHarnessメニューから選択でき、macOSでは `open -a "DSH Desktop" --args --safe-mode` でも起動できます。

## 変更履歴

- 2026-12-28: 初回登録
