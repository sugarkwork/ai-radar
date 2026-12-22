---
name: "Kyrone"
genre: "eval"
url: "https://github.com/kyronelabs/kyrone"
repo: "kyronelabs/kyrone"
license: "MIT"
stars: 52
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 5808
archived: false
flags: ["unverified"]
risk_notes: "統計判定はモデル差の確定的な証明ではない。READMEはコントラクトが未監査と明記している。記事記載の手順・効果および実用性は独立検証していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135190799608582447"]
fetched_at: "2026-12-22T04:03:20.603766+00:00"
---

# Kyrone

## 出来ること

- 公式READMEによると、Kyroneは第三者AI APIとモデル提供元の参照APIに同じプローブを送り、応答を統計的に比較して判定をRobinhood Chainに記録する。CLIの `kyrone verify` はEpochBookからプローブセットのハッシュを取得し、公開されたセットのkeccak256を再計算して、実行されたテストが事前コミットされたものか確認する。READMEは、判定はオフチェーンで計算され、生データは公開されると説明している。

## 目的・背景

- 第三者AI APIが支払ったモデル以外のモデルを返していないかを調べることを目的とする、とREADMEは説明している。README記載の判定は統計的比較であり、モデル同一性を確定的に証明するものではない。

## 依存関係

- READMEの実行手順ではnpmを使い、コントラクトをコンパイルする場合はchainディレクトリでHardhatを使う。実際のチェックを実行するにはOpenRouter APIキーを設定するとREADMEにある。

## 実行条件

- READMEは `npm install` と `(cd chain && npm install && npx hardhat compile)`、必要に応じて `.env.example` を `.env` にコピーしてOpenRouterキーを設定し、`npm start` を実行する手順を示す。実際のAPIチェックではアクセスを通常の利用者と同様に購入すると説明されている。Node.jsのバージョン等の詳細な要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語がプローブ対象または対応言語であるかはREADMEに記載がなく不明。（出典: https://github.com/kyronelabs/kyrone）

## 最短手順

- epochの検証CLIを使う場合、README記載の手順は `npm i -g kyrone-cli` の後に `kyrone verify` を実行すること。状態表示は `kyrone status`。READMEによると、verifyはRobinhood ChainのEpochBookからプローブセットのハッシュを取得し、公開セットのハッシュを再計算する。

## 変更履歴

- 2026-12-22: 初回登録
