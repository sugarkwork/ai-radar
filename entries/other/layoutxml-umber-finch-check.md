---
name: "Umber-Finch-check"
genre: "other"
url: "https://github.com/LayoutXML/Umber-Finch-check"
flags: ["unverified"]
risk_notes: "ライセンスは不明。作者による判定根拠は主に旧macOS版のコード読解に基づき、旧アプリを実行して記録の生成を観察したものではない。Windows・Linux版の対象コードは作者自身が読んでおらず、判定の実用性や再現性は独立検証していない。 GitHub APIでライセンスを確認できていません。"
repo: "LayoutXML/Umber-Finch-check"
stars: 338
forks: 13
open_issues: 3
size_kb: 206
language: "Python"
created: "2026-12-28"
updated: "2026-12-29"
archived: false
license: "unknown"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/KOF97AI/status/2137844746743865628"]
fetched_at: "2026-12-29T15:12:42.157399+00:00"
---

# Umber-Finch-check

## 出来ること

- 作者によると、Claude Desktopのローカル記録とログを読み、Umber Finchの痕跡がないか、処理開始・有効化・レポート受理のどの段階まで進んだかを表示する。対象バージョンのログと時刻も示す。痕跡が見つからなくても、ログのローテーションや記録の削除があるため、実行されなかった証明にはならない。レポートの内容も分からない。

## 目的・背景

- READMEは、Claude Desktopに含まれていたと報告されたデバイスチェックについて、自分のコンピューターに残る記録を調べる用途を説明している。作者は対象となる旧macOS版のコードを読んで記録の意味を推定したとしている。ターミナルのClaude Codeのみを使っている場合は、このスクリプトの調査対象ではない。

## 依存関係

- READMEはPython 3.9以降を指定している。

## 実行条件

- READMEにはmacOS、Windows、LinuxのClaude Desktopデータ保存先が記載されている。作者は自身で実行したのはMacのみで、WindowsとLinuxでの実行は他の利用者から報告されたと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのumber_finch_check.pyを入手し、内容を読んだうえでPython 3.9以降を使い `python3 umber_finch_check.py` を実行する。READMEによると、スクリプトはファイルを読み取るのみでネットワークを使用しない。結果を公開する場合はパスからユーザー名を除き、鍵やアカウントIDのハッシュを含みうる記録ファイル自体は投稿しない。

## 変更履歴

- 2026-12-29: 初回登録
