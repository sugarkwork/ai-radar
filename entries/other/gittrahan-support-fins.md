---
name: "Support Fins"
genre: "other"
url: "https://github.com/gittrahan/support-fins"
repo: "gittrahan/support-fins"
license: "MIT"
stars: 1212
language: "JavaScript"
created: "2026-07-25"
updated: "2026-12-24"
forks: 170
open_issues: 22
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 24924
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・検証状況・強度に関する記述は作者による説明で、独立した実機検証ではない。特に「最大約3倍強い」という記述の条件や再現性はREADME内で確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2135847094523252792"]
fetched_at: "2026-12-24T07:45:40.648413+00:00"
---

# Support Fins

## 出来ること

- STL、3MF、STEP、OBJを読み込み、モデルの向きを調整して、ブレークアウェイ式のサポートフィンを追加し、STLまたは3MFで出力するブラウザアプリ。READMEによると、向き候補の評価、オーバーハング検出、ベッド到達性の表示、Sway bracesなども備える。READMEはブラウザ内で処理し、アップロード・インストール・アカウントが不要と説明している。

## 目的・背景

- 作者は、スライサーのサポートでは表面に傷が付き、材料を使い、除去に手間がかかる場合があるため、モデルに一体化したフィンを使う設計意図を説明している。READMEには横向き・斜め向きの印刷が直立より最大約3倍強いという記載もあるが、測定条件は示されていないため作者の主張として扱う。

## 依存関係

- READMEに外部依存関係の一覧や必要なソフトウェアの記載はない。ブラウザで動作すると説明されている。

## 実行条件

- printfins.comで利用するブラウザアプリ。READMEでは、何もアップロードせず、インストールやアカウントも不要と説明されている。対応ブラウザや最低バージョンはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. STL、3MF、STEPまたはOBJを読み込む。2. モデルを回転して印刷方向を選ぶ。3. 必要に応じて荷重方向を指定し、向きの評価やサポート表示を確認する。4. フィンを追加してSTLまたは3MFで出力する。異なるサポート材料を割り当てる場合は、README記載の3MF compatibilityと材料分割設定を使い、スライサー上で材料を割り当てる。READMEはノズル幅などの注意表示をスライサーのプレビューで確認するよう案内している。

## 変更履歴

- 2026-12-24: 初回登録
