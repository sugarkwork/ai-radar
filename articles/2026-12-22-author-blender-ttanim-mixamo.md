---
name: "Blenderアドオン TTAnim：英語の文から人物の動きを作りMixamoキャラクターに付ける"
genre: "article"
url: "https://vfx-desk.com/articles/ttanim-text-to-animation"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "TTAnimの機能・対応環境・対処法は記事が紹介する販売元資料に基づく記述で、記事内でも実機検証は報告されていない。実用性や再現性は未確認。生成に使うモデルの正確な名称・版も公開ページから特定できていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138762711957995880"]
fetched_at: "2027-01-01T08:14:45.752894+00:00"
---

# Blenderアドオン TTAnim：英語の文から人物の動きを作りMixamoキャラクターに付ける

## テーマ

- 英語の短い文から人物の体の動きを生成するBlenderアドオンTTAnimについて、カードを並べて動きをつなぐ方法、基本操作、対応環境、リグの条件と制約を紹介する記事。

## 著者の主張

- 記事は、PreferencesのAdd-onsでInstall from DiskからTTAnimのZIPを導入して有効化し、3DビューポートのNキーからTTAnimタブを開いてSetupのDownload Dependenciesを実行する手順を記載。AnimateのOpen Prompt Timelineでカードを開き、カードに文と秒数を入力してGenerate Selected Sequenceを実行し、Preview SequenceとPlay / Pauseで確認する。カードごとのシード変更やBlend to Nextの調整も案内している。これらの機能・手順は記事が販売元ページ、FAQ、Documentationの説明として紹介した内容であり、独立した実機検証結果ではない。

## 裏取り・注意点

- 記事に記載された条件はWindows x64、Blender 4.2以降。対応対象は条件を満たすTポーズ基準のMixamo FKリグで、Rigify、Aポーズ、独自リグには対応しないとされる。指の動きと足の接地固定も対象外で、足滑りにはBlend to Nextの調整、シード変更、カーブ修正が案内されている。記事は初回ダウンロード容量を約5.55GBとし、生成時間と必要VRAMは販売元資料に記載がなかったと述べる。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK「Blender アドオン TTAnim、英語の文から人物の動きを手元の PC で作り、Mixamo のキャラクターに付ける（$19）」

## 変更履歴

- 2027-01-01: 初回登録
