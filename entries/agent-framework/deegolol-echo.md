---
name: "Echo"
genre: "agent-framework"
url: "https://github.com/deegolol/echo"
repo: "deegolol/echo"
license: "MIT"
stars: 132
language: "Python"
created: "2026-12-20"
updated: "2026-12-22"
forks: 14
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 13416
archived: false
flags: ["unverified"]
risk_notes: "プランナーにはAnthropic、OpenAI、DeepSeekのAPIキーが必要とREADMEに記載されていますが、API利用料金や各社側の利用条件はこの資料では確認できません。ベンチマークは作者側の報告で、別途検証していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135244239839826223"]
fetched_at: "2026-12-22T08:32:08.672260+00:00"
---

# Echo

## 出来ること

- READMEでは、Windows UI Automationを優先し、UI Automationで認識できない画面要素にはローカルのEcho Vision 1を使うデスクトップエージェントと説明されています。音声認識にはParakeet v3、音声合成にはKokoro-82M ONNXを使うとしています。マウスを動かすかキーを押すと操作権が戻り、Escを2回押すと停止する機能も記載されています。性能値や対応アプリの広さはREADMEにある作者側の報告です。

## 目的・背景

- READMEでは、Windows向けの無料・オープンソースのSkydive代替として紹介されています。画面操作にWindows UI Automationとローカル視覚モデルを組み合わせ、音声を使った操作を提供するプロジェクトです。

## 依存関係

- READMEに記載された構成は、Windowsデスクトップコンパニオン、Windows UI Automation、ローカル実行するEcho Vision 1、プランナー用のAnthropic・OpenAI・DeepSeek APIキー、ローカル音声認識のParakeet v3、音声合成のKokoro-82M ONNXです。モデルの選択によって必要なGPUメモリが異なり、NVIDIA向けにはllama.cppのCUDAビルドもダウンロードするとあります。

## 実行条件

- READMEの最小要件はWindows 10または11の64ビット、RAM 16 GB、プランナー用APIキーです。ローカル視覚モデルを使う場合は最低8 GBのVulkan対応GPUが記載されています。CPUのみのUI Automationモードも記載されています。インストール案内の見出しはWindows 11 x64ですが、要件表ではWindows 10/11を最小要件としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからEchoSetup.exeをダウンロードして実行します。READMEによると、管理者権限なしで現在のユーザー用にインストールされます。
2. 初回案内で視覚モデルを選びます。READMEはGPUメモリに応じたモデル選択肢を案内しています。
3. 案内画面、または右クリックメニューのAPI keysからプランナー用APIキーを設定します。READMEではキーをWindows DPAPIで暗号化すると説明しています。
4. 雲アイコンをクリックするかCtrl+Alt+Spaceを押し、音声で指示します。操作中はStopでタスクを終了できます。

## 変更履歴

- 2026-12-22: 初回登録
