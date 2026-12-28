---
name: "KLab-ASR v1.0"
genre: "other"
url: "https://huggingface.co/TUT-SLP-lab/KLab-ASR-v1.0"
model: "TUT-SLP-lab/KLab-ASR-v1.0"
license: "cc-by-nc-4.0"
downloads: 319
likes: 4
created: "2026-11-28"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "速度・精度はモデルカード記載の評価結果で、独立実測ではない。ライセンスはCC BY-NC 4.0で、カードには非商用の研究目的に限ると記載。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Muramasa_2/status/2131009138167869932"]
fetched_at: "2026-12-28T01:06:31Z"
---

# KLab-ASR v1.0

## 出来ること

- 日本語音声を漢字かな交じり文に書き起こす音声認識モデル。モデルカードにはFastConformer-CTC、約0.6Bパラメータと記載されています。

## 目的・背景

- 投稿者はHaasより高速で、性能もわずかに良い日本語音声認識モデルとして公開し、学習は継続中と説明しています。モデルカードの比較値は配布者による評価報告です。

## 収録ファイル

- モデルファイル `KLab-ASR-v1.0.nemo` として取得する方法がモデルカードに記載されています。配布ページのFilesから内容を確認できます。

## 実行条件

- 入力は16 kHzモノラル音声。長い音声（目安30秒超）は分割して入力するよう記載されています。利用例はNVIDIA NeMoを使う方法と、作者のGitHubで公開された高速推論コードを使う方法です。高速推論の例はbf16 GPUを想定。カードに記載の評価環境はNVIDIA RTX 6000 Ada 1枚です。

対応言語: 音声入力の対応言語として日本語を記載。出力は漢字かな交じり文。（出典: https://huggingface.co/TUT-SLP-lab/KLab-ASR-v1.0）
日本語対応: 日本語音声の認識に対応。16 kHzモノラル入力。（出典: https://huggingface.co/TUT-SLP-lab/KLab-ASR-v1.0）

## 使い方

- NeMoでは `ASRModel.from_pretrained("TUT-SLP-lab/KLab-ASR-v1.0")` を呼び、`transcribe(["file.wav"])` で認識します。カードには高速推論用リポジトリをcloneして `uv sync` 後、`uv run klab-asr a.wav b.flac` を実行する例も掲載されています。

## 変更履歴

- 2026-12-28: 初回登録
