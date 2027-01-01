---
name: "HISPAT"
genre: "other"
url: "https://github.com/kazuwai1/HISPAT"
repo: "kazuwai1/HISPAT"
license: "unknown"
language: "unknown"
flags: ["unverified"]
risk_notes: "README記載の機能・適用手順は独立に実機検証されていません。GitHub API上のライセンス情報は不明です。 GitHub APIでライセンスを確認できていません。"
stars: 4
forks: 0
open_issues: 0
size_kb: 23
created: "2025-10-04"
updated: "2026-11-29"
archived: false
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/kazuwai1/status/2126134188516819293"]
fetched_at: "2026-12-31T22:43:51.922837+00:00"
---

# HISPAT

## 出来ること

- HUMAN ver3.01以降に付属するHISTORY.X Ver1.10向けに、Emacs系・tcsh系のキー操作やファイル名補完を追加・変更するパッチ。Ver1.10+7ではカーソル位置の文字交換（CTRL+T）と、ディレクトリ名補完後に付ける区切り文字を切り替える機能（起動オプション /pb、/ps、/p または ESC+_）が記載されています。

## 目的・背景

- READMEによると、HISTORY.X Ver1.10でファイル名補間などが追加された一方、キーバインド変更ができなかったため、作者が逆アセンブルしてキー割り当てを変更したものです。

## 依存関係

- README記載の適用には、対象となるオリジナルのHISTORY.XとBUP.Xコマンドが必要です。KEY.HISを同梱版に差し替える手順も案内されています。

## 実行条件

- パッチ対象はHUMAN ver3.01以降に付属するHISTORY.X Ver1.10（28,382 bytes、1993-02-25記載）です。別バージョンへの適用可否はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アーカイブ内のHISTORY.BFDを、BUP.XコマンドでオリジナルのHISTORY.Xにパッチ適用します。必要に応じて、同梱のKEY.HISをオリジナルと差し替えます。補完したディレクトリ内の候補を続けて補完するには、CTRL+I（TAB）でディレクトリを補完し、未バインドのコントロールキー（例：CTRL+J）を入力してから、再度CTRL+Iを入力します。補完先の一覧表示は同様に未バインドキーを挟んでCTRL+Dを入力します。

## 変更履歴

- 2027-01-01: 初回登録
