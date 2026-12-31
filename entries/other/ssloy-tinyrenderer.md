---
name: "tinyrenderer"
genre: "other"
url: "https://github.com/ssloy/tinyrenderer"
repo: "ssloy/tinyrenderer"
license: "unknown"
stars: 24712
language: "C++"
created: "2015-01-17"
updated: "2026-07-29"
forks: 2324
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 64049
archived: false
flags: ["unverified"]
risk_notes: "READMEは作者の授業で学生がレンダラーを作る目安を通常10〜20時間としているが、独立検証された所要時間ではない。READMEはソースコードを直接使うより自分で実装することを勧めている。ライセンスは提供資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138492845472260532"]
fetched_at: "2026-12-31T08:54:48.327614+00:00"
---

# tinyrenderer

## 出来ること

- C++でCPU上のソフトウェアレンダラーを段階的に実装する学習資料。三角形メッシュとテクスチャを入力し、画像を出力する。講義項目として線描画、三角形ラスタライズ、バリセントリック座標、隠面除去、カメラ、シェーディング、テクスチャ、接線空間法線マッピング、シャドウマッピング、間接照明、トゥーンシェーディングを挙げる。

## 目的・背景

- OpenGL、Vulkan、Metal、DirectXなどのグラフィックスAPIの仕組みを理解するため、簡略化したクローンを一から作る講義シリーズ。作者は、描画APIの学習初期につまずく学生を支援する目的を説明している。

## 依存関係

- READMEはサードパーティライブラリを使わない方針と、画像操作の基礎としてTGA処理用クラスを提供することを説明している。

## 実行条件

- README掲載例はCMakeで構成・ビルドし、OBJファイル2件を引数に実行する。出力は`framebuffer.tga`。READMEにはOSやCMake/C++のバージョン要件の記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README掲載例: `git clone https://github.com/ssloy/tinyrenderer.git && cd tinyrenderer && cmake -Bbuild && cmake --build build -j && build/tinyrenderer obj/diablo3_pose/diablo3_pose.obj obj/floor.obj`。レンダリング画像は`framebuffer.tga`に保存される。

## 変更履歴

- 2026-12-31: 初回登録
