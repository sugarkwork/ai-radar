---
name: "Mirli (旧 Soundbox)"
genre: "tts-audio"
url: "https://github.com/HamSanders/soundbox"
repo: "HamSanders/soundbox"
license: "unknown"
stars: 240
language: "TypeScript"
created: "2026-10-13"
updated: "2026-11-22"
forks: 24
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 371119
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIのライセンス値はunknownだが、READMEはMITと記載。実際のモデルごとの利用条件はモデルのライセンス表示を確認する必要がある。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Ryrenz/status/2119611432161436098"]
fetched_at: "2026-11-22T16:19:38.433409+00:00"
---

# Mirli (旧 Soundbox)

> 出典の確認日時: 2026-11-22 16:18 UTC ～ 2026-11-22 16:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 音響効果・環境音、インストゥルメンタル、歌詞付きの歌、音声、ボイスクローン、音声変換を生成する。タイムライン上で複数トラックを編集し、MIDIやミックスダウンも扱える。MCPサーバーには24個のツールがあるとREADMEに記載。

## 目的・背景

- READMEは、オープンウェイトモデルを自分のGPUで動かす、ElevenLabsやSunoのローカル代替を掲げている。アカウント不要・オフライン動作をうたう。

## 依存関係

- 音声モデルはaudio.cpp経由で動作し、Pythonのセットアップは不要とREADMEに記載。モデルは選択時にダウンロードされ、モデルごとにライセンスが表示される。

## 実行条件

- Windows 10/11 x64、Apple siliconおよびIntel Mac、Linux x64（glibc 2.35以上）のインストーラーが記載されている。NVIDIA GPUではCUDA、Apple siliconではMetalを想定。GPUなしでも動作するが遅いとREADMEは説明。AMD/Intel GPUのVulkan利用は検証済みモデルで未確認と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownloadからOSに合うインストーラーを入手して起動し、SFXで素材・動作・空間を記述して生成する。初回は選択したモデルをダウンロードする。READMEにはClaude Code、Cursor、Codex向けの導入プロンプトとINSTALL-AGENT.mdへの案内もある。

## 変更履歴

- 2026-12-05: 初回登録
