---
name: "BetelgeuseでInkling 2 MiniをRTX 3060上で動かした報告"
genre: "article"
url: "https://reddit.com/r/LocalLLaMA/comments/1y67qpu/inkling_2_mini_running_at_3136_toks_aggregate"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "速度・性能値は投稿者による単一環境での報告で、独立実測ではない。記事はBetelgeuse v0.7.0について述べる一方、現在の公式READMEは後続版を案内しており、現行版への適用条件は記事から確定できない。投稿者はWindows 11でも試せると返信しているが、現在のREADMEではInklingのネイティブ実行はLinux CUDA SM86限定とされるため、記事の結果はLinux環境の報告として扱う。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2126575323806347541"]
fetched_at: "2027-01-02T14:24:01.706538+00:00"
---

# BetelgeuseでInkling 2 MiniをRTX 3060上で動かした報告

## テーマ

- Betelgeuse v0.7.0でInkling 2 Miniをネイティブ実行したという投稿者の技術報告。RTX 3060 12GB、Intel i5-12400、16GBシングルチャネルDDR4、Linuxを使用し、元のNVFP4/MXFP8/BF16チェックポイントを追加量子化せず、専門家スキップや投機的デコードなしで実行したとしている。

## 著者の主張

- 投稿者は、512トークン生成の5課題で45.27 tok/sの中央値、16,338トークンの未キャッシュ入力でprefill 1,232.8 tok/s・生成42.03 tok/sを報告。prefill用の一時ワークスペースとバッチ処理、Ampere向けNVFP4/MXFP8カーネル、fused GQA、GPU側greedy sampling、decayed-LFU eviction、段階的PCIe転送、コンテキストを考慮したexpert配置も実装したと述べる。さらに、rank-512 FP8 latent KVによる圧縮実験では16K・64Kで各5件、128Kで4件のneedle検索に成功したと報告する一方、CISAとの組み合わせは検索に失敗し未公開としている。これらは投稿者の説明・測定値であり、独立検証結果ではない。

## 裏取り・注意点

- 公式GitHub READMEではBetelgeuseをllama.cppベースのC++推論エンジンと説明し、Inkling 2 Miniの元チェックポイントを変換・追加量子化なしで扱うこと、ネイティブ実行はLinux CUDA SM86限定であることを記載している。READMEは現在の後続版の案内で、投稿のv0.7.0当時の仕様や投稿者の速度を独立に検証する資料ではない。記事中のCISA併用試作は投稿者自身が検索不具合を報告しており、未完成として区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit記事: https://reddit.com/r/LocalLLaMA/comments/1y67qpu/inkling_2_mini_running_at_3136_toks_aggregate
公式README: https://github.com/Betelgeuse-AI/Betelgeuse

## 変更履歴

- 2027-01-02: 初回登録
