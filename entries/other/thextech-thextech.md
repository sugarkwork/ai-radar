---
name: "TheXTech"
genre: "other"
url: "https://github.com/TheXTech/TheXTech"
repo: "TheXTech/TheXTech"
license: "GPL-3.0"
stars: 436
language: "C++"
created: "2020-02-12"
updated: "2026-12-16"
forks: 52
open_issues: 338
commits_30d: 39
commit_cadence: "daily"
commits_90d: 100
size_kb: 32312
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/dextune/status/2121921159511884259"]
fetched_at: "2026-12-18T18:19:39.765249+00:00"
---

# TheXTech

## 出来ること

- SMBX 1.3エンジンのC++による継続・移植版として、旧コンテンツを現代のプラットフォームで動かすことを目的にしたクロスプラットフォームのゲームエンジン。READMEは、旧エンジンの互換性を保ち、必要な場合に旧来のバグを再有効化できる互換性フレームワークを説明している。作者の説明では、Moondust Editorとの統合やモバイル向け内蔵エディターがある。

## 目的・背景

- 作者は、旧SMBXコンテンツを元の感覚に近い形で遊べる現代的な代替エンジンを提供し、Wineなしで非Windows環境でも動作させることなどを目的として挙げている。旧エンジンの互換性維持と、Moondust Engineの研究モデルとしても位置づけている。

## 依存関係

- ソースからビルドする場合、CMake 3.5以降、互換性のあるC/C++コンパイラツールチェーン、Gitが必要。Ninjaは任意。SDL2、libFreeImageLite、MixerX、AudioCodecsはシステムに導入するとビルドを速められる任意の依存関係で、READMEによればプロジェクト内でビルドする方法もある。

## 実行条件

- 対応プラットフォームごとのビルド手順は公式Wikiの「Building the game」に案内されている。READMEにはGCC、Clang、MinGW-w64、MSVC 2015/2017/2019/2022がコンパイラ候補として記載されている。利用手順は「Running and playing the game」、レベル・エピソード作成はMoondust DevkitとTheXTech SDK設定パッケージを使う公式ガイドに案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用者向けの実行・プレイ手順はREADMEが案内する公式ガイドを参照。レベルやエピソードを作成する場合は、READMEが推奨するMoondust DevkitとTheXTech SDK設定パッケージを使い、公式の作成ガイドを参照する。ソースビルドでは、対応コンパイラ、CMake 3.5以降、Gitを用意し、プラットフォーム別の公式ビルドガイドに従う。

## 変更履歴

- 2026-12-18: 初回登録
