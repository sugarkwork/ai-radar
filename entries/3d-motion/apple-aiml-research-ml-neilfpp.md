---
name: "NeILF++"
genre: "3d-motion"
url: "https://github.com/apple-aiml-research/ml-neilfpp"
flags: ["unverified"]
risk_notes: "READMEはコードと合成データセットのライセンス文書を別々に参照している。各文書の具体的な利用条件は添付READMEのみでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "apple-aiml-research/ml-neilfpp"
stars: 109
forks: 9
open_issues: 0
size_kb: 266
language: "Python"
created: "2023-08-07"
updated: "2026-09-11"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136129778419663153"]
fetched_at: "2026-12-25T01:18:50.379719+00:00"
---

# NeILF++

## 出来ること

- 複数視点画像から形状・材質・照明を同時に推定する微分可能レンダリング。位置アトラスがあればBRDFテクスチャを出力できる。新規視点レンダリングの評価と、正解BRDFがある場合の材質評価にも対応するとREADMEは説明している。

## 目的・背景

- ICCV 2023の論文に付随する研究実装。形状・材質・照明の同時推定と論文結果の再現を目的とする。入力には画像、カメラ内部・外部パラメータなどを含むsfm_scene.jsonを使用する。LDR画像は.jpg/.png、HDR画像は.exr/.tiffを指定できる。

## 依存関係

- READMEの構築手順はPython 3.10、CUDA 11.6、PyTorch 1.12.1、torchvision 0.13.1、Condaを使用する。tiny-cuda-nn v1.6と画像処理・数値計算ライブラリも指定されている。固定メッシュを使う合成データのテストにはOptiX 7.3.0、cuDNN、CMakeによるPythonバインディングのビルド手順が追加される。

## 実行条件

- READMEにはCUDA環境の構築手順とLinux x86_64向けOptiXの手順がある。WindowsやmacOSでの動作条件は記載されていない。合成データでは視点ごとの位置マップまたは深度マップが必要。他のデータセットでは方向付き点群を推奨する。BRDF出力にはinputs/model/pos_texの位置アトラスが必要。メモリ不足時はtrain.num_pixel_samplesを減らすよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのEnvironment Setupに従ってConda環境と依存関係を構築する。
2. 配布データを取得し、対象シーンのinputs/imagesとsfm_scene.jsonを用意する。
3. データセットに対応するconfigsの設定を選び、`python training/train.py DATA_FOLDER OUTPUT_FOLDER --config_path CONFIG_PATH --phase geo,mat,joint`を実行する。
4. 位置アトラスを用意した場合は`python evaluation/evaluate.py DATA_FOLDER OUTPUT_FOLDER --config_path CONFIG_PATH --export_brdf`でBRDFを出力する。結果はOUTPUT_FOLDER/evaluationに保存されるとREADMEに記載されている。

## 変更履歴

- 2026-12-25: 初回登録
