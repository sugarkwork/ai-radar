---
name: "Qwen4-35B-A3B-Blackweave"
genre: "model-serving"
url: "https://huggingface.co/Phrourios/Qwen4-35B-A3B-Blackweave"
model: "Phrourios/Qwen4-35B-A3B-Blackweave"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "元モデルには拒否応答を減らす変更が含まれると配布元が明記している。外部入力やツールを扱う場合は隔離環境と権限制限が必要。IQ2_M・IQ1_Mの全面的な評価は未実施。掲載された元モデルのベンチマークは本配布物の評価ではない。"
downloads: 14144
likes: 10
created: "2026-12-09"
updated: "2026-12-09"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133415695928996076"]
fetched_at: "2026-12-25T07:58:36Z"
---

# Qwen4-35B-A3B-Blackweave

## 出来ること

- Qwen4-35B-A3B-Cyberを再量子化したGGUFモデル。Q6_K、Q4_K_M、IQ2_M、IQ1_Mからメモリ容量に応じて選べる。画像入力用のmmprojも配布されている。

## 目的・背景

- 配布元はセキュリティ関連テキストで重要度行列を作成し、テンソルの役割に応じて量子化精度を配分したと説明している。Q6_KとQ4_K_Mでは一部のテンソルをQ8_0に保持する。追加学習やLoRAは行っていない。

## 収録ファイル

- GGUF本体はQ6_K 53.0 GB、Q4_K_M 46.0 GB、IQ2_M 25.4 GB、IQ1_M 22.0 GB。ほかに重要度行列約389 MB、画像プロジェクター約903 MB、SHA256SUMS、LICENSE、README.mdを収録。

## 実行条件

- 配布元の目安はQ6_KでRAMとVRAM合計64 GB、Q4_K_Mで48～56 GB、IQ2_MとIQ1_Mで24 GB VRAM。CPUへの一部オフロードやコンテキスト長によって必要量は変わる。取得にはHugging Faceへのログインとアクセス申請が必要で、配布元は自動承認と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元はllama.cppの実行例を掲載している。ローカルファイルを使う場合はllama-serverにモデルと必要に応じてmmprojを指定する。GPUに収まらない場合は--n-cpu-moeを調整する。Q8_0の層別埋め込みを持つQ6_K・Q4_K_Mでは、-ot per_layer_token_embd=CPUも例示されている。権限を制限した隔離環境で利用する。

## 変更履歴

- 2026-12-25: 初回登録
