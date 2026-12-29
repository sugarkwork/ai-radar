---
name: "CanCut"
genre: "other"
url: "https://github.com/thumanggors/cancut"
flags: ["unverified"]
risk_notes: "音声認識・音声合成の対応言語と日本語対応はREADMEから確認できない。ソースコードのライセンスはGPL-3.0だが、同梱の音楽・効果音それぞれの利用条件は添付READMEから確認できない。"
repo: "thumanggors/cancut"
stars: 144
forks: 25
open_issues: 12
size_kb: 6938
language: "Rust"
created: "2026-12-28"
updated: "2026-12-29"
archived: false
license: "GPL-3.0"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/aiaicreate/status/2137913783549132992"]
fetched_at: "2026-12-29T17:20:59.971774+00:00"
---

# CanCut

## 出来ること

- READMEによると、タイムラインでの動画編集、自動字幕、SRTの読み込み・保存、背景除去、テキスト読み上げ、MP4・MOVへの書き出しに対応する。AIエージェントは複数の外部サービスまたはローカルサーバーを選択できる。AIによる画像・動画生成は未対応と記載されている。

## 目的・背景

- WindowsとAndroid向けの無料・オープンソースの動画編集ソフト。READMEはウォーターマークなしでの書き出しと、アカウントなしでの編集をうたっている。

## 依存関係

- READMEでは、UIにegui、GPU描画にwgpu、動画の読み書きに別プロセスのFFmpeg、音声認識にwhisper.cppを使用すると説明している。自動字幕の初回利用時には音声モデルのダウンロードが必要。

## 実行条件

- READMEの配布対象はWindowsとAndroid 10以降のarm64端末。Windowsインストーラーには発行者証明書がなくSmartScreenの警告が表示される場合があり、AndroidではPlayストア外からのインストール許可が必要。macOS、Linux、iOS版はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リリースページからWindows用.exeまたはAndroid用.apkを取得してインストールし、アプリでプロジェクトを作成する。動画を読み込み、タイムラインで編集して書き出す。

## 変更履歴

- 2026-12-29: 初回登録
