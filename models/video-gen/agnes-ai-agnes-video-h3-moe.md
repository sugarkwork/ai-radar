---
name: "Agnes-Video-H3-MoE"
genre: "video-gen"
url: "https://huggingface.co/Agnes-AI/Agnes-Video-H3-MoE"
model: "Agnes-AI/Agnes-Video-H3-MoE"
license: "other"
downloads: 3716
likes: 28
created: "2026-11-20"
updated: "2026-11-20"
flags: ["unverified"]
risk_notes: "このリリース構成での生成はエンドツーエンド検証済みではなく、品質・速度・メモリ改善も実測されていない。実行にはCUDA、相当量のCPU RAM・GPUメモリ・ディスク容量が必要とされるが、具体的な必要量は記載されていない。データセットの来歴も不明。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2138956587805155804"]
fetched_at: "2027-01-02T08:35:21.025865+00:00"
---

# Agnes-Video-H3-MoE

## 出来ること

- MiniMax-H3 FL2VAをベースにした実験的な動画・音声生成モデル。テキストからの生成に加え、開始フレーム、終了フレーム、または両方を条件にできる。モデルカード掲載の動画例は定性的な例で、この公開リファレンス実装が同じ結果を再現する証明ではない。

## 目的・背景

- 50ブロック中15〜34の20ブロックにあるFFNをtoken-level sparse MoEへ変換。各トークンで共有エキスパートを使い、8つの専用エキスパートから1つを選ぶ構成。モデルカードは品質・速度・メモリ改善を主張しておらず、ベンチマーク済みの性能値も示していない。

## 収録ファイル

- 約135 GBの複合パッケージ。FL2VA/（ベースモデル一式）、init.json（エキスパート対応と初期Router値）、step-60.safetensors（学習済みRouterとLoRA）、deploy/load.py・deploy/infer.py（DiffSynthリファレンス実装）、deploy/check.py、同梱コード、manifest.json、ライセンス・NOTICEを含む。FL2VA/だけを読み込むと元のdenseモデルが動き、MoE変換は適用されない。

## 実行条件

- リファレンス実装にはCUDA、PyTorch、PEFT、safetensors、および同梱DiffSynthスナップショットの依存関係が必要。CPU offloadingを使うが、相当量のCPU RAM、GPUメモリ、ディスク空き容量が必要とされ、具体的な最小量は未提示。標準設定例は480×832、90または124フレーム、50 denoising steps。フレーム数は frames % 17 == 5、縦横は32の倍数が条件。公開リリース構成での生成はエンドツーエンド検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Face CLIでリポジトリ全体を取得し、deploy/check.pyで変換成果物と主要コードファイルを確認してからdeploy/infer.pyを実行する。例: `hf download Agnes-AI/Agnes-Video-H3-MoE --local-dir E8T1-shared1`、`cd E8T1-shared1`、`python deploy/check.py`、`python deploy/infer.py --package . --prompt "A cat walks across a piano." --out sample.mp4 --height 480 --width 832 --frames 124 --steps 50 --seed 42`。画像条件付けは`--first path/to/first.png`、`--last path/to/last.png`で指定。check.pyはベース重みを読み込まず、生成も実行しない。

## 変更履歴

- 2027-01-02: 初回登録
