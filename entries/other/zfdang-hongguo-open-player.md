---
name: "Hongguo Open Player"
genre: "other"
url: "https://github.com/zfdang/hongguo-open-player"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス測定値はAGPL-3.0だが、READMEのバッジはGPL-3.0と表記する。LICENSE本文は添付されておらず、適用条件は確定できない。 READMEのライセンスバッジはGPL-3.0、GitHub APIの測定値はAGPL-3.0。適用条件はLICENSE本文の確認が必要。作者は個人学習・技術交流限定、商用利用不可と記載している。映像の利用権は別途確認が必要。macOS版は未署名・未公証と記載されている。"
repo: "zfdang/hongguo-open-player"
stars: 621
forks: 109
open_issues: 1
size_kb: 36240
language: "JavaScript"
created: "2026-10-27"
updated: "2026-12-22"
archived: false
license: "AGPL-3.0"
commits_30d: 24
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2123389999215468828"]
fetched_at: "2026-12-25T02:29:57.703616+00:00"
---

# Hongguo Open Player

## 出来ること

- 作者によると、macOSとWindowsで紅果短劇をエミュレーターなしで再生できる。作品・俳優検索、ランキング、弾幕、連続再生、シリーズの季切替、收藏、視聴位置の保存に対応する。Pキーで現在のフレームと前後各5フレームを最大11枚のJPGとして保存できる。

## 目的・背景

- 短劇のデスクトップ視聴と、クロスプラットフォームのマルチメディア処理を学ぶためのクライアント。Electron、Node.js / Express、Vueを採用し、履歴・收藏・最近の検索をローカルJSONに保存する。

## 依存関係

- READMEはElectron、Node.js / Express、Vueを現行構成として挙げている。フレーム処理の参考としてMediabunny、ByteVC2関連の参考としてFFmpegのパッチを記載している。開発環境の依存パッケージ一覧と必要バージョンは添付READMEでは不明。

## 実行条件

- macOSはApple SiliconとIntel、Windowsはx64を対象とし、作者はインストーラーとポータブル版を案内している。macOS版には署名・公証がない。再生には公開ネットワークサービスへのリアルタイムのアクセスを使用すると作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式GitHub Releasesを開く。2. OSとCPUに合う配布版を選ぶ。3. macOSではアプリを「アプリケーション」フォルダに配置する。4. 起動後、作品を検索して再生する。macOSの警告についてはREADMEの注意事項を確認し、改ざんが疑われるファイルは使用しない。

## 変更履歴

- 2026-12-25: 初回登録
