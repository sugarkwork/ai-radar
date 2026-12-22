---
name: "CS 329Z Learning Wiki"
genre: "link-inspiration"
url: "https://github.com/bohr109/cs329z-learning-notes"
repo: "bohr109/cs329z-learning-notes"
license: "CC-BY-4.0"
stars: 816
language: "JavaScript"
created: "2026-09-24"
updated: "2026-12-20"
forks: 69
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 49452
archived: false
flags: ["unverified"]
risk_notes: "スタンフォードとは非公式で、講義資料へのリンクと投稿者の実践記録を含むコミュニティWiki。記載された実行例や観察結果は独立検証していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135302322234560599"]
fetched_at: "2026-12-22T20:34:13.426987+00:00"
---

# CS 329Z Learning Wiki

## 出来ること

- AIエージェントに関する講義ガイド17本と、構築・テスト・デバッグの実践ノート60本超を読める。初学者向けの学習経路として、講義1のエージェントループを読み、ツールが新情報を返した後に次を誰が決めるか考える手順を案内する。小型モデルが2つのツールを呼ぶ記録例や、AIアシスタントと一緒に教材を読むプロンプトも掲載。これらの内容・例はREADMEの説明に基づき、個別の実行結果は独立確認していない。

## 目的・背景

- スタンフォードCS 329Zの内容を学びやすい経路にまとめた非公式のコミュニティWiki。READMEは、受講者でない人やエージェント未経験者も学習を始められるとしている。スタンフォードとの提携を示すものではない。

## 依存関係

- リポジトリを読むだけなら追加のインストールは不要。READMEによると、最初のエージェント例を実行する場合もPythonパッケージは不要。

## 実行条件

- 学習教材はリポジトリ内のMarkdown等を読む。AIアシスタントを使う学習方法では、リポジトリのファイルを読めるアシスタントが必要。例の実行環境やモデル要件の詳細は、提示されたREADMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `lectures/01-introduction-to-agentic-systems.md` のエージェントループ節を読む。2. ツールが新しい情報を返した後に次の動作を誰が決めるか、コードが自動で担える手順は何かを考える。3. `examples/first-agent/README.md` の記録例を読む。記録では同じ誤った呼び出しをプログラムが4回拒否した後、モデルが正しい呼び出しを行ったとREADMEは説明している。

## 変更履歴

- 2026-12-22: 初回登録
