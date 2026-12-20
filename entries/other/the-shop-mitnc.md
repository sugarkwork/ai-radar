---
name: "MIT + NO CLAUDE License (MITNC-1.0)"
genre: "other"
url: "https://github.com/the-shop/mitnc"
license: "unknown"
flags: ["unverified"]
risk_notes: "GitHub APIのライセンス判定はunknown。READMEでは独自ライセンスMITNC-1.0とされ、OSI Open SourceおよびFSF Free Softwareには該当しないと説明されている。法的な有効性や適用範囲は未確認。投稿にある別リポジトリのファイアウォール機能は本リポジトリの機能として確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "the-shop/mitnc"
stars: 11967
forks: 330
open_issues: 92
size_kb: 4
language: "unknown"
created: "2026-12-19"
updated: "2026-12-19"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/NFT_Chen/status/2134731939605336418"]
fetched_at: "2026-12-20T23:33:11.302183+00:00"
---

# MIT + NO CLAUDE License (MITNC-1.0)

## 出来ること

- MIT形式を基に、Anthropicとその関連組織・クローラー・学習評価パイプライン等を許諾対象から除外する独自ライセンスを自分の著作物に適用できる。READMEにはnpm、Cargo、Pythonのメタデータ設定例と、自前のサイト向けrobots.txt設定例もある。

## 目的・背景

- 作者はAnthropicの公開AI研究制限への対応として、コード、研究、文書等に独自の利用許諾条件を設ける目的を説明している。

## 依存関係

- ライセンス自体に実行時依存関係は記載されていない。READMEのコピー手順ではcurl、python3、mktemp、chmod、mvを使用する。

## 実行条件

- 著作権を保有するか再許諾の権限がある成果物に限り適用する。第三者の既存ライセンス表示は保持する。robots.txtの設定例は自分で管理するサイトや文書ホスト向けで、GitHub上のリポジトリには適用されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順に従いLICENSEを取得し、著作権表示を変更してリポジトリのルートに配置する。
2. npmではSEE LICENSE IN LICENSE、Cargoではlicense-file、PythonではLicenseRef-MITNC-1.0とlicense-filesを設定する。
3. 必要に応じてREADMEバッジや自前サイトのrobots.txtを追加する。

## 変更履歴

- 2026-12-20: 初回登録
