---
name: "ComfyUI-Reverb-TTS"
genre: "tts-audio"
url: "https://github.com/Wolfricbr/ComfyUI-Reverb-TTS"
repo: "Wolfricbr/ComfyUI-Reverb-TTS"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-11-20"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 43
size_kb: 129
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順は作者による説明で、独立した動作確認や再現性は未確認です。モデル重みとHiggs Audio V2 tokenizer/codecは別途手動で用意する必要があります。Python依存関係が他のComfyUIカスタムノードと競合する可能性がREADMEに記載されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2123939059861184547"]
fetched_at: "2026-12-26T05:57:24.331258+00:00"
---

# ComfyUI-Reverb-TTS

## 出来ること

- READMEは、ComfyUI上でReverb-TTSのFP32/FP16/INT8/INT4重みをローカル読み込みし、テキストから音声を生成してPCM 24-bit、PCM 16-bitまたはfloatのWAVへ保存できると説明しています。参照音声とその正確な書き起こしを使った音声複製、ローカルのプリセット音声、`.npz`形式のカスタム音声プロファイル保存・選択にも対応するとしています。

## 目的・背景

- 作者はこれを公式Software Mansionリリースではないコミュニティ製の実験的なComfyUI連携（v0.3.9）と説明しています。声プロファイルの`.npz`はReverb-TTSの`Voice`シリアライズ専用で、他のTTSモデルの音声ファイルとは互換でないとREADMEにあります。

## 依存関係

- READMEによると、ComfyUIと公式`reverb-tts==1.0.0`パッケージに対応するPython環境、対応するPyTorch環境、Reverb-TTSの重み、Higgs Audio V2 tokenizer/codecの重みが必要です。重みは自動ダウンロードされず、手動で配置します。依存パッケージの導入が共有Python依存関係を変更し、他のカスタムノードと競合する場合があるとして、導入前に変更内容を確認するよう記載されています。

## 実行条件

- READMEはCUDA GPUを推奨し、CPU/CUDA選択が可能と説明しています。Windows portable ComfyUI用の依存関係確認・導入例、モデル重みの配置先と探索先、必要ファイルを示しています。生成設定の`language`として`pt`, `en`, `es`, `fr`, `de`, `it`, `pl`を列挙しています。日本語対応の記載は確認できません。

対応言語: READMEは生成設定のlanguageとしてpt, en, es, fr, de, it, plを列挙。日本語の扱いはREADMEに記載なし。（出典: https://github.com/Wolfricbr/ComfyUI-Reverb-TTS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリを`ComfyUI/custom_nodes`へ配置し、ComfyUIと同じPython実行環境で依存関係を確認・導入してComfyUIを再起動する流れです。続けてReverb-TTSのモデル・tokenizerファイルとHiggs Audio V2 tokenizer/codecを指定先へ手動配置し、ComfyUIでモデルを選択します。ワークフロー例を開き、最初の確認にはローカルプリセット音声を使う手順が案内されています。

## 変更履歴

- 2026-12-26: 初回登録
