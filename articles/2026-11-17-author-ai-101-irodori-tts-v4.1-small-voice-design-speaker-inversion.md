---
name: "生成AI研究室(101) Irodori-TTS v4.1-SmallのVoice DesignとSpeaker Inversion"
genre: "tts-audio"
url: "https://make-profit.net/2026/11/17/genai-lab-101-irodori-tts-v4-1-voice-design-no-reference-japanese-dialogue-rtx-5060-ti-16gb-2s-per-line-5gb-vram-speaker-inversion-1000-steps-15min-voice-embedding-49kb-windows-torchcodec-ffmpeg8/"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "記事のRTX 5060 Tiでの生成時間・VRAM・学習時間・埋め込みサイズは記事著者の報告であり、独立には検証していない。実機での動作と再現性は未確認。記事は埋め込み学習を1000ステップで終了し、固定前後の比較条件も変わっているため、著者自身が固定後の声の揺れの原因を切り分けていないと記している。記事公開後に公式リポジトリのREADMEはv5向けに更新されているため、ここでは記事対象のv4.1-Small仕様を公式モデルカードで照合した。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2122457348199596378"]
fetched_at: "2026-12-22T08:49:46.498165+00:00"
---

# 生成AI研究室(101) Irodori-TTS v4.1-SmallのVoice DesignとSpeaker Inversion

## テーマ

- Irodori-TTS v4.1-Smallで、文章によるVoice DesignとSpeaker Inversionを使い、日本語台詞の声を作成・固定する方法を扱う記事。

## 著者の主張

- 著者は、Windows 11・RTX 5060 Ti 16GBで試した結果として、参照音声なしの生成、読込後の生成時間、Speaker Inversionの学習時間と出力埋め込みサイズを報告している。これらは記事著者の報告で、独立測定ではない。記事では、生成した音声をSpeaker Inversion学習用データとして使い、埋め込みを作成した後に`--ref-embed`で利用する流れを示す。また、Windowsの前処理でFFmpeg DLLが見つからず音声がすべてスキップされた事例と、FFmpeg 8 full-shared版のDLL場所をそのプロセスだけに知らせて再実行した対処を記載している。

## 裏取り・注意点

- 公式のv4.1-SmallモデルカードはVoice Designを含む機能の継続、日本語テキスト入力のみの対応、MITライセンスを明記している。音声を文章やキャプションだけから生成しても実在人物の声に偶然似る可能性があるとの注意と、本人の明示的同意なしの声の複製・なりすましや誤情報目的での利用を禁じる倫理的制限も記載されている。記事の性能値・出力品質・Windows対処の再現性は独立確認していない。公式GitHub READMEは現在v5のみを対象としているため、v4.1の仕様確認には対象モデルの公式モデルカードを参照した。

対応言語: v4.1-Smallは日本語テキスト入力に対応。公式モデルカードは日本語のみと明記。（出典: https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small）
日本語対応: 日本語テキスト入力に対応。記事内の性能・再現性報告を裏付けるものではない。（出典: https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small）

## 出典

- 記事（公開日表示: 2026-11-17）: https://make-profit.net/2026/11/17/genai-lab-101-irodori-tts-v4-1-voice-design-no-reference-japanese-dialogue-rtx-5060-ti-16gb-2s-per-line-5gb-vram-speaker-inversion-1000-steps-15min-voice-embedding-49kb-windows-torchcodec-ffmpeg8/
公式Irodori-TTS v4.1-Smallモデルカード: https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small
公式リポジトリREADME（現行はv5のみ）: https://github.com/Aratako/Irodori-TTS

## 変更履歴

- 2026-12-22: 初回登録
