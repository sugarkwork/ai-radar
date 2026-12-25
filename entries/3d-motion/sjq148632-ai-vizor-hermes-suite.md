---
name: "VIZOR Hermes Suite"
genre: "3d-motion"
url: "https://github.com/sjq148632-ai/vizor-hermes-suite"
repo: "sjq148632-ai/vizor-hermes-suite"
license: "MIT"
stars: 39
language: "HTML"
created: "2026-12-11"
updated: "2026-12-12"
forks: 7
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 21549
archived: false
flags: ["unverified"]
risk_notes: "README記載の対応OS、Hermes Desktop版、音声遅延などは作者の説明。実機での動作・性能は未確認。音声機能にはSenseVoiceモデルとMiniMax API Keyの設定が必要とREADMEに記載されている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133411925295784044"]
fetched_at: "2026-12-25T09:52:46.835232+00:00"
---

# VIZOR Hermes Suite

## 出来ること

- Hermes Desktop向けのテーマとプラグイン群。READMEでは、WebGL2の3D Möbiusガラスコアを備えるテーマ、起動アニメーション、SenseVoiceを使うローカルSTTとMiniMax Speechを使うTTSの音声プラグイン、動画用オーバーレイ素材と書き出しツールを案内している。

## 目的・背景

- Hermes Desktopをテーマ、起動演出、音声機能、動画用オーバーレイで拡張する構成としてREADMEに説明されている。

## 依存関係

- 音声機能の手順ではSenseVoice int8認識モデルとMiniMax API Keyを設定する。音声バックエンドには独立したPython仮想環境と依存パッケージを用意するよう記載。

## 実行条件

- READMEはWindows、macOS、Linuxを対象として掲げ、Hermes Desktop 1.0.2以降への対応を主張している。テーマ・プラグイン導入後はHermes Desktopの再起動が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsは「一键安装.bat」またはPowerShellでinstall.ps1を実行。macOS/Linuxはinstall.shを実行する。音声機能を使う場合はSenseVoiceモデルを設定し、MiniMax API Keyを環境変数またはHermesの.envに設定したうえで、README掲載の音声設定をconfig.yamlへ統合し、Hermes Gatewayを再起動する。

## 変更履歴

- 2026-12-25: 初回登録
