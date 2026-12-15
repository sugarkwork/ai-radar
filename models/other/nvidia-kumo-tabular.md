---
name: "NVIDIA Kumo Tabular"
genre: "other"
url: "https://huggingface.co/nvidia/Kumo-Tabular"
model: "nvidia/Kumo-Tabular"
license: "openmdw-1.1"
flags: ["unverified"]
risk_notes: "投稿の「8つの主要ベンチマークで1位」「TabArenaでLimiX-2より最大36倍高速」は今回確認した公式資料で裏付けを確認できない。ベンチマーク比較の条件・結果は未確認。"
downloads: 856991
likes: 244
created: "2026-09-01"
updated: "2026-10-14"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/crazyMLguy/status/2124736078242607294"]
fetched_at: "2026-12-15T08:40:28Z"
---

# NVIDIA Kumo Tabular

## 出来ること

- NVIDIAの説明では、分類ではクラス確率、回帰では999個の分位点を予測する表形式データ向けモデル。数値・カテゴリ特徴量を持つ単一テーブルのラベル付き行をコンテキストとして、同じテーブルの未ラベル行を推論する。タスク固有の学習や調整なしに予測する方式とされる。

## 目的・背景

- 構造化テーブルの分類・回帰に、事前学習済みモデルをin-context learningで利用する。NVIDIA公式資料によれば、構造的因果モデルから生成した合成テーブルで事前学習した。

## 収録ファイル

- 公式Hugging Faceリポジトリにはモデル重み、README、config.json、LICENSEが掲載されている。重みのライセンスはOpenMDW 1.1。

## 実行条件

- 公式ドキュメントはPython 3.11以降、PyTorch 2.7以降を要件として記載し、`structured-data-models`のインストールを案内している。CPUでも小規模な例は動作すると記載され、大きな表やlargeモデルではNVIDIA GPUを推奨。CUDA利用時はcuDFを追加依存として推奨している。入力は1つの表と1つの目的列で、関連テーブルには対応しない。事前学習範囲を大きく外れる表や、コンテキスト行とクエリ行の分布が異なる場合、精度が低下する可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では `pip install structured-data-models` で導入する。`sklearn.datasets.load_breast_cancer(as_frame=True).frame` から表を用意し、`sdm.TableTensor.from_pandas` で変換。`sdm.models.KumoTabular(task="classification", device=device)` を作成し、最初の300行の特徴量とtargetを `x_context`・`y_context`、残りの特徴量を `x_query` に渡して `num_estimators=8` で確率を取得する。READMEはCUDAが利用可能ならCUDA、そうでなければCPUを選択する例を示す。この手順は資料の記載であり、ここでは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
