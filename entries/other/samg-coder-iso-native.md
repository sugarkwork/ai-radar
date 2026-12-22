---
name: "iso-native"
genre: "other"
url: "https://github.com/SamG-Coder/iso-native"
flags: ["unverified"]
risk_notes: "README記載のGeForce RTX 5080での性能値（1920×1080時のフレーム時間1.2 msなど）は作者の報告で、独立した実測・再現性は未確認。"
repo: "SamG-Coder/iso-native"
stars: 94
forks: 11
open_issues: 0
size_kb: 6308
language: "C++"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 43
commits_90d: 43
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134332946588860675"]
fetched_at: "2026-12-21T17:48:13.262728+00:00"
---

# iso-native

## 出来ること

- C++23とVulkan 1.4を使うネイティブのアイソメトリック世界描画エンジン。READMEによると、植物・岩・土壌はレシピから生成し、配置は数式で決める。Cヘッダー経由でエンジンとワールドを作成し、地形チャンクを表示してフレームを要求できる。作者はRTX 5080での性能値も報告しているが、独立検証はされていない。

## 目的・背景

- READMEでは、ゲーム「iso-rpg-engine」のネイティブ版に使われるエンジンとして説明されている。

## 依存関係

- Windows、CMake、C++23コンパイラ（例としてVisual Studio 2026）、Vulkan SDK（ヘッダーとslangc）が必要。treegenサブモジュールが空の場合は初期化する。

## 実行条件

- README記載のビルド手順はWindows向け。READMEは実行環境としてVulkan 1.4を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone --recurse-submodules https://github.com/SamG-Coder/iso-native.git`、`cd iso-native`、`cmake -S . -B build`、`cmake --build build --config Release`、`build/bin/Release/explorer 0,0`。`vendor/treegen`が空の場合は`git submodule update --init`を実行する。

## 変更履歴

- 2026-12-22: 初回登録
