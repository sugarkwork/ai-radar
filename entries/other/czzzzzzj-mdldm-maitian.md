---
name: "麦田（麦田发布助手と連携する自媒体向け配信・分析ワークスペース）"
genre: "other"
url: "https://github.com/CzzzzzzJ/mdldm-maitian"
repo: "CzzzzzzJ/mdldm-maitian"
license: "MIT"
stars: 3268
language: "C"
created: "2026-11-14"
updated: "2026-12-17"
forks: 752
open_issues: 4
commits_30d: 61
commit_cadence: "daily"
commits_90d: 100
size_kb: 10282
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は作者の説明であり、実用性や再現性は未確認（unverified）。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/czzzzzzJ_/status/2122267555133821359"]
fetched_at: "2026-12-21T20:58:10.624993+00:00"
---

# 麦田（麦田发布助手と連携する自媒体向け配信・分析ワークスペース）

## 出来ること

- 公式READMEの説明では、複数の動画配信プラットフォーム向けの配信計画、投稿フォームへの入力、投稿後のリンク取得、視聴・反応・フォロワー数の収集、ダッシュボード表示、通知に対応する。国内プラットフォームではフォーム入力後に停止し、利用者が公開操作を行う設計とされる。自社サイトを接続するコンバージョン機能も記載されている。これらはREADMEに記載された機能で、独立実測ではない。

## 目的・背景

- 作者は、複数プラットフォームへの投稿作業と投稿後の数値確認をまとめるため、自身が使っていたワークスペースを公開したと説明している。

## 依存関係

- README記載の基本要件はNode.js 22.5以上とGoogle Chrome。手動インストールではmacOSが必要とされ、Windows向け手順も別途掲載されている。オプションとしてNAS、Feishuのグループボット、cloudflaredが挙げられている。

## 実行条件

- READMEでは、常時稼働するMacまたはWindows PCで、各プラットフォームにログイン済みの専用Chromeを使う構成を説明している。macOSのワンライン導入例は `bash -c "$(curl -fsSL https://raw.githubusercontent.com/CzzzzzzJ/mdldm-maitian/main/scripts/install.sh)"`。手動導入では `git clone https://github.com/CzzzzzzJ/mdldm-maitian.git && cd mdldm-maitian` の後、`node src/demo.mjs`、`node src/init.mjs`、ログイン後に `node src/hub.mjs doctor` を実行する例がある。WindowsはREADME掲載のPowerShellインストーラー手順を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例: リポジトリをcloneしてディレクトリへ移動し、`node src/demo.mjs` でデモを起動、`node src/init.mjs` で環境確認・設定生成・起動設定を行う。専用Chromeで各プラットフォームにログインした後、`node src/hub.mjs doctor` でログイン状態とアップロード画面を確認する。配信ワークフローは、公開素材から `publish.json` を用意し、`hub plan` で計画に登録、`hub run` で各フォームへ入力する。国内プラットフォームは利用者自身が最後の公開操作を行うとREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
