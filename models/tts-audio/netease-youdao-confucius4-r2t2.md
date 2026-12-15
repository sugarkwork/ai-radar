---
name: "Confucius4-R2T2"
genre: "tts-audio"
url: "https://huggingface.co/netease-youdao/Confucius4-R2T2"
model: "netease-youdao/Confucius4-R2T2"
license: "other"
flags: ["unverified"]
risk_notes: "モデル重みはコードと別のNetEase Model Use License Agreementで提供される。利用条件の詳細はこの確認では精査していない。"
downloads: 33913
likes: 494
created: "2026-09-10"
updated: "2026-11-06"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120488222471987353"]
fetched_at: "2026-12-15T08:01:10Z"
---

# Confucius4-R2T2

## 出来ること

- 公式モデルカードによると、中国語・英語を主対象とするストリーミング音声認識モデル。認識結果の確定済み接頭辞を後から書き換えない方式と、80 ms〜2 sのデコードチャンクを説明している。作者はリアルタイム字幕や後続処理でテキスト修正によるちらつきを減らせると述べているが、ここでは独立実測として扱わない。

## 目的・背景

- 公式説明では、出力のたびに認識テキストが改訂されると、そのテキストを使う後続処理のやり直しや誤動作につながり得ることを背景としている。Qwen3-ASR-1.7Bを中国語・英語の音声1,500時間で追加学習し、Longest Stable Prefix学習を用いたと説明している。

## 収録ファイル

- Hugging Face上の対象リポジトリはvLLM向けの標準チェックポイント。公式カードはllama.cpp向けGGUFチェックポイントを別リポジトリとして案内しているが、この候補の配布物には含めない。コードはApache License 2.0、モデル重みはNetEase Model Use License Agreementと記載されている。

## 実行条件

- 公式手順はPython 3.10以上に対応し、Python 3.12をテスト対象としている。vLLM利用時はCUDAとPyTorchの互換性確認が必要。カードにはCUDA対応Docker手順もある。GPU・メモリ等の必要量はここで確認した記載からは確定できない。

対応言語: 音声認識の主対象は中国語・英語。カード記載の交差言語評価には日本語を含む10言語があり、18評価セットで報告されている。（出典: https://huggingface.co/netease-youdao/Confucius4-R2T2）
日本語対応: 日本語は追加学習の対象言語ではなく、公式カードの交差言語評価にJapanese: FLEURSの結果が掲載されている。（出典: https://huggingface.co/netease-youdao/Confucius4-R2T2）

## 使い方

- 公式モデルカードの例では、まず公式GitHubをcloneし、CondaまたはuvでPython環境を作成して`pip install -e .`または`uv pip install -e .`を実行する。音声ファイルを指定して`./run_example.sh /path/to/audio.wav --model_path netease-youdao/Confucius4-R2T2 --infer_mode stream_vllm --language Chinese --chunk_size_ms 160`で推論する例がある。初回実行時にHugging Faceからチェックポイントを取得する。カード記載の手順であり、この確認では実行していない。

## 変更履歴

- 2026-12-15: 初回登録
