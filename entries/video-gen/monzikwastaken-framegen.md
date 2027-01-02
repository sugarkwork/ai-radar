---
name: "Framegen"
genre: "video-gen"
url: "https://github.com/MONZikWasTaken/Framegen"
repo: "MONZikWasTaken/Framegen"
license: "MIT"
language: "JavaScript"
created: "2026-07-01"
updated: "2026-12-22"
forks: 25
open_issues: 6
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 52
size_kb: 39882
archived: false
stars: 279
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126586901322928497"]
fetched_at: "2027-01-02T08:25:18.527046+00:00"
---

# Framegen

## 出来ること

- ブラウザー上の動画に中間フレームを生成し、再生フレームレートを増やす拡張機能。READMEでは2〜6倍の補間、Auto、ディスプレイ更新レートへの追従、カスタムFPS、アニメ向けAnimation mode、字幕保護、比較スライダーなどを説明している。README記載の機能・効果であり、独立した実機評価ではない。

## 目的・背景

- 動画をブラウザー上で滑らかに再生することを目的とする。READMEによると処理はGPU上で行い、サーバーやアカウントを使わない。

## 依存関係

- WebGPU対応のグラフィックスカードが必要。ChromeまたはEdge 121以降、またはWindows上のFirefox 142以降。shader-f16がないカードでも動作するが遅くなり、アップスケーリングにはshader-f16が必要とREADMEに記載。

## 実行条件

- Chrome / EdgeはWindows、Linux、Apple Silicon搭載Macで利用可能とREADMEに記載。FirefoxはWindowsで利用可能。DRM保護されたNetflixやCrunchyrollでは利用できず、YouTubeと多くの他サイトで動作するとREADMEが説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Chrome Web StoreまたはFirefox Add-onsから導入する。動画を再生してプレーヤー上にカーソルを移動し、表示されるFGボタンをクリックして有効化する。手動導入では、対象ブラウザー用ZIPをGitHubの最新リリースから取得し、README記載の拡張機能開発者向け画面で読み込む。

## 変更履歴

- 2027-01-02: 初回登録
