---
name: "Awesome Hermes Skills"
genre: "coding-agent"
url: "https://github.com/ChuckSRQ/awesome-hermes-skills"
repo: "ChuckSRQ/awesome-hermes-skills"
license: "MIT"
stars: 83
language: "Python"
created: "2026-04-15"
updated: "2026-12-29"
forks: 11
open_issues: 3
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2365
archived: false
flags: ["unverified"]
risk_notes: "READMEはartifact-previewのインストールにcurlで取得したスクリプトをbashへ渡す手順を掲載している。スクリプト内容や各スキルの実用性・再現性はこの資料だけでは確認していない。README上のMIT表記はリポジトリ全体の記載で、各収録物の個別条件は未確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2139210181976244393"]
fetched_at: "2027-01-02T06:16:23.634887+00:00"
---

# Awesome Hermes Skills

## 出来ること

- READMEは6つのHermes Agent向けスキルを紹介している。artifact-previewはHTML成果物のライブプレビュー、レイアウト自動判定、インライン編集、スクリーンショット、履歴保存を説明。deep-researchは9つの観点を使う調査手順を説明。agentic-self-improvementは行動ベンチマークとGEPAによる最適化ループを説明。gh-copilotは23の開発スキルをGitHub Copilot CLIから呼び出す方法を掲載。browser-harnessはChrome DevTools Protocolを使うブラウザー作業の手引き、chrome-devtoolsはアクセシビリティやCore Web Vitals等の調査手引きを含むと記載されている。これらの機能・効果はREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、Hermes Agent向けに6つのスキルをまとめたリポジトリとして説明し、Hermes Agentコミュニティ向けに保守すると記載している。

## 依存関係

- READMEには個別スキルの完全な依存関係一覧はない。記載された利用例ではartifact-previewがChromeを起動し、agentic-self-improvementがDSPy統合を用い、gh-copilotがGitHub Copilot CLIを対象とする。

## 実行条件

- READMEのセットアップ例はリポジトリをcloneしてHermesのskillsディレクトリへ配置する方法を示す。artifact-previewのインストール例はmacOS Previewへのスクリーンショット保存とCmd+Shift+Eの操作を記載。OS全体の対応範囲や各スキルの実行条件はREADMEだけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、リポジトリをcloneして ~/.hermes/skills に配置すること。個別スキルを使う場合は、READMEの例に従い各スキルのディレクトリを ~/.hermes/skills/ へコピーする。artifact-previewにはcurlでinstall.shを取得してbashへ渡すワンライン例が掲載されている。

## 変更履歴

- 2027-01-02: 初回登録
