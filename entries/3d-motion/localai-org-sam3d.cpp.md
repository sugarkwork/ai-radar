---
name: "sam3d.cpp"
genre: "3d-motion"
url: "https://github.com/localai-org/sam3d.cpp"
flags: ["unverified"]
risk_notes: "READMEによると、変換済みモデルのHFダウンロードはまだ公開されていません。実際にモデルを取得して推論を再現できるかは、この資料だけでは確認できません。"
repo: "localai-org/sam3d.cpp"
stars: 54
forks: 5
open_issues: 0
size_kb: 6608
language: "C++"
created: "2026-09-10"
updated: "2026-10-19"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135050163270127814"]
fetched_at: "2026-12-21T19:41:33.551311+00:00"
---

# sam3d.cpp

## 出来ること

- READMEでは、SAM 3D Bodyについて、人物画像とバウンディングボックスからMHRメッシュ、関節、ポーズ、カメラ推定値を出力すると説明されています。Objectsはシーン画像と手描きマスクから頂点カラー付きジオメトリGLBを生成する実験的ランタイムです。任意のGo/WebGLデモには画像アップロード、履歴、静的GLB/OBJ出力、オフライン動画、ウェブカメラ録画、スケルトンアニメーションGLB出力があります。動画はフレームごとに独立して推定し、学習済み時間モデルは使いません。

## 目的・背景

- LocalAIチームによる、MetaのSAM 3D Bodyと実験的なSAM 3D ObjectsをC++23/GGMLへ移植したプロジェクトです。READMEはネイティブ推論がPython、PyTorch、CUDA、llama.cppなしでCPUまたはVulkan上で動作すると説明しています。手の詳細なリファインメントは現状の対応範囲外です。Objectsは生ジオメトリの基準実装があり、メッシュ修復と焼き込みPBRテクスチャは未対応です。

## 依存関係

- LinuxのビルドにはC++23コンパイラ（GCCまたはClang）、CMake 3.24以上、Ninjaが必要です。Vulkan利用時はVulkan SDK（loader、headers、glslc、SPIR-V headers）も必要です。ネイティブビルドとテストでは、GGMLの固定された公開サブモジュールを取得した後に重み、Pythonパッケージ、ネットワーク接続は不要とREADMEにあります。

## 実行条件

- Bodyランタイムには互換性のあるローカルファイル3点（body-dinov3-f32.gguf、body-pose-branch-f32.gguf、mhr-lod1-f32.gguf）が必要です。READMEによると重みはリポジトリに含まれず、変換済みHFダウンロードも未公開です。Vulkanバックエンドは明示的に選択され、要求に失敗してもCPUへ暗黙に切り替わりません。デモのリモートウェブカメラ利用にはHTTPSが必要で、サーバーに認証機能はないため信頼できる環境でのみ公開するようREADMEは案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでソースルートから実行する手順としてREADMEに記載されています。`git submodule update --init --recursive`、`cmake --preset debug`、`cmake --build --preset debug -j2`、`ctest --preset debug`、`cmake --install build/debug --prefix /your/install/prefix`。DebugはASan/UBSanを有効にします。最適化CPU配備には`release`プリセットを使う案内です。推論には別途、互換性のある3つのBodyモデルファイルが必要です。

## 変更履歴

- 2026-12-22: 初回登録
