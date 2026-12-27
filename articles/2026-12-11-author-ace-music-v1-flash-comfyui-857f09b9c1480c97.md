---
name: "ACE Music v1 FlashをComfyUIで使う手順と機能紹介"
genre: "article"
url: "https://comfyui-wiki.com/en/news/2026-12-11-ace-music-v1-flash"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "記事は「非公式のコミュニティ運営Wiki」と明記されている。8GB VRAM、生成時間、ベンチマーク等の性能記述は記事内の説明・プロジェクト側の比較として掲載され、独立実測ではない。実用性と再現性は未確認（unverified）。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/LucasCorleones/status/2131741374412394931"]
fetched_at: "2026-12-27T09:42:44.176971+00:00"
---

# ACE Music v1 FlashをComfyUIで使う手順と機能紹介

## テーマ

- ACE Music v1 FlashをComfyUIで使う手順と、記事が紹介する生成機能・制限。

## 著者の主張

- 記事は、説明文と任意の歌詞から最長600秒・48 kHzステレオの楽曲を生成でき、歌唱は30言語に対応すると説明している。歌詞を空にするとインストゥルメンタルになり、任意のGenerate ABCノードでメロディーとコードのABC譜面、BPM・キー・拍子・言語を含むプランを先に作成できるとしている。ComfyUI手順は、2026年12月11日以降のビルドへ更新し、指定チェックポイントを`models/checkpoints`に置き、Music & SFXテンプレートまたはJSONワークフローを開いて説明文・歌詞・最大時間を設定して実行するもの。記事はテンプレートの設定を15 steps、CFG 1と記述している。

## 裏取り・注意点

- 手順、機能、制限、性能値はComfyUI Wiki記事に記載された内容。ページ自身が非公式のコミュニティ運営Wikiと明記しているため、記事の説明を公式実装による独立確認済みの事実とは扱わない。記事によると、参照音声・声質カバー、部分再生成、ストリーミング、ステム、音声クローン等はComfyUIノードではなくスタンドアロンアプリ側の機能。実機での動作、性能値、再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [ACE Music v1 Flash: Open Source Songs in ComfyUI — ComfyUI Wiki](https://comfyui-wiki.com/en/news/2026-12-11-ace-music-v1-flash)

## 変更履歴

- 2026-12-27: 初回登録
