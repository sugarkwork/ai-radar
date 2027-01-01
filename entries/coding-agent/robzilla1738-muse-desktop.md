---
name: "Muse Desktop"
genre: "coding-agent"
url: "https://github.com/robzilla1738/muse-desktop"
repo: "robzilla1738/muse-desktop"
license: "MIT"
language: "TypeScript"
created: "2026-10-13"
updated: "2026-12-08"
forks: 9
open_issues: 10
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 48331
archived: false
flags: ["unverified"]
risk_notes: "非公式コミュニティ製ソフトで、Metaとの提携・支援はない。利用には別途インストール済みでサインインしたMuse Code CLIが必要。README記載の機能・互換性は独立実機検証していない。"
stars: 71
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137926868158263721"]
fetched_at: "2027-01-01T00:16:55.720091+00:00"
---

# Muse Desktop

## 出来ること

- 既存のMuse Code CLIをデスクトップから利用し、会話や推論要約、ツール活動、出力を表示する。CLIセッションの再開、検索、ピン留め、ローカルアーカイブ、Markdown書き出し、プロジェクトのGit状態表示、ファイル参照、音声入力、CLI履歴の取り込み等をREADMEが説明している。

## 目的・背景

- Muse Code CLIの既存インストール、サインイン、プロジェクト設定、保存済み会話を、macOS・Windows・Linux対応のデスクトップ画面から扱うコミュニティ製コンパニオン。Meta製品ではなく、Metaとの提携・承認・支援もないとREADMEに明記されている。

## 依存関係

- 配布版の利用には別途インストール済みでサインインしたMuse Code CLIが必要。ローカル開発にはNode.js 22.12以降と、`muse serve`対応のMuse Codeが必要。READMEではMuse Code 1.4.7および`@muse-code/sdk` 1.4.7で検証したと記載。

## 実行条件

- README記載の対応OSはmacOS 13以降、Windows 10/11、Linux x64・arm64。配布版はmacOS Apple Silicon/Intel、Windows x64/ARM64、Linux x64/ARM64向け。ローカル起動は依存関係を用意して`npm ci`、`npm run dev`を実行する。macOSのパッケージ作成にはApple Xcode Command Line Toolsも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Muse Codeの手順でCLIをインストールしてサインインし、ターミナルで`muse --version`を確認する。README掲載のRelease 0.2.0から該当OS用ビルドを取得して起動し、プロジェクトを開いて信頼確認を行う。開発起動はリポジトリ内で`npm ci`、続けて`npm run dev`。

## 変更履歴

- 2027-01-01: 初回登録
