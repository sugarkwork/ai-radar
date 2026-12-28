---
name: "ChipTune Studio"
genre: "other"
url: "https://github.com/djgene01/ChipTuneStudio"
repo: "djgene01/ChipTuneStudio"
license: "MIT"
stars: 41
language: "C#"
created: "2026-12-08"
updated: "2026-12-16"
forks: 0
open_issues: 1
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 45419
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応条件を独立に実機検証していない。AI機能の利用にはClaudeとのMCP接続が必要と記載されているが、READMEの提示範囲では接続手順・アカウント条件を確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131056348322508986"]
fetched_at: "2026-12-28T00:05:34.787563+00:00"
---

# ChipTune Studio

## 出来ること

- READMEによると、15種のレトロ機器の音源チップとポリフォニックなStudio音源で作曲できる。GUIでのノート入力に加え、PythonスクリプトやMCP経由で編集可能な曲を作成・編集し、再生、ミックス分析、WAV/MP3への書き出しができると説明されている。MMLおよびMIDIの入出力、NSF/SPC/VGM/VGZの読み込みも記載されている。

## 目的・背景

- チップチューンやポリフォニック音楽を制作するWindowsデスクトップスタジオとして、Claudeから操作できるように作られたとREADMEに記載。AIを使わず手作業で作曲する用途も案内されている。

## 依存関係

- README記載では、エンジンは.NET 10で依存関係なし。Pythonスクリプト機能はPython 3.13のバッジがある。Claude連携はMCPサーバーを利用する。

## 実行条件

- READMEはWindows向けデスクトップアプリと説明し、最新リリースのMSIインストールまたはソースからのビルドを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、最新リリースのMSIをインストールし、Play後にグリッドをクリックしてメロディーを追加する。Claude連携ではMCPサーバーを接続して作曲を依頼する手順が案内されている。

## 変更履歴

- 2026-12-28: 初回登録
