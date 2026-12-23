---
name: "LGM (Large Multi-View Gaussian Model)"
genre: "3d-motion"
url: "https://github.com/3DTopia/LGM"
repo: "3DTopia/LGM"
license: "MIT"
stars: 2128
language: "Python"
created: "2024-02-06"
updated: "2024-08-20"
forks: 144
open_issues: 64
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 176
archived: false
flags: ["unverified"]
risk_notes: "READMEの推論手順では約10GBのGPUメモリが必要とされる。投稿の「約5秒」は公式READMEで確認できず、生成時間は未確認。READMEに記載されたコマンドと依存関係の実用・再現性は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133864864116588628"]
fetched_at: "2026-12-23T23:30:41.418398+00:00"
---

# LGM (Large Multi-View Gaussian Model)

## 出来ること

- テキストまたは単一画像から3D Gaussian表現を生成し、PLYとして保存できます。READMEではGradioアプリ、推論スクリプト、保存したPLYを表示するGUI、メッシュ変換コマンドを案内しています。

## 目的・背景

- 高解像度3Dコンテンツ生成を目的とする、LGM論文の公式実装です。READMEは、MVDreamとImageDream用のdiffusers実装およびLGMの重みを推論に使うと説明しています。

## 依存関係

- READMEの例はPyTorch 2.1.0、torchvision 0.16.0、torchaudio 2.1.0とCUDA 11.8向けのインストールを示し、xformersを必須としています。改変版diff-gaussian-rasterizationをインストールし、メッシュ抽出にはnvdiffrastをインストールします。その他はrequirements.txtを参照します。

## 実行条件

- READMEによると、ImageDream、MVDream、LGMをすべて読み込む推論では約10GBのGPUメモリを使用します。MVDreamとImageDreamの重みは自動ダウンロードされると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、事前学習済みfp16重みを `pretrained/model_fp16_fixrot.safetensors` に取得し、`python app.py big --resume pretrained/model_fp16.safetensors` でテキスト・画像から3D生成用のGradioアプリを起動します。画像フォルダまたは単一画像を推論する例は `python infer.py big --resume pretrained/model_fp16.safetensors --workspace workspace_test --test_path data_test` です。出力PLYの表示例は `python gui.py big --output_size 800 --test_path workspace_test/saved.ply`。READMEのダウンロード例のファイル名 `model_fp16_fixrot.safetensors` と起動・推論例の `model_fp16.safetensors` は一致しないため、使用する重みファイル名を確認してください。

## 変更履歴

- 2026-12-23: 初回登録
