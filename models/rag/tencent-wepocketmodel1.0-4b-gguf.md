---
name: "WePocketModel 1.0 4B GGUF"
genre: "rag"
url: "https://huggingface.co/tencent/WePocketModel1.0-4B-GGUF"
model: "tencent/WePocketModel1.0-4B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "ベンチマーク順位や比較効果はTencentの公式報告であり、独立評価ではない。公式READMEは重みメモリー比較にKVキャッシュ、活性値、フレームワーク overhead 等を含めないと明記している。"
downloads: 18271
likes: 10
created: "2026-11-17"
updated: "2026-11-23"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124941049206354104"]
fetched_at: "2026-12-27T16:57:46Z"
---

# WePocketModel 1.0 4B GGUF

## 出来ること

- テキスト・画像からのテキスト生成、画像・テキストのL2正規化埋め込み、構造化された選択・スコア・二択判定に対応。公式READMEはOCR、画像キャプション、画像質問応答などを生成用途として挙げている。

## 目的・背景

- Tencent WeChat AIが端末内アプリ向けに開発したWePocketModelの4B GGUF版。Tencent公式READMEは、検索・生成・判定を共通の視覚言語基盤で扱う設計と、端末内で動作する用途例を説明している。

## 収録ファイル

- Q4_K_M言語重み（language-Q4_K_M.gguf）と共通の視覚・タスク重み（multimodal-BF16.gguf）、bundle.json、設定・トークナイザー・プロセッサー等を含むGGUFバンドル。BF16言語重みも選択できる。カード記載のQ4_K_M構成の合計重みサイズは10進表記で3.42 GB。

## 実行条件

- 公式GGUF CPU手順ではPython 3.10〜3.13、Git、CMake 3.20以上、C++17コンパイラーが必要。PyTorch CPU版とinference/requirements-gguf.txtの依存関係を導入し、付属スクリプトでネイティブランタイムをビルドする。実行時メモリーは選択した重み、入力、コンテキスト長、バックエンド overhead 等に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順はTencent/WePocketModelを取得し、Python仮想環境にPyTorch CPU版とGGUF依存関係を導入して `python inference/build_gguf.py` を実行する流れ。Hugging Face CLIで対象GGUFバンドルを取得し、`WEPM_MODEL` にローカル保存先を指定して `examples/cpu/generation/run.sh`、`examples/cpu/embedding/run.sh`、`examples/cpu/decision/run.sh` などを実行する。

## 変更履歴

- 2026-12-27: 初回登録
