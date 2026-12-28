---
name: "StateFlow"
genre: "video-gen"
url: "https://huggingface.co/zjuJish/StateFlow"
model: "zjuJish/StateFlow"
license: "other"
downloads: 2983
likes: 8
created: "2026-12-19"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカード本文を取得できず、配布ファイルの内容とモデル固有の利用条件を直接確認できなかった。公式READMEではStateFlow独自の貢献をAdobe Research Licenseによる非商用研究目的に限定し、バックエンド由来のコード・派生物にはTencent HY-WorldPlay Community Licenseが適用されるとしている。重みの各ファイルへの適用範囲は要確認。作者報告のベンチマーク優位性は独立実測として確認していない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137063428028346411"]
fetched_at: "2026-12-28T00:22:52.855225+00:00"
---

# StateFlow

## 出来ること

- 公式READMEは、入力動画または画像、テキストプロンプト、カメラ軌跡を使い、カメラが離れて戻る間の状態変化を含む動画を生成する標準AR推論を説明している。履歴フレームはカメラ姿勢と時間に基づくSpatiotemporal FPSで選択する。性能・品質の記述は著者側の説明であり、独立実測ではない。

## 目的・背景

- 作者らは、既存の動画ワールドモデルが画面外にいる間の動的状態の進行を十分扱わない課題に対してStateFlowを提案。Space-Time Aware Memoryと、動画スプライシング事前学習後にカメラ再訪ファインチューニングを行う二段階学習を説明している。出典: [論文](https://arxiv.org/abs/2612.31529)。

## 収録ファイル

- READMEのモデル重み案内では、配布対象をStateFlow Base AR Modelとしている。重みパッケージの説明は公式リポジトリの[Model Weights](https://github.com/SihuiJi/StateFlow/blob/main/docs/model%20weights.md)を参照。Hugging Faceのモデルカードおよび個別ファイル一覧はこの確認では取得できなかった。DMD LoRA重みはREADME上で未公開とされている。

## 実行条件

- 公式README記載: Linux、CUDA GPU、Python 3.11。依存関係はrequirements.txtから導入し、ffmpegも必要。推論にはStateFlow Base AR重みに加えて互換性のあるVAEおよびテキストエンコーダーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、入力manifestをvalidate_data.pyで検証し、torchrunでinference.pyを起動する。独自入力はRGB条件フレーム、プロンプト、カメラ軌跡を共通データ形式のmanifestに記述する。例: `torchrun --standalone --nproc_per_node=1 inference.py --manifest data/inference.jsonl --model checkpoints/stateflow-ar --components checkpoints/components --output outputs/custom`。

## 変更履歴

- 2026-12-28: 初回登録
