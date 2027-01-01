---
name: "小耳公众号SVG · xiaoer-wx-svg"
genre: "coding-agent"
url: "https://github.com/Jane-xiaoer/xiaoer-wx-svg"
repo: "Jane-xiaoer/xiaoer-wx-svg"
license: "MIT"
stars: 282
language: "Python"
created: "2026-11-03"
updated: "2026-11-10"
forks: 59
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 3549
archived: false
flags: ["unverified"]
risk_notes: "READMEのWeChat SVG要素の保持・削除に関する記述は、作者が草稿箱への反映と再取得で比較したと述べています。独立した再現確認はありません。READMEに記載された手順の実用性・再現性も未確認です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Ryrenz/status/2126165380393537655"]
fetched_at: "2027-01-01T01:27:21.818600+00:00"
---

# 小耳公众号SVG · xiaoer-wx-svg

## 出来ること

- WeChat公式アカウント向けに、スクロールに合わせて画面ごとに展開するSVG動效長図を作成するAgent Skillです。READMEでは、テンプレート型、等軸測3D旅程、ブランドVI版、動画から長図への改編の4方式を案内しています。生成物を自分の草稿箱へ送る方法と、貼り付け台経由で編集器にコピーする方法があります。

## 目的・背景

- WeChat公式アカウントの記事内で、動画やGIFを使わずにSVGのアニメーション長図を表示する用途として紹介されています。READMEは、WeChatがSVGの要素をどう扱うかをまとめた資料も案内しています。

## 依存関係

- READMEには `requirements.txt` のインストール手順があります。PlaywrightとChromiumの導入は、表紙画像やフレーム確認用の任意手順として記載されています。

## 実行条件

- README記載の手順はPython 3系コマンド（`python3`）を使用します。草稿箱への送信にはWeChat公式アカウントのAppID・AppSecretと、利用中のPCの公開IPを公式アカウント側のIPホワイトリストへ追加する必要があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、利用するAIエージェントに `SKILL.md` を読ませます。
2. エージェントに題材と資料を伝えて長図を生成します。
3. ローカル実行では `pip install -r requirements.txt` 後、例として `python3 motion/make.py templates/storyboards/方法論-番茄工作法.json` を実行します。
4. 草稿箱へ送る場合はAppID・AppSecretを設定して `--push` を使います。貼り付け台を使う場合は生成したHTMLを `tools/paste.py` に渡します。

## 変更履歴

- 2027-01-01: 初回登録
