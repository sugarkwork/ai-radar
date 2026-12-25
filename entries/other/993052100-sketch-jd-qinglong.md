---
name: "京东青龙脚本仓库"
genre: "other"
url: "https://github.com/993052100-sketch/jd-qinglong"
flags: ["unverified"]
risk_notes: "作者による2026年10月の報告では、淘宝の純HTTP方式は失効。京東の一部活動も旧APIが失効している。Cookieはログイン資格情報であり、難読化されたコミュニティJSを利用する場合は取り扱いに注意。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "993052100-sketch/jd-qinglong"
stars: 17
forks: 13
open_issues: 1
size_kb: 210
language: "JavaScript"
created: "2026-10-11"
updated: "2026-10-11"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 19
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KAIBLUEXK/status/2133775386077221236"]
fetched_at: "2026-12-25T03:30:15.870788+00:00"
---

# 京东青龙脚本仓库

## 出来ること

- 京東の签到・京豆タスクの定時実行、活動の稼働状況の調査、Cookie取得用のローカル補助ツールを収録。作者は京東の签到を動作確認済みと報告している。淘宝の純HTTP方式は失効したと記載され、AndroidのApp内自動化への移行を案内している。

## 目的・背景

- 飛牛NASの青龍パネル向けに京東・淘宝の自動化脚本をまとめたもの。活動の終了やAPI変更を活動スキャナーで調べる手順もある。

## 依存関係

- 青龍側のPython依存はrequests。Cookie補助ツールにはローカルのPlaywrightとChromiumが必要。天天刮京豆のJSにはaxios、got、tough-cookie、crypto-js、https-proxy-agent、global-agentを指定。

## 実行条件

- 京東の定時処理は青龍パネルとJD_COOKIEを使用。Cookie補助ツールはMac・Windows・Linux向けと記載。活動スキャナーはPython 3とrequestsがあれば青龍なしでも実行可能。ログイン必須の活動はCookieなしでは状態を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、青龍の脚本管理にjd_daily.pyをアップロードし、環境変数JD_COOKIEに自分の京東Cookieを設定。Pythonのrequestsを確認し、定時タスクにpython3 /ql/data/scripts/jd_daily.py、時刻に0 9 * * *を設定する。公開活動の調査だけなら、ローカルでpython3 jd_activity_scanner.pyを実行する手順がある。

## 変更履歴

- 2026-12-25: 初回登録
