---
name: "OP Studio"
genre: "3d-motion"
url: "https://github.com/ZSeven-W/op-studio"
repo: "ZSeven-W/op-studio"
stars: 7792
forks: 676
open_issues: 25
size_kb: 445826
language: "Rust"
created: "2026-02-17"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134892874668122498"]
fetched_at: "2026-12-21T13:27:59.489630+00:00"
---

# OP Studio

## 出来ること

- READMEによると、自然言語によるUI生成、複数エージェントによる編集、CodexなどへのMCP連携、CLI操作、コード書き出しに対応する。3D Stageではプリミティブを移動・回転・拡縮し、編集可能な.op形式で保存してGLBを書き出せる。実用性と再現性は未検証。

## 目的・背景

- 作者はOpenPencilをOP Studioに改称し、ベクターデザイン、プロトタイプ、編集可能な3Dシーンを扱うツールとして開発している。

## 依存関係

- READMEではWindowsのポータブルZIPとVSIXにVisual C++ Redistributableが必要とされる。AIモデルの詳細な接続条件は添付READMEの範囲では不明。

## 実行条件

- READMEはWebアプリとmacOS・Windows・Linuxのネイティブデスクトップ版を案内している。macOSはHomebrew、WindowsはScoop、LinuxはAppImageまたは.debなどの導入方法を掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OSに対応する公式配布版を導入する。3Dモデルを作るにはツールバーの立方体から3D Stageを開き、プリミティブを追加する。レイヤーを選び、軸をドラッグして編集する。空白部分のドラッグで視点を回し、.opで保存後、Export GLBを選択する。

## 変更履歴

- 2026-12-22: 初回登録
