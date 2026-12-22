---
name: "LichtFeld Studio"
genre: "other"
url: "https://github.com/MrNeRF/LichtFeld-Studio"
repo: "MrNeRF/LichtFeld-Studio"
license: "GPL-3.0"
stars: 4205
language: "C++"
created: "2023-07-30"
updated: "2026-12-21"
forks: 562
open_issues: 244
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 200786
archived: false
flags: ["unverified"]
risk_notes: "Windowsの事前ビルド版はPortal経由で、有料アクセス（任意額の寄付と登録が必要）とREADMEに記載されています。ソースビルドは無料とされています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135141036330758203"]
fetched_at: "2026-12-21T23:02:04.057603+00:00"
---

# LichtFeld Studio

## 出来ること

- 公式READMEによると、COLMAPデータセットから3D Gaussian Splattingシーンを学習し、チェックポイントから学習を再開できます。PLY、SOG、SSOG、SPZ、GLB、RAD、USDなどを開いて編集し、各種形式や単体HTMLビューアとして書き出せます。Pythonプラグイン、埋め込みPython、MCPで操作を自動化できます。

## 目的・背景

- READMEでは、学習、リアルタイム表示、Gaussianの編集、書き出し、自動化を一つのネイティブアプリケーションにまとめるワークステーションとして説明されています。

## 依存関係

- README記載の実行要件はNVIDIA GPUとNVIDIAドライバーです。ソースビルドにはC++23およびCUDA 12.8以降のツールチェーンが必要とされています。

## 実行条件

- READMEによると、NVIDIA GPUはcompute capability 7.5以降、NVIDIAドライバーは570以降が必要です。Windowsが現在の主な事前ビルド配布対象で、ソースビルドはWindowsとLinuxに対応するとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存のGaussian splatを編集する場合、READMEの手順は次のとおりです。1) **File > Import**を選ぶか、PLY、SOG、SSOG、SPZ、GLB、RAD、USDファイルをウィンドウへドロップして開く。2) 選択ツールで編集対象を指定し、削除する場合はDeleteキーを押す。3) **File > Export**で保存する。Ctrl+Zで操作を取り消せます。

## 変更履歴

- 2026-12-22: 初回登録
