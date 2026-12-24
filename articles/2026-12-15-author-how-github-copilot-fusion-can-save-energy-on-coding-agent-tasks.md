---
name: "How GitHub Copilot Fusion can save energy on coding agent tasks"
genre: "eval"
url: "https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "エネルギー値は実機の電力テレメトリによる直接測定ではなく、トークン使用量とモデル・データセンター条件の仮定に基づく推定。GitHubの分析結果であり、独立した再現実験としては確認していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/stretchcloud/status/2136114680129376582"]
fetched_at: "2026-12-24T18:48:50.492184+00:00"
---

# How GitHub Copilot Fusion can save energy on coding agent tasks

## テーマ

- Copilot Fusionによるコーディングエージェントのモデル選択・オーケストレーションと、Terminal-Bench 4.1における試行あたりの推定エネルギー比較。

## 著者の主張

- GitHubの著者らは、Copilot Fusion MaxがTerminal-Bench 4.1でrunner-upより試行あたり推定エネルギーを41%少なく使い、成功試行率も高かったと報告。効率的なモデルが下書きを作り、別モデルが受理または強いモデルへの再試行を判断するcascadeなど、タスクに応じてモデルを選び分ける仕組みを説明している。

## 裏取り・注意点

- 記事によると、66タスクを各構成5回、計330試行で評価し、失敗試行も費用・推定エネルギーの平均に含めた。Fusion Maxは235/330試行成功、平均6.02ドル・推定471 Wh/試行、比較対象は217/330試行成功、14.30ドル・推定800 Wh/試行。エネルギーはトークン量と代表的なモデル・サービング条件から推定され、直接の電力計測ではない。推定値は条件やモデル対応付けの仮定に左右され、記事の結果は独立実測では未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GitHub公式記事。比較条件・結果・推定手法を記事内で確認。

## 変更履歴

- 2026-12-24: 初回登録
