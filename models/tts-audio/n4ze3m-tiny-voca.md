---
name: "tiny-voca"
genre: "tts-audio"
url: "https://huggingface.co/n4ze3m/tiny-voca"
model: "n4ze3m/tiny-voca"
license: "apache-2.0"
downloads: 44631
likes: 326
created: "2026-11-14"
updated: "2026-11-20"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122193699304022187"]
fetched_at: "2026-12-21T14:48:32Z"
---

# tiny-voca

## 出来ること

- 英語テキストから24 kHzのモノラル音声を生成する。F2（女性声）とM2（男性声）の2種類を選択できる。PyTorch、ONNX Runtime、ブラウザ向けの実装が公開されている。音声クローニングとストリーミングには非対応。出典 https://huggingface.co/n4ze3m/tiny-voca 、https://github.com/n4ze3m/tiny-voca

## 目的・背景

- 作者はCPUやブラウザでの音声合成を想定し、波形生成部を含む約453万パラメータのモデルを公開している。合成音声約17.6時間で学習したと説明。4 CPUスレッドで実時間の約70倍という速度は作者の報告で、独立実測は未確認。評価用文数は少なく、正式な聴取試験は未実施と記載されている。出典 https://huggingface.co/n4ze3m/tiny-voca

## 収録ファイル

- モデルカードにはtiny-voca.pt（18.2 MB）、onnx/model.onnx（21.4 MB）、config.json、phonemizer/、samples/が掲載されている。重みはApache-2.0。音素変換用データには個別のライセンスがある。出典 https://huggingface.co/n4ze3m/tiny-voca

## 実行条件

- 公式READMEのPython手順ではGit、Python、pip、Hugging Face CLIのhfを使用し、DIZIONE_DATAに音素変換データの場所を指定する。READMEの環境変数設定例はbash形式。Windows固有の動作条件とPythonの最低バージョンはREADMEの該当手順では明示されていない。出典 https://github.com/n4ze3m/tiny-voca

対応言語: 対象モデルの音声合成は英語のみ。F2とM2は米国英語。日本語対応を掲げる派生モデルは別配布物。（出典: https://huggingface.co/n4ze3m/tiny-voca）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順。以下はbash向け。

```bash
git clone https://github.com/n4ze3m/tiny-voca.git
cd tiny-voca
pip install -e ".[own]"
hf download n4ze3m/tiny-voca --local-dir weights
export DIZIONE_DATA=weights/phonemizer
python -m tiny_voca.infer --checkpoint weights/tiny-voca.pt --voice F2 --text "Hello! This is tiny voca." --output hello.wav
```
声はF2またはM2を指定する。長文は文ごとに生成して結合するとREADMEに記載。配布コードの実行は行っていない。出典 https://github.com/n4ze3m/tiny-voca

## 変更履歴

- 2026-12-22: 初回登録
