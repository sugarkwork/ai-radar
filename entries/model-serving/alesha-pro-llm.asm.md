---
name: "llm.asm"
genre: "model-serving"
url: "https://github.com/alesha-pro/llm.asm"
repo: "alesha-pro/llm.asm"
license: "unknown"
flags: ["unverified"]
risk_notes: "README claims include running Qwen4-35B-A3B on an RTX 3090 and specific performance, memory, and runtime figures. These claims are unverified here. The README excerpt does not include the Quick Start procedure or license terms; the API reports the license as unknown. GitHub APIでライセンスを確認できていません。"
stars: 9592
forks: 1421
open_issues: 73
size_kb: 9382
language: "Assembly"
created: "2026-11-25"
updated: "2026-12-26"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/HeLi8866/status/2132541989350703225"]
fetched_at: "2026-12-26T14:42:44.740724+00:00"
---

# llm.asm

## 出来ること

- READMEでは、UEFIから起動するx86-64 Ring-0の推論エンジンとして説明されています。NVIDIA Ampere向けSASSカーネル、ローカルモデル推論、Tiny Cサブセットの実行環境、RAM-FS上のアプリのホットリロード、OpenAI互換HTTP/SSE APIを掲げています。これらの機能・性能はREADMEの説明で、独立検証はありません。

## 目的・背景

- Linux、CUDA、NVIDIAドライバー、libcなどを使う一般的なAIスタックを避け、UEFIから直接起動するベアメタル環境で推論とアプリ実行を行う構成として紹介されています。

## 依存関係

- READMEはLinux、CUDA、NVIDIAドライバー、libcを使わないと説明しています。

## 実行条件

- READMEの説明ではUEFI起動、x86-64、NVIDIA Ampere GPUを対象とし、実行例としてRTX 3090を挙げています。必要な機材や再現条件の詳細は、このREADME抜粋だけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME抜粋にはQuick Startへの見出しリンクはありますが、具体的な手順本文は含まれていません。

## 変更履歴

- 2026-12-26: 初回登録
