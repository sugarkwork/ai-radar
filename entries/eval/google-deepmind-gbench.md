---
name: "gBench"
genre: "eval"
url: "https://github.com/google-deepmind/gbench"
repo: "google-deepmind/gbench"
license: "Apache-2.0"
stars: 361
language: "Python"
created: "2026-10-30"
updated: "2026-12-27"
forks: 67
open_issues: 17
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14906
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はGolden Setを16件と説明しているが、公式READMEでは合計49件で、16件はAPI契約トラック、33件は能力トラックとされる。 投稿の「86套学术基准」という固定件数は確認できたREADME本文では裏付けられない。投稿の「Golden Set 16項」は全体件数ではなく、README上のAPI契約トラック16件を指す。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2124952632980840798"]
fetched_at: "2026-12-27T16:46:09.256325+00:00"
---

# gBench

## 出来ること

- LLM/VLMのサービング性能とモデル能力を評価する。READMEでは能力評価を学術・領域別評価、Golden Setスモークテスト、エージェント品質評価の3層として説明している。Golden Setは合計49件で、能力トラック33件とAPI契約トラック16件。OpenAI互換の/v1サーバーをリモート指定でき、READMEにはvLLMとOllamaで検証したとの記載がある。

## 目的・背景

- オープンな大規模言語モデルと視覚言語モデルについて、実行ハードウェア上のサービング性能とモデル能力を同じ評価スイートで測るためのツール。READMEは反復測定、ストレス試験、投機的デコーディング評価なども機能として挙げている。

## 依存関係

- READMEでは、リモート評価にOpenAI互換の/v1サーバーを利用でき、vLLMとOllamaで検証したと説明している。ローカル方式ではgBenchがvLLMサーバーを起動・停止する。詳細な依存パッケージや各評価スイート固有の要件は、確認できたREADME本文だけでは特定できない。

## 実行条件

- READMEで確認できる方式は、OpenAI互換の/v1エンドポイントを指定するリモート方式と、ローカルvLLMサーバー方式。評価スイートごとに追加条件が異なる。確認できたREADME本文には具体的なPythonバージョンやOS要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿者は `pip install gbench`、OpenAI互換エンドポイントの起動、`gbench --golden-only --remote-endpoint <URL>` の実行を案内している。README本文では `--remote-endpoint <URL>/v1` と `--golden-only` を確認できるが、pipパッケージ名と投稿の一行コマンド全体は確認できた範囲では照合できていない。

## 変更履歴

- 2026-12-27: 初回登録
