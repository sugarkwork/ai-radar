---
name: "PositionBasedDynamics"
genre: "other"
url: "https://github.com/InteractiveComputerGraphics/PositionBasedDynamics"
repo: "InteractiveComputerGraphics/PositionBasedDynamics"
license: "MIT"
language: "C++"
created: "2015-05-05"
updated: "2026-12-22"
forks: 402
open_issues: 13
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 9727
archived: false
stars: 2318
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138787311257333868"]
fetched_at: "2027-01-01T00:49:10.511405+00:00"
---

# PositionBasedDynamics

## 出来ること

- 剛体、変形体、流体、弾性ロッドなどを対象に、位置ベースの制約処理による物理シミュレーションを提供する。衝突検出、関節、モーター、OBJ/PLY対応、Pythonバインディングを含む。READMEは位置ベース方式を高速・安定・制御しやすい一方、力ベース方式より一般に精度が低く、視覚的な妥当性を得る方式と説明している。

## 目的・背景

- VR、ゲーム、映画・広告の特殊効果など、対話的環境での物理シミュレーションを主な用途として挙げている。

## 依存関係

- READMEに列挙された依存関係はCMake、Eigen、nlohmann/json、pybind11、GLFW、hapPLY、ImGui（デモのみ）、Discregrid。外部依存は同梱されると記載されている。

## 実行条件

- ビルドにはCMakeと任意のコンパイラを使用する。READMEでテスト済みとされる構成はWindows 10 64-bit/CMake 3.9.5/Visual Studio 2019、Debian 9 64-bit/CMake 3.12.3/GCC 6.3.0。64-bit OSでは64-bitターゲットが必要。Windows/Linux向けPython wheelの案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CMakeでプロジェクトファイルまたはMakefileを生成し、選んだコンパイラでコンパイルする。Pythonから利用する場合、READMEはWindows/Linux向けwheelに対して `pip install pypbd` を案内している。

## 変更履歴

- 2027-01-01: 初回登録
