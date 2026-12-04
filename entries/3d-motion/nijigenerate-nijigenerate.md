---
name: "nijigenerate"
genre: "3d-motion"
url: "https://github.com/nijigenerate/nijigenerate"
repo: "nijigenerate/nijigenerate"
license: "BSD-2-Clause"
stars: 345
language: "D"
created: "2024-06-02"
updated: "2026-12-03"
forks: 14
open_issues: 19
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 74
size_kb: 61791
archived: false
flags: ["unverified"]
risk_notes: "公式の安定版ビルドはなく、nightlyバイナリとweekly Flatpakは実験版で、予期しないクラッシュや不具合があり得るとREADMEに記載されています。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120562196950196622"]
fetched_at: "2026-12-03T20:15:19.824622+00:00"
---

# nijigenerate

## 出来ること

- nijilive puppet形式（Inochi2D v0.8由来）のモデルをリギングするオープンソースエディターです。レイヤー化された2Dテクスチャをリアルタイムに変形・変換してアニメーションさせ、ゲームやVTubingなどのリアルタイム用途で使うモデルを作成できます。

## 目的・背景

- 2Dイラストに奥行きがあるように見せるリアルタイム表現を実現するためのモデル編集ツールです。READMEはnijiliveの利用者にnijiexposeも紹介しています。

## 依存関係

- ソースからビルドする場合、READMEはforkされたbindbc-imguiを再帰的にcloneし、バージョンを0.7.0にする必要があると説明しています。依存関係がdubと同期していない場合があり、i18n-d、psd-d、bindbc-imgui、facetrack-d、inmath、nijiliveのforkをローカル登録する方法も案内されています。

## 実行条件

- READMEに記載されたビルド要件は、WindowsではVisual Studio 2022のC++デスクトップ開発環境、CMake 3.16以上、D言語コンパイラー（dmdまたはldc、ldc推奨）。LinuxではC++ツールチェーン、D言語コンパイラー、CMake 3.16以上、SDL2とFreetypeの開発用パッケージが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、先にBUILD.mdのクイックスタートガイドを確認してください。必要な依存関係を用意し、bindbc-imguiを再帰的に取得してバージョン0.7.0に設定した上で、リポジトリ内でdubを実行します。

## 変更履歴

- 2026-12-04: 初回登録
