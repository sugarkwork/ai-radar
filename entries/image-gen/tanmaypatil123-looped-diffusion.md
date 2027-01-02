---
name: "Looped Diffusion / Looped Ideogram 4.6 dev"
genre: "image-gen"
url: "https://github.com/Tanmaypatil123/looped-diffusion"
repo: "Tanmaypatil123/looped-diffusion"
license: "Apache-2.0"
stars: 10
language: "Python"
created: "2026-12-27"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 3265
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・品質数値は作者による報告。品質評価の3項目は「5ポイント以上の低下がない」と未確定で、ユーザー投票による評価もない。24GBカードでの4096×4096生成は未テスト。対象モデルは非公式改変版で、元モデルのライセンス承諾とHugging Faceログインが必要とREADMEに記載されている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2137515830342750348"]
fetched_at: "2027-01-01T23:58:35.822413+00:00"
---

# Looped Diffusion / Looped Ideogram 4.6 dev

## 出来ること

- 作者のREADMEによると、Ideogram 4.6 devの34ブロック中13ブロックを、rank 512のパス別補正を持つ共有ブロックの反復に置き換える推論用の改変モデル。パラメータ数を9.28Bから6.75Bに削減し、テキストからの画像生成と画像編集に対応。Python API、CLI、ComfyUIでの利用例が掲載されている。README記載の評価では400プロンプトを19サイズで比較し、6つの自動スコアのうち3つは5ポイント以上の低下がないと示され、残り3つは未確定。

## 目的・背景

- 作者は、初期ブロックが近い処理を行う点を利用して重みを共有し、各反復の補正を追加することでモデル容量を抑える手法として説明している。作者の説明では処理ブロック数は元モデルと同じ34で、目的は高速化ではなく省メモリ化。READMEではIdeogram非公式の改変版であり、Ideogram製でも承認済みでもないと明記されている。

## 依存関係

- README記載のインストール方法はGitHubリポジトリからのpipインストール。使用例はPyTorchとPillowをimportしている。元モデルのテキストエンコーダーとVAEを利用し、元モデルのライセンス承諾と`hf auth login`によるHugging Face認証が必要と記載。PrismVAEは任意。READMEはdiffusersを必須とせずに動作すると説明している。

## 実行条件

- READMEの作者報告ではNVIDIA A10 24GBでCPUオフロードとVAEタイル処理を使い、1024×1024と2048×2048をテスト。24GBカードで4096×4096は未テスト。NVIDIA H100 80GBで4096×4096をテストしたと記載。ComfyUI連携の手順はComfyUI 0.50.0でテストしたとの記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`pip install git+https://github.com/Tanmaypatil123/looped-diffusion`で導入。元モデルのページでライセンスを承諾してHugging Faceにログイン後、`LoopedDiffusionPipeline.from_pretrained("Patil/looped-ideogram-4.6-dev", torch_dtype=torch.bfloat16)`で読み込み、GPUへ転送してプロンプトを渡す。24GBカード向けの例では`enable_model_cpu_offload()`と`enable_vae_tiling()`を有効化。

## 変更履歴

- 2027-01-02: 初回登録
