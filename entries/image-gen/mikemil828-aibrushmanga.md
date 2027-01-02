---
name: "aibrushmanga"
genre: "image-gen"
url: "https://github.com/mikemil828/aibrushmanga"
repo: "mikemil828/aibrushmanga"
license: "AGPL-3.0"
stars: 119
language: "Python"
created: "2026-11-25"
updated: "2026-12-08"
forks: 11
open_issues: 1
commits_30d: 61
commit_cadence: "daily"
commits_90d: 100
size_kb: 129621
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2126525212187594962"]
fetched_at: "2027-01-02T08:26:44.803890+00:00"
---

# aibrushmanga

## 出来ること

- READMEによると、参照画像の解析・トレース、ペン線、スクリーントーン、ハッチング、集中線・効果線、コマ枠、吹き出し、キャプションなどをPythonから描画できます。描画呼び出しをジャーナルに記録し、画面サイズで作成したページを印刷向けに再生したり、描画過程を動画・GIFにしたりできます。参照画像のほか、座標からの作画機能も説明されています。

## 目的・背景

- 油絵エンジンaibrushのforkとして、元の油絵エンジンを維持しながら、漫画インク描画エンジンをmanga/に追加したとREADMEに記載されています。参照画像の形・素材・線を元に、ペンやトーン等を重ねる用途が想定されています。

## 依存関係

- README記載の主要要件はPython 3.10以上、NumPy、SciPy、Pillowです。インストール方法として `pip install -e .` または `pip install -r requirements.txt` が案内されています。

## 実行条件

- CLIは `manga <tool>` または `python3 -m manga.<tool>` で実行するとREADMEにあります。開発・テスト用依存関係は `pip install -e ".[dev]"` で導入する案内です。作者は、初回描画に20〜30分かかると投稿で述べていますが、READMEにその所要時間の記載はなく、独立確認はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内する開始資料は `manga/README.md` のクイックスタートとモジュール一覧です。パッケージ導入後、CLIは `manga <tool>` または `python3 -m manga.<tool>` で起動します。描画には権利を持つ参照画像を用意することが推奨されています。

## 変更履歴

- 2027-01-02: 初回登録
