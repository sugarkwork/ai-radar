---
name: "strata-jbench: Strata 0.2.32 の GSQ-RCO K-quant ベンチマーク（RTX 5090）"
genre: "link-inspiration"
url: "https://jun76.github.io/strata-jbench/snapshots/plain/rtx5090-128g/2026-12-16-kquants/?env=rtx5090-128g#tab-t1"
pricing: "free"
pricing_detail: "公開ベンチマーク結果ページ。料金の記載なし。"
signup_required: false
flags: ["unverified"]
risk_notes: "測定は作者のRTX 5090環境における報告であり、他環境での再現性や独立検証は未確認。掲載ページにはRTX 5070環境の表示も含まれるため、比較時は環境切替と対象条件を確認すること。"
type: "link"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133193908083716208"]
fetched_at: "2026-12-25T20:00:45Z"
---

# strata-jbench: Strata 0.2.32 の GSQ-RCO K-quant ベンチマーク（RTX 5090）

## 目的

- ローカルLLM推論エンジンStrataで、Qwen4-35B-A3BのGSQ-RCO K-quant 4種を同一環境・条件で測ったベンチマーク結果を参照する。

## 何ができるか

- RTX 5090・128 GB RAM環境で、Strata 0.2.32（Qwen4 engine 0.1.81）を使ったTier 1、2、3、4aの176ケースを確認できる。Tier 1はdecode/prefill速度、Tier 2はStrata standard-v1、Tier 3は推論と3DボクセルアートのHTML生成、Tier 4aはコンテキスト確保の影響を扱う。各ケースは3回測定し、ページ上の値は中央値、細線は3回の範囲と説明されている。ケース一覧・CSV・実行記録へのリンクもある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- ページの閲覧に関する料金情報は記載されていない。

## 登録の要否

- ページ上で結果を閲覧でき、登録を求める記載は確認できなかった。

## 変更履歴

- 2026-12-25: 初回登録
