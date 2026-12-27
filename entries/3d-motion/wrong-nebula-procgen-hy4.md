---
name: "procgen-hy4"
genre: "3d-motion"
url: "https://github.com/wrong-nebula/procgen-hy4"
repo: "wrong-nebula/procgen-hy4"
license: "MIT"
stars: 65
language: "Python"
created: "2026-11-23"
updated: "2026-11-23"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 6896
archived: false
flags: ["unverified"]
risk_notes: "README記載のHy4 Flashによる比較・費用・判定結果は配布者の報告で、独立実測ではない。掲載された4例はいずれも、後から追加された厳しいkit_harnessのintersections gateを通過していない。実機での動作は未検証。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TencentAI_News/status/2124812096340975902"]
fetched_at: "2026-12-27T10:48:08.166765+00:00"
---

# procgen-hy4

## 出来ること

- Pythonのkit builderからパラメトリックな3Dキット形状を作成し、C++20コアの`pgm`で形状チェック、制御値の範囲検査、パーツ接触監査、レンダリングを行う。READMEには、lathe、curve+tube、loft、sweep、ブーリアン、ベベル、Chaikin subdivisionなどのプリミティブや処理が記載されている。

## 目的・背景

- 小さな言語モデルが短いPython builderを書き、形状生成・検査を反復できるようにするツール群。READMEはHy4 Flashの作例と他モデルとのブラインド比較、費用を報告しているが、これらは配布者による記載。

## 依存関係

- README記載: Python 3.10+、numpy、pillow。C++コアのビルドにはCMake 3.24+とC++20コンパイラ（Linuxではgcc 12+、macOSではclang）。MuJoCo検査にはuvが必要で、実行ごとにmujocoとcoacdを導入する。DepthPro2-S/DINOv2ツールにはtorchが必要。

## 実行条件

- READMEのQuick startでは、リポジトリルートからCMakeのrelease presetでC++コアをビルドする。生成済みJSONのレンダリング例は`pgm render`で実行し、自作キットはPython starter builderを実行後、`verify_round.py`で検証・レンダリングする。Evolution loopにはOpenRouterキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れ: `git clone https://github.com/wrong-nebula/procgen-hy4.git`で取得し、リポジトリルートで`(cd procgen && cmake --preset release && cmake --build --preset release -j 8)`を実行。生成済み例は`procgen/build-release/pgm render examples/hy4/out/turntable/turntable.json --out /tmp/turntable.png --view iso`でレンダリングできる。自作例は`python3 examples/starter/bollard.py`を実行し、README記載の`verify_round.py`コマンドで検査する。

## 変更履歴

- 2026-12-27: 初回登録
