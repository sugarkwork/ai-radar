---
name: "gpuq"
genre: "coding-agent"
url: "https://github.com/BenDLH/gpuq"
repo: "BenDLH/gpuq"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 473
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135579403723677832"]
fetched_at: "2026-12-23T06:58:35.449034+00:00"
---

# gpuq

## 出来ること

- READMEの説明では、gpuqはWindows PCのNVIDIA GPUジョブを一列に管理し、GPUが空くまで待たせてからジョブを開始します。手動で起動したComfyUIやゲーム、スクリプトによるGPU使用も検知して待機するとしています。キューの確認、ジョブの追加・待機・ログ閲覧などをCLIから行い、ブラウザーUIでも状態を確認できます。

## 目的・背景

- 作者は、GPUが使用中のときにコーディングエージェントが待機したり、同時に別の実行を始めてメモリー不足になる状況を避ける目的で作ったとREADMEに記載しています。これは作者による説明です。

## 依存関係

- READMEでは「Plain Python, no dependencies」と説明しています。インストールにはpipxを使います。

## 実行条件

- README記載の条件は、Windows、ドライバーがインストール済みで`nvidia-smi`から確認できるNVIDIA GPU、Python 3.10以上、pipxです。LinuxとmacOSは非対応と明記されています。キューはそのPC上のWindowsユーザー単位で使う説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従う場合、`pipx install gpuq-cli`で導入し、`gpuq install`でログオン時に起動するタスクを登録します。確認用ジョブは`gpuq add --label hello --estimate 1m -- nvidia-smi`です。READMEでは`gpuq list --all`で結果を確認し、`gpuq log <id>`で出力を表示する手順も案内しています。ここに記載した手順はREADME由来で、独立した実行確認はありません。

## 変更履歴

- 2026-12-23: 初回登録
