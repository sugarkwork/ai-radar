---
name: "GRH for Dirichlet L-functions, in Lean 4"
genre: "other"
url: "https://github.com/lsernau/grh-lean"
flags: ["unverified"]
risk_notes: "READMEはリーマン予想とディリクレL関数に対する一般化リーマン予想の証明と説明しているが、機械検査のみが行われ、数学者による全体の通読や論文はないとしている。証明の正しさは独立に確認していない。"
repo: "lsernau/grh-lean"
stars: 1401
forks: 186
open_issues: 14
size_kb: 11782
language: "Lean"
created: "2026-11-25"
updated: "2026-11-25"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/NFT_Chen/status/2125793845694927182"]
fetched_at: "2026-12-29T23:53:06.508883+00:00"
---

# GRH for Dirichlet L-functions, in Lean 4

## 出来ること

- READMEによると、リーマン予想とディリクレL関数に対する一般化リーマン予想をLean 4で形式化した研究成果物。読みやすさを重視した版とコンパクト版があり、後者には同じ5定理が含まれると説明されている。

## 目的・背景

- Levent AlpögeとClaudeによる証明を基に、Anthropicの同僚およびClaudeとの共同作業で短縮した版と著者は説明している。研究成果物であり、保守やコントリビューションの受け付けは行っていない。

## 依存関係

- Lean v4.35.0と、コミット56a00585のMathlibを必要とする。

## 実行条件

- READMEによると、12コア・メモリ24 GBの環境でビルドに1〜2時間かかり、Mathlibのキャッシュがない場合はさらに約85分かかる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは各版を独立したLakeプロジェクトとして案内している。対象フォルダで `lake exe cache get`、`lake build`、`lake env lean scripts/PrintAxioms.lean` を順に実行する。

## 変更履歴

- 2026-12-30: 初回登録
