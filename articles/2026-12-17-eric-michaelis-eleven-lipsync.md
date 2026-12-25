---
name: "推出 Eleven Lipsync：我们的首个唇形同步模型"
genre: "video-gen"
url: "https://elevenlabs.io/zh/blog/eleven-lipsync"
published: "2026-12-17"
author: "Eric Michaelis"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2133809766740738129"]
fetched_at: "2026-12-25T03:26:12.945930+00:00"
---

# 推出 Eleven Lipsync：我们的首个唇形同步模型

## テーマ

- Eleven Lipsync による既存動画の口形同期と多言語ローカライズ。元映像と新しい音声トラックを組み合わせ、吹替や台詞の差し替えに利用する。

## 著者の主張

- 著者は、発話中の人物の口形を新音声に合わせ、聞き手やリアクション中の人物の表情を維持するよう学習したと説明している。Eleven Dubbing v2.5 と組み合わせた吹替や、広告の冒頭・台詞の差し替えを用途として挙げる。新音声を使う場合は各話者の台詞の長さを元と同じにすることが条件とされる。

## 裏取り・注意点

- 公式ドキュメントでは、動画をアップロードするか公開URLを指定し、元音声を使う場合は audio_file と audio_url を省略、差し替える場合はいずれかを指定すると説明している。APIの処理は非同期。多人の場面で同期対象者を選択することはできず、公開前に同期結果の確認が推奨される。効果は提供元の説明に基づき、独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ElevenLabs 公式ブログ（Eric Michaelis、2026-12-17）、Eleven Lipsync 公式ドキュメント、Lipsync 快速入门。

## 変更履歴

- 2026-12-25: 初回登録
