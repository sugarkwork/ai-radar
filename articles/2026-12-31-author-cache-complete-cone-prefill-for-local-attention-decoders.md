---
name: "Cache Complete Cone Prefill for Local-Attention Decoders"
genre: "article"
url: "https://arxiv.org/abs/2612.50232"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "unverified。論文記載の理論的保証とベンチマーク結果は独立に再現確認していない。浮動小数点実行での誤差上限は未導出と論文に記載されている。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138966826486771739"]
fetched_at: "2027-01-01T13:37:50.815767+00:00"
---

# Cache Complete Cone Prefill for Local-Attention Decoders

## テーマ

- Local-attention decoderのprompt prefillで、次tokenのlogitsと後続デコードに必要なcache stateから依存関係を逆向きにたどり、必要な計算だけを実行するCache Complete Cone Prefill（C3P）。

## 著者の主張

- 論文は、C3Pが学習・calibrationなしで元の重みとnative decoding interfaceを保ち、実数演算では要求されたlogitsと継続用stateをdense prefillと同じにすると主張する。A100上のBF16 Mistral-7Bでは、final-layer slicingを含むFlashAttention-2 baselineに対してprefill latencyを最大10.6%削減し、vLLM内でも効果があったと報告。これらは著者らの理論・評価結果であり、独立実測ではない。

## 裏取り・注意点

- arXiv本文の手順は、要求logitsと継続stateをtargetsにし、その祖先依存を後ろ向きに閉包してconeを求め、元の演算で必要箇所を実行してnative stateを設定するもの。論文は理論的なexactnessを実数演算に限定し、浮動小数点での丸め誤差評価は今後の課題としている。実装・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv一次資料: https://arxiv.org/abs/2612.50232

## 変更履歴

- 2027-01-01: 初回登録
