---
name: "SPlisHSPlasH"
genre: "3d-motion"
url: "https://github.com/InteractiveComputerGraphics/SPlisHSPlasH"
repo: "InteractiveComputerGraphics/SPlisHSPlasH"
license: "MIT"
stars: 2000
language: "C++"
created: "2016-11-17"
updated: "2026-12-22"
forks: 350
open_issues: 19
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 9
size_kb: 20394
archived: false
flags: ["unverified"]
risk_notes: "READMEはBlender Sequence Loaderを別プラグインとして案内しており、SPlisHSPlasH自体にBlender連携機能があるとは確認できない。READMEに記載のPython wheelはWindows/Linux向け、Python 3.6〜3.10。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/kenonews/status/2135905576534126624"]
fetched_at: "2026-12-24T05:12:00.902854+00:00"
---

# SPlisHSPlasH

## 出来ること

- SPH（Smoothed Particle Hydrodynamics）方式による2D・3D流体シミュレーションを提供する。READMEには複数の圧力ソルバー、粘性・表面張力・渦度の手法、CPU/GPU近傍探索、Pythonバインディング、PartioおよびVTK形式での粒子データ出力が記載されている。PartioファイルをMayaまたはBlenderに読み込むための別プラグインとしてBlender Sequence Loaderを案内している。

## 目的・背景

- SPHは粒子の近傍情報から流体量を計算するメッシュレスなラグランジュ手法であり、本ライブラリは非圧縮性流体のシミュレーションを扱うとREADMEで説明されている。

## 依存関係

- READMEによると、Eigen、nlohmann/json、Partio、zlib、cxxopts、tinyexpr、toojpeg、pybind11、glfw、happly、nativefiledialog-extended、imguiを使用し、外部依存ライブラリは同梱されている。PositionBasedDynamics、Discregrid、CompactNSearch、cuNSearch、GenericParametersも利用する。依存先には個別のライセンス条件がある。

## 実行条件

- ソースビルドはCMakeとC++11対応コンパイラを使用。README記載のテスト済み構成はWindows 10 64-bit・CMake 3.18.3・Visual Studio 2019、およびDebian 11.5 64-bit・CMake 3.18.4・GCC 10.2.1。64-bit OSでは64-bitターゲットが必要。Windows/Linux向けPython wheelはPython 3.6〜3.10用として案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsまたはLinuxで対象Pythonバージョンのwheelを使う場合、READMEの案内は `pip install pysplishsplash`。コマンドラインシミュレーターは `splash`、ヘルプは `splash --help` で起動する。

## 変更履歴

- 2026-12-24: 初回登録
