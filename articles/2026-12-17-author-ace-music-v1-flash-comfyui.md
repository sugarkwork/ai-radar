---
name: "ACE Music V1 FlashをComfyUIで使う公式テンプレートの設定と手順"
genre: "article"
url: "https://vfx-desk.com/articles/ace-music-v1-flash-is-now-in-comfyui-with-open"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2135173587543949418"]
fetched_at: "2026-12-23T23:51:53.354226+00:00"
---

# ACE Music V1 FlashをComfyUIで使う公式テンプレートの設定と手順

## テーマ

- ACE Music V1 FlashをComfyUIの公式「ACE Music V1 Flash: Text to Music」テンプレートから使う手順を紹介する記事。

## 著者の主張

- 記事は、Captionに曲の音の説明、Lyricsに任意の歌詞、Maximum durationに秒単位の上限（最大600秒）、Seedに旋律と曲の設計用シードを設定すると説明している。CaptionとLyricsの合計は4096文字まで。歌詞の言語が英語以外の場合はCaptionに言語名を記す。歌詞には`[Verse]`や`[Chorus]`タグを各行に置く。ABCノードが楽譜とテンポ・調・拍子・言語を含むYAMLプランを作り、Generate Musicノードへ渡す。楽譜を使わない場合は`abc`と`plan`の接続を外して`plan_mode`を`generate`にする。ABCノードをCtrl+Bでバイパスすると失敗する、と記事は注意している。モデルファイル`ace_music_v1_flash_int8_convrot.safetensors`は`ComfyUI/models/checkpoints/`に置く。テンプレートが見当たらない場合はComfyUIの更新状況を確認する。

## 裏取り・注意点

- Comfy公式手順ページでテンプレート名、入力欄、文字数上限、ノード接続の説明、ファイル名と配置先を確認した。公式資料は最長10分・48kHzステレオ・歌唱30言語・歌詞を空にした場合のインスト生成も説明している。これらは公式資料に記載された機能であり、この候補の実機実行による確認ではない。Comfy-Orgの配布ページは当該ファイルをComfyUI向けに再パッケージしたモデルと説明している。VFX Desk記事は2026-12-17公開。

対応言語: 公式ComfyUI手順では、歌唱出力は30言語に対応すると説明。言語名の一覧や個別の条件は同ページに記載なし。（出典: https://docs.comfy.org/tutorials/audio/ace-music/ace-music-v1-flash）
日本語対応: 歌唱出力が30言語に対応することは公式資料で確認できるが、日本語がその対象に含まれるかは確認できない。（出典: https://docs.comfy.org/tutorials/audio/ace-music/ace-music-v1-flash）

## 出典

- [VFX Desk記事](https://vfx-desk.com/articles/ace-music-v1-flash-is-now-in-comfyui-with-open)（記事本体・公開日）
[Comfy公式手順](https://docs.comfy.org/tutorials/audio/ace-music/ace-music-v1-flash)
[Comfy-Org配布ページ](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash)
[ACE Music公式モデルカード](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)

## 変更履歴

- 2026-12-24: 初回登録
