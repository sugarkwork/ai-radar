---
name: "Magpie Experimental"
genre: "other"
url: "https://github.com/SAOG0721/Magpie"
repo: "SAOG0721/Magpie"
license: "GPL-3.0"
stars: 3796
language: "HLSL"
created: "2026-07-14"
updated: "2026-12-04"
forks: 160
open_issues: 5
commits_30d: 81
commit_cadence: "daily"
commits_90d: 100
size_kb: 48634
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・互換性の説明は作者による記載で、独立した実機検証は未実施。利用可能な機能はGPU構成、ドライバー、同梱ランタイム、エフェクトの組み合わせに依存する。投稿にある「3.6K Stars」は取得済みメタデータの3,796 Starsと整合する。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2131001716061663640"]
fetched_at: "2026-12-28T01:31:28.362627+00:00"
---

# Magpie Experimental

## 出来ること

- READMEでは、ウィンドウまたはディスプレイをキャプチャし、Lanczos・FSR・CAS等の空間アップスケーリング、OKLab色調整、DLSS SR・FSR 2/3/4・XeSS SR、DLSSNR、RTX Video、DLSSFG・XeSSFG・FSR3FG・NVIDIA VFGによるフレーム生成を利用できると説明されている。処理対象としてゲーム、動画プレイヤー、デスクトップ画面が挙げられている。元アプリ側のネイティブ統合を必要としないという説明もREADMEの記載。利用可能な機能はGPU構成、ドライバー、同梱ランタイム、エフェクトの組み合わせに依存する。

## 目的・背景

- Blinue/Magpieを基にしたWindows向けの非公式fork。READMEは、ウィンドウ・ディスプレイキャプチャとエフェクト処理を基盤に、実験的な画質強化、色調整、フレーム生成、フレームペーシング制御を追加したと説明している。

## 依存関係

- READMEでは、Windowsのウィンドウ／画面キャプチャにWGC・DWM・DDAを挙げている。DLSSNRにはRTX 20～50シリーズ向け互換ランタイム310.9.16を同梱すると記載。個別バックエンドの要件はGPUアーキテクチャ等に依存し、機能ごとの詳細はREADMEが案内するBuilt-in Effects Guideとリリースノートを参照する構成。

## 実行条件

- README記載の要件はWindows x64とDirectX 11対応GPU。機能ごとにGPU、ドライバー、Windows HDR対応などの条件が異なる。TrueHDRはWindows HDRが必要、DLSS系はNVIDIA RTXが必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから実行用の`Magpie-Experimental-x64.zip`を取得し、新しいフォルダーに展開する。実行中のMagpieを終了してから展開し、`Magpie.exe`を起動。HomeのCapture Source picker、`Alt+Shift+X`のSelect control or region、またはスケーリングショートカットから対象を選んで処理を開始する。READMEはGitHub自動生成のSource codeアーカイブはそのまま実行できないと案内している。

## 変更履歴

- 2026-12-28: 初回登録
