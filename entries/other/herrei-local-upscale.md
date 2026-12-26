---
name: "LocalSR"
genre: "other"
url: "https://github.com/HerRei/local-upscale"
flags: ["unverified"]
risk_notes: "投稿はリポジトリを「MITライセンス」と紹介している一方、提供されたリポジトリ情報のライセンス欄はAGPL-3.0。README本文でアプリ本体のライセンスを確認できないため、ライセンス条件は要確認。投稿のv0.5.0機能紹介とREADME記載のv0.7.4-beta相当の機能・版も一致するとは限らない。"
repo: "HerRei/local-upscale"
stars: 570
forks: 29
open_issues: 40
size_kb: 1270096
language: "Python"
created: "2026-08-06"
updated: "2026-12-26"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2124269737106661643"]
fetched_at: "2026-12-26T17:06:24.731747+00:00"
---

# LocalSR

## 出来ること

- 写真・イラストを2×、3×、4×または指定サイズに拡大し、ノイズ、ぼけ、JPEG劣化の修復、白黒写真・動画のカラー化、傷や不要物の塗りつぶし編集ができるとREADMEに記載。動画はフレーム単位で処理し、元のタイミング、回転、音声を保持すると説明されている。編集プロンプト機能や一括処理、設定のレシピ保存にも対応。

## 目的・背景

- 作者は、端末のコマンドラインで使っていた画像拡大モデルを扱いやすいデスクトップアプリにまとめ、モデルを各自のコンピューターで実行できるようにしたと説明している。

## 依存関係

- モデルや処理エンジンは利用する機能・環境によって異なる。READMEにはQuick、Bestの各処理で使うモデルや、CUDA、ROCm、DirectML、OpenVINO等の実行エンジンが記載されている。

## 実行条件

- README記載のデスクトップ版はmacOS 14以降のApple Silicon、Windows 10/11 x86-64、またはLinux x86-64に対応。NVIDIA、AMD、Intel向けのGPU実行条件があり、CPUのみでも実行可能とされる。Windows/Linuxで初回起動時にGPUを確認して実行エンジンを提示する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはダウンロードページまたはGitHub Releasesから入手し、画像を選択してQuickまたはBestを指定して処理する流れを案内している。ブラウザーのデモも案内されている。

## 変更履歴

- 2026-12-26: 初回登録
