---
name: "Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch"
genre: "model-serving"
url: "https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch"
model: "uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "速度・拒否率・品質の数値は配布者が示した測定結果であり、独立検証は未確認。掲載コマンドはモデルカード記載の手順で、実用・再現性は未確認。"
downloads: 2082
likes: 0
created: "2026-12-21"
updated: "2026-12-22"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tetumemo/status/2135741024513479133"]
fetched_at: "2026-12-23T18:57:56Z"
---

# Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch

## 出来ること

- 配布者の説明では、MetaのMuse-Glimmer-1.5-30Bを基にしたExecuTorch形式のモデルで、テキスト・画像・動画の入力に対応し、DFlash-2による投機的デコードを利用できる。配布者は日英の通常応答・思考モードを掲げている。性能や拒否率についてカードに記載された数値は配布者の報告であり、独立測定ではない。

## 目的・背景

- 配布者はMetaのINT4およびNVFP4 QATチェックポイントを基に、拒否応答に関するアブレーションを適用した派生モデルとして公開している。元モデル側の公式GETTING_STARTEDはMuse-Glimmer 1.5をテキスト・画像・動画対応の30Bモデルと説明し、ExecuTorch形式の配布物をmuse-inference向けチェックポイントとして案内している。

## 収録ファイル

- モデルカードによると、Apple Silicon向けは `metal-int4-text-vision/`（17.95 GB）、NVIDIA Blackwell向けは `cuda-nvfp4-text-vision/`（約18 GB）および `cuda-int4-text-vision-sm120/`（約17 GB）。Mac用手順は `metal-int4-text-vision/*` を取得する。

## 実行条件

- モデルカード記載ではMacはApple Silicon、macOS 26.2以降、ユニファイドメモリ32 GB以上推奨。NVIDIA版はLinux上のBlackwell sm_120（RTX 5090 / RTX PRO 6000等）向け。Python 3.12の仮想環境を作り、`muse-inference` と `huggingface_hub` を導入する手順が示されている。

対応言語: 配布者は日本語・英語の通常応答および思考モードを説明。（出典: https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch）
日本語対応: 配布者の説明では日本語の通常応答・思考モードに対応。独立した言語対応評価は未確認。（出典: https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch）

## 使い方

- Macの例（モデルカード掲載手順）：
```sh
uv venv --python 3.12 .venv && source .venv/bin/activate
uv pip install muse-inference huggingface_hub
hf download uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-ExecuTorch \
  --include "metal-int4-text-vision/*" \
  --local-dir ./muse-abliterated
muse-inference serve \
  --model ./muse-abliterated/metal-int4-text-vision \
  --dflash-n-draft 15
```
カードは起動後の接続先として `http://127.0.0.1:8000/v1` を案内している。手順の実行・再現性は未確認。

## 変更履歴

- 2026-12-23: 初回登録
