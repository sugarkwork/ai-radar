---
name: "threepp"
genre: "3d-motion"
url: "https://github.com/markaren/threepp"
flags: ["unverified"]
risk_notes: "READMEでは研究・試作・教育向けとされ、API変更の可能性がある。Vulkanの機能はGPUのレイトレーシング対応に依存し、非対応時は一部機能が使えない。元投稿のArduPilot無改変・ロックステップ飛行は添付READMEで確認できない。"
repo: "markaren/threepp"
stars: 1304
forks: 170
open_issues: 0
size_kb: 348254
language: "C++"
created: "2021-06-15"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123627396062724537"]
fetched_at: "2026-12-25T08:24:50.058581+00:00"
---

# threepp

## 出来ること

- three.js r129を基準としたC++20の3D APIを提供する。OpenGLとVulkanでシーングラフを共有し、glTF/GLB、OBJ、STL、URDF/xacroなどを読み込める。PhysXによる剛体・関節・ケーブル等のシミュレーション、lidar・カメラ・IMU等のセンサー、画素単位の教師ラベルを扱う。エディターには取り消し・やり直し、物理演算付きPlayモード、Python行動スクリプトがある。READMEによればヘッドレス実行にも対応する。

## 目的・背景

- 作者は研究・プロトタイピング・教育を主用途としている。three.jsに近いAPIでシーンを構築し、描画、ロボット物理、合成データ生成を組み合わせる設計。制作に使う場合はAPI変更に備えてタグまたはコミットを固定することを作者が推奨している。

## 依存関係

- READMEでは物理演算にPhysX、音声にminiaudio、GUI連携にDear ImGuiを挙げる。NVIDIA WarpはPythonから軟弱地盤や粒状体を扱う機能に使用される。各依存関係の固定バージョンや導入コマンドは添付範囲では確認できない。

## 実行条件

- C++20。作者はWindows、Linux、macOS、MinGW、Emscriptenでのビルドを記載。Vulkanのレイトレーシング機能には対応GPU拡張が必要。エディターはOpenGLでテストされ、Windows向けにはpip install threepp-editorの記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのC++例に従い、threepp/threepp.hppをインクルードする。CanvasとGLRenderer、Scene、PerspectiveCameraを作成し、カメラをz=5に置く。BoxGeometryとMeshPhongMaterialからMeshを作ってシーンへ追加する。canvas.animate内で回転を更新し、renderer.renderで描画する。ビルド設定の詳細は添付READMEの範囲では確認できない。

## 変更履歴

- 2026-12-25: 初回登録
