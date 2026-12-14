---
name: "anarlog"
genre: "other"
url: "https://github.com/fastrepl/anarlog"
repo: "fastrepl/anarlog"
license: "MIT"
stars: 10138
language: "Rust"
created: "2024-12-09"
updated: "2026-12-14"
forks: 865
open_issues: 34
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 944481
archived: false
flags: ["unverified"]
risk_notes: "WindowsおよびLinux版はREADMEでベータと記載。実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/JackyPengcnm/status/2132372174451163232"]
fetched_at: "2026-12-14T07:47:32.257766+00:00"
---

# anarlog

## 出来ること

- READMEでは、会議ボットを参加させずに端末音声を取り込み、文字起こしを行い、ノートと文字起こしをローカルSQLiteに保存すると説明されています。録音はローカルファイルで、Markdownへのエクスポートにも対応すると記載されています。文字起こしは対応端末上の内蔵モデル、ローカルサーバー、選択したプロバイダー、または任意のAnarlog Cloudを利用できます。

## 目的・背景

- 会議用のローカルファーストなオープンソースAIノートとして説明されています。クラウドを使わずに録音・ノートを利用でき、ホスト型AI、暗号化CloudSync、共有はPro機能とされています。

## 依存関係

- macOSではHomebrewまたはDMG、WindowsではインストーラーまたはMicrosoft Store、LinuxではAPT・AppImage・deb・Arch Linux PKGBUILDの導入方法がREADMEに記載されています。要約・チャットを端末内で行う場合はOllamaやLM Studioなどのローカルモデルサーバーが利用できます。

## 実行条件

- macOS 15以降はApple SiliconまたはIntelに対応。ライブ端末内文字起こしは対応するApple Silicon Macが必要です。内蔵WhisperモデルはApple Silicon、Windows、Linuxでバッチ文字起こしに対応し、x86-64ではAVX2、FMA、F16C、BMI2対応CPUが必要と記載されています。Windows x64版とLinux版はベータです。Intel Macではローカル文字起こしサーバーまたは選択したプロバイダーを使うとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS 15以降では `brew install --cask anarlog` を実行します。Windows・LinuxのビルドとmacOS DMGは anarlog.so/download から入手でき、各リリースのビルドにはSHA-256チェックサムがあるとREADMEに記載されています。インストール後の最初の会議の録音手順は公式クイックスタートを参照するよう案内されています。

## 変更履歴

- 2026-12-14: 初回登録
