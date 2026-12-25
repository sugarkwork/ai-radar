---
name: "Optimizing DeepSeek-V4.1-Flash on H200 with SGLang PD Disaggregation — Part II"
genre: "model-serving"
url: "https://www.lmsys.org/blog/2026-12-23-deepseek-v41-flash-h200-1p1d"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "Sections 2–7は実験的ビルドを使い、記事記載時点で複数の変更が未統合。再現には該当する固定リビジョンと対応フラグが必要で、SGLang mainだけでは全構成を再現できない。以前のリビジョンを再現する場合、ベンチマークスクリプトは再現ブランチから別途取得する必要がある。独立した実機再現は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/OLDPANN/status/2136492694105211087"]
fetched_at: "2026-12-25T23:44:15.617137+00:00"
---

# Optimizing DeepSeek-V4.1-Flash on H200 with SGLang PD Disaggregation — Part II

## テーマ

- DeepSeek-V4.1-Flashを8基のNVIDIA H200とSGLangで動かし、Prefill 4基・Decode 4基に分けた1P1D構成を最適化する技術記事。Prefill末尾のCUDA Graph、Decode IndexerのFP8化とキー再利用、MegaMoE、MegaMHC、MegaGate、ホスト間KV転送の重ね合わせ、MXFP4モデルのexpert load balancingを扱う。

## 著者の主張

- Ant International AI Infra Teamの著者らは、キャッシュヒット率0.93の4ワークロードで、最終構成の平均E2E遅延が基準構成より21.05–24.12%減少したと報告。共有prefix 61,440 tokens・並行数32では3,882.58 msから2,976.02 msへ23.35%減少。個別比較では、FP8 Indexerは並行数8でE2Eが0.96%増加、MegaMHC構成のGSM8Kは基準96.82%に対して96.51%。別の2ホスト・並行数96のAgentX replayでは、PD coordinationにより中央値TTFTがengine optimizations構成から9.36%減ったと報告している。これらは記事著者らの測定報告であり、独立実測ではない。

## 裏取り・注意点

- 記事には固定コミット、Prefill/Decodeの起動コマンド、Router起動例、generated-shared-prefixベンチマーク例、キャッシュflushのHTTP 200確認、GSM8K評価コマンドがある。例では共有prefix 61,440 tokens、suffix 4,096 tokens、出力512 tokens、並行数24、seed 61506を指定する。記事は0.93の比較について、各run前後に両workerをflushし、4回のflush成功を確認する手順を記載。0.50/0.70の過去比較ではSections 3–5のwarm-up cacheが残っていたと明記し、0.93の制御済み比較と区別している。実験ブランチや未統合変更を含むため、記事記載の固定リビジョンと設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [LMSYS Org: Optimizing DeepSeek-V4.1-Flash on H200 with SGLang PD Disaggregation — Part II](https://www.lmsys.org/blog/2026-12-23-deepseek-v41-flash-h200-1p1d)

## 変更履歴

- 2026-12-25: 初回登録
