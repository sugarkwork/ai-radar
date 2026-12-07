---
name: "ProMatte"
genre: "other"
url: "https://github.com/scornik/ProMatte"
repo: "scornik/ProMatte"
license: "GPL-2.0"
stars: 18
language: "C++"
created: "2026-09-08"
updated: "2026-11-28"
forks: 6
open_issues: 1
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 11
size_kb: 116246
archived: false
flags: ["unverified"]
risk_notes: "READMEにはWindows版の実機検証、Linux/macOS版のテスト結果も記載されているが、ここでは独立検証していない。対象OS・OBS版の要件はパッケージ版に依存する。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/awe0_io/status/2120903059337576752"]
fetched_at: "2026-12-07T21:46:01.841996+00:00"
---

# ProMatte

## 出来ること

- 公式READMEでは、OBS Studio向けのリアルタイムAI背景除去フィルターとして説明されている。カメラ映像の背景を透明化、ぼかし、色・画像・動画・別のOBSソースへの置換、または減光できる。READMEの説明では処理はローカルで行われ、GPUアクセラレーションとCPUフォールバックに対応する。

## 目的・背景

- グリーンバックを設置せずに、OBSのカメラ映像から背景を処理する用途。ローカル処理でクラウドやアカウントを必要としないこともREADMEに記載されている。

## 依存関係

- OBS Studioが必要。1.0.3パッケージの対応OBS版は33.0以上。追加依存や推奨GPUはOSとパッケージによって異なる。

## 実行条件

- README記載の1.0.3最低要件は、Windows 10 1903 64-bit、Ubuntu 26.04 x86_64、またはmacOS 13（Intel/Apple Silicon）、およびOBS 33.0。推奨OBS版は33.0.1。GPUはD3D12対応GPUまたはCPUのみでも可とされ、CPUのみの場合の最低条件は4スレッド。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応OS用のパッケージをインストールしてOBSを起動し、カメラソースを右クリックして「フィルター」→「+」→「ProMatte AI Background Removal」を選ぶ。BackgroundをRemove（透明）またはBlur／Replace／Dimに設定し、QualityをAutoにする。必要ならModel managerからRobust Video Mattingをダウンロードする。

## 変更履歴

- 2026-12-07: 初回登録
