---
name: "Koreplay"
genre: "other"
url: "https://github.com/ingriddaleusag-dotcom/Koreplay"
repo: "ingriddaleusag-dotcom/Koreplay"
license: "AGPL-3.0"
stars: 636
language: "Kotlin"
created: "2026-10-12"
updated: "2026-12-30"
forks: 171
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 186566
archived: false
flags: ["unverified"]
risk_notes: "投稿の「Android 8.0+」に対し、READMEのセットアップ条件はAndroid 8.0以上のARM端末（ARM32/ARM64）です。スマートな片頭・片尾スキップはTMDB連携と第三者への情報送信が必要とREADMEに記載されています。投稿で触れられた機能の独立した動作確認はありません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/fhwofjow51260/status/2138099754991013903"]
fetched_at: "2026-12-30T17:29:12.755010+00:00"
---

# Koreplay

## 出来ること

- 公式READMEによると、TVBox設定に対応したAndroid向けメディアプレイヤーです。点播・ライブ配信、短劇、字幕、DLNA投屏、再生記録や再生失敗時の切替に対応すると説明されています。片頭・片尾のスマートスキップはTMDB連携を有効にした場合の機能で、対象情報を第三者へ送信するとREADMEに記載されています。

## 目的・背景

- Androidスマートフォン・タブレットで、利用者が用意したメディアインターフェースを接続して再生するアプリです。READMEはメディアソースを内蔵せず、映像やライブ配信のコンテンツをホストまたは配布しないと説明しています。

## 依存関係

- 初回利用では界面（ui）プラグインとMedia3（ExoPlayer）またはIJKの導入をREADMEが案内しています。スクリプト型インターフェースには種類に応じてJava、QuickJS、Python、Node.jsなどの実行環境が必要です。

## 実行条件

- READMEのクイックスタートではAndroid 8.0以上のARMスマートフォンまたはタブレットが必要とされています。mobile-universal APKはARM32とARM64に対応すると記載されています。利用には自分が使用権を持つメディアインターフェースが別途必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、GitHub Releasesから`mobile-universal` APKを入手してインストールし、アプリ内のプラグイン管理から案内されたJSON市場を接続、界面とプレイヤーを導入した後、「設定 → 接口配置 → 添加接口」で自分の設定URLを登録する流れです。ライブ配信の購読は「設定 → 直播配置」から追加します。

## 変更履歴

- 2026-12-30: 初回登録
