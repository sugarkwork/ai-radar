---
name: "RTX 4060 Ti 8GBでのQwen4-35B-A3B実行報告とRustingStrata・llama.cpp比較"
genre: "article"
url: "https://www.reddit.com/r/LocalLLM/comments/1ye9m29/rtx_4060_ti_8gb_32gb_ddr5_win11_qwen435ba3b_udiq4/"
published: "2026-12-06"
flags: ["unverified"]
risk_notes: "記載の構成・性能・長文脈時の挙動は投稿者の報告であり、独立に再現確認されていない。A/BではKV/cache設定やGPUメモリ割当が異なるため、数値をエンジン単体の性能差として扱えない。投稿者は64Kコンテキスト設定で動作したと述べる一方、提示された独立負荷試験の入力は最大49K tokensで、重負荷時の空きRAMは0.65GiBまで低下したと報告している。64K入力を実証した結果とは区別が必要。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/OLDPANN/status/2129904245260628319"]
fetched_at: "2026-12-08T15:33:15.530518+00:00"
---

# RTX 4060 Ti 8GBでのQwen4-35B-A3B実行報告とRustingStrata・llama.cpp比較

## テーマ

- Windows 11、RTX 4060 Ti 8GB、RAM 32GBの環境で、Qwen4-35B-A3B UD-IQ4_XSをRustingStrata 1.5.2とllama.cpp b13023で動かした投稿者の比較・調整報告。記事は設定例、性能測定、長文脈負荷試験、Qwen Codeでの作業例を掲載する。

## 著者の主張

- 投稿者は、4,096-token入力・128-token出力・単一並列度・3回のウォーム実行の中央値として、64K設定でRustingStrataがprefill 1,486 tok/s、decode 53.7 tok/s、llama.cppがprefill 537 tok/s、decode 44.7 tok/sだったと報告している。RustingStrataにはq8 KV/cache、llama.cppにはf16 KVと2,560 MiBのMoE cacheを使っており、同条件のエンジン単体比較ではないと記事内で説明している。RustingStrataの起動例として、記事はモデルの第1シャードを指定し、CUDA、ctx 65536、kv q8、parallel 1、threads 8、reasoning-effort low等を設定するコマンドを掲載している。長文脈試験では入力を最大49K tokensまで試し、重負荷時の空きRAMが0.65GiBになったと報告。これらは著者の報告であり、独立実測ではない。

## 裏取り・注意点

- 記事本文を確認し、投稿日時表示から公開日を確認した。記事中には具体的な手順・設定・コマンドがあるため、記事自体をナレッジ対象とする。投稿者の実測・性能評価と、独立に検証された事実は区別する。64Kは設定値として記載されているが、掲載された長文脈負荷試験の最大入力は49K tokensであり、64K入力の完走を示す結果としては扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（投稿本文・設定例・測定条件・測定結果）: https://www.reddit.com/r/LocalLLM/comments/1ye9m29/rtx_4060_ti_8gb_32gb_ddr5_win11_qwen435ba3b_udiq4/

## 変更履歴

- 2026-12-08: 初回登録
