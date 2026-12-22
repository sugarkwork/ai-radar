---
name: "SwiftShader"
genre: "3d-motion"
url: "https://github.com/google/swiftshader"
repo: "google/swiftshader"
stars: 2586
forks: 348
open_issues: 5
size_kb: 944085
language: "C++"
created: "2016-06-30"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 7
commits_90d: 12
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134835496371073530"]
fetched_at: "2026-12-21T13:13:49.772577+00:00"
---

# SwiftShader

## 出来ること

- READMEによると、CPU上でVulkan 1.3のグラフィックスAPIを実装する。ANGLEと組み合わせたOpenGL ES 3.1の利用方法も案内されている。AIによるシーン生成機能はREADMEに記載されていない。

## 目的・背景

- 高度な3Dグラフィックスのハードウェア依存を減らすことを目的とする。READMEではVulkanのソフトウェア実装として説明されている。

## 依存関係

- CMakeを利用したビルド手順がある。googletestはGitサブモジュールとして収録され、READMEでは `git submodule update --init` で取得・更新すると説明している。第三者のコードには個別のライセンスが適用される。

## 実行条件

- Windows、Linux、macOS向けのライブラリをビルドでき、AndroidとChrome (OS) のビルド環境にも対応するとREADMEに記載されている。WindowsではDLL配置、Linuxでは `LD_LIBRARY_PATH` または `-rpath` による検索先指定が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCMake手順に従い、ソースツリーの `build` ディレクトリで `cmake ..`、`cmake --build . --parallel` を実行する。続いて `./vk-unittests` を実行する。Windowsでは生成された `vk_swiftshader_icd.json` のパスを `VK_ICD_FILENAMES` に設定する方法も記載されている。

## 変更履歴

- 2026-12-22: 初回登録
