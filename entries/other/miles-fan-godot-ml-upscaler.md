---
name: "Godot ML Upscaler"
genre: "other"
url: "https://github.com/MILES-FAN/godot-ml-upscaler"
repo: "MILES-FAN/godot-ml-upscaler"
license: "MIT"
stars: 8
language: "C++"
created: "2026-12-25"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 26
commit_cadence: "daily"
commits_90d: 26
size_kb: 7929
archived: false
flags: ["unverified"]
risk_notes: "README記載の画質・速度比較は作者によるデモシーンでの測定値で、独立した実測ではありません。FSR 4は対応カードで未テストと明記されています。Linux/macOSのテスト量はWindowsより少ないとされています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137413235326464206"]
fetched_at: "2026-12-28T10:57:38.527808+00:00"
---

# Godot ML Upscaler

## 出来ること

- GodotのForward+レンダラーにXeSS、FSR 3.1、FSR 4、DLSS、MetalFX Temporalを追加するアップスケーリングアドオンです。利用可能な方式はOS・GPU・ドライバー等に依存し、利用できない方式は代替バックエンドまたはGodot標準のFSR 2に切り替わります。デモオーバーレイでは方式や解像度などを切り替え、アップスケーリングのGPUレイテンシーを表示できます。

## 目的・背景

- Godotで複数の時間方向アップスケーラーを同じプロジェクトとスクリプトから利用し、デモシーンで比較できるようにするアドオンです。画質・速度に関するREADMEの評価値は作者がデモシーンで示したものです。

## 依存関係

- Godot 4.7以降とForward+が必要です。XeSS on VulkanにはVK_EXT_mutable_descriptor_type対応ドライバー、FSR 4にはAMDが対応カードとしているGPU、DLSSにはNVIDIA RTXと別途入手するnvngx_dlss.dllが必要です。FSR 3.1のシェーダー経路には画像上の32-bit atomic operations対応デバイスが必要で、非対応時はFSR 2になります。

## 実行条件

- Windows x86_64ではVulkanまたはDirect3D 12でバックエンドを利用できます。LinuxではFSR 3.1、macOSではFSR 3.1またはMetalFX Temporalが利用可能とREADMEに記載されています。VR、直交カメラ、画面中心から外れたカメラは非対応です。macOSではFSR 3.1が毎フレームのレンダーバッファ再構築を要し、追加GPU時間がかかるとされています。

対応言語: READMEはEnglish、简体中文、日本語。ソフトウェアの自然言語入出力機能についてはREADMEに記載なし。（出典: https://github.com/MILES-FAN/godot-ml-upscaler）
日本語対応: 日本語READMEが用意されています。アップスケーリング機能に自然言語の入出力はありません。（出典: https://github.com/MILES-FAN/godot-ml-upscaler）

## 最短手順

- READMEのSetupに従い、`addons/ml_upscaler`をGodotプロジェクトへコピーしてエディターで一度開きます。スクリプトで`MLUpscaler.new()`を作成し、Viewportの`scaling_3d_mode`を`Viewport.SCALING_3D_MODE_FSR2`、`scaling_3d_scale`を設定してから`upscaler.backend`を選び、`upscaler.attach(viewport)`を呼びます。必要に応じてCompositorのeffectsへ`upscaler.transparency_mask`、続けて`upscaler`を設定し、Camera3DへCompositorを割り当てます。詳細なコード例は公式READMEを参照してください。

## 変更履歴

- 2026-12-28: 初回登録
