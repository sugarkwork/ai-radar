---
name: "Robotics Toolbox for Python"
genre: "other"
url: "https://github.com/petercorke/robotics-toolbox-python"
repo: "petercorke/robotics-toolbox-python"
license: "MIT"
stars: 3645
language: "Python"
created: "2015-04-06"
updated: "2026-12-20"
forks: 668
open_issues: 52
commits_30d: 82
commit_cadence: "daily"
commits_90d: 100
size_kb: 211125
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/LuoH45ub/status/2134567486204821929"]
fetched_at: "2026-12-21T04:25:36.574631+00:00"
---

# Robotics Toolbox for Python

## 出来ること

- Pythonでロボット工学向けの機能を提供するツールボックス。直列リンクマニピュレータの運動学・動力学を扱い、DH形式でのモデル作成、URDFの読み込み、付属ロボットモデルの利用に対応する。モバイルロボット向けには運動モデル、経路計画、位置推定、地図構築、SLAMの機能を掲載している。

## 目的・背景

- ロボット工学の研究と教育向けのフレームワークとして説明されている。ソースコードを学習・教育に利用でき、同じアルゴリズムの実装を比較する基準にもなることをREADMEが挙げている。

## 依存関係

- READMEはNumPy、SciPy、MatplotlibとSpatial Maths Toolbox for Pythonの利用を示している。Swift可視化、二次計画法によるIK、衝突判定、対話シェル、解析IKの依存関係は追加オプションとして案内されている。

## 実行条件

- Python 3.11以上。READMEによると、WindowsではPyPIのcoalホイールが公開されていないため、pip経由のcollision機能は利用できない。必要な場合はconda-forgeからcoal-pythonを導入する方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本導入手順は `pip install roboticstoolbox-python`。GitHub版を導入する場合は、公式リポジトリをcloneしてディレクトリに移動し、`pip install -e .` を実行する。

## 変更履歴

- 2026-12-21: 初回登録
