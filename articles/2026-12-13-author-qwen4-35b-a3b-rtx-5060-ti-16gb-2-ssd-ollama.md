---
name: "Qwen4-35B-A3BをRTX 5060 Ti 16GB×2で動かす実測と、SSD初期化・Ollamaモデル移行手順"
genre: "article"
url: "https://x.com/Phantom_202601/status/2132006399488253965"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "実測は著者の環境（Windows、RTX 5060 Ti 16GB×2、Ollama 0.40.22）で各プロンプト1回の簡易測定。独立した再現確認はない。SSD初期化は選択したディスクのデータを消去し得るため、記事もディスク番号と容量の確認を案内している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132006399488253965"]
fetched_at: "2026-12-27T03:29:31.037391+00:00"
---

# Qwen4-35B-A3BをRTX 5060 Ti 16GB×2で動かす実測と、SSD初期化・Ollamaモデル移行手順

## テーマ

- Qwen4-35B-A3BをOllamaで実行した著者の環境・測定結果と、増設SSDの初期化、Ollamaのモデル置き場をHDDからSSDへ移す手順をまとめた記事。

## 著者の主張

- 著者はWindows、RTX 5060 Ti 16GB×2、RAM 64GB、Ollama 0.40.22で、モデルが22GB・100% GPUとして表示され、生成速度が51.3〜84.4 tok/sだったと報告。文脈8Kと32Kで大きな速度差はなかったとしている。SSDはディスクの管理からGPTで初期化し、NTFSのシンプルボリュームを作成。モデル移行はOllamaを終了してrobocopyでコピーし、OLLAMA_MODELSを新しいパスに変更して再起動する手順を記載している。

## 裏取り・注意点

- 記事本文には測定条件、機材、移行コマンドと確認手順が記載されている。速度・VRAM等は著者による測定報告で、独立実測ではない。各プロンプト1回の簡易測定であり、思考モード、64K以上の文脈、1 GPUでの比較、品質評価は未実施と記事に明記。SSD初期化では別ディスクを選ぶとデータが消える可能性があり、ディスク番号と容量の確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者本人の記事: https://make-profit.net/2026/12/13/genai-lab-192-qwen4-35b-a3b-on-rtx-5060-ti-16gb-x2-ollama-0-40-22-all-layers-on-gpu-22gb-51-84-tok-s-8k-32k-same-speed-plus-2tb-nvme-raw-init-and-moving-ollama-models-off-hdd-dec-2026/

## 変更履歴

- 2026-12-27: 初回登録
