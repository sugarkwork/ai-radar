---
name: "NVIDIA Qwen4-35B-A3B NVFP4 mtp1207 Basalt"
genre: "model-serving"
url: "https://huggingface.co/smrutimishra/NVIDIA-Qwen4-35B-A3B-NVFP4-mtp1207-Basalt"
model: "smrutimishra/NVIDIA-Qwen4-35B-A3B-NVFP4-mtp1207-Basalt"
license: "apache-2.0"
downloads: 302
likes: 6
created: "2026-12-28"
updated: "2026-12-29"
flags: ["unverified"]
risk_notes: "Basalt上での実機動作や、記載された生成速度・精度改善は独立検証されていない。ページ記載のファイルサイズ約45.7 GB、対応するBasalt実行環境の詳細、必要ハードウェア条件も独立資料では確認できていない。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138245682540531928"]
fetched_at: "2026-12-31T07:01:29.561158+00:00"
---

# NVIDIA Qwen4-35B-A3B NVFP4 mtp1207 Basalt

## 出来ること

- 配布者の説明によると、Qwen4-35B-A3BのNVFP4チェックポイントをBasaltの`.basalt`形式で利用でき、1207版MTP speculative decoding用ウェイトをファイル内に含む。Basaltで読み込み、`--drafter mtp`またはサーバー設定のMTP drafter項目を有効にする手順が記載されている。

## 目的・背景

- 配布者は、NVIDIAのNVFP4チェックポイントをBasaltローカル推論エンジン向けに変換した配布物と説明している。MTPウェイトを同梱し、外部drafterファイルを別途必要としない構成としている。

## 収録ファイル

- モデルカード記載のファイルは`NVIDIA-Qwen4-35B-A3B-NVFP4-mtp1207.basalt`（約45.7 GB）。変換フラグは`--dense-q8-0 --ple-q q8_0 --workers 10`。配布者によると、NVFP4のrouted weightsはソースから保持し、dense layersとPLEはQ8_0、MTP drafterは1207版を内蔵する。

## 実行条件

- Basaltローカル推論エンジン用の形式。モデルカードはハードウェアに合わせてcontext length、KV cache量子化、sampling設定、reasoning/thinking設定を調整するよう記載するが、必要GPUや最低メモリなどの具体的条件は同カードに示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Basalt server設定で`NVIDIA-Qwen4-35B-A3B-NVFP4-mtp1207.basalt`を読み込み、組み込みMTP speculative decodingを`--drafter mtp`またはJSON server configのMTP drafter設定で有効にする。context length、KV cache量子化、`temperature`、`top_p`、`top_k`、reasoning/thinking設定を環境に合わせて調整する。

## 変更履歴

- 2026-12-31: 初回登録
