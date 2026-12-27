---
name: "Midulive"
genre: "other"
url: "https://github.com/midudev/midulive"
repo: "midudev/midulive"
license: "GPL-3.0"
stars: 986
language: "Rust"
created: "2026-11-18"
updated: "2026-12-25"
forks: 138
open_issues: 7
commits_30d: 97
commit_cadence: "daily"
commits_90d: 100
size_kb: 5283
archived: false
flags: ["unverified"]
risk_notes: "日本語対応はREADMEに記載がなく不明。Intel版はベータで、実Intel Macでは未テストとREADMEに明記。性能比較はREADME記載の条件（Apple M4 Max、H.264 1080p30・6000 kbps CBR、ローカルRTMP、60秒平均）に限られる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2131724843087507872"]
fetched_at: "2026-12-27T09:34:36.968349+00:00"
---

# Midulive

## 出来ること

- macOS向けのネイティブライブ配信アプリ。YouTube、Twitch、Kick、Instagram、TikTok、X、Facebook、LinkedIn、任意のRTMPサーバーへの同時配信、横長と9:16の縦長キャンバスの同時出力、TwitchとYouTubeのチャット統合、カメラ背景除去、配信からのMP4録画に対応するとREADMEに記載。

## 目的・背景

- READMEはOBS Studioの代替となる軽量なMac向けアプリと説明している。同一シーンでの比較として、Apple M4 Max、H.264 1080p30・6000 kbps CBR、ハードウェアエンコード、ローカルRTMPサーバー、60秒平均の条件を記載し、OBS Studio 33.0.3に対するメモリ58%減、GPU時間39%減などを報告している。これはREADMEに掲載された作者側の比較値であり、独立した検証結果ではない。

## 依存関係

- READMEはRust製と記載。VideoToolbox、Metal、Neural Engineを使う設計として説明し、Electron、Chromium、ffmpegは使用しないとしている。ソースビルド手順はRustのCargoを使用する。

## 実行条件

- macOS 15以降が必要。Apple Silicon向け配布版があり、Intel版はベータで、実Intel MacではなくApple Silicon上のRosettaでのみテスト済みとREADMEに記載。macOS 14ではv0.4.0を使う案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install --cask midudev/tap/midulive`。またはGitHub ReleasesからMac向けzipを取得して展開し、MiduliveをApplicationsへ移動して起動する。Settings → Streamで配信キーを設定し、Start Streamingを長押しする。TwitchまたはYouTubeへのサインインには独自のアプリ認証情報が必要。

## 変更履歴

- 2026-12-27: 初回登録
