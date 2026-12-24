---
name: "iptv-cd-telecom"
genre: "other"
url: "https://github.com/suzukua/iptv-cd-telecom"
repo: "suzukua/iptv-cd-telecom"
license: "unknown"
stars: 309
language: "Python"
created: "2024-01-11"
updated: "2026-12-23"
forks: 39
open_issues: 0
commits_30d: 23
commit_cadence: "daily"
commits_90d: 58
size_kb: 3935
archived: false
flags: ["unverified"]
risk_notes: "プレイリストやチャンネル情報の権利・利用条件、配信元の継続性、各設定例の実機での動作は確認していない。READMEは学習・交流目的と合法的な範囲での利用を案内している。READMEにはMITライセンスのバッジがあるが、ライセンス本文は今回の資料に含まれず条件を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/bkdgiffug/status/2123112500044693710"]
fetched_at: "2026-12-24T08:34:23.847255+00:00"
---

# iptv-cd-telecom

## 出来ること

- READMEによると、成都・四川の電信、移動、聯通向けIPTVチャンネル情報を扱い、tvbox、KODI、fileball、APTV、mytv-androidなどのプレーヤー用にプレイリストを案内する。固定の単播プレイリストと、udpxyなどのローカルプロキシアドレスを指定する動的プレイリストの例がある。`exclude`でチャンネル名のキーワードを除外する設定や、APTV互換、FCC、RTSPからHTTPへのプロキシ用パラメーターも記載されている。機能や対応範囲はREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEは、IPTV再生用のチャンネル情報と設定例をまとめ、家庭内のプレーヤーやプロキシ構成で利用するための資料として説明している。プロジェクトは学習・交流目的とし、合法的な範囲での利用を求めている。

## 依存関係

- READMEには、組播を単播に変換する構成例としてudpxy、msd_lite、rtp2httpdが挙げられている。利用形態によって必要な構成が異なる。

## 実行条件

- READMEの高度な利用例は、udpxy、msd_lite、rtp2httpdなどを用意した利用者を対象としている。例ではローカルプロキシのIPアドレスとポートをURLに指定する。OS、具体的な導入手順、必要バージョンは添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の成都電信向け固定プレイリストURLを対応プレーヤーに登録する。自前の組播変換環境を使う場合は、READMEの動的URL形式にローカルプロキシのIPアドレスとポートを指定し、必要に応じて`/cmcc`または`/cu`、`aptv=1`、`fcc=host:port`、`rtspProxy=host:port`、`exclude=キーワード1,キーワード2`を追加する。これらはREADMEの手順例であり、利用環境での再現性は未確認。

## 変更履歴

- 2026-12-24: 初回登録
