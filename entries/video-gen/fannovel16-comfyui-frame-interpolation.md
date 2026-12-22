---
name: "ComfyUI Frame Interpolation"
genre: "video-gen"
url: "https://github.com/Fannovel16/ComfyUI-Frame-Interpolation"
repo: "Fannovel16/ComfyUI-Frame-Interpolation"
license: "MIT"
stars: 1108
language: "Python"
created: "2023-07-31"
updated: "2026-12-11"
forks: 148
open_issues: 69
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 4
size_kb: 81718
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135367254887862536"]
fetched_at: "2026-12-22T16:44:40.088738+00:00"
---

# ComfyUI Frame Interpolation

## 出来ること

- ComfyUI上で画像列にフレーム補間を適用するカスタムノード群です。READMEにはGMFSS Fortuna、IFRNet、IFUnet、M2M、RIFE、FILM、Sepconv、AMT、STMFNet、FLAVRなどのVFIノードが列挙されています。READMEの説明によると、VFIノードは入力画像列から中間フレームを生成します。

## 目的・背景

- 動画のフレーム補間をComfyUIのワークフローで行うための拡張です。READMEは、メモリ管理を改善してRAM・VRAM使用量を減らしたこと、およびVFIノードがスケジュール付き補間倍率を受け付けるようになったことを記載しています。これらは作者による説明で、独立した実測結果は確認していません。

## 依存関係

- ComfyUI上で動作するカスタムノードです。通常の導入手順として、Windowsではinstall.bat、LinuxではComfyUI用venvを有効にした上でpython install.pyを実行する方法がREADMEに記載されています。

## 実行条件

- VFIノードはComfyUI-Frame-Interpolation/VFIカテゴリにあり、IMAGE形式のフレーム列を受け取ります。通常は最低2フレーム、STMFNetとFLAVRは最低4フレームが必要です。これら2ノードはREADME記載時点で2倍補間のみ対応します。非NVIDIA環境向けのTaichiバックエンドは実験的対応で、config.yamlのops_backendをcupyからtaichiに変更します。Taichi未対応ノードではNotImplementedErrorが出る場合があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは拡張のinstall.batを実行します。LinuxではComfyUIのvenvを有効にしてpython install.pyを実行します。ComfyUIで画像フレーム列をVFIノードに接続し、ノード出力を後段のワークフローへ接続します。STMFNetまたはFLAVRを使う場合、入力が2〜3フレームなら、READMEは先に別のVFIノード（FILMを推奨）でmultiplier=4として補間し、その後に対象ノードへ渡す手順を示しています。clear_cache_after_n_framesを小さくするとOOMの可能性を下げられますが、処理時間が増えるとREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
