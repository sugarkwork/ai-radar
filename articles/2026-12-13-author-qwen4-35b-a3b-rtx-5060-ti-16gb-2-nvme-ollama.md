---
name: "Qwen4-35B-A3BをRTX 5060 Ti 16GB×2で動かした記録と、NVMe初期化・Ollamaモデル移行手順"
genre: "article"
url: "https://make-profit.net/2026/12/13/genai-lab-192-qwen4-35b-a3b-on-rtx-5060-ti-16gb-x2-ollama-0-40-22-all-layers-on-gpu-22gb-51-84-tok-s-8k-32k-same-speed-plus-2tb-nvme-raw-init-and-moving-ollama-models-off-hdd-dec-2026/"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "Qwen4の速度・VRAM等の数値は著者による各プロンプト1回の簡易測定で、独立した再現確認はない。記事も思考モード有効時、64K以上の文脈、1 GPU指定での比較や品質評価は未実施としている。記事の手順・測定結果はunverified。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132006205552046206"]
fetched_at: "2026-12-27T03:36:46.674662+00:00"
---

# Qwen4-35B-A3BをRTX 5060 Ti 16GB×2で動かした記録と、NVMe初期化・Ollamaモデル移行手順

## テーマ

- Windows環境で2TB NVMeを初期化して利用可能にする手順、Ollamaのモデル保存先をHDDからSSDへ移す手順、およびRTX 5060 Ti 16GB×2でOllamaからQwen4-35B-A3Bを動かした著者の記録。

## 著者の主張

- 著者は、NVMeがエクスプローラーに表示されなかった原因は未初期化だったと報告。ディスクの管理でGPT初期化、新しいシンプルボリューム作成、NTFSクイックフォーマットを行ったとしている。Ollamaのモデル移行では、Ollamaを終了後、robocopyでモデルフォルダをコピーし、OLLAMA_MODELSを移行先に変更して再起動する手順を記載。Qwen4の測定については、Windows・i7-11700K・RAM 64GB・RTX 5060 Ti 16GB×2、Ollama 0.40.22で、APIのstream=false、think=false、num_predict=400、temperature=0.7、日本語プロンプト3種を各1回実行したと説明し、8K・32K文脈で51.3〜84.4 tok/s、ollama psで22GB・100% GPUと報告している。これらは記事著者の記述・測定値。

## 裏取り・注意点

- 記事本文に具体的な操作手順、robocopyコマンド、環境変数名、Ollama APIの測定条件が掲載されている。記事に記載された手順と数値は著者の報告として扱い、独立した実機再現や効果の検証は確認していない。速度は各プロンプト1回の簡易測定で、記事中でも思考モード有効時、64K以上、1 GPU指定との比較および品質評価は未実施とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日、操作手順、環境、測定条件と著者の報告）：https://make-profit.net/2026/12/13/genai-lab-192-qwen4-35b-a3b-on-rtx-5060-ti-16gb-x2-ollama-0-40-22-all-layers-on-gpu-22gb-51-84-tok-s-8k-32k-same-speed-plus-2tb-nvme-raw-init-and-moving-ollama-models-off-hdd-dec-2026/

## 変更履歴

- 2026-12-27: 初回登録
