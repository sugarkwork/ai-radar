---
name: "Capturing a Diffusion Trajectory in a CUDA Graph Inside a Running Speech Service"
genre: "article"
url: "https://pytorch.org/blog/capturing-a-diffusion-trajectory-in-a-cuda-graph-inside-a-running-speech-service/"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2134152108861714605"]
fetched_at: "2026-12-22T22:27:15.832148+00:00"
---

# Capturing a Diffusion Trajectory in a CUDA Graph Inside a Running Speech Service

## テーマ

- 稼働中の音声サービスにおいて、決定的な拡散軌道をCUDA Graphにキャプチャして再利用する実装上の注意点と検証方法。

## 著者の主張

- 記事の著者は、PyTorch 2.9、CUDA 12.8、NVIDIA RTX PRO 6000 Blackwell 1基で、1分の入力に対するローカル実行時間の中央値が16.445秒から12.916秒になったと報告している。また、凍結した文字起こしを使った232クリップで、デコード後のPCMサンプルがベースラインと一致したと述べる。これは著者による測定報告であり、独立実測ではない。

## 裏取り・注意点

- 記事では、リクエストごとの乱数生成をキャプチャ外に置き、入力を専用バッファに保持し、単一のdenoising schedulerで使用する構成を示す。別スレッドのword alignmentがキャプチャ中にCUDA処理を行って失敗した事例に対し、thread-local capture modeと専用バッファ等を組み合わせて解決したと説明している。capture_error_modeだけでは共有バッファの安全性は保証されない。計測値はローカル実行範囲で、ストレージ、スコアリング、ゲートウェイを含む本番経路の時間短縮を示すものではない。結果は単一GPU、モデル、評価セットに限られ、他環境での実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Nathan Harmon（Diffio AI）, “Capturing a Diffusion Trajectory in a CUDA Graph Inside a Running Speech Service,” PyTorch Blog, 2026-12-18. https://pytorch.org/blog/capturing-a-diffusion-trajectory-in-a-cuda-graph-inside-a-running-speech-service/

## 変更履歴

- 2026-12-22: 初回登録
