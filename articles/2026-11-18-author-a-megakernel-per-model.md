---
name: "A Megakernel per Model"
genre: "article"
url: "https://dangxingyu.github.io/megakernel/"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "性能値と監査結果は著者の報告で、この記事について独立した再現確認はできていない。実用・再現性は未確認。一次記事は今回の取得環境で直接開けず、公開日は著者リポジトリのREADMEにある記事への言及と、記事のミラー表示を照合した。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2125075877201633701"]
fetched_at: "2026-12-27T21:23:31.128003+00:00"
---

# A Megakernel per Model

## テーマ

- モデルのcheckpointとGPUに合わせたLLM推論用megakernelの設計・最適化、および汎用推論エンジンとの評価。

## 著者の主張

- Xingyu Dangは、coding agentにモデル・GPUごとのmegakernelを作らせ、推論エンジンとして評価したと説明している。記事では、decode全体をGPU上で実行する構成、ベンチマーク条件、エージェントによる最適化の進め方を述べ、vLLMやSGLangとの性能比較も報告している。速度や監査に関する数値は著者の報告である。

## 裏取り・注意点

- 記事は作者本人の技術記事で、設計・評価の手順を含む。作者のGitHub READMEでも記事を「A Megakernel per Model」として案内し、コードリポジトリを別に示している。今回、一次記事のページは直接取得できなかったため、公開日は記事のミラー表示とREADMEの公開告知を照合した。性能値の独立再現は未確認であり、記事記載の条件・結果として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人の記事: https://dangxingyu.github.io/megakernel/
作者の公式リポジトリREADME（記事とコード配布先の区別、記事の告知）: https://github.com/dangxingyu/megakernel-zoo

## 変更履歴

- 2026-12-27: 初回登録
