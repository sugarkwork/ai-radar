---
name: "Camera Humanizer — Blenderで手持ちカメラの揺れを加えるアドオンの使い方と仕様"
genre: "article"
url: "https://vfx-desk.com/articles/blext-camera-humanizer"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事は2026-12-21公開。GitHub READMEは作者による機能説明であり、独立した実機検証ではない。今回、Blender上での動作は確認していない。Blender Extensionsの配布ページは取得できず、公式配布ページ上の公開日・バージョン情報は独立に照合できなかった。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/VFXDESK/status/2138091186728673378"]
fetched_at: "2026-12-31T08:57:44.149329+00:00"
---

# Camera Humanizer — Blenderで手持ちカメラの揺れを加えるアドオンの使い方と仕様

## テーマ

- Blenderアドオン Camera Humanizer を使い、手持ち撮影風のカメラ揺れを加える方法と設定上の注意点を紹介する記事。

## 著者の主張

- 記事では、Hand Tremor・Drift・Breathingを重ね、カメラ本体のキーフレームを変えずに動きを追加・削除できると説明している。操作は3DビューポートのNサイドバーからHumanizerを開き、カメラを選択して「Generate Hand-Held Motion」を押す。遠景ではStrengthまたはDriftの位置量を上げ、寄りでは震えの回転を抑える案内がある。任意のMusic SyncはMIDIのノート35・36のキックに反応し、絞り・ピントのパルスにはDepth of Fieldの有効化が必要とされる。

## 裏取り・注意点

- 作者のGitHub READMEにも、対応環境はBlender 4.2以降、Windows・macOS・Linux、追加インストール不要と記載され、基本操作、MIDI同期、プリセット、制約によって回転揺れが隠れる場合の対処が説明されている。README記載の機能・推奨設定は作者の説明であり、独立した実測結果ではない。記事本文はBlender上での動作確認をしていないと明記している。公式配布ページは今回取得できなかったため、そのページの情報は照合していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日2026-12-21）：https://vfx-desk.com/articles/blext-camera-humanizer
作者のGitHub README：https://github.com/CristianRVillagra/camera-humanizer

## 変更履歴

- 2026-12-31: 初回登録
