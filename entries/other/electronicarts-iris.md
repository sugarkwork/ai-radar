---
name: "IRIS"
genre: "other"
url: "https://github.com/electronicarts/IRIS"
repo: "electronicarts/IRIS"
license: "BSD-3-Clause"
stars: 251
language: "C++"
created: "2023-11-16"
updated: "2026-12-02"
forks: 18
open_issues: 8
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 138112
archived: false
flags: ["unverified"]
risk_notes: "READMEはIRISの結果が動画の光過敏性適合を保証しないと明記している。設定値の変更は検出結果に影響する可能性がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2137011743260053815"]
fetched_at: "2026-12-27T11:12:16.955551+00:00"
---

# IRIS

## 出来ること

- 動画を解析し、光過敏性てんかんのリスクとなり得る輝度フラッシュ、赤色飽和フラッシュ、明瞭なコントラストと規則性を持つ空間パターンを検出する。結果はCSVに出力でき、サンプルアプリでは`-j`オプションでJSON出力も指定できる。README記載の基準では、輝度・赤色の毎秒3回超のフラッシュを失敗、連続5秒の各秒で毎秒2〜3回のフラッシュを拡張失敗、0.5秒以上続く有害パターンをパターン失敗とする。

## 目的・背景

- EAが作成した動画の光過敏性リスク確認用ライブラリ。READMEは、法令・規制その他の要件への適合を保証、認証、検証する目的ではないと説明している。

## 依存関係

- 既定のビルド構成ではCMake、Ninja、vcpkgを使用し、依存関係は`vcpkg.json`に記載される。vcpkgに依存関係を自動ビルドさせるには`VCPKG_ROOT`環境変数または`CMakePresets.json`でvcpkgのルートを指定する。

## 実行条件

- READMEはクロスプラットフォームライブラリと説明している。サンプルアプリはコンソールアプリで、`TestVideos`内の動画を解析して`Results`へ結果を生成する。CMake presetを使うビルド例は`windows-release`。READMEには具体的なOS対応一覧や最低要件の記載はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows preset例：`cmake --preset windows-release`、続けて`cmake --build --preset windows-release`。サンプルアプリでは動画を`TestVideos`に置いて実行する。必要に応じて`-j`（JSON出力）、`-v`（動画パス指定）、`-p`（パターン検出の有効・無効）、`-l`（輝度計算方式。`CD`または`RELATIVE`、既定は`RELATIVE`）を指定する。

## 変更履歴

- 2026-12-27: 初回登録
