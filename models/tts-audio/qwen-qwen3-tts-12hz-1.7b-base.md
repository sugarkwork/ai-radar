---
name: "Qwen3-TTS-12Hz-1.7B-Base"
genre: "tts-audio"
url: "https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base"
model: "Qwen/Qwen3-TTS-12Hz-1.7B-Base"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の「32GBメモリのMac / 16GB VRAMのPC」という推奨構成は、このモデル固有の公式要件として確認できず、実行条件は不明。公式READMEのPython 3.12環境とFlashAttention 2は導入例・推奨で、必要条件や記載構成での動作を保証するものではない。"
downloads: 4642601
likes: 664
created: "2026-01-21"
updated: "2026-01-23"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:33:07.995089+00:00"
---

# Qwen3-TTS-12Hz-1.7B-Base

## 出来ること

- Qwen公式は本モデルを、入力音声を基にした短時間の音声クローンに対応するBaseモデルとして掲載し、ファインチューニングにも利用できると説明しています。モデルカードの例では参照音声とその書き起こしを渡して音声を生成します。機能説明は配布者による記載です。

## 目的・背景

- Qwen3-TTSシリーズの12Hz系1.7Bパラメータモデルです。音声合成・クローン用途向けの重みがHugging Faceで配布されています。

## 収録ファイル

- モデル重みと関連ファイルはHugging Faceのモデルページで公開されています。利用時に必要なファイルの範囲や、ローカル保存後の容量要件はここでは断定しません。

## 実行条件

- 公式READMEにはPython 3.12の分離環境を作成し、PyPIからqwen-ttsを導入する手順があります。FlashAttention 2はGPUメモリ削減のための推奨として記載され、対応ハードウェアとtorch.float16またはtorch.bfloat16でのロードが条件です。モデル固有の最小RAM・VRAMやMac構成での互換性は公式資料で確認できませんでした。

対応言語: 音声生成の対応言語として中国語、英語、日本語、韓国語、ドイツ語、フランス語、ロシア語、ポルトガル語、スペイン語、イタリア語を公式表が列挙。（出典: https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base）
日本語対応: 日本語は音声生成の対応言語一覧に含まれる。（出典: https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base）

## 使い方

- 公式例ではQwen3TTSModelを読み込み、Baseモデルの音声クローン生成関数に参照音声と書き起こしを渡します。重みはHugging FaceのモデルIDまたはダウンロード済みローカルディレクトリで指定できます。モデルカードまたはREADMEのコード例を参照してください。

## 変更履歴

- 2026-12-27: 初回登録
