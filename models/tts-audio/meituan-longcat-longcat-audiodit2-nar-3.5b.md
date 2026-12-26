---
name: "LongCat-AudioDiT2-NAR-3.5B"
genre: "tts-audio"
url: "https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-NAR-3.5B"
license: "mit"
flags: ["unverified"]
risk_notes: "downloads=0は提示されたHugging Face API取得値だが、今回API応答を直接取得できず、モデルページにも「Downloads are not tracked for this model」と表示されているため、実ダウンロード数としては確認できない。"
model: "meituan-longcat/LongCat-AudioDiT2-NAR-3.5B"
downloads: 0
likes: 20
created: "2026-12-09"
updated: "2026-12-14"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/SlipperyGem/status/2132695830096404950"]
fetched_at: "2026-12-26T11:13:48+00:00"
---

# LongCat-AudioDiT2-NAR-3.5B

## 出来ること

- 公式READMEに、NAR 3.5Bモデルによるテキスト音声合成と、参照音声・参照文を使うvoice cloningのCLIおよびPython例がある。出力はモノラル24 kHz。README記載のベンチマークは作者側の評価結果で、独立測定ではない。

## 目的・背景

- 作者の説明では、LongCat-AudioDiT2はARおよびNAR拡散TTS向けの後学習手法で、少ステップ蒸留と強化学習を組み合わせる。対象リポジトリはNAR 3.5Bモデルを提供する。

## 収録ファイル

- Hugging FaceモデルページでNAR 3.5Bの重みを配布。`nft/`は16 denoising steps、`dmdr/`は2 denoising stepsの設定。作者のGitHubリポジトリには推論・学習コード、設定、参照音声などがある。

## 実行条件

- 公式READMEはPython 3.10以上とCUDAを使う例を案内し、`pyproject.toml`と`configs/`があるリポジトリのディレクトリから`python -m pip install .`で推論用に導入する手順を記載。Python API例ではモデルをCUDAへ移す。必要VRAM、対応GPUの範囲、CPU実行可否は資料に明記されていない。モデルページはMIT、作者リポジトリにもMITライセンス表示がある。

対応言語: 公式READMEのTTS例とSeedベンチマークで中国語・英語を確認。確認できた資料の範囲での記載であり、対応言語全体を示すものではない。（出典: https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-NAR-3.5B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのCLI例：`longcat-audiodit infer --model meituan-longcat/LongCat-AudioDiT2-NAR-3.5B --subfolder nft --text "雨停以后，我们沿着河边散步。" --output speech.wav`。voice cloningでは`--prompt-audio`に参照音声、`--prompt-text`にその音声の文を指定する。これは公式資料に記載された手順で、ここでは実行検証していない。

## 変更履歴

- 2026-12-26: 初回登録
