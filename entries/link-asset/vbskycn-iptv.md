---
name: "IPTV 直播源分享与自动扫描项目"
genre: "link-asset"
url: "https://github.com/vbskycn/iptv"
repo: "vbskycn/iptv"
license: "GPL-3.0"
stars: 10765
language: "HTML"
created: "2021-03-02"
updated: "2026-11-22"
forks: 1533
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 200918
archived: false
flags: ["unverified"]
risk_notes: "配信元は第三者で、README自身が可用性・安定性・合法性を保証しないと明記。IPv6ソースは大部分が停止中との記載がある。ライブソースや再生の現状は独立確認していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119453641945801059"]
fetched_at: "2026-11-22T13:27:53.083876+00:00"
---

# IPTV 直播源分享与自动扫描项目

> 出典の確認日時: 2026-11-22 13:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、IPv4向け・IPv6向けのライブ配信ソースをTXTとM3U形式で案内し、M3UにはチャンネルロゴとEPGが含まれるとされています。配布先はそれぞれ https://live.zbds.top/tv/iptv4.txt、https://live.zbds.top/tv/iptv4.m3u、https://live.zbds.top/tv/iptv6.txt、https://live.zbds.top/tv/iptv6.m3u です。プロジェクトはソースをネット上の公開リソースから自動収集すると説明しています。

## 目的・背景

- 公開された第三者提供のIPTVソースを収集して共有するプロジェクトです。READMEは、プロジェクトがメディア本体を保存せず、配信内容を管理しないこと、可用性・安定性・合法性を保証しないことを明記しています。IPv6向けソースについては、大部分が停止しているとの説明があります。

## 依存関係

- READMEには、Forkしたリポジトリで上流同期を自動化するGitHub Actionsの設定手順があります。Fork後はActionsを有効にし、「Sync with Upstream Repository」ワークフローを有効化します。READMEの説明では、設定後は6時間ごとに上流の更新を同期します。

## 実行条件

- READMEは、ソースの視聴にApple・Android 4.0以降のテレビボックスやスマートフォン、コンピューターなどを挙げています。再生アプリや各ソースの現在の対応状況は確認されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応する再生ソフトで、利用環境に合わせてIPv4またはIPv6のTXT/M3U配布URLを読み込みます。READMEではM3UにEPGとチャンネルロゴが含まれると説明しています。配信ソースは第三者提供で、再生可能性は保証されません。

## 変更履歴

- 2026-12-05: 初回登録
