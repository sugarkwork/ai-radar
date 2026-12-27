---
name: "ML vs FEP:タンパク質–リガンド結合親和性予測の比較"
genre: "other"
url: "https://github.com/rinikerlab/ML_vs_FEP"
repo: "rinikerlab/ML_vs_FEP"
license: "unknown"
stars: 0
language: "Jupyter Notebook"
created: "2026-10-22"
updated: "2026-10-31"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 87325
archived: false
flags: ["unverified"]
risk_notes: "ライセンスの実際の条件は、添付READMEではETH_LICENSE.txtとPYCOMSIA_LICENSE.txtへの参照のみで本文を確認できないため不明。README記載の評価内容・結果はリポジトリ作者の説明であり、独立実測として確認したものではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peter_xie3/status/2124871261297729849"]
fetched_at: "2026-12-27T14:25:55.324405+00:00"
---

# ML vs FEP:タンパク質–リガンド結合親和性予測の比較

## 出来ること

- READMEによると、2D特徴量、3D特徴量、3D QSARなど複数の機械学習手法とFEP計算を比較し、メタ学習器のアンサンブルも評価するワークフローと結果を扱います。相対結合自由エネルギー（ΔΔG）・絶対結合自由エネルギー（ΔG）の比較結果や個別予測の配置先も示されています。

## 目的・背景

- タンパク質–リガンド結合自由エネルギー予測で、機械学習手法とFEP計算を比較する研究に付属するリポジトリです。実験結合データと入力構造はZenodo記録、FEP参照結果は別のベンチマーク解析リポジトリから取得したとREADMEに記載されています。

## 依存関係

- READMEでは、通常のスクリプトとノートブック用にML_v_FEP.yamlからConda環境を作成し、3D QSARのMIF・PYCモデル用にPYCOMSIA.ymlから別のpycomsia環境を作成する手順を案内しています。個別の依存パッケージ一覧は添付README本文では確認できません。

## 実行条件

- README記載の手順はConda環境を使います。通常の処理はML_v_FEP環境で実行し、3D QSARモデルの追加作業ではpycomsia環境を有効化します。再実行する場合は、A_MODELS/で予測を生成してからB_COMPARE_METHODS/で統計解析を行う順序です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda env create -f ML_v_FEP.yaml` を実行し、`conda activate ML_v_FEP` で通常環境を有効化します。
2. 3D QSARのMIF・PYCモデルを扱う場合は `conda env create -f PYCOMSIA.yml` を実行し、`conda activate pycomsia` で専用環境を有効化します。
3. 再実行する場合はA_MODELS/で予測を生成し、続けてB_COMPARE_METHODS/で統計解析を実行します。詳細は各サブフォルダーのREADMEを参照します。

## 変更履歴

- 2026-12-27: 初回登録
