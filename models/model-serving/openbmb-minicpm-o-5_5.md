---
name: "MiniCPM-o 5.5"
genre: "model-serving"
url: "https://huggingface.co/openbmb/MiniCPM-o-5_5"
model: "openbmb/MiniCPM-o-5_5"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "日本語の入力・出力対応範囲は、確認したモデルカードで明記を確認できない。メモリ・遅延の数値とベンチマークはモデル作者の報告で、独立検証は未確認。"
downloads: 702
likes: 645
created: "2026-12-28"
updated: "2026-12-30"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/OLDPANN/status/2138238278436528198"]
fetched_at: "2026-12-30T18:09:45Z"
---

# MiniCPM-o 5.5

## 出来ること

- 作者は、音声とライブ映像を受け取りながら、発話・推論・ツール実行を並行する全二重マルチモーダルモデルと説明している。ツール実行中も会話を続け、ユーザーの割り込みや意図の変化に対応する設計。

## 目的・背景

- 全二重の音声・映像対話を、会話中のツール利用を含むエージェント動作へ広げることを目的とする。作者は35B-A3B MoE構成とOmniAgent-Flow、時分割多重化を説明している。

## 収録ファイル

- モデルカードにはBF16重みが掲載され、GGUF・GPTQ・AWQ・INT4形式の配布先も案内されている。例用assetsと推論手順もモデルカードに掲載。

## 実行条件

- Transformersの例はPython 3.12でテストされ、NVIDIA GPUを使用。依存関係としてTransformers 5.27.0以上、Accelerate、PyTorch、torchaudio、minicpmo-utilsが案内されている。TTS・ストリーミング・serveにはminicpmo-utils[all]が必要。動画フレーム抽出や動画生成の該当機能にはFFmpegが必要。オンデバイス推論はGGUFとllama.cpp-omni経路が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- TransformersではAutoModel.from_pretrained("openbmb/MiniCPM-o-5_5", trust_remote_code=True, attn_implementation="sdpa", dtype=torch.bfloat16, ...)で読み込み、model.eval().cuda()で初期化する例がある。通常の全二重モードはmodel.as_duplex()、ツール呼び出し付きはmodel.as_fc_duplex(generate_audio=True)で切り替える。モデルカードにはminicpmo-serveによるRealtime Serverの起動例と、WebSocketで音声・映像入力やツール結果を送受信する手順もある。

## 変更履歴

- 2026-12-30: 初回登録
