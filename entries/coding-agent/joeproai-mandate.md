---
name: "Mandate"
genre: "coding-agent"
url: "https://github.com/JoeProAI/mandate"
flags: ["unverified"]
risk_notes: "提供されたREADME本文はResults節の途中で切れているため、完全な導入手順や依存関係の詳細は確認できていません。README記載のベンチマーク・効果は作者の報告で、独立実測ではありません。"
repo: "JoeProAI/mandate"
stars: 12
forks: 1
open_issues: 3
size_kb: 3938
language: "Python"
created: "2026-11-10"
updated: "2026-11-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 16
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2125076982295650787"]
fetched_at: "2026-12-27T21:30:46.746140+00:00"
---

# Mandate

## 出来ること

- Hermesのcronジョブごとに実行内容からポリシーを作成し、人が承認した後、ポリシー外の呼び出しをツール実行前にブロックする。逸脱した呼び出しは確認・ポリシー拡張のためのdrift inboxに記録される。

## 目的・背景

- 無人cronジョブに広いツール権限を与える状況に対し、ジョブ単位で許可範囲を制限する目的のHermesプラグイン。作者は、観測された実行からポリシーを作り、人が承認して適用する仕組みと説明している。

## 依存関係

- Hermes上で動作するプラグイン。READMEには`make prove`がHermesをインストールして検証・テスト・実Hermes cronシナリオを実行するとあるが、提供本文では完全な依存関係一覧を確認できない。

## 実行条件

- READMEはHermes v0.23.0およびv0.23.1での`make prove`所要時間を記載している。実行環境の詳細や導入に必要な条件は、提供された本文の範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文の範囲では、インストールから設定までの完全な手順を確認できない。READMEは`make prove`で検証を実行し、`make bench`で記録済みトラフィックを再生できると説明している。

## 変更履歴

- 2026-12-27: 初回登録
