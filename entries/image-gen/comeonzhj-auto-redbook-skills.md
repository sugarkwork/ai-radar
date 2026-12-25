---
name: "Auto-Redbook-Skills"
genre: "image-gen"
url: "https://github.com/comeonzhj/Auto-Redbook-Skills"
flags: ["unverified"]
risk_notes: "画像生成と任意の投稿機能は区別が必要。投稿には創作サービスのCookieが必要とREADMEに記載されている。冒頭で案内されるAI運営アカウントに関する公告の具体的な適用条件は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "comeonzhj/Auto-Redbook-Skills"
stars: 2554
forks: 276
open_issues: 19
size_kb: 8845
language: "Python"
created: "2026-01-18"
updated: "2026-08-13"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136227928425861453"]
fetched_at: "2026-12-25T04:20:14.122290+00:00"
---

# Auto-Redbook-Skills

## 出来ること

- Markdownから小紅書向けの表紙と本文カードを生成する。8テーマと4種類のページ分割方式を選べる。Python版とNode.js版のレンダラーがあり、投稿機能は任意。READMEによると投稿の既定公開範囲は本人のみ。

## 目的・背景

- 小紅書の筆記用カード制作を支援するAgent向けSkill。既定サイズは1080×1440px。投稿には認証情報が必要で、画像レンダリングとは別の手順が用意されている。

## 依存関係

- Python版はrequirements.txtの依存パッケージとPlaywright Chromiumを導入する。Node.js版はnpmの依存パッケージとPlaywright Chromiumを導入する。READMEはNode.js 18以上を画像レンダリングと投稿署名に使用すると説明している。

## 実行条件

- Claude Code PluginまたはSkills対応クライアントに導入可能。画像レンダリングはローカルのPythonまたはNode.js環境を使用する。投稿時はPython・Node.jsの依存関係と.envのXHS_CREATOR_COOKIEが必要。Cookieを共有・コミットしないようREADMEは注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Python版では `pip install -r requirements.txt` と `playwright install chromium` を実行する。続いて `python scripts/render_xhs.py demos/content.md -m auto-split` を実行する。READMEではcover.pngとcard_1.pngなどが生成されると説明している。

## 変更履歴

- 2026-12-25: 初回登録
