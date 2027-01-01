---
name: "Keyarc: motion videos built in code, scene by scene"
genre: "video-gen"
url: "https://github.com/Aymendjmax/Keyarc-ui-motion-video-skill"
repo: "Aymendjmax/Keyarc-ui-motion-video-skill"
license: "MIT"
stars: 68
language: "TypeScript"
created: "2026-12-24"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 43
commit_cadence: "daily"
commits_90d: 43
size_kb: 642341
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Karloeb0/status/2138958413279162571"]
fetched_at: "2027-01-01T20:08:25.835693+00:00"
---

# Keyarc: motion videos built in code, scene by scene

## 出来ること

- 映像素材またはアイデア、あるいはナレーション・台本・画像からモーション動画を制作するAIスキル。READMEでは、素材やアイデアの分析、注釈付き静止画を使ったシーンごとの合意、コードによる動画構築、納品前の自動QAを説明している。

## 目的・背景

- AIをモーション編集者のように動かし、各シーンを確認してからコードで動画を構築することを目的としている。READMEは、承認前に高コストな制作を進めない仕組みと、任意のフレームを確認できる決定的なレンダリングを特徴として挙げている。

## 依存関係

- Quick startではffmpegとPython 3が必要。記載の導入手順ではrequirements.txtの依存関係をpipで導入し、PlaywrightのChromiumをインストールする。AIプラットフォームへの追加にnpxを使う方法も掲載されている。

## 実行条件

- READMEに記載されたQuick startの要件はffmpegとPython 3。AIプラットフォームへの導入先としてClaude Code、Codex、Cursor、Antigravityを挙げている。OSや各ツールのバージョン要件はREADME本文に記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --filter=blob:none --sparse https://github.com/Aymendjmax/Keyarc-ui-motion-video-skill`で取得。2. `cd Keyarc-ui-motion-video-skill && git sparse-checkout set skill docs brand-kit`を実行。3. `pip install -r requirements.txt && playwright install chromium`を実行。4. AIプラットフォームには `npx skills add Aymendjmax/Keyarc-ui-motion-video-skill -g -a claude-code` を使う（READMEではcodex、cursor、antigravityも選択肢として記載）。`--platform`方式のインストーラーは既存の`keyarc`フォルダーを置き換えるとREADMEに注意書きがある。

## 変更履歴

- 2027-01-01: 初回登録
