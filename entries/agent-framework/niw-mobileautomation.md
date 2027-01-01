---
name: "MobileAutomation"
genre: "agent-framework"
url: "https://github.com/niw/MobileAutomation"
repo: "niw/MobileAutomation"
license: "MIT"
stars: 160
language: "Swift"
created: "2026-06-09"
updated: "2026-12-30"
forks: 23
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 2380
archived: false
flags: ["unverified"]
risk_notes: "READMEは実験的プロジェクトと説明しています。投稿にある価格や、任意のiPhoneでの動作はREADMEでは確認できません。Foundation Model利用時はスクリーンショットを受け取らないとREADMEにあります。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KOF97AI/status/2137736157433831569"]
fetched_at: "2027-01-01T05:16:01.732833+00:00"
---

# MobileAutomation

## 出来ること

- RP2040の複合USB MIDI/HIDファームウェアとiOSアプリで、接続端末を操作する構成です。MobileAutomationClientは手動操作用、MobileAutomationAgentはScreenCaptureKitによる画面共有とLLMによる操作判断を行うチャットアプリです。画面状態の読み取りにはVoiceOverの点字ディスプレイ更新をMIDI経由で利用します。

## 目的・背景

- iOS端末上でエージェントによる自動操作を行う実験的プロジェクトとしてREADMEに説明されています。

## 依存関係

- ファームウェアはPico SDK、ARM GNU toolchain、CMakeを使用。Swift CLIはSwift 6.3以降とmacOS 26以降が必要です。iOSアプリのXcodeプロジェクト生成にはXcodeGenを使用し、AgentアプリはiOS 27とXcode 27以降が必要です。AgentはAnthropicまたはOpenAIのAPIキー、またはオンデバイスFoundation Modelを利用できます。

## 実行条件

- RP2040ボードをUSB接続します。VoiceOverは点字キーボード操作に必要で、マウス操作にはiPhoneのAssistiveTouchが必要です。Agentで画面を見せるには画面共有を開始して許可する必要があり、実画面のキャプチャは実機でのみ動作するとREADMEにあります。Foundation Modelにはスクリーンショットは送信されません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: ファームウェアはPico SDKとARM toolchainを設定し、Firmwareで`make build`、ボードをBOOTSELモードにして`make write`を実行します。アプリのプロジェクトはリポジトリルートで`make xcodegen`を実行して生成します。PicoをiOS端末にUSB接続し、用途に応じてVoiceOverまたはAssistiveTouchを有効化します。AgentではAPIキーまたはFoundation Modelを設定し、Controller接続、画面共有の開始・許可、AssistiveTouch設定を済ませて指示を入力します。

## 変更履歴

- 2027-01-01: 初回登録
