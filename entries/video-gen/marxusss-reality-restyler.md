---
name: "Reality Restyling"
genre: "video-gen"
url: "https://github.com/marxusss/reality-restyler"
repo: "marxusss/reality-restyler"
license: "MPL-2.0"
stars: 30
language: "Python"
created: "2026-11-15"
updated: "2026-12-22"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 84
size_kb: 44914
archived: false
flags: ["unverified"]
risk_notes: "READMEでは開発版のデモ環境としてRTX 5090を記載しているが、他GPUの動作・性能条件や必要な依存関係は明記されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2125084038641893817"]
fetched_at: "2026-12-27T21:29:29.333719+00:00"
---

# Reality Restyling

## 出来ること

- カメラ映像へのライブスタイル変換、独自スタイルとサムネイルの保存、最大5種類のスタイル合成、変換後の写真・動画の保存に対応するとREADMEに記載。Tailscale経由でスマホカメラを接続できる。

## 目的・背景

- PC上でカメラ映像を動かしながらAIスタイル変換するアプリとして公開されている。

## 依存関係

- READMEに具体的なライブラリやモデルの依存関係は記載されていない。セットアップ時にモデルフォルダーを選ぶか、モデルファイルをダウンロードする手順が示されている。

## 実行条件

- READMEに記載されたセットアップ対象OSはWindows 11。開発版デモはRTX 5090で撮影されたと記載されている。他GPUの動作条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows 11でRealityRestylingSetup.exeを実行し、モデルフォルダーを選択するかファイルをダウンロードする。アプリで「Start server」を選び、「Open app」を開く。アプリで「Start」を押してスタイルを選ぶ。スマホ接続は両方の端末でTailscaleに接続し、Windowsランチャーのスマホ用リンクをSafariで開く。

## 変更履歴

- 2026-12-27: 初回登録
