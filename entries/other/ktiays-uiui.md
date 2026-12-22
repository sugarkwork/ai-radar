---
name: "UiUi"
genre: "other"
url: "https://github.com/ktiays/UiUi"
repo: "ktiays/UiUi"
license: "MIT"
stars: 260
language: "C++"
created: "2026-12-21"
updated: "2026-12-22"
forks: 13
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1494
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135223375840809315"]
fetched_at: "2026-12-22T08:43:15.549750+00:00"
---

# UiUi

## 出来ること

- 公式READMEによると、UiUiはUIKit風のプログラミングモデルを持つC++20 UIフレームワークで、iOS、macOS、Android、Webを対象とする。ViewControllerやNavigationController、CollectionViewなどのUI階層・ナビゲーション、標準的なコントロール、ジェスチャー仲裁、スプリングアニメーション、ラバーバンドスクロール、ぼかし・vibrancy・glass効果を持つVisualEffectViewなどを提供すると説明されている。KitGalleryは同じC++ UIを各プラットフォームで動かすデモとして記載されている。

## 目的・背景

- UIKitのアーキテクチャ、操作感、視覚表現を複数プラットフォームへ持ち込むことを目指す。READMEではIPRのレイヤーツリーGPUレンダラーと直接連携し、中間レンダリング抽象化を挟まない構成としている。

## 依存関係

- 公式READMEでは描画にIPRを使用し、初回CMake configure時にIPRをExternal/IPRへ自動取得すると説明している。

## 実行条件

- C++20プロジェクト。READMEにはCMakeによる構成・ビルド手順が掲載されている。プラットフォーム別の追加条件はKitGallery各プラットフォームのREADMEを参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順：`git clone https://github.com/ktiays/UiUi.git`、`cd UiUi`、`cmake -S . -B .build/debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=OFF -DUIUI_BUILD_APPKIT=OFF`、`cmake --build .build/debug`。初回configure時にIPRを自動取得する。

## 変更履歴

- 2026-12-22: 初回登録
