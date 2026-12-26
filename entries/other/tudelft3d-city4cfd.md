---
name: "City4CFD"
genre: "other"
url: "https://github.com/tudelft3d/City4CFD"
repo: "tudelft3d/City4CFD"
license: "AGPL-3.0"
stars: 211
language: "C++"
created: "2021-09-03"
updated: "2026-11-15"
forks: 37
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 186267
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124140790255607812"]
fetched_at: "2026-12-26T12:59:51.246038+00:00"
---

# City4CFD

## 出来ること

- 点群から地形を作成し、緑地・水域・道路などの面を加え、建物と地表面を統合したwatertightな都市形状を生成する。建物は2Dポリゴンと点群の組み合わせ、属性付きフットプリントの押し出し、既存建物モデルの読み込みから再構成できる。複雑さの調整や、影響範囲・計算領域境界の自動または手動設定にも対応。入力点群はLAS/LAZ、TXT/XYZ、PLY、出力はOBJ、STL、CityJSON。

## 目的・背景

- 都市微気流シミュレーションに合わせた高詳細な3D都市形状を自動再構成するためのツール。建物・地表面を地形へ継ぎ目なく統合する設計として説明されている。

## 依存関係

- ソースからのビルドにはCGAL 6.0.1以上、Boost 1.72以上、Eigen 3.3.7以上、GMP 5.0以上、MPFR 3.0.0以上、GDAL 3.0以上が必要。OpenMPは任意。CMakeを使用する。

## 実行条件

- CMakeでビルドして実行、Dockerイメージ、macOSのHomebrewで利用できる。READMEの例ではLinux/macOS向けシェルスクリプト、Windows PowerShell向け.ps1、Windowsコマンドプロンプト向け. batスクリプトを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースビルド後、`examples/TUD_Campus`で`mkdir results`を実行し、`../../build/city4cfd config_bpg.json --output_dir results`でサンプル再構成を実行する。Dockerの場合は同じディレクトリから`../../docker/run/city4cfd_run.sh city4cfd config_bpg.json --output_dir results`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
