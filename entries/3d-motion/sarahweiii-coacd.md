---
name: "CoACD"
genre: "3d-motion"
url: "https://github.com/SarahWeiii/CoACD"
repo: "SarahWeiii/CoACD"
license: "MIT"
stars: 1251
language: "C++"
created: "2022-05-03"
updated: "2026-12-03"
forks: 162
open_issues: 40
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 20095
archived: false
flags: ["unverified"]
risk_notes: "投稿は衝突体の数による物理計算コストや、すべての貫通問題を解決するものではないと述べているが、この注意点は添付READMEでは確認できない。投稿者による未実測の説明として扱う。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Maxdkhye/status/2138893280817672453"]
fetched_at: "2027-01-02T03:31:22.160737+00:00"
---

# CoACD

## 出来ること

- 3Dメッシュを複数の凸形状へ近似分解するツール。READMEは、凸形状向けの衝突判定などに利用でき、入力形状の衝突条件を少ない構成要素で保ちやすい手法だと説明している。PythonパッケージとUnityパッケージを提供。

## 目的・背景

- 凹形状を凸形状向けの幾何処理で扱えるようにし、後続アプリケーションでの物体の相互作用に利用する。READMEは、分解の品質と構成要素数のバランスを意図した手法として紹介している。

## 依存関係

- Python利用例は `coacd` と `trimesh` を使用する。ソースからのビルドにはGit、CMake 3.24以上が必要。README記載の推奨コンパイラはLinuxのg++ 9以上12未満、macOS 10.14以降のclang、WindowsのMSVC 2019/2022。

## 実行条件

- READMEはPython/C++版についてLinux x86_64、Windows amd64、macOS x86_64およびApple Siliconの対応を記載。UnityパッケージはUnity 2020.1以降に対応。Python利用時の入力メッシュは三角形メッシュである必要があり、Blenderでは非三角形面を三角形化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python: `pip install coacd` 後、`trimesh.load(input_file, force="mesh")` で読み込んだ頂点と面を `coacd.Mesh` に渡し、`coacd.run_coacd(mesh)` を実行する。Unity: Package Managerの「Add package from git URL」に `https://github.com/SarahWeiii/CoACD.git?path=/Packages/info.flandre.coacd#unity` を指定して追加し、オブジェクトにCoACDコンポーネントを付けて「Generate Collision Meshes」を実行する。

## 変更履歴

- 2027-01-02: 初回登録
