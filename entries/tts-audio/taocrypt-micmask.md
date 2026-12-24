---
name: "MicMask"
genre: "tts-audio"
url: "https://github.com/Taocrypt/MicMask"
repo: "Taocrypt/MicMask"
license: "GPL-3.0"
stars: 962
language: "Kotlin"
created: "2026-11-19"
updated: "2026-12-23"
forks: 85
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17107
archived: false
flags: ["unverified"]
risk_notes: "实时注入需要 Shizuku；仅支持 arm64-v8a。延迟和设备表现为 README 所述作者实测，未独立验证；NPU 支持部分仍标为测试中。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Ryrenz/status/2133775520529514526"]
fetched_at: "2026-12-24T12:04:55.104811+00:00"
---

# MicMask

## 出来ること

- READMEによると、Android端末上でRVC音色変換を使ったリアルタイム変声を行い、変換音声をQQ、WeChat、ゲームなどのアプリのマイクへ送る。音色の導入、ピッチや推論設定の調整、ファイル音声の変換、ローカル中国語TTSにも対応すると説明されている。NPU推論は一部機能がテスト中。

## 目的・背景

- READMEは、Rootや仮想マシンを使わず、Shizuku経由でマイクへ音声を注入するAndroid向けローカル変声アプリと説明している。音声は録音中にアップロードされないとの記載がある。

## 依存関係

- リアルタイム注入にはShizukuが必要。音声変換はRVCとONNX Runtimeを利用するとREADMEに記載。NPU利用時は初回に同意した場合、対応する実行ライブラリを公式Maven源から取得する。

## 実行条件

- Android 8.0以上、arm64-v8a。Shizuku注入モードはAndroid 10以上。ソースからビルドする場合はJDK 17とAndroid SDK（compileSdk 37）が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) APKをインストールして説明に同意し、マイク権限を許可。2) Shizukuを起動し、MicMaskの「設定 → 运行模式」でShizukuモードを選んで許可。3) モデル仓库から音色を取得するか、RVCの`.pth`と`.index`をインポート。4) 音色を選び「开始」を押す。5) QQ、WeChatまたはゲームで通常どおり音声を使う。

## 変更履歴

- 2026-12-24: 初回登録
