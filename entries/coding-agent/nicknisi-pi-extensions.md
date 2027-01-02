---
name: "Nick Nisi's pi extensions"
genre: "coding-agent"
url: "https://github.com/nicknisi/pi-extensions"
repo: "nicknisi/pi-extensions"
license: "MIT"
stars: 66
language: "TypeScript"
created: "2026-08-06"
updated: "2026-12-26"
forks: 15
open_issues: 3
commits_30d: 51
commit_cadence: "daily"
commits_90d: 100
size_kb: 4330
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは途中で終わっているため、記載のないパッケージや機能、依存関係・実行条件の詳細は未確認。投稿にある30超の拡張という説明も、このREADME部分だけでは確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130195885929669104"]
fetched_at: "2027-01-02T05:38:07.046842+00:00"
---

# Nick Nisi's pi extensions

## 出来ること

- pi向けの独立して導入できる拡張を提供する。READMEには、複数モデルの回答を並列生成して統合するllm-council、メインの会話コンテキストを汚さずに使うサイドチャネルLLMチャットのbtw、条件成立まで作業を続ける/goalと、タイマーでプロンプトを再実行する/loopを備えたorchestrateなどが記載されている。

## 目的・背景

- 必要な拡張だけを個別に導入できるpi拡張集。READMEでは、各packages配下のパッケージを自己完結したpi拡張または共有ライブラリとして説明している。

## 依存関係

- READMEはpnpmモノレポと説明している。個々の拡張の依存関係は、添付READMEの範囲では確認できない。

## 実行条件

- README記載の導入方法は、リポジトリをローカルにcloneし、pi installにローカルのパッケージパスを渡す方法。各パッケージの必要環境や対応バージョンは添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをローカルにcloneし、利用したいパッケージを指定して `pi install ~/Developer/pi-extensions/packages/composer` のように実行する。相対パスも指定できる。

## 変更履歴

- 2027-01-02: 初回登録
