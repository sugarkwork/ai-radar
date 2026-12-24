---
name: "Blender-Blood"
genre: "other"
url: "https://github.com/codejunkie99/blender-blood"
repo: "codejunkie99/blender-blood"
license: "unknown"
stars: 4
language: "Objective-C"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 28764
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEは非常に広範な機能と性能を主張しているが、この候補で確認できた一次資料はREADMEのみで、独立した裏付けはない。主張は作者の記述として扱う。 README記載の機能、fixture検証、ベンチマーク値は作者の報告で、独立した動作確認は未確認。ライセンスはGitHub APIでunknown、READMEにも記載がないため利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Av1dlive/status/2136131022978949565"]
fetched_at: "2026-12-24T21:52:42.030598+00:00"
---

# Blender-Blood

## 出来ること

- READMEによると、モデリング、スカルプト、シェーダー／Geometry Nodes、アーマチュアとIK、物理、Grease Pencil、Pythonスクリプト、VSE、各種形式の読み書き、レンダリング機能を備えるとされる。READMEには2.83〜5.0.3の.blend対応と、5件の.blend fixtureの内容一覧も掲載されている。これらは作者の説明であり、独立検証済みではない。

## 目的・背景

- READMEは、Bloodで実装した軽量な3D作成スイートとして説明し、Apple Silicon向けMetal GPU経路とVulkan SPIR-V compute backendを挙げている。

## 依存関係

- README記載のビルド依存はBlood v0.0.22以上。macOS arm64（Apple Silicon）が必要とされる。Vulkan backendは実行時にlibvulkanを動的ロードし、Vulkan ICDが存在する場合に利用できるとの説明がある。

## 実行条件

- READMEによると、ビルドはmacOS arm64（Apple Silicon）上で行う。Metal GPU機能とAVFoundationによるMP4 muxingは同環境で利用できるとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`blood check`、`blood test`、`blood build blender_blood.main -o ./blender-blood`。対話UIは`./blender-blood gui --open parity`で起動する。

## 変更履歴

- 2026-12-24: 初回登録
