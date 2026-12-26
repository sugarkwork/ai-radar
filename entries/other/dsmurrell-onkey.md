---
name: "OnKey"
genre: "other"
url: "https://github.com/dsmurrell/onkey"
flags: ["unverified"]
risk_notes: "機能・プライバシー説明は作者のREADMEに基づくもので、独立した実機検証はしていない。動作環境はApple Silicon（M1以降）かつmacOS 14.2以降。READMEでは、音楽再生中の音声解析、Shazam等への限定的な通信、歌詞取得先への曲情報送信も説明されている。"
repo: "dsmurrell/onkey"
stars: 465
forks: 34
open_issues: 3
size_kb: 15178
language: "Rust"
created: "2026-10-18"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 20
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124011675296694705"]
fetched_at: "2026-12-26T08:52:46.506335+00:00"
---

# OnKey

## 出来ること

- Mac上でSpotify、Apple Music、ブラウザーのYouTubeなどの音楽を再生しながら歌唱練習を行う。初回再生時に歌詞を表示し、曲の終了後に歌手のメロディを学習する。次回以降は音符に対する歌声の音程を表示し、採点と行ごとのレポートを出す。オクターブ下の歌唱は正解として扱い、少し遅れた歌唱は減点しないとREADMEに記載されている。

## 目的・背景

- 自分の歌唱を録音して聞き返しても、どの音がずれているか分かりにくい場合の歌唱練習を支援するアプリとして作者が説明している。音楽自体は提供・ストリーミング・ダウンロードせず、利用者の音楽アプリで再生する。

## 依存関係

- READMEによると、曲の解析にはリードボーカル分離モデル、CREPEによる音高追跡、GAMEによる音節単位の音符化を使う。モデル名としてwav2vec 2.0およびUVRのMDX-Net Karaoke 2もクレジットされている。

## 実行条件

- Apple Silicon（M1以降）搭載MacとmacOS 14.2以降が必要。初期設定でマイクとシステム音声録音への許可を求める。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからOnKey.dmgを入手し、開いてOnKeyをApplicationsへドラッグする。初期設定でマイクとシステム音声録音を許可し、音楽アプリで曲を再生して歌う。初回の曲の解析が終わった後、同じ曲を再生すると音符と音程表示、採点を利用できる。

## 変更履歴

- 2026-12-26: 初回登録
