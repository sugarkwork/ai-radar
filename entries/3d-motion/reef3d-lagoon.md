---
name: "LAGOON"
genre: "3d-motion"
url: "https://github.com/REEF3D/LAGOON"
repo: "REEF3D/LAGOON"
stars: 17
forks: 3
open_issues: 2
size_kb: 36237
language: "Python"
created: "2026-09-27"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 66
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tokufxug/status/2135554081481736635"]
fetched_at: "2026-12-23T10:31:20.836744+00:00"
---

# LAGOON

## 出来ること

- READMEによると、REEF3Dの計算結果を3D表示し、自由表面、底面、断面、流線、粒子などを時系列で探索できる。波高計や6DOFの力・運動のグラフを3D表示と連動させ、論文用図表や動画を作成できる。Blender Cyclesによる描画とPythonスクリプトへの操作履歴の出力にも対応すると説明されている。

## 目的・背景

- 流体力学向けのデスクトップ可視化ツール。REEF3DのNHFLOW、FNPF、SFLOW、CFD出力などを解析結果の閲覧から図版・動画作成まで扱う目的で開発されている。1.0リリース候補と記載されている。実用性・再現性は未確認（unverified）。

## 依存関係

- GUIはPySide6、3D描画はpygfxを使用。Cycles描画にはBlender 4.2以降が必要。開発環境にはpixiまたはpipを利用できる。別パッケージのlagoon-formatは依存関係なし。アプリはGPLv3以降、形式ライブラリはMIT。

## 実行条件

- Python 3.11以降。macOS、Linux、Windowsを対象とする。3D表示にはそれぞれMetal、Vulkan、Direct3D 12対応GPUが必要。ヘッドレスLinuxではMesaのソフトウェアVulkanドライバーを利用可能とされる。README時点ではPyPI、conda-forge、Macアプリの配布は未開始。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。仮想環境を作成・有効化し、GitHubから両パッケージをインストールする。
```bash
python3 -m venv lagoon
source lagoon/bin/activate
pip install "lagoon-format @ git+https://github.com/REEF3D/LAGOON#subdirectory=lagoon-format" "lagoon-viz @ git+https://github.com/REEF3D/LAGOON"
lagoon
```
Windowsでは `lagoon\Scripts\activate` を使用。File → Open case…で計算結果のフォルダーを開く。CLIでは `lagoon-render ~/runs/seamount frame.png --time 120 --size 1920x1080` で画像出力する。

## 変更履歴

- 2026-12-23: 初回登録
