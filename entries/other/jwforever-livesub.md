---
name: "LiveSub"
genre: "other"
url: "https://github.com/Jwforever/livesub"
repo: "Jwforever/livesub"
license: "unknown"
stars: 2
language: "C#"
created: "2026-10-23"
updated: "2026-10-24"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 220
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる「認識と翻訳は本機で実行」はREADMEにも記載されているが、利用時の実機動作は独立確認していない。README記載の翻訳対応は英語・日本語・韓国語から簡体字中国語。モデルは初回に別途ダウンロードが必要で、約2 GBのディスク容量を要する。READMEにライセンスの記載はなく、リポジトリAPI上もunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/oom_survivor/status/2134930623374491897"]
fetched_at: "2026-12-21T16:30:49.261884+00:00"
---

# LiveSub

## 出来ること

- Windowsのシステム音声を字幕化し、Windowsリアルタイム字幕またはローカルWhisperで認識、ローカルQwen2.5 GGUFで簡体字中国語に翻訳して、移動・調整可能な字幕ウィンドウに表示する。READMEでは英語・日本語・韓国語から簡体字中国語への翻訳に対応すると説明している。

## 目的・背景

- ブラウザーや任意のアプリの音声をWASAPIループバックで取り込み、字幕と翻訳を表示する。READMEによれば音声・認識・翻訳は本機で処理し、音声はアップロードしない。

## 依存関係

- モデルはアプリに同梱されず、初回利用時にダウンロードする。README記載の第三者依存はLLamaSharp、NAudio、Whisper.net。各依存およびモデルはそれぞれのライセンスに従う。

## 実行条件

- ローカルWhisper利用時はWindows 10 2004以降の64ビット版。Windowsリアルタイム字幕にはWindows 11 22H2以降と英語・日本語・韓国語の対応言語パックが必要。READMEはメモリ8 GB以上を推奨し、モデル用に約2 GBのディスク容量が必要と記載。モデルの初回ダウンロードにはネットワーク接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesからx64ポータブル版ZIPまたはセットアップ版を入手して起動する。
2. 認識エンジンに「ローカルWhisper」を選ぶ。
3. 韓国語音声には原文言語「韓国語」と、`.en`の付かない多言語Whisperモデル（例: `base` / `small`）を選ぶ。`.en`モデルは英語専用。
4. 「開始翻訳」を押してシステム音声を再生する。
5. 「表示原文/关闭原文」に相当する原文表示切替、透明度、字幕フォントサイズを調整する。

## 変更履歴

- 2026-12-22: 初回登録
