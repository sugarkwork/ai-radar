---
name: "Mantissa"
genre: "model-serving"
url: "https://github.com/Rccrd12/mantissa"
repo: "Rccrd12/mantissa"
language: "Python"
archived: false
stars: 4
forks: 0
open_issues: 3
size_kb: 75691
created: "2026-11-27"
updated: "2026-12-23"
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135567580500836712"]
fetched_at: "2026-12-23T06:46:13.492233+00:00"
---

# Mantissa

## 出来ること

- READMEによると、GGUFモデルを実行し、OpenAI APIおよびAnthropic API互換の経路から他のアプリで利用できます。Windowsアプリにはチャット、モデル選択、速度・GPU・メモリのモニターがあり、ターミナルからも起動できます。速度や品質に関する数値はREADME記載の作者による計測です。

## 目的・背景

- READMEは、小容量GPUで大きなMoEモデルを動かすことを掲げています。会話で使用する専門家をGPUに置き、その他をRAMに置く方式、投機的デコーディング、KVキャッシュの設定などを説明しています。

## 依存関係

- WindowsのREADME記載ではNVIDIAドライバー580以降が必要です。Linuxまたはソースからの初回起動ではエンジンをビルドするとあります。追加の依存関係の詳細は、提示されたREADME本文の範囲では確認できません。

## 実行条件

- README記載の目安は、NVIDIA RTX 20以降、VRAM 4 GB以上、RAM 16 GB以上（32 GB推奨）、ディスク約40 GBです。Qwen4-35B-A3BではVRAM 6 GB、Inkling 2 MiniではRTX 30以降かつVRAM 4 GBと記載されています。モデルや設定により条件が異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは公式READMEの案内に従い、Mantissa-Setup.exeを入手して起動し、インストール後にスタートメニューからMantissaを開きます。初回にPCを確認し、会話長を設定して、ローカルまたはダウンロードしたモデルを選択します。Linuxまたはソースからは `git clone https://github.com/Rccrd12/mantissa && cd mantissa` の後に `./mantissa.sh` を実行します。READMEでは初回起動時にPCを確認し、ダウンロード前に確認を求めると説明されています。

## 変更履歴

- 2026-12-23: 初回登録
