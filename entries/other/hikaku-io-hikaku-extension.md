---
name: "Hikaku"
genre: "other"
url: "https://github.com/hikaku-io/hikaku-extension"
flags: ["unverified"]
risk_notes: "READMEではC2PA署名と資産への紐付けは未検証。投稿はChrome拡張のインストールを案内しているが、READMEではFirefox Add-onsは提供状況の確認を案内している。YouTube・TikTokのAIラベル読み取りはREADMEでは予定機能。"
repo: "hikaku-io/hikaku-extension"
stars: 398
forks: 9
open_issues: 2
size_kb: 12340
language: "JavaScript"
created: "2026-11-14"
updated: "2026-12-12"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2122196715952283912"]
fetched_at: "2026-12-21T14:44:30.731376+00:00"
---

# Hikaku

## 出来ること

- 画像・動画のメタデータと端末上のモデル推定を区別して表示するブラウザー拡張。右クリックの Inspect for AI generation で個別に確認できる。動画は3フレームを抽出して中央値を使う。検出結果は生成の証明ではない。

## 目的・背景

- ファイル内の生成宣言と画像の視覚的特徴を照合する。作者は過去のReddit評価でAI画像の検出率65%、偽陽性率6%、AI動画の検出率22%と報告している。弱いラベルによる評価であり、一般的な精度は不明。

## 依存関係

- 視覚モデルはONNX Runtimeを使用。WebGPUまたはWASMで実行する。モデル重みは初回にHugging Faceから取得する。任意の追加判定には別の23 MBモデルを使用する。

## 実行条件

- Chrome・Edge 116以上、Firefoxデスクトップ140以上、Android版Firefox 142以上。初回モデル取得はGPU使用時約400 MB、GPUなしで約200 MB。オフライン用ビルドではモデルを同梱できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから hikaku-x.y.z-chrome.zip を取得して展開する。chrome://extensions または edge://extensions を開き、デベロッパーモードを有効化して「パッケージ化されていない拡張機能を読み込む」から展開先を選ぶ。初回の対象画像でモデル取得が始まる。

## 変更履歴

- 2026-12-22: 初回登録
