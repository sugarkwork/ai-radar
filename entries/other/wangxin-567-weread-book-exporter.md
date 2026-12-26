---
name: "WeRead Book Exporter"
genre: "other"
url: "https://github.com/WANGXIN-567/weread-book-exporter"
repo: "WANGXIN-567/weread-book-exporter"
license: "MIT"
stars: 1178
language: "Python"
created: "2026-10-31"
updated: "2026-12-21"
forks: 135
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 719
archived: false
flags: ["unverified"]
risk_notes: "全書を漏れなく取得できること、段落の修復精度、出力品質はREADME上の作者の説明であり、独立検証は未確認。READMEは個人学習・読書メモ・技術研究を用途とし、出力物の商用利用・公開配布をしないよう記載している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2124277426587115707"]
fetched_at: "2026-12-26T16:34:11.486343+00:00"
---

# WeRead Book Exporter

## 出来ること

- READMEによると、微信读書Web版の書籍を取得してPDF・EPUB・Markdownへ出力する。作者は、目次や見出し階層、引用・強調段落、挿絵を保持し、ページ移動時の抜けや重複を抑える機能を説明している。これらの完全性・品質は独立検証されていない。

## 目的・背景

- 作者は、Web版の仮想スクロールで章の一部が抜ける問題への対策として、横方向の2段組ページ送りとCanvas描画情報の取得、ページ内容の再構成を挙げている。

## 依存関係

- READMEではPython 3.9以上、Playwrightを使用。依存パッケージはrequirements.txtからインストールする手順が記載されている。Microsoft EdgeまたはGoogle Chromeを自動検出し、どちらもなければ `playwright install chromium` を実行する案内がある。

## 実行条件

- 微信读書Web版の書籍URLまたは書籍IDを指定して実行する。初回はブラウザーが開き、微信のQRコードでログインする手順がREADMEに記載されている。READMEは、利用者が合法的な閲覧権限を持つ書籍に限って使い、出力ファイルを商用利用・公開配布しないよう求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`pip install -r requirements.txt` で依存関係を導入する。続けて `python main.py <微信读書の書籍URLまたはID>` を実行し、初回はブラウザーでログインする。生成物は `output/` に保存されるとREADMEに記載されている。

## 変更履歴

- 2026-12-26: 初回登録
