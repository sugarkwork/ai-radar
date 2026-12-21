---
name: "Ontology Anything"
genre: "rag"
url: "https://github.com/gogoymh/ontology-anything"
repo: "gogoymh/ontology-anything"
license: "Apache-2.0"
language: "Rust"
stars: 1555
created: "2026-12-06"
updated: "2026-12-20"
forks: 169
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 50363
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/EeAkkzdtv/status/2134537832010072125"]
fetched_at: "2026-12-21T00:05:22.848490+00:00"
---

# Ontology Anything

## 出来ること

- READMEによると、文書・画像・音声・動画や構造化データから、スキーマに沿ったエンティティと関係を抽出する。ページ、セル、行、時刻などの出典情報を保持し、引用を原資料で確認できないモデル出力は保留する。CSVなど一部の形式はモデル呼び出しなしで処理できる。実用性・再現性は独立に未確認（unverified）。

## 目的・背景

- RAGやエージェント向けに、散在する資料を出典付きの知識グラフへ変換する。著者は英語・韓国語の評価結果を掲載しているが、数値は著者の報告であり独立実測ではない。CLI、HTTP、gRPCの利用を説明している。

## 依存関係

- ソースからの導入にはCargoを使用する。動画処理にはPATH上のffmpegが必要。モデルを使う場合は、READMEではOpenAI互換サーバーやOpenRouterを案内している。

## 実行条件

- 表・コード・チャット・ログ・カレンダー・メディアタグの処理例はAPIキー不要。ローカルモデル利用時は --base-url を対応サーバーに指定する。OS別の対応条件は提示されたREADME範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。

```bash
cargo install --git https://github.com/gogoymh/ontology-anything
ontology-anything doctor
```

リポジトリのサンプルがある環境で次を実行する。

```bash
ontology-anything extract examples/team.csv --offline
ontology-anything extract examples/mixed/ --offline --merge -f mermaid
```

## 変更履歴

- 2026-12-21: 初回登録
