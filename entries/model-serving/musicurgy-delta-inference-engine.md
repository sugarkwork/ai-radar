---
name: "Delta Inference Engine"
genre: "model-serving"
url: "https://github.com/musicurgy/delta-inference-engine"
flags: ["unverified"]
risk_notes: "投稿の速度は開発者報告。READMEの表では192 GB時49.8 tok/s、64 GB時29.0 tok/sで、投稿の50 tok/s・30 tok/sとは数値が少し異なる。READMEでは速度に回答品質へ影響するショートカットを使用すると説明しているが、その詳細や品質への影響はここで確認できる範囲に含まれていない。"
repo: "musicurgy/delta-inference-engine"
stars: 120
forks: 17
open_issues: 3
size_kb: 71323
language: "C++"
created: "2026-10-26"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2138846055861293138"]
fetched_at: "2027-01-01T14:24:42.012571+00:00"
---

# Delta Inference Engine

## 出来ること

- 公式READMEによると、Windows上でDeepSeek-V4.1-Flash-1214（552 billion parameters）を単一のNVIDIA RTX GPUとシステムRAMで実行する。チャット画面とOpenAI・Anthropic互換APIを提供し、Ollama APIにも対応すると記載されている。

## 目的・背景

- Linuxを対象とするXolotlをWindowsへ移植したプロジェクトとREADMEに記載されている。READMEは、RTX 3090での速度表を掲載し、測定値は回答が少し変わるショートカットを使っていると説明している。速度は開発者による測定として扱う。

## 依存関係

- 初回起動時に必要なものをセットアップする。READMEにはPython 3.10〜3.14、NVIDIAドライバー580以降、対象GPU向けエンジン、Hugging Faceから取得するモデルファイルが記載されている。モデルファイルは推奨設定で約233〜395 GBと説明されている。

## 実行条件

- Windows 10または11の64-bit環境、NVIDIA RTX 20以降でVRAM 12 GB以上、システムRAM 64 GB以上（128 GB以上推奨）、十分な空き容量のあるNVMe SSD、x86-64 CPUが必要とREADMEに記載されている。READMEの速度表はRTX 3090での測定で、192 GBの行は49.8 tok/s、64 GBの行は29.0 tok/s。128 GB・96 GBの行は192 GB機でRAMを制限して測定した値とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順では、リポジトリを短いパスのフォルダーへ取得し、`Start DeepSeek.bat`を起動する。初回起動時にPython、CPU向けエンジン、モデル保存先、モデルファイルを順に設定・取得し、チャットページを開く。

## 変更履歴

- 2027-01-01: 初回登録
