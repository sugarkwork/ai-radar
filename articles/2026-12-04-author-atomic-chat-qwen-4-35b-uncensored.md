---
name: "Atomic Chat: Qwen 4 35B Uncensoredをローカルで動かす手順"
genre: "article"
url: "https://atomic.chat/blog/guides/how-to-run-qwen-4-35b-uncensored-locally"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "記事中の性能・拒否率・品質比較はAtomic Chatによる報告であり、独立検証ではない。特に「品質が15〜20%向上」という元投稿の主張はこの記事で裏付けられていない。記事は編集済みモデルの画像入力も未テストとしている。"
type: "article"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/NFT_Chen/status/2129108823323644062"]
fetched_at: "2026-12-06T01:36:22.583364+00:00"
---

# Atomic Chat: Qwen 4 35B Uncensoredをローカルで動かす手順

## テーマ

- Atomic Chatが公開した、Qwen 4 35B Uncensored（同社によるQwen4-35B-A3Bの編集版）をGGUFでローカル実行するガイド。Atomic Chatアプリまたはllama.cppを使う手順と、利用可能メモリに応じた量子化版の選び方を説明している。

## 著者の主張

- 記事の著者は、編集版の拒否率や元モデルとの一致率を同社のテスト結果として報告している。これは著者による測定の記述であり、独立した実測結果ではない。元投稿にある「出力品質が15〜20%向上」という主張は、この記事の説明や比較結果からは確認できない。

## 裏取り・注意点

- 記事には実行手順がある。Atomic ChatではModels Hubから「AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF」を選び、利用可能メモリに応じた量子化版をダウンロードする。llama.cppでは記事記載のコマンドでGGUFをロードし、8Kコンテキストから開始する例が示されている。記事は、24GB GPU向けにAD-IQ4_XS、32GB Mac向けにAD-IQ3_Sを推奨し、実行条件としてllama.cppの版やコンテキスト長にも触れている。提示された必要メモリ、性能、品質、拒否率は著者の説明・測定として扱う。実環境での動作や投稿者の品質向上率は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Atomic Chatのガイド（公開日: 2026-12-04）: https://atomic.chat/blog/guides/how-to-run-qwen-4-35b-uncensored-locally
配布元のGGUF README: https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF/blob/main/README.md

## 変更履歴

- 2026-12-06: 初回登録
