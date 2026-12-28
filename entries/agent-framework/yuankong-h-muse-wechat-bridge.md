---
name: "微信桥 · WeChat Bridge for Muse"
genre: "agent-framework"
url: "https://github.com/yuankong-H/muse-wechat-bridge"
repo: "yuankong-H/muse-wechat-bridge"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
forks: 2
open_issues: 0
commits_30d: 26
commit_cadence: "daily"
commits_90d: 26
size_kb: 848
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と実測値は作者の記述で、独立検証は未確認。WeChat側の利用制限やプラットフォーム挙動は変更される可能性があるとREADMEに記載されている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yttySs/status/2137566716410692070"]
fetched_at: "2026-12-28T17:41:13.587617+00:00"
---

# 微信桥 · WeChat Bridge for Muse

## 出来ること

- READMEによると、WeChatのメッセージをMuseの専用セッションへ転送し、返信をWeChatへ返すブリッジ。テキストの集約と分割、画像・ファイル・動画の送受信、長時間タスクの完了通知、承認待ち通知、プロセスの監視と再起動機能を説明している。

## 目的・背景

- WeChatを入口にMuseを利用するための接続手段として公開されている。READMEではWeChat側にTencent ClawBotのiLink公式ロボット経路を使い、個人WeChatプロトコルの逆解析は行わないと説明している。

## 依存関係

- READMEの導入手順はPython仮想環境を作成してrequirements.txtから依存関係をインストールする構成。WeChat側のiLinkロボット通路とMuse環境への接続が前提として記載されている。具体的な依存パッケージ一覧はREADME本文にない。

## 実行条件

- READMEのバッジにはPython 3.10+とある。WeChat側はQRコードでバインドする手順を記載。常時稼働構成ではMuseクラウド環境の保活を想定しており、保活がプラットフォーム保証ではない点もREADMEに明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順では、Museにリポジトリの一括導入指示を渡し、稼働時間、返信分割文字数、接続先セッション、会話ローテーションを選ぶ。続いて bridge.py などを配置して仮想環境に依存関係を導入し、login-startでQRコードを表示してWeChatからスキャン、login-pollでログインを確認する。

## 変更履歴

- 2026-12-28: 初回登録
