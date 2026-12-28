---
name: "Runway Dev changelog: Muse Video 2で参照動画・音声に対応"
genre: "article"
url: "https://docs.dev.runwayml.com/changelog/#2026-12-21-muse-video-2-reference-videos-and-audio"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2137430310354915710"]
fetched_at: "2026-12-28T22:02:25.086814+00:00"
---

# Runway Dev changelog: Muse Video 2で参照動画・音声に対応

## テーマ

- Runway Dev APIのMuse Video 2における参照動画・参照音声入力の追加。

## 著者の主張

- Runwayの変更ログは、Muse Video 2（`muse_video_2`）がtext-to-videoで`referenceVideos`と`referenceAudio`を画像参照とともに受け付けるようになったと説明している。参照動画は最大5本、各4秒以上、合計30秒まで。動画は出力比率に合わせてリサイズ・クロップされる。MP3またはWAVの参照音声は最大5件で、`promptText`内では`@Video1`、`@Video2`、`@Audio1`、`@Audio2`のように指定する。出力仕様は4〜30秒、720p、生成音声付きで、出力1秒あたり8 credits、参照素材の追加料金なしと記載。

## 裏取り・注意点

- 上記はRunway公式変更ログに記載されたAPI仕様であり、個別のAPI呼び出しや生成結果を独立に実測したものではない。参照動画は出力比率に合わせてクロップされるため、構図保持には注意が必要。記事に記載された出力・料金条件は確認時点の公式説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Runway Dev公式変更ログ「Muse Video 2 reference videos and audio」（2026-12-21）。

## 変更履歴

- 2026-12-28: 初回登録
