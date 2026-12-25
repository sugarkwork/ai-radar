---
name: "alphaTab"
genre: "other"
url: "https://github.com/CoderLine/alphaTab"
flags: ["unverified"]
risk_notes: "取得済みREADMEは末尾が途切れており、ライセンスの名称・版と帰属表示の条件全体は不明。 GitHub APIでライセンスを確認できていません。"
repo: "CoderLine/alphaTab"
stars: 1999
forks: 313
open_issues: 23
size_kb: 876599
language: "TypeScript"
created: "2011-03-17"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 91
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136257617186197509"]
fetched_at: "2026-12-25T05:05:24.208173+00:00"
---

# alphaTab

## 出来ること

- Guitar Pro、MusicXML、Capella、TablEdit、alphaTexを読み込み、楽譜やギター・ベースのタブ譜を描画する。SoundFontによる再生、音声・動画との同期、範囲ループ、テンポ変更、トラック制御に対応するとREADMEは説明している。

## 目的・背景

- Webや.NET、Androidのアプリに楽譜表示と再生機能を組み込むSDK。プレーヤーの操作UIはAPIとイベントを利用して実装する。

## 依存関係

- READMEによればコアに実行時依存パッケージはない。Viteとwebpack向けプラグインはワーカー、フォント、SoundFontをまとめて設定する。

## 実行条件

- READMEに記載された対象は常時更新型ブラウザーとNode.js、.NET Standard 2.0、.NET 8/10、Avalonia（.NET 10）、Android（API 26以上）、MAUI（.NET 11、Android）、WPF・WinForms（.NET 8）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Webでは npm install @coderline/alphatab を実行する。alphaTabのAPIを読み込み、表示先要素に対して AlphaTabApi を生成する。alphaTexを要素内に記述する場合は tex: true を指定する。

## 変更履歴

- 2026-12-25: 初回登録
