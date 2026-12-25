---
name: "Hybrid CLS-v2"
genre: "model-serving"
url: "https://github.com/Symbolia-Assurance/hybrid-cls-v2"
repo: "Symbolia-Assurance/hybrid-cls-v2"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEのベンチマーク値と効果は作者による報告で、独立検証は確認できていません。投稿の「誰でもローカルで実行」という主張について、READMEが示す実測環境は48 GB NVIDIA L40Sであり、16 GB端末での実行結果は確認できません。 GitHub APIでライセンスを確認できていません。"
stars: 730
forks: 67
open_issues: 2
size_kb: 11954
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
archived: false
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BJeremijenko/status/2136287489811992845"]
fetched_at: "2026-12-25T16:21:18.143269+00:00"
---

# Hybrid CLS-v2

## 出来ること

- READMEは、長文脈LLMのKV-cacheを固定サイズのserving stateに置き換えるPyTorch実装と、任意のpure-std Rust実装を説明しています。`intrinsic`モードは確率分布に基づくneural salience選択、`hybrid`モードは任意の決定的extractorも利用する構成です。

## 目的・背景

- READMEによると、通常のKV-cacheに伴うコンテキスト長に比例したメモリ増加を抑え、長文脈LLMのserving stateを一定サイズにすることを目指しています。README記載の性能値は作者のベンチマーク報告です。

## 依存関係

- READMEにはPyTorch 2.2以上、Python 3.10以上とあります。Rust実装はpure-stdと記載されています。READMEの記述範囲では、その他の依存パッケージや任意プラグインの具体的な導入手順は確認できません。

## 実行条件

- READMEに記載された実測環境は、単一の48 GB NVIDIA L40S GPU上のQwen4-35B-A3Bです。16 GB端末での実行可能性は、このREADMEにある実測結果からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEには実行コマンドを含む導入手順がありません。

## 変更履歴

- 2026-12-25: 初回登録
