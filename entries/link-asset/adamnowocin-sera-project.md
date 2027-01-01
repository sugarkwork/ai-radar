---
name: "sera-project"
genre: "link-asset"
url: "https://github.com/adamnowocin/sera-project"
repo: "adamnowocin/sera-project"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-28"
updated: "2026-12-29"
forks: 2
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 24
size_kb: 825064
archived: false
flags: ["unverified"]
risk_notes: "READMEはリポジトリ全体をMITライセンスと記載する一方、公開時にAI使用を明記するよう求めています。画像・動画・音声など各素材へのMIT適用範囲や、AI使用表示の条件の法的性質はREADMEだけでは明確でありません。素材ごとの再配布・商用利用条件も確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138847693103681761"]
fetched_at: "2027-01-01T13:14:54.504651+00:00"
---

# sera-project

## 出来ること

- READMEによると、SVG曲線で描かれたキャラクターと部屋をブラウザーで表示し、ポインター追従、ポーズ切り替え、部屋内の移動、休憩などを見せる。SVG素材には10種類のポーズ、119点の頭部画、部屋が含まれる。リポジトリにはWebページ、制作スクリプト、作例、制作資料も含まれる。

## 目的・背景

- 作者は、画像や映像をもとにキャラクターの線画・フラットカラー・影を曲線素材として構成し、ブラウザー上でポーズや動きを再生する制作例として公開している。READMEは各種トレースとのファイルサイズ・パス数の比較も掲載しているが、比較条件には入力画像サイズなどの差が記載されている。

## 依存関係

- WebページはHTML、CSS、JavaScriptとデータで構成され、READMEはライブラリなしと説明している。制作工程ではNanoBanana 3、Kling 4.5、ElevenLabs、Claude Codeを使用したと作者が記載。

## 実行条件

- README記載の起動方法は `cd web/sera` の後に `python3 -m http.server 8000` を実行し、ブラウザーでページを開くこと。Python 3の細かな版、対応OS、音声機能の実行条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: リポジトリのコードについて、GitHubはMIT Licenseと表示し、READMEの「Licence」欄もMITを示しています。第三者生成サービス由来の画像・映像・音声など個別素材への適用は確認できません。（出典: https://github.com/adamnowocin/sera-project）
商用利用: コードについてはMIT Licenseが示されています。READMEは、これらのファイルを使って作ったものを公開する場合にAI使用を記載するよう求めています（“please say”）。個別の画像・映像・音声素材の商用利用条件や素材の再配布条件は確認できません。（出典: https://github.com/adamnowocin/sera-project）
クレジット表記: READMEは、リポジトリ内ファイルを使って作ったものを公開する際、AIを使用したことを記載するよう求めています。指定のクレジット文言やMIT許諾文の同梱要件は、確認できたページ表示からは確定できません。（出典: https://github.com/adamnowocin/sera-project）
対応ファイル形式: READMEは、`svg`フォルダに完成した図案があると説明しています。ファイル一覧ページを取得できなかったため、拡張子・個別形式・対応バージョンは確認できません。（出典: https://github.com/adamnowocin/sera-project）

## 最短手順

- リポジトリを取得し、`cd web/sera`、`python3 -m http.server 8000` の順に実行してローカルHTTPサーバーを起動する。READMEにはWebページだけ取得するsparse checkoutコマンドも掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
