---
name: "Should you always turn on KV-cache quantization?"
genre: "model-serving"
url: "https://medium.com/@sardorrazikov/should-you-always-turn-on-kv-cache-quantization-0721bf63d9ab"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "精度・収容数・スループットの数値は著者による測定報告で、独立実測ではない。主な比較はMI300XとQwen2.5系に限られ、記事中でも4-bit評価の一部はオフライン評価と記載。記事が案内するvLLM PR #67789は確認時点で未マージ。適用するvLLM版・モデル・負荷条件で結果が変わる可能性がある。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SardorRazi99093/status/2130879618622329328"]
fetched_at: "2026-12-28T05:09:49.296156+00:00"
---

# Should you always turn on KV-cache quantization?

## テーマ

- AMD MI300X上でのvLLM KVキャッシュ量子化を、単発リクエストではなく同時リクエスト負荷下で調べる著者記事。fp8・4-bitとbf16を比較し、精度、長文脈リクエストの収容数、負荷時の挙動を扱う。

## 著者の主張

- 著者は、Qwen2.5とLongBenchを用いたMI300X測定で、fp8 KVにより32k-tokenリクエストの収容数が約2倍、修正適用後の4-bitでは最大約2.7倍になり、fp8では負荷時スループットが15.5%増えたと報告する。これらは著者の測定結果であり、他環境での再現や一般的な性能保証を示すものではない。記事は、fp8のlayer 0をbf16に保つ設定、ROCmでのattention backend切り替え、prefix caching時の4-bit不具合への修正適用などを挙げる。

## 裏取り・注意点

- 記事の著者が案内するkvquant READMEには、ベンチマークの対象・条件、再現用スクリプト、量子化の品質スイープ例が記載されている。vLLM PR #70169はROCmのUltraQuant自動backend選択修正としてマージ済み。記事が挙げる#67789は確認時点でopenで、TurboQuant/UltraQuantのcached-KV prefill経路に関する修正提案。したがって、記事の各修正が現在の利用版に含まれるかはバージョンごとに確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文には、同じプロンプトでbf16と量子化設定を複数の同時実行数・prefix caching有効条件で比較し、単独では正答する質問を長い別リクエストやcache hitと同時に実行して応答差を調べる手順がある。著者はチェック用スクリプトを約5分で実行できると述べ、kvquantのbench/mi300x-2026-11/servecheckを案内している。手順と所要時間は記事・著者の記載に基づき、ここでは実用性・再現性を独立確認していない。

## 変更履歴

- 2026-12-28: 初回登録
