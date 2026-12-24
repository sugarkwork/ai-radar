---
name: "raylib"
genre: "other"
url: "https://github.com/raysan5/raylib"
repo: "raysan5/raylib"
license: "Zlib"
stars: 36094
language: "C"
created: "2013-10-24"
updated: "2026-12-23"
forks: 3452
open_issues: 12
commits_30d: 85
commit_cadence: "daily"
commits_90d: 100
size_kb: 422683
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135683584438731175"]
fetched_at: "2026-12-24T05:09:53.446501+00:00"
---

# raylib

## 出来ること

- Cでゲームやインタラクティブなグラフィックスを作るためのライブラリ。READMEはWindows、Linux、macOS、Raspberry Pi、Android、HTML5などの対応を掲げ、2D/3D描画、PBRマテリアル、IQM・M3D・glTFのスケルトンアニメーション、シェーダー、音声再生などを機能として挙げている。

## 目的・背景

- READMEによると、raylibはゲームプログラミングをシンプルに楽しむためのライブラリで、プロトタイプ、ツール、グラフィカルアプリケーション、組み込みシステム、教育に適するよう設計されている。GUIのビジュアル補助ではなく、コードを書く方式。

## 依存関係

- READMEは外部依存なしと記載し、必要なライブラリはraylibに含まれるとしている。

## 実行条件

- C99で書かれている。READMEにはWindows、Linux、macOS、Raspberry Pi、Android、HTML5などのプラットフォーム対応と、OpenGL 1.1/2.1/3.3/4.3、OpenGL ES 2.0/3.0、OpenGL不要のソフトウェアレンダラーが記載されている。具体的なビルド手順は対象プラットフォーム別のWikiへ案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の基本例では、`raylib.h`をインクルードし、`InitWindow`でウィンドウを作成、`WindowShouldClose`のループ内で`BeginDrawing`、`ClearBackground`、`DrawText`、`EndDrawing`を呼び、終了時に`CloseWindow`を呼ぶ。ビルド方法はプラットフォーム別Wikiまたは配布バイナリを参照。

## 変更履歴

- 2026-12-24: 初回登録
