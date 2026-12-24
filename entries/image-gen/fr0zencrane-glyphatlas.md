---
name: "GlyphAtlas"
genre: "image-gen"
url: "https://github.com/Fr0zenCrane/GlyphAtlas"
repo: "Fr0zenCrane/GlyphAtlas"
license: "unknown"
stars: 4
language: "Python"
created: "2026-11-12"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 10680
archived: false
flags: ["unverified"]
risk_notes: "README記載のセットアップ・学習・推論は独立には実行確認されていません。READMEは多言語対応をうたっていますが、対応言語の一覧や日本語の個別対応は記載されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123015867743207851"]
fetched_at: "2026-12-24T02:39:27.949353+00:00"
---

# GlyphAtlas

## 出来ること

- 公式READMEによると、シーン画像内の文字を生成・編集するための手法です。配置や粗い文字形状をシーンに沿ったglyph imageで指定し、文字の細部を別解像度のglyph atlasで参照します。READMEは小さな文字、密集したレイアウト、多言語編集、複数領域の同時生成を支援すると説明しています。これらはREADMEの説明であり、独立した性能確認ではありません。

## 目的・背景

- READMEは、文字の位置とストローク形状を同じレイアウト画像に担わせると、小さな文字のストローク情報が生成前に縮小される問題を挙げています。GlyphAtlasではレイアウト画像を位置・粗い形状の条件に使い、文字や単語を別セルに描いたatlasから細部を参照する設計を説明しています。

## 依存関係

- READMEの手順では、Linux、Python 3.10、CUDA 12.1を使用し、セットアップスクリプトがPyTorch 2.4.0とプロジェクト依存関係をインストールします。推論用モデルはHugging Faceから取得します。また、READMEはFLUX.1-Fill-devへのアクセスを有効化して認証するよう案内しています。

## 実行条件

- README記載の推論条件はBF16対応CUDA GPU 1台です。入力は512×512キャンバスで、文字領域は1〜8個。学習の既定レシピは8 GPU、FSDP、BF16、global batch 128です。環境や手順の実行結果は独立確認されていません。

対応言語: READMEはモデルをmultilingual scene text generation and editing向けと説明していますが、対応言語の一覧は確認できません。（出典: https://github.com/Fr0zenCrane/GlyphAtlas）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推論手順: 1) Linux、Python 3.10、CUDA 12.1環境でリポジトリをcloneし、`bash tools/setup_env.sh`、`source .venv/bin/activate`、`python tools/bootstrap_upstream.py`を実行。2) Hugging FaceでFLUX.1-Fill-devへのアクセスを有効にして`huggingface-cli login`を実行。3) `python tools/download_assets.py --inference-assets`で推論資産を取得し、`huggingface_hub.snapshot_download(repo_id="Fr0zencr4nE/GlyphAtlas", local_dir="checkpoints/GlyphAtlas")`でモデルを取得。4) `examples/edit.json`に画像、シーンプロンプト、対象文字、ポリゴンを設定し、README例に沿って`python runtime/infer.py --input examples/edit.json --checkpoint checkpoints/GlyphAtlas/transformer --output runs/bookshop --steps 10 --guidance 1 --atlas-mode fixed64`を実行。atlas解像度は`fixed48`、`fixed64`、`fixed80`から選ぶとREADMEにあります。

## 変更履歴

- 2026-12-24: 初回登録
