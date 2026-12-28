---
name: "Tintero"
genre: "model-serving"
url: "https://github.com/GodGMN/tintero"
repo: "GodGMN/tintero"
license: "MIT"
stars: 98
language: "Cuda"
created: "2026-11-21"
updated: "2026-12-27"
forks: 21
open_issues: 19
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 56001
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130846475118584288"]
fetched_at: "2026-12-28T08:07:22.653049+00:00"
---

# Tintero

## 出来ること

- Qwen4-35B-A3BとInkling-2-Miniをローカルで実行し、ブラウザーでチャットしたり、OpenAI互換クライアントから接続したりできるとREADMEに記載。画像入力は対応するvision presetとモデルのprojector fileを使う手順が案内されている。

## 目的・背景

- READMEは、NVIDIA 12 GB GPUでもQwen4を実行できることを掲げ、利用ハードウェアごとのモデルと実行方法を案内している。性能例としてRTX 4070 12 GBでの生成速度を掲載しているが、プロンプトや設定は環境によって異なると明記されている。

## 依存関係

- READMEのクイックスタートではPython 3.10以上と互換性のあるGPUドライバーが必要。Windows/LinuxのNVIDIA向け手順が示されている。

## 実行条件

- WindowsまたはLinuxとNVIDIA GPUでは、配布アーカイブを展開してWindowsはINSTALL-TINTERO-WEB.bat、Linuxはsh install-web.shを実行する手順。Qwen4を選んでインストールし、Open TinteroからChatを開く。端末は利用中も開いたままにする。READMEはほかにAMD、Intel、Apple Silicon向けの条件を個別ガイドで案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows/LinuxのNVIDIA環境では配布アーカイブを展開し、WindowsはINSTALL-TINTERO-WEB.bat、Linuxはsh install-web.shを実行。Qwen4を選択してインストールし、Open TinteroからChatを開く。モデルのダウンロードサイズはREADME記載で約33–37 GB。

## 変更履歴

- 2026-12-28: 初回登録
