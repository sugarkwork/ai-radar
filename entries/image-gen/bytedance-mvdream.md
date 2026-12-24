---
name: "MVDream"
genre: "image-gen"
url: "https://github.com/bytedance/MVDream"
repo: "bytedance/MVDream"
license: "MIT"
stars: 983
language: "Python"
created: "2023-10-03"
updated: "2023-10-07"
forks: 73
open_issues: 31
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 55
archived: true
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は画像から3Dへつなげる利用を説明しているが、このリポジトリのREADMEは収録内容を拡散モデルと2D画像生成コードに限定し、3D生成コードは別リポジトリとして案内している。 リポジトリのMITライセンスと、Hugging Faceで配布されるモデルのOpenRAILライセンスは別です。モデルの利用条件は配布ページで確認してください。READMEの推論例はCUDAを使いますが、対応環境や必要GPUなどの詳細はREADMEに記載されていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133804460971598173"]
fetched_at: "2026-12-24T13:16:13.542927+00:00"
---

# MVDream

## 出来ること

- カメラ条件付きで4視点の画像を生成する拡散モデルと2D画像生成コードを提供。モデルはStable Diffusion 2.1 Base版とStable Diffusion 1.5版があり、どちらも4枚・各256×256。READMEは3D生成コードを別リポジトリに案内している。

## 目的・背景

- 論文「MVDream: Multi-view Diffusion for 3D Generation」の実装。READMEによると、このリポジトリは論文の拡散モデルと2D画像生成コードを含み、3D生成は別リポジトリで扱う。

## 依存関係

- Stable Diffusionと同じ環境を使うか、リポジトリのrequirements.txtをインストールする手順が示されている。Pythonモジュールとしてのインストール方法も掲載。

## 実行条件

- READMEにはテキストからの生成コマンドとGradio GUIの起動コマンドがある。推論例ではモデルをCUDAへ移し、CUDA上のテンソルを使用する。必要なGPUや詳細な環境条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- requirements.txtをインストールし、`python scripts/t2i.py --text "an astronaut riding a horse"`を実行する。GUIを使う場合は`python scripts/gradio_app.py`を実行する。READMEには、モデルチェックポイントを手動でダウンロードしなくてもよいとある。

## 変更履歴

- 2026-12-24: 初回登録
