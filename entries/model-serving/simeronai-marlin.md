---
name: "Marlin"
genre: "model-serving"
url: "https://github.com/simeronAI/marlin"
repo: "simeronAI/marlin"
license: "unknown"
stars: 353
language: "Python"
created: "2026-12-24"
updated: "2026-12-30"
forks: 12
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 4163
archived: false
flags: ["unverified"]
risk_notes: "速度・ベンチマーク値はREADME記載の作者報告であり、独立検証済みではない。README添付本文が途中で終わっており、依存関係や実行条件の全記述は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/TiagerBao/status/2138229925920530911"]
fetched_at: "2026-12-30T14:58:31.905890+00:00"
---

# Marlin

## 出来ること

- Marlinは、再帰的なKVメモリを用いる言語モデル向けの公式PyTorchライブラリ、評価スイート、オープンウェイトモデル群。READMEにはMarlin-4B、Marlin-9B、Marlin-4B-Doryが掲載され、Ollamaおよびllama.cppでの利用手順も案内されている。

## 目的・背景

- 「Marlin: Recurrent KV Memory for Looped Language Models」の実装・評価・モデルをまとめたリポジトリ。READMEは追加パラメータなしの設計や評価結果を説明しているが、性能値は作者側の報告として記載する。

## 依存関係

- READMEの確認できた範囲では、PyTorchライブラリであることと、Ollama・llama.cppの利用例を確認。依存パッケージ一覧は添付本文で確認できない。

## 実行条件

- READMEの例ではMarlin-4BをOllamaで実行するコマンドを掲載。Apple M4 Maxでの速度は作者報告。対応OSや必要なハードウェアの一般条件は、確認できた本文範囲では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のOllama実行例：`ollama run hf.co/SimeronAI/Marlin-4B --hidethinking`。

## 変更履歴

- 2026-12-30: 初回登録
