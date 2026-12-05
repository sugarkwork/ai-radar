---
name: "DSH iOS Simulator"
genre: "coding-agent"
url: "https://github.com/ZSeven-W/dsh-ios"
repo: "ZSeven-W/dsh-ios"
flags: ["unverified"]
risk_notes: "実機のビルドと起動にはApple Development署名が必要。README記載の機能・動作条件は作者の説明であり、独立した実機検証ではない。"
stars: 482
forks: 43
open_issues: 0
size_kb: 27508
language: "TypeScript"
created: "2026-08-19"
updated: "2026-11-10"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 21
commit_cadence: "weekly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:21:49.185733+00:00"
---

# DSH iOS Simulator

> 出典の確認日時: 2026-11-22 13:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、DeepSeek Harnessの会話からiOS SimulatorまたはUSB接続したiPhoneを操作できます。デバイスの起動、XcodeプロジェクトやSwift packageのビルドと起動、スクリーンショット、アクセシビリティツリーやOCRによるUI確認・操作、統合ログやプロセスの確認など22種類のagent toolを提供すると説明されています。

## 目的・背景

- iOSアプリの実行画面を会話内のライブパネルで確認しながら、エージェントからデバイス操作や調査を行うためのDeepSeek Harnessプラグインです。

## 依存関係

- DeepSeek Harnessと、Simulator利用時はmacOS上のiOS SimulatorおよびXcode環境が前提です。実機ではUSB接続したiPhoneとWebDriverAgentを利用し、実機向けビルドにはApple Development署名が必要とREADMEにあります。

## 実行条件

- READMEは、非macOS環境ではツールが登録されても実行時に説明付きエラーになるとしています。実機はロック解除が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpmパッケージは「@zseven-w/dsh-ios」です。Simulatorではデバイスを確認して起動し、Xcodeプロジェクト等をビルド・実行します。実機ではUSB接続後にWebDriverAgentを起動し、デバイス操作や画面確認を行います。READMEはDSH 0.1.5-rc.1でのテストを記載しています。

## 変更履歴

- 2026-12-05: 初回登録
