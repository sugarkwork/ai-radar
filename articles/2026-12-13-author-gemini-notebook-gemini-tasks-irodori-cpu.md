---
name: "記事をオリジナル音声付き解説動画にする Gemini Notebook × Gemini Tasks × irodori-cpu"
genre: "video-gen"
url: "https://x.com/tetumemo/status/2132235355709714697"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "投稿の「再現性100％」は公式 README で保証されていないため採用しない。Gemini Tasks 内での実行条件、速度、料金は環境や契約に依存し、投稿だけでは確定できない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/tetumemo/status/2133502547369566326"]
fetched_at: "2026-12-25T05:33:02.621280+00:00"
---

# 記事をオリジナル音声付き解説動画にする Gemini Notebook × Gemini Tasks × irodori-cpu

## テーマ

- 記事を Gemini Notebook（NotebookLM）で漫画化し、Gemini Tasks で irodori-cpu の音声を合わせて解説動画にする工程。

## 著者の主張

- 著者は、言葉で声を設計して候補から選び、声ファイルを保存して再利用する方法を紹介している。約5分の動画制作を報告している。後続の著者記事では、声を Google Drive の AI/Voices/ に保存する運用と、独自音声を選ぶ制作コースが説明されている。

## 裏取り・注意点

- 公式 README は参照音声からの voice file 作成、対応モデルでの voice caption、WAVE 出力を説明している。MF は voice caption 非対応で、言葉による声設計には v5-Small または PDD 版を使う。1回の生成は60秒までで、長文は分割して結合する。README は他人の声を本人の同意なく模倣しないよう明記している。Gemini Tasks での制作時間や声の完全一致は独立確認していない。

対応言語: irodori-cpu の音声合成は日本語の Irodori-TTS v5 系を使用。（出典: https://github.com/nyosegawa/irodori-cpu）
日本語対応: 日本語音声合成を公式 README が明記。（出典: https://github.com/nyosegawa/irodori-cpu）

## 出典

- 元投稿 https://x.com/tetumemo/status/2132235355709714697
著者の後続記事 https://tetumemo.m-newsletter.com/posts/gemini-tasks-notebook-free-animation-creation
公式 README https://github.com/nyosegawa/irodori-cpu

## 変更履歴

- 2026-12-25: 初回登録
