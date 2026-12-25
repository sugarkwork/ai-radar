---
name: "CorridorKey"
genre: "other"
url: "https://github.com/nikopueringer/CorridorKey"
flags: ["unverified"]
risk_notes: "ライセンスは取得資料から確定できない。作者は全環境をテストしていないと明記。青スクリーン対応はTorchバックエンドに限定され、MLXは緑のみ。6～8GB VRAMでの動作は作者の見込み。 GitHub APIでライセンスを確認できていません。"
repo: "nikopueringer/CorridorKey"
stars: 15072
forks: 906
open_issues: 87
size_kb: 40587
language: "Python"
created: "2026-02-25"
updated: "2026-05-28"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136288823034396748"]
fetched_at: "2026-12-25T04:54:09.359007+00:00"
---

# CorridorKey

## 出来ること

- 作者によると、グリーン／ブルースクリーン映像から前景の非乗算カラーと線形アルファを推定し、髪やモーションブラーなどの半透明部分を保持する。画面色の自動判定または手動指定、16/32bit Linear float EXRの読み書き、微小な背景要素の除去機能を説明している。青スクリーンはTorchのみ対応。

## 目的・背景

- 前景と背景の色が混ざる境界画素を分離し、合成用の前景色とアルファを得ることが目的。作者は従来のキーイングや二値マスクで失われやすい半透明部分を扱うために開発したと説明している。

## 依存関係

- uvでPython 3.10以上、仮想環境、パッケージを管理。CUDA、MLX、Linux向けAMD ROCmの選択肢がある。Alpha Hintは編集ソフト等で用意でき、GVM、VideoMaMa、BiRefNetは任意。VideoMaMaには追加のStable Video Diffusionモデルとライセンスへの同意が必要。

## 実行条件

- WindowsのNVIDIA GPU加速にはCUDA 12.8以上をサポートするドライバーが必要。AMD RX 7000/9000系のROCm対応はLinux向けで、Windowsでは実験段階。GVMは約80GB VRAMを要求。VideoMaMaも高いVRAM容量を要求し、省メモリ化は完全には統合されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsではリポジトリを取得し、Install_CorridorKey_Windows.batを実行する。Linux/macOSではInstall_CorridorKey_Linux_Mac.shをbashで実行する。手動導入ではuv sync、CUDA利用時はuv sync --extra cuda、Apple Silicon MLX利用時はuv sync --extra mlxを選ぶ。基本モデルは初回実行時に取得される。Alpha Hintを用意し、必要に応じて--screen-color greenまたは--screen-color blueで画面色を指定する。

## 変更履歴

- 2026-12-25: 初回登録
