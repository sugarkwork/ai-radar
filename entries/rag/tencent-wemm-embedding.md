---
name: "WeMM-Embedding-Omni"
genre: "rag"
url: "https://github.com/Tencent/WeMM-Embedding"
repo: "Tencent/WeMM-Embedding"
license: "unknown"
stars: 2001
language: "Python"
created: "2026-08-25"
updated: "2026-12-25"
forks: 134
open_issues: 6
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 12
size_kb: 7604
archived: false
flags: ["unverified"]
risk_notes: "READMEではApache 2.0のライセンスバッジが示されていますが、LICENSE本文は入力に含まれていないため条件の詳細は未確認です。CUDA 12.9とPyTorch 2.13.0で例を検証したとの記載は作者による報告で、独立した実機検証ではありません。README添付内容は末尾が途中で切れており、後半の条件は確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131269259313471869"]
fetched_at: "2026-12-27T21:07:08.587665+00:00"
---

# WeMM-Embedding-Omni

## 出来ること

- WeMM-Embedding-Omniは、テキスト、画像、視覚文書、音声、動画を共有ベクトル空間に写像するモデル群です。各モデルはMatryoshka embeddingsに対応するとREADMEに記載されています。

## 目的・背景

- WeChat Visionによるオムニモーダル埋め込みモデル群として公開されています。READMEは、動画とそのサウンドトラックをまとめて符号化し、複数モダリティを交互に含む入力も受け付けると説明しています。ベンチマーク性能の記載はプロジェクト側の報告です。

## 依存関係

- Transformersの例では、huggingface-hub、torch、torchvision、torchaudio、accelerate、transformers==5.11.0と、チェックポイントのrequirements-inference.txtをインストールします。Sentence Transformersの例ではsentence-transformers==5.7.0も指定されています。35B-A3Bを複数GPUで使う場合はCUDA互換のflash-linear-attentionとcausal-conv1dが必要と記載されています。

## 実行条件

- クイックスタート例はCUDA GPU向けです。READMEは例をBF16、PyTorch 2.13.0、CUDA 12.9で検証したと述べています。35B-A3Bの複数GPU実行ではdevice_map="auto"を使い、.to("cuda")を省く手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのTransformers例では、AutoProcessorとAutoModelから`tencent/WeMM-Embedding-Omni-3B`を読み込み、processorに画像またはテキストを渡し、modelのembeddingsを取得します。例では画像と2つの文のコサイン類似度を出力しています。音声、動画、画像と文章の組み合わせ、インターリーブ入力の例も掲載されています。

## 変更履歴

- 2026-12-27: 初回登録
