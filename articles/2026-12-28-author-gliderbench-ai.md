---
name: "GliderBench：AIエージェントのグライダー設計ベンチマーク"
genre: "eval"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yvmyaq/releasing_my_new_benchmark_glider_bench/"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "投稿者は現行v4に地面効果がなく、追加はv5で行い再評価が必要とコメントしている。GitHub READMEはBenchmark 4と記載しているが、地面効果の実装有無はREADMEから確認できない。投稿者が示したモデル別飛行距離や実行回数は独立検証されていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137785187928772850"]
fetched_at: "2027-01-01T08:35:01.662975+00:00"
---

# GliderBench：AIエージェントのグライダー設計ベンチマーク

## テーマ

- AIエージェントがグライダー設計を作成し、物理シミュレーターで飛行距離を評価するベンチマーク。投稿者は、設計ファイルを編集しながら練習飛行とテレメトリ確認を行い、提出設計を複数の風条件で採点する仕組みとして紹介している。

## 著者の主張

- 投稿者によると、各エージェントには設計ファイル、シミュレーター、練習飛行の機会が与えられ、提出後に複数の風条件で評価される。投稿ではDeepSeek Flashの飛行距離例や、複数モデルでの実行回数も報告されているが、これらは投稿者の報告であり独立実測ではない。

## 裏取り・注意点

- 公式READMEで、Python 3.11とuvを使う最初の実行例、設計検証・飛行・評価のCLIコマンド、テレメトリCSVの確認方法を確認できる。READMEは得点がシミュレーション飛行の結果であること、比較条件をバージョン・クラス・開始条件・予算・評価分割ごとに揃えることを説明している。READMEの現行記載はBenchmark 4。投稿者はコメントで現行v4には地面効果がなく、v5で追加するなら旧結果を再実行する必要があると述べている。実機飛行の性能を示す資料ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://www.reddit.com/r/LocalLLaMA/comments/1yvmyaq/releasing_my_new_benchmark_glider_bench/
公式README: https://github.com/kkingsbe/glider-bench

## 変更履歴

- 2027-01-01: 初回登録
