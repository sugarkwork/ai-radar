---
name: "一个字的一生（The Life of a Character）"
genre: "other"
url: "https://github.com/han-dh/yigezi"
repo: "han-dh/yigezi"
license: "MIT"
stars: 155
language: "HTML"
created: "2026-10-13"
updated: "2026-12-23"
forks: 28
open_issues: 2
commits_30d: 29
commit_cadence: "daily"
commits_90d: 43
size_kb: 23402
archived: false
flags: ["unverified"]
risk_notes: "古音の一部データは出典サイトが再配布許諾を明示しておらず、再配布前に確認するようREADMEに記載。データの第三者ライセンスはコードのMITライセンスと別に適用される。甲骨文は既释字のみ、中古音・上古音には未収録字や多音字の制約がある。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Chenfacai0/status/2126343037542691159"]
fetched_at: "2027-01-01T19:22:39.832376+00:00"
---

# 一个字的一生（The Life of a Character）

## 出来ること

- 漢字を入力すると、甲骨文・小篆・繁体字・簡体字の字形と年代、現代拼音・中古音・上古音の構擬、説文解字の原文、同声符の字族を一頁で参照できる。単字JPG画像、字形変化GIF、複数字の一括出力に対応するとREADMEに記載。宣紙・碑拓・藏经の3配色がある。

## 目的・背景

- 一字の字形・音・意味・字族をまとめて調べられるようにする漢字学習・参照ツール。READMEでは、字形データの照合、字形生成・認識の評価、古音と諧声関係の研究、字形の教育・可視化への利用例を挙げている。

## 依存関係

- READMEの技術説明では、単一HTMLページで、フレームワークや依存ライブラリを使わない。データとフォントは外部ディレクトリに置かれ、オフライン利用ではindex.html、data/shuowen.json、seal-slices/、orac.woff2を同じディレクトリ構成で配置する。

## 実行条件

- READMEによると、オンライン版はブラウザーで開いて利用でき、ローカルでは必要ファイルを同じ構成で配置してindex.htmlを開く。ディレクトリ全体をオフライン利用できると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のオンラインデモを開き、URLの#z=江の「江」を調べたい漢字に置き換える。ローカル利用ではindex.html、data/shuowen.json、seal-slices/、orac.woff2を同じディレクトリ構成で用意してindex.htmlを開く。

## 変更履歴

- 2027-01-01: 初回登録
