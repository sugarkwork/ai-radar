---
name: "dsh-mindmap"
genre: "coding-agent"
url: "https://github.com/IsaacHuo/dsh-mindmap"
repo: "IsaacHuo/dsh-mindmap"
license: "MIT"
stars: 4
language: "TypeScript"
created: "2026-11-13"
updated: "2026-12-13"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 924
archived: false
flags: ["unverified"]
risk_notes: "READMEが宣言する対応環境はDSH >=0.2.2-rc.1 <0.3.0 とWeb GUI。文書は暗号化されないJSONとしてローカル保存されるため、READMEは秘密情報を保存しないよう案内している。機能・条件はREADMEの記載に基づき、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2124056130829848697"]
fetched_at: "2026-12-26T10:26:23.830292+00:00"
---

# dsh-mindmap

## 出来ること

- アウトラインとマインドマップを同じ文書で編集・表示できる。アウトラインは無制限の階層、キーボード操作、ドラッグによる並べ替え・階層変更、Markdown記法やチェックボックスに対応。マインドマップは折りたたみ、ズーム、パン、ノード編集に対応する。Markdown／OPMLを読み込み、Markdown／OPML／PNG／SVGを書き出せる。

## 目的・背景

- DeepSeek Harness（DSH）で、階層アウトラインを作成し、同一文書のマインドマップ表示へ切り替えて編集するためのプラグイン。

## 依存関係

- READMEでは追加サービス、アカウント、トークンが不要と説明。プラグインのクライアントはReactを同梱せず、DSHページが提供するReactを使用する。

## 実行条件

- DSH >=0.2.2-rc.1 <0.3.0 とWeb GUIが必要。READMEによるとDSHがインストール時とプロファイル起動時にバージョン条件を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DSHのターミナルで `dsh plugin --profile desktop add @huoweifang/dsh-mindmap` を実行し、DSHを再起動する。`desktop` は利用するプロファイル名に置き換える。サイドバーに「思维导图」が表示されたら文書を作成して使う。

## 変更履歴

- 2026-12-26: 初回登録
