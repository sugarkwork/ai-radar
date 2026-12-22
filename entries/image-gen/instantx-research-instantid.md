---
name: "InstantID"
genre: "image-gen"
url: "https://github.com/instantX-research/InstantID"
repo: "instantX-research/InstantID"
license: "Apache-2.0"
stars: 11985
language: "Python"
created: "2023-12-11"
updated: "2024-07-18"
forks: 881
open_issues: 187
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 158677
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順は未検証で、実用性・再現性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:42:17.934840+00:00"
---

# InstantID

## 出来ること

- 公式READMEは、単一画像を使ったID保持画像生成と、複数の下流タスクへの対応を説明しています。推論例では参照顔画像から顔埋め込みとキーポイント画像を作り、プロンプト、ネガティブプロンプトとともにパイプラインへ渡します。READMEの比較・品質に関する説明は著者側の主張であり、独立評価ではありません。

## 目的・背景

- READMEによると、InstantIDは学習なしでIDを保持する生成手法として紹介され、2024-01-22に事前学習済みチェックポイント、推論コード、Gradioデモが公開されました。

## 依存関係

- READMEの推論例は diffusers、opencv-python、transformers、accelerate、insightface、torch、numpy、Pillowを使用しています。READMEには `# !pip install opencv-python transformers accelerate insightface` の例があります。

## 実行条件

- READMEの例は `antelopev2` 顔エンコーダーを `./models` に置き、チェックポイントを `./checkpoints` に準備します。FaceAnalysisの例では CUDA と CPU の実行プロバイダーを指定し、`ctx_id=0` で準備しています。VRAM節約策としてCPUオフロードとVAEタイル化も記載されています。ハードウェア要件や必要VRAM量はREADMEの確認箇所では明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に沿う場合、まずHugging FaceからInstantIDのチェックポイントを取得します。READMEには `pip install -r gradio_demo/requirements.txt` と `python gradio_demo/download_models.py` による一括準備例もあります。顔エンコーダーは別途 `models/antelopev2` に配置します。次にREADME例の推論コードでFaceAnalysis、ControlNet、SDXLパイプラインを準備してInstantIDアダプターを読み込み、顔画像から埋め込みとキーポイントを作成し、プロンプトとともに生成を実行します。詳細なコードと取得先は公式READMEを参照してください。

## 変更履歴

- 2026-12-22: 初回登録
