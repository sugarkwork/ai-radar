---
name: "Intel Embree"
genre: "3d-motion"
url: "https://github.com/RenderKit/embree"
repo: "RenderKit/embree"
license: "Apache-2.0"
stars: 2804
language: "C++"
created: "2012-11-30"
updated: "2026-12-23"
forks: 446
open_issues: 89
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 25
size_kb: 281093
archived: false
flags: ["unverified"]
risk_notes: "Blenderへの直接統合や、Blenderで照明・影・表面の細部が改善することはREADMEで確認できない。README記載の対象はレンダリングアプリケーション開発者向けであり、個別環境での実用性・性能は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2137958826775044593"]
fetched_at: "2026-12-31T11:32:28.395382+00:00"
---

# Intel Embree

## 出来ること

- Intel Embreeは、レンダリングアプリケーションに組み込むレイトレーシングライブラリ。三角形、Catmull-Clark細分割曲面、複数形式のカーブ、点状プリミティブ、ユーザー定義ジオメトリ、マルチレベルインスタンス、モーションブラー、レイマスキングなどをサポートする。CPU向けにSSE/AVX系命令を使うカーネルを備え、Intel GPU向けにはSYCLをサポート。Blenderへの直接統合はREADMEに記載されていない。

## 目的・背景

- フォトリアルなレンダリングアプリケーションの性能向上を目指し、非コヒーレントなレイ処理、高品質な加速構造構築、各種プリミティブ、正確な交差判定、低メモリ使用量に重点を置くとREADMEは説明している。

## 依存関係

- アプリケーションへの組み込みはCMakeのFIND_PACKAGE(embree 4 REQUIRED)を使う方法がREADMEに示されている。SYCLアプリケーションのGPU利用にはIntel oneAPI DPC++ Compilerが必要。環境によってはTBBの場所をTBB_DIRで指定する。

## 実行条件

- README記載の対応はWindows、Linux、macOS。x86 CPUに加え、ARM CPUはLinux/macOSで対応し、Windows ARMは実験的。最低条件はSSE2対応x86 CPUまたはApple M1 CPU。GPU利用は対応するIntel Xe HPG/Xe HPC GPUとIntel oneAPI DPC++ Compilerが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは配布ZIPを展開し、アプリケーションがEmbreeを見つけられるようlibフォルダーをPATHに追加する。Linuxではtar.gzを展開して、bashならembree-vars.shをsourceする。アプリケーションのCMakeLists.txtでFIND_PACKAGE(embree 4 REQUIRED)を使い、embree_DIRにembree_config.cmakeを含むフォルダーを指定して、embreeターゲットをリンクする。

## 変更履歴

- 2026-12-31: 初回登録
