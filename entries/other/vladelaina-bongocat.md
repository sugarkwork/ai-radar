---
name: "BongoCat"
genre: "other"
url: "https://github.com/vladelaina/BongoCat"
repo: "vladelaina/BongoCat"
license: "AGPL-3.0"
stars: 4328
language: "C"
created: "2026-08-22"
updated: "2026-11-21"
forks: 124
open_issues: 66
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 6927
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるゲームパッド連動とWindows・macOS・Linuxでの機能対応は、確認できたREADMEの記載だけでは範囲や条件を確かめられない。READMEにはキーボード・ポインター入力の説明と各OS向けビルド手順があるが、各OSでの機能対応を同じものとして断定しない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2134289649174753458"]
fetched_at: "2026-12-21T19:15:27.539532+00:00"
---

# BongoCat

## 出来ること

- READMEは、キーボード・ポインター入力を受け取り、モデルのパラメーターやUI状態を更新してOpenGLで描画する構成を説明している。READMEには無料モデル配布ページへの案内もある。ゲームパッド連動の機能とOSごとの対応範囲は、確認できた記載からは判断できない。

## 目的・背景

- READMEは、デスクトップ向けのBongoCatアプリとネイティブ実行環境について説明している。入力状態をプラットフォーム側のリスナーからメインスレッドへ渡し、モデル更新・描画・表示へつなぐ構成が示されている。

## 依存関係

- ビルドにはC11およびC++17コンパイラー、CMake 3.24以上、デスクトップOpenGL開発ファイルが必要。既定ではSDL3、yyjson、stb、miniaudio、Nuklearを構成時に取得するため、初回の構成にはネットワーク接続が必要。Live2D描画を含むビルドには互換性のあるCubism SDK for Nativeも必要で、未指定時は診断用バックエンドになるとREADMEに記載されている。

## 実行条件

- README記載のビルド前提は、WindowsがVisual Studio 2022のDesktop C++ workloadとCMake、macOSがXcode Command Line Tools・CMake・Ninja、Debian/Ubuntu LinuxがGCCまたはClang・Ninja・OpenGL/X11開発ヘッダー。これらはビルド条件の記述であり、投稿にある全機能のOS別対応を確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトルートで実行する。Linux/macOSでは `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBONGO_CAT_FETCH_DEPS=ON` の後に `cmake --build build --parallel`。WindowsではVisual Studio 2022の開発者シェルから `cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DBONGO_CAT_FETCH_DEPS=ON` の後に `cmake --build build --config Release --parallel`。README記載の手順で、こちらでは実行検証していない。

## 変更履歴

- 2026-12-22: 初回登録
