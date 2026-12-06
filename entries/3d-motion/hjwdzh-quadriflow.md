---
name: "QuadriFlow"
genre: "3d-motion"
url: "https://github.com/hjwdzh/QuadriFlow"
repo: "hjwdzh/QuadriFlow"
license: "unknown"
stars: 900
forks: 108
open_issues: 21
size_kb: 16838
language: "C++"
created: "2017-12-17"
updated: "2019-12-07"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2129146258573140098"]
fetched_at: "2026-12-06T06:45:45.548334+00:00"
---

# QuadriFlow

## 出来ること

- 三角形メッシュを四角形メッシュへ変換するソフトウェア。出力する面数は指定した解像度に応じて線形に増えるとREADMEに記載されている。鋭いエッジの保持やSATによる反転除去などのオプションも説明されている。

## 目的・背景

- QuadriFlowの研究論文に付属するソースコード。READMEは、三角形メッシュから四角形メッシュを生成する用途を説明している。AI生成モデルやゲームキャラクター制作への特化は確認できない。

## 依存関係

- README記載の外部依存はBoostとEigen。OpenMPとTBBはCMakeで任意。Gurobiはベンチマーク用途。SAT反転除去を使う場合はUnix系環境でminisatとtimeoutが必要。

## 実行条件

- READMEはLinux、Mac、Windows向けのCMakeビルドに対応すると記載。SAT反転除去の手順はUnixのみ。ライセンスはMITと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone git://github.com/hjwdzh/quadriflow`、`cd quadriflow`、`mkdir build`、`cd build`、`cmake .. -DCMAKE_BUILD_TYPE=release`、`make -j`。ビルド後、`./quadriflow -i input.obj -o output.obj -f [resolution]`で入力OBJから指定解像度の四角形メッシュを出力する。

## 変更履歴

- 2026-12-06: 初回登録
