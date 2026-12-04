---
name: "chrome-capture"
genre: "other"
url: "https://github.com/paulirish/chrome-capture"
repo: "paulirish/chrome-capture"
license: "Apache-2.0"
stars: 569
language: "TypeScript"
created: "2026-11-08"
updated: "2026-11-17"
forks: 13
open_issues: 3
commits_30d: 56
commit_cadence: "daily"
commits_90d: 56
size_kb: 329
archived: false
flags: ["unverified"]
risk_notes: "性能・画質の数値と環境別のfpsはREADME内の作者によるベンチマーク・報告で、独立した実測ではありません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RoundtableSpace/status/2120059967457669502"]
fetched_at: "2026-11-27T22:12:40.565843+00:00"
---

# chrome-capture

## 出来ること

- Chromeのタブを最大2160p、60〜120fpsでAV1形式のMP4に録画できるとREADMEは説明しています。タブ音声も録音できます。CLIのほか、Playwright Page、Puppeteer Page、CDP sessionを受け取るAPIと、Playwright test fixtureが記載されています。

## 目的・背景

- READMEによると、従来のPage.startScreencastを使う方式では、Chromeが各フレームをJPEG化してCDP経由で送り、ffmpegで動画にまとめていました。本ツールが利用するPage.startScreenRecordingでは、コンポジタからエンコーダーへフレームを渡し、ChromeがAV1 MP4を記録中に生成すると説明されています。

## 依存関係

- README記載の仕組みはChromeのPage.startScreenRecordingに依存します。Puppeteer v25.10以降にはexperimentalなpage.record()があると記載されています。

## 実行条件

- READMEはChrome 153以降を案内しています。CLIは60fps以下でheadlessを使い、macOSでは60fpsを超える場合にheadfulへ自動切替すると説明しています。120fpsのCLI例では120Hzディスプレイとheadful Chromeが必要とされています。Windowsや一部Linux構成での性能はREADMEでも未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `npx chrome-capture https://paulirish.github.io/chrome-capture/ demo.mp4 4s`。

## 変更履歴

- 2026-12-04: 初回登録
