---
name: "MOSS Image Smaller Encoder"
genre: "image-gen"
url: "https://github.com/bakapotatolord/moss-image-smaller-encoder"
repo: "bakapotatolord/moss-image-smaller-encoder"
license: "unknown"
stars: 13
language: "Python"
created: "2026-10-18"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 12
size_kb: 41874
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のライセンスはunknown。投稿にある特徴量コサイン類似度0.9126は添付READMEで確認できない。READMEは掲載例を広範な画質ベンチマークではないと説明し、2B／0.8Bの画質は未評価としている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2126559515613237283"]
fetched_at: "2027-01-02T14:25:39.909869+00:00"
---

# MOSS Image Smaller Encoder

## 出来ること

- ComfyUIのMOSS Imageで、元のQwen3.5-9Bテキストエンコーダーの代わりにQwen3.5-4Bを使い、対応する投影アダプターを介してプロンプトを処理する。2Bと0.8B向けの実験的アダプターもREADMEに記載されている。

## 目的・背景

- READMEは、より大きなテキストエンコーダーを小型エンコーダーと学習済み特徴投影で置き換える既存の手法を、MOSS Image向けに適用したプロジェクトと説明している。4Bを推奨し、2B／0.8Bは実験用としている。

## 依存関係

- 動作するMOSS Imageワークフローと、MOSS ImageおよびQwen3.5に対応したComfyUIが必要。Qwen3.5のINT8 ConvRotチェックポイントと、そのエンコーダーサイズに対応する投影アダプターを使う。READMEによれば、ノードはComfyUI既存のTorch、safetensors、tokenizer依存関係を利用し、追加パッケージは不要。

## 実行条件

- README記載のテスト対象チェックポイントはINT8 ConvRot形式で、この量子化形式を読み込めるComfyUI環境が必要。アダプターは対応するエンコーダーサイズ専用で、Qwen3-VLではなくQwen3.5を選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを`ComfyUI/custom_nodes/moss-image-smaller-encoder`に配置する。2. Qwen3.5チェックポイントを`ComfyUI/models/text_encoders/`に配置する。3. 対応するアダプターを`ComfyUI/models/moss_encoder_adapters/`またはリポジトリ内の`adapters/`に配置する。4. ComfyUIを再起動する。ワークフローでは可視ノードで対応する投影アダプターを選び、通常のCLIP Text Encodeノードにプロンプトを入力する。

## 変更履歴

- 2027-01-02: 初回登録
