---
name: "Qwen3.8-27B-DSpine-b16-GGUF"
genre: "model-serving"
url: "https://huggingface.co/generalinference/Qwen3.8-27B-DSpine-b16-GGUF"
model: "generalinference/Qwen3.8-27B-DSpine-b16-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードのSGLang利用例とベンチマークは、配布GGUFを用いた実行結果であることを確認できない。llama.cppのDSpine対応PR #31941は確認時点でOpen。標準リリースでの対応は未確認。日本語の入力・出力性能は不明。"
downloads: 252
likes: 0
created: "2026-11-09"
updated: "2026-11-09"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122979006521672048"]
fetched_at: "2026-12-23T22:30:18Z"
---

# Qwen3.8-27B-DSpine-b16-GGUF

## 出来ること

- Qwen3.8-27B向けの投機的デコード用ドラフトモデル。モデルカードによると、5層のネットワークで16トークンのブロックを並列生成し、各層で隣接位置に先行位置の特徴を渡す。単独のチャットモデルとしての利用は想定されていない。

## 目的・背景

- 対象モデルの次トークン候補を先に生成し、対象モデル側で検証する際の逐次生成負荷の低減を狙う。配布ページにはSGLang 0.5.22、BF16、FlashAttention 3、並列度8での評価が掲載されている。速度や受理長はカード掲載者の報告であり、このGGUF版で同じ結果が得られる保証はない。

## 収録ファイル

- Qwen3.8-27B-DSpine-b16.gguf（配布ページ表示4.06 GB）。SHA256は68d2c0edf66541b16d3b03e594ab4adbd0630b08de3d4b3f63bc9f9b848791b2。モデルカードはREADME.md。

## 実行条件

- Qwen3.8-27Bの対象モデルとDSpine対応の推論実装が必要。カードの例はSGLang、BF16、FlashAttention 3、Triton、FlashInferを使用する。llama.cppのPR #31941にはdraft-dspine方式の実装が記載されている。必要VRAMの確定値、配布GGUFと各実装の互換性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページからGGUFを取得する。llama.cppではDSpine対応ビルドと対象モデルのGGUFを用意する。PR記載の例は llama-server -m Qwen3.8-27B.gguf -md Qwen3.8-27B-DSpine-b16.gguf --spec-type draft-dspine --spec-draft-n-max 15 --jinja を基に対象モデル名を合わせる。PRでは並列数に応じたdraft ubatch確保が必要で、対象ヘッドがCPU repackバッファにある場合は --no-repack が必要とされる。

## 変更履歴

- 2026-12-23: 初回登録
