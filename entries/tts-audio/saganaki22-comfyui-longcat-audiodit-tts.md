---
name: "ComfyUI-LongCat-AudioDIT-TTS"
genre: "tts-audio"
url: "https://github.com/Saganaki22/ComfyUI-LongCat-AudioDIT-TTS"
repo: "Saganaki22/ComfyUI-LongCat-AudioDIT-TTS"
license: "MIT"
stars: 145
language: "Python"
created: "2026-03-30"
updated: "2026-12-30"
forks: 15
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 8096
archived: false
flags: ["unverified"]
risk_notes: "READMEにない日本語対応やvoice designの可否は不明。音声生成の独立した実機確認は行っていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/SlipperyGem/status/2138514276013036028"]
fetched_at: "2026-12-31T15:58:56.134255+00:00"
---

# ComfyUI-LongCat-AudioDIT-TTS

## 出来ること

- READMEによると、ComfyUIで英語または中国語の音声をモノラル24 kHzで生成できる。AudioDiT2のTTS・音声クローン、2〜10話者の対話生成に対応し、従来のAudioDiT用ノードも含む。音声クローンでは参照音声とその書き起こしを入力する。

## 目的・背景

- LongCat AudioDiTおよびAudioDiT2をComfyUIのカスタムノードとして利用するためのリポジトリ。既存ワークフローのノードIDを維持するとREADMEに記載されている。

## 依存関係

- READMEでは、現在のComfyUIに含まれるPython、PyTorch、Transformers、tokenizer、音声関連パッケージを利用し、追加のpip installは不要としている。ネイティブINT8には、int8_tensorwiseとConvRotをサポートするComfyUIおよびComfy Kitchenが必要。対応機能がない場合はBF16を選ぶ手順が示されている。

## 実行条件

- ComfyUI環境が必要。モデルはBF16またはINT8 ConvRotのチェックポイントから選ぶ。INT8は対応環境が必要で、READMEはCPUではテスト済みビルドでINT8計算が無効になる場合に重みを必要に応じてdequantizeすると説明している。選択したAudioDiT2モデルファイルは最大7.67 GBと記載されている。

対応言語: READMEが生成対象として明記する自然言語は英語と中国語。対象モデルはLongCat AudioDiT／AudioDiT2で、記載されたComfyUIノードを使用する。（出典: https://github.com/Saganaki22/ComfyUI-LongCat-AudioDIT-TTS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI ManagerでLongCat-AudioDiTを探して導入するか、ComfyUI/custom_nodesで `git clone https://github.com/Saganaki22/ComfyUI-LongCat-AudioDIT-TTS.git` を実行して再起動する。AudioDiT2ではNARワークフローを開くか、Load ModelからTTS & Voice Clone、Preview Audioの順に接続する。モデルを選び、必要ならdownload_if_missingを有効にする。テキストだけなら参照入力を空にし、音声クローンでは3〜8秒程度の明瞭な参照音声と一致する書き起こしを入力する。

## 変更履歴

- 2026-12-31: 初回登録
