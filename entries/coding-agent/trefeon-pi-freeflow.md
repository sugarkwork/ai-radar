---
name: "pi-freeflow"
genre: "coding-agent"
url: "https://github.com/trefeon/pi-freeflow"
repo: "trefeon/pi-freeflow"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は30以上の無料モデルと主張するが、READMEの見出しは28 verified free models（動的に発見されるZenとKiloのモデルを加える）で、表では28+と説明している。投稿文の数え方とREADME記載の内訳・動的検出分の対応は確定できない。 投稿文は「30以上の無料モデル」とする一方、READMEは「28+ free models」とし、内訳をOpenCode Zen 9、KiloCode Gateway 10、Cline 1、OVHcloud 8と記載しています。READMEではZenとKiloの動的検出分もあると説明していますが、投稿文のモデル数との一致は確認できません。無料枠の継続性、各提供元の利用上限、アカウントやカードの要否は、添付READMEだけでは確認できません。"
stars: 172
forks: 25
open_issues: 2
size_kb: 3341
language: "TypeScript"
created: "2026-08-24"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 39
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130195885929669104"]
fetched_at: "2027-01-02T05:36:30.545458+00:00"
---

# pi-freeflow

## 出来ること

- PiおよびOh My Pi向け拡張として、READMEに記載された無料モデル群を選択し、モデル名の短縮エイリアスや対応モデルのeffort指定を使えます。ローカルの共有プロキシ、ログ、ツール呼び出し診断、任意のリレー設定、ZenとKiloのモデル一覧の動的検出にも対応するとREADMEは説明しています。READMEのモデル数は「28+」で、ZenとKiloの動的検出モデルを加える説明があります。

## 目的・背景

- READMEは、モデル一覧、リレープロキシ、ログを提供し、推論や正規化、プロバイダーの挙動はホストのpi-aiが担う構成と説明しています。

## 依存関係

- READMEではPiまたはOh My Piの拡張として利用するとしています。OpenCode Zenの無料モデルにはBun 1.1以降が必要で、READMEによればBunがある場合は自動的に利用されます。他のプロバイダーにはBunは不要と記載されています。

## 実行条件

- READMEに記載された対応ホストはPiとOh My Piです。GitHub Releaseのtarballを取得して展開し、Piでは「pi install ./package」、Oh My Piでは「omp plugin install ./package」で導入する手順が示されています。グローバル導入では展開したtarballをnpmまたはBunでインストールします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、GitHub Releasesからpi-freeflow.tgzを取得して展開し、利用するホストに合わせて「pi install ./package」または「omp plugin install ./package」を実行します。起動後、Piでは「/model」からfreeflowを選びます。

## 変更履歴

- 2027-01-02: 初回登録
