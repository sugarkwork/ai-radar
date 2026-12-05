---
name: "llama-modchip"
genre: "model-serving"
url: "https://github.com/synchopate/llama-modchip"
repo: "synchopate/llama-modchip"
license: "Apache-2.0"
stars: 1404
language: "Python"
created: "2026-10-29"
updated: "2026-11-22"
forks: 138
open_issues: 27
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7222
archived: false
flags: ["unverified"]
risk_notes: "README記載の各種ベンチマーク値、モデル適合性、対応バックエンドの動作は独立に検証していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/neuronxwhite/status/2119638514379923784"]
fetched_at: "2026-11-23T01:31:46.445777+00:00"
---

# llama-modchip

> 出典の確認日時: 2026-11-23 01:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、RAM容量やCPU ISA、モデルファミリーを検出し、条件に合わせてモデルを選択・実行するllama.cppベースの推論エンジン。CPU推論向けのRouteCrack 2.0、量子化Split-KV decode、HARP-Cache v2を掲げ、Linux、macOS Metal、CUDA、Vulkan、Windows 11を対応環境として記載している。掲載された速度やメモリ使用量はREADMEの報告値で、独立検証はしていない。

## 目的・背景

- READMEは、16 GB・32 GB・64 GBのRAM tier別にモデルと実行条件を示し、手元のRAMに収まるオープンウェイトモデルを利用するための推論エンジンとして紹介している。

## 依存関係

- READMEが明示する基盤はllama.cpp（`46eb1742d` / `b12604`へのrebaseとの記載）。依存関係の完全な一覧は提示されたREADME抜粋から確認できない。

## 実行条件

- READMEはLinux、macOS、Windows向けのセットアップを案内し、RAM tier・CPU ISAによる自動選択を説明している。Linuxのポータブルバイナリ手順はx86_64およびGLIBC 2.30以下を条件としている。使用モデルやバックエンドによって必要RAM等の条件が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/synchopate/llama-modchip.git`、`cd llama-modchip`、`./modchip setup`、`./modchip chat`。setupはRAMとCPU ISAを検出し、SHA-256を検証して`start_server.sh`を作成すると説明されている。

## 変更履歴

- 2026-12-05: 初回登録
